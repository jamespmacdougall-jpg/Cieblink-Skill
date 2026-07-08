# Microvellum Formula Language Reference

Microvellum's formula language is **Excel-compatible** with custom Microvellum-specific functions added. Formulas live in the L (Library) value column of prompts, in CutParts dimensions/quantity, in HardwareParts conditions, and in Subassemblies condition/dimensions.

## Operators

| Operator | Meaning | Example |
|---|---|---|
| `+ - * /` | Arithmetic | `Width / 2` |
| `&` | String concatenation | `"Cabinet "&Type_de_Caisson` |
| `=` | Equality | `Type_de_Caisson="Bas"` |
| `<>` | Not equal | `Type_de_Section<>"Ouvert"` |
| `<` `>` `<=` `>=` | Comparison | `Width>500` |
| `^` | Exponent | `2^3 = 8` |

**Important:** `&` is for strings. `+` only for numbers. Mixing types causes `#VALUE!` errors.

## Logical functions

### `IF(condition, value_if_true, value_if_false)`
The workhorse. Nests freely.
```
IF(Caisson_de_Bas=1, "Bas", IF(Caisson_de_Haut=1, "Haut", "GM"))
```

### `AND(cond1, cond2, ...)` and `OR(cond1, cond2, ...)`
```
IF(AND(Caisson_Hotte, Caisson_de_Haut), 0, 1)
IF(OR(Section_1_Type_de_Section="Porte", Section_1_Type_de_Section="Tiroir"), X, Y)
```

### `NOT(condition)`
```
IF(NOT(Ajout_Face_Frame), 0, Épaisseur_Face_Frame)
```

### `IFERROR(value, value_if_error)`
Wrap risky lookups:
```
IFERROR(VLOOKUP(Type_de_Caisson, [1]!LookUpTableHauteurCaisson, 2, FALSE), 0)
```

## Lookup functions

### `VLOOKUP(lookup_value, table, col_index, exact_match)`
Standard Excel vertical lookup.
```
VLOOKUP(Type_de_Caisson, [1]!LookUpTableProfondeurCaisson, IF(Caisson_de_Salle_de_Bain,3,2), FALSE)
```
- `lookup_value`: what to find in the first column of the table
- `table`: the range or named table
- `col_index`: which column to return (1-based)
- `exact_match`: `FALSE` for exact match (recommended), `TRUE` for approximate

### `VHLOOKUP(lookup_value, header, table, ?, ?, ?, ?, ?)` — Microvellum-specific
A 2D lookup: find `lookup_value` in column 1 (vertical), then return the value from the column whose header matches `header` (horizontal). Used heavily in this library on `[1]!LookUpTableTypedeSection` and similar.
```
VHLOOKUP(Section_1_Choix_de_Section, "Type de Façade", [1]!LookUpTableTypedeSection, 1, 1, FALSE, FALSE, FALSE)
VHLOOKUP(Section_1_Choix_de_Section, "Penturage", [1]!LookUpTableTypedeSection, 1, 1, FALSE, FALSE, FALSE)
```
The trailing parameters' exact meaning isn't fully documented; copy the pattern from existing working formulas in the same library rather than guessing.

### `INDEX(array, row, [col])` and `MATCH(value, array, match_type)`
Used together for flexible lookups when VLOOKUP/VHLOOKUP isn't enough.

### `INDIRECT(text)` — Critical pattern
Convert a string into a variable reference. Lets formulas adapt to runtime conditions:
```
INDIRECT("Section_"&Nombre_de_Section&"_Type_de_Section")
```
When `Nombre_de_Section=3`, this becomes `Section_3_Type_de_Section`.

This is THE pattern for handling variable section counts (1-6 sections) without writing 6 nested IFs.

## Math functions

| Function | Use |
|---|---|
| `ROUND(num, digits)` | Round to N decimal places |
| `CEILING(num, significance)` | Round UP to nearest multiple |
| `FLOOR(num, significance)` | Round DOWN to nearest multiple |
| `MAX(a, b, ...)` / `MIN(a, b, ...)` | Pick max/min |
| `ABS(num)` | Absolute value |
| `MOD(num, divisor)` | Remainder |
| `INT(num)` | Truncate to integer |

## String functions

| Function | Use |
|---|---|
| `LEFT(text, n)` | First N chars |
| `RIGHT(text, n)` | Last N chars |
| `MID(text, start, n)` | Substring |
| `LEN(text)` | Length |
| `UPPER(text)` / `LOWER(text)` | Case conversion |
| `TRIM(text)` | Strip whitespace |
| `SEARCH(find, text, [start])` | Case-insensitive find, returns position |
| `FIND(find, text, [start])` | Case-sensitive find |
| `SUBSTITUTE(text, old, new)` | Replace all instances |
| `CONCATENATE(...)` | Join (but `&` is preferred and clearer) |

### `RANGETOSTRING(range, delimiter, [skip_blanks])` — Microvellum-specific
Joins all values in a range into a single delimited string. Used in **Combo Box Value** column for combo dropdowns sourced from a lookup table:
```
RANGETOSTRING([1]!LookUpTableTypedeSection, ",", TRUE)
```
This populates a dropdown with the valid section types from the master library.

### `delimitedstring(delimiter, item1, item2, ...)` — Microvellum-specific
Build a delimited string from individual items. Used to encode complex prompt values:
```
delimitedstring("|", "Calculateur", Height-Hauteur_Coup_de_Pied-..., Total_Gap/Qte_Total_Gap)
```

### `PARSETEXT(delimiter, text_string, index)` — Microvellum-specific
Splits a delimited string and returns the item at `index` (zero-based).

```
PARSETEXT(";", "textA;textB;textC;textD", 0)  → "textA"
PARSETEXT(";", "textA;textB;textC;textD", 2)  → "textC"
```

Useful for parsing the output of `delimitedstring` or extracting specific tokens from `RANGETOSTRING` results. Pairs naturally with INDIRECT-style dynamic prompts.

### `OFFSETPOLYLINE(...)` — Microvellum-specific
Specialized function for PLINE machining tokens (CNC paths). Used in CutPart/HardwarePart machining columns. Rarely needed for prompt-level formulas. See Microvellum docs if PLINE work comes up.

## Information functions

| Function | Use |
|---|---|
| `ISNUMBER(value)` | True if numeric |
| `ISTEXT(value)` | True if text |
| `ISBLANK(value)` | True if empty |
| `COUNTIF(range, criteria)` | Count matches |

## External library references

`[1]!VariableName` — references a variable from the external library at index 1 (typically the master/world library or a parent product).

The external reference indices are defined in the workbook (we saw 6 external references in Michael's prototype: `externalLink1.xml` through `externalLink6.xml`). Reference index 1 is by far the most common (`[1]!`).

## Reserved / special values

- `TRUE` and `FALSE` (uppercase) — booleans
- `0` and `1` — also used as booleans (Microvellum convention, especially for visibility)
- Empty string `""` — often returned by IF when "do nothing visible"
- `#NAME?` — error: variable or function not recognized
- `#VALUE!` — error: type mismatch
- `#REF!` — error: invalid reference
- `#DIV/0!` — division by zero
