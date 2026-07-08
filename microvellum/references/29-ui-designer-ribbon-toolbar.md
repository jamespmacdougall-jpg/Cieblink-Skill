# Report Designer — Ribbon Toolbar UI Reference

Source: Steps Recorder screenshots (Recording_20260518_1009.mht), 43 screenshots.
This documents the ACTUAL Microvellum Report Designer interface as it appears on screen.

Image catalog: IMG_001–043 from session Recording_20260518_1009.mht

---

## Designer Window Overview (IMG_001)

**Title bar:** `[Report Name] - Designer`
**Ribbon tabs (left to right):** File | Home | Insert | Page | Layout | Preview
**Quick Access toolbar (top left):** Undo, Redo
**Language indicator (top right):** EN

### Page Tabs (below ribbon)
Each page in the report gets its own tab at the top of the design canvas:
```
Page1 | subReport_1 | subReport_2 | subReport_3 | Code
```
- Click a tab to switch to that page
- **Code** tab — opens the VB.Net script editor for the entire report

### Design Canvas (center)
Shows the report bands laid out vertically. The canvas has:
- Horizontal ruler at top
- Vertical ruler at left
- Grid overlay (dots)
- Band labels on the left edge of each band (e.g. "PageHeaderBand1", "DataProducts: Data Source: Products")

### Right Side Panels
Three tabs at the bottom of the right panel:
- **Properties** — properties of the selected component/band
- **Dictionary** — data sources, variables, functions
- **Report Tree** — hierarchical component tree

### Properties Panel Sections (IMG_001 — Page1 selected)
When a Page is selected, properties are grouped:
1. Page (Paper Size, Paper Source of First, Paper Source of Other, Page Width, Page Height, Orientation, Watermark, Margins, Number of Copies)
2. Page Additional (Mirror Margins, Stretch to Header, Stop Before Print, Title before Header, Unlimited Height, Unlimited Breakable, Segment per Width, Segment per Height)
3. Columns (Columns, Column Width, Column Gaps, Right to Left)
4. Appearance (Border, Brush, Conditions, Component Style)
5. Behavior (Enabled, Interaction, Print on Previous F, Print Headers and F, Reset Page Number)
6. Design (Name, Alias, Icon, Large Height)

### Status Bar (bottom)
- Left: measurement units (Inches ▼), Check for Issues button, page name, cursor coordinates (X:3.11 Y:-0.33)
- Right: view mode buttons, zoom percentage (100%), zoom slider

---

## Home Tab (IMG_001 — active tab)

### Clipboard Group
- **Paste** (large button)
- Cut
- Copy
- Delete

### Font Group
- **B** Bold
- **I** Italic
- **U** Underline
- **S** Strikethrough
- **A** (font color)
- **A** (text highlight)
- Font size dropdowns
- Increase/Decrease font size buttons

### Alignment Group
- Horizontal alignment buttons: Left, Center, Right, Justify
- Vertical alignment buttons: Top, Middle, Bottom
- Additional alignment controls

### Borders Group
- Border preset buttons (multiple border configurations)
- Border color picker
- Border style/weight controls
- ↗ expand button (opens full border editor)

### Text Format Group
- **Text Format** dropdown (Number, Currency, Date, Time, etc.)
- ↗ expand button

### Style Group
- **Conditions** button — opens conditions/conditional formatting editor
- **Interaction** button — opens interaction settings (drill-down, bookmarks, sorting)
- **Copy Style** — copies style from one component
- **Style Designer** — opens Style Designer window
- **Select Style** — applies a style from the list
- ▼ dropdown arrow on Select Style

---

## Insert Tab (IMG_002, IMG_003)

### Categories Group (IMG_003)
| Button | Icon | Dropdown? | Description |
|---|---|---|---|
| **Page** | Page icon | No | Insert a new page into the report |
| **Bands** | Bands icon | Yes ▼ | Insert bands (see dropdown below) |
| **Cross Bands** | Cross bands icon | Yes ▼ | Insert cross-bands |
| **Components** | Components icon | Yes ▼ (Press F1 for More tooltip) | Insert components (see dropdown) |
| **Bar Code** | Barcode icon | Yes ▼ | Insert barcodes (see full menu below) |
| **Shapes** | Shapes icon | Yes ▼ | Insert shapes |
| **Signature** | Signature icon | Yes ▼ (PDF Digital Signature tooltip) | Insert digital signature |
| **Chart** | Chart icon | Yes ▼ | Insert charts (see full menu below) |
| **Gauge** | Gauge icon | Yes ▼ | Insert gauges (see menu below) |
| **Map** | Globe icon | Yes ▼ | Insert map component |

### Components Group (right section of Insert tab)
| Button | Description |
|---|---|
| **Page Header** | Insert Page Header band |
| **Page Footer** | Insert Page Footer band |
| **Group Header** | Insert Group Header band |
| **Group Footer** | Insert Group Footer band |
| **Header** | Insert Header band |
| **Footer** | Insert Footer band |
| **Data** | Insert DataBand |
| **Hierarchical Band** | Insert Hierarchical band |
| **Text** | Insert Text component |
| **Rich Text** | Insert Rich Text component |
| **Image** | Insert Image component |
| **Setup Toolbox** | Configure the toolbox |

**New Item** label appears at bottom left of Insert tab.

---

## Bands Dropdown (IMG_004 — partial view)
Visible items when Bands dropdown is opened:
- Cross Header
- Cross Footer
- Copy Data (grayed)

---

## Bar Code Dropdown (IMG_007, 008, 009, 010, 011)

```
Bar Code
├── Two-Dimensional ►
│   └── (2D barcodes submenu)
├── EAN/UPC ►
│   └── (EAN/UPC variants submenu)
├── GS1 ►
│   ├── GS1-128
│   ├── GS1 DataMatrix
│   └── GS1 QR Code
├── Post ►
│   ├── Australia Post 4-state
│   └── Intelligent Mail 4-State
└── Others ►
    ├── Australia Post 4-state
    ├── Intelligent Mail 4-State
    ├── Postnet
    ├── Royal TPG Post KIX 4-State
    ├── Royal Mail 4-state
    └── FIM-12tc (grayed at bottom)
    (additional items below: Code39, Code-39 Extended, Codabar, Code11, Code128, MSI, Plessey, Standard 2of5, etc.)
```

---

## Chart Dropdown — Complete Menu (IMG_016–031)

```
Chart
├── Clustered Column ►
│   ├── Clustered Column
│   ├── Stacked Column
│   ├── Full-Stacked Column
│   ├── 3D Clustered Column
│   ├── 3D Stacked Column
│   └── 3D Full-Stacked Column
├── Line ►
│   (Line variants)
├── Pie ►
│   (Pie variants)
├── Clustered Bar ►
│   ├── Clustered Bar
│   ├── Stacked Bar
│   ├── Full-Stacked Bar
│   └── Gantt
├── Area ►
│   ├── Area
│   ├── Stacked Area
│   ├── Full-Stacked Area
│   ├── Spline Area
│   ├── Stacked Spline Area
│   ├── Full-Stacked Spline Area
│   └── Stepped Area
├── Range ►
│   ├── Range
│   ├── Spline Range
│   ├── Stepped Range
│   └── Range Bar
├── Scatter ►
│   ├── Scatter
│   ├── Scatter Line
│   ├── Scatter Spline
│   └── Bubble
├── Radar ►
│   ├── Radar Point
│   ├── Radar Line
│   └── Radar Area
├── Funnel ►
│   ├── Funnel
│   └── Funnel Weighted Slices
├── Financial ►
│   ├── Candlestick
│   └── Stock
├── Treemap ►
│   └── Treemap
├── Sunburst ►
│   └── Sunburst
├── Histogram ►
│   ├── Histogram
│   ├── Pareto
│   └── Ribbon
├── Box and Whisker ►
│   └── Box and Whisker
├── Waterfall ►
│   └── Waterfall
└── Pictorial ►
    (Pictorial variants)
```

---

## Gauge Dropdown (IMG_032)

```
Gauge
├── Half Circular
├── Vertical Linear
├── Horizontal Linear
└── Bullet
```

---

## Page Tab (IMG_035)

### Page Setup Group
| Button | Dropdown? | Description |
|---|---|---|
| **Margins** | Yes ▼ | Set page margins |
| **Orientation** | Yes ▼ (Portrait/Landscape) | Set page orientation |
| **Size** | Yes ▼ | Set paper size |
| **Columns** | Yes ▼ (One, Two, Three) | Set number of columns |
| **Watermark** | No | Configure watermark |
| ↗ expand icon | — | Opens full Page Setup dialog |

**Orientation dropdown (IMG_036):**
- Portrait
- Landscape

**Columns dropdown (IMG_038):**
- One
- Two
- Three

### View Options Group (IMG_035, 039, 040)
| Button/Checkbox | Description |
|---|---|
| **Show Grid** ☑ | Toggle grid display on canvas |
| **Align to Grid** ☑ | Snap components to grid |
| **Grid Mode** ▼ | Grid mode options |
| **Show Headers** ☑ | Show/hide band header labels |
| **Show Order** ☑ | Show component render order |
| **Show Rulers** ☑ | Show/hide rulers |
| **Quick Info** | Toggle quick info tooltip on hover |
| **Panels** ▼ | Show/hide panels (Dictionary, Report Tree) — dropdown includes: **Dictionary**, **Report Tree** |
| **Toolbox** | Show/hide the Toolbox panel |

---

## Layout Tab (IMG_042)

### Arrange Group
| Button | Description |
|---|---|
| **Align to Grid** | Snap selected component to nearest grid point |
| **Align** | Alignment options (Left, Center, Right, Top, Middle, Bottom, etc.) |
| **Bring to Front** | Move component to top of Z-order |
| **Send to Back** | Move component to bottom of Z-order |
| **Move Forward** | Move component one step forward in Z-order |
| **Move Backward** | Move component one step backward in Z-order |
| **Size** | Resize component options |
| **Lock** | Lock component position (grayed in screenshot) |
| **GD Link** | (grayed in screenshot) |

Group label: **Arrange**

---

## Preview Tab (IMG_043)

### File Group
- **Print** (large icon)
- Open
- Save
- Send E-Mail ▼

### Panels Group
- **Bookmarks** — toggle bookmarks panel
- **Parameters** — toggle parameters panel
- **Resources** — toggle resources panel
- **Thumbnails** — toggle page thumbnails

### Tools Group
- **Find** — search within rendered report

### Edit Group
- **Edit Page** checkbox

### View Group
- **One Page** — single page view
- **Two Pages** — two pages side by side
- **Multiple Pages** ▼ — multiple pages layout
- **Page Width** — fit to page width
- **Full Screen** — full screen preview

### Status Bar (Preview mode — IMG_043 bottom)
- ◀◀ ◀ Page X of Y ▶ ▶▶ — navigation arrows
- ▶ button (play icon)
- **Check for Issues** ⚠ 2 🔵 2 **Refresh**
- Right side: single/double/multi page view icons, zoom percentage (100%)

---

## Canvas — Band Layout (IMG_001)

The design canvas shows all bands stacked vertically. In the Product Detail Report example:

```
PageHeaderBand1          ← orange label
HeaderBand1              ← orange label
DataProducts (Data Source: Products)  ← blue label (DataBand)
  [SubReport2] [SubReport1] [SubReport3]   ← three side-by-side sub-reports
HeaderBand3              ← orange label
GroupHeaderBand1         ← orange label, Condition: Not Specified
GroupHeaderBand5         ← orange label, Condition: [Parts.MaterialName]
GroupHeaderBand3         ← orange label, Condition: [Parts.CutPartWidth]
GroupHeaderBand6         ← orange label, Condition: [Parts.CutPartLength]
GroupHeaderBand7         ← orange label, Condition: {Parts.EdgeNameBottom}{Parts.EdgeNameLeft}{Parts.EdgeNameRight}{Parts.EdgeNameTop}
GroupHeaderBand4         ← orange label, Condition: [Parts.Name]
```

**Band label colors:**
- Orange/amber — Header, Footer, GroupHeader, GroupFooter bands
- Blue — DataBand (with data source name shown)
- Gray/white — regular bands without special color

**Band label format:** `BandName` or `BandName: Data Source: TableName` (for DataBands)

---

## Key UI Observations

1. **The title bar** shows `[ReportName] - Designer` to distinguish from the Viewer window
2. **Page tabs** at the top of the canvas let you navigate between multiple pages (main page + sub-report pages + Code)
3. **The Code tab** is the global VB.Net script editor — NOT per-band (per-band scripts are in the Properties panel)
4. **Right-click** on any component opens a context menu (not shown in this session but documented elsewhere)
5. **The Panels button** (Page tab → View Options) controls which side panels are visible
6. **Check for Issues** in the status bar runs the Report Checker — shows warnings/errors count with icons
7. **The Home tab ribbon** changes based on what's selected — more font/border options appear when a Text component is selected
8. **Gauge dropdown** in your version shows: Half Circular, Vertical Linear, Horizontal Linear, Bullet — 4 gauge types
9. **Map button** appears to not have a dropdown in this version (no ▼ indicator visible)
10. **The Properties panel** is organized into numbered collapsible groups (1. Page, 2. Page Additional, 3. Columns, etc.)

---

## Image Catalog — Session Recording_20260518_1009.mht

| Image | Content |
|---|---|
| IMG_001 | Full Designer window — Home tab, Product Detail Report layout, Properties panel |
| IMG_002 | Designer — Insert tab highlighted |
| IMG_003 | Insert tab — Categories group highlighted (Page, Bands, Cross Bands, Components, Bar Code, Shapes, Signature, Chart, Gauge, Map) |
| IMG_004 | Bands dropdown open — Cross Header, Cross Footer, Copy Data visible |
| IMG_005 | Components tooltip — "Press F1 for More" |
| IMG_006 | Bar Code dropdown opened |
| IMG_007 | Bar Code → Two-Dimensional submenu expanded |
| IMG_008 | Bar Code → EAN/UPC highlighted |
| IMG_009 | Bar Code → GS1 submenu expanded (GS1-128, GS1 DataMatrix, GS1 QR Code) |
| IMG_010 | Bar Code → Post submenu expanded (Australia Post 4-state, Intelligent Mail 4-State) |
| IMG_011 | Bar Code → Others submenu expanded (Australia Post, Intelligent Mail, Postnet, Royal TPG Post, Royal Mail, FIM) |
| IMG_012 | Shapes highlighted in ribbon |
| IMG_013 | Signature highlighted (PDF Digital Signature tooltip) |
| IMG_014 | Signature dropdown — PDF Digital Signature visible |
| IMG_015 | Chart button highlighted |
| IMG_016 | Chart dropdown open — full list (Clustered Column, Line, Pie, Clustered Bar, Area, Range, Scatter, Radar, Funnel, Financial, Treemap, Sunburst, Histogram, Box and Whisker, Waterfall, Pictorial) |
| IMG_017 | Chart → Clustered Column submenu (Clustered Column, Stacked Column, Full-Stacked Column, 3D variants) |
| IMG_018 | (Line submenu) |
| IMG_019 | (Pie submenu) |
| IMG_020 | Chart → Clustered Bar submenu (Clustered Bar, Stacked Bar, Full-Stacked Bar, Gantt) |
| IMG_021 | Chart → Area submenu (Area, Stacked Area, Full-Stacked Area, Spline Area, Stacked/Full-Stacked Spline Area, Stepped Area) |
| IMG_022 | Chart → Range submenu (Range, Spline Range, Stepped Range, Range Bar) |
| IMG_023 | Chart → Scatter submenu (Scatter, Scatter Line, Scatter Spline, Bubble) |
| IMG_024 | Chart → Radar submenu (Radar Point, Radar Line, Radar Area) |
| IMG_025 | Chart → Funnel submenu (Funnel, Funnel Weighted Slices) |
| IMG_026 | Chart → Financial submenu (Candlestick, Stock) |
| IMG_027 | Chart → Treemap submenu (Treemap) |
| IMG_028 | Chart → Sunburst submenu (Sunburst) |
| IMG_029 | Chart → Histogram submenu (Histogram, Pareto, Ribbon) |
| IMG_030 | Chart → Box and Whisker submenu (Box and Whisker) |
| IMG_031 | Chart → Waterfall submenu (Waterfall) |
| IMG_032 | Gauge dropdown open (Half Circular, Vertical Linear, Horizontal Linear, Bullet) |
| IMG_033 | Map button highlighted (no dropdown) |
| IMG_034 | Page tab clicked |
| IMG_035 | Page tab — full ribbon (Page Setup: Margins/Orientation/Size/Columns/Watermark; View Options: Show Grid/Align to Grid/Grid Mode/Show Headers/Show Order/Show Rulers/Quick Info/Panels/Toolbox) |
| IMG_036 | Page → Orientation dropdown (Portrait, Landscape) |
| IMG_037 | Page → Size button highlighted |
| IMG_038 | Page → Columns dropdown (One, Two, Three) |
| IMG_039 | Page → View Options group highlighted (Quick Info area) |
| IMG_040 | Page → Panels dropdown (Dictionary, Report Tree visible) |
| IMG_041 | Layout tab clicked |
| IMG_042 | Layout tab — Arrange group (Align to Grid, Align, Bring to Front, Send to Back, Move Forward, Move Backward, Size, Lock, GD Link) |
| IMG_043 | Preview tab — full rendered report in Two Pages view, all Preview ribbon buttons visible |
