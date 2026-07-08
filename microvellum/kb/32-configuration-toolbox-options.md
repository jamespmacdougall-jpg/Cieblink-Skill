# Configuration / Toolbox Options — Complete Reference

Source: Microvellum Knowledge Base — Configuration Editor (Options) Interface
https://community.microvellum.com/portal/en/kb/articles/options

---

## How to Access

**Toolbox Setup → Options** (or command `MVOPTIONS`)

The Configuration Editor is the central settings hub for Microvellum Toolbox. It contains tabs covering every major area of system configuration.

---

## Configuration Editor Tabs

### General Tab

**Numeric Units and Display:**
- **Accuracy** — decimal/fraction precision displayed in spreadsheet and reports. For imperial: set fraction precision. For metric: number of decimal places.
- **Fractions/Decimals Radio Button** — controls how numeric values display in spreadsheet, prompts, and reports
- **Convert to Metric** — when using imperial config, converts reports to metric on work order processing. For G-code metric conversion, use the tool file setting.

**Item Number Setup:**
- **Sequence** — whole number increment (1.00, 2.00…) vs decimal (1.01, 1.02…)
- **Increment By** — increments across entire project OR resets for each new room

**Edgebanding for Part Labels:**
Controls how edgebanding appears in part pictures on reports and labels — thick line or X on the line.

**Metafile Part Origin:**
Controls how the part origin is represented in part pictures on reports and labels.

**Project Viewer:**
- **Default Name of Project Locations** — default name used in the interface
- **Project Viewer Type** — Simple View (list of names) vs Tree View (categorized structure)

**Preferences:**
Select the preference profile (custom tool strip) for the program.

**Project Material Sync Type:**
- **Sync Current Project** — syncs project materials with template only when project is opened
- **Sync All Projects with Template Materials** — immediately syncs all projects whenever a material is modified in the template

**Edit Buttons:**
- **Edit Hidden Message Boxes** — restore previously hidden message boxes
- **Edit Labels** — select the current group of labels for parts, auto nesting, and products

**Plugins:**
- **Allow Custom Plugins** — enables integration of custom plugins into Toolbox

**Project Schedule:**
- **Use Manual Completion** — check to manually mark project activities complete; uncheck to use scheduled completion from Project Properties

**Report Categories:**
- **Show All Report Categories** — shows all report categories (for direct report modification without Production); unchecked = only manufacturing reports, product labels, placed part labels

**Part Properties:**
- **Load All Subassemblies** — if enabled, loads ALL subassemblies regardless of quantity; if disabled, loads only subassemblies with qty > 0

---

### Data Access Tab

Configures the database type and connection settings.

**Database Types:**

| Type | Description | Best For |
|---|---|---|
| **SQL CE** (default) | SQL Compact Edition — `.sdf` file stored locally. Single connection only. | Single-user setups |
| **SQL Local (LocalDB)** | Minimal SQL Server Engine files. Supports single or multi-user. 10GB limit. Part of transition to Unified Work Order Database. | Small multi-user setups |
| **SQL Server** | Full SQL Server via network. Supports multiple simultaneous users. | Multi-user / networked shops |
| **SQL Relay** | For Microvellum Production Time Clock app only — not for Toolbox use | Time tracking only |

**SQL CE:**
Default database type. Limited to one connection at a time — cannot be shared across multiple computers.

**SQL Local:**
- **Transfer SqlCe to Sql Local** button — converts factory or work order SQL CE database to SQL Local

**SQL Server:**
- Authentication: **Windows** (uses Windows user credentials) or **SQL Server** (username/password)
- **Data Source** — SQL Server instance name
- **Data Catalog** — database name
- **Test Factory Connection** / **Test Work Order Connection** / **Test Geometry Connection** — verify connections
- **Transfer SQLCE to SQL Server** — migrates data; overwrites existing SQL Server data — use with caution

---

### Processing Tab

**Estimating and Purchasing Optimizer:**
Sets optimizer type for material estimation in Cost-Based Estimating and Purchasing:
- Nesting
- Sawing

**WMF Face Frame Image Size:**
Default size (px) for Windows Metafile Face Frame images.

**Scrap Management:**
During optimization, creates 'scrap material' from would-be waste for future nesting use.
- **Enable Automatic Scrap Management** checkbox — set in the processing station settings
- **Manage Inventory** — view/edit/remove/add scrap inventory items
- **Manage Storage Location** — create/remove storage bins for scrap pieces
- **Create Numeric Scrap Handling Code** — order/method code for scrap management
- **Remove Material Trim from Scrap** — affects scrap dimensions in reports/labels (default: on)

**Processing Center Part Loading:**
How parts load into processing station when opening a work order:
- Manually Load Parts
- Auto Load All Parts
- Auto Load Parts With Machining
- Auto Load Parts Without Machining
- Auto Load Parts By Material

**Processing Center Grid Options:**
- Show Part X Data Columns
- Show Buy Out Materials
- Show Hardware Materials
- Show Tooling Errors (disable to suppress tooling error pop-ups)

**Processing Center Material Processor:**
Supports Biesse Winstore system plug-in — configure SQL and Saw settings, Max Process Time/Winstore Entry.

---

### Processing Stations Tab

Create, edit, export, and import processing stations (machining instructions).

- Single left-click selects a row; double left-click opens the station editor
- Multi-select with Ctrl+click or Shift+click
- Search bar at bottom of tab for quick navigation
- Export/Import buttons for sharing processing station configurations between setups

See Production section for detailed Processing Station settings.

---

### Utilities Tab

**Data folder path** — location of Microvellum data (controls job files, work orders, factory database for SQL CE)

**Library Designer database path** — location of Library Designer database and which factory database it populates on commit

**Transfer Tables** (SQL Server only) — transfers all data between SQL CE and SQL Server (or vice versa). Overwrites destination data — use with caution.

**Database Management Utilities** — launches the full Database Management interface for library export/import

**Database Explorer** — imports and exports individual library files (products, subassemblies, images). More limited than Database Management — handles only library data, not full database operations.

---

### AutoCAD Tab

- **Use Annotative Scaling** checkbox — turns annotative scaling on/off for drawings (see Design & Drafting section for full details)
- Drawing path settings
- Layer settings for products and 2D drawings

---

### Machining Tab

Variables related to production and machining — tools, screws, cams, dados, dowels. Typically set once during initial setup. Create multiple configurations if serving clients with different machining requirements.

---

### CAD Tab

Settings for the CAD environment — drawing behavior, display options.

---

### Solid Analyzation Tab

Settings for the Solid Model Analyzer tool — converts CAD solids into Microvellum products.

---

## Walls Setup

**Access:** Toolbox Setup → Walls Setup (or `MVWALLSSETUP` command)

Sets defaults for wall drawing. Changeable per project or room.

| Setting | Description |
|---|---|
| Default Wall Thickness | Fixed wall thickness when drawing |
| Default Wall Height | Wall height when drawing |
| Wall View Oversize Dimension | Oversized viewport value for AutoCAD Sheet Sets (enter > 0 to activate) |
| Add "VERIFY" to Dimensions | Adds VERIFY text to wall dimensions |
| Dimension Elevation Length | Adds dimension to wall length in elevation; Distance from Wall = vertical placement above wall |
| Dimension Elevation Height | Adds dimension to wall height in elevation; Distance from Wall = horizontal placement beside wall |
| Label Elevation | Inserts elevation reference token (block) below 2D elevated wall; specify block drawing name; Scale from Current Scale for non-annotative templates |

---

## Database Explorer

**Access:** Toolbox Setup → Options → Utilities → Database Explorer (or `MVDATABASEEXPLORER` command)

Manages individual library files — extract to folder or add from folder to database.

**Scope:** Library data only:
- Product cut files (`.CUTX`)
- Subassembly cut files
- Product static images
- Prompt images
- Room component images
- Machine token images
- AutoCAD images for library components

> More limited than Database Management Utilities — for full library export/import use Database Management instead.

---

## Database Management Utilities

**Access:** Toolbox Setup → Options → Utilities → Database Management (or `MVDATABASEUTILITIES` command)

Full database management for:
- Library export/import (products, materials, spec groups, reports, processing stations)
- Database backup
- Transfer between SQL CE and SQL Server

See Engineering → Library Management section for detailed export/import procedures.

---

## Configuration Manager

The Microvellum Configuration Manager allows managing multiple Microvellum configurations on one machine. Useful for:
- Sandbox environments (testing without affecting production)
- Multiple client setups with different libraries
- Switching between configurations

> The KB article for this topic was not publicly accessible — consult Microvellum support for detailed steps.

---

## Source
https://community.microvellum.com/portal/en/kb/articles/options
