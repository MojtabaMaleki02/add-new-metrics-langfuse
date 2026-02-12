# Tutorial: Adding Custom Metrics in Langfuse

This guide explains how to add a new **observation-level** metric (e.g. a computed value per generation/span) so it appears in the observations table, can be filtered/sorted, and is returned by the API. The same pattern applies to **trace-level** metrics with minor variations.

We use the **Zero-Result Rate** metric (Qdrant generations: 0 if no results, 1 if has results) as a running example.

---

## Table of contents

1. [Overview](#overview)
2. [Prerequisites: ClickHouse compatibility](#prerequisites-clickhouse-compatibility)
3. [Step 1: Define the column (shared)](#step-1-define-the-column-shared)
4. [Step 2: Map the column to ClickHouse](#step-2-map-the-column-to-clickhouse)
5. [Step 3: Add to the observations query and response](#step-3-add-to-the-observations-query-and-response)
6. [Step 4: Add TypeScript types for the API](#step-4-add-typescript-types-for-the-api)
7. [Step 5: Expose the metric in the observations table UI](#step-5-expose-the-metric-in-the-observations-table-ui)
8. [Optional: Trace-level metric](#optional-trace-level-metric)
9. [Optional: Dashboard / analytics measure](#optional-dashboard--analytics-measure)
10. [Troubleshooting](#troubleshooting)
11. [Checklist](#checklist)

---

## Overview

**Observation-level metrics** are computed per row in the observations (generations/spans) table. They can be:

- **Stored**: e.g. `latency`, `total_cost` (from existing ClickHouse columns or materialized columns).
- **Computed at query time**: e.g. Zero-Result Rate (from `name`, `type`, and `output` JSON).

You do **not** need a new ClickHouse migration if the metric can be expressed as a SQL expression over existing columns.

**Where things live:**

| Layer | Purpose |
|-------|--------|
| `packages/shared/src/observationsTable.ts` | Column list for observations table (name, id, type). Used by filters and UI column picker. |
| `packages/shared/src/server/tableMappings/mapObservationsTable.ts` | Maps each column to a ClickHouse expression (for filters, order-by, and query building). |
| `packages/shared/src/server/repositories/observations.ts` | Hardcoded SELECT for the observations table query; maps DB rows to API response. |
| `packages/shared/src/server/queries/createGenerationsQuery.ts` | TypeScript type for the API response (`FullObservation`). |
| `web/src/components/table/use-cases/observations.tsx` | Table row type, column definition, and row mapping from API to table. |

---

## Prerequisites: ClickHouse compatibility

- Avoid **`try()`** in ClickHouse SQL; it is not available in all versions/setups. Use explicit guards instead (e.g. `isValidJSON()` or null/empty checks).
- For JSON: prefer **`isValidJSON(column)`** before calling **`JSONLength(column, 'path')`** so invalid JSON does not cause runtime errors.
- Use **`coalesce(..., 0)`** or **`multiIf(...)`** to handle NULLs and avoid exceptions.

---

## Step 1: Define the column (shared)

**File:** `packages/shared/src/observationsTable.ts`

Add a new entry to the `observationsTableCols` array (same level as other metrics like `latency`, `totalCost`). Place it logically with other numeric metrics.

```ts
{
  name: "Your Metric Name",   // Shown in UI
  id: "yourMetricId",         // camelCase; used in filters, API, column key
  type: "number",             // or "string", "datetime", etc.
  internal: '"your_metric"',  // logical name for mapping (often snake_case)
  nullable: true,             // if not all rows have a value
},
```

**Example (Zero-Result Rate):**

```ts
{
  name: "Zero-Result Rate",
  id: "zeroResultRate",
  type: "number",
  internal: '"zero_result_rate"',
  nullable: true,
}
```

---

## Step 2: Map the column to ClickHouse

**File:** `packages/shared/src/server/tableMappings/mapObservationsTable.ts`

Append a new object to `observationsTableUiColumnDefinitions`. Use the same `uiTableId` as the `id` from Step 1.

```ts
{
  uiTableName: "Your Metric Name",
  uiTableId: "yourMetricId",
  clickhouseTableName: "observations",
  clickhouseSelect: "your_clickhouse_expression_here",
  clickhouseTypeOverwrite: "Nullable(UInt8)",  // optional; for consistent type
},
```

**Rules for `clickhouseSelect`:**

- Use unqualified column names (e.g. `name`, `output`) when the query context uses the observations table; the builder adds the table alias where needed.
- For expressions that can fail (e.g. JSON parsing), guard with `isValidJSON()` or null/empty checks instead of `try()`.
- Return NULL when the metric does not apply (e.g. non-Qdrant generations).

**Example (Zero-Result Rate):** only for GENERATION observations whose name contains "qdrant"; 0 if JSON has zero-length `result` array, 1 otherwise.

```ts
clickhouseSelect:
  "multiIf(positionCaseInsensitive(name, 'qdrant') = 0, NULL, type != 'GENERATION', NULL, output IS NULL OR empty(output) OR not(isValidJSON(output)), 0, coalesce(JSONLength(output, 'result'), 0) = 0, 0, 1)",
clickhouseTypeOverwrite: "Nullable(UInt8)",
```

---

## Step 3: Add to the observations query and response

**File:** `packages/shared/src/server/repositories/observations.ts`

### 3a. Add the column to the SELECT

In `getObservationsTableInternal`, find the long template string that lists columns (e.g. `o.id as id`, …, `length(o.tool_calls) as "tool_calls_count"`). Add one line with the **same** ClickHouse expression as in Step 2, with the `o.` prefix and alias:

```ts
your_expression as "your_metric",
```

Example:

```ts
multiIf(positionCaseInsensitive(o.name, 'qdrant') = 0, NULL, o.type != 'GENERATION', NULL, o.output IS NULL OR empty(o.output) OR not(isValidJSON(o.output)), 0, coalesce(JSONLength(o.output, 'result'), 0) = 0, 0, 1) as "zero_result_rate"
```

### 3b. Add the query result type

In the same file, extend the type `ObservationsTableQueryResult` so the selected row type includes the new column:

```ts
export type ObservationsTableQueryResult = ObservationRecordReadType & {
  // ...existing fields...
  your_metric?: string | null;  // ClickHouse often returns numbers as strings
};
```

### 3c. Map the value into the API response

In the function that returns observations (the one that calls `getObservationsTableInternal` and maps rows with `convertObservation(o)`, `toolDefinitionsCount`, etc.), add:

```ts
yourMetric: o.your_metric != null ? Number(o.your_metric) : null,
```

---

## Step 4: Add TypeScript types for the API

**File:** `packages/shared/src/server/queries/createGenerationsQuery.ts`

Add the new field to `AdditionalObservationFields` so the API response type includes it:

```ts
type AdditionalObservationFields = {
  // ...existing...
  yourMetric?: number | null;  // optional if not set by events table
} & ObservationPriceFields;
```

Use **optional** (`?`) if other code paths (e.g. events table) do not set this field; otherwise they will fail type-check.

---

## Step 5: Expose the metric in the observations table UI

**File:** `web/src/components/table/use-cases/observations.tsx`

### 5a. Row type

In `ObservationsTableRow`, add:

```ts
yourMetric?: number | null;
```

### 5b. Row mapping from API

In the `useMemo` that builds table rows from `generations.data.generations`, add:

```ts
yourMetric: generation.yourMetric ?? undefined,
```

### 5c. Column definition

In the `columns` array, add a column object (e.g. after "Tool Calls"):

```ts
{
  accessorKey: "yourMetric",
  id: "yourMetric",
  header: "Your Metric Name",
  size: 120,
  enableHiding: true,
  enableSorting,
  defaultHidden: true,
  cell: ({ row }) => {
    const value = row.getValue("yourMetric");
    if (value === undefined || value === null) return <span>-</span>;
    return <span>{/* format value */}</span>;
  },
},
```

**Column visibility:** If the new column does not appear in the column picker, use **Restore Defaults** in the Column Visibility drawer so the saved column order is rebuilt from the current `columns` array.

---

## Optional: Trace-level metric

To show an **aggregate** of your metric on the **traces** table (e.g. average or sum over observations per trace):

1. **File:** `packages/shared/src/tableDefinitions/tracesTable.ts`  
   Add a column to `tracesTableCols` with a logical `internal` name (e.g. `"observation_metrics.yourMetric"`).

2. **File:** `packages/shared/src/server/tableMappings/mapTracesTable.ts`  
   Add a mapping with `clickhouseTableName: "observations"`, `queryPrefix: "o"`, and `clickhouseSelect` as an **aggregation** (e.g. `avg(o.your_metric)` or `sum(o.your_metric)`).

3. The trace query in `packages/shared/src/server/services/traces-ui-table-service.ts` already joins observations; the new column will be selected when it is in the mapping.

---

## Optional: Dashboard / analytics measure

To use the metric in **dashboards** (charts, widgets):

**File:** `web/src/features/query/dataModel.ts`

In the appropriate view (e.g. `traceView`), add a **measure** under `measures`:

```ts
yourMetric: {
  sql: "sum(observations.your_metric)",  // or avg, etc.
  alias: "yourMetric",
  type: "integer",
  relationTable: "observations",
  description: "Your metric description.",
  unit: "units",
},
```

If the metric exists only on observations and is computed there, ensure the view joins `observations` and the SQL references the correct column/expression from that join.

---

## Troubleshooting

| Issue | What to do |
|-------|------------|
| **`Function with name 'try' does not exist`** | Remove `try()` from the ClickHouse expression. Use `isValidJSON()` and null/empty checks so you only call JSON functions on valid input. |
| **`Property 'yourMetric' does not exist on type`** | Add the field to `ObservationsTableQueryResult`, to `AdditionalObservationFields` in `createGenerationsQuery.ts`, and (for events) ensure it is optional or set in events repo. |
| **Column not in column picker** | Open Column Visibility → **Restore Defaults**. If needed, clear localStorage keys like `observationColumnVisibility-<projectId>` and `observationsColumnOrder-<projectId>`. |
| **Docker uses old code** | Use **Option B** from the setup guide: build images from the repo (`docker compose build`) so the web/worker containers include your changes. Or run the web app locally with `pnpm run dev:web`. |
| **Build fails (shared package)** | Ensure every place that builds observation-like objects (observations repo, events repo) either sets the new field or the type marks it optional. |

---

## Checklist

Use this when adding a new observation-level metric:

- [ ] **Step 1:** Add column to `observationsTableCols` in `packages/shared/src/observationsTable.ts`.
- [ ] **Step 2:** Add mapping in `mapObservationsTable.ts` with a ClickHouse-safe expression (no `try()`).
- [ ] **Step 3:** Add SELECT expression and `as "snake_case_name"` in `observations.ts`; add field to `ObservationsTableQueryResult`; map value in the response (e.g. `yourMetric: o.your_metric != null ? Number(o.your_metric) : null`).
- [ ] **Step 4:** Add field to `AdditionalObservationFields` in `createGenerationsQuery.ts` (optional if not set everywhere).
- [ ] **Step 5:** Add to `ObservationsTableRow`; add to row mapping from `generation`; add column definition in `columns` in `observations.tsx`.
- [ ] **Optional:** Trace-level column + mapping; dashboard measure in `dataModel.ts`.
- [ ] Run typecheck: `pnpm tc`. Run build if using Docker: `docker compose build langfuse-web`.
- [ ] Test: load observations table, enable the column (Restore Defaults if needed), and verify filters/sort.

---

## Reference: files touched for Zero-Result Rate

| File | Change |
|------|--------|
| `packages/shared/src/observationsTable.ts` | Column definition `zeroResultRate`. |
| `packages/shared/src/server/tableMappings/mapObservationsTable.ts` | ClickHouse mapping with `multiIf(..., isValidJSON, JSONLength, ...)`. |
| `packages/shared/src/server/repositories/observations.ts` | SELECT expression, `ObservationsTableQueryResult.zero_result_rate`, response mapping. |
| `packages/shared/src/server/queries/createGenerationsQuery.ts` | `AdditionalObservationFields.zeroResultRate?`. |
| `web/src/components/table/use-cases/observations.tsx` | Row type, row mapping, column definition. |

For more on where existing metrics (e.g. `latency`, `totalCost`, `totalTokens`) are defined and computed, see the codebase search for those names and the table definition/mapping files above.
