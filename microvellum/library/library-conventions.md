# Armoires Trudeau — Microvellum library conventions

Extracted from analyzing `--B 1P Prototype Old.CUTX` (1268 prompts, 910 formulas, 179 external library references). This is Michael's actual library.

## Variable naming rules

### Language: French
All custom variables are in French. English is reserved for system variables (`Width`, `Height`, `Depth`, `Quantity`).

### Style: snake_case with accents
- `Section_1_Hauteur_Porte` ✓
- `Type_de_Caisson` ✓
- `Épaisseur_Dessus` ✓ (accents preserved in variable names)
- `Côté_Fini_Gauche` ✓

### Legacy: spaces tolerated
Older variables sometimes use spaces:
- `Hotte Dessous`
- `Profondeur Trou Hotte`
- `Largeur Trou Hotte`

These work but new variables should use underscores.

### Legacy lowercase
A handful of old variables are all-lowercase:
- `cpflush` (coup-de-pied flush)
- `hottencastre` (hotte encastrée)
- `intfini` (intérieur fini)
- `notes_cieblink`, `ledposition`, `distdos`, `lrgreinure`, `typeclair`

Don't create new variables in this style — use `Variable_Name`.

## Top namespace prefixes (by frequency)

| Prefix | # vars | Meaning |
|---|---|---|
| `Section_` | 500+ | Per-section settings (sections 1-6) |
| `Commentaire_` | 53 | Generated comment strings (logged to HardwareParts/CutParts) |
| `Épaisseur_` | 50 | Thickness dimensions |
| `Largeur_` | 48 | Width dimensions |
| `Matériau_` | 46 | Material selections |
| `Profondeur_` | 29 | Depth dimensions |
| `Hauteur_` | 25 | Height dimensions |
| `Retrait_` | 24 | Setbacks/recesses |
| `Machinage_` | 22 | Machining/CNC operations |
| `Calcul_` | 20 | Internal calculated values |
| `Type_` | 19 | Type selectors (string values) |
| `Option_` | 19 | Option flags |
| `Caisson_` | 14 | Cabinet body identifiers |
| `Placage_` | 13 | Veneer/edge banding |
| `Côté_` | 12 | Side panels |
| `Dos_` | 12 | Back panels |
| `Trou_`, `Encoche_` | 11 each | Holes/notches |
| `Ajout_`, `Filler_` | 8 each | Optional additions |

## Cabinet type system

The cabinet type is determined by mutually-exclusive booleans (control type 2 = checkbox, value 0/1):

### Body type (one true)
- `Caisson_de_Bas` — base cabinet
- `Caisson_de_Haut` — wall/upper cabinet
- `Caisson_de_GM` — grand-meuble (tall/pantry cabinet)

### Variants (one or none)
- `Caisson_Standard` (default rectangular)
- `Caisson_Évier` (sink cabinet)
- `Caisson_Hotte` (range hood)
- `Caisson_de_Haut_de_Frigo` (over-fridge cabinet)
- `Caisson_de_Salle_de_Bain` (bathroom — affects lookup column index!)

### Corner variants (one or none)
- `Caisson_de_Coin`
- `Caisson_de_Coin_Dos_Diagonal`
- `Caisson_de_Coin_2_Sections`
- `Caisson_de_Coin_Diagonal`
- `Caisson_de_Coin_Diagonal_Dos_Diagonal`

### Derived string: `Type_de_Caisson`
Calculated as:
```
IF(Caisson_de_Bas=1,"Bas",IF(Caisson_de_Haut=1,"Haut","GM"))
```
Used as the lookup key in many `VLOOKUP(Type_de_Caisson, [1]!LookUpTable*, ...)` calls.

## Sections architecture

A cabinet has 1-6 vertical sections. Each section is independent.

### Master controls
- `Nombre_de_Section` — count of sections (1-6)
- `Section_Calcul_Automatique` — when 1, section heights auto-distribute; when 0, user defines manually

### Per-section variables (X = 1 to 6)
- `Section_X_Type_de_Section` — string: "Porte", "Tiroir", "Ouvert", "Verre", etc.
- `Section_X_Choix_de_Section` — refined option, e.g., "Porte Penturée Gauche", "Porte Double 1 Tiroir"
- `Section_X_Hauteur_Section` — section height (calculated or manual)
- `Section_X_Hauteur_Ouverture` — internal opening height
- `Section_X_Hauteur_Porte` — door height
- `Section_X_Quantité_de_Tiroir` — drawer count in section
- `Section_X_Retrait_de_Porte_du_Bas` / `_du_Haut` — door setbacks
- `Section_X_Poignée_*` — handle settings
- `Section_X_Import_Tiroir_Intérieur` — drawer-interior import flag
- ...and ~80+ more per-section variables

### The dynamic-section pattern
To handle the variable section count (1 to 6) without writing 6 cases per formula, use `INDIRECT`:
```
INDIRECT("Section_"&Nombre_de_Section&"_Type_de_Section")
```
This is the single most important pattern in Michael's library.

Cumulative formulas across sections still use explicit cases (because each section adds to the total):
```
IF(Nombre_de_Section>=2, Section_2_value, 0)
+ IF(Nombre_de_Section>=3, Section_3_value, 0)
+ ...
+ IF(Nombre_de_Section>=6, Section_6_value, 0)
```

## Lookup tables (most-referenced)

These come from the master library `[1]!`:
- `[1]!LookUpTableTypedeSection` — section type/penturage info, accessed via VHLOOKUP
- `[1]!LookUpTableHauteurCaisson` — default cabinet heights by type
- `[1]!LookUpTableProfondeurCaisson` — default cabinet depths by type
- `[1]!LookUpTableTypedeCoulisse` — drawer slide types
- `[1]!Table_Profondeur_Tiroir` — drawer depth lookup
- `[1]!Table_Calcul_Profondeur` — depth calculation table
- `[1]!Table_Fingergrip` — fingergrip dimensions

Local tables (in this product):
- `Table_Profondeur_Tiroir`
- `Table_Calcul_Profondeur`
- `Table_Fingergrip`

## Units convention

- **Inches (fractional)** — primary working unit (e.g., 9.875)
- `[1]!Unité` — unit toggle (0 = inches, !=0 = mm)
- Formulas often dual-encode: `IF([1]!Unité=0, inches_value, mm_value)`

## Validation messages

The library uses a "validation prompt" pattern: a hidden prompt that returns either an empty string `""` (valid) or a warning message. Then a visible "ATTENTION" prompt displays the message conditionally.

Example:
- Hidden: `validation_sense_porte` — returns "OK" or "ERROR" based on logic
- Visible: `IF(ISNUMBER(SEARCH("OK",validation_sense_porte)), "", "ATTENTION Revalider le sense de penturage de porte")`

## Comment generation pattern

Variables prefixed `Commentaire_*` build human-readable strings logging cabinet decisions. Used downstream in HardwareParts/CutParts to print on labels or shop drawings.

```
Commentaire_Eclairage_Dessous = IF(typeclair="Aucun","",
    IF(typeclair="LED Strip", typeclair&IF(ledposition="Centre"," Centré"," a "&distdos&" du dos")&"<br>"&"Reinures: "&lrgreinure&"...", ...))
```

Note the `<br>` tags — output is HTML-formatted for Microvellum's label/report engine.

## "Binary multiply" trick

Instead of `IF(checkbox=1, X, 0)`, write `checkbox * X`. Cleaner for accumulated dimensions where many optional offsets sum together.

Example:
```
Width
- Ajout_Face_Frame * Épaisseur_Face_Frame
- Ajout_Coin_Mort_Gauche * Largeur_Coin_Mort
- Ajout_Coin_Mort_Droit * Largeur_Coin_Mort
```
Cleaner than 3 nested IFs.
