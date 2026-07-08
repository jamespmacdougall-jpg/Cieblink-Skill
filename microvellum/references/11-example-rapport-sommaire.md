# Example Report: Rapport Sommaire Complet V1.5

This file documents the structure of a real Microvellum work order summary report.
Use this as a reference when building or troubleshooting similar summary-style reports.

---

## Report Overview

**Name:** Rapport Sommaire Complet V1.5
**Language:** French (bilingual expressions using `Microvellum.Globalization.CultureStrings`)
**Type:** Multi-section summary report — lists products per work order, grouped by project/room,
with material, edgebanding, and hardware totals per batch.
**Pages:** 2 — `Page1` (main report) + `subReport_1` (landscape sub-page, 1.38" wide)

---

## Data Sources Used

| Data Source | Table | Purpose |
|---|---|---|
| `Products` | Products | One row per cabinet/product in the work order |
| `ProductsPrompts` | ProductsPrompts | Prompts (custom fields) attached to each product |
| `PlacedSheets` | PlacedSheets | Sheet material used in the optimization/cut list |
| `Edgebanding` | Edgebanding | Edgebanding material totals |
| `Hardware` | Hardware | Hardware item totals |
| `OptimizationResults` | WorkOrderBatches | Batch info (name, grouping) |

### Data Relation
- `Products` → `ProductsPrompts` via relation `Products-ProductsPrompts`
  (links prompts to their parent product row)

---

## Band Structure (Page1)

Listed in logical render order:

| Band | Type | Data Source | Purpose |
|---|---|---|---|
| `PageHeaderBand2` | Page Header | — | Page header (report title, work order info) |
| `GroupHeaderBand6` | Group Header | `Products.Projects.Name` | Groups by Project name |
| `GroupHeaderBand8` | Group Header | `ProductsPrompts.Products.ProductSpecGroupName` | Groups by Spec Group (cabinet type) |
| `GroupHeaderBand5` | Group Header | `Products.RoomName` | Groups by Room name |
| `GroupHeaderBand2` | Group Header | `{decimal.parse(Products.ItemNumber)}` | Groups by Item Number |
| `DataBand1` | DataBand | `Products` | One row per product — shows item#, qty, name, dimensions |
| `DataBand2` | DataBand | `ProductsPrompts` | Reads prompt values (Left/Right Finished End) |
| `DataBand3` | DataBand | `ProductsPrompts` | Additional prompt reading (same BeforePrintEvent logic) |
| `DataBand4` | DataBand | `ProductsPrompts` | Additional prompt reading |
| `DataBand5` | DataBand | `ProductsPrompts` | Additional prompt reading |
| `DataBand7` | DataBand | `ProductsPrompts` | Additional prompt reading |
| `DataBand6` | DataBand | `ProductsPrompts` | Additional prompt reading |
| `DataBand8` | DataBand | `ProductsPrompts` | Additional prompt reading |
| `GroupHeaderBand3` | Group Header | `{PlacedSheets.Name}` | Groups sheet material by name |
| `GroupHeaderBand7` | Group Header | `{PlacedSheets.Width}` | Groups by sheet width |
| `GroupHeaderBand4` | Group Header | `{PlacedSheets.Length}` | Groups by sheet length |
| `GroupHeaderBand1` | Group Header | `{Edgebanding.Name}` | Groups edgebanding by name |
| `FooterBand1` | Footer | — | Section footer |
| `GroupFooterBand3` | Group Footer | — | Work order totals section |
| `GroupFooterBand1` | Group Footer | — | Edgebanding totals |
| `GroupFooterBand2` | Group Footer | — | Hardware totals |
| `PageFooterBand1` | Page Footer | — | Page footer (page number, "Powered by Microvellum") |

---

## Key Expressions Used

### Header / Identification
```
{Products.WorkOrderName}          — Work order name
{Products.Projects.Name}          — Project name
{OptimizationResults.WorkOrderBatches.Name}  — Batch name
```

### Product List (DataBand1)
```
{Products.ItemNumber}             — Item number
{Products.Quantity}               — Quantity
{Products.Name}                   — Product name
{Products.Comments}               — Comments
{MVValueFormat(Products.Height)}  — Height (formatted per unit settings)
{MVValueFormat(Products.Depth)}   — Depth
{MVValueFormat(Products.Width)}   — Width
{Products.ProductSpecGroupName}   — Spec group name
```

### Totals (GroupFooterBand3)
```
{Sum(Products.Quantity)}
{CountDistinct(Projects.Name)}
{CountDistinct(Products.RoomName)}
{Microvellum.Globalization.CultureStrings.TOTALPRODUCTS}:
{Microvellum.Globalization.CultureStrings.TOTALPROJECTS}:
{Microvellum.Globalization.CultureStrings.TOTALROOMS}:
```

### Sheet Material (PlacedSheets section)
```
{PlacedSheets.Name}
{MVValueFormat(PlacedSheets.Width)} x {MVValueFormat(PlacedSheets.Length)}
{IIF(MVGetConvertToMetric = "yes",
     IIF(MVGetUnitType = "imperial", (PlacedSheets.Thickness * 25.4), PlacedSheets.Thickness),
     PlacedSheets.Thickness)}
{intRunningTotalSheets}           — Running total of sheet count (managed via BeforePrintEvent)
```

### Edgebanding (Edgebanding section)
```
{Edgebanding.Name}
{IIF(MVGetUnitType() = "imperial",
     Microvellum.Globalization.Culturestrings.LINFT,
     Microvellum.Globalization.Culturestrings.LINMETERS)} - {MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}

-- With 4" trim + 5% waste factor:
{IIF(MVGetUnitType() = "imperial",
     Microvellum.Globalization.Culturestrings.LINFT,
     Microvellum.Globalization.Culturestrings.LINMETERS)} - {MVLinealUnitsDisplay(Sum(Edgebanding.Quantity + 4) * 1.05)}

{IIF(MVGetConvertToMetric = "yes",
     IIF(MVGetUnitType = "imperial", (Edgebanding.Thickness * 25.4), Edgebanding.Thickness),
     Edgebanding.Thickness)}
```

### Hardware (Hardware section)
```
-- Custom display: maps Avantech drawer side kits to kit name or individual name
{IIF(Hardware.Name like "Côté de tiroir Avantech YOU*" AND NOT Hardware.Name like "*seul*",
     KitAvantech(Hardware.Name, 1),
     Hardware.Name)}

-- Comments/description field with kit logic:
{IIF(Hardware.Name like "Côté de tiroir Avantech YOU*",
     KitAvantech(Hardware.Name, 2),
     Hardware.Comments3)}

{Sum(Hardware.TotalQuantity)}
```

### Page Footer
```
{PageNofMThrough}    — "Page 1 of 5" style
"Powered by Microvellum"
```

---

## Grouping Summary

The report groups products in this hierarchy (outermost → innermost):

1. **Project Name** (`Products.Projects.Name`)
2. **Spec Group** (`ProductsPrompts.Products.ProductSpecGroupName`)
3. **Room Name** (`Products.RoomName`)
4. **Item Number** (`decimal.parse(Products.ItemNumber)`) — numeric sort

Then separately, material totals group by:
- Sheet material: **Sheet Name** → **Width** → **Length**
- Edgebanding: **Edgebanding Name**
- Hardware: **Hardware Name**

---

## BeforePrintEvent Scripts

### On GroupHeaderBand (initialization)
```vb
strLeftFEVar = "0"
strRightFEVAr = "0"
```
Resets finished-end variables at the start of each product group.

### On DataBand2–DataBand8 (reading prompts)
```vb
If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
ElseIf ProductsPrompts.Prompts.Name = "Right_Finished_End" Then
    strRightFEVar = ProductsPrompts.Prompts.Value
End If
```
Multiple DataBands all run this same logic — iterating through prompts to capture
Left and Right finished end values for display on the product row.

### Running Sheet Total
```vb
' On reset band:
intRunningTotalSheets = 0

' On each PlacedSheets DataBand row:
intRunningTotalSheets += PlacedSheets.Quantity
```

---

## Filters

### Products DataBand filter
```
{Decimal.Parse(Products.ItemNumber)}    — filters to numeric item numbers only
```

### Hardware DataBand filters (7 filters)
Uses expression-based filters — full values encoded in XML but include IIF conditions
checking `Hardware.Name` patterns (e.g. Avantech kit filtering).

---

## Sub Reports

The report contains **5 sub-reports** (by GUID):
- `SubReport1` — linked to `subReport_1` page (landscape, narrow — likely a label or sidebar)
- `SubReport2` — embedded in a GroupHeaderBand
- 3 additional sub-reports for other sections

The `subReport_1` page is **landscape orientation**, **1.38" wide × 11.69" tall** —
this is a very narrow page, suggesting it may be a vertical sidebar or label strip.

---

## Unit/Metric Handling Pattern

This report consistently uses this pattern for metric conversion:
```
IIF(MVGetConvertToMetric = "yes",
    IIF(MVGetUnitType = "imperial",
        (value * 25.4),   -- convert inches to mm
        value),           -- already metric
    value)                -- no conversion requested
```

And for lineal display:
```
MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))
MVValueFormat(Products.Width)
```
These are Microvellum helper functions that format numbers per the active unit setting.

---

## Custom Functions Referenced

| Function | Purpose |
|---|---|
| `MVValueFormat(value)` | Formats a dimension value per current unit settings |
| `MVLinealUnitsDisplay(value)` | Formats a linear measurement per current unit settings |
| `MVGetUnitType()` | Returns `"imperial"` or `"metric"` |
| `MVGetConvertToMetric` | Returns `"yes"` if metric conversion is active |
| `MVGetNumberFormat()` | Returns current number format setting |
| `KitAvantech(name, index)` | Custom function — maps Avantech drawer kit names (1=display name, 2=description) |
| `SetSurplus_CM(value)` | Custom function — sets surplus value from a prompt |
| `Microvellum.BusinessManagement.Reports.clsReport.EdgebandPositionMV(...)` | Assembly function for edgeband position display |

---

## Notes

- The report is **bilingual-ready** via `Microvellum.Globalization.CultureStrings` — labels
  like TOTALPRODUCTS, TOTALPROJECTS, LINFT, LINMETERS resolve to the active language.
- Multiple DataBands reading `ProductsPrompts` is a common pattern when you need to extract
  specific named prompts — each band iterates all prompts but only captures the one it cares about
  using the `BeforePrintEvent` VB script.
- The `KitAvantech` custom function is shop-specific — it would need to be present in the
  report's code section or a referenced assembly for this report to work on another system.

---

## Real Work Order Example: 2596_Ladouceur

This section documents what the report looks like when run against an actual work order,
cross-referencing the rendered PDF output with the raw data in the work order `.sdf` file.

### Work Order Identity
| Field | Value |
|---|---|
| Work Order Name | `2596_Ladouceur` |
| Project Name | `2596_Ladouceur` |
| Batch Name | `2596_Ladouceur` |
| Room | `R1 CUISINE_SLAB_VT02 blanc` |
| Spec Group (color/finish) | `312SM_cuisinette` |
| CNC Machine | Thermwood |
| Data Path | `X:\Microvellum Data\Trudeau V67\Work Orders\2596_Ladouceur\` |

### Product List (as rendered on Page 1)

| Item # | Qty | Product Name | Comments | Color/Spec | Larg. | Haut. | Prof. | PGA | PDR | Côté Fini |
|---|---|---|---|---|---|---|---|---|---|---|
| 1.00 | 1 | Filler | Tape 4C / Grain Vertical | 312SM_cuisinette | 6 | 30.75 | 0 | | | |
| 2.00 | 1 | BE 1PD 1T | // / +Fausse Facade | 312SM_cuisinette | 17.625 | 35.5 | 23.5 | D | | G |
| 3.00 | 1 | Dessus Cellier | | 312SM_cuisinette | 25.5 | 23.5 | 0 | | | |
| 4.00 | 1 | B 2P 1T | AVT Blanc-101-550 // | 312SM_cuisinette | 30 | 35.5 | 23.5 | | | D |
| 5.00 | 1 | B 2T | AVT Blanc-187-550 // 187-550 // | 312SM_cuisinette | 20 | 27 | 23.5 | | | |
| 6.00 | 1 | B 2T | AVT Blanc-187-550 // 187-550 // | 312SM_cuisinette | 20 | 27 | 23.5 | | | |
| 7.00 | 1 | B 2P 1T | AVT Blanc-101-550 // | 312SM_cuisinette | 28 | 35.5 | 23.5 | | | G |
| 8.00 | 2 | Plinthe | Tape 2C | 312SM_cuisinette | 95 | 6 | 0 | | | |
| 9.00 | 1 | HH 1PR | +Fond fini / +Fond Retrait 5 1/2'' / +Penture Seulement / Hotte Encastré... | 312SM_cuisinette | 47.875 | 33 | 23.375 | G | | D |
| 10.00 | 1 | H 1PG | +Fond fini / +K-Push-Sect1 | 312SM_cuisinette | 6 | 33 | 18 | G | | G |
| 11.00 | 1 | H 1PD | +Fond fini / +K-Push-Sect1 | 312SM_cuisinette | 6 | 33 | 18 | D | | D |

**Total Products: 12** (note: Qty 2 on Plinthe counts as 2 toward total)
**Total Projects: 1 | Total Rooms: 1**

> **Observation:** The Comments field displays HTML `<br>` tags from the database as line breaks
> in the rendered report — this means the Text component has `AllowHtmlTags=True`.
> Long multi-line comments (like Item 9 - Hotte Encastré) grow the row height because
> `CanGrow=True` is set on those text components.

### Sheet Material (Qté Total de Matériel Par Batch)

| Qty | Sheet Name | Thickness | Sheet Dimensions | Notes |
|---|---|---|---|---|
| 4 | 312SM_2C_0.625_MDF | 0.64" | 48 x 97 | 1X GARAGE + À COMM. 3X 48'' X 110'' |
| 4 | 555D_2C_0.625_PC | 0.64" | 61 x 97 | |

> **Observation:** The "Notes" column (showing "1X GARAGE + À COMM. 3X 48'' X 110''") comes
> from a prompt or comment field on the sheet/material, not from a standard PlacedSheets column.
> This is likely stored in the sheet's comment or a custom field in OptimizationResults.

> **CNC files observed in data:** Parts are output as `.cnc` files to material-named subfolders
> (e.g. `Thermwood\312SM_2C_0_625_MDF\1001.cnc`). Sheet size is embedded in the filename path
> (e.g. `555D_2C_0_625_PC\1009.cnc` with `61x97` nearby in data).

### Edgebanding Totals (Totaux Edge)

| Edgebanding Name | Thickness | Actual Lin. Ft. | Trim 4 in. + 5% |
|---|---|---|---|
| PVC 555D_0.5mm | 0.018" | 20' 4" | 24' 10" |
| PVC VT02_0.5mm | 0.018" | 134' 11" | 165' 5" |
| PVC VT02_1mm | 0.04" | 95' 5" | 121' 2" |

> **Formula confirmation:** The "Trim 4 in. plus 5%" column uses:
> `MVLinealUnitsDisplay(Sum(Edgebanding.Quantity + 4) * 1.05)`
> This adds 4 inches per piece then applies 5% waste — confirmed by comparing actual vs trim values.

### Hardware Totals (Totaux Quincaillerie)

| Qty | Hardware Name | Code |
|---|---|---|
| 29 | Support à tablette en métal - Longueur 10 mm Nickel | 2291180 |
| 17 | Charnière Clip Top Blumotion 110º | 71B358180 |
| 2 | Kit Avantech YOU blanc 550 x 101 | *(no code shown)* |
| 4 | Kit Avantech YOU blanc 550 x 187 | *(no code shown)* |
| 30 | Coussinnets de Portes | BP032711 |
| 2 | K PUSH | 11836906 |
| 14 | Niveleur pliant réglable 90-190mm à visser | 40027190 |
| 17 | Plaque de Montage Vis Euro prémonté monopièce 0mm | 173L810180 |
| 12 | Poignée Rebord 96 mm | BP989880170 |

> **KitAvantech function confirmed:** The Avantech drawer kits (101-550 and 187-550) appear
> in product comments as raw names (e.g. "AVT Blanc-101-550 //") but are displayed in the
> hardware section as consolidated kit names ("Kit Avantech YOU blanc 550 x 101").
> The `KitAvantech(Hardware.Name, 1)` call transforms the raw hardware name into the
> kit display name, and `KitAvantech(Hardware.Name, 2)` provides the description/code.
> Note that Kit Avantech items show **no code** in the Code column — this is by design,
> as the second argument returns a description, not a vendor code.

### Report Layout Observations from PDF

- **Header (Page Header):** Company logo (ProductsPro / Armoires Trudeau) top-right,
  Report title "Rapport Sommaire" top-left, Project/WO/Batch info below title,
  "DIAMÈTRE COUTEAU 302: 0" in a bordered box top-right (router bit diameter prompt).
- **Notes Spéciales section:** Appears at top of page 1, below header — shows prompt values
  labeled "Notes Spéciales". In this WO: `312SM_cui   Rien` (truncated spec group + "Nothing").
- **Product table header row:** Shows column labels — Item #, Quantité, Produit, Commentaire,
  Couleur, Larg., Haut., Prof., PGA, PDR, Côté Fini.
- **Room grouping header:** Bold/underlined "Nom de la Pièce: R1 CUISINE_SLAB_VT02 blanc"
  spans the full width as a group header band above the product rows.
- **Work Order Totals section:** Dark background (near-black fill) with white text —
  "Totaux du Work Order" as section title, then counts on same row.
- **Sheet material section:** Each sheet material gets its own row with Qty, Name, Thickness,
  Sheet Dimensions, and optional notes.
- **Edgebanding section header:** "Totaux Edge" label with "Actual Lineal Feet" and
  "Trim 4 in. plus 5%" as two separate column headers.
- **Hardware section:** "Totaux Quincaillerie" header with "Code" column header right-aligned.
- **Page Footer:** "Powered by Microvellum" left, "Page 1 of 2" center, date right.
- **Page 2:** Continues hardware list only — no repeated header info for materials/edgebanding.

### Data Path / File Structure Observed
```
X:\Microvellum Data\Trudeau V67\Work Orders\
  └── 2596_Ladouceur\
      └── 2596_Ladouceur\
          └── Thermwood\
              ├── 312SM_2C_0_625_MDF\
              │   ├── 1001.cnc
              │   ├── 1003.cnc
              │   ├── 1005.cnc
              │   └── 1007.cnc
              └── 555D_2C_0_625_PC\
                  ├── 1009.cnc  (61x97)
                  ├── 1011.cnc
                  ├── 1013.cnc
                  ├── 1015.cnc
                  └── 1017.cnc
```
CNC files are named with part numbers (1001, 1003...) and organized by sheet material.
Sheet dimensions appear embedded near the file references in the data (e.g. `61x97`).
