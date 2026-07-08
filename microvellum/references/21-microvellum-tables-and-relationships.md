# Microvellum Table Relationships & Field Reference

Source: Analysis of 100+ real Microvellum reports from production export file.
This documents the actual tables, fields, and relations used across the full report library.

---

## Complete Relationship Map

### Core Hierarchy (most important)

```
Projects
  └── Products (via Projects-Products)
        ├── ProductsPrompts (via Products-ProductsPrompts)  ← EAV prompts
        ├── Parts (via Products-Parts)                      ← Cut parts
        │     ├── Subassemblies (via Parts-Subassemblies)  ← Sub-assembly parts belong to
        │     ├── Sheets (via Parts_Sheets)                 ← Sheet material for this part
        │     ├── Edgebanding (via Parts_Edgebanding)       ← Edge on this part
        │     ├── DrillsHorizontal (via Parts_DrillsHorizontal)
        │     ├── DrillsVertical (via Parts_DrillsVertical)
        │     ├── Routes (via Parts_Routes)
        │     └── OptimizationResults (via Parts_OptimizationResults)
        ├── Subassemblies (via Products-Subassemblies)      ← Sub-assemblies of product
        │     ├── Parts (via Subassemblies-Parts)           ← Parts within sub-assembly
        │     └── ProductsPrompts (via Subassemblies-ProductsPrompts)
        ├── Hardware (via Products-Hardware / Products_Hardware)
        └── FaceFrameImages (via Products-FaceFrameImages)
              └── FaceFrameImagesParts (via FaceFrameImages-FaceFrameImagesParts)

WorkOrderBatches
  ├── PlacedSheets (via WorkOrderBatches-PlacedSheets)      ← Optimized sheet layout
  │     └── OptimizationResults (via PlacedSheets-OptimizationResults)
  │           └── Parts (via Parts_OptimizationResults)     ← Parts on this sheet
  └── OptimizationResults (via WorkOrderBatches_OptimizationResults)
```

---

## All Confirmed Relations (from real reports)

| Relation Name | Parent Table | Child Table | Used In |
|---|---|---|---|
| `Products-ProductsPrompts` | Products | ProductsPrompts | Summary, Detail reports (72x) |
| `Products-Parts` | Products | Parts | Cut lists, detail reports (16x) |
| `Products_Parts` | Products | Parts | Cut lists (alternate name, 6x) |
| `Products-Subassemblies` | Products | Subassemblies | Subassembly reports (4x) |
| `Products_Subassemblies` | Products | Subassemblies | Subassembly reports |
| `Products-Hardware` | Products | Hardware | Hardware reports |
| `Products_Hardware` | Products | Hardware | Hardware reports (6x) |
| `Products-FaceFrameImages` | Products | FaceFrameImages | Face frame reports (8x) |
| `Projects-Products` | Projects | Products | Project-level grouping (6x) |
| `Projects_Products` | Projects | Products | Project-level grouping |
| `PlacedSheets-OptimizationResults` | PlacedSheets | OptimizationResults | Nesting/cut reports (10x) |
| `Subassemblies-Parts` | Subassemblies | Parts | Subassembly parts reports (3x) |
| `Subassemblies-ProductsPrompts` | Subassemblies | ProductsPrompts | Subassembly prompts (4x) |
| `Parts_DrillsHorizontal` | Parts | DrillsHorizontal | P2P/drilling reports (4x) |
| `Parts_DrillsVertical` | Parts | DrillsVertical | P2P/drilling reports (4x) |
| `Parts_Edgebanding` | Parts | Edgebanding | Edgeband detail reports (4x) |
| `Parts_Routes` | Parts | Routes | Processing/routing reports (4x) |
| `Parts_Sheets` | Parts | Sheets | Sheet material reports (4x) |
| `FaceFrameImages-FaceFrameImagesParts` | FaceFrameImages | FaceFrameImagesParts | Face frame reports (3x) |
| `Materials-Sheets` | Materials | Sheets | Sheet stock reports (1x) |
| `OptimizationResults-Parts` | OptimizationResults | Parts | Cut reports (via OR) |
| `WorkOrderBatches-PlacedSheets` | WorkOrderBatches | PlacedSheets | Batch/nesting reports |
| `loc-prod` | Locations | Products | Location-based reports (4x) |
| `ProductCosts-Products` | ProductCosts | Products | Cost reports (1x) |
| `ProductPrices-Products` | ProductPrices | Products | Pricing reports (1x) |
| `Projects-ProjectProperties` | Projects | ProjectProperties | Project property reports |
| `SpecGroups-CutPartsFiles` | SpecificationGroups | CutPartsFiles | Spec group file reports |

---

## Parts Table — Confirmed Fields

The most referenced child table in the library (93x as DataSource).

| Field | Description | Example Expression |
|---|---|---|
| `Name` | Part name | `{Parts.Name}`, `{ToUpperCase(Parts.Name)}` |
| `Width` | Finished width | `{MVValueFormat(Parts.Width)}` |
| `Length` | Finished length | `{Parts.Length}`, `{DecimalToFrac(Parts.Length)}` |
| `CutPartWidth` | Cut width (with oversize) | `{MVValueFormat(Parts.CutPartWidth)}` |
| `CutPartLength` | Cut length (with oversize) | `{Parts.CutPartLength}` |
| `MaterialThickness` | Material thickness | `{MVThicknessFormat(Parts.MaterialThickness)}` |
| `MaterialName` | Material name | `{Parts.MaterialName}`, `{ToUpperCase(Parts.MaterialName)}` |
| `TotalQuantity` | Total qty across all products | `{Parts.TotalQuantity}`, `{Sum(Parts.TotalQuantity)}` |
| `Quantity` | Qty per product | `{Parts.Quantity}` |
| `EdgeNameTop` | Top edge material name | `{Parts.EdgeNameTop}` |
| `EdgeNameBottom` | Bottom edge material name | `{Parts.EdgeNameBottom}` |
| `EdgeNameLeft` | Left edge material name | `{Parts.EdgeNameLeft}` |
| `EdgeNameRight` | Right edge material name | `{Parts.EdgeNameRight}` |
| `Comments` | Part comments | `{Parts.Comments}` |
| `Comments1` | Additional comments 1 | `{Parts.Comments1}` |
| `Comments2` | Additional comments 2 | `{Parts.Comments2}` |
| `FileName` | CNC program filename | `{Parts.FileName}` |
| `Index` | Part index within product | `{Parts.Index+1}` |
| `MachinePoint` | Machining indicator | `{IIF(Parts.WMFStream IS NOTHING, "", Parts.MachinePoint)}` |
| `WMFStream` | Machining data stream (null = no machining) | `{IIF(Parts.WMFStream IS NOTHING, "No Machining", "")}` |
| `BoardFtCal` | Board feet calculation | `{Parts.BoardFtCal}` |
| `WasteFactor` | Waste factor multiplier | `{Parts.WasteFactor * 100}%` |
| `MarkUp` | Markup percentage | `{Parts.MarkUp * 100}%` |
| `MaterialLaborValue` | Material labor value | `{Parts.MaterialLaborValue}` |
| `AdjustedCutPartWidth` | Adjusted cut width (can be null) | `{IIF(Parts.AdjustedCutPartWidth = Nothing, ...)}` |
| `AdjustedCutPartLength` | Adjusted cut length (can be null) | — |
| `Rotated` | Whether part is rotated | `{IIF(Parts.Rotated = "FALSE", "Cut Length", "Cut Width")}` |
| `MaterialType` | Material type code (2 = sheet) | `{IIF(Parts.MaterialType = 2, ...)}` |
| `LinkIDProduct` | Foreign key to Products | — |
| `decMaterialCost` | Material cost | `{Round(Sum(Parts.decMaterialCost),2)}` |
| `decMaterialMarkupCost` | Material cost with markup | `{Round(Sum(Parts.decMaterialMarkupCost),2)}` |
| `decMaterialSheetCost` | Sheet material cost | `{Round(Sum(Parts.decMaterialSheetCost),2)}` |
| `decPartArea` | Part area | `{Sum(Parts.decPartArea)}` |
| `decPartAreaCutting` | Part area for cutting | `{Sum(Parts.decPartAreaCutting)}` |
| `decVendorCost` | Vendor cost | `{Round(Parts.decVendorCost,4)}` |

### Parts — Navigating to Parent/Related Tables

```
{Parts.Products.ItemNumber}           — product item number for this part
{Parts.Products.Name}                 — product name
{Parts.Products.RoomName}             — room this product belongs to
{Parts.Products.Projects.Name}        — project name (2 levels up)
{Parts.Products.Comments}             — product comments
{Parts.Products.Quantity}             — product quantity
{Parts.Subassemblies.Quantity}        — sub-assembly quantity (if part is in a sub)
{Parts.Subassemblies.Name}            — sub-assembly name
{Parts.Sheets.Width}                  — sheet width for this part's material
{Parts.Sheets.Length}                 — sheet length
{Parts.Sheets.MarkUp * 100}%          — sheet markup
```

---

## Subassemblies Table — Confirmed Fields

| Field | Description | Example Expression |
|---|---|---|
| `Name` | Sub-assembly name | `{Subassemblies.Name}` |
| `Width` | Width | `{MVValueFormat(Subassemblies.Width)}` |
| `Height` | Height | `{MVValueFormat(Subassemblies.Height)}` |
| `Depth` | Depth | `{MVValueFormat(Subassemblies.Depth)}` |
| `Quantity` | Quantity per product | `{Subassemblies.Quantity}` |
| `Comments` | Comments | `{Subassemblies.Comments}` |
| `LinkIDParentProduct` | FK to parent product | `{ht(Subassemblies.LinkIDParentProduct)}` |
| `SubAssReportSubAss` | Related sub-assembly report data | `{Subassemblies.SubAssReportSubAss.texte_percage_porte}` |

### Subassemblies — Navigating to Parent/Related Tables
```
{Subassemblies.Products.ItemNumber}   — product item number
{Subassemblies.Products.Name}         — product name
{Subassemblies.Products.RoomName}     — room name
{Subassemblies.Products.Quantity}     — product quantity
```

### Quantity Calculation Pattern (Subassemblies)
```
{Sum(DataSubassemblies, Subassemblies.Quantity) * Products.Quantity}
```
This multiplies sub-assembly qty by the product qty to get total sub-assemblies across all products.

### Part Quantity Through Subassembly (3-level)
```
{(Sum(Parts.Quantity)) * Parts.Subassemblies.Quantity * Products.Quantity}
```
Parts per sub-assembly × sub-assemblies per product × product quantity = total parts.

---

## OptimizationResults Table — Confirmed Fields

OptimizationResults is the cut layout table — one row per part placement on a sheet.

| Field | Description | Example Expression |
|---|---|---|
| `Index` | Part placement index on sheet | `{OptimizationResults.Index}` |
| `Name` | Part name at time of optimization | `{OptimizationResults.Name}` |
| `Length` | Optimized length | `{OptimizationResults.Length}` |
| `Width` | Optimized width | `{OptimizationResults.Width}` |
| `IsScrap` | True if this is a scrap piece | `{IIF(OptimizationResults.IsScrap = False, "Part", "Scrap")}` |
| `ScrapName` | Scrap piece name (Nothing if not scrap) | `{IIF(OptimizationResults.ScrapName = Nothing, ...)}` |
| `Type` | Optimization type | `{OptimizationResults.Type}` |
| `PartQtyIndex` | Quantity index for multi-quantity parts | `{IIF(OptimizationResults.PartQtyIndex = 1, "", OptimizationResults.PartQtyIndex)}` |
| `OptimizedQuantity` | Quantity placed in this optimization | `{Sum(OptimizationResults.OptimizedQuantity)}` |
| `OptimizerRotated` | True if part was rotated for fit | `{IIF(OptimizationResults.OptimizerRotated, "R", "N")}` |
| `LinkID` | Unique ID | `{Right(OptimizationResults.Sheets.LinkID,5)}` |
| `EBTopRotated` | Top edge applied (accounting for rotation) | `{OptimizationResults.EBTopRotated}` |
| `EBBottomRotated` | Bottom edge | `{OptimizationResults.EBBottomRotated}` |
| `EBLeftRotated` | Left edge | `{OptimizationResults.EBLeftRotated}` |
| `EBRightRotated` | Right edge | `{OptimizationResults.EBRightRotated}` |
| `EdgeBoreTopRotated` | Top edge bore (with * for bored) | `{Replace(OptimizationResults.EdgeBoreTopRotated, "*", "")}` |
| `EdgeBoreBottomRotated` | Bottom edge bore | — |
| `EdgeBoreLeftRotated` | Left edge bore | — |
| `EdgeBoreRightRotated` | Right edge bore | — |
| `Face5FileName` | CNC face 5 program filename | `{OptimizationResults.Face5FileName}` |
| `Face5Barcode` | Face 5 barcode | `{OptimizationResults.Face5Barcode}` |
| `Face6Barcode` | Face 6 barcode (Nothing if no face 6) | `{IIF(OptimizationResults.Face6Barcode = Nothing, "", "Face 6")}` |
| `Face6FileName` | Face 6 CNC program filename | `{OptimizationResults.Face6FileName}` |
| `WMFStream` | Machining data (null = no machining) | `{IIF(OptimizationResults.WMFStream Is Nothing, "No Machining", "")}` |
| `WMFStreamFace6` | Face 6 machining data | `{IIF(OptimizationResults.WMFStreamFace6 Is Nothing, "No Face 6", "")}` |

### OptimizationResults — Navigating to Related Tables
```
{OptimizationResults.Parts.Name}                    — part name
{OptimizationResults.Parts.Products.ItemNumber}     — product item number (3 levels)
{OptimizationResults.Parts.Products.Name}           — product name
{OptimizationResults.Parts.Products.Projects.JobDescription} — project job description
{OptimizationResults.Parts.MaterialName}            — material name
{OptimizationResults.Parts.MaterialThickness}       — thickness
{OptimizationResults.Parts.TotalQuantity}           — total part qty
{OptimizationResults.Parts.Comments1}               — part comments
{OptimizationResults.PlacedSheets.Index}            — sheet index
{OptimizationResults.PlacedSheets.WorkOrderBatches.Name} — batch name (3 levels)
{OptimizationResults.ProcessingStations.Name}       — processing station name
{OptimizationResults.WorkOrderBatches.Name}         — work order batch name
{OptimizationResults.FactorySheets.Name}            — factory sheet name
{OptimizationResults.Sheets.LinkID}                 — sheet link ID
```

---

## PlacedSheets Table — Confirmed Fields

| Field | Description | Example Expression |
|---|---|---|
| `Name` | Sheet material name | `{PlacedSheets.Name}` |
| `Width` | Sheet width | `{MVValueFormat(PlacedSheets.Width)}` |
| `Length` | Sheet length | `{MVValueFormat(PlacedSheets.Length)}` |
| `Thickness` | Sheet thickness | `{MVThicknessFormat(PlacedSheets.Thickness)}` |
| `Quantity` | Sheets used | `{PlacedSheets.Quantity}`, `{Sum(PlacedSheets.Quantity)}` |
| `Index` | Sheet index in batch | `{PlacedSheets.Index}` |
| `FileName` | Optimizer output filename (face 5) | `{PlacedSheets.FileName}` |
| `Face6FileName` | Face 6 program filename | `{PlacedSheets.Face6FileName}` |
| `BarCode` | Sheet barcode | `{PlacedSheets.BarCode}` |
| `Face6BarCode` | Face 6 barcode | `{PlacedSheets.Face6BarCode}` |
| `Grain` | Grain direction | `{SheetGrainDirection(PlacedSheets.Grain)}` |

### PlacedSheets — Navigating to Related Tables
```
{PlacedSheets.WorkOrderBatches.Name}              — batch name
{PlacedSheets.Materials.Code}                     — material code
{PlacedSheets.ProcessingStations.Name}            — processing station
{PlacedSheets.MaterialStorageLocations.Name}      — storage location
{MVLocationName(PlacedSheets.MaterialStorageLocations.Name)}  — formatted location name
{Microvellum.Globalization.CultureStrings.BATCH} - {PlacedSheets.WorkOrderBatches.Name}
```

---

## Hardware Table — Confirmed Fields

| Field | Description | Example Expression |
|---|---|---|
| `Name` | Hardware name | `{Hardware.Name}` |
| `Code` | Vendor/item code | `{IIF(Hardware.Code = "0", "", Hardware.Code)}` |
| `TotalQuantity` | Total quantity | `{Hardware.TotalQuantity}`, `{Sum(Hardware.TotalQuantity)}` |
| `Comments3` | Description/comments | `{Hardware.Comments3}` |
| `Width` | Width dimension | `{MVValueFormat(Hardware.Width)}` |
| `Height` | Height dimension | `{MVValueFormat(Hardware.Height)}` |
| `Depth` | Depth dimension | `{MVValueFormat(Hardware.Depth)}` |
| `UnitType` | Unit type (3 = lineal) | `{IIF(Hardware.UnitType=3, "lin ft", "each")}` |
| `WasteFactor` | Waste factor | `{Hardware.WasteFactor * 100}%` |
| `MarkUp` | Markup | `{Hardware.MarkUp * 100}%` |
| `MaterialLaborValue` | Material labor value | `{Hardware.MaterialLaborValue}` |
| `MaterialXData2` | Extended data field 2 | `{Hardware.MaterialXData2}` |
| `VendorCost` | Vendor cost | `{Round(Hardware.VendorCost / (1 + Hardware.Markup) / (1 + Hardware.WasteFactor),4)}` |
| `decHardwareCost` | Calculated hardware cost | `{Round(Sum(Hardware.decHardwareCost),2)}` |
| `decHardwareMarkupCost` | Cost with markup | `{Round(Sum(Hardware.decHardwareMarkupCost),2)}` |
| `decHardwareQty` | Calculated quantity | `{Round(Sum(Hardware.decHardwareQty),2)}` |

### Hardware — Navigating to Parent
```
{Hardware.Products.RoomName}    — room this hardware belongs to
{Hardware.Products.Quantity}    — product quantity
{Hardware.Parts.CutPartLength}  — related part cut length
```

---

## Edgebanding Table — Confirmed Fields

| Field | Description | Example Expression |
|---|---|---|
| `Name` | Edge material name | `{Edgebanding.Name}` |
| `Quantity` | Total linear quantity | `{Sum(Edgebanding.Quantity)}` |
| `Thickness` | Edge thickness | `{IIF(MVGetConvertToMetric = "yes", ...Edgebanding.Thickness * 25.4...)}` |
| `Comments` | Comments | `{Edgebanding.Comments}` |
| `WasteFactor` | Waste factor | `{Edgebanding.WasteFactor * 100}%` |
| `MarkUp` | Markup | `{Edgebanding.MarkUp * 100}%` |
| `decEdgebandingCost` | Edgebanding cost | `{Round(Sum(Edgebanding.decEdgebandingCost),2)}` |
| `decEdgebandingMarkupCost` | Cost with markup | `{Round(Sum(Edgebanding.decEdgebandingMarkupCost),2)}` |
| `decEdgebandVendorCost` | Vendor cost | `{Round(Edgebanding.decEdgebandVendorCost,4)}` |

### Edgebanding — Navigating to Parent
```
{Edgebanding.Parts.Name}    — part this edge belongs to
```

---

## Frequently Used Multi-Level Navigation Patterns

```
-- Part → Product → Project (3 levels)
{Parts.Products.Projects.Name}

-- OptimizationResult → Part → Product (3 levels)
{OptimizationResults.Parts.Products.ItemNumber}
{OptimizationResults.Parts.Products.Name}

-- OptimizationResult → PlacedSheets → WorkOrderBatches (3 levels)
{OptimizationResults.PlacedSheets.WorkOrderBatches.Name}

-- Part item label composite
{"#" & Parts.Products.ItemNumber & " -" & Parts.Products.Name}

-- Subassembly full dimension string
{Microvellum.Globalization.CultureStrings.WIDTHFIRSTLETTER} {MVValueFormat(Subassemblies.Width)}
  x {Microvellum.Globalization.CultureStrings.HEIGHTFIRSTLETTER} {MVValueFormat(Subassemblies.Height)}
  x {Microvellum.Globalization.CultureStrings.DEPTHFIRSTLETTER} {MVValueFormat(Subassemblies.Depth)}

-- Part quantity through 3 levels
{(Sum(Parts.Quantity)) * Parts.Subassemblies.Quantity * Products.Quantity}

-- Part area calculation
{Sum(Decimal.Parse(MVPartArea(Parts.Width, Parts.Length, Parts.TotalQuantity)))}
```

---

## Additional Microvellum Helper Functions Confirmed

| Function | Description | Example |
|---|---|---|
| `MVValueFormat(value)` | Format dimension per unit setting | `{MVValueFormat(Parts.Width)}` |
| `MVThicknessFormat(value)` | Format thickness | `{MVThicknessFormat(Parts.MaterialThickness)}` |
| `MVFraction(value)` | Convert decimal to fraction string | `{MVFraction(Parts.Length)}` |
| `DecimalToFrac(value)` | Convert decimal to fraction | `{DecimalToFrac(Parts.Length)}` |
| `MVLinealUnitsDisplay(value)` | Format lineal measurement | `{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}` |
| `MVLinealFormat(value)` | Format lineal (for Decimal.Parse) | `{MVInchesToFeetInches(Sum(Decimal.Parse(MVLinealFormat(Parts.Length * Parts.TotalQuantity))))}` |
| `MVInchesToFeetInches(value)` | Convert inches to feet+inches | `{MVInchesToFeetInches(...)}` |
| `MVPartArea(w, l, qty)` | Calculate part area | `{MVPartArea(Parts.Width, Parts.Length, Parts.TotalQuantity)}` |
| `MVLocationName(name)` | Format storage location name | `{MVLocationName(PlacedSheets.MaterialStorageLocations.Name)}` |
| `SheetGrainDirection(grain)` | Format grain direction | `{SheetGrainDirection(PlacedSheets.Grain)}` |
| `MVGetUnitType()` | Returns "imperial" or "metric" | `{IIF(MVGetUnitType() = "imperial", ...)}` |
| `MVGetConvertToMetric` | "yes" if metric conversion active | `{IIF(MVGetConvertToMetric = "yes", ...)}` |
| `MVSubNamesDrawerWidth(name)` | True if sub-assembly name is drawer width type | `{IIF(MVSubNamesDrawerWidth(Subassemblies.Name), ...)}` |
| `ht(value)` | Get drawer height from product | `{ht(Subassemblies.LinkIDParentProduct)}` |
| `KitAvantech(name, index)` | Map Avantech kit name | `{IIF(Hardware.Name like "Côté de tiroir Avantech*", KitAvantech(Hardware.Name,1), Hardware.Name)}` |
| `IF(condition, true, false)` | Alias for IIF | `{IF(Hardware.Code="0","",Hardware.Code)}` |
| `MVGetNumberFormat()` | Returns current number format | — |
| `SetSurplus_CM(value)` | Set surplus value from prompt | — |
