# Pages and Layout in Report Designer

Source: https://community.microvellum.com/portal/en/kb/articles/understanding-pages-in-the-report-designer

---

## What is a Page?

A **Page** is the primary component and workspace in Report Designer. It acts as a container —
all other components (bands, text, images, etc.) are placed on a Page. A Page cannot be placed
inside any other component.

**Access:** Toolbox Setup → Design Reports → Design (Report Type) Report → Designer

---

## Multiple Pages in a Template

A report template can have multiple pages. Pages render in sequence: page 1 first, then page 2, etc.
The processing order is shown in the **Report Tree** tab — higher in the tree = higher priority.

### Print on Previous Page Property

By default, each page of the template starts on a new physical page in the rendered output.
If you want the content of a second template page to print immediately after the first
(without starting a new page), set the **Print on Previous Page** property of the second
template page to **true**.

Default: `false`

---

## Margins

Margins define the print area and the border space around the edges of the page.
Content placed outside the margin may be cut off when physically printed.

### Setting Margins

- **Preset margins:** Page tab → Margins menu
- **Custom margins:** Set via the **Margins** property in the property panel.
  Format: four numeric values separated by semicolons (e.g. `25;25;25;25` for top;right;bottom;left in hundredths of inches)

Units match the report's unit setting (hundredths of inches, inches, mm, cm).

### Mirror Margins (for booklets)

When creating a booklet-style report where pages will be stapled:
- Set **Mirror Margins** property to `true`
- The left margin of right pages becomes wider; the right margin of left pages becomes wider
- If left and right margins are equal, mirrored margins will also be equal

> **Note:** Minimum margin size depends on the printer driver and paper size. Consult printer documentation.
