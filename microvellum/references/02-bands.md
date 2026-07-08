# Band Types — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## What is a Band

A band is a horizontal strip on a report page that controls when and how data prints.
Everything in a report lives on a band. Band TYPE determines when it renders —
not its physical position on the canvas.

---

## Standard Bands

| Band | Renders | Typical Use |
|---|---|---|
| `ReportTitleBand` | Once, at start of report (first page) | Report title, logo, header info |
| `ReportSummaryBand` | Once, at end of report (last page) | Grand totals, signatures |
| `PageHeaderBand` | Top of every page | Column headers, page title |
| `PageFooterBand` | Bottom of every page | Page number, "Powered by..." |
| `HeaderBand` | Before its DataBand, on each page it appears | Column headers for a list |
| `FooterBand` | After its DataBand completes | List totals |
| `DataBand` | Once per row of data | One row per product, part, etc. |
| `GroupHeaderBand` | Once at start of each group | Group label, group header |
| `GroupFooterBand` | Once at end of each group | Group totals |
| `ColumnHeaderBand` | Top of each column (when using columns) | Column header |
| `ColumnFooterBand` | Bottom of each column | Column footer |
| `ChildBand` | Always directly after its parent band | Continuation of parent; multi-line rows |
| `EmptyBand` | Fills remaining space at bottom of page | Fills empty rows to match list formatting |
| `HierarchicalBand` | Special band for tree-style data | Self-referencing parent-child data |
| `OverlayBand` | Overlaid on every page | Watermarks, background graphics |

---

## Rendering Order

Band types render in this order (top to bottom per page):
1. Page Header
2. Report Title (first page only)
3. Group Header(s) — outermost first
4. Header (column headers)
5. **DataBand** (repeats per row)
6. Group Footer(s) — innermost first
7. Footer
8. Report Summary (last page only)
9. Page Footer

> **Critical:** Band position on the design canvas does NOT determine render order.
> Band TYPE and MasterComponent relationships determine order at render time.

---

## Band Ownership Rules

**Header and Footer bands belong to a DataBand** based on position:
- A HeaderBand belongs to the first DataBand placed below it (with no other DataBand between them)
- A FooterBand belongs to the last DataBand placed above it (with no other DataBand between them)
- GroupHeader/GroupFooter follow the same rule

**Always use equal numbers of GroupHeader and GroupFooter bands** to avoid
unexpected results. If counts are unequal, outer bands are used and inner ones ignored.

---

## DataBand Properties

| Property | Description |
|---|---|
| `DataSource` | Which table this band pulls rows from |
| `MasterComponent` | Parent DataBand for Master-Detail reports |
| `DataRelationName` | Relation that filters child rows to match parent |
| `CountData` | Print band N times with no data source (virtual/empty band) |
| `PrintIfDetailEmpty` | Print master row even if no detail rows exist (default: false) |
| `KeepDetails` | Keep master and all detail rows on same page (default: false) |
| `CalcInvisible` | Calculate totals even when band is hidden (default: false) |
| `OddStyle` / `EvenStyle` | Style name for alternating row colors |
| `Sort` | Sorting: column(s) and direction |
| `Filters` | Filter expressions (Value wizard or Expression) |
| `FilterOn` | Enable/disable all filters on this band |
| `MultipleInitialization` | Re-initialize data source for each container/detail |

---

## Band Keep-Together Properties

| Property | Band | Description |
|---|---|---|
| `KeepHeaderTogether` | HeaderBand | Print header with at least first data row (default: true) |
| `KeepFooterTogether` | FooterBand | Print footer with at least last data row (default: true) |
| `KeepGroupTogether` | GroupHeaderBand | Print entire group on same page |
| `KeepGroupHeaderTogether` | GroupHeaderBand | Print group header with at least first row (default: true) |
| `KeepGroupFooterTogether` | GroupFooterBand | Print group footer with at least last row (default: true) |
| `KeepDetails` | DataBand | Keep master and details on same page |
| `KeepChildTogether` | ChildBand | Keep child band with its parent (default: true) |
| `KeepReportSummaryTogether` | ReportSummaryBand | Keep summary together |

---

## Band Print Control Properties

| Property | Description |
|---|---|
| `PrintOn` | Which pages: AllPages, ExceptFirst, ExceptLast, FirstPage, LastPage, OddPages, EvenPages |
| `PrintOnEvenOddPages` | Restrict to even or odd pages |
| `PrintOnAllPages` | Print on every page (for headers/footers) |
| `PrintAtBottom` | Print at bottom of page (for footers) |
| `PrintIfDetailEmpty` | (DataBand) Print master even with no detail rows |
| `PrintIfEmpty` | Print even if data source is empty |
| `CanBreak` | Allow band to split across pages |
| `CanShrink` | Shrink band height if content is smaller |
| `CanGrow` | Grow band height if content is taller |

---

## GroupHeaderBand — Grouping Conditions

Set the `Condition` property of the GroupHeaderBand to define the grouping expression.
**You MUST define a condition — without it, no grouping occurs.**

```
{Products.Projects.Name}                   — group by project name
{ProductsPrompts.Products.ProductSpecGroupName}  — group by spec group
{Products.RoomName}                         — group by room
{Decimal.Parse(Products.ItemNumber)}        — group by numeric item number
```

**Sort Direction** property on GroupHeaderBand:
- `None` — data in original order (fastest, use when pre-sorted)
- `Ascending` — A→Z, smallest→largest (default)
- `Descending` — Z→A, largest→smallest

**Sort by total expression** — Set `Summary Expression`, `Summary Type`, and
`Summary Sort Direction` on the GroupHeaderBand to sort groups by their calculated totals.

---

## GroupHeaderBand Events

Three special events (VB.Net, Compilation mode only):

| Event | When |
|---|---|
| `BeginRenderEvent` | Before first row of the group renders — use to initialize variables |
| `RenderingEvent` | For each row within the group |
| `EndRenderEvent` | After all rows of the group render — use for group totals |

---

## ChildBand

- Placed directly after any band (Header, DataBand, GroupHeader, etc.)
- Prints alongside its parent — same number of times as the parent
- Can have a different background, borders, and data
- Common uses: multi-line row headers, continuation of DataBand data
- `KeepChildTogether = True` (default) — keeps child with its parent on same page
- No limit on number of Child bands placed after a single parent

---

## EmptyBand

Fills the bottom of a page with empty formatted rows to match the list above.
Place it after the last DataBand on the page (but before footer bands).
Set footer bands' `PrintAtBottom = True` to push them to the bottom.

**SizeMode property:**
| Value | Behavior |
|---|---|
| `AlignFooterToTop` | (default) Footer moves up to fill empty space |
| `AlignFooterToBottom` | If no room for EmptyBand, don't output it |
| `IncreaseLastRow` | Stretch last empty row to use remaining partial space |
| `DecreaseLastRow` | Shrink last empty row if it doesn't fit |

> EmptyBand does NOT work inside Panel or Sub-Report components.

---

## HierarchicalBand

For self-referencing (tree) data — e.g. a parts list where some parts are sub-parts.

Key properties:
- `KeyDataColumn` — the primary key column of this record
- `MasterKeyDataColumn` — the column that points to the parent record
- `ParentValue` — root level identifier
- `Indent` — pixels to indent each level
- `Locked` — when True, text components don't shift with the indent

---

## Page Header / Footer Bands

- `PageHeaderBand` — prints at top of every page
- `PageFooterBand` — prints at bottom of every page
- `PrintOnEvenOddPages` — restrict to odd or even pages only
- Can contain: page numbers, report title, date, company logo

---

## Report Title / Summary Bands

- `ReportTitleBand` — prints once at start of report
- `ReportSummaryBand` — prints once at end of report
- `ReportTitleBand` property — specifies which page it appears on
- `KeepReportSummaryTogether` — keep summary on one page
- `Print At Bottom` — anchor summary to bottom of last page
- `Print If Empty` — print even if no data

---

## Watermark / Overlay

- `Watermark` property on a Page — text or image behind/over page content
  - Properties: Text, TextBrush, Font, Angle, ShowBehind
- `OverlayBand` — a band that prints over or behind all page content
  - `VerticalAlignment` — where to place it vertically on the page
  - Can be placed directly on the page at any position

---

## Column Bands (Multi-Column Reports)

When columns are enabled on the page or DataBand:

| Band | Purpose |
|---|---|
| `ColumnHeaderBand` | Header for each column |
| `ColumnFooterBand` | Footer for each column |

Column modes:
- `AcrossThenDown` — fills columns left to right, then moves down
- `DownThenAcross` — fills a column top to bottom, then moves to next column

`MinimalNumberOfRowsInColumn` — minimum rows before starting a new column.

---

## Panels

A Panel is a container that holds bands. Panels allow:
- Multiple independent lists side-by-side on one page
- Nested panels on bands
- Side-by-side reports (using sub-reports in panels)
- `CanBreak` — panels can break across pages
- `CanGrow` / `CanShrink` for panels

> Place multiple panels side-by-side on a page for multi-column layouts.
> Each panel can have its own DataBand.
