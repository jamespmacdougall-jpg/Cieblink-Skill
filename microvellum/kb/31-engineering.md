# Engineering — Complete Reference

Source: Microvellum Knowledge Base — Engineering section
https://community.microvellum.com/portal/en/kb/engineering

---

## Library Designer

### What It Is
Library Designer is a tool for making **library-wide changes** to existing products — modifying prompts, parts, subassemblies, hardware, machine tokens, and drawing tokens across many products at once. It is NOT for creating new products from scratch.

> **Always back up your factory database before using Library Designer.**

### How to Access
**Toolbox Setup → Library Designer** (or through Workbook Designer)

Ensure the Library Designer database is configured and communicating with the factory database before use. See "Setting Up Library Designer" article for first-time setup.

### Interface Overview

**Tree View (left panel):** All products, subassemblies, categories, parts, prompts, tokens, and formulas from the factory database. Can be organized by Product, Part, or Prompt view.

**Database Path (above tree):** Updates as you navigate. Click any segment to return to that location.

**Record Details (center panel):** Data for the selected item. Edit directly in the fields. Click the expand button on any cell to open a full text editor for long formulas.

> Library Designer shows **RAW data only** — formulas are shown as formulas, not evaluated values. This differs from Edit Design Data and Workbook Designer.

**"Using This Item" panels (bottom):** Lists all Parts, Products, and Subassemblies that use the selected item. Any change made will apply to all listed items — they all share the same database record.

To unlink an item: select it in the list → click once more to toggle the checkbox → click Apply.

### Commit / Revert Workflow

Changes are NOT written instantly — they accumulate in an Edited Items list.

- **View All Changes** — review pending changes (User Name, Property Name, Previous Value, New Value)
- **Revert My Change** — view list with option to revert selected items
- **Commit Changes** — apply all pending changes to the database

> Best practice: don't let large numbers of edits accumulate. Periodically review and commit or revert.

### Library Designer Tools Tab

Six categories: Parts, Prompts, Subassemblies, Hardware, Machine Tokens, Drawing Tokens.

Each has controls to: Add new entity, Delete entity, Move up/down in tree, Copy, Paste.

### Find and Replace

Access: **Search button** in the General tab of Library Designer.

**Search-In checkboxes:** Products, Subassemblies, Parts, Hardware, Prompts, Machine Tokens, Drawing Tokens, Subassembly Entries. All checked by default; uncheck to narrow scope.

**Match options:** Any Part / Whole Word / Entire Cell. Optional: Match Case.

**Workflow:**
1. Enter search text → click Search
2. Results appear in tree view — expand with + to see individual matches
3. Data display window shows full formula/value for selected result
4. "Using This Item" panels show all parents of the selected item

**Replace options:**
- **Replace** — replace in currently selected record only
- **Replace Checked Items** — replace in all checked results
- **Replace All** — replace in all found results
- **Undo Last** — revert the previous replace action

> Tip: use Notepad to store long formulas for copy-paste into search/replace fields.

**Common uses:**
- Replace a global variable reference across all products
- Find orphaned references to deleted variables
- Check which products reference a specific variable
- Bulk-update formulas after library restructuring

---

## Edit Design Data

### Accessing Edit Design Data
Multiple access paths:
- Draw Products window → right-click product → More → Edit Design Data
- Modify tab → Edit Design Data
- `MVEDITDESIGNDATA` command
- Through Workbook Designer toolbar

### Interface
Spreadsheet editor similar to Microsoft Excel. Tools at top, defined names dropdown for navigation.

### The Four Tabs

#### 1. Cut Parts Tab
Each row = one cut part. Columns include:
- Part name
- Quantity (formula — return `0` to suppress the part from cutlist)
- Width / Height / Thickness (formulas)
- Material (linked to M! library or string)
- Edge banding tokens
- Comments (typically `Commentaire_*` variables)
- Machining tokens (PLINE/drill operations for CNC)

#### 2. Hardware Parts Tab
Each row = one piece of hardware. Columns:
- Part name (looked up in H! HWRX library)
- Quantity (formula — often conditional)
- Comments

> If Hardware Parts tab is empty, hardware may be in a subassembly.

#### 3. Subassemblies Tab
Each row = an instance of a nested product. Columns:
- Subassembly name (can be a formula — "Rien " makes it a no-op)
- Quantity / condition
- Width / Height / Depth (formulas referencing parent dimensions)
- Origin offsets and orientation
- Type assignments

#### 4. Prompts Tab
The heart of the product. Each row = one prompt (variable). Columns in order:

| # | Column | Description |
|---|---|---|
| 1 | Defined Name | Variable name (snake_case) |
| 2 | Value | Default value or formula — what the user sees |
| 3 | Control Type | UI control type (see below) |
| 4 | Help Text | Hover tooltip |
| 5 | Validation Code | `min\|max` or `min\|max\|divisor` |
| 6 | Combo Box Value / Control Type Data | Dropdown options or `RANGETOSTRING(...)` |
| 7 | Number/Dimension | `N` = numeric, blank = dimension |
| 8 | Color | 1=Red 2=Yellow 3=Green 4=Cyan 5=Blue 6=Magenta 7=White 8/blank=Black 9=Gray |
| 9 | Mirrored Value | Value when product is mirrored |
| 10 | Picture | Thumbnail image path |
| 11 | Hide Prompt | `1`=hide, `0`/blank=show (can be formula) |
| 12 | Hide on Reports | `1`=hide from reports/database |
| 13 | Tab Index | Which tab the prompt appears on |
| 14 | Use Last Value | Group code for value retention |
| 15 | Calculator Index | Custom calculator assignment |

**Independent columns** (fill consecutively from row 1 — blank row stops reading):
- Tab List, Warning Message, Calculator List

**Hidden prompts** begin after the first blank row in the Defined Name column.

### Formula Editor
Select a cell → press **F2** to open Formula Editor.
- Large Text checkbox for better readability
- Find and Replace tool built in
- Name manager for defined names

### Library Data Codes (`ProductCode`)
The `ProductCode` prompt tells Microvellum the type of cabinet/product. Four custom functions return:
- Library Type
- Library Sub Type
- Category
- Sub-Category

---

## Special System Prompts

These are prompts that Microvellum specifically looks for to trigger behaviors. **Do not rename or move them.**

### Critical Database Prompts (rows B1, B2, B3)
Must remain in their exact position in the Prompts worksheet:
1. `Width`
2. `Height`
3. `Depth`

### Drawing Prompts

| Prompt | Function |
|---|---|
| `ELVNODIM` | `1` = suppress dimension in 2D elevation |
| `ELVNOOUTLINE` | `1` = suppress outline in 2D elevation |
| `ELVPRODUCTDESCRIPTION` | Text to display in 2D elevation (catalog number, description) |
| `ELVWHD` | Display Width/Height/Depth in elevation view |
| `FloorPlanCoordinates` | 2D floor plan display (legacy — modern libraries use 2D Plan View tokens) |

### Item Number Control Prompts

| Prompt | Function |
|---|---|
| `ItemNumberX2DElv` | X position of item number in 2D elevation |
| `ItemNumberZ2DElv` | Z position of item number in 2D elevation |
| `ItemNumberX3D` | X position of item number in 3D |
| `ItemNumberY3D` | Y position of item number in 3D |
| `ItemNumberZ3D` | Z position of item number in 3D |

### Subassembly Prompts (populated from parent)

| Prompt | Function |
|---|---|
| `Subassembly_X_Origin` | X origin inherited from parent |
| `Subassembly_Y_Origin` | Y origin inherited from parent |
| `Subassembly_Z_Origin` | Z origin inherited from parent |
| `Subassembly_Z_Rotation` | Z rotation inherited from parent |
| `PerfectGrainIndex` | Grain matching index |
| `Subassembly_Comment` | Comment string (only one that accepts String values) |

### Product Property Prompts

| Prompt | Function |
|---|---|
| `ProductName` | User-changeable product name — updates product list |
| `ProductDescription` | Same as ProductName but MV won't overwrite formulas |
| `ProductMaterialfileName` | Populated with Specification Group Name |
| `ITEMNUMBER` | Item number control |
| `ProductComments` | Product comments |
| `ProductQuantity` | Quantity |
| `ProductAngle` | Rotation angle |
| `Is_Buyout` | `1` = parts draw but excluded from work order / not manufactured |
| `UseAsSubassembly` | `0` = exclude from subassembly report |
| `WallOffset` | Distance to offset product from wall (for scribe, furring) |
| `HeightAboveFloor` | Position product at set distance from floor |
| `LibraryName` | Used with "Rebuild Products from Library" command |

---

## Tokens

### Machine Tokens
Software features that add 3D representations of machining operations to parts. Types include: cutouts, camlocks, dados, routes, drills, and more. Each token has unique parameters providing CNC instructions.

### Hardware Machine Tokens
Tokens directly linked to hardware items. Each has parameters that instruct parts how to be machined for that hardware. Customizable in User settings.

### Drawing Tokens
Do NOT perform machining or affect G-code. Provide extra detail for drafting and detailing purposes only. Most products include drawing tokens by default.

### Key Token Types

**Microvellum Flatshot Token** — generates flat 2D views from 3D products. As of build 15.6, significantly faster and can include hardware in the flatshot output.

**3D Draw Token / 2D Elevation Token** — two drawing token columns that serve different functions depending on the token used.

**XPARTDATA (Extended Part Data Token)** — adds custom part data to reports. Useful when standard database fields are insufficient.

**Edgebanding Token** — expands edge length calculation capabilities beyond standard part edges.

**Virtual Boring Machine Token** — adds virtual routing/machining to a product via the Virtual Routing Instructions columns in the Prompts tab.

**PLINEFROMHOLES** — creates a polyline route from hole machining operations across connected parts.

---

## Workbook Designer

### The Different Workbooks

| Letter | Workbook | Contents |
|---|---|---|
| F | Factory | Setup variables — factory-level configuration |
| L | Local | Prompts & products — the product's own data |
| G | Global | Global variables — library/project-wide settings |
| M | Material Pointer | Material pointer variables |
| E | Edgeband Pointer | Edgeband pointer variables |
| H | Hardware | Hardware variables |
| D | Door Wizard | Door wizard variables |
| W | Project Wizard | Project wizard variables |
| S | Subassemblies | Subassembly prompts |
| N | Nested Subassemblies | Nested subassembly prompts |

> If fewer than 10 workbooks are visible, data for products/subassemblies hasn't been loaded into memory yet.

### How to Access
- Most common: through Edit Design Data → Workbook Designer icon in toolbar
- Through Library or Project Specification Groups interfaces
- Through Database Explorer (Toolbox Setup → Options → Utilities → Database Explorer)
- As standalone application (executable in Program Files/Microvellum/Toolbox)

### Key Tools

**Name Manager** — quick access to defined names; shows where each name lives in the workbook; detects overlapping names (two defined names for the same row). Best practice: one defined name per row.

**Workbook Explorer** — add worksheets to a workbook. **Do NOT delete the first five worksheets** — they are designated Microvellum worksheets.

**Range Explorer** — highlight cells with color, change font/alignment for better visual organization.

### Copying Variables Between Libraries
To copy Global Variables from an old library to a new one:
1. Copy desired variables from old library
2. Paste to the **bottom** of the worksheet in new library
3. Highlight the name + value cells → Insert → Defined Name → From Selection → Left Column
4. Check for overlapping names in Name Manager after adding

> Pasted variables are visible but undefined until you insert them as defined names.

### Transferring Globals to a New Library
The G! Workbook (Global Workbook) contains all standard and custom global variable data. Accessible through the Workbook Designer interface. See "Transferring Global Variables to a New Library" article for step-by-step.

---

## Specification Groups

### What They Are
Specification Groups bundle together all the configuration files for a project or library: Global Variables, Project Wizard, Material Files, Door Wizard, and more.

**Two levels:**
- **Library Specification Groups** — apply to the whole library (all projects)
- **Project Specification Groups** — apply to one specific project (override library settings)

### Accessing
**Toolbox Setup → Project Specification Groups** or **Library Specification Groups**

### Global Variables

**Access:** Toolbox Setup → Project Specification Groups → select Spec Group → Open Global File

**Tabs in the Global File:**

| Tab | Contents |
|---|---|
| General Settings | Settings that change project to project (perfect graining, 2D drawing visibility, user preferences, wizard options) |
| Library Construction | How cabinets and products are constructed — set once during initial library setup |
| Machining | Tools, screws, cams, dados, dowels — rarely changed after setup |
| Hardware | Hinge, handle, lock settings |
| Drawers/Rollouts | Drawer box settings, drilling settings, drawer type |
| Formulas/Legacy | Drawer top/middle/bottom gap settings |
| Expansion Settings | Staircase, Face Frame, Closet, Office Furniture, Fixtures, Countertop expansions |

**Category Properties:** Right-click any category → Show Properties → rename, move, add/remove tabs.

**Global Variable Editor:** Right-click a variable → Show Properties → change parent category, color, image, control type.

### Global Variables vs Project Wizard Variables

| | Global Variables | Project Wizard Variables |
|---|---|---|
| Change frequency | Rarely — set once for library | Often — change project to project |
| Scope | Library or project-wide settings | Project-specific settings |
| Examples | Construction method, machining setup | Material selections, door styles |

---

## Materials

### Material Types
- **Standard (non-formula) materials** — fixed material definitions
- **Formula-Driven Materials (FDM)** — dynamically generated; name, thickness, and other properties calculated from formulas and lookup tables. New in Foundation Library build 26.0327.

### Material Pointers
Material pointers allow products to reference materials by a pointer name rather than a hard-coded material name. This makes it easy to swap materials across many products by changing the pointer target.

Access: Library or Project Specification Groups → Material File

### Editing Material Sheet Sizes
Library or Project Specification Groups → Material File → select material → edit sheet size dimensions.

### Tool Overrides for Materials
Materials can be configured to use specific tools instead of defaults. Applies to routing and border operations. Set up in material settings.

### Synchronizing Sheet Sizes
When creating formulas that reference material sheet sizes in the database, use the sheet size synchronization feature to keep workbook formulas aligned with the material inventory.

---

## Database Management / Troubleshooting

### Common Issues and Solutions

| Issue | Solution |
|---|---|
| "Fatal Error: Cannot Load Visual Lisp" or odd behavior | Set full control permissions on Microvellum folder in Program Files |
| "Toolbox VBA is not currently installed" | Toolbox v7 no longer uses VBA — run the Toolbox R7 installer |
| "Could not load file or assembly System.data.SqlServerCe" | Reinstall SQL Server Compact Edition |
| "Path is Not Valid" on startup | Incorrect path to Microvellum data folder — fix in configuration |
| SQL connection error / Toolbox freezes | Temporarily change database type in registry |
| "Common Language Runtime detected an invalid program" | LastConfig registry setting not set correctly |
| Toolbox doesn't load when starting AutoCAD | Use APPLOAD → Startup Suite → verify Toolbox is listed |
| Slow performance / crashes | Check Windows Page File size; exclude MV folders from antivirus |
| "Column name is not valid: IsExpanded" | Update compiled version after running in debug mode — error accessing report designer or work orders |
| "Unexpected Stimulsoft references found" | Stimulsoft DLL configuration issue — follow KB article to resolve displaced DLL files |

### Antivirus Exclusions
Add these folders to antivirus exclusions:
- `C:\Program Files\Microvellum`
- `C:\Users\<username>\AppData\Roaming\Microvellum`
- AutoCAD program folder

---

## Source
https://community.microvellum.com/portal/en/kb/engineering
