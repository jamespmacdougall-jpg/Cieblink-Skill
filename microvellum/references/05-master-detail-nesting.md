# Master-Detail Reports & Nesting — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## What is a Master-Detail Report

A Master-Detail report outputs data organized in levels connected to each other.
Each Master row corresponds to zero or more Detail rows from a related data source.

Examples:
- Work Order → Products in that work order
- Product → Parts in that product
- Category → Products in that category

The Detail data is "nested" inside each Master row. The number of nesting levels is **unlimited**.

---

## The Two Required Properties (BOTH must be set)

### 1. MasterComponent (on the Detail DataBand)
Tells the Detail band which band is its parent. Without this, two independent full
lists print one after the other.

Set via:
- DataBand Editor → **Master Component** tab
- `MasterComponent` property in the Properties panel

### 2. DataRelationName (on the Detail DataBand)
Tells the Detail band which rows to show for the current Master row. Without this,
ALL Detail rows print for EVERY Master row.

Set via:
- DataBand Editor → **Relation** tab
- `DataRelationName` property in the Properties panel

> **If DataRelationName is not set:** every Detail record prints for every Master record.
> **If MasterComponent is not set:** two independent full lists print separately.

---

## Creating a Relation

A Relation must exist in the **Dictionary** before it can be assigned to a band.

**Steps:**
1. Open the Dictionary tab (bottom of Properties Window)
2. Click **New Item** icon → select **New Relation**
3. Fill in the New Relation dialog:

| Field | Description |
|---|---|
| Name in Source | Internal technical name |
| Name | Display name for the relation |
| Alias | Optional alias |
| Parent DataSource | The Master table |
| Child DataSource | The Detail table |
| Parent column-keys | Primary key(s) in parent (usually `LinkID`) |
| Child column-keys | Foreign key(s) in child (usually `LinkID[ParentName]`) |

**ADO.NET rules for column-keys:**
1. Same number on each side
2. Types must match (String↔String, Int↔Int)

The new relation appears under the **child table** in the Dictionary tree.

---

## Multilevel Nesting

For 3+ levels, repeat the pattern for each level:

```
DataBand1 (Products)
  → DataBand2 (Subassemblies)
      MasterComponent = DataBand1
      DataRelationName = Products-Subassemblies
    → DataBand3 (Parts)
        MasterComponent = DataBand2
        DataRelationName = Subassemblies-Parts
```

Each Detail band must have both its own MasterComponent and DataRelationName set.

**One Master can have multiple Detail bands:**
```
DataBand1 (Products) — Master
  DataBand2 (Parts) — Detail 1
  DataBand3 (Hardware) — Detail 2
  DataBand4 (Edgebanding) — Detail 3
```
Each of the three Detail bands sets MasterComponent = DataBand1 and its own DataRelationName.

---

## Headers and Footers in Master-Detail

The same rule applies as for simple lists:
- A HeaderBand belongs to the first DataBand placed below it
- A FooterBand belongs to the DataBand above it
- GroupHeaderBands and GroupFooterBands follow the same proximity rule

For a 2-level report:
```
HeaderBand1     → belongs to DataBand1 (Master)
DataBand1       (Master)
  DataBand2     (Detail — MasterComponent=DataBand1)
FooterBand1     → belongs to DataBand1 (Master)
```

---

## Master-Detail with GroupHeaderBands

You can group both Master and Detail levels:
```
GroupHeaderBand1  (group Master — e.g. by Project)
  DataBand1       (Master — Products)
    DataBand2     (Detail — Parts)
GroupFooterBand1  (Master group totals)
```

---

## Key Properties for Master-Detail

| Property | Band | Description |
|---|---|---|
| `MasterComponent` | Detail DataBand | Points to the parent DataBand |
| `DataRelationName` | Detail DataBand | The relation name that filters child rows |
| `PrintIfDetailEmpty` | Master DataBand | Print master row even when no detail rows exist (default: false) |
| `KeepDetails` | Master DataBand | Keep master + all detail rows on same page (default: false) |
| `MultipleInitialization` | DataBand | Re-initialize data source for each container |

---

## PrintIfDetailEmpty

When `PrintIfDetailEmpty = False` (default):
- Master rows with NO detail rows are skipped entirely

When `PrintIfDetailEmpty = True`:
- ALL Master rows print, even those with no detail rows
- The detail section is empty for those master rows

---

## KeepDetails Property

When `KeepDetails = True`:
- Report engine tries to place the Master row and ALL its Detail rows on the same page
- If they don't fit, the whole group moves to the next page
- If even the next page can't fit them, they are forcibly broken

> Use with caution on large datasets — can create large blank spaces at page bottoms.

---

## Row Numbering in Master-Detail

| Variable | Behavior |
|---|---|
| `{Line}` | Resets to 1 at start of each sub-list (per master row) |
| `{LineThrough}` | Continuous across all detail rows — never resets |
| `{DataBand1.Line}` | Line number within a specific named band |

### Accessing another band's line number
```
{DataBand1.Line}.{Line}.{Products.ProductName}
→ "1.1 Product A"
→ "1.2 Product B"
→ "2.1 Product C"
```

---

## Calculating Totals Across Master-Detail Levels

To count ALL detail records across all master records:
```
{Count(MasterBand:DetailBand)}
```
Example: count all products across all categories:
```
{Count(DataBand1:DataBand2)}
```

Place on a footer band that belongs to the Master band.

---

## Master-Detail via Sub-Report

An alternative to the DataBand approach: place a **Sub-Report** component inside
a DataBand, and put the Detail DataBand on the sub-report's page.

- The sub-report DataBand can reference the Master DataBand as its MasterComponent
- Pass data via **Parameters** on the sub-report (useful for filtering)
- Filter expression on the sub-report page: `Products.CategoryID == (int)this["CategoryID"]`

This approach is useful when the Detail section is complex and benefits from
being on its own page layout.

---

## Multiple DataBands Reading Same Child Table (EAV Pattern)

When child table data uses Entity-Attribute-Value storage (like Microvellum's
ProductsPrompts), you need multiple DataBands — one per prompt value to capture:

```
DataBand1 (Products) — Master
  DataBand2 (ProductsPrompts) — reads all prompts, captures "Left_Finished_End"
  DataBand3 (ProductsPrompts) — reads all prompts, captures "Right_Finished_End"
  DataBand4 (ProductsPrompts) — reads all prompts, captures "Color"
```

Each band sets MasterComponent=DataBand1 and DataRelationName=Products-ProductsPrompts.
The BeginRenderEvent on the GroupHeader resets the variables.
The RenderingEvent on each DataBand scans for its target prompt name.

```vb
' RenderingEvent on DataBand2
If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
End If
```
