# Variables — System Variables & Dictionary Variables

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## System Variables

System variables provide information about the current rendering state.
Reference them in any expression using `{ }`:

### Line Numbering Variables

| Variable | Description | Resets? |
|---|---|---|
| `{Line}` | Current line number in current DataBand (starts at 1) | Yes — resets per group |
| `{LineThrough}` | Sequential line number from start of report | Never resets |
| `{LineABC}` | Alphabetical line index (A, B, C... Z, AA, AB...) | Yes — resets per group |
| `{LineRoman}` | Line number in Roman numerals (I, II, III...) | Yes — resets per group |
| `{GroupLine}` | Group counter — increments once per group (starts at 1) | No |
| `{PageLine}` | Line number on current page only (resets each page) | Yes — resets per page |

### Page Numbering Variables

| Variable | Description | Notes |
|---|---|---|
| `{PageNumber}` | Current page number (starts at 1) | Affected by ResetPageNumber |
| `{PageNumberThrough}` | Current page number — continuous | Ignores ResetPageNumber |
| `{TotalPageCount}` | Total pages in report | Affected by ResetPageNumber |
| `{TotalPageCountThrough}` | Total pages — continuous | Ignores ResetPageNumber |
| `{PageNofM}` | "Page X of Y" — localized string | Affected by ResetPageNumber |
| `{PageNofMThrough}` | "Page X of Y" — continuous | Ignores ResetPageNumber |
| `{Column}` | Current column number (starts at 1) | For multi-column reports |
| `{PageCopyNumber}` | Current copy number (starts at 1) | For multiple print copies |

### Page State Variables

| Variable | Description |
|---|---|
| `{IsFirstPage}` | True if rendering the first page |
| `{IsFirstPageThrough}` | True if first page (ignores ResetPageNumber) |
| `{IsLastPage}` | True if rendering the last page (requires 2-pass rendering) |
| `{IsLastPageThrough}` | True if last page, continuous (requires 2-pass rendering) |

### Report Identity Variables

| Variable | Description |
|---|---|
| `{ReportAlias}` | Report alias (set via ReportAlias property) |
| `{ReportAuthor}` | Report author |
| `{ReportName}` | Report file name |
| `{ReportDescription}` | Report description |
| `{Time}` | Current time at render |
| `{Today}` | Today's date at render |

---

## Page Numbering — ResetPageNumber

The `ResetPageNumber` property on a **Page** resets numbering to 1 for that page template.

- `ResetPageNumber = False` (default): page numbers continue from previous page template
- `ResetPageNumber = True`: numbering restarts at 1 for this page template

**The Through variables always ignore ResetPageNumber** — they count from 1 across all pages.

```
Page 1 template (ResetPageNumber=True):
  {PageNumber} → 1, 2, 3
  {PageNumberThrough} → 1, 2, 3

Page 2 template (ResetPageNumber=True):
  {PageNumber} → 1, 2        ← resets!
  {PageNumberThrough} → 4, 5 ← continues!
```

> **Microvellum Rapport Sommaire uses `{PageNofMThrough}`** in the footer
> so page numbering is continuous across multi-page section reports.

---

## Dictionary Variables

Variables stored in the Data Dictionary — create them once, use them anywhere in the report.

### Creating a Variable
Dictionary tab → New Item → **New Variable**

### Variable Properties

| Property | Description |
|---|---|
| Name | Internal name used in expressions |
| Alias | Display name shown to user |
| Description | Documentation/notes |
| Type | Data type: String, Int, Decimal, Double, DateTime, Bool, etc. |
| Variable Type | Value, Nullable Value, List, or Range |
| Init by | Value (constant) or Expression (calculated) |
| Value | The stored value |
| Read Only | User cannot modify; expression recalculates each access |
| Not Assigned | Variable has no value (null state) |
| Show on Parameters Panel | Display to user as report parameter |
| Remember Selection | Save user's last selection |
| Allow User Values | User can type custom values |
| Allow using as SQL parameter | Use as query parameter |
| Validation | Range, Expression, Pattern, Required checks |

---

## Variable Types

### Value
Stores a single value of any data type.
```
myBatchName = "2596_Ladouceur"
intRunningTotalSheets = 0
strLeftFEVar = ""
```

### Nullable Value
Like Value but can hold null. Use when a null return is needed without a compile error.

### List
Stores a list of values. Use with `Contains()` in filters:
```
{UNN.Contains(Categories.CategoryID)}
```

### Range
Stores a From/To range. Use in date or numeric range filters:
```
{Orders.ShippedDate > Variable1.FromDate && Orders.ShippedDate < Variable1.ToDate}
```
For DateTime: use `VariableName.FromDate` / `VariableName.ToDate`
For TimeSpan: use `VariableName.FromTime` / `VariableName.ToTime`

---

## Variable Modes of Operation

| Mode | Request from User | Allow User Values | Behavior |
|---|---|---|---|
| Autonomous | Disabled | — | No user interaction; variable used as-is |
| User (select) | Enabled | Disabled | User selects from a predefined list |
| User (input) | Enabled | Enabled | User can type custom values or select from list |

---

## Dependent Variables (Cascading Parameters)

Variables can depend on each other — selecting a value in one filters the options in another.

**Example: Category → Product cascade**
1. Create `Category` variable (List, keys=CategoryID, values=CategoryName)
2. Create `Product` variable (List, keys=ProductID, values=ProductName)
3. On `Product` variable → enable **Dependent Value**
4. Set **Variable** = `Category`, **Dependent Column** = `Products.CategoryID`

Result: Selecting a category in the parameters panel filters the product list.
Multiple levels of dependency are supported (no limit).

---

## Using Variables in Reports

### In expressions
```
{MyVariable}
{MyVariable + 10}
{IIF(MyVariable > 5, "High", "Low")}
```

### In filters
```
Products.CategoryID == MyVariable
UNN.Contains(Categories.CategoryID)
Orders.ShippedDate > DateRange.FromDate
```

### In scripts (VB.Net — BeginRenderEvent, RenderingEvent, EndRenderEvent)
```vb
' Initialize in BeginRenderEvent
strLeftFEVar = ""
strRightFEVar = ""
intRunningTotalSheets = 0

' Update in RenderingEvent
intRunningTotalSheets += PlacedSheets.Quantity

If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
End If
```

> **Important:** Variables used in scripts must be created in the Data Dictionary.
> Do NOT use VB.Net `Dim` declarations to store running totals — use Dictionary variables.

### ProcessAt End of Report
When displaying a variable that accumulates during rendering (like a running total),
set the text component's `ProcessAt` property to **End of Report**.
This ensures the final accumulated value is used, not the value at the time the component first renders.

---

## Variable Validation

Validation runs when the user submits parameter values:

| Validation Type | Description |
|---|---|
| Range | Min/Max allowed values |
| Expression | Custom Boolean expression (e.g. `variable_1 != 5`) |
| Pattern | Email, Phone, URL, AlphaNumeric, Numeric, Regex, etc. |
| Required | Value must be non-empty |

Validation order: Range → Expression → Pattern → Required

**Validation Type:**
- `Warning` — shows message but still generates the report
- `Error` — shows message and blocks report generation

---

## System Variables in Microvellum Reports

Variables seen in real Microvellum reports:

| Variable | Type | Used For |
|---|---|---|
| `strLeftFEVar` | String | Stores Left Finished End prompt value |
| `strRightFEVar` | String | Stores Right Finished End prompt value |
| `intRunningTotalSheets` | Integer | Running count of placed sheets |
| `KitAvantech` | Custom Function | Maps Avantech drawer kit names |
| `SetSurplus_CM` | Custom Function | Sets surplus value from prompt |
