# Data Visualization — Perceptual Precision

## Chart Selection Matrix

| You want to show... | Chart Type | Max Data Points |
|--------------------|-----------|----|
| Change over time | Line chart | 3-4 lines max |
| Single metric over time | Area chart | 1 series |
| Part of whole | Donut chart (NOT pie) | 5-6 segments max |
| Comparison | Horizontal bar | 8-10 bars max |
| Ranking | Horizontal bar (sorted) | 10-15 bars |
| Distribution | Histogram | 10-20 bins |
| Correlation | Scatter plot | 50-200 points |
| Flow / process | Sankey or flow diagram | 5-8 nodes |
| Before/after | Two side-by-side bars | 2 bars |
| Single big number | Stat callout (not a chart) | 1 number |

### Charts to NEVER use in presentations
- **3D charts** — distort perception, always misleading
- **Pie charts** — donut is always better (center can hold label)
- **Dual-axis charts** — confusing, use two separate charts
- **Radar/spider charts** — nobody can read them quickly
- **Word clouds** — zero information density

## Annotation Rules

Every chart must have:
1. **Title that states the insight** (not "Revenue" but "Revenue grew 34% YoY")
2. **Labeled axes** with units
3. **Data source** in 10-12pt below the chart
4. **One callout annotation** pointing to the key finding
5. **Direct labels** on data points (not a legend when possible)

### Label Sizing
| Element | Size | Weight |
|---------|------|--------|
| Chart title | 18-22pt | 700 |
| Axis labels | 12-14pt | 400 |
| Data labels | 11-13pt | 500 |
| Annotation callout | 14-16pt | 500 |
| Source line | 10-12pt | 400 |

## Aspect Ratios for Charts

| Chart Type | Aspect Ratio | Why |
|-----------|-------------|-----|
| Line / area | 16:9 or 2:1 | Wide shows trends clearly |
| Bar (horizontal) | 4:3 | Height accommodates labels |
| Bar (vertical) | 3:2 | Standard, balanced |
| Donut | 1:1 (square) | Circle needs square container |
| Scatter | 1:1 | Equal scales prevent distortion |

## Grid Lines
- Opacity: 0.10-0.15 (barely visible, never dominant)
- No vertical grid lines on bar charts
- Horizontal grid lines only on line/area charts
- Never more than 5 grid lines

## Color in Data

1. **Sequential data** (low to high): Single hue, light to dark
2. **Diverging data** (negative to positive): Two hues through neutral middle
3. **Categorical data** (groups): Distinct hues, equal luminance
4. **Highlight one item**: Grey everything else, accent the focus item

The highlight-one pattern is the most powerful for presentations.
Grey all bars, color one bar. The audience instantly knows where to look.

## The One-Insight Rule

Each chart conveys exactly ONE insight. If you're showing two insights,
make two charts. A chart that requires explanation has too much data.

If the presenter has to say "what this chart shows is..." — the chart failed.
The headline + the visual should make the insight obvious without narration.
