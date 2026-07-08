# Appearance, Styles, Cross-Tab, Sub-Reports & Exports — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## APPEARANCE

### Brushes

Five brush types available for component backgrounds and text:

| Brush Type | Description |
|---|---|
| `Empty` | Transparent — no fill |
| `Solid` | Single flat fill color |
| `Hatch` | Pattern fill (specify hatch color + background color) |
| `Gradient` | Two-color gradient (Horizontal, Vertical, Diagonal, Corner) |
| `Glare` | Glass-like gradient effect |

Set via the `Brush` property → Browse button → select brush type.

### Fonts

**Font properties:**
- `Font.Name` — font family (Arial, Calibri, etc.)
- `Font.Size` — size in points
- `Font.Bold` — bold
- `Font.Italic` — italic
- `Font.Underline` — underline
- `Font.Strikeout` — strikethrough

**Text Brush** — brush used for text rendering (same 5 types as background brush).

**Custom fonts:** Add `.ttf` or `.otf` files to report resources. Custom fonts appear at the top of the font list and can be used in text components and conditions.

### Borders

Each component has 4 borders (Top, Bottom, Left, Right). Set via:
- `Borders` group in Properties panel
- Home tab → Borders button
- Border editor (Browse on Borders group header)

**Border editor:**
- **Simple tab** — same style/color/size for all 4 borders
- **Advanced tab** — different style/color/size per border side

**Border styles:** Solid, Dashed, Dotted, Double, etc.
**Shadow:** DropShadow property adds component drop shadow.

> Border Size is ignored when border style is Double.

### Alignment

**Horizontal alignment:**
- Left, Center, Right, Width (justified)
- Set via `HorAlignment` property

**Vertical alignment:**
- Top (default), Center, Bottom
- Set via `VertAlignment` property
- Text that doesn't fit: Top→cut at bottom, Bottom→cut at top, Center→cut both sides

---

## STYLES

A Style is a named set of formatting properties reusable across components.

### Style Types

| Style Type | Applied To |
|---|---|
| `Component` | All report components (bands, text, panels, images) — most common |
| `Chart` | Any chart component |
| `Gauge` | Gauge component |
| `Map` | Map component |
| `Cross-Tab` | Cross-Tab component |
| `Table` | Table component |
| `Cards` | Cards dashboard element only |
| `Indicator` | Indicator dashboard element only |
| `Progress` | Progress dashboard element only |
| `Report Control` | Forms and filtering elements |
| `Watermark` | Report page, dashboard, Panel component |

### Style Designer

Access: Home tab → Style Designer button, or Style property → Edit Styles.

**Actions:**
- Add Style (choose type)
- Create Style Collection (auto-group)
- Get Style from Selected Components (extract formatting from existing component)
- Search styles by name
- Filter by type
- Duplicate style (creates copy with "Copy" suffix)

### Applying Styles

```
' On a component:
ComponentStyle = "MyStyleName"

' On a DataBand (alternating rows):
OddStyle = "OddRowStyle"
EvenStyle = "EvenRowStyle"

' Parent style inheritance:
UseParentStyles = True  ' inherit from container's style
```

### Style Collections

All styles with the same `Collection Name` property belong to the same collection.
When a collection is applied, styles with matching conditions are automatically applied.

### Component Style Properties

Key properties configurable in a Component style:
- Brush (background), TextBrush
- Font (Name, Size, Bold, Italic, Underline, Strikeout)
- Border (all 4 sides with style/color/size)
- HorAlignment, VertAlignment
- Collection Name
- Conditions (when to apply this style automatically)

---

## CROSS-TAB COMPONENT

A pivot-table style component that groups and summarizes data from a data source.
Can be placed on a Page or on a DataBand.
If output is larger than a page, it continues across multiple pages.

### Structure

A cross-tab has three main element types:
- **Columns** — define the column header grouping (horizontal dimension)
- **Rows** — define the row header grouping (vertical dimension)  
- **Summary Cells** — the intersection cells that aggregate data

### Setting Up a Cross-Tab

1. Assign data source via `DataSource` property or Cross-Tab editor
2. Double-click component to open the editor
3. **Data tab** — set DataSource, Relation, Sort, Filters
4. **Cross-Tab tab** — add Column, Row, and Summary cell fields
5. **Styles tab** — apply built-in styles

### Columns

Define what appears as column headers. Multiple columns create nested column grouping.
Example: one column on Category → groups columns by category name.
Two columns → Category first, then sub-groups within each category.

### Rows

Define what appears as row headers. Multiple rows create nested row grouping.
Rows without columns: groups vertically only.
Columns without rows: groups horizontally only.

### Summary Cells

Each summary cell sits at the intersection of a column value and a row value.
Multiple summary cells can be arranged:
- Horizontally (left to right)
- Vertically (top to bottom)

**Summary functions:**

| Function | Description |
|---|---|
| `None` | No calculation — display raw value |
| `Sum` | Sum of all matching values |
| `Average` | Arithmetic mean |
| `Min` | Minimum value |
| `Max` | Maximum value |
| `Count` | Count of values |
| `CountDistinct` | Count of unique values |
| `Image` | Show first matching value as an image |

### SummaryValues Property

Controls how 0 and null values are handled:

| Value | Behavior |
|---|---|
| `AllValues` | All values included (default) |
| `SkipNulls` | Null values excluded from calculation |
| `SkipZerosAndNulls` | Both 0 and null values excluded |

### Sort Direction

`SortDirection` on columns/rows: Ascending, Descending, or None (no sorting)
`SortType`: By value or by displayed value

### ShowTotal Property

`ShowTotal = True` (default) — shows row/column totals.
Set to False to hide totals for rows or columns independently.

### Conditions in Cross-Tab

Apply conditional formatting to cells using the `value` variable:
```
value < 20          ' Apply red text to cells with total < 20
value > 1000        ' Apply bold to high-value cells
```
Access via selecting a cell → Conditions property → Browse.

### WordWrap Property

`WordWrap = False` (default) — single line, cut if too long.
`WordWrap = True` — text wraps to multiple lines.

### Relation Property

Set a relation between data sources in the Cross-Tab editor → Data tab → Relation group.
Use when cross-tab data comes from a related table.

---

## SUB-REPORTS

The Sub-Report component embeds another report within the current report.
All nested reports are built and placed into the Sub-Report component when rendering.

### Where Sub-Reports Can Be Placed
- On any band (DataBand, GroupHeader, Page, etc.)
- On a Page
- On a Panel
- On another Sub-Report (unlimited nesting depth)

### Data Sources for the Sub-Report
- **Page** — another page in the same report template (auto-created when component is added)
- **File** — external .mrt, .mrz, .mdc, .mdz file path
- **Hyperlink** — URL to an external report file
- **Resources** — file embedded in the report's resource list

### Sub-Report Editor

Double-click the Sub-Report component to open:
- **Page tab** — select an existing page in this report template
- **File tab** — specify path to external report file
- **Hyperlink tab** — specify URL to report
- **Parameters tab** — add parameters to pass to the sub-report

### Sub-Report Parameters

Pass data from the parent report to filter or configure the sub-report:

```
' In Parameters tab — add parameter:
Name: CategoryID
Expression: Categories.CategoryID

' In the sub-report page's DataBand filter:
Products.CategoryID == (int)this["CategoryID"]
Products.Name == (string)this["ProductName"]
```

### Sub-Report on DataBand

When placed on a DataBand, the sub-report renders once per DataBand row.
`CanGrow = True` always — sub-report grows as its content grows.

### Sub-Report for Master-Detail

Two approaches:
1. **Parameters** — pass the master key as a parameter, filter detail data by it
2. **MasterComponent** — set the DataBand in the sub-report's page to use the parent DataBand as MasterComponent

### Side-by-Side Reports with Sub-Reports

Place two or more Sub-Report components side by side on a band or page.
Each renders its page content independently.
Place multiple Sub-Report components inside one DataBand for per-row side-by-side output.

### Key Sub-Report Properties
- `ReportFile` — path to external report file
- `ReportResourceName` — resource name if using embedded report
- `CanGrow` — always True (cannot be changed to False)

---

## EXPORT FORMATS — COMPLETE LIST

Stimulsoft Reports supports the following export formats:

### Fixed Page Layout (exact positioning preserved)
| Format | Extension | Notes |
|---|---|---|
| PDF | .pdf | Most common; supports encryption, digital signature, embedded fonts, PDF/A |
| XPS | .xps | Microsoft XML Paper Specification |
| Microsoft PowerPoint | .pptx | One report page = one slide |

### Web Formats
| Format | Notes |
|---|---|
| HTML | Three modes: Div, Span, Table |
| HTML5 | With optional Continuous Page mode |
| MHTML | HTML with embedded resources as single file |
| SVG | Scalable Vector Graphics |

### Text/Document Formats
| Format | Notes |
|---|---|
| RTF | Rich Text Format |
| Microsoft Word 2007/2010 | .docx |
| ODT | Open Document Text |
| TXT | Plain text |

### Spreadsheet Formats
| Format | Notes |
|---|---|
| Microsoft Excel | .xls (legacy) |
| Microsoft Excel XML | .xlsx via XML |
| Microsoft Excel 2007/2010 | .xlsx (modern) |
| ODS | Open Document Spreadsheet |
| CSV | Comma Separated Values |
| DBF | DataBase File |
| DIF | Data Interchange Format |
| SYLK | Symbolic Link |
| XML | Extensible Markup Language |

### Image Formats
| Format | Notes |
|---|---|
| BMP | Bitmap |
| GIF | Graphics Interchange Format |
| PNG | Portable Network Graphics (supports transparency) |
| TIFF | Tagged Image File Format |
| JPEG | Joint Photographic Experts Group |
| PCX | PCExchange |
| WMF | Windows MetaFile |

### Export Settings (Common to Most Formats)

**Image Quality:** 0.0 (lowest) to 1.0 (highest). Default: 0.75.
At 1.0, JPEG still compresses — just at maximum quality.

**Image Resolution (DPI):** Default 100dpi.
- Matrix printer: 72dpi
- Monitor: 96dpi
- Laser printer: 300-600dpi
- High-end printer: 1200dpi+

**Image Comparer:** Detects and deduplicates repeated images (e.g. logos on every page header). Enabled by default. Can be disabled for performance.

**Remove Empty Space at Bottom:** Cleans up bottom whitespace for table-mode exports (Excel, etc.)

**Use One Page Header and Footer:** Excel exports — keep only first header, last footer.

**Page Range:** All, Current Page, or specific pages (e.g. "1,3,5-12")

### PDF-Specific Settings

- **Embedded Fonts** — embed font files in PDF (larger file, ensures correct display everywhere)
- **PDF/A Compliance** — long-term archiving standard (auto-enables Embed Fonts + Unicode)
- **Export Rich Text as Image** — convert RTF to image in PDF (safer for complex RTF)
- **Image Compression:** JPEG (lossy), Flate (lossless), Simple/Ordered/FloydSt. (monochrome)
- **Allow Editable** — Yes/No — controls which fields can be edited in PDF viewer
- **Document Security:**
  - User Password — required to open document
  - Owner Password — required for print/copy/modify operations
  - Encryption key length: 40-bit (default), 128-bit, 256-bit
  - Flags: Allow Print, Allow Modify, Allow Copy, Allow Annotations

### Excel-Specific Notes

- All report content converts to one table
- Page headers/footers break the table — use "Use One Page Header and Footer" to fix
- Segmented pages (larger than standard) are supported natively in Excel

### HTML Export Modes

Three rendering modes:
- **Div** — most accurate positioning (except vertical text alignment)
- **Span** — same as Div but uses `<span>` elements
- **Table** — correct vertical alignment; may have issues with long text when WordWrap=false

Images with transparency: save as PNG (some browsers, like IE6, don't support PNG transparency).

Compress to Archive — export HTML as a .zip file.
Embedded Image Data — embed images directly in HTML (browser-dependent support).

---

## VIEWER

The Viewer is the report preview/display component. Key controls:

**Toolbar buttons:**
- Print, Open, Save, Send Email
- Find (search within report)
- Editor (edit editable fields)
- New Page, Delete Page, Edit Page
- Page Size, View Mode
- Bookmarks, Parameters, Resources, Thumbnails
- Zoom controls
- Signature
- Close, Help

**Status bar:** Page navigation, zoom control

**Context menu:** Available on components in preview

**Preview settings** (configured in Report Designer → Preview Settings):
- Show/hide any toolbar button individually
- Toolbar alignment (Left/Center/Right)
- Preview Mode: Standard, Dot-Matrix, or Standard and Dot-Matrix
- HTML Preview Mode: DIV or Table

**Report Viewer Actions:**
- Print directly
- Export to any supported format
- Email the rendered report
- Navigate bookmarks
- Interact with drill-downs and dynamic sorting
- Edit editable fields
- Sign with digital signature
