# Complete Expression Reference — All 1,268 Real Expressions

Source: Exhaustive extraction from 100+ Microvellum production reports.
Every expression pattern found in real use, organized by data source.

---

## IMPORTANT: MaterialType Codes

Used in filters and IIF expressions throughout:
| Code | Meaning |
|---|---|
| 2 | Sheet material (plywood, MDF, melamine) |
| 3 | Solid stock / lineal material |
| 4 | Buyout material |
| 5 | Edgebanding |
| 6 | Hardware |

Usage:
```
{IIF(Parts.MaterialType = 2, MVValueFormat(Parts.Sheets.Width), Parts.MaterialThickness)}
{IIF(Parts.MaterialType = 2, Culturestrings.SHEETSIZE, Culturestrings.THICKNESS)}
{IIF(Parts.MaterialType = 3, Round(Sum(Parts.decPartLin * (1+Parts.WasteFactor)),2), Round(Sum(Parts.decPartArea * (1+Parts.WasteFactor)),2))}
{IIF(Materials.Type=2,"Sheet Stock",IIF(Materials.Type=3,"Solid Stock",IIF(Materials.Type=4,"Buyout",IIF(Materials.Type=5,"Edgebanding",IIF(Materials.Type=6,"Hardware","")))))}
```

## OptimizationType Codes
| Code | Meaning |
|---|---|
| 1 | Sawing optimization |
| 2 | Nesting optimization |

```
{IIF(OptimizationResults.Type = "2", Culturestrings.NESTING, Culturestrings.SAWING)} {Culturestrings.SHEET}
```

## ScrapType Codes
| Code | Meaning |
|---|---|
| 0 | Regular material (not scrap) |
| 1 | Scrap |
| 3 | Modified material |

```
{IIF(Me.PlacedSheets.ScrapType = 0, PlacedSheets.Name, PlacedSheets.LinkIDSheetSize.Substring(PlacedSheets.LinkIDSheetSize.Length - 5).ToUpper)}
```

---

## Products Table — All Expressions

```
' Identity
{Products.ItemNumber}
{Products.Name}
{Products.ItemNumber} - {Products.Name}
{Format("{0:0.##}", Products.ItemNumber)}
#{Products.ItemNumber}

' Dimensions
{Products.Width}
{Products.Height}
{Products.Depth}
{MVValueFormat(Products.Width)}
{MVValueFormat(Products.Height)}
{MVValueFormat(Products.Depth)}
{IIF(MVGetNumberFormat=2, fraction(Products.Width), Products.Width)}
{IIF(MVGetNumberFormat=2, fraction(Products.Height), Products.Height)}
{IIF(MVGetNumberFormat=2, fraction(Products.Depth), Products.Depth)}
{IIF(_strUnitType="I", MVFraction(Products.Width/_decUnitTypeConversionLength), MVValueFormat(Products.Width/_decUnitTypeConversionLength))}
W {MVValueFormat(Products.Width)} x D {MVValueFormat(Products.Depth)} x H {MVValueFormat(Products.Height)}

' Work order/project info
{Products.WorkOrderName}
{Products.RoomName}
{Products.ProductSpecGroupName}
{Products.Quantity}
{Sum(Products.Quantity)}
{Products.Comments}
{Products.Comments1}

' Project navigation (1 level up)
{Products.Projects.Name}
{Products.Projects.JobAddress}
{Products.Projects.JobPhone}
{Products.Projects.JobDescription}
{Products.Projects.JobNumber}
{Products.Projects.Estimator}
{Products.Projects.Contractor}
{Products.Projects.GeneralContact}
{Products.Projects.GeneralContacts.Name}
{Products.Projects.GeneralContacts.EmailDefault}
{Products.Projects.GeneralContacts.PhoneDefault}
{Products.Projects.ScheduledCompletionDate}
{Day(Products.Projects.ScheduledCompletionDate)} {MonthName(Products.Projects.ScheduledCompletionDate)} {Year(Products.Projects.ScheduledCompletionDate)}

' Labor fields
{Round(Sum(Products.dec601),2)}
{Round(Sum(Products.dec701),2)}
{Round(Sum(Products.dec702),2)}
{Round(Sum(Products.dec703),2)}
{Math.Floor((Sum(Products.dec601Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Products.dec601Labor)),0).ToString("mm")}

' Shipping/delivery
{Products.ShippingTicketName}
{Products_Factory.Quantity - Products_Factory.QuantityShipped}

' Prompt-based expressions
{SetSurplus_CM(ProductsPrompts.Prompts.Value)}
{Left(ProductsPrompts.Prompts.Value,1)}
{IIF(ProductsPrompts.Prompts.Value = 1, "G", "")}
{IIF(ProductsPrompts.Prompts.Value = 1, "D", "")}
{Replace(ProductsPrompts.Prompts.Value, "Swing", "")}
{Door Swing: {Replace(ProductsPrompts.Prompts.Value, "Swing", "")}}
{IIF(ProductsPrompts.Prompts.Name = "Left_Fin_End", IIF(ProductsPrompts.Prompts.Value = 1, "G", ""), IIF(...))}

' Volume
{Round(Sum(Products.decProductVolume * Products.Quantity),2)}
{Round(Products.Depth, 5)} ' Round to 5 decimals for volume calc

' Cost/pricing (ProductCosts table)
{ProductCosts.Products.ItemNumber}
{ProductCosts.Products.Name}
{ProductCosts.Products.Quantity}
{ProductCosts.Products.RoomName}
{ProductCosts.Products.Projects.Name}
{ProductCosts.Products.Projects.JobAddress}
{RoundUpDown(ProductCosts.ProductCostMaterial * ProductCosts.Products.Quantity, 2, True).ToString("n2")}
{RoundUpDown(ProductCosts.ProductCostLabor * ProductCosts.Products.Quantity, 2, True).ToString("n2")}
{RoundUpDown(ProductCosts.ProductCostTotal * ProductCosts.Products.Quantity, 2, True).ToString("c")}
{Sum(ProductCosts.ProductCostTotal * ProductCosts.Products.Quantity)}
{ProductCostTotalWithQty(ProductCosts.ProductCostTotal, ProductCosts.ProductsFactory.Quantity)}

' Quote#/job
{Products.Projects.JobNumber}   ' Quote number
Quote#: {Products.Projects.JobNumber}
Your Contact: {Products.Projects.Estimator}
```

---

## Parts Table — All Expressions

```
' Identity/naming
{Parts.Name}
{ToUpperCase(Parts.Name)}
{Parts.Index}
#{Parts.Index}
{Parts.FileName}
{Parts.Products.ItemNumber}
{Parts.Products.Name}
{"#" & Parts.Products.ItemNumber & " -" & Parts.Products.Name}
{Parts.Products.ItemNumber}|{Parts.Index+1} > {Parts.Name}

' Dimensions - finish size
{Parts.Width}
{Parts.Length}
{MVValueFormat(Parts.Width)}
{MVValueFormat(Parts.CutPartWidth)}
{MVValueFormat(Parts.CutPartLength)}
{MVFraction(Parts.Width)}
{MVFraction(Parts.Length)}
{DecimalToFrac(Parts.Width)}
{DecimalToFrac(Parts.Length)}
{MVThicknessFormat(Parts.MaterialThickness)}
{Parts.MaterialThickness}
{Round(Parts.Width,1)}
{Round(Parts.Length,1)}

' Dimensions - adjusted cut (preferred over CutPart when not Nothing)
{IIF(Not(Parts.AdjustedCutPartWidth = Nothing), MVValueFormat(Parts.AdjustedCutPartWidth), MVValueFormat(Parts.CutPartWidth))}
{IIF(Not(Parts.AdjustedCutPartLength = Nothing), MVValueFormat(Parts.AdjustedCutPartLength), MVValueFormat(Parts.CutPartLength))}
{IIF(Parts.AdjustedCutPartWidth = Nothing, Sum(Decimal.Parse(MVPartArea(Parts.CutPartWidth, Parts.CutPartLength, Parts.TotalQuantity))), Sum(Decimal.Parse(MVPartArea(Parts.AdjustedCutPartWidth, Parts.AdjustedCutPartLength, Parts.TotalQuantity))))}

' Material
{Parts.MaterialName}
{ToUpperCase(Parts.MaterialName)}
{Parts.MaterialThickness}
{MVThicknessFormat(Parts.MaterialThickness)}
{Parts.WasteFactor * 100}%
{Parts.MarkUp * 100}%
{Parts.MaterialLaborValue}/{IIF(_strUnitType="I", "sq ft", "sq m")}

' Sheet material display (MaterialType=2)
{IIF(Parts.MaterialType = 2, MVValueFormat(Parts.Sheets.Width), Parts.MaterialThickness)}{IIF(Parts.MaterialType = 2, " x " & MVValueFormat(Parts.Sheets.Length), "")}
{IIF(Parts.MaterialType = 2, Culturestrings.SHEETSIZE & ":", Culturestrings.THICKNESS & ":")}
{Parts.Sheets.MarkUp * 100}%
{IIF(Parts.Sheets.Grain = 1, Culturestrings.YES, Culturestrings.NO)}

' Quantities
{Parts.Quantity}
{Parts.TotalQuantity}
{Sum(Parts.Quantity)}
{Sum(Parts.TotalQuantity)}
{Count() * Parts.Products.Quantity}
{Sum(DataParts, Parts.Quantity * Parts.Products.Quantity)}
{Sum(GroupHeader1, Parts.TotalQuantity)}
{Sum(GroupHeaderBand2, Parts.Quantity * Parts.Products.Quantity)}

' Area / board feet
{Sum(Decimal.Parse(MVPartArea(Parts.Width, Parts.Length, Parts.TotalQuantity)))}
{Sum(Decimal.Parse(MVBoardUnits(Parts.Width, Parts.Length, Parts.MaterialThickness, Parts.TotalQuantity)))}
{Round(Parts.Length*Parts.Width/144,1)}
{Round(Sum(Parts.decPartArea),2)}
{Round(Sum(Parts.decPartArea * (1+Parts.WasteFactor)),2)}
{Round(Sum(Parts.decPartAreaCutting),2)}
{IIF(MVGetUnitType() = "imperial", CultureStrings.BRDFT, CultureStrings.BRDMETERS)} - {Sum(Decimal.Parse(MVBoardUnits(Parts.Width, Parts.Length, Parts.MaterialThickness, Parts.TotalQuantity)))}

' Area for sheets (with minimum 1.5 sq ft)
{Round(Sum(((Parts.CutPartWidth*Parts.CutPartLength)/144)*Parts.TotalQuantity), 2)}
{Round(Sum(IIF(((Parts.CutPartWidth*Parts.CutPartLength)/144)<1.5, 1.5*Parts.TotalQuantity, ((Parts.CutPartWidth*Parts.CutPartLength)/144)*Parts.TotalQuantity)),2)}
{IIF((Parts.Width*Parts.Length)/144<1.5,"<font-size=20><b>! </b></font-size>","")}

' Lineal (solid stock)
{MVInchesToFeetInches(Sum(Decimal.Parse(MVLinealFormat(Parts.Length * Parts.TotalQuantity))))}
{IIF(MVGetUnitType() = "imperial", MVInchesToFeetInches(Sum(MVLinealUnitsCalc(Parts.Length, Parts.TotalQuantity))), Sum(MVLinealUnitsCalc(Parts.Length, Parts.TotalQuantity)))}

' Solid stock vs sheet (MaterialType 3 = solid)
{IIF(Parts.MaterialType = 3, Round(Sum(Parts.decPartLin * (1+Parts.WasteFactor)),2), Round(Sum(Parts.decPartArea * (1+Parts.WasteFactor)),2))}

' Edgebanding
{Parts.EdgeNameTop}
{Parts.EdgeNameBottom}
{Parts.EdgeNameLeft}
{Parts.EdgeNameRight}

' Comments / machining
{Parts.Comments}
{Parts.Comments1}
{Parts.Comments2}
{Parts.MachinePoint}
{IIF(Parts.WMFStream IS NOTHING, "", Parts.MachinePoint)}
{IIF(Parts.Products.Comments <> "", "Commentaire:", "")}

' Rotation
{IIF(Parts.Rotated = "FALSE", "Cut Length ", "Cut Width ")}
{IIF(Parts.Rotated = "FALSE", "Cut Width: ", "Cut Length: ")}

' Navigation up
{Parts.Products.RoomName}
{Parts.Products.Projects.Name}
{Parts.Products.Projects.Name} - {Parts.Products.RoomName}
{Parts.Products.Quantity}
{Parts.Products.Comments}
{Parts.Subassemblies.Quantity}
{Parts.Subassemblies.Name}
{(Sum(Parts.Quantity)) * Parts.Subassemblies.Quantity * Products.Quantity}

' Cost fields
{Round(Sum(Parts.dec101),2)}   ' Station 101 cost
{Round(Sum(Parts.dec102),2)}   ' Station 102 cost
{Round(Sum(Parts.dec201),2)}   ' Station 201 cost
{Round(Sum(Parts.dec202),2)}
{Round(Sum(Parts.dec203),2)}
{Round(Sum(Parts.dec204),2)}
{Round(Sum(Parts.dec301),2)}
{Round(Sum(Parts.dec401),2)}
{Round(Sum(Parts.dec501),2)}
{Round(Sum(Parts.dec503),2)}
{Round(Sum(Parts.dec504),2)}
{Round(Sum(Parts.dec901),2)}
{Round(Sum(Parts.decMaterialCost),2)}
{Round(Sum(Parts.decMaterialMarkupCost),2)}
{Round(Parts.decVendorCost,4)}
{Sum(Parts.dec102TotalQuantity)}
{Sum(Parts.dec201Count)}
{Sum(Parts.dec203Count)}
{Sum(Parts.TotalQuantity*Parts.int501)}

' Labor time display (HH:MM format)
{Math.Floor((Sum(Parts.dec101Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Parts.dec101Labor)),0).ToString("mm")}
{Math.Floor((Sum(Parts.dec102Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Parts.dec102Labor)),0).ToString("mm")}
' (same pattern for dec201-204, dec301, dec401, dec501, dec503, dec504, dec901)

' Barcode
{"*" & Parts.Products.LinkID & "%*"}
```

---

## OptimizationResults Table — All Expressions

```
' Identity
{OptimizationResults.Index}
#{OptimizationResults.Index}
{OptimizationResults.Name}
{OptimizationResults.Type}

' Scrap detection
{IIF(OptimizationResults.IsScrap = False, OptimizationResults.Parts.Products.ItemNumber, "Scrap")}
{IIF(OptimizationResults.IsScrap = False, "Cabinet Name:", "")}
{IIF(OptimizationResults.IsScrap = False, "Part Name:", "")}
{IIF(OptimizationResults.IsScrap = False, "Cut Size:", "Sheet Size")}
{IIF(OptimizationResults.IsScrap = False, OptimizationResults.Parts.Name, (" " & CultureStrings.WIDTHFIRSTLETTER & " " & OptimizationResults.NestScrap.Width & " x " & CultureStrings.LENGTHFIRSTLETTER & " " & OptimizationResults.NestScrap.Length))}
{IIF(OptimizationResults.IsScrap = False, OptimizationResults.Parts.MaterialName, OptimizationResults.NestScrap.Name)}
{IIF(OptimizationResults.ScrapName = Nothing, OptimizationResults.Parts.Products.ItemNumber, "")}
{IIF(OptimizationResults.ScrapName = Nothing, OptimizationResults.ProcessingStations.Name, " ")}

' Cut size display
{IIF(OptimizationResults.ScrapName = Nothing, CultureStrings.CUTSIZE & ":  ", CultureStrings.LOCATION & ": ")}{IIF(OptimizationResults.ScrapName = Nothing, IIF(boolAUNZ = false, MVValueFormat(OptimizationResults.Parts.CutPartWidth) & " x " & MVValueFormat(OptimizationResults.Parts.CutPartLength), MVValueFormat(OptimizationResults.Parts.CutPartLength) & " x " & MVValueFormat(OptimizationResults.Parts.CutPartWidth)), MVLocationName(OptimizationResults.FactorySheets.MaterialStorageLocations.Name))}

' Rotation indicator
{IIF(OptimizationResults.OptimizerRotated, "R", "N")}

' Part quantity index (show blank for qty=1)
{IIF(OptimizationResults.PartQtyIndex = 1, "", OptimizationResults.PartQtyIndex)}
{IIF(OptimizationResults.Parts.TotalQuantity>1, OptimizationResults.PartQtyIndex, "")}
{IIF(OptimizationResults.Parts.TotalQuantity>1, Culturestrings.PRODUCT & " " & Culturestrings.INDEX & "#", "")}

' Edge information (accounting for rotation)
{OptimizationResults.EBTopRotated}
{OptimizationResults.EBBottomRotated}
{OptimizationResults.EBLeftRotated}
{OptimizationResults.EBRightRotated}
{Replace(OptimizationResults.EdgeBoreTopRotated, "*", "")}
{Replace(OptimizationResults.EdgeBoreBottomRotated, "*", "")}
{Replace(OptimizationResults.EdgeBoreLeftRotated, "*", "")}
{Replace(OptimizationResults.EdgeBoreRightRotated, "*", "")}

' Edge position function
{IIF(MVEdgebandPosition(OptimizationResults.Parts.MachinePoint, "top") = "Bottom", OptimizationResults.Parts.EdgeNameBottom, IIF(MVEdgebandPosition(OptimizationResults.Parts.MachinePoint, "top") = "Left", OptimizationResults.Parts.EdgeNameLeft, IIF(...)))}

' Face 5/6 files
{IIF(OptimizationResults.Face5Barcode = Nothing, "", OptimizationResults.Face5FileName)}
{IIF(OptimizationResults.Face6Barcode = Nothing, "", OptimizationResults.Face6FileName)}
{IIF(OptimizationResults.Face6Barcode = Nothing, "", "Face 6")}
{IIF(OptimizationResults.WMFStream Is Nothing, "No Machining or EB", "")}
{IIF(OptimizationResults.WMFStreamFace6 Is Nothing, "No Face 6 Machining", "")}

' Filename variations
{IIF(OptimizationResults.ScrapName = Nothing, OptimizationResults.Face5FileName, OptimizationResults.LinkID.Substring(OptimizationResults.LinkID.Length - 5).ToUpper)}
{CultureStrings.FACE5FILENAME}: {IIF(OptimizationResults.Face5Barcode = Nothing, "", OptimizationResults.Face5FileName)}
{CultureStrings.FACE6FILENAME}: {OptimizationResults.Face6FileName}

' Navigation up to Parts/Products
{OptimizationResults.Parts.Name}
{OptimizationResults.Parts.MaterialName}
{OptimizationResults.Parts.MaterialThickness}
{OptimizationResults.Parts.TotalQuantity}
{OptimizationResults.Parts.Width}
{OptimizationResults.Parts.Length}
{OptimizationResults.Parts.CutPartWidth}
{OptimizationResults.Parts.CutPartLength}
{OptimizationResults.Parts.Comments}
{OptimizationResults.Parts.Comments1}
{OptimizationResults.Parts.MachinePoint}
{IIF(OptimizationResults.Parts.WMFStream IS NOTHING, "", OptimizationResults.Parts.MachinePoint)}
{IIF(OptimizationResults.Parts.Face6Barcode <> "", "FACE 6", "")}
{OptimizationResults.Parts.Products.ItemNumber}
{OptimizationResults.Parts.Products.Name}
{OptimizationResults.Parts.Products.Projects.Name}
{OptimizationResults.Parts.Products.Projects.JobDescription}
{OptimizationResults.Parts.Products.Comments}{OptimizationResults.Parts.Comments}

' Navigation to PlacedSheets/Batches
{OptimizationResults.PlacedSheets.Index}
{OptimizationResults.PlacedSheets.WorkOrderBatches.Name}
{Culturestrings.BATCH} - {OptimizationResults.PlacedSheets.WorkOrderBatches.Name}
{Culturestrings.SHEET} # - {OptimizationResults.PlacedSheets.Index}

' Processing station
{OptimizationResults.ProcessingStations.Name}
{IIF(OptimizationResults.ScrapName = Nothing, OptimizationResults.ProcessingStations.Name, " ")}

' Totals
{Sum(OptimizationResults.OptimizedQuantity)}
{Sum(IIF(OptimizationResults.OptimizedQuantity=0, 1, OptimizationResults.OptimizedQuantity))}
{Sum(GroupHeaderBand1, OptimizationResults.Parts.TotalQuantity)}
{Culturestrings.TOTALQTYINPROCESSINGSTATIONGROUP} - {Sum(GroupHeaderBand1, OptimizationResults.Parts.TotalQuantity)}

' ScrapType check
{IIF(Me.PlacedSheets.ScrapType = 0, PlacedSheets.Name, PlacedSheets.LinkIDSheetSize.Substring(PlacedSheets.LinkIDSheetSize.Length - 5).ToUpper)}

' Totals with item list (accumulator pattern)
{Me.varQtyItemNumberString = Me.varQtyItemNumberString + " #" + OptimizationResults.Parts.Products.ItemNumber + "(" + (Totals.Sum(GroupHeader2, IIF(OptimizationResults.OptimizedQuantity=0, 1, OptimizationResults.OptimizedQuantity))).ToString + ")"}
```

---

## PlacedSheets Table — All Expressions

```
{PlacedSheets.Name}
{PlacedSheets.Index}
{PlacedSheets.Quantity}
{Sum(PlacedSheets.Quantity)}
{PlacedSheets.FileName}
{PlacedSheets.Face6FileName}
{PlacedSheets.BarCode}
{PlacedSheets.Face6BarCode}
{MVValueFormat(PlacedSheets.Width)}
{MVValueFormat(PlacedSheets.Length)}
{MVValueFormat(PlacedSheets.Width)} x {MVValueFormat(PlacedSheets.Length)}
Dim. Feuille - {MVValueFormat(PlacedSheets.Width)} x {MVValueFormat(PlacedSheets.Length)}
{MVThicknessFormat(PlacedSheets.Thickness)}
{SheetGrainDirection(PlacedSheets.Grain)}
{CultureStrings.SHEETSIZE} - {MVValueFormat(PlacedSheets.Width)} x {MVValueFormat(PlacedSheets.Length)}
{CultureStrings.THICK} - {IIF(MVGetConvertToMetric = "yes", IIF(MVGetUnitType = "imperial", MVThicknessFormat(PlacedSheets.Thickness * 25.4), MVThicknessFormat(PlacedSheets.Thickness)), MVThicknessFormat(PlacedSheets.Thickness))}
{IIF(Me.PlacedSheets.ScrapType = 0, CultureStrings.MATERIALNAME & ":  " & PlacedSheets.Name, "Modified Material:  " & PlacedSheets.LinkIDSheetSize.Substring(...))}

' Navigation to related tables
{PlacedSheets.WorkOrderBatches.Name}
{Culturestrings.BATCH}: {PlacedSheets.WorkOrderBatches.Name}
{MVLocationName(PlacedSheets.MaterialStorageLocations.Name)}
{CultureStrings.LOCATION}: {MVLocationName(PlacedSheets.MaterialStorageLocations.Name)}
{PlacedSheets.Materials.Code}
{PlacedSheets.ProcessingStations.Name}

' Run instructions
{CultureStrings.FACE6PROGRAM.ToUpper}
After running this, {CultureStrings.RUN.ToLower} {PlacedSheets.FileName}
```

---

## Hardware Table — All Expressions

```
{Hardware.Name}
{Hardware.TotalQuantity}
{Sum(Hardware.TotalQuantity)}
{Sum(GroupHeader4, Hardware.TotalQuantity)}
{Hardware.Code}
{IIF(Hardware.Code = "0", "", Hardware.Code)}
{IF(Hardware.Code="0","",Hardware.Code)}
{Hardware.Comments3}
{Hardware.Width}
{Hardware.Height}
{Hardware.Depth}
{MVValueFormat(Hardware.Width)} x {MVValueFormat(Hardware.Height)} x {MVValueFormat(Hardware.Depth)}
{IIF(Hardware.Width = 0 And Hardware.Height = 0 And Hardware.Depth = 0, "", MVValueFormat(Hardware.Width) & " x " & MVValueFormat(Hardware.Height) & " x " & MVValueFormat(Hardware.Depth))}
{Hardware.WasteFactor * 100}%
{Hardware.MarkUp * 100}%
{Hardware.MaterialLaborValue}/{IIF(Hardware.UnitType=3,IIF(_strUnitType="I", "lin ft", "lin m"),"each")}
{Hardware.MaterialXData2}
{Round(Hardware.VendorCost / (1 + Hardware.Markup) / (1 + Hardware.WasteFactor),4)}
{Round(Sum(Hardware.dec502),2)}   ' Labor station 502
{Round(Sum(Hardware.dec505),2)}   ' Labor station 505
{Round(Sum(Hardware.decHardwareCost),2)}
{Round(Sum(Hardware.decHardwareMarkupCost),2)}
{Round(Sum(Hardware.decHardwareQty),2)}
{Round(Sum(Hardware.decHardwareQty * (1+Hardware.WasteFactor)),2)}
{IIF(Hardware.Name like "Côté de tiroir Avantech YOU*" AND NOT Hardware.Name like "*seul*", KitAvantech(Hardware.Name,1), Hardware.Name)}
{IIF(Hardware.Name like "Côté de tiroir Avantech YOU*", KitAvantech(Hardware.Name,2), Hardware.Comments3)}
{Math.Floor((Sum(Hardware.dec502Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Hardware.dec502Labor)),0).ToString("mm")}
{Math.Floor((Sum(Hardware.dec505Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Hardware.dec505Labor)),0).ToString("mm")}

' Navigation
{Hardware.Products.RoomName}
{Hardware.Products.Quantity}
{Hardware.Parts.CutPartLength}
{Sum(Hardware.Products.Quantity)}
```

---

## Edgebanding Table — All Expressions

```
{Edgebanding.Name}
{Edgebanding.Quantity}
{Sum(Edgebanding.Quantity)}
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity))}
{ROUND(1.05*Sum(Edgebanding.Quantity),3)}
{MVLinealUnitsDisplay(Sum(Edgebanding.Quantity + 4) * 1.05)}
{Edgebanding.Thickness}
{IIF(MVGetConvertToMetric = "yes", IIF(MVGetUnitType = "imperial", (Edgebanding.Thickness * 25.4), Edgebanding.Thickness), Edgebanding.Thickness)}
{CultureStrings.THICK} - {IIF(MVGetConvertToMetric = "yes", IIF(MVGetUnitType = "imperial", (Edgebanding.Thickness * 25.4), Edgebanding.Thickness), Edgebanding.Thickness)}
{Edgebanding.WasteFactor * 100}%
{Edgebanding.MarkUp * 100}%
{Edgebanding.Comments}
{Round(Edgebanding.decEdgebandVendorCost,4)}
{Round(Sum(Edgebanding.decEdgebandingCost),2)}
{Round(Sum(Edgebanding.decEdgebandingMarkupCost),2)}

' Unit display pattern
{IF(MVGetUnitType() = "imperial", IF(MVGetConvertToMetric() = "no", Culturestrings.LINFT, Culturestrings.LINMETERS), Culturestrings.LINMETERS)}

' Navigation
{Edgebanding.Parts.Name}
```

---

## Subassemblies Table — All Expressions

```
{Subassemblies.Name}
{Subassemblies.Width}
{Subassemblies.Height}
{Subassemblies.Depth}
{MVValueFormat(Subassemblies.Width)}
{MVValueFormat(Subassemblies.Height)}
{MVValueFormat(Subassemblies.Depth)}
{Subassemblies.Quantity}
{Sum(DataSubassemblies, Subassemblies.Quantity) * Products.Quantity}
{Sum(Subassemblies.Quantity * Subassemblies.Products.Quantity)}
{Subassemblies.Comments}
{Subassemblies.SubAssReportSubAss.texte_percage_porte}

' Dimension string (full W x H x D)
{CultureStrings.WIDTHFIRSTLETTER} {IIF(MVSubNamesDrawerWidth(Subassemblies.Name), MVValueFormat(Decimal.Parse(IIF(ht(Subassemblies.LinkIDParentProduct) = Nothing, 0, ht(Subassemblies.LinkIDParentProduct)))), MVValueFormat(Subassemblies.Width))}  x  {CultureStrings.HEIGHTFIRSTLETTER} {MVValueFormat(Subassemblies.Height)}  x  {CultureStrings.DEPTHFIRSTLETTER} {MVValueFormat(Subassemblies.Depth)}

' Navigation up
{Subassemblies.Products.ItemNumber}
{Subassemblies.Products.Name}
{Subassemblies.Products.RoomName}
{Subassemblies.Products.Quantity}
{Culturestrings.ITEMNO} #{Subassemblies.Products.ItemNumber}  -  {Subassemblies.Products.Name}

' 3-level quantity
{(Sum(Parts.Quantity)) * Parts.Subassemblies.Quantity * Products.Quantity}
{(Sum(Parts.Quantity)) * Parts.Subassemblies.Quantity * Parts.Products.Quantity}
```

---

## System / Page Expressions

```
{PageNofM}
{PageNofMThrough}
{PageNumber} / {PageNofMThrough}
{Today}
{Format("{0:dd.MMMM.yyyy}", Today)}
{Day(Today) + "-" + MonthName(Today,"fr") + "-" + Year(Today)}
Issue Date: {format(Today, "mm/DD/yyyy")}
Expiry date: {format(Today.AddDays(30), "mm/DD/yyyy")}
```

---

## Estimating / Cost Report Expressions

```
' Variable-based totals
Markup ({Markup}%)
Sales Tax ({Sales_Tax_Percent})%:
{EstimateProject_GlobalVariables.Value}

' Grand total formula (full cost report)
{string.Format("{0,12:#,###.##}", Round(((Sum(Products.decMaterialSheetCost) + Sum(Products.decMaterialCost) + Sum(Products.decEdgebandingCost) + Sum(Products.decHardwareCost) + Sum(Products.decMaterialSheetMarkupCost) + Sum(Products.decMaterialMarkupCost) + Sum(Products.decEdgebandingMarkupCost) + Sum(Products.decHardwareMarkupCost) + Sum(Products.dec101) + Sum(Products.dec102) + Sum(Products.dec201) + Sum(Products.dec202) + Sum(Products.dec203) + Sum(Products.dec204) + Sum(Products.dec301) + Sum(Products.dec401) + Sum(Products.dec501) + Sum(Products.dec503) + Sum(Products.dec901) + Sum(Products.dec502) + Sum(Products.dec601) + Sum(Products.dec701) + Sum(Products.dec504) + Sum(Products.dec505) + Sum(Products.dec702) + Sum(Products.dec703) + Custom_Amount1 + Custom_Amount2 + Custom_Amount3) * (1 + (Markup + Overhead) / 100)) * (1 + Sales_Tax_Percent / 100), 2))}

' XML output format (for data export from report)
XMLLabor|111|{Round(Totals.Sum(DataParts, Parts.dec101) + Totals.Sum(DataParts, Parts.dec102) + ...,2)}
XMLMaterial|111|{Round(Sum(Products.decMaterialCost) + ...,2)}
XMLMarkup|{Markup}
XMLSalesTax|{Round((...total...) * Sales_Tax_Percent / 100, 2)}
XMLInstallationLabor|111|{Round(Totals.Sum(DataParts, Parts.dec504) + Sum(Products.dec505) + Sum(Products.dec703),2)}

' RoundUpDown function (for formatted cost display)
{RoundUpDown(ProductCosts.ProductCostTotal * ProductCosts.Products.Quantity, 2, True).ToString("c")}
{RoundUpDown(ProductPrices.ProductPriceTotal * ProductPrices.Products.Quantity, 2, True).ToString("c")}
```

---

## Barcode Expressions

```
' Part barcode (LinkID-based)
{"*" & Products.LinkID & "%*"}
{"*" & ReportProducts.LinkID & "%*"}

' Activity barcodes
*.A{WorkOrderActivities.LinkID}%*
*.P{Activities.LinkID}%*

' Employee barcode
*{Employees.EmployeeSecure.EmployeePassword}%*
```

---

## Conditional Formatting Rules (from real reports)

These conditions trigger color/style changes on text components:

| Condition | Color | Background | Use |
|---|---|---|---|
| `OptimizationResults.EBTopRotated EqualTo ""` | Red | Transparent | Highlight empty edge |
| `OptimizationResults.EBBottomRotated EqualTo ""` | Red | Transparent | Highlight empty edge |
| `OptimizationResults.EBLeftRotated EqualTo ""` | Red | Transparent | Highlight empty edge |
| `OptimizationResults.EBRightRotated EqualTo ""` | Red | Transparent | Highlight empty edge |
| `OptimizationResults.Face6Barcode EqualTo ""` | Red | Transparent | No face 6 |
| `OptimizationResults.Face6Barcode NotEqualTo ""` | Red | Transparent | Has face 6 (highlight) |
| `OptimizationResults.IsScrap EqualTo true` | Black | Gainsboro | Scrap row background |
| `OptimizationResults.Parts.Comments EqualTo ""` | White | White | Hide empty comments |
| `OptimizationResults.Parts.Comments EqualTo ""` | Black | Transparent | Bold when has comments |
| `OptimizationResults.ScrapName NotEqualTo ""` | Red | Transparent | Scrap indicator |
| `Subassemblies.SubAssReportSubAss.texte_percage_porte EqualTo ""` | Red | Transparent | Missing door drilling text |

---

## All Referenced Assemblies (required in report settings)

Standard assemblies included in every Microvellum report:
```
System.Dll
System.Data.Dll
System.Drawing.Dll
System.Windows.Forms.Dll
System.Xml.Dll
Stimulsoft.Base.Dll
Stimulsoft.Controls.Dll
Stimulsoft.Report.Dll
Microvellum.Objects.dll
```

Additional (for specific features):
```
Microvellum.Globalization.dll    ' For CultureStrings
Microvellum.Business.dll         ' For business logic functions
System.ComponentModel.Dll
System.Runtime.Extensions.Dll
```

---

## Most Common Fonts Used

| Font | Size | Style | Frequency |
|---|---|---|---|
| Arial | 9 | Regular | 705x |
| Arial | 10 | Bold | 645x |
| Calibri | 10 | Bold | 550x |
| Calibri | 8 | Regular | 520x |
| Arial | 8 | Regular | 381x |
| Arial | 9 | Bold | 359x |
| Arial | 12 | Bold | 333x |
| Arial | 14 | Bold | 229x |
| Arial | 10 | Regular | 208x |
| Arial | 9 | Italic+Underline | 160x |
| Arial | 8 | Bold | 143x |
| Arial | 12 | Regular | 130x |
| Arial | 18 | Bold | 89x |
| Calibri | 14 | Bold | 79x |
| Arial | 100 | Regular | 49x (large barcode font) |

---

## All DataBand Filter Expressions (complete list)

```
' DataBand filters - format: column, operator, value
IsScrap,EqualTo,false                           ' Only real parts, no scrap
Parts.MaterialType,EqualTo,2                    ' Sheet materials only
Parts.MaterialType,NotEqualTo,4                 ' Exclude buyout
MaterialType,EqualTo,3                          ' Solid stock only
MaterialType,EqualTo,4                          ' Buyout only
MaterialType,EqualTo,5                          ' Edgebanding only
MaterialType,EqualTo,6                          ' Hardware only
Name,NotEqualTo,(empty)                         ' Exclude blank names
Parts.Name,NotEqualTo,(empty)                   ' Exclude blank part names
ContainsSubassemblies,EqualTo,false             ' Products without sub-assemblies
Products.PrintFlag,EqualTo,true                 ' Only flagged products
Products.Name,NotEqualTo,Wall                   ' Exclude wall placeholders
PrintFlag,EqualTo,true                          ' Only printable items

' Prompt-based filters
Prompts.Name,EqualTo,Left_Finished_End          ' Only FE prompts
Prompts.Name,EqualTo,Right_Finished_End
Prompts.Name,EqualTo,Left_Swing
Prompts.Name,EqualTo,Right_Swing
Prompts.Name,EqualTo,Drawer_Width
Prompts.Name,EqualTo,Back_Finished
Prompts.Name,EqualTo,Bottom_Finished
Prompts.Name,EqualTo,Top_Fini
Prompts.Name,EqualTo,Dessous_Fini               ' French: bottom finished
Prompts.Name,EqualTo,Fond_de_Haut_Fini
Prompts.Name,EqualTo,Pi2_Portes
Prompts.Name,EqualTo,Product_Volume
Prompts.Value,EqualTo,1                         ' Only prompts with value=1
Prompts.Value,NotEqualTo,0                      ' Exclude zero-value prompts
Prompts.LinkIDSubassembly,EqualTo,(empty)       ' Product-level prompts only

' Optimization filters
OptimizationType,EqualTo,2                      ' Nesting only
OptimizationType,EqualTo,1                      ' Sawing only
ScrapType,EqualTo,1                             ' Scrap pieces
ScrapType,EqualTo,3                             ' Modified material

' Activity/station filters  
StationNumber,EqualTo,101                       ' Station 101
StationNumber,EqualTo,201
' (etc for each station number)
Type,EqualTo,1 through 7                        ' Activity types
Type,Between,7,8                                ' Activity type range

' Material filters
MaterialLaborValue,EqualTo,-1                   ' Exclude (no cost)
MaterialLaborValue,NotEqualTo,0                 ' Has material cost
MaterialEstimateCost,NotEqualTo,0               ' Has estimate cost
MaterialName,EqualTo,Divers                     ' Specific material
MaterialName,NotEqualTo,Divers                  ' Exclude "Divers"

' Misc
LinkIDSubassembly,EqualTo,(empty)               ' Top-level prompts
RoomComponentType,NotEqualTo,1                  ' Non-room components
PropertyValue,NotEqualTo,(empty)               ' Has property value
ShippingTicketName,EqualTo,(empty)             ' Not yet assigned shipping
InventoryMinQty,NotEqualTo,0                   ' Has min inventory qty
```
