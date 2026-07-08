# Client Rules vs. Workshop Rules

When designing the new configurator (Cieblink's eventual replacement), the central architectural question is: **what information must come from the client-facing configurator, and what does Microvellum already know how to compute on its own?** James's own terms: **"Client Rules"** (must come from Cieblink/the new configurator) vs. **"Workshop Rules"** (Microvellum-internal, never supplied externally).

## The precise architectural mapping (corrected by James)

- A Microvellum **Specification Group** bundles multiple files: CUTX product library files, hardware files, material files, door wizard, project wizard, etc.
- The **Project Wizard file** is the specific component *within* a Specification Group that actually receives externally-pushed prompt values — not the Specification Group as a whole.
- When a new project is created in Microvellum, the **Library Specification Group** is cloned into a **Project Specification Group** (a per-project copy).
- Cieblink's **Recette** (recipe) maps to this **Project Specification Group** — its recipe-level prompt values land in that project copy's **Project Wizard file**. See `xml-export.md`.
- This lines up with Microvellum's own documented distinction (`../kb/31-engineering.md`, Specification Groups section): **Global Variables** (library-wide, rarely changed — construction method, machining setup) vs. **Project Wizard Variables** (change project to project — material selections, door styles). **Global Variables = Workshop Rules. Project Wizard = Client Rules.**

## Client Rules — confirmed, exhaustive (from the real prompt extraction, see `prompt-hierarchy.md`)

**Not a prompt at all, but still Cieblink-sourced** (base XML fields, not `Prompt` entries):
- Cabinet structural type, section count, insertion types — encoded in the **Product Code** itself (`B`=Bas, `2P`=2 Portes, `3T`=3 Tiroirs, etc.). Matches Microvellum's own `ProductCode`-driven type/subtype resolution (`../kb/31-engineering.md`) and `Type_de_Caisson` derivation (`../library/library-conventions.md`).
- **`Height`/`Width`/`Depth`** — reserved-position system prompts on both sides (see `xml-export.md`).

**Everything else, organized by domain** (every entry below is a real category name confirmed in the extraction):

| Domain | Categories |
|---|---|
| Finished-side / exposure | `CHOIX COTÉS FINI`, `CHOIX DE LA PROFONDEUR DES COTÉS`, `MUR VS ILOT`, `COUP DE PIED`, `CP DEVANT`/`DOS`/`DROIT`/`GAUCHE` |
| Door/drawer orientation & hardware | `SENS D OUVERTURE PORTE`, `ORIENTATION POIGNÉE`, `HAUTEUR POIGNÉE FACADE`, `TYPE POIGNÉE` (+ per-section/tiroir variants), `STYLE POIGNÉE 1/2/3`, `STYLE FINGERGRIP`, `QNT. TYPE DE POIGNÉES`, `DISTANCE DE PERCAGE 1/2/3`, `CHARNIÈRES` |
| Material/color/finish (recipe-level) | `COLLECTION`, `COULEURS DE PORTES`, `COULEUR INTÉRIEUR DE CAISSON`, `COULEUR INT TIROIR`, `COULEURS EXTERIEUR DE CAISSON`, `ESSENCE`, `GRAIN`, `MODÈLE 1800/7000/ESSENTIEL/LAMINÉ/NEOLAQUE/SYNTHÉTIQUE`, `COULEUR SYNTHÉTIQUE`, `CLASSIFICATION` (pricing tier) |
| Drawer/interior config | `MODELE TIROIRS`, `OPTION 1/2/3/4(BAS)`, `OPTION TIROIR DROIT/GAUCHE 1-4`, `QNT. TIROIRS INTÉRIEUR - B1T/B2T/BE/BP/BPOU`, `QNT. TCI SECTION1(BAS)`, `AVEC TABLETTES AJUSTABLES?`, `QUANTITÉ DIVISEURS` |
| Specialty options | `OPTION POUBELLE`/`COMPOST`/`COUVERCLE`, `OPTIONS SECTION OUVERT`, `OPTIONS COTÉS` (base type), `TYPE CACHE SIPHON`/`COULEUR CACHE SIPHON`/`GRILLE OPTION CACHE SIPHON`, `LARGEUR PANNEAU COIN MORT` (a real client-set dimension, not auto-computed), `PORTES JOINTÉES` (+`-2`), `MODIFICATION 1`, `STYLE TAILLE FACADES` |

**Nuance**: not everything dimensional is workshop-only. `RETRAIT_COUP_DE_PIED`/`HAUTEUR_COUP_DE_PIED` (kick setback/height) ARE client-set prompts, meaning this library exposes them as Project Wizard overrides on top of whatever Global default exists. The line is whichever specific variables *this* library's author chose to expose, not a universal rule about what "sounds like" workshop data.

## Workshop Rules — confirmed via the actual CUTX/library structure (`../library/*.md`, `../kb/31-engineering.md`)

None of the following appear anywhere in the 213-category Cieblink extraction — confirming they're computed inside the CUTX's own Prompts-tab formulas, driven by lookup tables, not supplied externally:

- **Gaps/reveals**: `Retrait_de_Porte_du_Bas`/`_du_Haut` (door setbacks), `Total_Gap`/`Qte_Total_Gap` — computed per-section via formulas referencing `[1]!LookUpTableTypedeSection` and the Global Variables "Drawers/Rollouts → Formulas/Legacy" tab (drawer top/middle/bottom gap settings).
- **Machining/joinery**: `Machinage_*` (CNC operations), `Trou_`/`Encoche_` (holes/notches), hinge-cup boring dimensions, shelf-pin line-boring pattern (32mm system spacing — count of shelves is a client rule via `QUANTITÉ DIVISEURS`, but hole positions aren't), drawer-slide mounting geometry (slide *model* is a client rule via `MODELE TIROIRS`; exact mounting math isn't).
- **Structural derivation**: `Caisson_de_Bas`/`Caisson_de_Haut`/`Caisson_de_GM` and corner-variant booleans, `Type_de_Caisson` derivation, `Section_X_*` internal variables (500+ of them) computed from `Nombre_de_Section` + section type choices.
- **Production/manufacturing** (a separate layer again, downstream of the CUTX formulas): nesting/sawing optimization, processing-station/tool-file assignment, G-code generation, scrap management — pure shop-floor logistics via the Processing Center, with zero connection to Cieblink or even to the CUTX's own formulas.

## The three-layer picture

```
Cieblink (Client Rules)  →  CUTX Prompts-tab formulas (Design Rules, "Workshop Rules" proper)  →  Processing Center (Production)
     product code +              consume prompt values from                                          nesting, G-code,
     dimensions +                 ProductsPrompts (EAV table) to                                      tool assignment —
     ~213 prompt values            compute gaps/machining/cut geometry                                 zero client input
```
