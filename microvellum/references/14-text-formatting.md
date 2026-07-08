# Text Formatting — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Text Format Dialog

Right-click any Text component → **Text Format** to open the Format dialog.
Also accessible via the `TextFormat` property in the Properties panel.

Format types available:

| Type | Use |
|---|---|
| Standard | No formatting — raw value as-is |
| Number | Numeric values with decimal/group separators |
| Currency | Monetary values with currency symbol |
| Date | Date values with selectable format patterns |
| Time | Time values with selectable format patterns |
| Percent | Values multiplied by 100 and displayed with % symbol |
| Boolean | True/False displayed as custom strings |
| Custom | User-defined format mask |

---

## Number Formatting

Settings available:
- **Group Separator** — separates thousands (e.g. 1,000,000)
- **Decimal Digits** — number of decimal places
- **Decimal Separator** — character used as decimal point
- **Group Separator** — character used between groups
- **Group Size** — digits per group (usually 3)
- **Negative Pattern** — how negative values display
- **Use Local Settings** — apply OS regional settings

> For currency values use the **Currency** format, not Number.

---

## Currency Formatting

Same settings as Number, plus:
- **Currency Symbol** — e.g. `$`, `€`, `£`
- **Positive Pattern** — format for positive monetary values
- **Negative Pattern** — format for negative monetary values

---

## Date Formatting

Select from predefined patterns:
- Short date (e.g. `1/30/2024`)
- Long date (e.g. `Tuesday, January 30, 2024`)
- Various regional date formats

Custom date masks can be created on the Custom tab.

Common custom date masks:
```
yyyy-MM-dd       → 2024-01-30
MM/dd/yyyy       → 01/30/2024
dd-MM-yyyy       → 30-01-2024
MMM dd, yyyy     → Jan 30, 2024
MMMM yyyy        → January 2024
```

---

## Time Formatting

- Short time (e.g. `2:30 PM`)
- Long time with seconds (e.g. `2:30:45 PM`)

Custom time masks:
```
HH:mm            → 14:30
HH:mm:ss         → 14:30:45
hh:mm tt         → 02:30 PM
```

---

## Percentage Formatting

Displays value multiplied by 100 with a % symbol.
Settings: Decimal Digits, Decimal Separator, Positive/Negative patterns, Percentage Symbol.

---

## Boolean Formatting

Four string fields:
- String for `false` value (display text)
- String for `false` value (alternate)
- String for `true` value (display text)
- String for `true` value (alternate)

Examples: `Yes`/`No`, `✓`/`✗`, `Active`/`Inactive`

---

## Custom Formatting

Create a format mask directly:
```
yyyy-MM-dd           → date mask
0.00 "dollars"       → number with text suffix
#,##0.00             → grouped number
0%                   → percentage
```

**Predefined values list** — dropdown of common mask patterns to start from.

---

## Formatting Individual Values Within an Expression

The `TextFormat` property applies to the entire text component. To format
only part of an expression, use `string.Format()`:

```vb
' Currency
{string.Format("{0:C}", Products.UnitPrice)}    → $123.12

' Two decimal places
{string.Format("{0:F2}", Products.Weight)}      → 12.50

' Date
{string.Format("{0:yyyy-MM-dd}", Orders.OrderDate)}   → 2024-01-30

' Multiple values in one expression
{string.Format("W:{0:F2} x H:{1:F2}", Products.Width, Products.Height)}
```

---

## Formatting Tips for Microvellum Reports

### Dimensions
Use Microvellum helper functions for unit-aware dimension display:
```
{MVValueFormat(Products.Width)}       — respects imperial/metric setting
{MVValueFormat(Products.Height)}
{MVValueFormat(Products.Depth)}
```

### Lineal measurements
```
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}
```

### Thickness with metric conversion
```
{IIF(MVGetConvertToMetric = "yes",
     IIF(MVGetUnitType = "imperial", (Parts.Thickness * 25.4), Parts.Thickness),
     Parts.Thickness)}
```

### Item numbers
To display item numbers as decimals (1.00, 2.00):
```
{string.Format("{0:F2}", Products.ItemNumber)}
```
Or use custom TextFormat mask: `0.00`

---

## Excel Export Tip

When exporting to Excel, set the right or left border of text components
to at least 0.01 inches (written as `0, 1, 0, 0` in the Margins property).
This ensures proper cell separation in the Excel output.
