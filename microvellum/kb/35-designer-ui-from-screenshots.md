# Report Designer UI — Complete Reference (from Screenshots)

Source: Direct screenshots of Microvellum Report Designer (build 26.1.422.641)
Report: --Essens-Validation · Designer window

---

## Microvellum Reporting Viewer

The entry point before opening the Designer. A blank page is displayed until a report is loaded.

### Top Toolbar (left to right)

| Button | Tooltip | Shortcut |
|---|---|---|
| Print | Print a report | Ctrl+P |
| Open | Open previously saved report in preview window | Ctrl+O |
| Save | Save a report for further using | — |
| Save (dropdown arrow) | Export to file format | — |
| Export (envelope icon) | Send E-Mail — Send a report via Email | — |
| Edit Page | Edit the selected page in the report designer | Ctrl+Shift+E |
| Thumbnails | Show thumbnails for quick navigation to sections | Ctrl+T |
| Bookmarks | Show bookmark panel for quick navigation to bookmarked location | Ctrl+B |
| Full Screen | Full screen reading | F2 |
| One Page | Zoom so entire page fits in window | F3 |
| Two Pages | Zoom so two pages fit in window | F4 |
| Multiple Pages | Zoom so selected pages fit in window | — |
| Page Width | Zoom so page width matches window width | F5 |
| Find | Find a text in the report | Ctrl+F |

### Save Dropdown Export Formats
Document File · Adobe PDF File · Microsoft PowerPoint File · HTML File · Microsoft Excel File · OpenDocument Calc File · Text File · Rich Text File · Microsoft Word File · OpenDocument Writer File · Data File · Image File

### Bottom Toolbar (left to right)
**New Report From Existing...** | **New Report...** | **Open Report...** | **Edit Data Source...** | **Designer...** | **Close**

### Page Navigation (bottom left)
← First | ← Previous | Page X of Y | Next → | Last →

### Zoom (bottom right)
Percentage display with zoom slider

---

## Report Designer Window

Opened by clicking **Designer...** in the Viewer.
Title bar shows: `--Essens-Validation - Designer`

### Window Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Title bar: --Essens-Validation - Designer                  │
│  [File] [Home] [Insert] [Page] [Layout] [Preview]    [EN]   │
│  ─────────────────── Ribbon ──────────────────────────────  │
│  [Page tabs: Page1 | Code]                                  │
│  ┌──────┬──────────────────────────────────┬─────────────┐  │
│  │ Left │                                  │  Properties │  │
│  │ Tool │    Canvas (grid, centimeters)     │  panel      │  │
│  │ bar  │                                  │  (right)    │  │
│  └──────┴──────────────────────────────────┴─────────────┘  │
│  [Centimeters ▼] [Check for Issues] [Page1] [X:0.95 Y:-0.85]│
└─────────────────────────────────────────────────────────────┘
```

**Properties panel tabs (bottom right):** Properties | Dictionary | Report Tree

**Status bar:** Unit selector (Centimeters) · Check for Issues button · Current page tab · X/Y coordinates

---

## Ribbon Tabs

### Home Tab

**Clipboard group:** Cut · Copy · Paste · Delete

**Font group:** Font name · Font size · Bold · Italic · Underline · Strikethrough · Superscript · Subscript · Font color

**Alignment group:** Horizontal alignment (Left/Center/Right/Justify) · Vertical alignment · Text direction buttons

**Borders group:** Border style buttons · Border color dropdown

**Text Format group:** Text Format dropdown · additional text formatting options

**Style group:**
- **Conditions** — open conditions editor for conditional formatting
- **Interaction** — configure drill-down, hyperlinks, interactive behavior
- **Copy Style** — copy style from one component to another
- **Style Designer** — open Style Designer for managing named styles
- **Select Style** button
- Expand arrow for more style options

**Code tab** (next to Page1 tab) — switch to VB.Net code editor for scripting events

---

### Insert Tab

#### Components section

| Button | Tooltip |
|---|---|
| Page Header | Used to output the page header such as page numbers, dates, and other additional information. Output on top of each page. |
| Page Footer | Used to output information on the bottom of each page such as page numbers, dates, and other additional information. |
| Group Header | Basic band for rendering reports with grouping. Components for showing information by this group are placed on the group header. Can be group name, date, condition of grouping, etc. Output once at the beginning of each group. |
| Group Footer | Used to output the group footer. Placed after the Data band with what the Group Header band is bound to. Each Group Footer band belongs to the specified Group Header band. Will NOT output without the Group Header band. |
| Header | Used to output headers. Used together with the data band. |
| Footer | Used to output summary by the Data band. Placed under the Data band and output once after all data rows which Data band outputs. |
| Data | Connected to the data source and output as many times as there are rows in the data source. |
| Text | Basic object to output data as a text. |
| Rich Text | Used to output and edit the RTF text. Also supports loading and saving files in the RTF format. |
| Image | Used to output images. |
| Setup Toolbox | Setup Toolbox |

#### New Item section

**Bands (dropdown):**
Report Title · Report Summary · Page Header · Page Footer · Group Header · Group Footer · Header · Footer · Column Header · Column Footer · Data · Hierarchical Band · Child · Empty Band · Overlay · Table of Contents

**Cross Bands (dropdown):**
Cross-Group Header · Cross-Group Footer · Cross-Header · Cross-Footer · Cross-Data

**Components (dropdown):**
Text · Text in Cells · Rich Text · Image · Panel · Clone · Check Box · Sub Report · Zip Code · Table · Cross-Tab · Sparkline · Math Formula

**Signature (dropdown):**
Electronic Signature · PDF Digital Signature · PDF Element

#### Categories section

**Bar Code (dropdown):**
- Two-Dimensional
- EAN\UPC
- GS1
- Post
- Others

**Shapes (dropdown):**
- Basic Shapes (rectangle, rounded rectangle, oval, triangle, etc.)
- Equation Shapes
- Block Arrows
- Lines (diagonal, horizontal, vertical, etc.)
- Flowchart shapes

**Chart (dropdown):**
Clustered Column · Line · Pie · Clustered Bar · Area · Range · Scatter · Radar · Funnel · Financial · Treemap · Sunburst · Histogram · Box and Whisker · Waterfall · Pictorial

**Gauge (dropdown):**
Full Circular · Half-Circular · Vertical Linear · Horizontal Linear · Bullet

**Map** — geographic map component

**Page** — add a new page to the report

---

### Page Tab

#### Page Setup group
- **Margins (dropdown):**
  - Normal — Left: 1.0 cm, Right: 1.0 cm, Top: 1.0 cm, Bottom: 1.0 cm
  - Narrow — Left: 0.5 cm, Right: 0.5 cm, Top: 0.5 cm, Bottom: 0.5 cm
  - Wide — Left: 2.0 cm, Right: 2.0 cm, Top: 2.0 cm, Bottom: 2.0 cm

- **Orientation (dropdown):** Portrait · Landscape

- **Size (dropdown — complete list):**
  Letter (21.6×27.9 cm) · Tabloid (27.9×43.2 cm) · Legal (21.6×35.6 cm) · Statement (14×21.6 cm) · Executive (18.4×26.7 cm) · A3 (29.7×42 cm) · A4 (21×29.7 cm) · A5 (14.8×21 cm) · B4 JIS (25.7×36.4 cm) · B5 JIS (18.2×25.7 cm) · Envelope #9 (9.8×22.5 cm) · Envelope #10 (10.5×24.1 cm) · C size sheet (43.2×55.9 cm) · D size sheet (55.9×86.4 cm) · E size sheet (86.4×111.8 cm) · Envelope DL (11×22 cm) · Envelope C5 (16.2×22.9 cm) · Envelope C4 (22.9×32.4 cm) · Envelope B5 (17.6×25 cm) · Envelope Monarch (9.8×19 cm) · Japanese Postcard (10×14.8 cm) · Super B (30.5×48.7 cm) · (more below scrolled view)

- **Columns (dropdown):** One · Two · Three

- **Watermark** — add watermark to pages

#### View Options group
- **Show Grid** — toggle grid display on canvas
- **Grid Mode (dropdown)** — grid behavior options
- **Align to Grid** — snap components to grid
- **Show Order** — show component rendering order
- **Show Rulers** — show rulers on canvas edges
- **Show Headers** — show band headers on canvas
- **Show Smart Guides** — alignment guides when moving components
- **Quick Info (dropdown):**
  - ✓ None
  - Show Components Names
  - Show Aliases
  - Show Content
  - Show Fields
  - Show Fields Only
  - Show Events
  - ✓ Display Over Components

- **Panels (dropdown):** Properties · Dictionary · Report Tree

---

### Layout Tab

#### Arrange group
- Align to Grid
- Align
- Bring to Front
- Send to Back
- Move Forward
- Move Backward
- Size
- Lock
- Link

---

### Preview Tab

When Preview is clicked, the Designer switches to preview mode showing the rendered report.

#### File group
- Print
- Open
- Save (dropdown)
- Send E-Mail

#### Panels group
- Bookmarks
- Parameters
- Resources
- Thumbnails

#### Edit group
- Edit Page — return to Designer for the current page

#### Tools group
- Find — search text in rendered report

#### View group
- One Page
- Two Pages
- Multiple Pages (dropdown)
- Page Width
- Full Screen

**Preview mode status bar:** ← First · ← Prev · Page X of Y · Next → · Last → | ▶ Check for Issues | Refresh | page view toggles | zoom

> **Note:** When no report is rendered (empty), the Preview tab shows all View buttons greyed out. The bottom bar shows "Page 1 of 3" when a report is loaded, confirming the report has 3 pages.

---

## Left Sidebar (Home tab active)

The left sidebar provides quick access to insert components and bands by hovering to reveal flyout menus. Confirmed items from top to bottom:

**Bands flyout:**
- Report Title, Report Summary
- Page Header, Page Footer
- Group Header, Group Footer
- Header, Footer
- (Data band)

**Components flyout:**
- Text, Text in Cells, Rich Text, Image, Panel, Clone, Check Box, Sub Report, Zip Code, Table, Cross-Tab, Sparkline, Math Formula

**Cross Bands flyout:**
- Cross-Group Header, Cross-Group Footer

**Signature flyout:**
- Electronic Signature, PDF Digital Signature, PDF Element

**Chart flyout:**
- Clustered Column, Line, Pie, Clustered Bar, Area, Range, Scatter, Radar, Funnel, Financial, Treemap, Sunburst, Histogram, Box and Whisker, Waterfall, Pictorial

**Gauge flyout:**
- Full Circular, Half-Circular, Vertical Linear, Horizontal Linear, Bullet

**Shapes flyout:**
- Basic Shapes, Equation Shapes, Block Arrows, Lines, Flowchart

**Bar Code flyout:**
- Two-Dimensional, EAN\UPC, GS1, Post, Others

---

## Properties Panel (right side)

When the page canvas is selected (nothing else), shows **Page1 : Page** with these property groups:

### 1. Page
| Property | Default |
|---|---|
| Paper Size | Custom |
| Paper Source of First Page | — |
| Paper Source of Other | — |
| Page Width | 21 |
| Page Height | 29.7 |
| Orientation | Portrait |
| Watermark | (Watermark) |
| Watermark Style | — |
| Margins | 1,1,1,1 |
| Number of Copies | 1 |

### 2. Page Additional
| Property | Default |
|---|---|
| Mirror Margins | False |
| Stretch to Print Area | False |
| Stop Before Print | 0 |
| Title before Header | False |
| Unlimited Height | False |
| Unlimited Breakable | True |
| Segment per Width | 1 |
| Segment per Height | 1 |

### 3. Columns
| Property | Default |
|---|---|
| Columns | 0 |
| Column Width | 0 |
| Column Gaps | 0 |
| Gap After Last Column | True |
| Right to Left | False |

### 4. Appearance
| Property | Default |
|---|---|
| Border | None |
| Brush | ☐ Solid |
| Conditions | [No Conditions] |
| Component Style | — |

### 5. Behavior
| Property | Default |
|---|---|
| Enabled | True |
| Interaction | (Interaction) |
| Print on Previous Page | False |
| Print Headers and Footers | False |
| Reset Page Number | False |

### 6. Design
| Property | Default |
|---|---|
| (Name) | Page1 |
| (Alias) | — |

**Help text at bottom:** "(Name) — Indicates the name which is used to identify the component."

---

## Report Setup Dialog

Opened by clicking **New Report...** or **Edit Data Source...** in the Viewer.

### Fields
| Field | Description |
|---|---|
| Name | Report name as it appears in the report list |
| Category | Category grouping dropdown (e.g. "Manufacturing Report") |
| Version | Auto-populated with current build (e.g. 26.1.422.641) |
| Comments | Free text notes |
| Is Batch Report | Checkbox — processes multiple work orders at once |
| Hide In Report List | Checkbox — hides from user-facing report list |

### Database Type (radio buttons)
- Microvellum Factory
- Microvellum Work Order
- Business Objects

**Apply PreFilters** button — active when Factory or Work Order is selected. Greyed out when no type is selected.

> When no database type is selected, the Tables list is empty and Apply PreFilters is greyed out.

### Complete Tables Lists (from scrolled screenshots)

#### Microvellum Factory Tables (alphabetical, complete)
AccountingTemplates · Activities · ActivityStations · Attachment · AutoCADDrawings · BluePrintViews · Breaks · BundleItems · BundleItemSettings · Bundles · Categories · CommonCommandsGrids · Configurations · Contacts · Correspondence · CutPartsFiles · Departments · DoorLayers · DoorWizardFiles · EdgebandFiles · EmployeeLogin · Employees · EmployeeSecure · Estimates · EventLogs · Factory · GeneralContacts · GlobalFiles · GlobalImages · GlobalVariables · HardwareFiles · Holidays · Inventory · JoinProducts · LabelSettings · Layers · Libraries · Locations · MachiningTokenImages · Macros · MaterialCheckout · MaterialCompositions · MaterialCompositionsRealMaterials · MaterialCostBreaks · MaterialRendering · Materials · MaterialStorageLocations · MaterialsVendors · MicrovellumSystem · NestingOptimizerSettings · OrderLineItems · Pallets · PalletsProducts · ParentStations · PartSettings · ProcessingStationAssociates · ProcessingStations · ProductCosts · ProductGroups · ProductMap · ProductPrices · ProductPromptImages · ProductReportPrompts · Products · ProjectProperties · Projects · ProjectWizardFiles · ProjectWorkOrderActivities · PromptMap · PurchasedMaterial · PurchaseOrders · RealMaterials · ReceivedMaterials · ReceivedMaterialsPurchasedMaterial · ReportDatasets · ReportExportSettings · ReportGroupItems · ReportGroups · ReportTemplates · SalesOrders · SavedViews · SawingOptimizerSettings · ScheduledWorkOrderActivities · ScrapOptimizerSettings · ScrapOptimizerSizes · Sheets · SheetSets · SheetsVendors · Shifts · ShiftsActivityStations · ShiftsBreaks · ShiftsHolidays · ShippingItems · ShippingTickets · SpecificationGroups · StorageGroupItems · StorageGroups · Subassemblies · TiffDrawings · TimeClockSettings · ToolFiles · UserDefinedTokens · Vendors · WorkOrderActivities · Workorders

#### Microvellum Work Order Tables (alphabetical, complete)
Activities · Batches · CNCFiles · Doors · DrillsHorizontal · DrillsVertical · Edgebanding · ErrorMessages · FaceFrameImages · FaceFrameImagesParts · FaceFrameImagesSubassemblies · Hardware · HardwareProcessingStations · MicrovellumSystem · OptimizationResultAssociates · OptimizationResults · Parts · PartsProcessingStations · PlacedSheets · PlacedSheetsVendors · ProductReportPrompts · Products · ProductsPrompts · Prompts · Routes · SawCutLines · Saws · SawStacks · Sheets · SubassemblyReportPrompts · Vectors · WorkOrderBatches

---

## Key Notes from Screenshots

- **Build version confirmed:** 26.1.422.641
- **Canvas units:** Centimeters (selectable in status bar)
- **Default zoom:** 133% in Designer, 100% in Preview, 75% in Viewer
- **Report shown has 3 pages** (visible in Preview status bar: "Page 1 of 3")
- **Report name convention:** `--Essens-Validation` (double-dash prefix used at Armoires Trudeau)
- **Category:** Manufacturing Report
- **Check for Issues** button in status bar — validates report before saving
- **Refresh** button in Preview mode — re-renders the report preview
- The **Code** tab (next to Page1) opens the VB.Net script editor for event handling

---

## Source
Direct screenshots from Microvellum Report Designer, build 26.1.422.641
Captured: 2026-05-19
