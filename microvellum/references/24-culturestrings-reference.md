# Microvellum Globalization — Complete CultureStrings Reference

Source: Exhaustive extraction from 100+ production reports.
All CultureStrings keys found in real use, with frequency counts.

---

## Usage Pattern

```vb
' Case matters for the namespace but NOT the key (CultureStrings vs Culturestrings both work):
{Microvellum.Globalization.CultureStrings.TOTALPRODUCTS}
{Microvellum.Globalization.Culturestrings.TOTALPRODUCTS}   ' also valid

' In filter comparisons:
If ProductsPrompts.Prompts.Name = Microvellum.Globalization.CultureStrings.LEFTFINENDUNDERSCORES Then
    strLeftFEVAr = ProductsPrompts.Prompts.Value
End If
```

---

## Edge / Direction Keys (most used — 109x each)

| Key | English Value | Notes |
|---|---|---|
| `LEFT` | Left | Edge position labels |
| `RIGHT` | Right | |
| `BOTTOM` | Bottom | |
| `TOP` | Top | |
| `LEFTFIRSTLETTER` | L | First letter abbreviation |
| `RIGHTFIRSTLETTER` | R | |

---

## Drawer / Sub-Assembly Type Keys (42-84x)

| Key | Meaning |
|---|---|
| `ROLLOUT` | Roll-out (drawer/shelf) |
| `DRAWER` | Drawer |
| `BOX` | Box |
| `SHELF` | Shelf |
| `WOOD` | Wood (drawer box type) |
| `BLUM` | Blum (hardware brand) |
| `METABOX` | Metabox (drawer system) |
| `FLAT` | Flat |
| `STANDARD` | Standard |
| `DOVETAIL` | Dovetail |
| `TANDEMBOX` | Tandem Box (Blum) |
| `UNIGRASS` | Unigrass |
| `GRASS` | Grass (hardware brand) |
| `THREE` | Three (sided) |
| `SIDED` | Sided |
| `LIP` | Lip |
| `DOWN` | Down |

---

## Work Order / Project Keys (50-52x)

| Key | English Value |
|---|---|
| `WORKORDER` | Work Order |
| `PROJECTNAME` | Project Name |
| `PROJECTNAME` | Project Name |
| `PROJECT` | Project |
| `ROOMNAME` | Room Name |
| `ROOM` | Room |
| `PHASE` | Phase |
| `BATCH` | Batch |
| `WORKORDERTOTALS` | Work Order Totals |
| `WORKORDERSUMMARY` | Work Order Summary |
| `BYPROJECT` | By Project |
| `BYBATCH` | By Batch |
| `PROJECTSELECTION` | Project Selection |
| `SELECTPROJECT` | Select Project |

---

## Dimension Labels (6-25x)

| Key | English Value |
|---|---|
| `WIDTH` | Width |
| `HEIGHT` | Height |
| `DEPTH` | Depth |
| `LENGTH` | Length |
| `WIDTHFIRSTLETTER` | W |
| `HEIGHTFIRSTLETTER` | H |
| `DEPTHFIRSTLETTER` | D |
| `LENGTHFIRSTLETTER` | L |
| `THICKNESS` | Thickness |
| `THICK` | Thick. |
| `DIMENSIONS` | Dimensions |
| `FINISHSIZE` | Finish Size |
| `CUTWIDTH` | Cut Width |
| `CUTLENGTH` | Cut Length |
| `CUTSIZE` | Cut Size |

---

## Material / Sheet Keys (6-24x)

| Key | English Value |
|---|---|
| `SHEET` | Sheet |
| `SHEETSIZE` | Sheet Size |
| `MATERIAL` | Material |
| `MATERIALNAME` | Material Name |
| `MATERIALGROUP` | Material Group |
| `MATERIALCODE` | Material Code |
| `GRAINEDMATERIAL` | Grained Material |
| `PARTMATERIAL` | Part Material |
| `LOCATION` | Location |
| `NOLOCATIONDATAENTERED` | No Location Data Entered |
| `MODIFIEDMATERIALNAME` | Modified Material Name |

---

## Units of Measure Keys (6-39x)

| Key | English Value | Use |
|---|---|---|
| `LINFT` | Lin. Ft. | Lineal feet |
| `LINMETERS` | Lin. m | Lineal meters |
| `SQFT` | Sq. Ft. | Square feet |
| `SQMETERS` | Sq. m | Square meters |
| `BRDFT` | Bd. Ft. | Board feet |
| `BRDMETERS` | Bd. m | Board meters |

---

## Parts / CNC Keys (12-18x)

| Key | English Value |
|---|---|
| `PARTNAME` | Part Name |
| `PARTINDEX` | Part Index |
| `PART` | Part |
| `PARTCOMMENTS` | Part Comments |
| `INDEX` | Index |
| `SEQUENCENUMBER` | Sequence Number |
| `MACHINEPOINT` | Machine Point |
| `FACE5` | Face 5 |
| `FACE6` | Face 6 |
| `FACE5FILENAME` | Face 5 Filename |
| `FACE6FILENAME` | Face 6 Filename |
| `FACE5FILE` | Face 5 File |
| `FACE6FILE` | Face 6 File |
| `FACE5BARCODE` | Face 5 Barcode |
| `FACE6BARCODE` | Face 6 Barcode |
| `FACE6PROGRAM` | Face 6 Program |
| `FILENAME` | Filename |
| `FILEBARCODE` | File Barcode |
| `CPOUT` | CP Out |

---

## Quantities / Counts Keys (5-50x)

| Key | English Value |
|---|---|
| `QTY` | Qty |
| `QUANTITY` | Quantity |
| `ITEM` | Item |
| `ITEMNUMBER` | Item Number |
| `ITEMNO` | Item # |
| `ITEMHASH` | Item # |
| `PRODUCTITEMNUMBER` | Product Item Number |
| `ITEMNUMBERLIST` | Item Number List |
| `TOTALPRODUCTS` | Total Products |
| `TOTALPROJECTS` | Total Projects |
| `TOTALROOMS` | Total Rooms |
| `TOTALQTY` | Total Qty |
| `TOTALQTYINMATERIALGROUP` | Total Qty in Material Group |
| `TOTALQTYINPROCESSINGSTATIONGROUP` | Total Qty in Processing Station Group |
| `TOTALS` | Totals |
| `ROOMTOTALS` | Room Totals |
| `WORKORDERTOTALS` | Work Order Totals |
| `TOTAL` | Total |
| `ADJSHELFQTY` | Adj. Shelf Qty |

---

## Nesting / Sawing Report Keys (2-9x)

| Key | English Value |
|---|---|
| `NEST` | Nest |
| `SAW` | Saw |
| `NESTING` | Nesting |
| `SAWING` | Sawing |
| `NOPICTUREAVAILABLE` | No Picture Available |
| `NOSCRAPDATAENTERED` | No Scrap Data Entered |
| `SCRAP` | Scrap |
| `ROTATED` | Rotated |
| `NESTINGOPTIMIZATIONREPORT` | Nesting Optimization Report |
| `NESTINGOPTIMIZATIONSUMMARY` | Nesting Optimization Summary |
| `SAWINGOPTIMIZATIONREPORT` | Sawing Optimization Report |
| `SAWINGOPTIMIZATIONSUMMARY` | Sawing Optimization Summary |
| `MASTERCUTREPORT` | Master Cut Report |
| `OPTIMIZEDNESTEDPANELTOTALS` | Optimized Nested Panel Totals |
| `OPTIMIZEDSAWINGPANELTOTALS` | Optimized Sawing Panel Totals |
| `SHEETSTOCKTOTALSOPTIMIZED` | Sheet Stock Totals Optimized |
| `PARTSNOTOPTIMIZEDREPORT` | Parts Not Optimized Report |
| `SHEETSTOCKREPORT` | Sheet Stock Report |
| `SHEETDETAILS` | Sheet Details |

---

## Product / Sub-Assembly Keys (2-20x)

| Key | English Value |
|---|---|
| `PRODUCT` | Product |
| `PRODUCTNAME` | Product Name |
| `PRODUCTDESCRIPTION` | Product Description |
| `PRODUCTCOMMENTS` | Product Comments |
| `PRODUCTDETAILREPORT` | Product Detail Report |
| `PRODUCTSUMMARYSINGLEPRODUCTS` | Product Summary Single Products |
| `PRODUCTSHIPPINGMANIFEST` | Product Shipping Manifest |
| `SUBASSEMBLY` | Subassembly |
| `SUBASSEMBLYNAME` | Subassembly Name |
| `SUBASSEMBLYCOMMENTS` | Subassembly Comments |
| `SUBASSEMBLYLISTREPORT` | Subassembly List Report |
| `SUBASSEMBLYPARTSREPORT` | Subassembly Parts Report |

---

## Hardware / Edge Keys (3-7x)

| Key | English Value |
|---|---|
| `EDGEBANDING` | Edgebanding |
| `EDGEBANDINGMATERIAL` | Edgebanding Material |
| `EDGEBANDREPORT` | Edgeband Report |
| `EDGEBANDTOTALS` | Edgeband Totals |
| `EDGEBORING` | Edge Boring |
| `HARDWARENAME` | Hardware Name |
| `HARDWARECODE` | Hardware Code |
| `HARDWAREREPORT` | Hardware Report |
| `HARDWARETOTALS` | Hardware Totals |
| `BUYOUTMATERIAL` | Buyout Material |
| `BUYOUTREPORT` | Buyout Report |
| `BUYOUTTOTALS` | Buyout Totals |

---

## Door / Finished End Keys (3-11x)

| Key | English Value |
|---|---|
| `SWING` | Swing |
| `FE` | F.E. (Finished End) |
| `LEFTUNDERSCORESWING` | Left_Swing (prompt name) |
| `LEFTFINENDUNDERSCORES` | Left_Finished_End (prompt name) |
| `RIGHTFINENDUNDERSCORES` | Right_Finished_End (prompt name) |
| `DOORANDDRAWERFRONTREPORT` | Door and Drawer Front Report |
| `DOORANDDRAWERFRONTFABRICATIONREPORT` | Door and Drawer Front Fabrication Report |
| `DRAWERBOXLISTREPORT` | Drawer Box List Report |
| `FACEFRAMEREPORT` | Face Frame Report |

---

## Error / Info Keys (18-57x)

| Key | English Value |
|---|---|
| `VALUECANNOTBEFORMATTEDPLEASEVERIFYREGISTRYSETTINGSANDDATABASEVALUES` | Value cannot be formatted... |
| `CHECKDATABASEFIELDPARTSMACHINEPOINTFORCORRECTDATA` | Check database field Parts.MachinePoint for correct data |
| `CHECKFINISHEDENDPROMPTVALUES` | Check Finished End prompt values |
| `ENTERNUMBEROFINCHESASADECIMALVALUE` | Enter number of inches as a decimal value |
| `NONE` | None |
| `OK` | OK |
| `CANCEL` | Cancel |
| `YES` | Yes |
| `NO` | No |

---

## Project Properties Keys (2x)

| Key | English Value |
|---|---|
| `PROJECTPROPERTIES` | Project Properties |
| `PROJECTDETAILS` | Project Details |
| `CONTACT` | Contact |
| `PHONE` | Phone |
| `ADDRESS` | Address |
| `FAX` | Fax |
| `ESTIMATOR` | Estimator |
| `CONTRACTOR` | Contractor |
| `ABBRPROJECTADDRESS` | Abbreviated Project Address |
| `CONTRACTORDETAILS` | Contractor Details |
| `MANUFACTURERDETAILS` | Manufacturer Details |

---

## Shipping / Delivery Keys

| Key | English Value |
|---|---|
| `SHIPPED` | Shipped |
| `RECEIVED` | Received |
| `PRODUCTSSHIPPED` | Products Shipped |
| `PRODUCTSNOTYETSHIPPED` | Products Not Yet Shipped |
| `TAILGATEDELIVERY` | Tailgate Delivery |
| `DISTRIBUTION` | Distribution |
| `INSTALLATION` | Installation |

---

## Processing Station Keys (2x)

| Key | English Value |
|---|---|
| `PROCESSINGSTATIONNAME` | Processing Station Name |
| `SORTEDBYPROCESSINGSTATION` | Sorted by Processing Station |
| `SELECTSTATION` | Select Station |
| `MACHINGSTATIONSELECTION` | Maching Station Selection |

---

## Localized Prompt Name Pattern

Some reports use CultureStrings for prompt names to support bilingual installs:
```vb
' Instead of hardcoding "Left_Finished_End":
If ProductsPrompts.Prompts.Name = Microvellum.Globalization.CultureStrings.LEFTFINENDUNDERSCORES Then
    strLeftFEVAr = ProductsPrompts.Prompts.Value

' Instead of hardcoding "Left_Swing":
If ProductsPrompts.Prompts.Name = Microvellum.Globalization.CultureStrings.LEFTUNDERSCORESWING Then
    strLeftDoorVar = ProductsPrompts.Prompts.Value
```

This ensures the report works correctly regardless of whether the Microvellum
installation uses English or French prompt names.
