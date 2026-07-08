# Grouping — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## How Grouping Works

Grouping divides DataBand rows into logical sections based on a condition.
Two bands are required: **GroupHeaderBand** (start of each group) and
**GroupFooterBand** (end of each group).

The report generator automatically sorts rows before grouping (ascending by default).
If data is pre-sorted, set Sort Direction to `None` to skip this step.

> **You MUST define a Condition on every GroupHeaderBand — without it, no grouping occurs.**

---

## GroupHeaderBand

- Output once at the START of each group
- Contains: group label, date, grouping condition value, etc.
- Always bound to the first DataBand placed below it (unless another DataBand is between them)
- The Note band is always output before the Group Header band, regardless of page position

### Condition property
Set the expression that defines the group boundary. When the value changes, a new group starts:
```
{Products.Projects.Name}
{Products.RoomName}
{Products.ProductSpecGroupName}
{Decimal.Parse(Products.ItemNumber)}
{Left(Customers.CompanyName, 1)}          — group by first letter
{Year(Orders.OrderDate)}                  — group by year
```

### Sort Direction property
| Value | Behavior |
|---|---|
| `None` | Original data order — fastest, use when data is pre-sorted |
| `Ascending` | A→Z, 0→9 (default) |
| `Descending` | Z→A, 9→0 |

### Sort by total expression
Set these properties on the GroupHeaderBand to sort groups by their computed totals:
- `Summary Expression` — e.g. `Products.UnitPrice * Products.Quantity`
- `Summary Type` — Sum, Avg, Count, etc.
- `Summary Sort Direction` — Ascending or Descending

> When sort by total is enabled, sort by condition expression is disabled.

---

## GroupFooterBand

- Output once at the END of each group
- Contains: group totals, counts, summaries
- Always belongs to the GroupHeaderBand associated with it
- Will NOT output if there is no associated GroupHeaderBand
- The Group Footer band is always output before the Footer band

### Common group footer expressions
```
{Count()}                              — number of rows in this group
{Sum(Products.Quantity)}               — sum of quantity in this group
{CountDistinct(Products.RoomName)}     — unique rooms in this group
```

---

## Keep-Together Properties

| Property | Band | Default | Description |
|---|---|---|---|
| `KeepGroupTogether` | GroupHeaderBand | false | Move entire group to next page if it doesn't fit |
| `KeepGroupHeaderTogether` | GroupHeaderBand | true | Keep header with at least first data row |
| `KeepGroupFooterTogether` | GroupFooterBand | true | Keep footer with at least last data row |

> Setting KeepGroupTogether=True can cause large blank spaces at page bottom
> when groups have many rows.

---

## Nested Groups

Place multiple GroupHeaderBands above a DataBand for multi-level grouping.
Place matching GroupFooterBands below the DataBand.

```
GroupHeaderBand1  (outer group — e.g. Project)
  GroupHeaderBand2  (inner group — e.g. Room)
    DataBand
  GroupFooterBand2  (inner total — e.g. Room totals)
GroupFooterBand1  (outer total — e.g. Project totals)
```

**Rules:**
- Always use equal numbers of GroupHeader and GroupFooter bands
- The last GroupFooterBand always pairs with the first GroupHeaderBand
- GroupHeaders are processed top-down (topmost = outermost group)
- If counts are unequal: outer bands are used first, inner ones ignored

---

## Hiding a Group Header or Footer

To suppress display but keep the grouping logic:
- Set the height of the GroupHeaderBand or GroupFooterBand to **0**
- The band still exists and processes, but doesn't render visibly

---

## Combining Groups with Master-Detail

You can group both Master and Detail components in a Master-Detail report:
- Add GroupHeaderBands above the Master DataBand to group master records
- Add GroupHeaderBands above the Detail DataBand to group detail records
- Each GroupHeader binds to the DataBand directly below it

---

## Row Numbering in Groups

| Variable | Behavior |
|---|---|
| `{Line}` | Resets to 1 at start of each group |
| `{LineThrough}` | Continuous through all groups — never resets |
| `{GroupLine}` | Counts groups — increments once per group header |

### Access another band's line number
```
{DataBand1.Line}                           — line number in DataBand1
{DataBand1.Line}.{Line}.{Products.Name}   — combine master/detail numbering
```

---

## Events on GroupHeaderBand

Three events fire for each group (VB.Net, Compilation mode only):

```vb
' BeginRenderEvent — fires before first row of group
strGroupVar = ""

' RenderingEvent — fires for each row in the group
strGroupVar = strGroupVar + Products.Name + ", "

' EndRenderEvent — fires after last row of group
' Calculate group totals here
```

---

## GroupLine System Variable

`{GroupLine}` — counts groups, starting at 1. Can be placed in GroupHeader or GroupFooter band.

```
Group {GroupLine}: {Products.Projects.Name}
→ "Group 1: 2596_Ladouceur"
→ "Group 2: 2598_Martin"
```
