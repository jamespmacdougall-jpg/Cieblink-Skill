# Cross Tables in Report Designer

Source: https://community.microvellum.com/portal/en/kb/articles/understanding-cross-tables-in-report-designer

---

## What is a Cross Table?

The **Cross Table** component is a pivot-table-style component that processes, groups, and
summarizes data from a Data Source and presents it as a grid.

**Use cases in Microvellum:**
- Show quantity of each Subassembly per Product across a Work Order
- Summarize material usage across multiple products
- Any "rows vs. columns" comparison of data

---

## Where to Place a Cross Table

- Directly on a **Page**
- In a **DataBand**

If the table does not fit on one page, it can be printed across multiple pages.

---

## Setting Up a Cross Table

### Step 1: Create a Relation

Before assigning a data source, create a **Relation** between two tables in the Data Dictionary.
The Relation defines the parent-child link between the two tables being compared.

**How to create a Relation:**
1. Select the **Dictionary Tab** at the bottom of the Properties window
2. Click the **New Item** icon → select **New Relation**
3. In the New Relation window:
   - Enter a **Name** (for the Source and the relation)
   - Select the **Primary Key** column from the parent table
   - Select the matching **Foreign Key** column from the child table

> **Active Relation:** Only one Relation per Data Source can be "active." The active relation
> sets priority for data binding in Data Transformation and Dashboards.

### Step 2: Assign the Data Source

Double-click the Cross Table component → **Data Source tab** → select the table that contains the Relation.

### Step 3: Build the Cross Table

After assigning the data source, three sections need to be populated:

| Section | What to drag here | Example |
|---|---|---|
| **Columns** | Columns from the parent/relation table | Product names |
| **Rows** | Columns from the child table | Subassembly names |
| **Summary** | The value calculated at each intersection | Quantity |

**How to populate:**
- From the Cross-Tab tab in the editor, **drag** the desired columns into Columns, Rows, or Summary

### Example Result

If Columns = Products, Rows = Subassemblies, Summary = Quantity:
- Each column header is a Product name
- Each row header is a Subassembly name
- Each cell shows how many of that Subassembly are in that Product
- A totals row/column can be added to show overall quantities

---

## Cross Table Items

After creating the basic structure, each item in the Cross Table (column headers, row headers,
summary cells) can be individually formatted. See:
https://community.microvellum.com/portal/en/kb/articles/working-with-cross-table-items-in-report-designer
