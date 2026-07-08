# Report Designer UI & Report Settings — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## Designer Interface Overview

The Report Designer uses a **Ribbon interface** with tabbed navigation.

### Main Tabs
| Tab | Purpose |
|---|---|
| **Home** | Common actions — copy, paste, conditions, styles, select |
| **Insert** | Add components and bands to the report |
| **Page** | Page settings — size, orientation, margins, columns |
| **Layout** | Align, size, order components |
| **Preview** | Switch to report preview |

### Key Panels
| Panel | Location | Purpose |
|---|---|---|
| **Properties** | Right side | Component/band property editor |
| **Data Dictionary** | Bottom or side | Data sources, relations, variables, functions |
| **Tree** | Side | Component hierarchy view with search |
| **Toolbox** | Left side | Draggable components and bands |
| **Report Template** | Center | The design canvas |
| **Status Bar** | Bottom | Units, zoom, cursor position, report checker |

### Status Bar Controls
- Change measurement units (Inches / Centimeters / Millimeters / Hundredths)
- Run Report Checker (check for issues)
- View selected component name and coordinates
- Zoom controls: fit width, fit height, fit page, 100%

---

## File Menu

| Item | Action |
|---|---|
| **Info** | Report settings, password protection, Report Checker |
| **New** | Blank report, blank dashboard, wizards, demo data templates |
| **Open** | Load report from cloud, local, or import from another platform |
| **Save / Save As** | Save report template |
| **Preview** | Open report in viewer (also F5) |
| **Schedule** | Set up automated report generation and email |
| **Share** | Publish to Stimulsoft Cloud with shareable link |
| **Publish** | Export as standalone HTML or EXE |
| **Options** | Designer settings, SMTP for email, hotkeys |
| **Close** | Close current report |

### Save Formats
| Format | Extension | Notes |
|---|---|---|
| Report Template (XML) | `.mrt` | Standard; human-readable XML |
| Report Template (JSON) | `.mrt` (JSON) | JSON format |
| Packed Report Template | `.mrz` | Compressed |
| Encrypted Report Template | `.mrx` | Password protected |
| With Embedded Data | `.mrt` | Data sources embedded as XML resources |
| Compiled Assembly | `.dll` | Pre-compiled |
| CSharp Class | `.cs` | Source code |

---

## Report Checker (Check for Issues)

Validates the report for errors, warnings, and inaccuracies.
Access: File → Info → Check for Issues, or the Status Bar button.

**Message Categories:**
- Errors
- Warnings
- Information Messages
- Report Rendering Messages

Use Report Checker Settings to enable/disable individual checks.

---

## Report Template Settings

Click in the report template area (outside the page) → Properties panel.
Or double-click the template area → Report Options window.

### Key Report Properties

| Property | Description |
|---|---|
| **Report Name** | Internal name of the report |
| **Report Alias** | Display name shown to users |
| **Report Author** | Author field |
| **Report Description** | Documentation notes |
| **Calculation Mode** | `Compilation` or `Interpretation` (critical — see below) |
| **Script Language** | `VB.NET` or `CSharp` — **Microvellum uses VB.NET** |
| **Report Unit** | Centimeters, Inches, Hundredths, Millimeters |
| **Number of Pass** | Single Pass or Double Pass |
| **Cache All Data** | Cache all data in one DataSet (true/false) |
| **Cache Totals** | Cache Totals. prefix function results (true/false) |
| **Convert Nulls** | Convert null values to 0/default for non-nullable columns |
| **Culture** | Regional culture code (e.g. `en-US`, `fr-CA`) |
| **Auto Localize Report on Run** | Auto-apply globalization strings based on culture |
| **Globalization Strings** | Open Globalization Editor for multi-language support |
| **Refresh Time** | Auto-rebuild interval in seconds (0 = manual only) |
| **Report Cache Mode** | On / Off / Auto (auto-enables for reports over 200 pages) |
| **Retrieve Only Used Data** | Only load data actually referenced in the report |
| **Request Parameters** | Prompt user for parameters before rendering |
| **Parameters Orientation** | Vertical or Horizontal parameter panel |
| **Stop Before Page** | Stop rendering at page N (0 = render all) |
| **Styles** | Open Style Designer |
| **Referenced Assemblies** | Add/remove .NET assemblies for custom functions |
| **Preview Settings** | Customize viewer toolbar buttons |
| **Printer Settings** | Default printer, duplex, copies |

---

## Calculation Mode — CRITICAL

**This is one of the most important report settings.**

### Compilation Mode
- Uses the C# compiler to process expressions
- **Scripts (BeginRenderEvent, RenderingEvent, EndRenderEvent) work here**
- VB.Net or C# code fully supported
- Slower to build; uses more RAM
- Required for: custom events, complex VB.Net scripts, custom functions

### Interpretation Mode
- Uses Stimulsoft's built-in interpreter
- **Scripts and events are DISABLED — security restriction**
- Only built-in functions available
- Faster, uses less RAM
- Required on: .NET Core, JavaScript, PHP platforms

> **Microvellum reports use Compilation mode** — this is what enables the
> `BeginRenderEvent`, `RenderingEvent`, and `EndRenderEvent` scripts seen in
> the Rapport Sommaire and other reports.

**To change:** Report template area → Properties → `Calculation Mode`

---

## Globalization / Multi-Language Support

The Globalization Editor lets you define text for multiple cultures.
When `Auto Localize Report on Run` is enabled, the engine checks the current
culture and swaps in the appropriate text automatically.

### Items that can be localized
- Report properties (Alias, Author, Description)
- Text components (Text, Hyperlink, Tag, Tooltip properties)
- Table and Cross-Tab cell text
- Variables
- Chart labels and legends

### Culture property
Set the `Culture` property on the report template to a culture code: `en-US`, `fr-CA`, `de-DE`, etc.

> **Microvellum uses `Microvellum.Globalization.CultureStrings`** for bilingual
> labels (e.g. `TOTALPRODUCTS`, `LINFT`, `LINMETERS`) — these resolve automatically
> based on the active language set in Microvellum Toolbox.

---

## Number of Passes

| Setting | Description |
|---|---|
| **Single Pass** | Report renders in one pass — fast |
| **Double Pass** | Report renders twice — required for TotalPageCount, IsLastPage |

> If `{TotalPageCount}` or `{IsLastPage}` show incorrect values, switch to **Double Pass**.

---

## Scheduler

Automate report generation and delivery via the Schedule panel (File → Schedule):

| Scheduler Type | Runs |
|---|---|
| Once | At a specific date and time |
| Hourly | Every N hours at specified minutes |
| Daily | Every N days at specified time |
| Weekly | On selected days of the week |
| Monthly | On selected months/days |

### Scheduler Actions (up to 15 per scheduler)
- **Run Report** — render and export to PDF, Excel, HTML, etc. → save to local path
- **Send Email** — attach rendered report and email to recipients

> Configure SMTP settings first: File → Options → Scheduler tab.

---

## Components Placement Wizard

Appears automatically when dragging a component beyond band borders:
- **Left** — places component on left side, stretched vertically
- **Right** — places component on right side, stretched vertically
- **Close** — dismisses wizard

## Drag-and-Drop Wizard

Appears when one text component is dropped over another:
- **Replace** — replace target expression with dragged expression
- **Insert Before** — prepend to existing expression
- **Insert After** — append to existing expression
- **Insert After (New Line)** — append on new line
- **Close** — dismiss wizard

---

## Hotkeys (Key Shortcuts)

| Key | Action |
|---|---|
| F5 | Preview report |
| Ctrl+S | Save report |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+C / Ctrl+V | Copy / Paste |
| Ctrl+A | Select all |
| Delete | Delete selected component |
| Arrow keys | Move selected component 1 unit |
| Shift+Arrow | Resize selected component |
| Ctrl+Arrow | Move selected component by grid step |

Full hotkey reference: File → Options → Hotkeys, or Part VI Chapter 8 of Stimulsoft manual.

---

## Report Import from Other Platforms

Stimulsoft can import reports from:
- Crystal Reports (*.rpt) — requires Import Utility + SAP Crystal Reports runtime
- DevExpress XtraReports — requires Import Utility
- FastReport, SharpShooter, ActiveReports, ReportSharp — built-in import

Import Utility source: https://github.com/stimulsoft/Importing.Tools

---

## Tree Panel

Shows the component hierarchy of the entire report.
- Search field to find components by name
- Components with events show an event icon
- Change render order via Layout tab controls
