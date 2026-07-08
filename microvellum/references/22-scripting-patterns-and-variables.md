# VB.Net Scripting Patterns & Variables — Real Report Examples

Source: Analysis of 100+ real Microvellum production reports.
This documents every scripting pattern, variable type, and user-controlled variable
pattern found in actual use. Read alongside reference 13 (Stimulsoft functions) and
reference 15 (variables overview).

---

## CRITICAL: Compilation Mode Required

Scripts only run in **Compilation mode** (File → Info → Report Settings → Calculation Mode).
In Interpretation mode, all event code is silently ignored — no error, just no execution.
Always verify Calculation Mode before debugging scripts.

---

## All Variable Modes Found in Real Reports

### Mode 1 — Autonomous (internal use only)
No user interaction. Set and read entirely within scripts.

```vb
' Variable definition in Dictionary:
' Name: intRunningTotalSheets, Type: System.Int32, Default: (empty)
' Flags: autonomous (RequestFromUser=False, AllowUserValues=False)

' Usage in BeginRenderEvent:
intRunningTotalSheets = 0

' Usage in RenderingEvent:
intRunningTotalSheets += PlacedSheets.Quantity
```

### Mode 2 — User-Controlled (AllowUserValues=True)
User sets value via the Parameters panel before the report renders.
These appear as input fields in the report preview/viewer.

```vb
' Dictionary: Name=Dia_Router_302, Type=System.Decimal, Default=0, AllowUserValues=True
' Displays in params panel as "Diamètre Router 302"
' User enters a value → used in report expressions/conditions

' Usage in expression:
{Dia_Router_302}

' Usage in filter:
Products.RouterBitDiameter = Dia_Router_302
```

### Mode 3 — Read-Only Expression Variable
Initialized by an expression, recalculated each access. User sees it but can't edit it.

```vb
' Example: _strUnitType
' Init Expression: IF(MVGetUnitType()="imperial", IF(MVGetConvertToMetric()="yes",
'                     IF(Imperial_Conversion=true,"I","M"),"I"),
'                     IF(Imperial_Conversion=true,"I","M"))
' Flags: RequestFromUser=True, ReadOnly=True

' Usage in expressions throughout report:
{IIF(_strUnitType="I", "sq ft", "sq m")}
{Parts.MaterialLaborValue}/{IIF(_strUnitType="I", "sq ft", "sq m")}
```

---

## Real Variables Found Across Reports

### Scripting/Accumulator Variables (autonomous)

| Variable | Type | Purpose |
|---|---|---|
| `intRunningTotalSheets` | Int32 | Running count of placed sheets |
| `strLeftFEVar` | String | Left Finished End prompt value |
| `strRightFEVar` | String | Right Finished End prompt value |
| `strFondFEVar` | String | Bottom/back finished end prompt value |
| `strLeftDoorVar` | String | Left door swing/hinge prompt value |
| `strRightDoorVar` | String | Right door swing prompt value |
| `strFlipUpDoorVar` | String | Flip-up door prompt value |
| `strDessousFini` | String | Bottom finished end (French) |
| `strTopFini` | String | Top finished end |
| `strCoteFini` | String | Side finished prompt |
| `varWidth` | Decimal | Captured width value from prompt |
| `decDrawerWidth` | Decimal | Drawer width from prompt |
| `edgeFormatter` | String | Formatted edge string (assembled) |
| `strEdgebanding` | String | Accumulated edge name string |
| `ItemNumberStingVar` | String | Accumulated item number list string |
| `varQtyItemNumberString` | String | Item numbers with quantities string |
| `strQtyItemNumberString` | String | Item numbers with quantities (alt) |
| `Surplus_CM` | Double | Surplus value from prompt |
| `boolAUNZ` | Boolean | Australia/NZ currency flag |
| `boolShowRoomInfo` | Boolean | Toggle room info display |
| `CalculTablette` | Int32 | Running count of shelf parts |
| `LinkIDLocation` | String | Current location LinkID |
| `CountRoom` | Int32 | Running room counter |
| `Info_Livraison` | String | Delivery info from product comments |
| `totaledgeOR` | Double | Total edge from OptimizationResults |
| `Seq` | Int32 | Sequential row counter |
| `DataActStaSwitch` | Int32 | Activity station band switch |
| `intSubQtyTotal` | Int32 | Subassembly quantity total |
| `varAdjShlfQty` | Decimal | Adjusted shelf quantity |
| `strProjectID` | String | Current project ID |
| `dimensionToFraction` | String | Dimension formatted as fraction |
| `edgeAvecPerte` | String | Edge with waste (French) |
| `PortesPi2` | Double | Door square footage accumulator |
| `ProductVolume` | Double | Product volume accumulator |
| `TypeCoupe` | String | Cut type (user input via InputBox) |
| `TypeEmballage` | String | Packaging type (InputBox) |
| `TypePentures` | String | Hinge type (MessageBox) |
| `ReponsePentures` | String | Hinge response |
| `NomClient` | String | Client name extracted from WO name |
| `NomSection` | String | Section name extracted from WO name |
| `Commentaire` | String | Comment value |
| `strInfoDimensionPorte` | String | Door dimension text from prompt |
| `strInfoPentures` | String | Hinge info text from prompt |
| `strInfoLargeur` | String | Width info text from prompt |
| `strInfoHauteur` | String | Height info text from prompt |
| `strInfoProfondeur` | String | Depth info text from prompt |
| `decRunningProject` | Decimal | Running project time total |
| `decRunningPayroll` | Decimal | Running payroll time total |
| `decTotalProject` | Decimal | Grand total project time |
| `decTotalPayroll` | Decimal | Grand total payroll time |

### User-Controlled Variables (AllowUserValues=True)

| Variable | Type | Default | Purpose |
|---|---|---|---|
| `Dia_Router_302` | Decimal | 0 | Router bit diameter (shown in report header) |
| `Compagnie` | String | | Company name selection |
| `Processing_Station` | String | (GUID) | Processing station filter |
| `Add_Graphic_Bands` | Boolean | true | Toggle company logo/graphic display |
| `Markup` | Int32 | 40 | Markup percentage for estimating |
| `Overhead` | Int32 | 10 | Overhead percentage |
| `Sales_Tax_Percent` | Decimal | 10 | Sales tax percentage |
| `Buyout` | Boolean | true | Show buyout section |
| `Drafting` | Boolean | true | Show drafting section |
| `Manufacturing` | Boolean | true | Show manufacturing section |
| `Edgeband` | Boolean | true | Show edgebanding section |
| `Finishing` | Boolean | true | Show finishing section |
| `Finishing_Markup` | Int32 | | Finishing markup |
| `Product_Assembly` | Boolean | true | Show product assembly |
| `Hardware_Assembly` | Boolean | true | Show hardware assembly |
| `Inspection_Packaging` | Boolean | true | Show inspection/packaging |
| `Loading_Unloading` | Boolean | true | Show loading/unloading |
| `Shipping` | Boolean | true | Show shipping |
| `Installation` | Boolean | true | Show installation |
| `Customer_Quote` | Boolean | true | Enable customer quote sub-report |
| `Customer_Quote_TC` | Boolean | true | Enable customer quote T&C sub-report |
| `Shop_Quote` | Boolean | true | Enable shop quote sub-report |
| `Shop_Labor_Quote` | Boolean | true | Enable shop labor quote sub-report |
| `Display_Product_Prices` | Boolean | false | Show product price columns |
| `boolShowRoomInfo` | Boolean | false | Show room info grouping |
| `Custom_Name1/2/3` | String | | Custom line item labels |
| `Custom_Amount1/2/3` | Decimal | | Custom line item amounts |
| `TypeDeCoupe` | String | | Cut type selection (French) |

### Read-Only Expression Variables (auto-calculated)

| Variable | Type | Expression Purpose |
|---|---|---|
| `_strUnitType` | String | "I" or "M" — unit type for display labels |
| `_decUnitTypeConversionArea` | Decimal | Conversion factor for area (sq ft / sq m) |
| `_decUnitTypeConversionLength` | Decimal | Conversion factor for length (in / mm) |
| `_decUnitTypeConversionLin` | Decimal | Conversion factor for lineal (ft / m) |
| `_decUnitTypeConversionRoutesTable` | Decimal | Conversion for routes table |
| `_decUnitTypeConversionVolume` | Decimal | Conversion factor for volume |
| `Imperial_Conversion` | Boolean | Whether metric→imperial conversion is active |

---

## Common Scripting Patterns

### Pattern 1 — Reset and Accumulate (running total)
```vb
' BeginRenderEvent (or BeforePrintEvent on reset GroupHeader):
intRunningTotalSheets = 0

' RenderingEvent (or BeforePrintEvent on DataBand):
intRunningTotalSheets += PlacedSheets.Quantity
```
Display with `{intRunningTotalSheets}` — set `ProcessAt = End of Report` on the text component.

---

### Pattern 2 — Capture Named Prompt (EAV)
The most common pattern in Microvellum reports — reads specific prompts from ProductsPrompts:

```vb
' BeforePrintEvent on ProductsPrompts DataBand:
If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
ElseIf ProductsPrompts.Prompts.Name = "Right_Finished_End" Then
    strRightFEVar = ProductsPrompts.Prompts.Value
End If
```

**Bilingual variant** (uses globalization strings instead of hardcoded names):
```vb
If ProductsPrompts.Prompts.Name = Microvellum.Globalization.CultureStrings.LEFTFINENDUNDERSCORES Then
    strLeftFEVAr = ProductsPrompts.Prompts.Value
ElseIf ProductsPrompts.Prompts.Name = Microvellum.Globalization.CultureStrings.RIGHTFINENDUNDERSCORES Then
    strRightFEVar = ProductsPrompts.Prompts.Value
End If
```

**Multiple prompts in one band**:
```vb
If ProductsPrompts.Prompts.Name = "Texte_Dimension_Portes" Then
    strInfoDimensionPorte = ProductsPrompts.Prompts.Value
End If
If ProductsPrompts.Prompts.Name = "Texte_Pentures" Then
    strInfoPentures = ProductsPrompts.Prompts.Value
End If
If ProductsPrompts.Prompts.Name = "Texte_Côté_Fini" Then
    strCoteFini = ProductsPrompts.Prompts.Value
End If
```

---

### Pattern 3 — Show/Hide Bands Based on Variable
The most powerful user-controlled pattern — show/hide entire sections based on a Boolean variable:

```vb
' BeforePrintEvent on a PageHeader or GroupHeader:
IF Add_Graphic_Bands = False THEN
    Text_268.Top = 0
    Text_52.Top = 0.3
    Image18.Enabled = False
    GroupHeaderBand2.Height = 1.5
ELSE
    Text_268.Top = 1.5
    Text_52.Top = 2.1
    Image18.Enabled = True
    GroupHeaderBand2.Height = 3.2
END IF
```

**Show/hide entire sub-reports based on variable**:
```vb
IF Customer_Quote = False THEN
    CustomerQuote.Enabled = False
ELSE
    CustomerQuote.Enabled = True
END IF
```

**Show/hide multiple bands together**:
```vb
IF boolShowRoomInfo = True THEN
    GroupHeader4.Enabled = True
    GroupHeaderBand1.Enabled = True
    DataHardware.Enabled = True
    GroupFooterBand5.Enabled = True
ELSE
    GroupHeader4.Enabled = False
    GroupHeaderBand1.Enabled = False
    DataHardware.Enabled = False
    GroupFooterBand5.Enabled = False
END IF
```

---

### Pattern 4 — Dynamic CountData
Set a band's `CountData` property at runtime based on data:

```vb
' BeginRenderEvent — repeat a band once per sheet:
DataSheetQty.CountData = OptimizationResults.PlacedSheets.Quantity

' Repeat a band once per product quantity:
DataBand1.CountData = Products.Quantity
```

---

### Pattern 5 — Accumulate Item Numbers String
Build a comma/pipe-delimited list of item numbers as the report renders:

```vb
' BeforePrintEvent on DataBand:
ItemNumberStingVar = ItemNumberStingVar & "|" & "#" & Parts.Products.ItemNumber

' With quantities:
Me.varQtyItemNumberString = Me.varQtyItemNumberString + " #" + Parts.Products.ItemNumber + "(" + _
    (Totals.Sum(GroupHeader2, Parts.Quantity) * Parts.Products.Quantity).ToString + ")"
```

---

### Pattern 6 — InputBox for User Choice at Render Time
Prompts user with a dialog during rendering:

```vb
' BeforePrintEvent on ReportTitle or first band:
Dim reponse As String
Dim choix As Integer

reponse = InputBox("Choix à faire" & vbCrLf & "1 = ASSEMBLAGE" & vbCrLf & "2 = TENON", "Type de coupe", "")
If Integer.TryParse(reponse, choix) Then
    TypeCoupe = Choose(choix, "ASSEMBLAGE", "TENON", "USINAGE", "COUPE DE PANNEAUX", "ORIGINE")
Else
    TypeCoupe = reponse
End If
```

---

### Pattern 7 — MessageBox for Yes/No Choice
```vb
' C# syntax (some reports use C#):
System.Windows.Forms.DialogResult result = System.Windows.Forms.MessageBox.Show(
    "OUI = GOUJONS\n\nNON = VISSER",
    "Type de pentures",
    System.Windows.Forms.MessageBoxButtons.YesNoCancel,
    System.Windows.Forms.MessageBoxIcon.Question);

switch(result.ToString().ToUpper()) {
    case "YES": TypePentures = "GOUJONS"; break;
    case "NO":  TypePentures = "VISSER";  break;
    default:    TypePentures = "";         break;
}
```

---

### Pattern 8 — Format Edge Names into a String
Build a readable edge summary string from individual edge fields:

```vb
' BeforePrintEvent on Parts DataBand:
strEdgebanding = ""

If Parts.EdgeNameLeft <> "" Then
    strEdgebanding = Parts.EdgeNameLeft
End If

If strEdgebanding <> "" AndAlso Parts.EdgeNameBottom <> "" AndAlso Parts.EdgeNameBottom <> Parts.EdgeNameLeft Then
    strEdgebanding += ","
End If

If Parts.EdgeNameBottom <> Parts.EdgeNameLeft Then
    strEdgebanding += Parts.EdgeNameBottom
End If

If strEdgebanding <> "" AndAlso Parts.EdgeNameRight <> Parts.EdgeNameLeft AndAlso Parts.EdgeNameRight <> Parts.EdgeNameBottom Then
    strEdgebanding += ","
End If

If Parts.EdgeNameRight <> Parts.EdgeNameLeft AndAlso Parts.EdgeNameRight <> Parts.EdgeNameBottom Then
    strEdgebanding += Parts.EdgeNameRight
End If
```

---

### Pattern 9 — Convert Decimal to Fraction in Script
Custom fraction conversion when `MVFraction()` isn't available:

```vb
Dim fracString As String
Dim maDecimal As Decimal
Dim monEntier As Integer
Dim num As Integer
Dim den As Integer
Dim decimalAConvertir As Decimal

den = 32
decimalAConvertir = Parts.Width
maDecimal = decimalAConvertir Mod 1
monEntier = Math.Floor(decimalAConvertir)
num = CInt(Math.Floor(maDecimal * den + 0.5))

If num = 0 Then
    fracString = monEntier.ToString
ElseIf num = den Then
    fracString = (monEntier + 1).ToString
Else
    Do Until num Mod 2 = 1
        num = CInt(num / 2)
        den = CInt(den / 2)
    Loop
    If monEntier > 0 Then
        fracString = monEntier & " " & num & "/" & den
    Else
        fracString = num & "/" & den
    End If
End If
dimensionToFraction = fracString
```

---

### Pattern 10 — Extract Client Name from Work Order Name
```vb
Dim sTemp As String
Dim PosUnderscore1 As Integer
Dim PosUnderscore2 As Integer

PosUnderscore1 = Products.WorkOrderName.IndexOf("_")
PosUnderscore2 = Products.WorkOrderName.IndexOf("_", PosUnderscore1 + 1)

NomClient = Substring(Products.WorkOrderName, PosUnderscore1 + 1, PosUnderscore2 - PosUnderscore1 - 1)
```

---

### Pattern 11 — Dynamic Component Styling in Script
Change component appearance at runtime:

```vb
' Change text color based on data:
If Parts.Comments = "" Then
    txtComments.Brush = New StiSolidBrush(Color.Transparent)
    lblComments.TextBrush = New StiSolidBrush(Color.White)
Else
    txtComments.Brush = New StiSolidBrush(Color.Black)
    lblComments.TextBrush = New StiSolidBrush(Color.Black)
End If

' Change font dynamically:
Text10.Font = New Font("Arial", 12, FontStyle.Bold)
Text4.Font = New Font("Arial Black", 12, FontStyle.Bold)

' Change dock style:
Text10.DockStyle = DockStyle.Left

' Resize a band:
DataProducts.Height = 0.25
```

---

### Pattern 12 — Conditional Band Enable Based on Estimating Type
```vb
If (MMGetEstimatingType = 1) Then
    ProductCostsData.Enabled = True
ElseIf (MMGetEstimatingType = 0) Then
    ProductCostsData.Enabled = False
End If
```

---

### Pattern 13 — Accumulate Values from Prompts
```vb
If (Prompts.Name = "Pi2_Portes") Then
    PortesPi2 += ProductsPrompts.Prompts.Value * ProductsPrompts.Products.Quantity
ElseIf (Prompts.Name = "Product_Volume") Then
    ProductVolume += ProductsPrompts.Prompts.Value * ProductsPrompts.Products.Quantity
End If
```

---

### Pattern 14 — Store Drawer Width from Prompt
```vb
' BeforePrintEvent on ProductsPrompts DataBand:
decDrawerWidth = Decimal.Parse(ProductsPrompts.Prompts.Value)

' Then use in expression on product row:
{IIF(MVSubNamesDrawerWidth(Subassemblies.Name),
     MVValueFormat(Decimal.Parse(IIF(ht(Subassemblies.LinkIDParentProduct) = Nothing, 0,
     ht(Subassemblies.LinkIDParentProduct)))),
     MVValueFormat(Subassemblies.Width))}
```

---

### Pattern 15 — Activity Time Calculation
```vb
' BeforePrintEvent on activities DataBand:
If Activities.Type = 4 Then
    decRunningProject = decRunningProject + (Activities.ActiveTime)/60
    Me.DataProjectActivities.Enabled = True
ElseIf Activities.Type = 6 Then
    decRunningPayroll = decRunningPayroll + (Activities.ActiveTime)/60
    Me.DataProjectActivities.Enabled = False
End If

' Convert minutes to HH:MM display:
{Math.Floor((Sum(Parts.dec501Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Parts.dec501Labor)),0).ToString("mm")}
```

---

## Common Grouping Conditions (from real reports)

Most frequently used group conditions across the 100+ report library:

| Condition | Reports | Used For |
|---|---|---|
| `{Parts.MaterialName}` | 49x | Group cut parts by material |
| `{Products.RoomName}` | 29x | Group products by room |
| `{Hardware.Name}` | 29x | Group hardware by name |
| `{Parts.Name}` | 23x | Group by part name |
| `{PlacedSheets.Name}` | 21x | Group sheets by material name |
| `{PlacedSheets.Width}` | 21x | Group by sheet width |
| `{PlacedSheets.Length}` | 21x | Group by sheet length |
| `{Edgebanding.Name}` | 19x | Group edgebanding by name |
| `{Products.Projects.Name}` | 18x | Group by project |
| `{Parts.CutPartWidth}` | 12x | Group by cut width |
| `{decimal.parse(Products.ItemNumber)}` | 7x | Group by item number (numeric sort) |
| `{PlacedSheets.Index}` | 7x | Group by sheet index |
| `{Parts.EdgeNameBottom}{Parts.EdgeNameLeft}{Parts.EdgeNameRight}{Parts.EdgeNameTop}` | 6x | Group by all 4 edge names combined |
| `{Products.ItemNumber+100}` | 6x | Offset item number for sort ordering |
| `{Parts.Products.RoomName}` | 4x | Group parts by their product's room |
| `{OptimizationResults.Parts.MaterialName}` | 4x | Group OR by material |
| `{PlacedSheets.WorkOrderBatches.Name}` | 4x | Group by batch name |
| `{ProductsPrompts.Products.ProductSpecGroupName}` | 3x | Group by spec group |
| `{Parts.Subassemblies.Height}` | 3x | Group by sub-assembly height |

---

## Me. Prefix in Scripts

The `Me.` prefix refers to the current report object. Use it when:
- Setting properties on bands from a script: `Me.DataProducts.Height = 0.25`
- Accessing variables declared in the report: `Me.varQtyItemNumberString`
- Setting properties on sub-reports: `Me.SubReport1.Enabled = False`

Both `Me.ComponentName.Property` and `ComponentName.Property` work —
`Me.` is more explicit and avoids naming conflicts.

---

## Important Notes for Microvellum Scripts

1. **VB.Net only** — Microvellum uses VB.Net. Some reports in the library use C# (MessageBox example above) but VB.Net is the standard.

2. **Variables must be in Dictionary** — Never use `Dim` inside scripts to store values that need to persist across rows. Use Dictionary variables.

3. **`Dim` is fine for local variables** — within a single script execution (one row), `Dim` variables work fine for intermediate calculations.

4. **HTML encoding in SDF** — Scripts stored in SDF files use XML encoding: `&amp;` = `&`, `&lt;` = `<`, `&gt;` = `>`. When reading exported scripts they may appear encoded.

5. **ProcessAt = End of Report** — Text components displaying running totals must have this set, otherwise they show the value at first render time (usually 0).

6. **Reset pattern** — Always reset accumulator variables in a BeginRenderEvent or a GroupHeader's BeforePrintEvent. Forgetting to reset causes values to carry over between groups.
