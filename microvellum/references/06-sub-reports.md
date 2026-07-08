# Sub Reports in Report Designer

Sources:
- https://community.microvellum.com/portal/en/kb/articles/understanding-sub-reports-in-report-designer
- https://community.microvellum.com/portal/en/kb/articles/placing-a-sub-report-on-a-page-in-report-designer
- https://community.microvellum.com/portal/en/kb/articles/placing-a-sub-report-on-a-data-band-in-report-designer
- https://community.microvellum.com/portal/en/kb/articles/tutorial-creating-a-report-with-a-sub-report-in-report-designer
- https://community.microvellum.com/portal/en/kb/articles/creating-side-by-side-reports-with-sub-reports
- https://community.microvellum.com/portal/en/kb/articles/working-in-the-sub-reports-editor-of-report-designer

---

## What is a Sub Report?

A **Sub Report** component embeds a complete report inside another report. When a report with
Sub Report components renders, the engine builds all nested reports and places them within those components.

Sub Reports are used to:
- Organize complex reports into smaller, manageable pieces
- Display different data sources side by side
- Create reusable report sections
- Build Master-Detail layouts where the detail section is a full sub-report

> Sub Report components can be nested inside other Sub Reports — unlimited nesting depth.

---

## Where Sub Reports Can Be Placed

Sub Report components can be placed on:
1. **Panels**
2. **Pages** (directly on the page canvas)
3. **Bands** (Header, DataBand, Group Header, etc.)

---

## Where Sub Report Content Comes From

The report displayed inside a Sub Report component can be sourced from:

1. **A file** — formats: `.mdz`, `.mdc`, `.mrz`, `.mrt`
2. **Within Report Designer** — design the sub report on an added page in the same template
3. **A hyperlink** — link to a `.mdz`, `.mdc`, `.mrz`, `.mrt` file
4. **Report Resources** — from the report's embedded resources (`.mdz`, `.mdc`, `.mrz`, `.mrt`)

---

## Placing a Sub Report on a Page

Use when the sub report should appear at a fixed location on the page regardless of data.
Useful for side-by-side layouts or static sections.

---

## Placing a Sub Report on a Data Band

Use when the sub report should repeat for each row of the parent DataBand.
This is the most common use case — each Master row has a corresponding detail sub-report.

Example: A Product DataBand where each Product row has a sub-report showing that product's Parts.

---

## Creating Side-by-Side Reports

Sub Reports can be placed next to each other on a page or panel to create side-by-side columns of data.
This is useful for label sheets, comparison layouts, or reports with multiple independent data sections.

---

## Sub Reports vs. Master-Detail

| Approach | Best for |
|---|---|
| Master Component + Data Relation | Simple linked data, single page flow |
| Sub Reports on DataBand | Complex detail sections with their own bands, groups, formatting |
| Sub Reports on Page | Static sections, side-by-side layouts, reusable components |

For Tutorial 5 (Configuring a Master-Detail Report with Sub Reports), see:
https://community.microvellum.com/portal/en/kb/articles/report-training-tutorial-5-configuring-a-master-detail-report
