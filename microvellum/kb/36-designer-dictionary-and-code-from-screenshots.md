# kb/36-designer-dictionary-and-code-from-screenshots.md

## Source
Captured directly from Stimulsoft Report Designer screenshots (report: `--Essens-Validation`, build 260519-112642, May 2026).

---

## 1. Dictionary Panel — Complete Structure

The Dictionary panel (right side, "Dictionary" tab) has this exact tree structure:

```
Data Sources
  └── NewDataSet
        ├── Projects
        ├── Hardware
        ├── Parts
        ├── Products
        ├── ProductsPrompts
        ├── Prompts
        └── Subassemblies
Business Objects
Variables
System Variables
Functions
  ├── Data
  ├── Date Time
  ├── Drawing
  ├── Math
  ├── Programming
  ├── Strings
  └── Totals
Resources
```

**Key point:** The top-level dataset is always called `NewDataSet`. All Microvellum tables live inside it.

---

## 2. Dictionary — "New" Button Dropdown Options

Clicking the **New** button dropdown reveals:
- New Data Source
- New Data Transformation
- New Business Object
- New Relation
- New Category
- New Variable
- New Function
- New Resource

---

## 3. Dictionary — "Actions" Button Dropdown Options

Clicking the **Actions** button dropdown reveals:
- New Dictionary…
- Open Dictionary…
- Merge Dictionary…
- Save Dictionary As…
- Import XML Schema…
- Export XML Schema…
- Merge XML Schema…
- Synchronize
- Embed all data to resources
- Data Monitor

---

## 4. Complete Field Lists by Table

### 4.1 Projects
Fields: Architect, Contractor, DateCreated, DateLastOpened, Draftsman, Estimator, GeneralContact, IsInactive, JobAddress, JobDescription, JobEMail, JobFax, JobNumber, JobPhone, LinkID, LinkIDCategory, LinkIDCustomerCompany, LocationCoordinates, Modified, Name, PrintFlag, ProjectBudget, ProjectManager, ProjectNumber, ScheduledCompletionDate, ScheduledStartDate, TotalProjectCost, Type, ID

### 4.2 Products
Fields: ActivityPath, ActivityPathShort, AncorType, Angle, Comments, Comments1, Comments2, Comments3, CopiedLinkIDList, DateShipped, Depth, DrawIndex, Extruded, Height, IsBuyOut, ItemNumber, JPegName, JPegStream, LinkID, LinkIDCategory, LinkIDLibrary, LinkIDLocation, LinkIDProductGroup, LinkIDProject, LinkIDRelease, LinkIDSpecificationGroup, LinkIDWall, LinkIDWorkOrder, Modified, Name, PerfectGrainChar, PrintFlag, PrintFlags, ProductSpecGroupName, Quantity, QuantityShipped, QuoteName, RoomComponentType, RoomName, Row_ID, ScanCode, ShippingTicketName, TiffName, TiffStream, Type, UITreeFilter, Width, WMFName, WMFStream, WorkBook, WorkOrderName, X, Y, Z, ID, CopiedLinkID

### 4.3 Parts
Fields: AdjustedCutPartLength, AdjustedCutPartWidth, Barcode, BasePoint, BasePointX, BasePointY, BasePointZ, Code, CodeFormula, Comments, Comments1, Comments2, Comments3, CutPartLength, CutPartWidth, DontIncludeRoutesInNextBorder, DrawToken2DEv, DrawToken3D, DXFFileName, EdgeNameBottom, EdgeNameBottomWMF, EdgeNameLeft, EdgeNameLeftWMF, EdgeNameRight, EdgeNameRightWMF, EdgeNameTop, EdgeNameTopWMF, EdgeSequence, FacesBarcode, FaceFileName, FileName, FinishPriority, FullFaceName, FullFileName, Grain, GrainFormula, HandlingCode, HandlingCodeFormula, HatchType, HioreBarcode(Left/Lower/Right/Upper), HioreFileName(Left/Lower/Right/Upper), Index, InventoryAvailableQty, InventoryCurrentQty, InventoryMinQty, IrregularShape, IsFormulaMaterial, LabelPosition, Length, LinkID, LinkIDBottomFaceRendering, LinkIDCategory, LinkIDCoreRendering, LinkIDDefaultVendor, LinkIDEQPart, LinkIDMaterial, LinkIDParentSubAssembly, LinkIDProcessingStations, LinkIDProduct, LinkIDProject, LinkIDSheetSize, LinkIDSubAssembly, LinkIDTopFaceRendering, LinkIDVendor, LinkIDWorkOrder, Location1, Location2, MachinePoint, MarkUp, MarkUpFormula, MaterialCode, MaterialComments, MaterialCommentsFormula, MaterialFlipSetting, MaterialLaborValue, MaterialLaborValueFormula, MaterialName, MaterialThickness, MaterialType, MaterialXData1, MaterialXData1Formula, MaterialXData2, MaterialXData2Formula, MaterialXData3, MaterialXData3Formula, Modified, Name, OverProductionQuantity, OverrideCutPartLength, OverrideCutPartWidth, Par1, Par2, Par3, PartType, PerfectGrainCaption, PrintFlag, Quantity, Region, RemoveRoutesOutsideBorder, RotationX, RotationY, RotationZ, Row_ID, RunFieldNameFace5, ScanCode, SkipSpreadsheetSync, Thickness, TiffStream, TotalQuantity, Type, UDID, UnderProductionQuantity, UnitType, VendorCost, WasteFactor, WasteFactorFormula, Width, WMFName, WMFNameFace5, WMFStream, WMFStreamFace5, WMFStreamDimensioned, WMFStreamFace5Dimensioned, XD02–XD18, ID

### 4.4 Hardware
Fields: BasePoint, BasePointX, BasePointY, BasePointZ, Code, CodeFormula, Comments, Comments1, Comments2, Comments3, Depth, DrawIndex, Grain, GrainFormula, HandlingCode, HandlingCodeFormula, HatchType, Height, Index, InventoryAvailableQty, InventoryCurrentQty, InventoryMinQty, IsFormulaMaterial, JPegName, JPegStream, LinkID, LinkIDBottomFaceRendering, LinkIDCategory, LinkIDCoreRendering, LinkIDDefaultVendor, LinkIDEQPart, LinkIDMaterial, LinkIDParentSubAssembly, LinkIDProcessingStations, LinkIDProduct, LinkIDProject, LinkIDSheetSize, LinkIDSubAssembly, LinkIDTopFaceRendering, LinkIDVendor, LinkIDWorkOrder, MarkUp, MarkUpFormula, MaterialCommentsFormula, MaterialFlipSetting, MaterialLaborValue, MaterialLaborValueFormula, MaterialXData1, MaterialXData1Formula, MaterialXData2, MaterialXData2Formula, MaterialXData3, MaterialXData3Formula, Modified, Name, PartType, Quantity, Region, RotationX, RotationY, RotationZ, ScanCode, Thickness, TotalQuantity, Type, UDID, UnderProductionQuantity, UnitType, VendorCost, WasteFactor, WasteFactorFormula, Width, ID

### 4.5 Subassemblies
Fields: ActivityPath, ActivityPathShort, Angle, BayPosition, Comments, Comments1, Comments2, Comments3, ContainsSubassemblies, Depth, DrawIndex, Height, IsBuyOut, JPegName, JPegStream, LinkIDCategory, LinkIDLibrary, LinkIDParentProduct, LinkIDParentSubassembly, LinkIDProject, LinkIDWorkOrder, Modified, ModifiedRowID, Name, PerfectGrainCaption, Quantity, ScanCode, TiffName, TiffStream, Type, Width, WMFName, WMFStream, WorkBook, X, Y, Z, ID

### 4.6 ProductsPrompts
Fields: LinkIDProduct, LinkIDPrompt, LinkIDSubassembly, LinkIDWorkOrder, ID

### 4.7 Prompts
Fields: ControlType, HideOnReports, IsQuantity, LinkID, LinkIDCategory, LinkIDProduct, LinkIDSubassembly, Modified, Name, Type, Value, ID

---

## 5. System Variables (in Dictionary → System Variables)

These are available in any expression with no data source needed:

| Variable | Description |
|---|---|
| Column | Current column number |
| Line | Current line number |
| LineThrough | Line through all groups |
| LineABC | Line as letter (A, B, C…) |
| LineRoman | Line as Roman numeral |
| GroupLine | Line within current group |
| PageNumber | Current page number |
| PageNumberThrough | Page number through all report |
| PageNofM | "Page X of Y" string |
| PageNofMThrough | PageNofM through all report |
| TotalPageCount | Total pages |
| TotalPageCountThrough | Total pages through all report |
| IsFirstPage | True on first page |
| IsFirstPageThrough | True on first page through |
| IsLastPage | True on last page |
| IsLastPageThrough | True on last page through |
| PageCopyNumber | Copy number when printing multiple copies |
| ReportAlias | Report alias |
| ReportAuthor | Report author |
| ReportChanged | Date report was last changed |
| ReportCreated | Date report was created |
| ReportDescription | Report description text |
| ReportName | Report name (can be changed via ReportName property) |
| Time | Current time |
| Today | Current date |

---

## 6. Code Tab — Standard VB.Net Script Structure

Every Microvellum report starts with this boilerplate in the Code tab:

```vb
Imports System
Imports System.Drawing
Imports System.Windows.Forms
Imports System.Data
Imports Stimulsoft.Controls
Imports Stimulsoft.Base.Drawing
Imports Stimulsoft.Report
Imports Stimulsoft.Report.Dialogs
Imports Stimulsoft.Report.Components
Imports Microvellum.Globalization
Imports Microvellum.Objects

Namespace Reports
    Public Class Report
        Inherits Stimulsoft.Report.StiReport

        Public Sub New()
            MyBase.New
            Me.InitializeComponent
        End Sub

        ' --- MV Bridge Functions (user-modifiable) ---

        Private Function MVGetNumberFormat() As String       ' (01)
            Return Microvellum.BusinessManagement.Reports.clsReport.GetNumberFormatMV
        End Function

        Private Function MVGetAccuracy() As String           ' (02)
            Return Microvellum.BusinessManagement.Reports.clsReport.GetAccuracyMV
        End Function

        Private Function MVGetUnitType() As String           ' (03)
            Return Microvellum.BusinessManagement.Reports.clsReport.GetUnitTypeMV
        End Function

        Private Function MVGetConvertToMetric() As String    ' (04)
            Return Microvellum.BusinessManagement.Reports.clsReport.GetConvertToMetricMV
        End Function

        Private Function MVFraction(dblInputValue As Double) As String  ' (05)
            Return Microvellum.BusinessManagement.Reports.clsReport.FractionMV(dblInputValue)
        End Function

        ' (07) MVValueFormat(decInputValue As Decimal) As String
        ' (08) MVPartArea(decWidth, decLength As Decimal, intQty As Int32) As String
        ' (09) MVLinealUnitsDisplay(dblQtyLength As Double) As String
        ' (10) MVThicknessFormat(decInputValue As Decimal) As String
        ' (11) MVInchesToFeetInches(decInputData As Decimal) As String
        ' (12) MVBoardUnits(decWidth, decLength, decThickness As Decimal, intQty As Int32) As String
        ' (14) MVLocationName(strComments As String) As String
        ' (15) MVBatchString(ByVal strBatchString As String) As String
        ' (16) MVModifiedScrapName(strComments As String, strMaterial As String) As String
        ' (17) MVSubNamesDrawerWidth(ByVal strSubName As String) As Boolean
        ' (20) MVParseLinkID(ByVal strInputString As String, ByVal intIndex As Integer) As String
        ' (21) MVEdgebandPosition(ByVal strPartMP As String, ByVal strPicPosition As String) As String
        ' (22) MVMachinePointValue(ByVal strPartMP As String) As String
        ' (23) MVRotatedPart(ByVal strPartMP As String) As Boolean
        ' (24) MVFinishedEndChar(ByVal strLeftFEPrmptVal As String, ByVal strRightFEPrmptVal As String) As String

        #Region "StiReport Designer generated code – do not modify"
        #End Region "StiReport Designer generated code – do not modify"
    End Class
End Namespace
```

**Rules for the Code tab:**
- Functions numbered 01–24+ are MV bridge functions — comments say "may be user modified"
- The `#Region` block at the bottom is auto-generated — **never touch it**
- Add custom functions above the `#Region` block
- All functions call through to `Microvellum.BusinessManagement.Reports.clsReport.*MV()`

---

## 7. Report Tree Panel

The **Report Tree** tab (bottom-right, next to Properties and Dictionary) shows the report's component hierarchy:

```
[report name + build number]
  └── Page1
        └── [bands and components listed here]
```

For `--Essens-Validation`: shows as `--Essens-Validation 260519-112642 → Page1`.

This panel is useful for selecting a specific band or component when it's hard to click on the canvas.

---

## 8. Properties Panel — Page Properties (Complete)

When Page1 is selected, the Properties panel shows:

**1. Page**
- Paper Size: Custom (or standard sizes)
- Paper Source of First Page
- Paper Source of Other Pages
- Page Width: 21 (cm)
- Page Height: 29.7 (cm)
- Orientation: Portrait
- Watermark: (Watermark)
- Watermark Style
- Margins: 1,1,1,1
- Number of Copies: 1

**2. Page Additional**
- Mirror Margins: False
- Stretch to Print Area: False
- Stop Before Print: 0
- Title before Header: False
- Unlimited Height: False
- Unlimited Breakable: **True** (important — allows bands to break across pages)
- Segment per Width: 1
- Segment per Height: 1

**3. Columns**
- Columns: 0
- Column Width: 0
- Column Gaps: 0
- Gap After Last Column: True
- Right to Left: False

**4. Appearance**
- Border: None
- Brush: Solid
- Conditions: [No Conditions]
- Component Style

**5. Behavior**
- Enabled: True
- Interaction: (Interaction)
- Print on Previous Page: False
- Print Headers and Footers: False
- Reset Page Number: False

**6. Design**
- (Name): Page1
- (Alias)
- (Icon): [Not Assigned]
- Large Height: False
- Large Height Factor: 4

**7. Export**
- Excel Sheet: [checkbox]

---

## 9. Practical Notes from Screenshots

- **XD02–XD18** are extra data fields on the Parts table — useful for custom data passed from the library.
- **ProductSpecGroupName** on Products maps to the Specification Group assigned to the product in the library.
- **CopiedLinkID** on Products tracks copied/cloned products.
- **UITreeFilter** on Products is used for filtering in the MV UI tree — rarely needed in reports.
- **WorkBook** appears on both Products and Subassemblies — links to the Excel workbook.
- **WMFStreamDimensioned** and **WMFStreamFace5Dimensioned** on Parts are dimensioned drawing streams.
- The **Prompts** table (separate from ProductsPrompts) contains the prompt definitions (Name, Type, ControlType) while **ProductsPrompts** contains the actual values per product instance.
