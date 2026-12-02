# econcharts — spec grammar (canonical reference)

The frozen vocabulary for hand-authoring charts. This is the contract the manual and
any AI authoring layer build on. Validation happens at the spec boundary (`spec.py`),
with errors naming the offending key.

## Principles
1. **Substance, not form.** A spec carries content + domain semantics only. Every
   formal choice (color, font, spacing, label format) lives in the theme.
2. **Overrides are *selections* from a theme-named set** — never raw values. `color`,
   `line`, `date_label`, and annotation `color/weight/line` all pick a name the theme
   defined. The chart-level `style:` block is the *sole* raw-value escape hatch.
3. **`type` is explicit per series** (no chart default) and is also the combination
   rule (see Series).
4. **Selections cascade** most-general → most-specific:
   **theme default → batch-header default → chart/series override.**
5. **Natural shorthand** where it reads cleanly (`mark: last`, `hline: 0`, `period: 2024`).

---

## Chart spec (top level)
| key | type | notes |
|-----|------|-------|
| `title` | string? | chart title |
| `subtitle` | string? | below the title |
| `source` | string? | the source only, without the "Fuente:" prefix: `source: BCRP` is drawn as *Fuente: BCRP* (the theme adds the prefix, so `source: "Fuente: BCRP"` prints it twice); a small footnote at the bottom left; omit to suppress |
| `period` | string? \| [tokens] | the axis frame / window, or a list of chosen periods — see **Period** |
| `theme` | string | default `bbva` |
| `ylabel` | string? | primary y-axis label |
| `y2label` | string? | secondary y-axis label |
| `date_label` | string? | selects a theme date-label style by name — see **Date labels** |
| `tick_rotation` | string? | x-axis label rotation by name, overriding the theme's default — see vocabularies |
| `legend` | string? | legend position by name, overriding the theme's default — see vocabularies |
| `series` | list | **required**, ≥1 — see **Series** |
| `annotations` | list | optional — see **Annotations** |
| `style` | map | escape hatch: raw rcParam / axis overrides. Rarely touched. |

`id` is the chart's identity. In a Python **batch** it is required and unique (it names the
output file); a standalone Python chart doesn't need one. In the **Excel edition** every chart
needs one, always: ASCII letters, digits and `_` only, unique across the whole workbook,
case-insensitively — it names the chart object, its run-log row and its slide text, and the
add-in finds all three by it (since v0.14.0).

## Series (list item)
| key | type | notes |
|-----|------|-------|
| `name` | string | **required** — identity + default legend text |
| `data` | string \| list \| map | **required** — see **Data** |
| `type` | `line`\|`bar`\|`area`\|`stacked`\|`fan` | **required**, no default |
| `axis` | `primary`\|`secondary` | default `primary` |
| `label` | string? | overrides the legend display name (default = `name`) |
| `mark` | map \| shorthand | data-label marks — see **Mark** |
| `highlight` | map \| shorthand | recolor chosen bars (emphasis); **bar series only** — see **Highlight** |
| `color` | string? | selects a **theme palette color by name** (not hex) |
| `line` | `solid`\|`dashed`\|`dotted` | stroke style; **line series only**; default `solid` |
| `width` | float? | stroke width in points; **line series only**; default = theme rc |
| `intervals` | list | uncertainty intervals; **fan series only**, ≥1 — see **Fan intervals** |
| `shade` | string? | theme colour **name** for the interval fills; **fan series only**; default = the series colour |
| `shade_strength` | string? | how dark one fill is, by theme name (`soft`\|`medium`\|`strong`); **fan series only** |

**Combination by `type`** (the type *is* the combine rule): multiple `bar` group
side-by-side (dodged); multiple `stacked` stack (negatives downward); `area` fill and
stack; `line` are smoothed curves drawn on top. Mixing is allowed (e.g. stacked bars +
a total line). A `fan` combines with anything and stacks with nothing — its fills sit
behind every other layer.

## Fan intervals (`intervals`, fan series only)
A fan is a central path plus nested uncertainty intervals: **one line and N fills**.
`data` holds the central path; each interval is a fill *between two curves*.

| key | type | notes |
|-----|------|-------|
| `conf` | number | **required** — the probability inside the interval, as a **percentage** (`90`, not `0.9`) |
| `lo` | string \| list \| map | **required** — the lower curve; same **Data** grammar as `data` |
| `hi` | string \| list \| map | **required** — the upper curve |

```yaml
- name: Inflación
  type: fan
  data: [3.1, 3.0, 2.8, 2.6]
  intervals:
    - {conf: 90, lo: [null, null, 2.3, 1.9], hi: [null, null, 2.9, 3.1]}
    - {conf: 60, lo: [null, null, 2.4, 2.1], hi: [null, null, 2.8, 2.9]}
```

* **`lo` and `hi` are independent**, so a skewed distribution needs nothing special —
  the interval is not required to be centred on `data`.
* **Order does not matter.** Intervals are drawn widest-first, by `conf`. Their
  measured widths are then checked against that order: a 90% interval that does not
  contain the 60% one is refused, because the narrower fill would simply vanish under
  the wider one and no reader could see the mistake.
* **There is no "forecast" concept.** Leading `null`s in `lo`/`hi` leave the fills
  empty over history, which is how a fan starts at a projection origin. A fan over the
  whole sample — an estimate with confidence bands — is the same object with no nulls.
* **The fan opens from the last period with no interval**, where `lo` and `hi` collapse
  onto the central path. Without that the bands begin at full width and the vertical
  edge reads as a step in the data rather than the start of a projection. Nothing to
  do when the intervals start at the frame's first period.
* **`shade` picks the fill colour** by theme name, so the bands can recede from the
  central path instead of restating it.
* **The ramp is automatic, and it is the same ramp at any interval count.** The
  outermost band is always the theme's `soft`, the innermost always `strong`, and any
  bands between are spaced evenly, so two intervals and five both span the full ladder
  and a reader is never shown a different scale because of how many were declared.
  Bands are drawn as non-overlapping rings, so each is exactly its own shade rather
  than the sum of everything drawn over it.
* **`shade_strength` applies to a single-interval fan only.** One band has no ramp to
  span, so that is the one case the spec picks the rung for (`soft`|`medium`|`strong`);
  with two or more intervals the full ladder applies and it is ignored. A lone
  confidence band on a pale `shade` is the case to reach for `strong`.
* **Shading is not configurable per interval.** The theme sets the two ends; the spec
  does not set the steps.
* `mark` and the legend apply to the **central path only**.
* Values ≤ 0 or > 100 are refused; so is anything below 1, since `0.9` is far more
  likely to mean 90% than a 0.9% interval.

## Categorical charts (`categories`) — Excel edition first, Python pending

A spec is **periodic or categorical, never both**. `categories:` replaces
`period:`: it names the labels of a cross-section and draws **horizontal bars**
against them. Both keys present is an error; a `period` inherited from a batch
header does not reach a chart that declares `categories`.

| key | value | meaning |
|---|---|---|
| `categories` | ref | the labels, given the way `data:` is given (a column in the Excel edition; an inline list or `excel:` ref in Python) |

* `type: bar` sits side by side, `type: stacked` stacks; one kind per chart.
* The first category is drawn at the **top**.
* Nothing is inferred from what the labels look like: years are categories
  because the spec says `categories:`.
* v1 refuses `orient`, annotations, `highlight`, a secondary axis and any mark
  other than `mark: all`.

**Status:** implemented in the Excel edition (v0.12.0). The Python renderer
does not accept `categories` yet and will refuse it as an unknown key until the
port lands.

## Mark (per-series data labels)
| key | type | notes |
|-----|------|-------|
| `at` | `all`\|`last`\|token\|[tokens] | which points to mark |
| `marker` | bool | filled dot; **line series only**; default `false` |
| `value` | bool | show the numeric value as a label; default `true` |
| `text` | string? | custom text replacing the value; **single point only** |
| `decimals` | int? | pin decimal places for value labels; default = from Excel cell format, else inferred from data |

Shorthand: `mark: last` or `mark: [2020Q2, 2021Q1]` → `{at: …}`. A line mark needs at
least one of `marker` / `value` / `text`. `mark: last` on a partial series marks **that
series'** last real point (≠ the sample end).

## Highlight (per-series bar emphasis)
| key | type | notes |
|-----|------|-------|
| `at` | `last`\|token\|[tokens] | which bars take the highlight color (`all` is rejected — use `color`) |
| `color` | string? | theme palette color by name; default = the theme's own `highlight` color |

Shorthand: `highlight: last` or `highlight: [2026, 2027]` → `{at: …}`. **Bar series
only** — a common pattern of emphasizing the forecast years or the latest bar within a
(typically single-series) bar chart. Non-highlighted bars keep the series color; a
value-label mark on a highlighted bar takes its bar's color.

## Annotations (list; each a tagged map)
| form | shape | style keys |
|------|-------|-----------|
| `hline` | `hline: 0` or `[0, 2]` | `color`, `weight`, `line` |
| `vline` | `vline: 2020Q2` or `[…]` | `color`, `weight`, `line` |
| `span` | `span: {from, to, label?}` | `color` |
| `band` | `band: {y0, y1, label?}` | `color` |

`vline`/`span` take period tokens. `vline` sits on the period boundary for bar charts,
at the data point for line/area. A `span` shades **behind** the series, in both
editions. (The Excel edition drew it over the bars and refused a secondary axis beside
it in v0.14.3–0.14.4; since v0.15.0 it does neither.) Annotation `color` is a **separate 3-name role
vocabulary** (`grey`/`orange`/`blue`) that tints per role — distinct from the series
palette names (which mostly coincide, but `grey` differs).

## Data (the `data` value)
- `excel:<file>#<sheet>!<column>` — `<file>` resolves against `data_root`; the period
  column defaults to the sheet's first column. Daily date cells arrive as datetimes.
  **Excel edition:** the period column is always column A under a header in row 1
  (its header text is not read). It holds period tokens *or* real Excel dates, never a
  mix. Dates take their frequency from the median gap between them (D, M, Q, Y; weekly
  is refused), and any day of a period maps to it (2026-08-31 and 2026-08-01 are both
  `2026M08`). Rows must be in chronological order.
- inline **list** `[v, v, null, …]` — aligns positionally to the `period` window.
- inline **map** `{2024Q1: 1.2, 2024Q2: null}` — carries its own periods.
- `gsheet:…`, `db:…` — recognized, not yet implemented.
- Missing values (`null`) may sit only at the **ends**; a line starts/ends at its first/
  last real point (no bridging).

## Period (axis frame)
A single token or `start:end` (inclusive). The window is the **authoritative axis
frame**: the chart spans exactly it, even where a series has no data; data outside is
clipped; with no `period`, the axis falls back to the data's own range.

| freq | token | example |
|------|-------|---------|
| year | `YYYY` | `2024` |
| quarter | `YYYYQn` | `2024Q1` |
| month | `YYYYMmm` | `2024M03` |
| day | `YYYY-MM-DD` (ISO) | `2024-03-15` |

Either bound may be a **data-driven token**: `start` = the sample's first period, `end`
= its last (min/max across all dated series, ≠ any one series' first/last). E.g.
`2018Q1:end`, `start:2025Q4`, `start:end`. One frequency per chart.

**A list picks periods** — **Excel edition first** (since v0.15.0); the Python edition
refuses it at `period` until ported:

```yaml
period: [2025M12, 2026M03, 2026M06, 2026M09, 2026M10, 2026M11, 2026M12, 2027M02, 2027M06, 2027M12, 2028M12]
```

Exactly these periods, side by side and nothing between them — quarter-ends plus the
latest months, say, then chosen forecast horizons — read from a sheet that holds the
full series. A range means a continuous frame; a list means the author chose. Each
listed period is labelled (rotated when they do not fit across, unless the chart sets
`tick_rotation`), because with irregular gaps an unlabelled bar cannot be read off its
neighbours. The list is in time order, once each, one frequency, real tokens (no
`start`/`end`); a period missing from the sheet is refused, naming it. `span`, `vline`
and `mark.at` take listed periods only.

**Tokens never need quoting.** YAML hands a bare `2024` over as a number and a bare
`2024-03-15` as a date; both are normalized to their string token at the spec boundary —
in `period`, `vline`, `span.from/to`, `mark.at`, `highlight.at`, and inline-map data keys.

---

## Theme-named selection vocabularies
What names a spec may select (the theme owns the values + the default):
- **series `color`** — palette: `blue lightblue green orange yellow cyan purple grey
  red teal gold darkgreen` + `structural ink slate amber`.
- **`line`** (series): `solid` `dashed` `dotted` (annotation `line`: `solid` `dotted`).
- **bar `highlight.color`** — same palette names; omitted → the theme's `highlight`
  color (bbva: `lightblue`).
- **annotation `color`**: `grey` `orange` `blue`; **`weight`**: `thin` `thick`.
- **`date_label`** styles, per display granularity (applied where defined, else default):
  D `plain`(15-jul)/`dotted`(15-jul.) · M `plain`(mar-24)/`dotted`(mar.-24) ·
  Q `month`(mar-24, **default**)/`quarter`(1T24) · Y `full`(2024). The axis chooses the
  granularity adaptively (finest that fits the width; daily→month→quarter→year).
- **`tick_rotation`**: `default` (0°, horizontal) · `rotated` (90°, reading upward).
  The theme owns the default (both built-in themes default to `default`). Rotated labels
  have a smaller horizontal footprint; the tick-count algorithm scales accordingly so
  more labels fit on the same axis width. Override per chart with `tick_rotation: rotated`.
- **`legend` position**: `below` `above` `top-left` `top-right` `bottom-left`
  `bottom-right`. The theme owns the default (`bbva`: `below`; `macro`: `top-left`).
  Override per chart with `legend: top-left`. `below`/`above` are figure-level rows;
  the four corners sit inside the axes. Single-series charts have no legend by default.
- **Number formatting** (theme-only — no per-chart override): `number_format.thousands`
  and `number_format.decimal` set the separators used for value labels and y-axis ticks.
  Both `bbva` and `macro` default to es-PE (`.` thousands, `,` decimal, e.g. `1.234,5`).
  Declared once in the theme YAML; required at parse time.

## Render-time choices (NOT spec fields)
One spec → many targets, chosen at render:
- **size** (physical mm, global defaults): `word_half` 75×60 · `word_full` 117×60 ·
  `slides_half` 85×70 (default) · `slides_full` 140×75. A theme may override these or
  add new names in its own `sizes:` block (e.g. `macro` maps `slides_full` to 200×150 mm
  to match the R export target).
- **backend**: `png` (Slides, dpi=300, transparent) · `svg` (text as `<text>` elements,
  selectable/searchable) · `pdf` (TrueType fonts embedded, `pdf.fonttype=42`).

## Batch document (orchestration; layer above a chart — see roadmap C)
One document renders many charts to separate figures:
```yaml
data_root: ./data            # orchestration: where workbooks live
output_dir: ./figuras        # orchestration: where PNGs land
theme: bbva                  # inheritable default
size: slides_half            # inheritable default
backend: png                 # inheritable default
render: [pbi, inflacion]     # optional id subset; omit = all
charts:
  - {id: pbi, title: …, period: 2018Q1:end, series: […]}
  - {id: inflacion, …}
```
- **Orchestration (header-only):** `data_root`, `output_dir`, `render`.
- **Inheritable (header default → chart override):** `theme`, `size`, `backend`, `date_label`.
- **Pure chart substance:** `id`, `title`, `subtitle`, `source`, `period`, `ylabel`,
  `y2label`, `series`, `annotations`, `style`.
- A chart spec must render **standalone** — it may inherit the four defaults but never
  *require* a header key. Output names: `<id>_<renderdate>.png`.
