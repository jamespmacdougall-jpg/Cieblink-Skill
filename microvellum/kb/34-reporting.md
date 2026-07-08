# Reporting — Complete Reference

Source: Microvellum Knowledge Base — Reporting section
https://community.microvellum.com/portal/en/kb/production/reports-labels

> **Note:** The Report Designer itself (Stimulsoft-based) is extensively documented in
> the `references/` folder (files 01–29). This file covers the Toolbox-level reporting
> infrastructure: Report Groups, Design Reports setup, labels, and migration notes.

---

## Accessing Report Designer from Toolbox

**Toolbox Setup → Design Reports → Design [Report Type] Report**

- **New Report** — start from scratch
- **New Report from Existing** — clone an existing report as a starting point
- **Designer** — open the Stimulsoft Report Designer canvas for the selected report

> The Report Designer module must be purchased/licensed separately from Toolbox.
> Contact your Account Manager if you don't have access.

---

## Report Groups

### What They Are
Report Groups allow batch printing of multiple reports automatically — either manually on demand, immediately after work order creation, or automatically after batch processing.

**Access:** Toolbox Setup → Design Reports → Setup Report Groups

**Why use them:** Instead of manually clicking through 15+ reports every time you process a work order, configure a group once and let the program render and output them automatically. Time savings multiply with every work order.

**Scope:** Report Groups exist at the configuration level — available to all projects and work orders within that configuration.

### Three Trigger Options (Group Options)

| Option | When Reports Are Created |
|---|---|
| **Print Reports Manually** | Only when you choose — print from Processing Center → General → Reports → Report Groups |
| **Print Reports After Work Order is Created** | Automatically as soon as the work order is created |
| **Print Reports After Processing a Work Order Batch** | Automatically after each batch is processed |

> **Rule for choosing:** If the report uses `OptimizationResults` as a data source (nesting/sawing output), it MUST be in a "After Processing a Batch" group or printed manually after processing. Reports without `OptimizationResults` can go in "After Work Order is Created" or manual groups.

**Reports that CANNOT be in a group** (have interactive selection boxes that require user input):
- Master Cut Report - Batch - Select Nest or Saw
- Nesting Optimization Summary - Select Processing
- Parts Select P2P
- Parts Select Processing
- Any report prompting the user for variable input during rendering

### Managing Report Groups

**Add** — creates a new blank group (enter a name)
**Delete** — removes selected group
**Rename** — renames selected group

### Report Group Output Location
Sets where rendered report files are saved. Only applies when individual report Output Type is set to a file format (PDF, Excel, etc.) — not "Send to Printer."

Files are also automatically copied to:
- After Work Order: `<config folder>\Work Orders\<work order>\Report Groups\<group name>`
- After Batch: `<config folder>\Work Orders\<work order>\<batch>\Report Groups\<group name>`

### Report Group Name Modifiers
Customize the filename of each rendered report using variables:
- `%WORK_ORDER_NAME%`
- `%WORK_ORDER_BATCH_NAME%`
- `%SHORT_DATE%` / `%LONG_DATE%`
- `%TIME%`, `%DAY%`, `%MONTH%`, `%YEAR%`
- `%HOUR_12%` / `%HOUR_24%`, `%MINUTE%`, `%SECOND%`, `%AM_OR_PM%`

**Create Subdirectory option** — automatically creates a named folder at the output location for each batch. Keep total path under 260 characters and directory name under 248 characters.

### Individual Report Properties (within a group)

| Property | Description |
|---|---|
| **Report Name** | Click ellipsis → search/select report. Search without spaces for best results. |
| **Destination** | File path for this specific report (supplements group-level Output Location — copies go to both) |
| **Output Type** | File format: Send to Printer, PDF, Word, Excel, CSV, JPEG, BMP, EMF, PNG, TIFF, HTML |
| **Processing Station** | Link report printing to a specific processing station — report only prints when that station was used |

**Apply Changes** — saves report property values (large green checkmark button)
**Remove Report** — removes report from the group (large red X button)

### Activating Report Groups
- **At work order creation:** check "Print Work Order Report Groups" in the Work Order Creation interface
- **At batch processing:** check "Process Report Groups" in the Processing Center

### Example Group Configurations
| Group Name | Reports to Include | Trigger |
|---|---|---|
| Estimating | Estimating, Buyout, Material Purchasing | After Work Order Created |
| Shop Packets | Edgeband, Hardware, Master Cut, Product Detail, Subassembly List | After Work Order Created |
| Nesting Output | Nesting Optimization, Nesting Optimization Summary | After Processing Batch |
| Sawing Output | Sawing Optimization, Sawing Summary | After Processing Batch |

---

## Labels

### Setting Up Labels
Processing Center → Labels menu → expand label lists → select default label for each category.

**Label categories:**
- Product Labels
- Part Labels (Microvellum Nest/Saw labels or Ardis Sawing Labels)
- Auto Nest Labels (for machines that print and apply at machine)

### Printing Labels
- **Product Labels** — print directly or preview first
- **Part Labels** — select label type and print
- **Auto Nest Labels** — for automated in-line label printing at CNC

### Multiple Label Configurations
Multiple label designs can be set up for different purposes. Switch between them using the Labels menu in the Processing Center.

---

## Streamlined Label & Report Data — Migration Note (Build 21.1.0604+)

**Important for anyone updating from an older build or working with existing labels/reports.**

As of build 21.1.0604.641, part image rotation, filenames, barcodes, edge boring (Hbore), and edgebanding location data are accessed directly from the `OptimizationResults` table. Part transformation functions are no longer needed.

### Updated Field References

| New Formula (use this) | Old Reference (replace this) |
|---|---|
| `OptimizationResults.WMFStream` | *(was via Parts table)* |
| `OptimizationResults.WMFStreamFace6` | *(was via Parts table)* |
| `OptimizationResults.Face5FileName` | `MVFace5FileName` |
| `OptimizationResults.Face6FileName` | `MVFace6FileName` |
| `OptimizationResults.Face5Barcode` | `MVFace5Barcode` |
| `OptimizationResults.Face6Barcode` | `MVFace6Barcode` |
| `OptimizationResults.EBLeftRotated` | `MVEdgeBandLeftRotated` |
| `OptimizationResults.EBRightRotated` | `MVEdgeBandRightRotated` |
| `OptimizationResults.EBBottomRotated` | `MVEdgeBandBottomRotated` |
| `OptimizationResults.EBTopRotated` | `MVEdgeBandTopRotated` |
| `OptimizationResults.EdgeBoreLeftRotated` | `MVHBoreLeftRotated` |
| `OptimizationResults.EdgeBoreRightRotated` | `MVHBoreRightRotated` |
| `OptimizationResults.EdgeBoreBottomRotated` | `MVHBoreBottomRotated` |
| `OptimizationResults.EdgeBoreTopRotated` | `MVHBoreTopRotated` |

### Migration Steps
1. Save a backup copy of your report/label before making any changes
2. Update all field references in formulas to the new `OptimizationResults.*` fields
3. Remove all rotation conditions on images (no longer needed)
4. For Face6 images/filenames only — update the DataBand BeforePrint event:

```vb
IF OptimizationResults.Face6Barcode <> "" THEN
    Image2.Enabled = True
ELSE
    Image2.Enabled = False
END IF
```

> If you prefer not to update manually, download the updated `MicrovellumFactory.sdf` from the KB article and import using Database Management.

---

## Common Reports Reference

| Report | Data Source | Group Type |
|---|---|---|
| Work Order Summary | Work Order (no optimization) | After WO Created |
| Master Cut Report | Parts (no optimization) | After WO Created or Manual |
| Product Detail | Products | After WO Created |
| Edgeband Report | Edgebanding | After WO Created |
| Hardware Report | Hardware | After WO Created |
| Sheet/Solid Stock Report | Materials | After WO Created |
| Subassembly Parts | Subassemblies | After WO Created |
| Nesting Optimization Report | OptimizationResults | After Batch Processing |
| Sawing Optimization Report | OptimizationResults | After Batch Processing |
| Placed Part Labels | OptimizationResults | After Batch Processing |
| Parts Select P2P | Parts + Station | Manual only (has selection prompt) |

---

## Importing Reports

To import updated or shared report files into your library:
**Toolbox Setup → Database Management → Import → select `.sdf` file containing reports**

See `library/library-export.md` for full Database Management import procedures.

---

## Source
https://community.microvellum.com/portal/en/kb/production/reports-labels
