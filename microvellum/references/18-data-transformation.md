# Data Transformation — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## What is Data Transformation

Data Transformation is a pre-processing tool inside the Report Dictionary that lets
you reshape, join, group, filter, sort, and calculate data BEFORE it reaches the report bands.
The result is a virtual table that can be used as a data source for any DataBand.

Access: Dictionary tab → New Item → **New Data Transformation**

---

## When to Use Data Transformation

Use it when you need to:
- **Join** two tables that don't have a relation yet
- **Pre-group** data by a category (e.g. sales by category)
- **Pre-filter** data at the source before it reaches any band
- **Add calculated columns** (running totals, percentages, replaced values)
- **Skip or limit rows** (e.g. show only the top 10)
- **Pre-sort** data before rendering

---

## Data Transformation Structure

| Setting | Description |
|---|---|
| Name in Source | Technical internal name |
| Name | Display name used in report |
| Alias | Name shown when Use Alias is enabled in dictionary |

### Field Modes
Each field in a transformation has a **Mode**:

| Mode | Default For | Description |
|---|---|---|
| **Dimension** | Non-numeric types | The grouping field — values of this field define groups |
| **Measure** | Numeric types | The aggregated field — values are summed, counted, etc. per group |

> To group by a field: keep it as **Dimension**.
> To aggregate a field: switch it to **Measure** and select a function.

### Adding Fields
- Drag a **data column** from the dictionary → adds that column
- Drag a **data source** → adds ALL columns from that source
- Right-click the field list → **New Dimension** or **New Measure**

### Field Expression
Each field has an **Expression** property — can be a column reference or a formula:
```
Categories.CategoryName
Products.UnitPrice * Products.UnitsOnOrder
ToUpperCase(Categories.CategoryName)
```

### Field Type
Explicitly set the data type: String, Integer, Decimal, Byte[], Object, etc.

---

## Joining Tables

### Method 1 — Join via Relation
1. Create a Relation between the two data sources in the Dictionary
2. Set **Active Relation = True** on that relation
3. Drag columns from both tables into the transformation
4. The engine uses the active relation to match rows

> If multiple relations exist from child to parent and none has Active Relation set,
> the first relation in the child source is used.

### Method 2 — Join Unrelated Tables
1. Drag columns from Table 1
2. Drag columns from Table 2
3. The larger table's rows display first, then the smaller table's rows
4. Non-matching cells: empty for non-numeric, 0 for numeric

---

## Grouping Data

### Group from One Table
1. Add all needed columns to the transformation
2. For all fields **except** the grouping field: switch Mode to **Measure**
3. The grouping field stays as **Dimension**
4. Select an aggregate function for each Measure field (Sum, Count, Avg, etc.)

**Example:** Sales by Category
- `Categories.CategoryID` → Dimension (group by this)
- `Products.ProductName` → Measure (Count)
- `Products.UnitPrice` → Measure (Sum or Avg)

### Group from Multiple Tables
1. Ensure relations exist between all tables
2. Drag columns from each table
3. Set each field's Mode (Dimension or Measure)
4. Multi-level grouping: some Dimensions group further within other Dimensions

> Number of grouping levels is unlimited.

---

## Applying Functions

Available functions depend on the field's Mode and data type:

### On Dimension fields (non-aggregate)
Any expression function works:
```
ToUpperCase(Categories.CategoryName)
Left(Products.Name, 10)
Year(Orders.OrderDate)
```

### On Measure fields — Non-numeric data
Only these aggregate functions are available:
- `Count()` — total number of values
- `DistinctCount()` — unique value count
- `First()` — first value in group
- `Last()` — last value in group

### On Measure fields — Numeric data
Full range of aggregate functions:
- `Sum()`, `Avg()`, `Median()`
- `Max()`, `Min()`
- `Count()`, `DistinctCount()`
- `First()`, `Last()`

---

## Filtering Data

Three methods via the **field header** in the preview panel:

### Method 1 — Value Selection
Click field header → check/uncheck values to include/exclude.
Fast for discrete values (categories, room names, etc.).

### Method 2 — Type Filter
Click field header → choose filter type (String Filters / Number Filters / Date Filters)
→ select a logical operation and enter a value.

Available operations:
- String: equal, not equal, containing, not containing, beginning with, ending with, between
- Number: equal, not equal, greater than, less than, between
- Date: equal, before, after, between

### Method 3 — Custom Filter
Click field header → Custom Filter → add multiple filter conditions.
Filters within one field use OR logic.
Filters across different fields use AND logic.

---

## Skip and Limit Rows

Limit the rows returned by a transformation:
- **Skip** N rows from the start
- **Limit** to N rows total

Use case: show only the top 10 products by sales.

---

## Running Total

Adds a cumulative total column:
- Each row's value = sum of all previous rows + current row
- Creates a new column in the transformation

---

## Running Average

Like Running Total but divides by row count — each row shows cumulative average.

---

## Show Percentage

Adds a percentage column relative to the total:
- Each row shows its value as a percentage of the column total

---

## Replace Values

Replace specific values in a column with different values:
- Define a map of old → new values
- Useful for translating codes to labels

---

## Sort Data

Pre-sort the transformation data before it reaches the report:
- Click field header → Sort Ascending / Descending / No Sort
- Can sort by multiple fields

---

## Using Data Transformation as a Data Source

Once created, the transformation appears in the Dictionary as a new data source.
Assign it to a DataBand's `DataSource` property like any other table.

This gives you a clean, pre-processed table — no complex expressions needed on the bands.

---

## Practical Microvellum Uses

| Use Case | Transformation Operation |
|---|---|
| Count unique rooms across all products | Group Products by RoomName → Count |
| Total sheet material by name | Group PlacedSheets by Name → Sum(Quantity) |
| Top 5 hardware items by quantity | Sort by TotalQuantity descending → Limit to 5 |
| Filter out zero-quantity products | Filter Products where Quantity > 0 |
| Calculate % of total per edgebanding type | Show Percentage on Edgebanding.Quantity |
| Join products with project names | Join Products + Projects via relation |
