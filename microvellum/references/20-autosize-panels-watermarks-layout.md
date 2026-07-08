# Autosize, Panels, Watermarks & Band Layout — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Autosize Properties

### CanGrow
- `True` — component automatically increases its size if content doesn't fit
- `False` — content is cropped to the component's fixed size

### CanShrink
- `True` — component automatically reduces its size to fit content exactly
- `False` — component stays at its defined size, leaving empty space

Both can be set simultaneously — component grows or shrinks as needed.

### Autosize Behavior by Component Type

**Text components:**
- CanGrow / CanShrink affect **height only** (not width)
- `WordWrap = True` required for CanGrow to work with multi-line text
- Without WordWrap, only single-line height is calculated
- `AutoWidth = True` — additionally auto-adjusts width to fit text content

**Images:**
- CanGrow / CanShrink affect both height and width
- Setting both to True gives exact-fit sizing

**Panels:**
- CanGrow — panel expands to enclose child components that cross its border
- CanShrink — panel shrinks to the combined size of all contained components

**Bands:**
- CanGrow — band grows taller when a component crosses its lower border
- CanShrink — band shrinks to the height of its tallest contained component
- Exception: cross-bands change **width**, not height

---

## GrowToHeight Property

When multiple components are on a band and some grow taller than others,
components that don't grow can appear misaligned (short cells next to tall ones).

`GrowToHeight = True` — binds the bottom border of a component to the bottom
border of its container (band or panel). The component stretches vertically to match
the tallest sibling.

**Works on:** any component, including those that already grow.
**Default:** False

> In the Rapport Sommaire, text cells showing product comments have
> `CanGrow = True` and neighboring cells have `GrowToHeight = True` to
> maintain consistent row heights across all columns.

---

## ShiftMode Property

When a component grows or shrinks, components placed below it need to shift
accordingly. `ShiftMode` controls this.

Three flags (each can be True or False independently):

| Flag | Default | Description |
|---|---|---|
| `IncreasingSize` | True | When a component above grows, this component shifts down |
| `DecreasingSize` | False | When a component above shrinks, this component shifts up |
| `OnlyInWidthOfComponent` | False | Only shift when the growing component's width overlaps this component's left border |

**Typical setup:** `IncreasingSize = True, DecreasingSize = False` — components
flow down when content above grows, but don't pull up when it shrinks.

---

## Panels

A Panel is a rectangular container that can hold other components **and bands**.

### What Can Go Inside a Panel
- Any component (text, image, barcode, etc.)
- DataBand, HierarchicalBand, ChildBand, GroupHeader, GroupFooter, Header, Footer ✓
- Report Title, Report Summary, Page Header, Page Footer ✗ (cannot be on a panel)

### Placement Options
- **Panel on Page** — creates an independent print stream; acts like a mini-page
- **Panel on Band** — groups components or adds bands within a band
- **Panel on Panel** — nested panels (use sparingly — complicates the template)

Number of panels per page: unlimited.

### Side-by-Side Reports Using Panels
Two independent lists printing simultaneously on one page:

1. Place two panels on the page
2. Set `DockStyle = Left` on Panel 1, `DockStyle = Right` on Panel 2
3. Place HeaderBand + DataBand on Panel 1 (first list)
4. Place HeaderBand + DataBand on Panel 2 (second list)

Both lists render simultaneously on the same page — much simpler than Sub-Reports for this purpose.

### Multiple Tables on One Page
Same approach — place multiple panels on the page, each with its own DataBand
positioned in different areas of the page.

### Clone Component
A special component that duplicates a Panel's output in another location.
- Place the Clone component, then set its target panel in the Clone designer
- Useful for multi-column reports where first column uses the panel and additional
  columns use Clone components
- Clone output order follows the placement order on the page

---

## Watermarks

Three methods to add watermark/background content to pages:

### Method 1 — Watermark Property (on the Page)

Text watermark properties:
| Property | Description |
|---|---|
| `Text` | Watermark text |
| `TextBrush` | Brush/color for the text |
| `Font` | Font for the watermark text |
| `Angle` | Rotation angle in degrees |
| `ShowBehind` | True = behind page content; False = in front |
| `Enabled` | Enable/disable the watermark |

Image watermark properties:
| Property | Description |
|---|---|
| `Image` | The image to display |
| `ImageAlignment` | How to position image on the page |
| `ImageMultipleFactor` | Scale multiplier |
| `AspectRatio` | Preserve image proportions |
| `ImageTiling` | True = tile the image across the whole page |
| `ImageTransparency` | Transparency level |
| `ImageStretch` | Stretch image to fill the page |
| `ShowImageBehind` | True = behind; False = in front |

Limitation: one text + one image per page via Watermark property.

### Method 2 — Overlay Band

A band that prints over or behind ALL page content — more flexible than Watermark.

**PrintOn property values:**
- `All pages` — every page
- `ExceptFirstPage` — skip page 1
- `ExceptLastPage` — skip last page
- `ExceptFirstAndLastPage` — skip both first and last
- `OnlyFirstPage` — first page only
- `OnlyLastPage` — last page only
- `OnlyFirstAndLastPage` — first and last pages only

**VerticalAlignment property:**
- `Top` — renders before PageHeader (top of page)
- `Center` — renders in the center, in front of data
- `Bottom` — renders after PageFooter (bottom of page)

Overlay band supports: text, images, primitives, any component.
Scripts work in Overlay band (Compilation mode).

### Method 3 — Direct Placement on Page
Place any component directly on the page (not on a band).
The `Linked` property:
- `False` — component position is relative to the page
- `True` — component position is fixed relative to its "owner" item

---

## Page Header Band

- Prints at the **top of every page**
- Unlimited number per page
- Common content: page numbers, report title, company info, date
- `PrintOnEvenOddPages` property:
  - `Ignore` — prints on all pages (default)
  - `PrintOnEvenPages` — even pages only
  - `PrintOnOddPages` — odd pages only

Example (put in Page Header, prints on every page):
```
{PageNofM}          → "Page 1 of 5"
{Today}             → current date
```

`TitleBeforeHeader` property on the ReportTitleBand:
- `False` (default) — Page Header prints ABOVE Report Title
- `True` — Report Title prints ABOVE Page Header (first page)

---

## Page Footer Band

- Prints at the **bottom of every page**
- Unlimited number per page
- Common content: page numbers, "Powered by Microvellum", copyright
- Same `PrintOnEvenOddPages` property as Page Header

---

## Report Title Band

- Prints **once at the start of the report** (before any data)
- Placed after Page Header, before Header/DataBand
- Unlimited per page
- `PrintIfEmpty = True` — prints even if no DataBand data
- `TitleBeforeHeader` — controls whether Report Title or Page Header prints first

---

## Report Summary Band

- Prints **once at the end of the report** (after all data)
- Placed after last Footer band
- Unlimited per page
- `KeepReportSummaryTogether = True` (default) — keeps at least one data row with summary
- `PrintAtBottom = True` — anchor summary to bottom of last page (regardless of data amount)
- `PrintIfEmpty = True` — prints even if no DataBand data

Common use: grand totals, signatures, report closing statements.

---

## Barcodes

The Barcode component supports both linear and 2D barcodes.

### Linear Barcodes
EAN/UPC family: UPC-A, UPC-E, EAN-13, EAN-8, EAN-128, ITF-14, JAN-13, JAN-8, ISBN-10, ISBN-13
Other: Code39, Code93, Code128, Code11, Codabar, Interleaved 2of5, Pharmacode, Plessey, MSI, FIM, Postnet, Australia Post, Royal Mail, Royal TPG Post

### 2D Barcodes
- **PDF417** — high-density; supports macro for multi-barcode sequences
- **Datamatrix** — square; used in manufacturing
- **QR Code** — most common; supports GS1 standard

### Barcode Properties
- Set via the **Barcode Editor** (double-click the barcode component)
- `Code` property — the value to encode (can be an expression: `{Parts.PartNumber}`)
- Size controlled by: `AutoSize`, `Module`, `AspectRatio`, `Height`

---

## Appearance Properties (Brushes, Fonts, Borders)

### Brush Types
- `Solid` — flat fill color
- `Hatch` — pattern fill (diagonal lines, dots, etc.)
- `Gradient` — two-color gradient (horizontal, vertical, diagonal, corner)
- `Glare` — glass-like gradient effect

### Border Properties
- Set per side: Left, Right, Top, Bottom
- Style: Solid, Dashed, Dotted, Double, etc.
- Color and width per side
- `DropShadow` — add a shadow effect

### Font Properties
- Family, Size, Bold, Italic, Underline, Strikethrough
- Color
- Antialiasing

---

## Styles

Styles are named sets of formatting properties reusable across components.

### Style Designer
File → Styles → Open Style Designer (or Styles property on report template).

**Style types:** Component, Chart, Gauge, Map, Cross-Tab, Table, Cards, Indicator, Progress, Report Control, Watermark, Collections

### Applying Styles
- `ComponentStyle` property on any component — apply a named style
- `OddStyle` / `EvenStyle` on DataBand — apply alternating row styles
- Styles apply: brush, font, border, text alignment, and more

### Collections
Multiple styles grouped together — apply a named collection to a component
for coordinated multi-property formatting.

---

## Columns — Complete Reference

### Columns on Page
Set three properties on the **Page**:
- `Columns` — number of columns (0 = disabled, 2+ = multi-column)
- `ColumnWidth` — width of each column
- `ColumnGaps` — space between columns

The page is divided vertically. Data fills the first column top-to-bottom, then overflows to the next column, then a new page when all columns are full.

Number of columns per page: unlimited.

---

### Columns on DataBand
Set the same three properties on the **DataBand**:
- `Columns` — number of columns (2+)
- `ColumnWidth` — width of each column
- `ColumnGaps` — space between columns
- `ColumnDirection` — `AcrossThenDown` or `DownThenAcross`

#### AcrossThenDown Mode
Data fills left to right — one row per column slot, then a new DataBand row for the next set of columns. Easy to set up; harder to read top-to-bottom.

```
Row 1 Col1 | Row 1 Col2 | Row 1 Col3
Row 2 Col1 | Row 2 Col2 | Row 2 Col3
```

#### DownThenAcross Mode
Data fills the first column top-to-bottom, then the second, then the third. The engine distributes rows **evenly** across columns. Better readability for lists.

```
Row 1  | Row 11 | Row 21
Row 2  | Row 12 | Row 22
Row 3  | Row 13 | Row 23
...    | ...    | ...
```

`MinRowsInColumn` property — minimum rows in the first column when using DownThenAcross. Default = 0 (even distribution). Set to N to ensure at least N rows appear in column 1.

> When using `MinRowsInColumn`, also set `PrintIfEmpty = True` on ColumnHeader/Footer bands.

---

### Column Header Band
- Outputs **column titles** that repeat above every column on the DataBand
- Unlike HeaderBand (prints once), ColumnHeaderBand repeats per column
- `PrintIfEmpty = True` — print column headers even for empty columns

### Column Footer Band
- Outputs **column totals/footers** that repeat below every column
- `PrintIfEmpty = True` — print column footers even for empty columns

### Band Output Order (AcrossThenDown)
1. All Header bands (top-down by position)
2. ColumnHeader bands repeat across columns
3. Data output in columns
4. ColumnFooter bands (first)
5. Footer bands (after all data rows)

> If `PrintOnAllPages = True` on Footer bands, they output in page position order.

### Band Output Order (DownThenAcross)
Same as AcrossThenDown except:
- If `PrintOnAllPages = False` on Footer, only ColumnFooter bands output; Footer bands are ignored.

---

### Page Break Properties

| Property | Set On | Effect |
|---|---|---|
| `NewPageBefore` | Any band | Force new page BEFORE this band renders |
| `NewPageAfter` | Any band | Force new page AFTER this band renders |
| `NewColumnBefore` | Any band | Force new column BEFORE this band |
| `NewColumnAfter` | Any band | Force new column AFTER this band |

When a new page/column is created, all service bands (Page Header, Page Footer, Header) render first on the new page/column.

`Break if Less Than` — auto-break if remaining page space < N% (0 = disabled).
`Skip First` — skip the page/column break on the very first row (works with NewPageBefore / NewColumnBefore).
