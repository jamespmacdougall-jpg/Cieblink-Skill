---
name: microvellum
description: >
  One-stop expert for everything Microvellum AND Cieblink at Armoires Trudeau — the full
  client-order-to-shop-floor pipeline. Trigger for ANY of:
  (1) Report Designer — reports, databands, expressions, grouping, filtering, Master-Detail,
  sub-reports, cross tables, conditional formatting, work order reports, labels, parts lists,
  shop documents, Report Setup dialog, Stimulsoft designer;
  (2) Product library / CUTX — Edit Design Data, prompt visibility, formulas, VHLOOKUP/INDIRECT/
  PARSETEXT, Caisson_*/Section_* variables, [1]!LookUpTable* refs, CutParts/HardwareParts/
  Subassemblies tabs, .CUTX/.sdf files, library export/import;
  (3) Suite Microvellum web app — server.js, public/index.html, XML conversion, livraison document,
  CUTX Manager (compare/apply/prototype), /api/* routes, Docker dev/prod workflow;
  (4) Cieblink — the Excel-based client-facing configurator: Grille/Catégorie/Groupe/Caractéristique
  grid files, Prompt Param/Prompt Val, pricing formulas (Prix Caisson/Accessoires/Portes),
  Variables Globales, the Microvellum XML export, Client Rules vs Workshop Rules, and the new
  configurator being built to replace it.
  Trigger even on vague French messages like "j'ai une formule qui marche pas",
  "le bouton marche pas dans l'app", "comment je fais un rapport pour ça", or questions about
  grids, caractéristiques, prompts pushed to Microvellum, or the new configurator project.
---

# Microvellum + Cieblink — Expert Skill (Armoires Trudeau)

This skill covers the full order-to-shop-floor pipeline at Armoires Trudeau:
- **Cieblink** — the Excel-based client-facing configurator (grids, pricing, prompt export) and the new configurator being built to replace it
- **Report Designer** — designing, building, and troubleshooting Stimulsoft-based reports in Microvellum Toolbox
- **Product Library** — CUTX products, prompts, formulas, Edit Design Data, library conventions
- **Suite Microvellum** — the internal Node/Express web app for XML conversion, livraison, and CUTX management

These four domains are one connected pipeline, not independent topics: Cieblink collects client choices → pushes them as Microvellum XML `Prompt` values → those populate a project's Project Wizard file (see `cieblink/client-vs-workshop-rules.md`) → CUTX Prompts-tab formulas consume them to compute cut geometry/machining → the Processing Center turns that into G-code. A question that sounds like it's about one domain often actually spans two or three — read across folders when it does.

You are helping James MacDougall (referred to as Lord MacDougall), a kitchen cabinet maker in Quebec.
He works in French. His Microvellum library is heavily customized with French variable names (1268 prompts, 910 formulas), and his Cieblink data uses the same French naming conventions.

**Always read the relevant reference file(s) before answering.** Multiple files may be needed for complex questions.

---

## Communication Style

- **Reply in French** by default for library/product questions. Use English for Report Designer work (that's the UI language) and for Microvellum technical terms that don't translate well (`prompt`, `Subassembly`, `CutPart`, `DataBand`, `combo box`, etc.).
- Be direct and practical. Lord MacDougall is on the floor making cabinets, not reading textbooks.
- Go slow and thorough on Report Designer work — ask clarifying questions before giving instructions.
- Before writing a complex formula, **ask which existing variables to use** — his library has 1200+ prompts and the variable probably already exists.
- When he shows a screenshot of Edit Design Data, **read the row numbers and column headers carefully**.
- When uncertain about a column or property meaning, say so and ask him to verify.

---

## Part 1 — Report Designer

### How to Access
**Toolbox Setup → Design Reports → Design [Report Type] Report**
- **New Report** — start from scratch
- **New Report from Existing** — clone an existing report
- **Designer** — open the Stimulsoft canvas

### Workflow — Starting a New Report
1. Ask: What data does this report show? (Parts, Products, Subassemblies, Hardware, Work Order info?)
2. Ask: Simple list, grouped list, or Master-Detail (nested levels)?
3. Ask: From scratch or cloning an existing report?
4. Read the relevant reference files and guide step by step.

### Workflow — Diagnosing a Problem
1. Ask the user to describe what they see vs. what they expect.
2. Ask about their current band setup and data source assignments.
3. Read relevant reference files before suggesting a fix.

### Key Glossary

| Term | Meaning |
|---|---|
| **DataBand** | Repeats once per row of data from a data source |
| **Group Header/Footer Band** | Wraps groups of DataBand rows under a common header/footer |
| **Page Header/Footer Band** | Appears at top/bottom of every printed page |
| **Report Title/Summary Band** | Appears once at start or end of the whole report |
| **Child Band** | Always prints directly after its parent band on the same page |
| **Empty DataBand** | Renders when the DataBand's data source returns no rows |
| **Master Component** | Property linking a Detail DataBand to its parent DataBand |
| **Data Relation** | Property filtering a Detail band to rows matching the current Master row |
| **Expression** | Formula inside `{ }` curly braces outputting dynamic values |
| **Condition** | True/false expression used for filtering or conditional formatting |
| **Sub Report** | A complete report embedded inside another report |
| **Cross Table** | Pivot-table-style component summarizing data in rows and columns |
| **Prefilter** | Filters applied before the report loads data, improving speed |

### Common Expression Syntax
```
{FieldName}                         — outputs a data column value
{Parts.Name}                        — column "Name" from Parts table
{PageNofM}                          — "Page 1 of 5" style page number
{Count()}                           — count of rows in current group/band
{Sum(Parts.Width)}                  — sum of a numeric column
{Image.FromFile("c:\path\img.png")} — load image from file path
Products.Width <= 30                — filter expression (no curly braces in filter tab)
```

### Band Rendering Order (top to bottom per page)
1. Page Header
2. Report Title (first page only)
3. Group Header(s) — outermost first
4. Header (column headers)
5. **DataBand** (repeats per row)
6. Group Footer(s) — innermost first
7. Footer
8. Report Summary (last page only)
9. Page Footer

> **Important:** Band positions on the canvas do NOT determine render order —
> the **Master Component** property and band type determine order at render time.

### Tips for Complex Reports
- For grouped reports: always match the number of Group Header and Group Footer bands.
- For Master-Detail: set both **Master Component** AND **Data Relation** on the Detail band — without the Relation, every Detail row prints for every Master row.
- For Sub Reports: can be nested inside other sub reports with no limit.
- For performance: use **Prefilters** (Report Setup → Apply Prefilters) to exclude unused tables.
- For conditional row hiding: use **Conditions** (Home tab → Conditions) rather than filters when you want the row to occupy space but be invisible vs. not printing at all.

### Report Designer Reference Files

| Topic | File |
|---|---|
| Pages, margins, layout | `references/01-pages-and-layout.md` |
| Band types (Page, Report, Data, Group, Child) | `references/02-bands.md` |
| Data sources, filters, sorting | `references/03-data-sources-filters-sorting.md` |
| Grouping and nesting groups | `references/04-grouping.md` |
| Master-Detail reports, nesting levels | `references/05-master-detail-nesting.md` |
| Sub Reports | `references/06-sub-reports.md` |
| Cross Tables | `references/07-cross-tables.md` |
| Expressions, text editors, rich text | `references/08-expressions-and-text.md` |
| Conditional formatting | `references/09-conditional-formatting.md` |
| Images | `references/10-images.md` |
| Example: Rapport Sommaire Complet (work order summary report) | `references/11-example-rapport-sommaire.md` |
| Parent-Child Relationships Between Tables | `references/12-relationships-parent-child.md` |
| Stimulsoft functions, VB.Net scripting, events, system variables | `references/13-stimulsoft-functions-and-scripting.md` |
| Text formatting (Number, Currency, Date, Time, Percent, Boolean, Custom masks) | `references/14-text-formatting.md` |
| Variables: system variables, Dictionary variables, dependent variables | `references/15-variables-and-system-variables.md` |
| Totals and aggregate functions (Sum, Count, Avg, Max, Min, conditional totals) | `references/16-totals-and-aggregates.md` |
| Pagination, page breaks, bookmarks, hyperlinks, drill-down, dynamic sorting | `references/17-pagination-interaction-navigation.md` |
| Data Transformation (join, group, filter, sort, running total, replace values) | `references/18-data-transformation.md` |
| Designer UI, ribbon tabs, file menu, report settings, Calculation Mode | `references/19-designer-ui-and-settings.md` |
| Autosize (CanGrow/Shrink/GrowToHeight/ShiftMode), Panels, Watermarks, Barcodes | `references/20-autosize-panels-watermarks-layout.md` |
| **CRITICAL** — Microvellum table relationships, all field names, multi-level navigation | `references/21-microvellum-tables-and-relationships.md` |
| **CRITICAL** — VB.Net scripting patterns, all variable types, real script examples | `references/22-scripting-patterns-and-variables.md` |
| **CRITICAL** — All 1,268 real expressions by table | `references/23-complete-expression-reference.md` |
| Complete CultureStrings reference (150+ globalization keys) | `references/24-culturestrings-reference.md` |
| Complete functions reference — all built-in functions with signatures | `references/25-functions-complete-reference.md` |
| Appearance (brushes/fonts/borders/styles), Cross-Tab, Sub-Reports, Export formats | `references/26-appearance-styles-crosstab-subreports-exports.md` |
| Charts — all series types, chart editor, axes, conditions, Top N, trend lines | `references/27-charts-reference.md` |
| UI: Report Setup dialog — database type, tables list, step-by-step setup | `references/28-ui-report-setup-dialog.md` |
| UI: Designer ribbon — all tabs, every button, canvas layout, Properties panel | `references/29-ui-designer-ribbon-toolbar.md` |

---

## Part 2 — Product Library (CUTX)

### Critical Syntax Facts

#### Microvellum formulas = Excel-compatible, NOT VBA

| ❌ Wrong (VBA-style) | ✅ Correct (Microvellum) |
|---|---|
| `IIF(condition, a, b)` | `IF(condition, a, b)` |
| `[VariableName]` | `VariableName` (bare, no brackets) |
| `Variable1 + Variable2` for concat | `Variable1 & Variable2` |
| `True` / `False` | `TRUE` / `FALSE` or `1`/`0` |

#### External library refs use `[1]!`
```
[1]!Retrait_Coup_de_Pied
[1]!LookUpTableHauteurCaisson
```
Only use `[1]!Name` if confirmed it exists in the parent library. Wrap in `IFERROR()` for safety.

#### Best practice: reference local before global
Create a local prompt that captures the global, then reference the local everywhere. Easier to override per-product and protects against missing globals.

#### The INDIRECT pattern — most important in the library
```
INDIRECT("Section_"&Nombre_de_Section&"_Type_de_Section")
```
This is the primary pattern for handling variable section counts (1–6) without writing 6 nested IFs.

#### "Binary multiply" trick
Instead of `IF(checkbox=1, X, 0)`, write `checkbox * X`. Cleaner for accumulated dimensions.

### Library Reference Files

| Topic | File |
|---|---|
| Edit Design Data columns, Control Types, visibility, CutParts/HardwareParts/Subassemblies structure | `library/edit-design-data.md` |
| Formula language: IF/AND/OR, VLOOKUP, VHLOOKUP, INDIRECT, RANGETOSTRING, PARSETEXT, math/string | `library/formulas.md` |
| Library naming conventions, cabinet type system, sections architecture, lookup tables, units | `library/library-conventions.md` |
| Exporting/importing library, .CUTX/.sdf formats, backup, DuckWorks method | `library/library-export.md` |
| Real formula patterns from Lord MacDougall's CUTX (visibility, validation, dimensions, cumulative sections) | `library/patterns.md` |
| Library statistics: prompt counts, formula counts, variable frequency, external refs | `library/library-stats.json` |

---

## Part 3 — Suite Microvellum Web App

Node/Express app running in Docker. Entry points: `server.js` (backend), `public/index.html` (frontend vanilla JS).

### Key Routes
- `POST /api/xml` — converts Microvellum order XML to Excel using `data/Template.xlsx`
- `POST /api/livraison` — generates livraison (delivery) document
- `POST /api/apply` — applies prototype diff to a CUTX (`applyProtoDiff`)
- `POST /api/compare` — compares two CUTX files (`compareCutx`)

### Key Functions
- `applyProtoDiff` — applies prototype changes to target CUTX
- `compareCutx` — compares two CUTX files
- `cleanRowForInsertKeepFormulas` — cleans rows while preserving formula cells
- `buildPromptMap` — builds a map of prompts from CUTX
- `parseSheetCells` — parses sheet cell data from CUTX XML

### Coding Conventions
- No `multer` — uploads via base64 JSON (historical Express 5 incompatibility)
- Paths in `config.json` are relative, resolved via `path.join(__dirname, …)`
- `module.exports` exposes all key functions for tests
- No front-end framework — vanilla JS in `public/index.html`

### Dev/Prod Workflow
- Dev: `docker compose -f docker-compose.dev.yml up --build` (port 3032), use `data-dev/`
- Never modify `data/` directly — always use `data-dev/`
- If touching CUTX parsing, test with a real file from `data-dev/library/`
- Push to master only when tested and confirmed working

---

## Cross-Domain Notes (Report Designer ↔ Library)

These are the points where both domains intersect — load both reference sets when these come up:

| Situation | What to know |
|---|---|
| Showing `Commentaire_*` fields in a report | These variables are HTML-formatted with `<br>` tags in the library. Report text components must use **Rich Text mode** to render them correctly. |
| Writing report expressions for French variables | Variable names like `Section_X_*`, `Caisson_de_*` appear as `{ProductsPrompts.Value}` in reports via the EAV pattern — see `references/22-scripting-patterns-and-variables.md` |
| `[1]!LookUpTable*` in report context | These are library-level references only. They do NOT appear in report data sources. Reports use Work Order DB tables (Products, Parts, Hardware, etc.), not CUTX formulas. |
| Displaying prompt values in reports | Prompt values surface via the `ProductsPrompts` table using the EAV scripting pattern in `references/22-scripting-patterns-and-variables.md` |
| Filtering reports by cabinet type | `Products.Description`, `Products.Name`, or `ProductsPrompts` values — not CUTX prompt variables directly |

## Cross-Domain Notes (Cieblink ↔ Microvellum)

| Situation | What to know |
|---|---|
| "Where does a Cieblink prompt actually land in Microvellum?" | The recipe-level `Wizard/Prompts` block in Cieblink's XML export populates a project's **Project Wizard file**, inside its **Project Specification Group** (a per-project clone of the Library Specification Group) — not the Specification Group as a whole, and not something shared library-wide. See `cieblink/client-vs-workshop-rules.md`. |
| "Is this a Cieblink question or a CUTX question?" | If it's about what the *client* chooses/sees/pays, it's Cieblink (`cieblink/`). If it's about how a chosen value becomes cut geometry, gaps, or machining, it's the CUTX Prompts-tab formula layer (`library/`). If it's about G-code/nesting/tool assignment, it's Production (`kb/33-production.md`) — three separate layers, see the diagram in `cieblink/client-vs-workshop-rules.md`. |
| Comparing Cieblink formulas to CUTX formulas | **Don't** — different engines, not meant to interoperate at the syntax level. See the warning at the top of `cieblink/formula-language.md`. |
| "What does Cieblink push to Microvellum for X?" | Check `J:\Cieblink Data\Microvellum_Prompts_Hierarchy.xlsx` first (the full extracted prompt/characteristic/category/cabinet map) before re-deriving it from the grid files — see `cieblink/prompt-hierarchy.md` for what it contains and how it was built. |
| The six COÛT/PRIX columns on a Cieblink Caractéristique row | Not fixed-meaning cost/price fields — generic per-category registers, sometimes repurposed as availability flags/multipliers or unrelated data (e.g. grain flags). See `cieblink/data-model.md` before assuming a value is a literal dollar amount. |

---

## Part 4 — KB Reference Files (from Microvellum Knowledge Base crawl)

These files cover Toolbox-level functionality beyond the Report Designer and CUTX library.
Always read the relevant file before answering questions on these topics.

| Topic | File |
|---|---|
| Drawing products, walls, 2D elevations, sections, annotative scaling, fonts, item number size/orientation, MV commands | `kb/30-design-and-drafting.md` |
| Library Designer, Edit Design Data (all tabs), system prompts, tokens, Workbook Designer, Specification Groups, Global Variables, Materials, troubleshooting | `kb/31-engineering.md` |
| Configuration Editor (all tabs), database types (SQL CE/Local/Server), walls setup, Database Explorer, Database Management | `kb/32-configuration-toolbox-options.md` |
| Work orders, Processing Center, processing stations, tool files, optimization (nesting/sawing), scrap management, reports & labels | `kb/33-production.md` |
| Report Groups (setup, properties, output types, automation), labels, OptimizationResults migration (build 21.1+), common reports reference | `kb/34-reporting.md` |
| **Designer UI from screenshots** — complete Viewer toolbar, Designer ribbon (all tabs), Insert components/bands/categories, Page properties, Report Setup dialog, complete Factory and Work Order table lists (build 26.1.422.641) | `kb/35-designer-ui-from-screenshots.md` |
| **Designer UI from screenshots (part 2)** — Dictionary panel, Code tab, field lists, System Variables | See inline section below: **Part 5** |

---

## Part 5 — Report Designer: Dictionary, Code Tab & Field Reference (from screenshots)

> Captured directly from Stimulsoft Report Designer (report: `--Essens-Validation`, build 260519-112642, May 2026).

### Dictionary Panel — Complete Tree Structure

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

The top-level dataset is always called `NewDataSet`. All Microvellum tables live inside it.

### Dictionary — "New" Button Dropdown

New Data Source / New Data Transformation / New Business Object / New Relation / New Category / New Variable / New Function / New Resource

### Dictionary — "Actions" Button Dropdown

New Dictionary… / Open Dictionary… / Merge Dictionary… / Save Dictionary As… / Import XML Schema… / Export XML Schema… / Merge XML Schema… / Synchronize / Embed all data to resources / Data Monitor

---

### Complete Field Lists by Table

**Projects:**
Architect, Contractor, DateCreated, DateLastOpened, Draftsman, Estimator, GeneralContact, IsInactive, JobAddress, JobDescription, JobEMail, JobFax, JobNumber, JobPhone, LinkID, LinkIDCategory, LinkIDCustomerCompany, LocationCoordinates, Modified, Name, PrintFlag, ProjectBudget, ProjectManager, ProjectNumber, ScheduledCompletionDate, ScheduledStartDate, TotalProjectCost, Type, ID

**Products:**
ActivityPath, ActivityPathShort, AncorType, Angle, Comments, Comments1, Comments2, Comments3, CopiedLinkIDList, DateShipped, Depth, DrawIndex, Extruded, Height, IsBuyOut, ItemNumber, JPegName, JPegStream, LinkID, LinkIDCategory, LinkIDLibrary, LinkIDLocation, LinkIDProductGroup, LinkIDProject, LinkIDRelease, LinkIDSpecificationGroup, LinkIDWall, LinkIDWorkOrder, Modified, Name, PerfectGrainChar, PrintFlag, PrintFlags, ProductSpecGroupName, Quantity, QuantityShipped, QuoteName, RoomComponentType, RoomName, Row_ID, ScanCode, ShippingTicketName, TiffName, TiffStream, Type, UITreeFilter, Width, WMFName, WMFStream, WorkBook, WorkOrderName, X, Y, Z, ID, CopiedLinkID

**Parts:**
AdjustedCutPartLength, AdjustedCutPartWidth, Barcode, BasePoint, BasePointX, BasePointY, BasePointZ, Code, CodeFormula, Comments, Comments1, Comments2, Comments3, CutPartLength, CutPartWidth, DontIncludeRoutesInNextBorder, DrawToken2DEv, DrawToken3D, DXFFileName, EdgeNameBottom, EdgeNameBottomWMF, EdgeNameLeft, EdgeNameLeftWMF, EdgeNameRight, EdgeNameRightWMF, EdgeNameTop, EdgeNameTopWMF, EdgeSequence, FacesBarcode, FaceFileName, FileName, FinishPriority, FullFaceName, FullFileName, Grain, GrainFormula, HandlingCode, HandlingCodeFormula, HatchType, HioreBarcodeLeft, HioreBarcodeLower, HioreBarcodeRight, HioreBarcodeUpper, HioreFileNameLeft, HioreFileNameLower, HioreFileNameRight, HioreFileNameUpper, Index, InventoryAvailableQty, InventoryCurrentQty, InventoryMinQty, IrregularShape, IsFormulaMaterial, LabelPosition, Length, LinkID, LinkIDBottomFaceRendering, LinkIDCategory, LinkIDCoreRendering, LinkIDDefaultVendor, LinkIDEQPart, LinkIDMaterial, LinkIDParentSubAssembly, LinkIDProcessingStations, LinkIDProduct, LinkIDProject, LinkIDSheetSize, LinkIDSubAssembly, LinkIDTopFaceRendering, LinkIDVendor, LinkIDWorkOrder, Location1, Location2, MachinePoint, MarkUp, MarkUpFormula, MaterialCode, MaterialComments, MaterialCommentsFormula, MaterialFlipSetting, MaterialLaborValue, MaterialLaborValueFormula, MaterialName, MaterialThickness, MaterialType, MaterialXData1, MaterialXData1Formula, MaterialXData2, MaterialXData2Formula, MaterialXData3, MaterialXData3Formula, Modified, Name, OverProductionQuantity, OverrideCutPartLength, OverrideCutPartWidth, Par1, Par2, Par3, PartType, PerfectGrainCaption, PrintFlag, Quantity, Region, RemoveRoutesOutsideBorder, RotationX, RotationY, RotationZ, Row_ID, RunFieldNameFace5, ScanCode, SkipSpreadsheetSync, Thickness, TiffStream, TotalQuantity, Type, UDID, UnderProductionQuantity, UnitType, VendorCost, WasteFactor, WasteFactorFormula, Width, WMFName, WMFNameFace5, WMFStream, WMFStreamFace5, WMFStreamDimensioned, WMFStreamFace5Dimensioned, XD02, XD03, XD04, XD05, XD06, XD07, XD08, XD09, XD10, XD11, XD12, XD13, XD14, XD15, XD16, XD17, XD18, ID

**Hardware:**
BasePoint, BasePointX, BasePointY, BasePointZ, Code, CodeFormula, Comments, Comments1, Comments2, Comments3, Depth, DrawIndex, Grain, GrainFormula, HandlingCode, HandlingCodeFormula, HatchType, Height, Index, InventoryAvailableQty, InventoryCurrentQty, InventoryMinQty, IsFormulaMaterial, JPegName, JPegStream, LinkID, LinkIDBottomFaceRendering, LinkIDCategory, LinkIDCoreRendering, LinkIDDefaultVendor, LinkIDEQPart, LinkIDMaterial, LinkIDParentSubAssembly, LinkIDProcessingStations, LinkIDProduct, LinkIDProject, LinkIDSheetSize, LinkIDSubAssembly, LinkIDTopFaceRendering, LinkIDVendor, LinkIDWorkOrder, MarkUp, MarkUpFormula, MaterialCommentsFormula, MaterialFlipSetting, MaterialLaborValue, MaterialLaborValueFormula, MaterialXData1, MaterialXData1Formula, MaterialXData2, MaterialXData2Formula, MaterialXData3, MaterialXData3Formula, Modified, Name, PartType, Quantity, Region, RotationX, RotationY, RotationZ, ScanCode, Thickness, TotalQuantity, Type, UDID, UnderProductionQuantity, UnitType, VendorCost, WasteFactor, WasteFactorFormula, Width, ID

**Subassemblies:**
ActivityPath, ActivityPathShort, Angle, BayPosition, Comments, Comments1, Comments2, Comments3, ContainsSubassemblies, Depth, DrawIndex, Height, IsBuyOut, JPegName, JPegStream, LinkIDCategory, LinkIDLibrary, LinkIDParentProduct, LinkIDParentSubassembly, LinkIDProject, LinkIDWorkOrder, Modified, ModifiedRowID, Name, PerfectGrainCaption, Quantity, ScanCode, TiffName, TiffStream, Type, Width, WMFName, WMFStream, WorkBook, X, Y, Z, ID

**ProductsPrompts:**
LinkIDProduct, LinkIDPrompt, LinkIDSubassembly, LinkIDWorkOrder, ID

**Prompts:**
ControlType, HideOnReports, IsQuantity, LinkID, LinkIDCategory, LinkIDProduct, LinkIDSubassembly, Modified, Name, Type, Value, ID

---

### System Variables

Available in any expression, no data source needed:

| Variable | Description |
|---|---|
| Column | Current column number |
| Line | Line number in current band |
| LineThrough | Line through all groups |
| LineABC | Line as letter (A, B, C…) |
| LineRoman | Line as Roman numeral |
| GroupLine | Line within current group |
| PageNumber | Current page number |
| PageNumberThrough | Page number across all pages |
| PageNofM | "Page X of Y" string |
| PageNofMThrough | PageNofM across all pages |
| TotalPageCount | Total pages in report |
| TotalPageCountThrough | Total pages across all |
| IsFirstPage | True on first page |
| IsFirstPageThrough | True on first page (through) |
| IsLastPage | True on last page |
| IsLastPageThrough | True on last page (through) |
| PageCopyNumber | Copy number when printing multiples |
| ReportAlias | Report alias |
| ReportAuthor | Report author |
| ReportChanged | Date last changed |
| ReportCreated | Date created |
| ReportDescription | Report description |
| ReportName | Report name |
| Time | Current time |
| Today | Current date |

---

### Code Tab — Standard VB.Net Boilerplate

Every MV report's Code tab starts with:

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

        ' MV Bridge Functions — numbered, may be user modified:
        ' (01) MVGetNumberFormat() As String
        ' (02) MVGetAccuracy() As String
        ' (03) MVGetUnitType() As String
        ' (04) MVGetConvertToMetric() As String
        ' (05) MVFraction(dblInputValue As Double) As String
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

**Rules:**
- All bridge functions delegate to `Microvellum.BusinessManagement.Reports.clsReport.*MV(...)`
- The `#Region` block at the bottom is auto-generated — **never modify it**
- Add any custom functions **above** the `#Region` block

---

### Report Tree Panel

The **Report Tree** tab (bottom-right, beside Properties and Dictionary) shows the full component hierarchy. Use it to select a band or component when clicking the canvas is difficult.

Example: `--Essens-Validation 260519-112642 → Page1`

---

### Page Properties Panel (complete)

| Section | Property | Typical Value |
|---|---|---|
| 1. Page | Paper Size | Custom |
| | Page Width | 21 cm |
| | Page Height | 29.7 cm |
| | Orientation | Portrait |
| | Margins | 1,1,1,1 |
| | Number of Copies | 1 |
| 2. Page Additional | Mirror Margins | False |
| | Stretch to Print Area | False |
| | Stop Before Print | 0 |
| | Title before Header | False |
| | Unlimited Height | False |
| | **Unlimited Breakable** | **True** |
| | Segment per Width | 1 |
| | Segment per Height | 1 |
| 3. Columns | Columns | 0 |
| | Gap After Last Column | True |
| 5. Behavior | Enabled | True |
| | Print on Previous Page | False |
| | Reset Page Number | False |
| 6. Design | (Name) | Page1 |
| | Large Height Factor | 4 |
| 7. Export | Excel Sheet | (checkbox) |

---

### Practical Notes

- **XD02–XD18** on Parts are extra data fields for custom library data.
- **ProductSpecGroupName** on Products = the Specification Group from the library.
- **Prompts** table holds prompt *definitions* (Name, Type, ControlType); **ProductsPrompts** holds *values* per product instance.
- **WorkBook** on Products and Subassemblies links to the associated Excel workbook.
- **WMFStreamDimensioned** / **WMFStreamFace5Dimensioned** on Parts are dimensioned drawing streams.
- **CopiedLinkID** on Products tracks cloned/copied products.

---

## Part 6 — Cieblink (Client-Facing Configurator)

Cieblink is Armoires Trudeau's current Excel-based online cabinet configurator, and the direct upstream source of the `Prompt` values that land in Microvellum. A new configurator is being built to replace it, aiming to talk to Microvellum the same way. **Always read the relevant reference file(s) before answering** — same rule as Parts 1–2.

| Topic | File |
|---|---|
| Grid file architecture: Grille/Catégorie/Groupe/Caractéristique/Formules/Descriptions Personalisés sheets, sub-grid recursion, the six generic COÛT/PRIX fields, Prompt Param/Prompt Val mechanism | `cieblink/data-model.md` |
| Pricing: the universal Prix Caisson/Accessoires/Portes/Ajustements formula template, per-shape variation, `Variables Globales.xlsx` catalog of formula patterns, dead-code parking convention | `cieblink/pricing-formulas.md` |
| Cieblink's own formula syntax (ternary/`SINON`/`OU`/bracket refs) — **explicitly not to be mapped onto Microvellum's formula language** | `cieblink/formula-language.md` |
| The Microvellum XML export Cieblink generates: Product/Prompts/Locations/SpecificationGroups/Wizard structure, confirmed from a real order file | `cieblink/xml-export.md` |
| The full extracted prompt/characteristic/category/cabinet hierarchy (`J:\Cieblink Data\Microvellum_Prompts_Hierarchy.xlsx`) — what it contains and the exact method (with gotchas) used to build it | `cieblink/prompt-hierarchy.md` |
| **Client Rules vs. Workshop Rules** — what must come from Cieblink/the new configurator vs. what Microvellum computes on its own, mapped onto Microvellum's own Project Wizard / Specification Group architecture | `cieblink/client-vs-workshop-rules.md` |

### Quick orientation for new-configurator design questions

1. Check `cieblink/client-vs-workshop-rules.md` first — it has the three-layer picture (Cieblink → CUTX formulas → Production) and the confirmed category list of what Cieblink must supply.
2. For "does this specific field/category need to come from the new configurator," check `J:\Cieblink Data\Microvellum_Prompts_Hierarchy.xlsx` (via `cieblink/prompt-hierarchy.md`) for whether it has a real `Prompt Param` — if not, it's Cieblink-internal bookkeeping (pricing/UI), not something Microvellum needs.
3. For "how should the new system compute X," check `cieblink/pricing-formulas.md`/`cieblink/data-model.md` for how Cieblink currently does it, but treat the *architecture* (generic reusable fields, recursive sub-grids) as more worth preserving than the specific formula syntax.

---

## Sources
- Official Microvellum Knowledge Base: https://community.microvellum.com/portal/en/kb
- Lord MacDougall's actual CUTX: `--B 1P Prototype Old.CUTX` (1268 prompts, 910 formulas)
- DuckWorksMW best practices: https://duckworksmw.com
- Cieblink source data: `J:\Cieblink Data\Exportation de Grilles\` (Bas, Recette categories analyzed so far)
- Extracted Cieblink prompt hierarchy: `J:\Cieblink Data\Microvellum_Prompts_Hierarchy.xlsx`
