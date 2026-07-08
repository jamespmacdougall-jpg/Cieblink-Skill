# Cieblink Data Model — Grid Architecture

Cieblink is Armoires Trudeau's Excel-based online cabinet configurator, predating the new configurator being built to replace it. Its entire product catalog and pricing/option logic lives in `.xlsx` "grid" files exported to a folder tree such as `Exportation de Grilles\<Category>\` (e.g. `Bas` for base cabinets, `Recette` for the project-wide recipe). Each category folder contains:

- **`Produit.xlsx`** — the master catalog. One row per sellable "product" (a real cabinet, an accessory/structural part like a filler or plinth, or a virtual "recipe" product). Key columns: `Code` (matches the `Product Name` in Microvellum's XML export exactly), `Nom`/`Nom Anglais`, `Largeur`/`Hauteur`/`Profondeur` (catalog default dimensions, overridable per instance), and **`Grille Caractrestique`** (sic — a real typo in the source data, missing the "i") pointing to the grid file that governs that product's configurable options.
- **`Variables Globales.xlsx`** — a large (~450 rows in the Bas category) library of reusable named formulas shared across all grids in that category. See `pricing-formulas.md`.
- **`Grilles Caracteristiques\`** — one `.xlsx` per grid. Includes per-cabinet grids (named `0 - TRUDEAU - <code> - <year>.xlsx`) and shared sub-grids (materials catalogs, handle/hinge/drawer option grids, door-model catalogs, etc.) referenced *from* those per-cabinet grids.
- **`Images Caracteristiques\`** / **`Images produits\`** — thumbnail images referenced by filename from the Caractéristique/Produit sheets.

## Sheets inside a Grid file

Every grid `.xlsx` can contain up to eight sheets (not all grids have all of them):

| Sheet | Purpose |
|---|---|
| **Grille** | The decision matrix. Each row is one *valid combination* of choices across columns (categories) — this is where cross-dependencies live: picking a value in an earlier column restricts which values are legal in later columns/rows. For "master" grids (like the recipe grid), each column instead points to a *sub-grid file* or a self-contained category (see "Sub-grid recursion" below). |
| **Catégorie** | Per-column metadata. Row 4 declares each column's type: `TYPE CARACTERISTIQUE` (pick from a list, defined in this same file's Caractéristique sheet), `TYPE MANUELLE` (free text/monetary manual entry, no discrete list), or `TYPE SOUS-GRILLE` (this column's Grille-sheet values are actually *file names* of other grids to recurse into). Also carries visibility flags and English column labels. |
| **ORD Catégorie** | Ordering/sequencing info. Often empty. |
| **Groupe** | Collapses multiple raw characteristic values into a named group **for matrix-matching purposes, not primarily for pricing.** See "The Groupe mechanism" below — this was a real correction from the domain expert (James) and is easy to misread as "price bundling." |
| **Caractéristique** | The master answer list for every category in this grid. One row per selectable answer. See "The Caractéristique sheet" below — this is the most information-dense sheet and the one that carries Microvellum prompt pushes. |
| **Variables** | Grid-local named sub-formulas (often empty; most heavy lifting lives in the shared `Variables Globales.xlsx`). |
| **Formules** | Exactly one data row with five columns: `Formule de coût`, `Formule de prix`, `Formule de temps`, `Formule de surface`, `Formule de quantité`. `Formule de prix` is the customer-facing sell price formula for that grid — see `pricing-formulas.md`. |
| **Descriptions Personalisés** | Conditional FR/EN string-building formulas (`DescriptionFR`, `DescriptionEN`, `Prix`, `Quantite` columns) that generate human-readable order/spec descriptions — these become `NOTES_CIEBLINK` / `NOTES_RECETTE_CIEBLINK`-style free-text prompts in the Microvellum export. |

## Sub-grid recursion

A single cabinet grid does NOT contain everything about that cabinet in isolation. Its own `Catégorie` sheet marks several columns as `TYPE SOUS-GRILLE`, and the corresponding `Grille` sheet cells in those columns hold the **file name of another grid** (no extension, e.g. `0 - CHOIX MATERIEL CAISSON ESSENS - 2024`) to recurse into. A real cabinet grid (`0 - TRUDEAU - B 2P - 2024.xlsx`) was confirmed to reference 6 sub-grids this way: materials, handle groups, kick/base options, interior drawer options, cabinet modifications, and project classification. The **recipe grid** (`AT-RECETTE ESSENS-2026.xlsx`) uses the exact same mechanism at the project level — its `Grille` sheet's master categories (`GROUPE MATERIAUX`, `GROUPE POIGNE`, `GRILLE OPTIONS CP`, `GROUPE TIROIRS`, `CLASSIFICATION PROJET`) each point to a shared sub-grid file, except `CHARNIÈRES` (hinges) which is a `TYPE CARACTERISTIQUE` column resolved directly in that same file's own Caractéristique sheet.

Building a complete picture of "every option a given cabinet offers" therefore requires a **recursive BFS traversal**: start at the product's top-level grid (from `Produit.xlsx`), and for every `TYPE SOUS-GRILLE` column, collect the distinct file names referenced across all rows, then recurse into each of those files, and so on until no new files are discovered. This is exactly the traversal used to build `Microvellum_Prompts_Hierarchy.xlsx` — see `prompt-hierarchy.md`.

## The Groupe mechanism (corrected understanding)

The `Groupe` sheet is **not** primarily about bundling similarly-priced items together. Its real purpose is **many-to-one collapsing for `Grille`-matrix matching / conditional triggering**: a Groupe column lists every raw characteristic value that should be treated as equivalent for the purpose of deciding whether a *later* question/row appears. Example, confirmed from real data: the handle grid's `Groupe` sheet has a column "GROUPE DISTANCE PERCAGE 1" listing `96MM, 128MM, 160MM, ..., 320MM` — picking *any* one of those values satisfies that slot in the `Grille` matrix and is what triggers the drilling-distance question to appear at all. The dollar figure sometimes embedded in a group's label (e.g. `GROUPE-I - 35.00$`) is incidental — a cost tag riding along on the label — not the reason for the grouping. Applied more generally: a "grain group" would list every material with visible grain; picking any one of them triggers the grain-direction question, regardless of what each material costs.

## The Caractéristique sheet — full column reference

Standard columns (some grids have fewer, none seen with more than this):

```
NOM | NOM ANGLAIS | DESCRIPTION | CATÉGORIE | COÛT CARRÉ | COÛT FIXE | COÛT LINÉAIRE |
PRIX CARRÉ | PRIX FIXE | PRIX LINÉAIRE | MIN. HAUTEUR | MAX. HAUTEUR | MIN. LARGEUR |
MAX. LARGEUR | MIN. PROFONDEUR | MAX. PROFONDEUR | MÉTRIQUE | CODE | IMAGE DOSSIER |
NOM IMAGE | TAG ORD | TYPE ORD | STYLE ORD | VALEUR ORD | NOM ORD | DESCRIPTION ORD |
Alias Ciemetric | Catégorie Ciemetric | Prompt Param | Prompt Val
```

**⚠️ Column ambiguity trap**: there are TWO columns whose header contains "catégorie" — the real category column (`CATÉGORIE`, near the start) and `Catégorie Ciemetric` (near the end, an unrelated Ciemetric-integration field, usually blank). Any automated extraction matching on a loose "contains GORIE" pattern will silently pick up the wrong column for files that have both — anchor the match to the exact standalone header, not a substring.

### The six COÛT/PRIX fields are NOT fixed-meaning cost/price columns

This is a critical, easy-to-miss concept, confirmed with concrete evidence from the `MODÈLE LAMINÉ` category (`0 - CATALOGUE - LAMINE ESSENS 2026.xlsx`): `COÛT CARRÉ`, `COÛT FIXE`, `COÛT LINÉAIRE`, `PRIX CARRÉ`, `PRIX FIXE`, `PRIX LINÉAIRE` are six **generic numeric registers** attached to every characteristic row. Their actual meaning is defined *per category*, sometimes documented in that row's own `DESCRIPTION` field, sometimes only by convention:

- For `MODÈLE LAMINÉ`: `DESCRIPTION` literally spells out the legend: `CC=PRIX DE BASE / PC=PRIX AVEC >1 CARREAUX / CF=RIEN / PF=RIEN / CL=1 SI >1 CARREAUX DISP. / PL=1 SI PORTE VITRE DISP.` — i.e. `COÛT CARRÉ`/`PRIX CARRÉ` hold real base/glass prices, while `COÛT LINÉAIRE`/`PRIX LINÉAIRE` are **availability booleans repurposed as multipliers**, not costs at all.
- Confirmed with real numbers: door model `7087` (glass available) has `COÛT LINÉAIRE=1, PRIX LINÉAIRE=1`. Door models `7000` and `7224` (glass NOT offered) have `COÛT LINÉAIRE=10000, PRIX LINÉAIRE=10000` and `PRIX CARRÉ=0`. The downstream formula (`0-PRIX CARRE MODEL LAMINE-2025` in Variables Globales) multiplies by this field, so an unavailable combination doesn't get hidden — its computed price becomes deliberately astronomical (×10,000) to signal/block it, rather than the system having real availability/visibility logic for pricing.
- A *different* category, `COULEURS DE PORTES`, reuses `PRIX FIXE` for yet another unrelated purpose: some rows carry `DESCRIPTION: "PRIX FIXE = GRAIN"`, meaning that field is a grain-direction flag for those specific rows, not a price. Other rows in the same category have a `PRIX FIXE` value with no such note — you have to already know the local convention.

**Practical implication for the new configurator**: never build a schema that treats these six columns as strongly-typed cost/price fields. Treat them as opaque named slots, resolved only through whichever formula (in `Variables Globales.xlsx` or the grid's own `Formules`) actually reads them by name — and treat a `DESCRIPTION` override note as part of the data model, not a comment.

## Prompt Param / Prompt Val — the Microvellum bridge

Two trailing columns on the Caractéristique sheet, `Prompt Param` and `Prompt Val`, are what actually gets pushed into the Microvellum XML export. A single characteristic row can push **one or more** prompts — values are comma-separated and positionally paired:

| NOM (selected answer) | Prompt Param | Prompt Val |
|---|---|---|
| AUCUNE POIGNÉE | `QUANTITÉ_POIGNÉE_PORTE` | `=1-1` |
| 3 (a quantity answer) | `QUANTITÉ_POIGNÉE_PORTE` | `3` |
| FINGERGRIP MELAMINE | `QUANTITÉ_POIGNÉE_PORTE,MAT_FINGERGRIP` | `Fingergrip,Melamine` |

Note the `=1-1` value — some prompt values are passed through as literal formula-strings rather than resolved numbers (this evaluates to 0 downstream); this convention recurs throughout the real XML export (`OPTECLAIR`, `GRAIN_HORIZONTAL`, `SEPHAUT`, etc. all use `=1-1` when the feature is off).

**Extraction rule for anything downstream (docs, tooling, the new configurator's own export)**: only characteristics with a *non-blank* `Prompt Param` actually matter for the Microvellum integration — everything else is Cieblink-internal UI/pricing bookkeeping with no corresponding Microvellum effect. See `prompt-hierarchy.md` for the full extracted list.

## PacKage.cie

The `PacKage.cie` file sitting alongside each category's export is simply a large (~500MB) zip archive bundling the entire category's export (`Produit.xlsx`, all grid files, images) — not an additional data source, just a convenience bundle of what's already unpacked alongside it.
