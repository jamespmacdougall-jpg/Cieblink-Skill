# Stimulsoft Functions, Events & VB.Net Scripting

The Microvellum Report Designer is built on **Stimulsoft Reports** (stimulsoft.com).
Expressions use `{ }` curly braces. Scripts use **VB.Net** syntax in Compilation mode.

> **Important:** Scripts are disabled in Interpretation mode for security. To use
> BeforePrintEvent, RenderingEvent, etc., the report must run in **Compilation mode**.

---

## Expression Syntax Basics

```
{FieldName}                          — data column value
{DataSource.ColumnName}              — explicit table.column reference
{DataSource.RelatedTable.ColumnName} — navigate a relation
{Line}                               — current row number (starts at 1)
{Line - 1}                           — row number starting from 0
{LineABC}                            — alphabetical row index (A, B, C...)
{LineRoman}                          — Roman numeral row index (I, II, III...)
{PageNofM}                           — "Page 1 of 5"
{PageNumber}                         — current page number
{TotalPageCount}                     — total pages in report
{myvariable}                         — value of a Dictionary variable
```

Expressions can contain math, function calls, and VB.Net operators:
```
{Products.Width * Products.Height}
{IIF(Products.Quantity < 6, "Low", "OK")}
{Sum(Products.UnitPrice * Products.Quantity)}
```

---

## DataBand Events (VB.Net Scripts)

Three special events fire on DataBands during rendering:

| Event | When it fires | Typical use |
|---|---|---|
| `BeginRenderEvent` | Once, before any rows are rendered | Initialize variables, reset counters |
| `RenderingEvent` | Once per row, before the row prints | Accumulate values, read prompts, set variables |
| `EndRenderEvent` | Once, after all rows have rendered | Final calculations, post-processing |

### Example — Running total counter
```vb
' BeginRenderEvent
myvariable = 0

' RenderingEvent
myvariable = myvariable + 1
```
Then display with `{myvariable}` in a Text component (set `ProcessAtEnd = True` on that component).

### Example — Capture a named prompt (EAV pattern)
```vb
' RenderingEvent on a ProductsPrompts DataBand
If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
ElseIf ProductsPrompts.Prompts.Name = "Right_Finished_End" Then
    strRightFEVar = ProductsPrompts.Prompts.Value
End If
```

### Example — Running sheet total
```vb
' BeginRenderEvent (reset)
intRunningTotalSheets = 0

' RenderingEvent (accumulate)
intRunningTotalSheets += PlacedSheets.Quantity
```

### Alternating row colors (VB.Net condition syntax)
```vb
' VB.Net condition for odd rows (use in Conditions editor)
(Line And 1) = 1
```
Note: C# syntax is `(Line & 1) == 1` — Microvellum uses VB.Net so use `And` and `=`.

---

## System Variables

| Variable | Type | Description |
|---|---|---|
| `Line` | Int64 | Current row number, starts at 1 |
| `LineABC` | String | Alphabetical row index (A, B, C...) |
| `LineRoman` | String | Roman numeral row index |
| `PageNumber` | Int | Current page number |
| `TotalPageCount` | Int | Total pages |
| `PageNofM` | String | "Page X of Y" formatted string |
| `PageNofMThrough` | String | Multi-section page numbering |
| `ReportAlias` | String | Report's alias name |
| `ReportName` | String | Report's file name |
| `ReportDescription` | String | Report description |
| `Time` | DateTime | Current time |
| `Today` | DateTime | Today's date |
| `LineThrough` | Int | Line number through entire Master-Detail (not resetting per group) |
| `GroupLine` | Int | Line number within current group |

---

## Built-in Functions Reference

All functions are called inside `{ }` expressions.

### Date Functions

| Function | Description | Example |
|---|---|---|
| `{Today}` | Today's date | `{Today}` |
| `{DateSerial(y,m,d)}` | Build a date | `{DateSerial(2024,1,30)}` |
| `{TimeSerial(h,m,s)}` | Build a time | `{TimeSerial(1,14,20)}` |
| `{AddDays(date, n)}` | Add n days to date | `{AddDays(DateSerial(2024,1,1), 10)}` |
| `{AddMonths(date, n)}` | Add n months | `{AddMonths(DateSerial(2024,1,1), 2)}` |
| `{AddYears(date, n)}` | Add n years | `{AddYears(DateSerial(2024,1,1), 1)}` |
| `{AddHours(date, n)}` | Add n hours | `{AddHours(DateSerial(2024,1,1), 5)}` |
| `{AddMinutes(date, n)}` | Add n minutes | `{AddMinutes(DateSerial(2024,1,1), 30)}` |
| `{AddSeconds(date, n)}` | Add n seconds | `{AddSeconds(DateSerial(2024,1,1), 30)}` |
| `{DateDiff(date1, date2)}` | Distance between dates | `{DateDiff(DateSerial(2024,1,30), DateSerial(2024,1,1))}` → 29 days |
| `{Day(date)}` | Day number from date | `{Day(DateSerial(2024,1,30))}` → 30 |
| `{Month(date)}` | Month number | `{Month(DateSerial(2024,12,1))}` → 12 |
| `{Year(date)}` | Year number | `{Year(DateSerial(2024,1,1))}` → 2024 |
| `{Hour(date)}` | Hour from datetime | `{Hour(DataSource.Column)}` |
| `{Minute(date)}` | Minute from datetime | `{Minute(DataSource.Column)}` |
| `{Second(date)}` | Second from datetime | `{Second(DataSource.Column)}` |
| `{DayOfWeek(date)}` | Day name (e.g. "Sunday") | `{DayOfWeek(DateSerial(2024,1,28))}` |
| `{DayOfWeek(date, "fr")}` | Day name in language | `{DayOfWeek(date, "fr")}` → "Dimanche" |
| `{MonthName(date)}` | Month name | `{MonthName(DateSerial(2024,1,1))}` → "January" |
| `{MonthName(date, "de")}` | Month in language | `{MonthName(date, "de")}` → "Januar" |
| `{DayOfYear(date)}` | Day number in year | `{DayOfYear(DateSerial(2024,2,14))}` → 45 |
| `{DaysInMonth(date)}` | Days in that month | `{DaysInMonth(DateSerial(2024,2,1))}` → 29 (leap) |
| `{DaysInYear(year)}` | Days in that year | `{DaysInYear(2024)}` → 366 |
| `{WeekOfYear(date)}` | Week number in year | `{WeekOfYear(DataSource.Date)}` |
| `{WeekOfMonth(date)}` | Week number in month | `{WeekOfMonth(DataSource.Date)}` |
| `{ToOADate(date)}` | Convert DateTime to OLE number | `{ToOADate(DataSource.Date)}` |
| `{FromOADate(n)}` | Convert OLE number to DateTime | `{FromOADate(45200)}` |

### Math Functions

| Function | Description | Example |
|---|---|---|
| `{Abs(n)}` | Absolute value | `{Abs(-42)}` → 42 |
| `{Round(n)}` | Round to integer | `{Round(7.56)}` → 8 |
| `{Round(n, decimals)}` | Round to N decimal places | `{Round(5.7896, 3)}` → 5.790 |
| `{Ceiling(n)}` | Next highest integer | `{Ceiling(25.1)}` → 26 |
| `{Floor(n)}` | Next lowest integer | `{Floor(25.9)}` → 25 |
| `{Truncate(n)}` | Integer part, no rounding | `{Truncate(Sqrt(5))}` → 2 |
| `{Sqrt(n)}` | Square root | `{Sqrt(4)}` → 2 |
| `{Div(a, b)}` | Division | `{Div(2, 1)}` → 2 |
| `{Div(a, b, fallback)}` | Division with zero guard | `{Div(2, 0, 4)}` → 4 (when b=0) |
| `{Maximum(a, b)}` | Larger of two values | `{Maximum(5, 9)}` → 9 |
| `{Minimum(a, b)}` | Smaller of two values | `{Minimum(5, 9)}` → 5 |
| `{Sign(n)}` | 1, 0, or -1 | `{Sign(-157)}` → -1 |
| `{Exp(n)}` | e raised to power n | `{Exp(4)}` |
| `{Log(n)}` | Natural logarithm | `{Log(x)}` |
| `{Sin(n)}` / `{Cos(n)}` / `{Tan(n)}` | Trig functions (radians) | `{Sin(0)}` → 0 |
| `{Asin(n)}` / `{Acos(n)}` / `{Atan(n)}` | Inverse trig (radians) | `{Acos(-1)}` → ~3.14 |

### String Functions

| Function | Description | Example |
|---|---|---|
| `{Left(str, n)}` | First n characters | `{Left("Beverages", 4)}` → "Beve" |
| `{Right(str, n)}` | Last n characters | `{Right("Beverages", 3)}` → "ges" |
| `{Mid(str, start, n)}` | n chars from position | `{Mid("Beverages", 2, 3)}` → "ver" |
| `{Substring(str, skip, n)}` | n chars skipping first N | `{Substring("Beverages", 6, 3)}` → "ges" |
| `{Length(str)}` | Number of characters | `{Length("Beverages")}` → 9 |
| `{Insert(str, pos, insert)}` | Insert text at position | `{Insert("25", 2, " dollars")}` → "25 dollars" |
| `{Remove(str, pos, n)}` | Delete n chars from position | `{Remove("Beverages", 2, 3)}` → "Beages" |
| `{Replace(str, old, new)}` | Replace characters | `{Replace("Beverages","ver","NEW")}` → "BeNEWages" |
| `{Roman(n)}` | Arabic to Roman numerals | `{Roman(4)}` → "IV" |
| `{Arabic(n)}` | Convert to Arabic numeral spelling | `{Arabic(2)}` |
| `{Persian(n)}` | Convert to Persian numeral spelling | `{Persian(5)}` |
| `{DateToStr(date)}` | Date to text | `{DateToStr(DataSource.Column1)}` |
| `{ToCurrencyWords(n)}` | Number to currency text | `{ToCurrencyWords(100)}` → "One hundred dollars and zero cents" |
| `{ToCurrencyWords(n, false)}` | Without cents | `{ToCurrencyWords(100, false)}` → "One hundred dollars" |

### Logic / Programming Shortcut Functions

| Function | Description | Example |
|---|---|---|
| `{IIF(condition, true_val, false_val)}` | Conditional value | `{IIF(Qty < 6, "Low", "Normal")}` |
| `{Switch(cond1,val1, cond2,val2,...)}` | Multi-condition switch | `{Switch(Name=="Nancy","Manager", Name=="Andrew","Developer", Name!="","Junior")}` |
| `{Choose(index, val1, val2, val3)}` | Value by index | `{Choose(DataSource.Category, "Expensive","Medium","Cheap")}` |
| `{Eval(expression_string)}` | Evaluate a string as expression | `{Eval("10 + 5 * 2")}` → 20 |
| `{Rand()}` | Random number (0–1) | `{Rand()}` |
| `{Runtime()}` | Report execution date/time | `{Runtime()}` |

### Print State Functions (row comparison)

| Function | Description | Example |
|---|---|---|
| `{IsNull(DataSource, "Column")}` | True if value is null | `{IsNull(DataSource.Column)}` |
| `{Next(DataSource, "Column")}` | Value from next row | `{Next(DataSource, "Column")}` |
| `{Previous(DataSource, "Column")}` | Value from previous row | `{Previous(DataSource, "Column")}` |
| `{NextIsNull(DataSource, "Column")}` | True if next row is 0 or null | `{NextIsNull(DataSource, "Column")}` |
| `{PreviousIsNull(DataSource, "Column")}` | True if prev row is 0 or null | `{PreviousIsNull(DataSource, "Column")}` |

### Aggregate / Total Functions

Used inside expressions to summarize data across rows:

| Function | Description |
|---|---|
| `{Sum(DataSource.Column)}` | Sum of column values |
| `{Count()}` | Count of rows in current band/group |
| `{CountDistinct(DataSource.Column)}` | Count of unique values |
| `{Average(DataSource.Column)}` | Average of column values |
| `{Max(DataSource.Column)}` | Maximum value |
| `{Min(DataSource.Column)}` | Minimum value |
| `{Median(DataSource.Column)}` | Median value |
| `{Mode(DataSource.Column)}` | Most frequent value |
| `{First(DataSource.Column)}` | First value in group |
| `{Last(DataSource.Column)}` | Last value in group |

---

## VB.Net Operators in Conditions & Scripts

Since Microvellum uses VB.Net (not C#), the syntax differs from what you might expect:

| Operation | VB.Net | C# equivalent |
|---|---|---|
| Equality | `=` | `==` |
| Not equal | `<>` | `!=` |
| And (logical) | `And` or `AndAlso` | `&&` |
| Or (logical) | `Or` or `OrElse` | `\|\|` |
| Not | `Not` | `!` |
| Bitwise and | `And` | `&` |
| String concat | `&` | `+` |
| Like (wildcard) | `Like "pattern*"` | — |
| Null check | `Is Nothing` | `== null` |
| Integer cast | `CInt(value)` | `(int)value` |
| String cast | `CStr(value)` | `value.ToString()` |
| Double cast | `CDbl(value)` | `(double)value` |

### Common VB.Net patterns in Microvellum reports

```vb
' Odd row highlight condition
(Line And 1) = 1

' String comparison
Products.Name Like "AVT*"

' Null guard
IIF(DataSource.Column Is Nothing, "", DataSource.Column)

' Type conversion in filter
Decimal.Parse(Products.ItemNumber)

' Multiple condition filter (VB.Net style)
Hardware.Name Like "Avantech*" And Not Hardware.Name Like "*seul*"
```

---

## Important Component Properties

### Text Component
| Property | Description |
|---|---|
| `CanGrow` | Allow component to grow taller to fit content |
| `CanShrink` | Allow component to shrink if content is small |
| `AllowHtmlTags` | Render HTML tags (`<br>`, `<b>`, etc.) in text |
| `ProcessAtEnd` | Calculate expression after all data rendered (needed for running totals) |
| `WordWrap` | Wrap text to next line |
| `HorAlignment` | Horizontal text alignment (Left/Center/Right) |
| `VertAlignment` | Vertical text alignment (Top/Center/Bottom) |

### DataBand
| Property | Description |
|---|---|
| `DataSource` | Which table this band pulls rows from |
| `MasterComponent` | The parent DataBand (for Master-Detail) |
| `DataRelationName` | The relation name that filters child rows |
| `CountData` | Print band N times without a data source (virtual band) |
| `PrintIfDetailEmpty` | Print master row even if no detail rows exist |
| `KeepDetails` | Keep master and detail rows together on same page |
| `OddStyle` / `EvenStyle` | Style for alternating rows |
| `Sort` | Column/expression sort order |
| `Filters` | Filter expressions to limit rows shown |

### Band Properties (all band types)
| Property | Description |
|---|---|
| `KeepHeaderTogether` | Print header and first data row together |
| `KeepFooterTogether` | Print footer and last data row together |
| `KeepGroupTogether` | Print entire group on same page |
| `PrintOnFirstPage` | Only print on first page |
| `PrintOnLastPage` | Only print on last page |
| `PrintOnEvenOddPages` | Print only on even or odd pages |
| `PrintAtBottom` | Print at bottom of page |
| `PrintIfEmpty` | Print even if no data |
| `CanBreak` | Allow band to break across pages |

---

## Useful Expression Patterns

### Unit-aware dimension display (Microvellum-specific)
```
{MVValueFormat(Products.Width)}
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}
{MVGetUnitType()}
```

### Metric conversion pattern
```
{IIF(MVGetConvertToMetric = "yes",
     IIF(MVGetUnitType = "imperial",
         (Parts.Thickness * 25.4),
         Parts.Thickness),
     Parts.Thickness)}
```

### Safe division (avoid divide-by-zero)
```
{Div(Products.TotalCost, Products.Quantity, 0)}
```

### Conditional text with Like operator (VB.Net)
```
{IIF(Hardware.Name Like "Avantech*", KitAvantech(Hardware.Name, 1), Hardware.Name)}
```

### Localized labels (Microvellum globalization)
```
{Microvellum.Globalization.CultureStrings.TOTALPRODUCTS}
{Microvellum.Globalization.CultureStrings.LINFT}
{Microvellum.Globalization.CultureStrings.LINMETERS}
{Microvellum.Globalization.CultureStrings.TOTALPROJECTS}
{Microvellum.Globalization.CultureStrings.TOTALROOMS}
{Microvellum.Globalization.Culturestrings.ITEM}
```

---

## Source
Stimulsoft Reports and Dashboards User Manual (2026 edition, 1997 pages)
https://www.stimulsoft.com
