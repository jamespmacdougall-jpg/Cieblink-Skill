# Parent-Child Relationships Between Data Tables

This is the single most important concept to understand when building multi-table reports
in Microvellum Report Designer. Without a properly configured relationship, two data bands
will simply print as two independent full lists, one after the other — not nested.

---

## The Core Concept

A **Relation** tells the report engine how two tables are connected — which field in the
parent table matches which field in the child table. Once established, the child band knows
to only show rows that belong to the current parent row being printed.

**Example:** Products (parent) → Subassemblies (child)
- Without a relation: ALL subassemblies print under EVERY product
- With a relation: only the subassemblies belonging to *that* product print under each product

---

## Two Things Required for a Working Parent-Child Report

Both of these must be set — missing either one breaks the output:

### 1. Master Component (on the child band)
Tells the child band *which band is its parent*. Set via:
- The **Master Component** property of the child DataBand, OR
- The **Master Component** tab in the child DataBand's Data Editor window

### 2. Data Relation (on the child band)
Tells the child band *which rows to show* for the current parent row. Set via:
- The **Data Relation** property of the child DataBand, OR
- The **Relation** tab in the child DataBand's Data Editor window

Without Master Component: the bands are independent (two full lists)
Without Data Relation: the child band repeats ALL its rows for every parent row

---

## How to Create a Relation in the Dictionary

Relations are defined in the **Dictionary** (the data source manager), not on the bands.
You create the relation once in the Dictionary, then reference it on the band.

### Step-by-Step

**Step 1** — Open the Dictionary tab at the bottom of the Properties Window.

**Step 2** — Click the **New Item** icon at the top of the Dictionary window,
then select **New Relation**.

**Step 3** — In the New Relation dialog, fill in:

| Field | What to enter |
|---|---|
| **Name in Source** | Technical name used internally (e.g. `Products_Subassemblies`) |
| **Name** | Display name (e.g. `Products-Subassemblies`) |
| **Parent table** | The "one" side of the relationship (e.g. `Products`) |
| **Parent Key** | The primary key field in the parent table (e.g. `LinkID`) |
| **Child table** | The "many" side (e.g. `Subassemblies`) |
| **Child Key** | The foreign key field in the child table (e.g. `LinkIDProduct`) |

**Step 4** — Click OK. The new relation is added **to the child table** in the Dictionary tree.

> **Active Relation** — sets the priority relation when two tables have multiple relations.
> Only one relation per data source can be active. Used in Data Transformation and Dashboards.

---

## How to Apply the Relation to a DataBand

Once the relation exists in the Dictionary:

1. Click the child **DataBand** on the report canvas
2. In the Properties panel, find **Data Relation** (or open the DataBand Editor → Relation tab)
3. Select the relation you created from the dropdown
4. Also set the **Master Component** property to point to the parent DataBand

The child band will now filter its rows to match the current parent row.

---

## Common Microvellum Table Relationships

These are the key relationships used in Microvellum reports, based on real report analysis:

| Parent Table | Child Table | Link Field (Parent) | Link Field (Child) | Relation Name |
|---|---|---|---|---|
| `Products` | `ProductsPrompts` | `LinkID` | `LinkIDProduct` | `Products-ProductsPrompts` |
| `Products` | `Subassemblies` | `LinkID` | `LinkIDProduct` | `Products-Subassemblies` |
| `Projects` | `Products` | `LinkID` | `LinkIDProject` | `proj-sg` (or similar) |
| `WorkOrderBatches` | `PlacedSheets` | `LinkID` | `LinkIDWorkOrder` | varies |
| `WorkOrderBatches` | `Edgebanding` | `LinkID` | `LinkIDWorkOrder` | varies |
| `WorkOrderBatches` | `Hardware` | `LinkID` | `LinkIDWorkOrder` | varies |

> **LinkID pattern:** Microvellum universally uses `LinkID` as the primary key on parent tables,
> and `LinkID[ParentTableName]` as the foreign key on child tables. For example, a part's
> foreign key back to Products is `LinkIDProduct`. This pattern is consistent across all tables.

---

## Master-Detail Report Structure

A Master-Detail report uses two DataBands wired together:

```
Page
├── DataBand1 (Master)          ← Products
│   ├── [product fields]
│   └── DataBand2 (Detail)      ← Subassemblies
│       ├── MasterComponent = DataBand1
│       ├── DataRelation = Products-Subassemblies
│       └── [subassembly fields]
```

When rendered:
- DataBand1 prints one row (Product A)
  - DataBand2 prints only the subassemblies for Product A
- DataBand1 prints next row (Product B)
  - DataBand2 prints only the subassemblies for Product B

---

## Multi-Level Nesting

There is no limit to nesting depth. You can chain relations:

```
DataBand1 → Products
  DataBand2 → Subassemblies (Master=DataBand1, Relation=Products-Subassemblies)
    DataBand3 → Parts (Master=DataBand2, Relation=Subassemblies-Parts)
```

Each level must have both its Master Component and Data Relation set.

---

## Why Multiple DataBands on the Same Child Table?

In the Rapport Sommaire example, DataBand2 through DataBand8 all read from `ProductsPrompts`.
This is because `ProductsPrompts` stores prompts as **name-value pairs** — one row per prompt.
To extract a specific prompt (e.g. "Left_Finished_End"), you iterate all prompt rows via
a BeforePrintEvent script:

```vb
If ProductsPrompts.Prompts.Name = "Left_Finished_End" Then
    strLeftFEVar = ProductsPrompts.Prompts.Value
End If
```

Each DataBand iterates the full set of prompts to capture the value it needs.
Multiple bands are needed when you need to capture and display multiple specific prompts
separately — each band "scans" for its target prompt name and stores the value in a variable.

> This is a workaround for the EAV (Entity-Attribute-Value) storage pattern that
> Microvellum uses for product prompts. Rather than having one column per prompt,
> prompts are stored as rows with Name and Value columns.

---

## The Relation in the XML (SDF Format)

When exported, a relation in the Dictionary XML looks like this:

```xml
<Relations isList="true" count="1">
  <Products isRef="0">   <!-- Parent table -->
    <ChildColumns isList="true" count="1">
      <value>LinkIDProduct</value>   <!-- Foreign key in child -->
    </ChildColumns>
    <ChildSource isRef="9" />        <!-- Reference to child DataTableSource -->
    <Dictionary isRef="1" />
    <Key>5762cef9778f4fca987cdb8f35d05b57</Key>
    <Name>Products</Name>
    <NameInSource>Products-ProductsPrompts</NameInSource>
    <ParentColumns isList="true" count="1">
      <value>LinkID</value>          <!-- Primary key in parent -->
    </ParentColumns>
    <ParentSource isRef="10" />      <!-- Reference to parent DataTableSource -->
  </Products>
</Relations>
```

Key elements:
- `NameInSource` — the relation name as used in `DataRelationName` on the band
- `ParentColumns` → the parent primary key field
- `ChildColumns` → the child foreign key field
- `ParentSource` / `ChildSource` → Ref pointers to the DataTableSource definitions

On the DataBand, the relation is applied like this:
```xml
<DataBand2 Ref="..." type="DataBand" isKey="true">
  <DataRelationName>Products-ProductsPrompts</DataRelationName>
  <DataSourceName>ProductsPrompts</DataSourceName>
  <MasterComponent isRef="[DataBand1_Ref]" />
  ...
</DataBand2>
```

---

## Troubleshooting Relationship Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| Child data repeats for every parent row | Relation not set (only Master Component set) | Set DataRelationName on the child band |
| Two separate full lists print | Master Component not set | Set MasterComponent on the child band to point to parent band |
| Child band shows no data | Wrong key fields in relation | Verify Parent/Child key field names match actual column names |
| Relation not available in dropdown | Relation not created in Dictionary yet | Go to Dictionary → New Item → New Relation |
| Data from wrong parent rows | Multiple relations exist, wrong one selected | Check Active Relation setting |
