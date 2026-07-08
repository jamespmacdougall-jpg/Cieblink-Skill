# The Full Prompt Hierarchy Extraction

A complete, exhaustive extraction exists at **`J:\Cieblink Data\Microvellum_Prompts_Hierarchy.xlsx`** — every characteristic across all Bas-category products plus the recipe grid that carries a non-blank `Prompt Param` (see `data-model.md`), traced through the full recursive sub-grid dependency chain. Only characteristics with an actual prompt push are included — anything without a `Prompt Param`/`Prompt Val` was deliberately excluded (Cieblink-internal-only, no Microvellum effect).

Current shape (as of the last rebuild): **213 rows**, one per unique (Prompt Name, Category) pair, with columns:

| Column | Contents |
|---|---|
| `PromptName` | The Microvellum prompt parameter name, e.g. `QUANTITÉ_POIGNÉE_PORTE` |
| `Caracteristiques` | Every distinct characteristic `NOM` that pushes this prompt under this category, semicolon-joined into one cell |
| `Categorie` | The Cieblink category (question) these characteristics answer |
| `Cabinets` | Every cabinet product code that can trigger this prompt via this category, semicolon-joined (union across all the grouped characteristics) |

## How it was built (methodology, for regenerating/extending)

1. **Read every `Produit.xlsx`** (across all category folders being covered, e.g. `Bas` and `Recette`) to map product `Code` → its top-level `Grille Caractéristique` file name. Products whose `Nom` matches `NE PAS UTILISER` (deprecated placeholders) are excluded.
2. **BFS the sub-grid dependency graph** starting from each product's top grid: for every column marked `TYPE SOUS-GRILLE` in a grid's `Catégorie` sheet (row 4), collect every distinct file name referenced in that column across the `Grille` sheet's data rows, and recurse into each newly-discovered file. This must span every category folder's `Grilles Caracteristiques\` directory — a referenced sub-grid file can live in a *different* category folder than the file referencing it (e.g. the recipe grid references `CATALOGUE - MARGE DE PROFIT RECETTE`, which lives in `Recette\Grilles Caracteristiques\`, not `Bas\`).
3. **For every unique grid file discovered**, read its `Caractéristique` sheet in full (every row, every column — no truncation) and keep only rows with a non-blank `Prompt Param`. Split multi-value `Prompt Param`/`Prompt Val` on comma into individual prompt pushes.
4. **Invert the graph**: for each grid file, compute the set of all products whose reachable dependency closure includes it (i.e. every cabinet that could possibly trigger this file's characteristics).
5. **Emit one row per (Prompt, Characteristic, Category, Cabinet)**, then progressively collapse: first roll up Cabinets into one semicolon-joined cell per (Prompt, Characteristic, Category) — this alone cuts a ~43,000-row flat table down to ~1,760 rows, since most characteristics apply to dozens of cabinets — then roll up Characteristiques into one semicolon-joined cell per (Prompt, Category), down to ~213 rows.

### Known gotchas hit while building this (don't repeat them)

- **Windows PowerShell 5.1 + accented literals**: a `.ps1` script saved as UTF-8 without a BOM gets its accented string literals (`"Caractéristique"`, `"Catégorie"`) silently mangled into mojibake by the system codepage when parsed. Match sheet/column names by **accent-free ASCII substrings** (`-match "CARACT"`, `-match "^CAT.GORIE$"`) instead of literal accented equality.
- **`Catégorie Ciemetric` column collision**: an unanchored substring match for the category column (`-match "GORIE"`) will also match this unrelated trailing column and silently grab the wrong index for files that have both. Anchor the match (`^CAT.GORIE$`).
- **PowerShell 2D-array indexing parse quirk**: `$arr[$r-1,$c-1]` (no parens) is misparsed as `$r - (1,$c-1)` — subtracting an array — throwing a confusing `op_Subtraction` error. Always parenthesize each index: `$arr[($r-1),($c-1)]`.
- **Returning a 2D array from a PowerShell function**: `return $arr` unrolls/flattens a multi-dimensional array through the pipeline. Use `return ,$arr` (comma-prefix) to return it intact.
- **Excel auto-parsing CSV cells as formulas on `Workbooks.Open()`**: a cell whose text starts with `-` followed by a letter (e.g. a cabinet code like `-B POU`) can get auto-converted into a formula (`=-B POU`), producing `#NOM?`/`#NAME?`. Avoid entirely by building the output workbook directly (`Workbooks.Add()`), forcing the *entire* target range's `NumberFormat = "@"` (Text) **before** writing any values, rather than opening a CSV and letting Excel auto-detect types.
