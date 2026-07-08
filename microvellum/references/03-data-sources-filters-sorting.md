# Data Sources, Filters & Sorting — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Assigning a Data Source to a DataBand

Three ways to assign a data source:
1. **Double-click** the DataBand → opens the Data Band Editor → select data source
2. **Quick button** on the DataBand → select from dropdown menu
3. **DataSource property** in the Properties panel

In the Data Band Editor, all data sources are grouped by connection category.
Select `(None)` to remove the data source assignment.

### Virtual DataBand (no data source)
Set `CountData` to print the band N times without a data source.
Default is 0 (disabled). Example: print 5 empty rows → set CountData = 5.

---

## Filtering Data

Filters are set on the DataBand via the **Filters** property (or Filters bookmark in the DataBand editor).

### How filters work
Each filter defines a condition. If true → row is output. If false → row is skipped.
Multiple filters can be combined with **And** or **Or** logic.

**FilterOn** property — enables/disables all filters on a band without deleting them.

### Filter types

**Value filter** (wizard-based):
- Data type: String, Numeric, DateTime, Boolean, Expression
- Choose a column and an operation
- Available operations by type:

| Operation | String | Numeric | DateTime | Boolean |
|---|---|---|---|---|
| equal to | ✓ | ✓ | ✓ | ✓ |
| not equal to | ✓ | ✓ | ✓ | ✓ |
| between | | ✓ | ✓ | |
| not between | | ✓ | ✓ | |
| greater than | | ✓ | ✓ | |
| greater than or equal to | | ✓ | ✓ | |
| less than | | ✓ | ✓ | |
| less than or equal to | | ✓ | ✓ | |
| containing | ✓ | | | |
| not containing | ✓ | | | |
| beginning with | ✓ | | | |
| ending with | ✓ | | | |

**Expression filter:**
A text expression that must return a Boolean value.
```vb
' VB.Net examples:
Customers.ID = 53447
Products.Name Like "AVT*"
Hardware.Name Like "Avantech*" And Not Hardware.Name Like "*seul*"
Decimal.Parse(Products.ItemNumber) > 0
```

### Multiple filters
When a band has more than one filter:
- **And** — row is output only if ALL filters are true
- **Or** — row is output if ANY filter is true

---

## Prefilters (Report-Level)

Prefilters are applied before the report loads data, excluding unused table rows
before any processing. This improves performance on large datasets.

Access via: **Report Setup → Apply Prefilters**

Prefilters use the same expression syntax as DataBand filters.

---

## Sorting Data

Sorting is set on the DataBand via the **Sort** property (or Sort bookmark in the editor).

### Sort levels
Each DataBand can have unlimited sort levels.
Sort levels are processed in order (first level sorts first, then second level, etc.).

Each level has:
- **Column or expression** to sort by
- **Direction:** Ascending (A→Z, 0→9) or Descending (Z→A, 9→0)

### Examples
```
Column: Products.Name, Direction: Ascending
Column: {Decimal.Parse(Products.ItemNumber)}, Direction: Ascending
```

### Group sorting
GroupHeaderBand has its own Sort Direction:
- `None` — original data order (fastest; use when data arrives pre-sorted)
- `Ascending` / `Descending` — sort group labels

Sort by total: set `Summary Expression`, `Summary Type`, `Summary Sort Direction`
on the GroupHeaderBand to sort groups by their computed totals (e.g. sort by revenue sum).

> **Important:** Report generator automatically sorts rows before grouping.
> Default sort is ascending. If data arrives pre-sorted, set Sort Direction to None
> to avoid redundant sorting on large datasets.

---

## Data Dictionary — Relations

Relations link two data sources so Detail rows filter to match their Master row.
Created in the **Dictionary** tab → New Item → **New Relation**.

### New Relation dialog fields

| Field | Purpose |
|---|---|
| Name in Source | Technical name used internally |
| Name | Display name shown to user |
| Alias | Alias for the relation |
| Parent DataSource | The "one" side (Master table) |
| Child DataSource | The "many" side (Detail table) |
| Parent column-keys | Primary key field(s) in parent |
| Child column-keys | Foreign key field(s) in child |

**Rules for column-keys (from ADO.NET):**
1. Same number of columns on each side
2. Types must match (String→String, Int→Int, etc.)

**Active Relation** — when multiple relations exist between the same two tables,
the Active Relation sets priority. Only one can be active at a time.
Used in Data Transformation and Dashboards.

### Reference a parent through a relation in an expression
```
{Products.ParentCategories.CategoryName}
{OrderDetails.ParentProducts.ParentCategories.CategoryName}
```

---

## Data Sources in Microvellum Work Orders

Key tables available in Microvellum work order `.sdf` files:

| Table | Contents | Key Fields |
|---|---|---|
| `Products` | One row per cabinet/product | LinkID, ItemNumber, Name, Width, Height, Depth, Quantity, RoomName, WorkOrderName, ProductSpecGroupName, Comments |
| `ProductsPrompts` | Name-value pairs of product prompts | LinkID, LinkIDProduct, Prompts.Name, Prompts.Value |
| `Parts` | Individual parts/pieces | LinkID, LinkIDProduct, Name, Width, Length, Thickness, Quantity |
| `Subassemblies` | Sub-assemblies within products | LinkID, LinkIDProduct |
| `Hardware` | Hardware items | LinkID, LinkIDWorkOrder, Name, TotalQuantity, Comments3 |
| `Edgebanding` | Edgebanding materials | LinkID, LinkIDWorkOrder, Name, Quantity, Thickness, LinFt |
| `PlacedSheets` | Optimized sheet materials | LinkID, Name, Width, Length, Thickness, Quantity |
| `OptimizationResults` | Batch/optimization data | — |
| `WorkOrderBatches` | Work order batch info | LinkID, Name |
| `Projects` | Project info | LinkID, Name |
| `Subassemblies` | Sub-assembly data | LinkID, LinkIDProduct |

### Common relations (LinkID pattern)
Microvellum universally uses `LinkID` as primary key, `LinkID[ParentName]` as foreign key:

| Parent | Child | Parent Key | Child Key |
|---|---|---|---|
| Products | ProductsPrompts | LinkID | LinkIDProduct |
| Products | Parts | LinkID | LinkIDProduct |
| Products | Subassemblies | LinkID | LinkIDProduct |
| Projects | Products | LinkID | LinkIDProject |
| WorkOrderBatches | PlacedSheets | LinkID | LinkIDWorkOrder |
| WorkOrderBatches | Edgebanding | LinkID | LinkIDWorkOrder |
| WorkOrderBatches | Hardware | LinkID | LinkIDWorkOrder |

---

## Data Transformation

The Data Transformation panel allows pre-processing of data before it reaches bands:

- **Join tables** — combine two tables (inner/outer join)
- **Group Data** — aggregate rows by a grouping expression
- **Filter Data** — filter rows before the report
- **Sort Data** — sort rows before the report
- **Running Total** — calculate a cumulative total column
- **Running Average** — calculate a cumulative average column
- **Show Percentage** — add a percentage column
- **Replace Values** — replace specific cell values
- **Skip and Limit Rows** — take only a slice of the data
- **Using Functions** — apply functions to column values

Access via: Data Dictionary → DataSource → right-click → Edit Transformations
