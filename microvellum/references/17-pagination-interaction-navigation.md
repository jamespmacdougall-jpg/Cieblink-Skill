# Pagination, Interaction & Navigation — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Pagination — Page Numbering

Page numbers are output using system variables in text component expressions.
Place text components on PageHeaderBand or PageFooterBand.

### Page Number Variables

| Expression | Output | Notes |
|---|---|---|
| `{PageNumber}` | Current page number | Affected by ResetPageNumber |
| `{TotalPageCount}` | Total pages | Affected by ResetPageNumber |
| `{PageNofM}` | "Page X of Y" localized | Affected by ResetPageNumber |
| `{PageNumberThrough}` | Current page — continuous | Ignores ResetPageNumber |
| `{TotalPageCountThrough}` | Total pages — continuous | Ignores ResetPageNumber |
| `{PageNofMThrough}` | "Page X of Y" — continuous | Ignores ResetPageNumber |

### Custom page number format
```
{PageNumber} Of {TotalPageCount}      → "5 of 10"
Page {PageNumber} / {TotalPageCount}  → "Page 5 / 10"
```

### ResetPageNumber Property (on Page)
- `False` (default) — numbering continues across all page templates
- `True` — numbering resets to 1 for this page template

> Use `{PageNofMThrough}` (as in the Rapport Sommaire footer) when you want
> continuous page numbering even across multi-template reports.

---

## Page & Column Breaks

### NewPageBefore / NewPageAfter
Forces a page break before or after a band. Set on the DataBand or GroupHeaderBand.

### NewColumnBefore / NewColumnAfter
Forces a column break in multi-column reports.

### Break if Less Than
Set on a DataBand. Forces a new page if remaining page space is less than N%:
- `0` (default) = disabled
- `50` = force new page if less than 50% of page remains

### Skip First Property
Works with NewPageBefore/NewColumnBefore:
- `True` — first row prints on current page, then breaks; subsequent rows get fresh pages
- `False` — blank page/column is created before the first row

### CanBreak Property
Controls whether a component or band can split across pages:
- `False` (default) — component moves to next page whole
- `True` — component splits; first part stays, rest moves to next page

**CanBreak rules:**
- For Text to break, its containing **band** must also have `CanBreak = True`
- For Panel to break, set `CanBreak = True` on the Panel
- Applies to: Text, RichText, Image, Band, Panel

---

## Columns (Multi-Column Reports)

### Columns on Page
Set via Page properties → Columns count.

**Column modes:**
- `AcrossThenDown` — fills left column, then right column (newspaper style)
- `DownThenAcross` — fills column top-to-bottom, then moves to next column

`MinimalNumberOfRowsInColumn` — minimum rows before a new column starts.

### Column Bands
- `ColumnHeaderBand` — prints at top of each column
- `ColumnFooterBand` — prints at bottom of each column
- Both have `PrintIfEmpty` property

### Columns on DataBand
DataBands can also have their own internal columns using the Columns property.
Same AcrossThenDown / DownThenAcross modes apply.

---

## Bookmarks

Bookmarks mark components for navigation and display the report's structure tree.

### Setting a Bookmark
Set `Interaction.Bookmark` property on any component:
```
{Products.Name}                        — simple bookmark
{Customers.Country}                    — group-level bookmark
```

### Bookmark Hierarchy via Expression
Use `%\level1\level2\level3` syntax:
```
%\{Customers.Country}\{Customers.CompanyName}\{Customers.Phone}
```
Creates a 3-level bookmark tree: Country → Company → Phone

### Bookmark Nesting Rules
- Page bookmarks are always highest level
- GroupHeader bookmarks are above DataBand bookmarks
- Master bookmarks contain Detail bookmarks automatically

### Bookmarks via Script (Compilation mode)
```vb
Bookmark.Add("My Bookmark")                          — level 1
Bookmark["My Bookmark"].Add("Level2")               — level 2
Bookmark["My Bookmark"]["Level2"].Add("Level3")     — level 3
```

---

## Hyperlinks

Set `Interaction.Hyperlink` property on any component.

### Internal link (by Bookmark)
Prefix with `#` — navigates to a component with matching Bookmark value:
```
#MyBookmark
#{Products.Name}
```

### Internal link (by Tag)
Prefix with `##` — navigates by Interaction.Tag property (doesn't show in bookmark tree):
```
##MyTag
```

### External link
No prefix — sent directly to OS:
```
http://www.stimulsoft.com
mailto:mail@domain.com
notepad.exe
```

---

## Drill-Down Reports

Drill-down creates interactive reports where clicking a value opens a detailed view.

### Drill-Down Using Report Pages
1. Set `Interaction.Drill-Down Enabled = True` on the clickable component
2. Set `Interaction.Drill-Down Page` to the page with detail data
3. Add Drill-Down Parameters (Name + Expression) to pass values
4. Add filter on the detail DataBand:
   ```vb
   (int)this["ShipperID"] == Orders.ShipVia
   ```

### Drill-Down Using External Report
1. Set `Interaction.Drill-Down Enabled = True`
2. Set `Interaction.Drill-Down Report` to the full path of the detail report file
3. Add Drill-Down Parameters
4. Filter in the external report:
   ```vb
   (int)this["CategoryID"] == Products.CategoryID
   ```

### Drill-Down Parameters
Pass values from the main report to the detail report:
- `Name` — parameter name (use `ReportAlias`, `ReportTitle` to initialize report properties)
- `Expression` — value to pass (e.g. `Categories.CategoryName`)

### Interactive Selection
Drill-down on the same page — clicking a DataBand row filters another DataBand:
1. Set `Interaction.Selection Enabled = True` on the Master DataBand
2. Add filter on the Detail DataBand:
   ```
   DataMasterBand.SelectedLine == Products.CategoryID
   ```

---

## Dynamic Sorting

Allow users to click column headers to re-sort the report in the preview:

1. Set `Interaction.Sorting Enabled = True` on the clickable header component
2. Set `Interaction.Sorting Column` to the data column to sort by
3. Each click toggles Ascending ↔ Descending
4. Hold **Ctrl** while clicking to sort by multiple columns simultaneously

---

## Dynamic Collapsing

Allow users to expand/collapse groups in the preview:

1. Select the GroupHeaderBand or component that is the collapse title
2. Set `Interaction.Collapsed Enabled = True`
3. Set `Interaction.Collapsed` to an expression:
   ```
   {GroupLine != 1}     — collapse all groups except the first
   True                 — all collapsed by default
   False                — all expanded by default
   ```
4. Optionally set `Interaction.Collapse Group Footer = True` to also collapse the footer

The component shows ▶ when collapsed, ▼ when expanded.
Multi-level collapsing is supported.

---

## Editable Reports

Allow users to edit specific components in the preview before printing/exporting:

Set `Editable = Yes` on: Text, Text in Cells, RichText, CheckBox

For PDF export: enable `Restrict Editing = Except Editable Fields` to limit editing
to only components with `Editable = Yes`.

---

## Table of Contents

### Method 1 — Anchors + Scripts (Compilation mode only)
```vb
' In RenderingEvent — create an anchor
AddAnchor("MyAnchorName")

' In a text component expression — get the page number for an anchor
{GetAnchorPageNumber("MyAnchorName")}
```

### Method 2 — TOC Component
A dedicated Table of Contents component that automatically collects all bookmarks
and generates a hyperlinked table of contents with page numbers.

Place the TOC component on a page. It uses the bookmark tree to build its entries automatically.
