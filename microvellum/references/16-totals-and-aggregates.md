# Totals & Aggregate Functions — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Two Types of Totals

### 1. Totals Associated with Bands
Calculated incrementally as each DataBand row renders.
Place text component on a Header, Footer, GroupHeader, or GroupFooter band.
The report engine knows which DataBand to aggregate from context.

```
{Sum(Products.Quantity)}          — sum for the current band's data
{Count()}                         — row count for the current band
{Average(Products.UnitPrice)}     — average for the current band
```

### 2. Totals NOT Associated with Bands (Totals. prefix)
Calculated instantly at the point they're called — not tied to band rendering order.
Can be placed ANYWHERE in the report. Require explicit DataBand reference.

```
{Totals.Sum(DataBand1, Products.Quantity)}
{Totals.Count(DataBand1)}
{Totals.Average(DataBand1, Products.UnitPrice)}
```

---

## Where to Place Total Components

| Band | Calculates totals for |
|---|---|
| `FooterBand` | The list (DataBand above it) |
| `GroupFooterBand` | The current group |
| `PageFooterBand` | The current page |
| `ReportSummaryBand` | The entire report |
| `ColumnFooterBand` | The current column |
| `DataBand` itself | All rows (shows same value on every row) |
| Anywhere (with Totals. prefix) | Any specified DataBand |

---

## Core Aggregate Functions

### Sum
```
{Sum(DataSource.Column)}
{Sum(Products.Quantity)}
{Sum(Products.UnitPrice * Products.Quantity)}   — calculated expression
```

### Count
```
{Count()}                                        — rows in current band context
{Count(DataBand1)}                               — rows in specific band
{CountDistinct(DataSource.Column)}               — unique values
{CountDistinct(DataBand1, Products.RoomName)}    — unique values in band
```

### Average
```
{Average(Products.UnitPrice)}
{Avg(DataBand1, Products.UnitPrice)}
```

### Max / Min
```
{Max(Products.UnitPrice)}
{Min(Products.UnitPrice)}
{MaxDate(Orders.OrderDate)}      — maximum date
{MinDate(Orders.OrderDate)}      — minimum date
{MaxStr(Products.Name)}          — last alphabetically
{MinStr(Products.Name)}          — first alphabetically
{MaxTime(Orders.DeliveryTime)}   — latest time
{MinTime(Orders.DeliveryTime)}   — earliest time
```

### First / Last
```
{First(Products.Name)}           — first value in band/group
{Last(Products.Name)}            — last value in band/group
{First(DataBand1, Products.Name)}
{Last(DataBand2, Products.Price)}
```

### Median / Mode
```
{Median(Products.UnitPrice)}     — middle value (not arithmetic mean)
{Mode(Products.Category)}        — most frequent value
```

---

## Return Type Suffixes

By default, Sum/Avg/etc. return **Decimal**. Add a suffix to change type:

| Suffix | Type | Example |
|---|---|---|
| (none) | Decimal | `{Sum(Products.Price)}` |
| `D` | Double | `{SumD(Products.Price)}` |
| `I` | Int64 | `{SumI(Products.Quantity)}` |

> Count and CountDistinct always return Int64 — suffixes don't apply.

---

## Conditional Totals (If suffix)

Add `If` suffix to calculate only rows matching a condition:

```
{SumIf(Products.Quantity, Products.Quantity > 0)}
{CountIf(Products.UnitPrice == 0)}
{CountIf(DataBand1, Products.UnitPrice == 0)}
{SumDIf(Products.Price, Products.Price > 0)}   — Double + condition
```

---

## Scope Prefixes

Control what scope the total applies to:

| Prefix | Scope | Example |
|---|---|---|
| (none) | Report or current band context | `{Sum(Products.Price)}` |
| `c` | Current page or panel | `{cSum(Products.Price)}` |
| `col` | Current column (multi-column reports) | `{colSum(Products.Price)}` |

```
{cCount(DataBand1)}                    — rows on this page
{cCountIf(DataBand1, Price > 100)}     — conditional count on this page
{colCount()}                           — rows in current column
{colSum(DataBand1, Products.Price)}    — sum in current column
```

---

## Explicit Band Reference

When the component is not inside a band that's directly associated with the DataBand,
always specify the DataBand explicitly:

```
{Sum(DataBand1, Products.UnitPrice)}         — sum of DataBand1 rows
{Count(DataBand1)}                           — count of DataBand1 rows
{CountIf(DataBand1, Products.Price > 50)}    — conditional count
```

---

## Running Total

Create a running (cumulative) total using a Dictionary variable + script:

```vb
' BeginRenderEvent (reset)
myRunningTotal = 0

' RenderingEvent (accumulate)
myRunningTotal += Products.Quantity
```

Display with `{myRunningTotal}` on the DataBand — set `ProcessAt = End of Report`
on the text component to ensure it renders after all rows are processed.

OR use the Summary tab in the Text Editor:
- Check **Running Total** checkbox
- The report engine handles accumulation automatically

---

## Totals in Master-Detail Reports

When calculating totals across ALL detail records (not just per master row):

```
{Count(MasterBand:DetailBand)}
{Sum(MasterBand:DetailBand, Products.Quantity)}
```

Example: Count all products across all categories:
```
{Count(DataBand1:DataBand2)}
```

Place on a ReportSummaryBand or footer of the Master band.

---

## Totals on Disabled Bands

By default, disabled DataBands (height=0, or disabled by condition) are excluded
from total calculations. To include them:

Set `CalcInvisible = True` on the DataBand.

---

## Summary Tab in Text Editor

The Summary tab in the Text component editor provides a wizard interface for totals:

| Setting | Description |
|---|---|
| Expression | The column or formula to aggregate |
| Summary Function | Sum, Count, Average, Max, Min, First, Last, etc. |
| Band | Which DataBand to aggregate (or auto-detect from context) |
| Data Column | Column to use |
| Report / Column / Page | Scope radio buttons |
| Running Total | Check to make it cumulative |
| Condition | Check to add a conditional filter |

---

## Practical Microvellum Examples

### Work order product count
```
{Sum(Products.Quantity)}           — total quantity across all products
{Count()}                          — number of product line items
{CountDistinct(Products.RoomName)} — number of unique rooms
```

### Sheet material total
```
{intRunningTotalSheets}            — running count (via script variable)
{Sum(PlacedSheets.Quantity)}       — total sheets used
```

### Edgebanding with trim formula
```
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity + 4) * 1.05)}
```

### Hardware quantity sum
```
{Sum(Hardware.TotalQuantity)}
```

### Conditional total (exclude zero quantities)
```
{SumIf(Products.Quantity, Products.Quantity > 0)}
```
