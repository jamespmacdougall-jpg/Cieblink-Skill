# Cieblink's Formula Language

> **Do not attempt to map or translate between this language and Microvellum's CUTX formula language (see `../library/formulas.md`).** They are different systems built on different engines and are not meant to interoperate at the syntax level — this was explicitly confirmed by James (the domain expert) after a comparison exercise. Use this file to *read/understand* existing Cieblink formulas, not to convert them into Microvellum-compatible expressions.

Cieblink formulas (found in `Variables Globales.xlsx` and every grid's `Formules`/`Descriptions Personalisés` sheets) use a custom syntax, distinct from both literal Excel formulas and Microvellum's formula language:

| Construct | Cieblink syntax | Example |
|---|---|---|
| Conditional | `condition ? value_if_true SINON value_if_false` (ternary, `SINON` = French "else") | `[CODE - OPTION 1(BAS)] = "AUCUN" ? (0) SINON (...)` |
| Boolean OR | `OU` | `[CODE - CHOIX COTÉS FINI] = "DROIT" OU [CODE - CHOIX COTÉS FINI] = "GAUCHE"` |
| Boolean AND | `ET` | `[CODE - AJOUT DOUBLE FOND] = "DOUBLE FOND" ET [CODE - COULEUR INTÉRIEUR DE CAISSON] <> "INTERIEUR FINI"` |
| Not equal | `<>` | same as Excel |
| Variable reference | `[FIELD - CATEGORY NAME]` — bracketed, prefixed by which of the six Caractéristique fields to pull (`CODE`, `NOM`, `COÛT CARRÉ`, `PRIX FIXE`, `VALEUR`, etc.) followed by the category name | `[COÛT CARRÉ - COULEUR INTÉRIEUR DE CAISSON]`, `[CODE - COLLECTION]`, `[NOM - MODELE TIROIRS]` |
| Named global formula reference | `[VARIABLE - Name]` | `[VARIABLE - 0-PERTE MEL COULEUR-2025]` |
| Cross-reference table lookup | `[TABLECROSS - Name]` — appears to be a pre-resolved reference to a value computed by an actual Excel formula elsewhere in the workbook (not directly inspected) | `[TABLECROSS - PRIX PORTE THERMOVISION]` |
| Square root | `RACINE(...)` (French "root") | used in `BCD`/blind-corner-diagonal door price formulas (Pythagorean panel width calc) |
| String concatenation | **`+`** (not `&`) | `"Mat. Int.: " + [NOM - COULEUR INTÉRIEUR DE CAISSON]` |
| Product dimensions | `[LARGEUR PRODUIT]`, `[HAUTEUR PRODUIT]`, `[PROFONDEUR PRODUIT]` | bare bracketed system variables, always available |

## Design idioms worth knowing

- **No error-handling functions observed** (no `IFERROR`-equivalent). Instead, "this combination is invalid" is signaled with a **sentinel/poison value** — commonly `10000`, `99999`, or `999` — injected as a multiplier or fallback, deliberately inflating the computed price to something absurd rather than blocking the selection outright. See `data-model.md` for the confirmed glass-door example (`COÛT LINÉAIRE`/`PRIX LINÉAIRE` = 10000 when a feature isn't offered).
- **No dynamic/templated variable construction** (no Microvellum-style `INDIRECT("Section_"&N&"_...")` equivalent found). Where Microvellum's CUTX formulas use `INDIRECT` to handle 1–6 sections generically, Cieblink hardcodes every numbered variant explicitly: `SECTION 1/2/3` HAUTEUR/etc., `OPTION 1/2/3/4`, `COUT 3 TIROIRS TYPE A/B/C`, `DISTANCE DE PERCAGE 1/2/3`, etc. — likely a real constraint of being literal Excel-file-based rather than a live expression engine with runtime string-built references.
- **`=1-1` as a formula-string placeholder for zero** — seen in the actual Microvellum XML export's `Prompt Val` fields (not the Cieblink source formulas themselves), evaluating to 0 but passed through as an expression rather than a resolved literal. See `xml-export.md`.
