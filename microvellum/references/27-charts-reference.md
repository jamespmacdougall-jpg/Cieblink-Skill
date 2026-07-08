# Charts — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026), Part IV Section 28.

---

## What is a Chart Component

A data visualization tool that renders data as graphical elements. The chart type depends on the series type. A single Chart component can display multiple series (with compatible types).

**Compatible series types (can mix within one chart):**
- Histogram, Line, Spline, Step Line, Area, Spline Area, Step Area
- Stacked Histogram, Stacked Line, Stacked Spline, Stacked Area, Stacked Spline Area
- Normalized Histogram, Normalized Line, Normalized Spline, Normalized Area, Normalized Spline Area

**Adding a chart:** Insert tab or Toolbox → Infographics → select chart type → click on report.

**Opening chart editor:** Double-click the Chart component, or right-click → Design.

---

## All Chart Series Types

### Column / Bar Charts
| Series | Description |
|---|---|
| Clustered Column | Standard vertical bars grouped by category |
| Stacked Column | Bars showing each value's proportion of total |
| Full-Stacked Column | 100% normalized stacked column |
| 3D Clustered Column | 3D version |
| 3D Stacked Column | 3D stacked |
| 3D Full-Stacked Column | 3D 100% stacked |
| Clustered Bar | Horizontal version of clustered column |
| Stacked Bar | Horizontal stacked |
| Full-Stacked Bar | Horizontal 100% stacked |
| Gantt | Duration bars over time |

### Line Charts
| Series | Description |
|---|---|
| Line | Lines connecting data points — shows trends |
| Stacked Line | Lines showing contribution over time |
| Full-Stacked Line | 100% normalized stacked lines |
| Spline | Smooth curved line through data points |
| Stacked Spline | Smooth stacked |
| Full-Stacked Spline | 100% smooth stacked |
| Stepped Line | Only vertical/horizontal segments (step function) |
| 3D Line | Three-dimensional linear chart |

### Area Charts
| Series | Description |
|---|---|
| Area | Line chart with filled area below |
| Stacked Area | Stacked areas showing proportions |
| Full-Stacked Area | 100% stacked areas |
| Spline Area | Smooth filled area |
| Stacked Spline Area | Smooth stacked areas |
| Full-Stacked Spline Area | 100% smooth stacked areas |
| Stepped Area | Step function with filled area |

### Pie / Circular Charts
| Series | Description |
|---|---|
| Pie | Each slice = proportion of total; can pull out slices |
| 3D Pie | Three-dimensional pie |
| Doughnut | Like pie but with blank center; supports multiple statistics |

### Range Charts
| Series | Description |
|---|---|
| Range | Shows value interval (start + end) over time |
| Spline Range | Smooth range with vertical lines at extremes |
| Stepped Range | Horizontal/vertical lines for range intervals |
| Range Bar | Horizontal range bars per argument |

### Scatter / Point Charts
| Series | Description |
|---|---|
| Scatter | Individual points on coordinate plane — shows relationships |
| Scatter Line | Points connected by lines |
| Scatter Spline | Points connected by smooth curves |
| Bubble | 3D data in 2D: X, Y coordinates + bubble size |

### Radar Charts
| Series | Description |
|---|---|
| Radar Point | Points on circular area |
| Radar Line | Points + lines on circular area |
| Radar Area | Filled region on circular area |

### Financial Charts
| Series | Description |
|---|---|
| Candlestick | OHLC stock data (Open, High, Low, Close) |
| Stock | Market trend display |

### Statistical / Distribution Charts
| Series | Description |
|---|---|
| Histogram | Frequency distribution with vertical bars |
| Pareto | Histogram + cumulative line (Pareto principle) |
| Box and Whisker | Quartiles, median, outliers display |
| Waterfall | Cumulative totals (adds/subtracts values) |

### Hierarchical / Composition Charts
| Series | Description |
|---|---|
| Treemap | Hierarchical proportional rectangles |
| Heatmap | Color gradient table showing density/distribution |
| Sunburst | Hierarchical circular chart with nested rings |
| Funnel | Variable-width funnel (by value) |
| Funnel Weighted Slices | Fixed-width funnel (height varies by value) |
| Ribbon | Horizontal ribbons for comparison |

### Pictorial Charts
| Series | Description |
|---|---|
| Pictorial | Data displayed as custom icons |
| Pictorial Stacked | Icons showing stacked totals |

---

## Chart Editor Tabs

### Chart Tab
**Sub-tabs:**
- **Common** — chart-level properties
- **Legend** — legend position, appearance, visibility
- **Title** — chart title text, font, position
- **Constant Lines** — horizontal/vertical reference lines
- **Strips** — colored background bands between values
- **Table** — data table beneath the chart

### Series Tab
**Sub-tabs:**
- **Common** — series type, data connection, labels
- **Conditions** — conditional colors/markers per value
- **Filters** — data filters for the series
- **Marker** — marker shape, size, visibility
- **Line Marker** — markers on line series
- **Interaction** — drill-down, sorting
- **Trend Line** — add trend lines
- **Top N** — show only top N values
- **Labels** — data labels position, format, visibility

### Area Tab
**Sub-tabs:**
- **Common** — plot area background, borders
- **X Axis** — labels, range, grid, title
- **Y Axis** — labels, range, grid, title
- **X Top Axis** — secondary X axis
- **Y Right Axis** — secondary Y axis
- **Grid Lines** — horizontal/vertical grid styling
- **Interlacing** — alternating background bands on axes
- **ReverseVertical / ReverseHorizontal** — flip axis direction

### Labels Tab
Configure data labels shown on/near chart elements.

### Styles Tab
Apply built-in chart color styles and customize colors.

---

## Chart Component Properties

| Property | Description |
|---|---|
| `DataSource` | Data source for the chart (if on DataBand, auto-uses band's source) |
| `DataRelation` | Relation between chart data source and main report data source |
| `MasterComponent` | Master band for Master-Detail chart setups |
| `CountData` | Number of rows in virtual data source |
| `FilterOn` | Enable/disable all chart filters |
| `Filters` | Filter collection for chart data |
| `Sort` | Sort settings for chart data |
| `AllowApplyStyle` | True = inherit from chart style; False = use element-level settings |
| `ProcessAtEnd` | True = process chart after all other components |
| `Rotation` | Rotate chart 90°, 180°, flip vertically/horizontally |
| `HorizontalSpacing` | Internal padding from border to chart area |
| `VerticalSpacing` | Internal padding from border to chart area |

---

## Series Data Connection

Three ways to connect data to a series:

### 1. Data Column
Map series values to specific data columns from the assigned data source:
- **Value** — the Y axis data
- **Argument** — the X axis / category labels
- **Weight** — for Bubble charts (bubble size)
- **High/Low/Open/Close** — for financial charts

### 2. Expressions
Use expressions instead of direct column mapping:
```
Value: {Sum(DataSource.Sales)}
Argument: {DataSource.Month}
```

### 3. AutoSeries
Automatically creates multiple series from data:
- AutoSeriesColumn — column to create series from
- AutoSeriesKeyColumn — key column for series grouping

---

## Legend Properties

| Property | Description |
|---|---|
| Visible | Show/hide legend |
| Title | Legend title text |
| HorizontalAlignment | Left, Center, Right |
| VerticalAlignment | Top, Center, Bottom |
| HorizontalSpacing | Space between legend and chart |
| VerticalSpacing | Space between legend and chart |
| Marker Direction | Direction markers align |
| Columns | Number of columns in legend |
| MarkerAlignment | Alignment of markers in legend |
| MarkerVisible | Show/hide markers in legend |

---

## Axes Configuration

Key axis properties (X Axis, Y Axis, X Top Axis, Y Right Axis):

| Property | Description |
|---|---|
| Labels.Angle | Rotate axis labels |
| Labels.Format | Number/date format for labels |
| Labels.Placement | Above/Below/Left/Right axis |
| Labels.TextAlignment | Alignment of label text |
| Range | Min/Max range (manual or auto) |
| Visible | Show/hide axis |
| StartFromZero | Force Y axis to start at 0 |
| Title | Axis title text |
| Title.Alignment | Alignment of axis title |
| Ticks.Minor | Minor tick marks |
| Ticks.Step | Tick interval |
| ArrowStyle | Arrow at end of axis line |

---

## Chart Conditions

Apply colors/markers based on value conditions:

```
' In Series → Conditions:
Condition: value > 1000
Color: Green
MarkerVisible: True
MarkerSize: Large

Condition: value < 0
Color: Red
```

The `value` variable represents the series value for each data point.

---

## Top N

Show only the top N or bottom N values in a series:
- `Count` — number of values to show
- `Mode` — Top, Bottom, Others (group remaining into "Other")
- `OthersText` — label for the "Others" group
- `ShowOthers` — whether to show the Others group

---

## Trend Lines

Add mathematical trend lines to Line/Scatter series:
- Linear, Exponential, Logarithmic, Power, Polynomial
- Set `Period` for moving average trends
- `ShowLabel` — display the trend equation

---

## Practical Tips for Microvellum Reports

Charts are used in Microvellum primarily for:
- Cost breakdowns by category (Pie or Doughnut)
- Production quantities by product/room (Bar or Column)
- Material usage by type (Stacked Bar)
- Time-based production trends (Line)

**Setting up a chart on a DataBand:**
1. Place Chart component on the DataBand
2. Set `DataSource` to the DataBand's data source
3. OR leave DataSource empty — chart uses the parent DataBand's source automatically
4. For filtering by current DataBand row: set `MasterComponent` to the DataBand

**Chart on a sub-report page:**
Place chart on the sub-report page with a DataBand that receives filtered data via parameters.
