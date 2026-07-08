# Cieblink Pricing Formulas

## The universal price template

Every product grid's `Formules` sheet has a `Formule de prix` cell. Across every cabinet grid checked (`B 2P`, `B 3TA` drawer cabinet, `BCA 1P` corner, `BECM 2P` sink corner), the formula follows the **exact same five-term template** — only the specific ingredient variables change per cabinet shape:

```
PRIX = (Σ Coût Caisson terms) × [0-PROFIT CAISSON 2024]
     + (Σ Coût Accessoires terms) × [0-PROFIT ACCESOIRES 2024]
     + Prix Porte/Façade (shape-specific)
     + [0-PRIX OPTIONS COTE - 2026]                      ← extra line: finished-side option cost
     + [VALEUR - PRIX (+/-)]                             ← manual "Ajustements de prix", pulled from the
                                                             recipe-level MARGE DE PROFIT grid's adjustment field
     + (0 × deprecated-variant-placeholder)               ← inert dead code, see "Dead-code parking" below
```

### Profit multipliers (both confirmed against real classification data)

- **`0-PROFIT CAISSON 2024`** = `(1 + [PRIX CARRÉ-CLASSIFICATION]/100) × (1 + [PRIX FIXE-CLASSIFICATION]/100) × (1 + [PRIX LINÉAIRE-CLASSIFICATION]/100)`. In practice only `PRIX FIXE-CLASSIFICATION` is populated for the classification characteristics that exist today, so this simplifies to `1 + value/100`. Confirmed exact matches: Prix Usine (`PRIX FIXE=145`) → multiplier `2.45`; Prix Détail Suggéré (`PRIX FIXE=215`) → multiplier `3.15`.
- **`0-PROFIT ACCESOIRES 2024`** = flat `1.6` (a +60% markup constant, not a formula).
- Both multipliers are looked up from the **Classification** characteristic, which is a recipe-level (project-wide) choice, not per-cabinet — hence "(Classification dans recette)" in any diagram of this.

### What varies per cabinet shape (confirmed across 4 grids)

| | Labor tier variable | Melamine cost variable | Door/façade price variable |
|---|---|---|---|
| B 2P (plain 2-door) | `MD BAS MIN` | `MELA BAS INT/EXT` | `0-PRIX PORTE B 2P` |
| B 3TA (3 drawers) | `MD BAS MIN` | `MELA BAS INT/EXT` | 3× `0-PRIX FACADE TIROIR` (per drawer height) |
| BCA 1P (corner) | `MD BAS ELEVE` (higher — corners take longer) | `MELA BCA INT/EXT` | `0-PRIX PORTES BCA` |
| BECM 2P (sink corner) | `MD BAS MOYEN` | `MELA BCM INT/EXT` | `0-PRIX PORTES BCM 1P` *(name inconsistency — variable literally says "1P" despite being a 2-door product; likely copy-pasted and never renamed — verify before trusting the label over the actual formula behavior)* |

Accessoires composition also varies by shape: plain doors get handles+hinges; corner cabinets add a **Lazy Susan hardware cost** (`COUT UNITAIRE PENTURE LAZY SUSAN`, filed oddly under the "PENTURE"/hinge cost family despite not being a hinge); drawer cabinets add per-drawer box cost (`0-COUT TIROIR-2024`) and per-section option slots.

### Accessoires cost has no central formula

There is no single "accessory cost" function in `Variables Globales.xlsx`. Hardware costs (handles, hinges, lazy susan, slides) are pulled straight from each option grid's own `COÛT FIXE`/`COÛT CARRÉ` columns **by name** (e.g. `[0-PRIX POIGNÉES SECT 1 2024]` looks up whichever handle group was picked in that grid's own Caractéristique sheet), then everything gets summed and the single `×1.6` is applied at the very end, in the top-level `Formule de prix`.

### Dead-code parking convention

Every grid's `Formule de prix` ends with a term like:
```
+ (0 × ([XXX-COUT MELA BAS EXT 2024] + [YYY-PRIX PORTE B 2P - 2024]))
```
Deprecated or experimental cost/price variants (prefixed `XXX-`, `YYY-`, `ZZZ-`, `WWW-` in `Variables Globales.xlsx`) are kept wired into the live formula, multiplied by zero so they contribute nothing to the actual price — rather than being deleted. Whoever maintains this library can reactivate an old pricing basis by flipping that `0` to `1`. **Do not mistake these for dead references to clean up** — they are intentionally preserved.

### Two parallel, only loosely-reconciled variable families

`Formule de coût` (first column of the Formules sheet, used for internal COGS/costing) references an **older, non-prefixed variable set** (`COUT MELAMINE CAISSON BAS INTERIEUR`, `COUT MAIN DOEUVRE BAS REGULIER`, `COUT UNITAIRE PENTURE`). `Formule de prix` (what the customer actually pays) references the **rebuilt `0-`-prefixed 2024/2025 variable set** (`0-COUT MELA BAS INT 2024`, `0-COUT MD BAS MIN 2024`). These are structurally similar (same geometric formulas) but are literally different variables — internal cost tracking and the actual price charged have quietly diverged into two separate systems that happen to look alike. Don't assume changing one updates the other.

## `Variables Globales.xlsx` — what's actually in there

A ~450-row library of named formulas shared across every grid in a category (e.g. `Bas`). Fully catalogued; every row falls into one of these buckets — there is no other kind of content in this file:

1. **Shape-specific melamine/surface cost formulas** — the large majority of rows. Pattern: `(surface-area expression using [LARGEUR/HAUTEUR/PROFONDEUR PRODUIT]) × material-cost-variable`, repeated per cabinet-corner-shape variant (`BAS`, `HAUT`, `GM`, `BCA`, `BCM`, `HCA`, `HCM`, `BMO`, `BCD`, `HCD`, panel, filler, plinthe, dome, pilastre, etc.) — each with `INT`/`EXT` (interior/exterior) and often a `-2024`/`-2025`/`-2026` vintage suffix as the library evolved, plus a parallel `XXX-`/`ZZZ-` dead/experimental variant for many of them (paintshop-finish alternative costing, currently inert — see dead-code parking above).
2. **Master material cost resolvers** — `0-COUT MAT EXT - 2025` and `0-COUT MAT INT` are the two central formulas every shape-specific formula ultimately calls into; they branch on `[CODE - COLLECTION]` (BOISMDF/1800/7000/SYNTHETIQUE/SLAB/ARCHITECTURA/ESSENTIEL/LAMINÉ/NEOLAQUE) to resolve the actual per-square-foot material cost for whatever door/finish collection was chosen.
3. **Door pricing** — two independent systems coexist: `0-PRIX PORTES AU PI2-TEST` / `0-PRIX PORTES AU PI2-SANS VITRE` (current, keyed on `[CODE - COLLECTION]`, branches SLAB vs named-model pricing) and the older `PRIX PORTES AU PI2` (keyed on `[CODE - FOURNISSEURS DE PORTES]` — door supplier). For SLAB-style models, price is computed like the cabinet body (material cost × loss factor × profit multipliers); for named models, price comes from a pre-set selling price per square foot for that model (`[VARIABLE - 0-PRIX CARRE MODEL <COLLECTION> - 2025]`).
4. **Drawer costs** — `COUT TIROIR PETIT/MOYEN/HAUT/LINGERIE`, `0-COUT TIROIR-2024`, `0-COUT TIROIR FACADE-2025` — all branch on `[NOM - MODELE TIROIRS]` (slide brand: AVT Antracite/Blanc(+LED)/N-A/Blum Legrabox/Blum Tandem/Melamine), each with its own base cost + surface-based add-on.
5. **Hinge/hardware unit costs** — `COUT UNITAIRE PENTURE`, `..._110/_155/_45/_COIN MORT/_LAZY SUSAN` variants.
6. **Labor cost constants** — `COUT MAIN DOEUVRE`/`COUT MD ...` family, always `(minutes/60) × hourly_rate`, tiered by complexity (`REGULIER`/`MOYEN`/`ELEVE`/`MIN`) and hourly rate (40/45/55/65/75 depending on task and era).
7. **Option costs** — `0-PRIX OPTION 1-5-2025`, `0-PRIX OPTION POUBELLE/COMPOST/COUVERCLE`.
8. **The two profit multipliers and two loss factors** — `0-PROFIT CAISSON 2024`, `0-PROFIT ACCESOIRES 2024` (documented above), `0-PERTE MEL COULEUR-2025` (=1.4), `0-PERTE MEL BLANC-2025` (=1.3) — material waste/loss multipliers applied to melamine costs.
9. **`Commentaire`/`DESC`-prefixed string builders** — not cost formulas at all; these generate the human-readable order notes that end up as `NOTES_CIEBLINK`/`NOTES_RECETTE_CIEBLINK` prompt values in the Microvellum export (see `xml-export.md`).

## The `MARGE DE PROFIT` grid (recipe-level, classification/adjustment)

`0 - MARGE DE PROFIT NOTES AJUSTEMENT 2025.xlsx` is the recipe-level grid that supplies the `CLASSIFICATION` characteristic (Prix Usine / Designer & Contracteur Affiliée / Prix Détail Suggéré / Clef en Main — read via `PRIX FIXE-CLASSIFICATION` as described above) plus a manual **price adjustment** mechanism: `AJUSTEMENT DE PRIX` (OUI/NON) gates a free-form `PRIX (+/-)` dollar value and a `NOTES AJUSTEMENTS` text field — this is the literal source of `[VALEUR - PRIX (+/-)]` in every cabinet's final price formula. The same grid also bundles `GROUPE TIROIRS` (points to the shared drawer-option sub-grid) and `OPTIONS COTÉS` (base type: `AU SOL`/`NIVELEURS`/`AU SOL/NIVELEURS`) — confirming that a single grid can carry several only-loosely-related "global" categories as long as they're all recipe-level choices.
