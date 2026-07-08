# Edit Design Data — Column Reference

When the user shows a screenshot of "Edit Design Data" in Microvellum, here's how to read it. **Authoritative source**: Microvellum community docs (community.microvellum.com/portal). **Verification**: parsed from Michael's actual `--B 1P Prototype Old.CUTX` (1268 prompts).

## Sheets in a CUTX

A CUTX is an OOXML zip (renamed XLSX). It contains 4 sheets:

1. **CutParts** (sheet1.xml) — wood/panel parts
2. **HardwareParts** (sheet2.xml) — hinges, slides, screws, etc.
3. **Subassemblies** (sheet3.xml) — nested products/sub-products
4. **Prompts** (sheet4.xml) — variables, formulas, prompt definitions ← **the heart of the product**

In Michael's `--B 1P Prototype Old.CUTX`:
- 1268 prompts (910 with formulas)
- 100 cutpart rows
- 47 hardware rows
- 102 subassembly rows

## Prompts tab — official column reference

Per Microvellum's documentation, the columns of the Prompts tab in order are:

| # | Column Name | What It Does | Format / Values |
|---|---|---|---|
| 1 | **Defined Name** | Variable name | Snake_case_name; can include accents |
| 2 | **Value** | The L-level (Library) value | Literal or formula. **The default value the user sees and can override.** |
| 3 | **Control Type** | UI control type | See Control Type table below |
| 4 | **Help Text** | Hover tooltip text for the user | Plain string |
| 5 | **Validation Code** | Allowed value range | `min\|max` or `min\|max\|divisor`. Example: `12\|42\|6` = values 12-42, multiples of 6 |
| 6 | **Combo Box Value** (a.k.a. Control Type Data) | Dropdown options for combo (type 5) | Pipe-delimited list `Option1\|Option2\|Option3` or `RANGETOSTRING(table, ",", TRUE)` |
| 7 | **Number/Dimension** | Input type | `N` = numeric (no unit conversion), blank = dimension (subject to inch/mm conversion) |
| 8 | **Color** | Text color in UI | 1=Red, 2=Yellow, 3=Green, 4=Cyan, 5=Blue, 6=Magenta, 7=White, 8/blank=Black, 9=Gray |
| 9 | **Mirrored Value** | Value when product is mirrored | Formula like `=Right_Fin_End` (swaps L/R) |
| 10 | **Picture** | Thumbnail image path | File path |
| 11 | **Hide Prompt** | Conditional visibility | `1` = hide, `0`/blank = show. Can be a formula. |
| 12 | **Hide on Reports** | Hide from reports/database | `1` = hide |
| 13 | **Tab Index** | Which tab the prompt appears on | Integer; 0 = first tab |
| 14 | **Use Last Value** | Group code controlling value retention | Integer or pipe `1\|0`, `0\|1`, `1\|1` for Replace Product behavior |
| 15 | **Calculator Index** | Custom calculator assignment | Integer; 0 = first calculator |

### Independent (header) columns — fill from row 1 down without gaps

| Column | What It Does |
|---|---|
| **Tab List** | Names of all tabs, in order, starting in row 1 |
| **Warning Message** | Validation alert formulas/text (independent of prompt rows) |
| **Calculator List** | Calculator definitions: `name\|opening_space\|gap_value` per row |

⚠️ For these three columns, leaving a blank row stops Microvellum from reading subsequent rows. Always fill consecutively from row 1.

## Control Type codes

### Active controls

| Code | Control | Notes |
|---|---|---|
| **1** (or blank) | Text Box | Free numeric or text input |
| **2** | 1st Option Button (radio) | First in a radio group; subsequent radios use code 3 |
| **3** | 2nd or greater Option Button | Used for radios 2, 3, 4, ... in same group |
| **4** | Check Box | Independent boolean. Stored as 0/1. **Use these for "binary multiply" trick** instead of nested IFs. |
| **5** | Combo Box | Dropdown. Options come from Combo Box Value column |
| **6** | Hidden | Calculated, never user-editable. **Equivalent to "always hidden".** |
| **7** | Sheet/Solid/Buyout selector | Picks from M! CPTX material library |
| **8** | Edgebanding selector | Picks from E! EDGX material library |
| **9** | Hardware selector | Picks from H! HWRX material library |

### Dimmed (visible but read-only) variants

Append `0` to the active code to dim the control:
- **10** = Text Box dimmed
- **20** = 1st Radio dimmed
- **30** = 2nd+ Radio dimmed
- **40** = Checkbox dimmed
- **50** = Combo Box dimmed
- **70** / **80** / **90** = Material selectors dimmed

### Locked variants

Per Microvellum docs, adding a `0` suffix (same as dimming) **locks** the prompt — same visual effect but enforced read-only.

## Visibility — two valid mechanisms

### Mechanism A: Control Type 6 (always hide)

Set Control Type = 6. The prompt's Value formula still computes, but the prompt never shows to the user. Use for purely calculated values.

### Mechanism B: Hide Prompt column (conditional)

Put a formula in the **Hide Prompt** column (col 11). Returns:
- `1` → hidden
- `0` or blank → shown

Example: hide `Section_2_Hauteur_Ouverture` when section 2 is open-type:
```
=IF(AND(Nombre_de_Section>=2, Section_2_Type_de_Section="Ouvert"), 1, 0)
```

## Caveat: Michael's CUTX uses different conventions in some columns

When parsing his actual `--B 1P Prototype Old.CUTX`, the storage layout doesn't perfectly match the official UI column order. Specifically:

- Cols A, B, C = Defined Name, Value, Control Type ✓ (matches)
- Col D contains **Combo Box Value** (`RANGETOSTRING(...)`) for combo prompts AND numeric codes for non-combo prompts
- Col E has formulas returning **0 (hide) / 1 (show)** — this functions as visibility logic but is in the Validation Code position per the doc. Inverted convention from Hide Prompt.
- Col Q (idx 16) sometimes has another conditional formula returning 0 / "" — likely the actual Hide Prompt column with the standard convention

**Practical guidance for Michael's library:**
- His existing visibility formulas return 0 (hide) and 1 (show) — match this style when writing new ones
- Ask him "does this go in the same column as `Section_2_Hauteur_Ouverture`'s visibility formula?" and let him point at the column header in his UI

### Universal advice

Whatever column ends up holding visibility, the rule of thumb is: **never put visibility logic in the Value column (B)** — user input overwrites it. Put visibility in a dedicated visibility column (Hide Prompt or whatever Michael's library uses).

## Why prompt names appear in red in the UI

When a prompt's name shows in **red text** in Edit Design Data, it's currently being hidden by its visibility formula. Black = visible. Useful for live debugging: change input flags and watch which prompts turn red/black to verify your visibility logic.

## Color coding within cells

Per Microvellum best practices: **red cell color** = formula or reference; **black** = static value. Goal: maximize red in CutParts/HardwareParts/Subassemblies tabs (more dynamic library = more powerful).

This is automatic UI display, not something you set.

## CutParts sheet structure

Each row = one cut part. Columns include:
- Part name
- Quantity (often a formula; **return 0 to suppress the part** from cutlist)
- Width / Height / Thickness (formulas)
- Material (linked to M! library or string)
- Edge banding tokens (linked to E! library)
- Comments (often a `Commentaire_*` variable from Prompts)
- Machining tokens (PLINE/drill operations for CNC)

## HardwareParts sheet structure

Each row = one piece of hardware (hinges, slides, knobs, screws). Columns:
- Part name (looked up in H! HWRX library)
- Quantity (formula — often conditional on prompts)
- Comments (a `Commentaire_*` variable from Prompts)

## Subassemblies sheet structure

Each row = an instance of a nested product. Columns:
- Subassembly name (can be a formula returning "Rien " when conditional — empty subassembly)
- Quantity / condition
- Width / Height / Depth (formulas referencing parent's dimensions)
- Origin offsets and orientation
- Type assignments

The Subassembly name is sometimes built dynamically:
```
IF(Caisson_de_Coin_2_Sections, "Rien ", "Bâti ") & [1]!VersionVitrée
```
"Rien " makes the row a no-op when conditional.

## Reading a screenshot from Michael

When Michael shows a screenshot:

1. **Identify the row number** he's pointing at.
2. **Note the column headers** visible in his screenshot — they indicate column position regardless of CUTX storage order.
3. **Read across the row** for the prompt's full configuration.
4. **Note red prompt names** = currently hidden by their visibility formula.
5. **Note Control Type** — constrains what kind of value/formula makes sense in the Value column.
6. **For visibility issues**, focus on his Hide Prompt column (or whichever column he's been using for visibility, identified by an existing example).
