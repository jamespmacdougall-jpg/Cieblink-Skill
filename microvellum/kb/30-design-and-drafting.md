# Design & Drafting — Complete Reference

Source: Microvellum Knowledge Base — Design and Drafting section
https://community.microvellum.com/portal/en/kb/design-and-drafting

---

## How to Access Drawing Functions

All drawing functions are accessed via the **Draw tab** in the Toolbox palette.

Sub-tabs available:
- **Draw Products** — place cabinets and library products
- **Draw Room Components** — walls, doors, windows
- **2D Drawings** — generate 2D elevations, plan views, sections
- **Drawing Tools** — common commands, text, blocks

---

## Drawing Products

**Draw tab → Draw Products tab**

Select a product category from the dropdown. Right-click or double-click a product to access the quick menu:

| Option | Function |
|---|---|
| Fill Wall with Products | Fill a wall span, specifying distances from left/right |
| Place Product on Wall | Attach to a wall with anchor point (left/center/right) |
| Place Product Next to Another | Place left or right of an existing product |
| Place Product at Selected Point | Free placement at any point |
| Place Products Along Polyline | Array products along a polyline |
| Add New Empty Product | Blank product for custom items not in library |
| Product Prompts | Open the prompts interface for a placed product |
| Part Properties | Access extended product properties |
| Edit Multiple Product Prompts | Modify several products at once |
| Replace | Swap product type; shared prompt values transfer automatically |
| Erase / Move / Rotate / Copy | Standard product operations — use MV commands, NOT AutoCAD commands |

> **Critical:** Always use Microvellum commands (MVERASE, MVMOVE, MVROTATE, MVCOPY) for 3D products — NOT AutoCAD's native commands. AutoCAD commands only change the drawing appearance and will NOT update the Microvellum database, causing errors on redraw.

---

## Modifying a Product — Prompts Interface

Access via: right-click product in Draw Products window → **Product Prompts**, or **Modify tab → Product Prompts**.

Interface elements:
1. **Specification Group Name** — assign a spec group to the product
2. **Prompt Tabs** — switch between prompt categories
3. **Prompts Workspace** — all prompts for the product; right-click blank area for calculators, subassembly list, refresh
4. **Item Number** — auto-populated; can be overwritten
5. **Comments** — up to 3 comments, separated by pipe `|`
6. **Quantity** — at initial draw, multiple qty draws multiple products; after draw, only updates the count
7. **Product Angle** — rotate around Z-axis; auto-calculated if attached to wall
8. **Search** — find a prompt by name

> Values shown in **red text** are formula-driven (calculated) values.

---

## Product Prompts — Drafting Tab

**Access:** Product Prompts icon → select product → **Drafting tab**

This is where drawing display settings for individual products are controlled.

| Section | What It Controls |
|---|---|
| **Item Number Controls** | Placement of product item numbers in 2D and 3D views — size, position, orientation |
| **AutoCAD Layers** | Override the layers used for 2D product elevation |
| **AutoCAD Labels** | Adjust color label settings for 2D product elevation |
| **Product 2D Elevations** | Override text and dimension settings for 2D elevation drawings |
| **Product 2D Sections** | Override settings for section drawing instructions |
| **Product 2D Plan View** | Adjust plan view dimension settings |

> **This is the answer to changing cabinet number size and orientation.** Item number size and position are controlled here, per product. For global defaults across the whole library, use the Global File → Shop Drawing category (see Global Variables section below).

---

## Changing Cabinet Number Size & Orientation — Step by Step

### Per-product (overrides one product):
1. Select the product in the drawing
2. Open **Product Prompts** (Modify tab → Product Prompts, or right-click)
3. Click the **Drafting** tab
4. Under **Item Number Controls** — adjust size, position, and orientation for 2D and 3D views
5. Redraw the product to apply changes

### Global default (applies to all products in library or project):
1. **Toolbox Setup → Project Specification Groups** (for one project) or **Library Specification Groups** (for all projects)
2. Open the **Global File**
3. Navigate to **Shop Drawing → 2D Elevation Drawings** subcategory
4. Adjust text style, size, and annotation settings
5. Redraw affected products

---

## 2D Drawings

**Draw tab → 2D Drawings tab**

| Function | Description |
|---|---|
| Draw 2D Wall Elevation | Choose a 3D wall → creates 2D elevated wall with associated products |
| Draw 2D Wall(s) Plan View | Creates plan view of a room with product outlines |
| Redraw 2D Walls | Redraws selected 2D walls |
| Draw 2D Products | Elevate individual products |
| Draw Product Sections | Cross, elevation, or plan sections of products |
| Draw Hatched Return | Hatched cross-section of base/countertop/suspended/tall/upper cabinets (used for cabinets on adjacent walls) |
| Draw Product Face Frame Tokens | 2D front and back views of cabinet face frame |
| Draw Dynamic Product Image | Series of views: plan, elevation, section, isometric, exploded isometric + parts list |

### Drawing Sections
Draw tab → **Draw Product Sections** → select a product → choose section type and options.

---

## Drawing Walls

**Draw tab → Draw Room Components tab → Walls category**

Right-click → quick menu:

| Option | Description |
|---|---|
| Pick Points to Draw Wall | Click points in model space (clockwise direction) |
| Select Polyline Path for Wall | Draw a polyline first, then walls follow it (clockwise) |
| Properties | Access prompts for a wall |
| Adjust Wall Length | Resize wall; products can auto-recalculate widths |
| Associate Products to Wall | Re-link products that lost their wall association |
| Redraw 2D Elevation | Redraw the 2D elevation for selected wall |

---

## Annotative Scaling

Controls consistent text and dimension sizes regardless of drawing scale. Critical for shop drawings.

### Turn on/off:
**Toolbox Setup → Options → AutoCAD tab → Use Annotative Scaling checkbox**

### Text Style (controls paper text height):
Access via `STYLE` command or Home tab → Text section arrow.
- Set **Paper Text Height** here — redraw products after changes
- MV-inserted dimensions auto-adjust to annotation scale changes
- AutoCAD-inserted dimensions need manual scale additions (right-click → Annotative Object Scale → Add/Delete Scales)

### Key commands:
| Command | Function |
|---|---|
| `STYLE` | Open Text Style dialog — create/modify text styles |
| `DIMSTYLE` | Create/modify dimension styles |
| `HPANNOTATIVE` | Control annotative hatch (0=off, 1=on) |
| `MLEADER` | Create multileader (arrowhead + text) |
| `MTEXT` | Create multiline text object |
| `PR` / `PROPERTIES` | Open Properties palette for selected object |

### Global text style settings via Global File:
**Toolbox Setup → Specification Groups → Global File → Shop Drawing → 2D Elevation Drawings**
- Set text styles for finished ends, filler text, shelf text
- Custom text styles (added via AutoCAD Text Style Manager) must be added to Text Style Options to appear here

---

## Fonts

### Font file types supported:
| Type | MV AC | MV BSB | Notes |
|---|---|---|---|
| `.shx` (Shape) | ✓ | ✓ | Fast, minimal size; not searchable in PDF; fragments on import |
| `.ttf` (TrueType) | ✓ | ✓ | Balance of performance and versatility; system-registered |
| `.otf` (OpenType) | ✓ | ✗ | Best visual quality; larger files; NOT supported in BSB |

### Adding a font to drawing space:
1. Copy font file to:
   - OEM: `C:\Program Files\Microvellum\Toolbox OEM 20XX\Fonts`
   - AC: `C:\Program Files\Autodesk\AutoCAD 20XX\Fonts`
   - BSB: `C:\Program Files\Microvellum\Toolbox V25 en_US\Fonts`
2. Restart software if open
3. Type `STYLE` to open Text Style dialog → assign font to a style
4. Apply style to text or set as default for the Annotative/Standard style

### Adding a font to Report Designer:
- Requires `.ttf` or `.otf` (`.shx` not supported in Report Designer)
- Copy to Fonts folder → right-click → **Install for all users** (requires admin)
- Verify in Windows Settings → Font Settings
- Then available in Report Designer → Appearance menu

### Editing existing text to use new font:
1. Double-click the text block
2. Select the attribute to change
3. Switch to **Text Options** tab → select new Text Style

---

## Microvellum Commands Reference

Full list of MV-specific commands (entered in the command line):

| Command | Function |
|---|---|
| `MVPRODUCTPROMPTS` | Edit prompts of a product |
| `MVEDITDESIGNDATA` | Open Edit Design Data spreadsheet |
| `MVDRAW2DPRODUCTS` | Create 2D drawing of product at selected point |
| `MVDRAW2DWALLS` | Create 2D elevation wall |
| `MVDRAWCROSSSECTION` | Draw cross-section of a product |
| `MVDRAWDYNAMICPRODUCTIMAGES` | Draw dynamic image of product |
| `MVDRAWPARTIN2D` | Draw part in 2D and launch Single Part Editor |
| `MVREDRAWSELECTEDPRODUCTS` | Redraw selected products |
| `MVREDRAW2DWALLS` | Redraw selected 2D walls |
| `MVRENUMBERPRODUCTS` | Change product number; each click increments by .1 |
| `MVREFRESHITEMNUMBERS` | Sync product item numbers |
| `MVCOPY` / `MVMOVE` / `MVMIRROR` / `MVERASE` / `MVROTATE` | Product operations (use these, NOT AutoCAD equivalents) |
| `MVBUMPPRODUCT` | Move product next to another product |
| `MVREPLACE` | Replace product with different library product |
| `MVOPTIONS` | Open Options menu |
| `MVPRODUCTDRAWINGSETUP` | Edit product dimension settings |
| `MVADVANCEDPROJECTSETUP` | Manage specification groups at project level |
| `MVADVANCEDLIBRARYSETUP` | Manage specification groups at library level |
| `MVSMARTLAYERMANAGER` | Manage MV smart layers |
| `MVCREATENEWWORKORDER` | Open work order creation interface |
| `MVADDPRODUCTLABEL` | Create label for a product |
| `MVADDPARTLABELS` | Create labels for all parts of a product |
| `MVPARTSLIST` | Create label with parts list for a product |
| `MVSAVEPRODUCTTOLIBRARY` | Save product to library |
| `MVWALLSSETUP` | Edit wall settings |
| `MVSUBASSEMBLYPROMPTS` | Open prompts of selected subassembly |
| `MVPARTPROPERTIES` | Edit properties of parts |
| `MVSINGLEPARTEDITOR` | Launch Single Part Editor palette |
| `MVSOLIDMODELINGTOOLS` | Launch Solid Modeling palette |
| `MVDATABASEEXPLORER` | Launch Database Explorer |
| `MVDATABASEUTILITIES` | Launch Database Utilities |

---

## Custom Hatches for Section Drawings

Toolbox supports assigning custom hatch patterns to materials for 2D section drawings.
Each material can have its own hatch pattern.
Access via material settings in the library.

---

## Drawing Templates

Drawing templates (`.dwg`) control the default layout, title blocks, and styles for generated drawings.

To add a custom template to Toolbox:
- For MV AC: in AutoCAD Options → Files tab → Template Settings → Drawing Template File Location — note the path, then place your `.dwg` file there
- Then configure in Toolbox to use it

> Note: The KB article for this topic required login — consult Microvellum support for detailed steps.

---

## Compare Drawings

AutoCAD's drawing compare tools are available in MV AC:
- **DWG Compare** — compare current drawing to a previous version or a different file
- Differences highlighted visually
- Useful for tracking design changes between project revisions
- Access: View tab → Palettes → External References (for XRef compare)

---

## Key Global Variables for Drawing Settings (Shop Drawing category)

Located in: **Toolbox Setup → Specification Groups → Global File → Shop Drawing**

Subcategories of interest:
- **2D Elevation Drawings** — text styles for finished ends, filler, shelves; dimension settings
- **Item Number** settings — default size, style, placement for all products
- **Annotation Scale** settings

Changes here apply globally to the library or project (depending on which Spec Group level you edit).

---

## Source
https://community.microvellum.com/portal/en/kb/design-and-drafting
