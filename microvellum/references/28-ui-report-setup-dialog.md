# Microvellum Report Setup Dialog — UI Reference

Source: Steps Recorder screenshots from actual Microvellum Reporting interface (v22.1.0615)

Image references correspond to files IMG_001.jpg through IMG_028.jpg from the
Steps Recorder session Recording_20260518_0952.mht.

---

## The Microvellum Reporting Viewer (IMG_001)

The entry point to report management. This is the **Microvellum Reporting** window —
NOT the Stimulsoft Report Designer itself, but Microvellum's wrapper around it.

### Bottom Toolbar Buttons (left to right)
| Button | Function |
|---|---|
| **New Report From Existing...** | Create a new report by copying an existing one as a starting template |
| **New Report...** | Create a brand new blank report — opens Report Setup dialog |
| **Open Report...** | Open an existing report |
| **Edit Data Source...** | Open the Report Setup dialog for the currently displayed report — THIS is how you edit which tables are included |
| **Designer...** | Open the full Stimulsoft Report Designer for the current report |
| **Close** | Close the viewer |

### Top Toolbar
Print, Open, Save buttons plus navigation and zoom controls.

### Page Navigation (bottom left)
Previous page / Next page arrows with "Page X of Y" display.

### Zoom Controls (bottom right)
Percentage display with zoom slider.

> **Key insight:** To get to the Report Designer, you first open a report in the Viewer,
> then click **Designer...** at the bottom. The **Edit Data Source...** button is specifically
> for managing which database tables the report uses — separate from the designer itself.

---

## Report Setup Dialog (IMG_002 through IMG_027)

Opened by clicking **Edit Data Source...** or **New Report...** in the Viewer.
This is a Microvellum-specific dialog — NOT part of Stimulsoft.

### Fields at Top

| Field | Description |
|---|---|
| **Name** | The report name as it appears in the report list |
| **Category** | Category grouping (e.g. "Manufacturing Report") — dropdown |
| **Version** | Version number (e.g. 22.1.0615) |
| **Comments** | Free text notes about the report |
| **Is Batch Report** | Checkbox — if checked, report processes multiple work orders at once |
| **Hide In Report List** | Checkbox — hides this report from the user-facing report list |

### Database Section

#### Type (radio buttons — mutually exclusive)
| Option | When to use |
|---|---|
| **Microvellum Factory** | Reports using the Factory database (products, materials, employees, projects, vendors — the master data) |
| **Microvellum Work Order** | Reports using a specific Work Order database (parts, placed sheets, optimization results, hardware for a specific job) |
| **Business Objects** | For custom business object data sources |

> **Critical:** Selecting the database Type determines which tables appear in the Tables list below.
> Factory and Work Order are completely different table sets. You MUST choose the right one
> before selecting tables. **Apply PreFilters** button becomes active once a Type is selected.

#### Apply PreFilters Button
Appears to the right of the Type radio buttons. Allows setting report-level prefilters
that limit which data is loaded before the report even runs.

---

## Tables List — Complete Table Inventory

The Tables list shows all available tables as checkboxes. Check the ones you want
available in the Report Designer's data dictionary for this report.

### Microvellum Factory Tables (IMG_006 through IMG_020 scroll positions)

Tables visible across the scrolled screenshots:
```
CommonCommandsGrids
Configurations
Contacts
Correspondence
CutPartsFiles
Departments
DoorLayers
DoorWizardFiles
EdgebandFiles
EmployeeLogin
Employees
EmployeeSecure
MaterialCheckout
MaterialCompositions
MaterialCompositionsRealMaterials
MaterialCostBreaks
MaterialRendering
Materials
MaterialStorageLocations
MaterialsVendors
MicrovellumSystem
NestingOptimizerSettings
OrderLineItems
Pallets
```

### Microvellum Work Order Tables (IMG_021 through IMG_026 scroll positions)

Tables visible in the Work Order type selection:

**Scroll position 1 (IMG_024 — middle of list, checked items visible):**
```
Parts                    ☑ (checked in example)
PartsProcessingStations
PlacedSheets
PlacedSheetsVendors
ProductReportPrompts     ☑ (checked in example)
Products                 ☑ (checked in example)
ProductsPrompts          ☑ (checked in example)
Prompts                  ☑ (checked in example)
Routes
SawCutLines
Saws
SawStacks
```

**Scroll position 2 (IMG_021 — bottom of list):**
```
ShippingTickets
SpecificationGroups
StorageGroupItems
StorageGroups
Subassemblies
TiffDrawings
TimeClockSettings
ToolFiles
UserDefinedTokens
Vendors
WorkOrderActivities
Workorders
```

**Full Work Order table list (reconstructed from all scroll positions):**
```
Activities
Batches
CNCFiles
Doors
Edgebanding
FactorySheets
FaceFrameImages
FaceFrameImagesParts
Hardware
Locations
Materials
NestScrap
OptimizationResults
Parts
PartsProcessingStations
PlacedSheets
PlacedSheetsVendors
ProductReportPrompts
Products
ProductsPrompts
Projects
Prompts
Routes
SawCutLines
Saws
SawStacks
Sheets
ShippingTickets
SpecificationGroups
StorageGroupItems
StorageGroups
Subassemblies
TiffDrawings
TimeClockSettings
ToolFiles
UserDefinedTokens
Vendors
WorkOrderActivities
WorkOrderBatches
Workorders
```

---

## How to Set Up Data Sources for a New Report — Step by Step

This is the first thing you do when creating any new report.

**Step 1** — In the Microvellum Reporting viewer, click **Edit Data Source...** (for existing report)
or **New Report...** (for new report). *(IMG_001)*

**Step 2** — The Report Setup dialog opens. *(IMG_002)*
- Enter/verify the **Name**
- Select the **Category**
- Check/uncheck **Is Batch Report** as needed

**Step 3** — Under Database → Type, select the appropriate database: *(IMG_004)*
- **Microvellum Factory** — for factory-level data
- **Microvellum Work Order** — for work order specific data (most common for production reports)

**Step 4** — The **Tables** list populates with available tables. Scroll through and check
every table your report will need. *(IMG_006 through IMG_026)*

> **Important:** Only check the tables you actually need. Checking unnecessary tables
> doesn't cause errors but bloats the data dictionary in the designer. The most common
> Work Order report tables are:
> - Products ☑
> - ProductsPrompts ☑
> - Prompts ☑
> - Parts (if showing cut parts) ☑
> - PlacedSheets (if showing sheet optimization) ☑
> - Edgebanding ☑
> - Hardware ☑
> - OptimizationResults (if showing nesting/cut layout) ☑
> - Subassemblies (if showing sub-assembly data) ☑

**Step 5** — Click **OK** to confirm. *(IMG_027 shows Cancel being clicked in this session)*

**Step 6** — Back in the viewer, click **Designer...** to open the full Stimulsoft Report Designer.

---

## Key UI Notes Observed

- The dialog is in **English** even though the OS/Steps Recorder is in French — this is the Microvellum interface language setting
- The **Apply PreFilters** button is only active when **Microvellum Work Order** or **Microvellum Factory** is selected — not for Business Objects
- Table checkboxes scroll independently — the list can be long, requiring significant scrolling to see all available tables
- The **Is Batch Report** checkbox affects how the report is called from Microvellum — batch reports process multiple work orders at once rather than one at a time
- Version number format: `YY.M.BUILD` (e.g. 22.1.0615 = year 22, month 1, build 0615)

---

## Image Catalog for This Session

| Image | Content |
|---|---|
| IMG_001 | Microvellum Reporting viewer — full view with bottom toolbar highlighted on Edit Data Source |
| IMG_002 | Report Setup dialog — initial state, Is Batch Report highlighted |
| IMG_003 | Report Setup dialog — Is Batch Report unchecked |
| IMG_004 | Report Setup dialog — Microvellum Factory radio selected, Tables empty |
| IMG_005-020 | Report Setup dialog — scrolling through Factory tables list |
| IMG_021 | Report Setup dialog — Microvellum Work Order selected, bottom of table list |
| IMG_022-026 | Report Setup dialog — scrolling through Work Order tables, ProductsPrompts visible |
| IMG_024 | Report Setup dialog — mid-list showing Parts/Products/ProductsPrompts checked |
| IMG_027 | Report Setup dialog — Cancel clicked |
| IMG_028 | Return to Windows taskbar |
