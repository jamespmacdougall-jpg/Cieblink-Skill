# Production — Complete Reference

Source: Microvellum Knowledge Base — Production section
https://community.microvellum.com/portal/en/kb/production

---

## Work Orders

### What They Are
Work orders send product information to the shop for manufacturing and assembly. They collect selected products, process them through the assigned processing stations, and generate G-code, optimization layouts, reports, and labels.

### Three Ways to Create a Work Order

| Method | Access | Info Available |
|---|---|---|
| **From tree view** | Create New Work Order icon in tool strip | Item number, description, quantity |
| **From drawing** | Create New Work Order from Drawing icon | Item number, description, quantity |
| **From Product List** *(preferred)* | Open Product List → create from list | Item number, description, qty, width, height, depth, comments, spec group |

> **Preferred method: Product List** — shows the most complete product information for verification before processing.

### Work Order Creation Interface

After clicking New Work Order, the Work Order Creation interface appears:

| Setting | Description |
|---|---|
| **Configure Name** | Change work order name or build a field-driven name |
| **Select Recent Name** | Dropdown of previously used names |
| **Properties** | Access/modify work order properties (name, number, comments) |
| **Products by Work Order** | Filter tree to show only products from a selected work order |
| **Parts Group** | Assign parts to groups — separate work orders created per group on processing (e.g. fronts group, drawer group, carcass group) |
| **Default Status** | Set work order status |
| **Print Work Order Report Groups** | Enable report group generation |
| **Process Flatshot Tokens** | Enable built-in flatshot tokens for dynamic product images in reports |
| **Auto Assign Station Rules** | Automatically apply processing station assignment rules |
| **Auto Assign Map Parts** | Automatically assign parts to stations configured with map parts function |
| **Create DXF Files** | Generate individual DXF files per part |
| **Create WMF Images for All Parts** | Generate image files for all parts (used in reports and labels) |
| **Calculate Multipliers** | Calculate efficiency multipliers for time/cost estimation |
| **Project Tree** | Select products to process — selecting a parent selects all children |
| **Hide Previously Processed Products** | Filter out already-processed products |

### Work Order Naming
Work orders can use a standardized naming convention with field variables. Without setup, the default name is a date/time stamp. Configure via Work Order Properties.

### Modifying a Work Order
As of build 20.1.608.641: Processing Center → General → Modify Work Order. Allows changes to work orders after creation without reprocessing from scratch.

### Changing a Work Order Name
Access through work order properties in the Processing Center.

---

## Processing Center

### Overview
The Processing Center is where manufacturing data is created and managed. Accessed after processing a work order, or via `MVEDITEXISTINGWORKORDER`.

### Interface

**Menu Bar:**

| Menu | Contents |
|---|---|
| **General** | Load parts list, print reports, view single part G-code, event log, browse to work order directory, switch work order |
| **Labels** | Set default labels, print product and part labels |
| **Nest Options** | Open nest drawings, view nesting G-code, make new G-code, plot nest drawings |
| **Scrap Options** | Manage scrap inventory and storage locations (requires Scrap Management module) |

**Parts List (main panel):**
Shows sheet stock and solid stock parts. Hardware and buyout items displayable via Toolbox Options.
- Click column headers to sort or filter
- Drag column headers to group
- Right-click to print/export grid or modify display

**Processing Stations (bottom-left):**
Contains all configured processing stations linked to shop machines.

**Default processing stations (out of the box):**
1. **Default Nest** — generic CNC router; parts placed on sheets
2. **Default P2P** — generic point-to-point; single-part G-code files
3. **Default Saw** — generic beam saw; parts placed on sheets
4. **Default Solid Wood Door** — generic cutoff saw

### Processing Assignment Buttons

| Button | Function |
|---|---|
| Select All Parts | Selects all parts in parts list |
| Assign Processing Stations to Selected Parts | Assigns selected station(s) to selected parts |
| Assign Processing Station Rules to Selected Parts | Assigns stations based on configured auto-assign rules |
| Clear Assignments from Selected Parts | Removes station assignments from selected parts |
| **Process** | Creates machining code (and drawings) for all assigned parts |

> When a processing station is assigned to a part, an "X" appears in that station's column.

### Batches
Batch Options allow releasing parts to manufacturing in defined groupings. When using multiple batches: clear processing station assignments before reassigning for the next batch.

---

## Processing Stations

### What They Are
Processing stations define how parts are machined — they contain a tool file and settings linked to specific machines in the shop. Multiple stations for the same machine are common (for different materials or part types).

### Access
- Toolbox Setup → Options → Processing Stations tab
- Or through the Processing Center

### Key Settings (per station)

**Settings tab:**
- Station name
- Tool file assignment (Edit or Change)
- Output file paths
- Barcode formats (if applicable)

**Auto Assign Rules:**
Rules that automatically assign parts to this station based on criteria (material type, part size, etc.). Set up in the Processing Stations interface.

**Part Mapping:**
Maps specific parts from the product library to automatically go to this station. Set up via Part Properties and the "Associate Parts to Processing Stations" function.

### Assigning a Tool File to a Station
1. Toolbox Setup → Options → Processing Stations tab
2. Double-click the processing station
3. Settings tab → Tool File section → **Edit** (edit current) or **Change** (assign different file)

### Exporting / Importing Processing Stations
Available from the Processing Stations tab — useful for sharing configurations between machines or setups.

---

## Tool Files

### What They Are
Tool files define the tools available on a machine and how they behave. They are assigned to processing stations.

### Access
- Toolbox Setup → Options → Tool Files (full access)
- Through the Processing Center (limited access)

### Interface Tabs (IPP tool files)

| Tab | Contents |
|---|---|
| **Tools** | All tool types: vertical drills, horizontal drills, routers, saws |
| **Settings** | Machine options, file paths, barcode formats |
| **Fields** | Machining fields for multi-bed or dual-face machines |
| **Custom Settings** | Additional custom parameters |
| **IPP Settings** | Integrated Post Processor variables — **consult Microvellum tech before changing** |

### Tool Types

**All tool types share these fields:**
- **Common Tool Name** — internal name used in software for token assignments
- **Actual Tool Name** — tool name/number at the machine

**Routing tools additionally have:**
- Checkboxes for default machining operations
- Profile settings for specialty shapes (ogee, etc.)

### Multi-Pass Tools
Used for cutting thick materials or lumber in multiple passes. Must be listed with a common tool name. Configure number of passes and routing priorities in the tool file.

### Specialty Tools (Tools with Profiles)
Routing tools with a profile shape. Parts draw with the profile applied. Set up in the tool list with profile definition.

### Setting as Primary Tool File
In the Tool Files tab: select a tool file → **Set as Primary** button.

---

## Optimization

### Two Types

**Nesting Optimization:**
Parts are arranged on full sheets of material by a CNC nesting algorithm. Goal: maximize sheet utilization and minimize waste. The nesting processing station generates G-code for a CNC router.

**Sawing Optimization:**
Parts are cut from sheets using a beam saw. The sawing algorithm arranges cuts to minimize waste. Generates cut files for panel saws.

### Scrap Management
- Enabled per processing station
- Captures would-be waste as reusable scrap inventory
- Minimum scrap length/width and area configured per station
- Scrap inventory managed via Processing tab in Options or Scrap Options menu in Processing Center

### DXF Template Configuration
A DXF template file is used for DXF files created during work order processing. It includes dimension styles and a viewport. When DXFs are created, dimension styles and viewport are pulled from this template. Configure the template path in the processing station settings.

---

## Printing Reports and Labels

### Printing Reports
Processing Center → General menu → Reports → print individual reports or report groups.

**Report Groups:** Set up via Toolbox Setup → Design Reports → Setup Report Groups. Allows batch printing multiple reports at once.

**Common reports:**

| Report | Contents |
|---|---|
| Work Order Summary | Summary of products and material totals — useful as a material takeoff for ordering |
| Nesting Optimization Report | Nest pattern image + parts list per sheet |
| Sawing Optimization Report | Saw pattern image + parts list per sheet |
| Parts Select P2P Report | Detailed parts by processing station — includes banding, size, G-code, material |
| Product Detail - Sort Numeric Item #s | Product image + details per product |
| Metafile Product Picture Report - Dynamic Images | Dynamic product images (plan/elevation/section/isometric/exploded) + parts list |
| Sheet/Solid Stock/Edgeband/Buyout/Hardware Report | Material summary (sheet stock totaled by sq ft and sheet qty) |

### Printing Labels
Processing Center → Labels menu.

1. Set default labels first (expand label lists → choose label)
2. **Product Labels** — print directly or preview first
3. **Part Labels** — Microvellum Nest/Saw labels or Ardis Sawing Labels
4. **Auto Nest Labels** — for machines that print and apply labels at the machine

### Batches in Reports and Labels
Batches allow releasing parts to manufacturing in controlled groupings. Configure batch assignments in the Processing Center before processing each batch.

---

## Source
https://community.microvellum.com/portal/en/kb/production
