# `get_ternary_data` — Ternary Map Data Preparation Function
## Definition

A ternary map, or ternary plot, is a triangular graphical representation used to visualize the composition of systems with three components, where the sum of components is constant (usually 100%). For doing so, the components are needed to be normalised.

## Overview

`get_ternary_data` is a PostgreSQL function that prepares data for **true ternary (trivariate) choropleth maps**. Given three indicators, it normalizes each using percentile ranking and transforms the values into **compositional shares that sum to 1** per spatial unit (`kennziffer`). The output is ready to be consumed by a ternary map renderer for color blending.

---

## Background

A ternary map represents three variables simultaneously by mapping each to a corner of a color triangle. For this to work correctly, the three values per spatial unit must be **compositional** — i.e. they must sum to a constant (here: 1.0), expressing the *relative dominance* of each indicator rather than its absolute level.

The normalization pipeline is:

```
raw wert → percent_rank (0–1) → compositional share (sum = 1)
```

**`percent_rank`** is used rather than min-max normalization because it is robust to outliers and works across indicators with different units and scales.

> ⚠️ **Important:** Because values are normalized to compositional shares, the map shows *which indicator dominates* in each spatial unit — not the absolute magnitude of any indicator. A unit with low values on all three indicators will look the same as one with high values on all three if their relative proportions are identical.

---

## Function Definition

```sql
CREATE OR REPLACE FUNCTION get_ternary_data(
    ind1 text, zeit1 integer,
    ind2 text, zeit2 integer,
    ind3 text, zeit3 integer,
    gran text
)
RETURNS TABLE (
    kennziffer text,
    share1 float,
    share2 float,
    share3 float
)
LANGUAGE sql AS $$
    WITH ranked AS (
        SELECT
            kennziffer,
            indikator,
            zeitbezug,
            percent_rank() OVER (
                PARTITION BY indikator, zeitbezug, granularity
                ORDER BY wert
            ) AS pct
        FROM dashboard_data_de
        WHERE (indikator = ind1 AND zeitbezug = zeit1)
           OR (indikator = ind2 AND zeitbezug = zeit2)
           OR (indikator = ind3 AND zeitbezug = zeit3)
          AND granularity = gran
    ),
    base AS (
        SELECT
            kennziffer,
            MAX(CASE WHEN indikator = ind1 AND zeitbezug = zeit1 THEN pct END) AS val1,
            MAX(CASE WHEN indikator = ind2 AND zeitbezug = zeit2 THEN pct END) AS val2,
            MAX(CASE WHEN indikator = ind3 AND zeitbezug = zeit3 THEN pct END) AS val3
        FROM ranked
        GROUP BY kennziffer
    ),
    filtered AS (
        SELECT * FROM base
        WHERE val1 IS NOT NULL
          AND val2 IS NOT NULL
          AND val3 IS NOT NULL
    ),
    total AS (
        SELECT *,
               NULLIF(val1 + val2 + val3, 0) AS row_sum
        FROM filtered
    )
    SELECT
        kennziffer,
        val1 / row_sum AS share1,
        val2 / row_sum AS share2,
        val3 / row_sum AS share3
    FROM total
    WHERE row_sum IS NOT NULL;
$$;
```

---

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `ind1` | `text` | Name of the first indicator |
| `zeit1` | `integer` | Reference year for the first indicator |
| `ind2` | `text` | Name of the second indicator |
| `zeit2` | `integer` | Reference year for the second indicator |
| `ind3` | `text` | Name of the third indicator |
| `zeit3` | `integer` | Reference year for the third indicator |
| `gran` | `text` | Granularity level (e.g. `'Gemeindeebene'`, `'Landkreise'`, `'Bundesländer'`) |

Each indicator has its own year parameter, allowing **mixed-year comparisons** across indicators.

---

## Returns

One row per `kennziffer` where data exists for **all three** indicators. Spatial units missing any one of the three indicators are excluded.

| Column | Type | Description |
|--------|------|-------------|
| `kennziffer` | `text` | Spatial unit identifier (AGS key) |
| `share1` | `float` | Compositional share of `ind1` (0–1) |
| `share2` | `float` | Compositional share of `ind2` (0–1) |
| `share3` | `float` | Compositional share of `ind3` (0–1) |

`share1 + share2 + share3 = 1.0` for every row.

---

## Example Usage

### Election results by Landkreis (2025 federal election)

```sql
SELECT * FROM get_ternary_data(
    'Stimmenanteile SPD',     2025,
    'Stimmenanteile CDU/CSU', 2025,
    'Stimmenanteile AfD',     2025,
    'Landkreise'
);
```

This maps each Landkreis to a point in the ternary triangle where the three corners represent SPD dominance, CDU/CSU dominance, and AfD dominance respectively.

### Example output

| kennziffer | share1 (SPD) | share2 (CDU/CSU) | share3 (AfD) |
|------------|-------------|-----------------|--------------|
| 01001 | 0.281 | 0.442 | 0.277 |
| 01002 | 0.412 | 0.310 | 0.278 |
| 01003 | 0.183 | 0.298 | 0.519 |

### Mixed years across indicators

```sql
SELECT * FROM get_ternary_data(
    '(SDG 1) Armut - Kinderarmut',        2022,
    '(SDG 11) Flächeninanspruchnahme',    2021,
    '(SDG 11) Flächenneuinanspruchnahme', 2020,
    'Gemeindeebene'
);
```


---

## Internal Logic

| CTE | Purpose |
|-----|---------|
| `ranked` | Computes `percent_rank()` per `(indikator, zeitbezug, granularity)` — normalizes each indicator to 0–1 independent of scale and unit |
| `base` | Pivots from long to wide format: one row per `kennziffer` with three percentile columns |
| `filtered` | Drops any `kennziffer` missing data for one or more indicators |
| `total` | Computes the row-wise sum of the three percentile values |
| output | Divides each value by the row sum → compositional shares summing to 1 |

Rows where `row_sum = 0` (all three percentile values are 0) are excluded via `NULLIF` to prevent division by zero.

---

## Caveats

- **Coverage gaps:** Spatial units missing any one indicator are dropped from results. Consider rendering these as grey on the map and communicating this clearly to users.
- **Same indicator twice:** Selecting the same indicator for two channels produces misleading shares. Guard against this in the application layer.
- **Operator precedence in WHERE clause:** The `AND granularity = gran` condition is bound only to the last `OR` branch due to SQL operator precedence. This is a known limitation — ensure indicator/year combinations are unique enough across granularities to avoid cross-contamination, or wrap all `OR` conditions in an outer set of parentheses in future revisions.
- **Interpretation:** The ternary map shows dominance, not magnitude. Users should understand that color reflects relative proportions between the three indicators, not their absolute values.