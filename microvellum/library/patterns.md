# Real formula patterns from Michael's library

These are actual formulas extracted from `--B 1P Prototype Old.CUTX`. Use them as templates and reference points when writing new formulas.

## Visibility patterns

### Hide when both conditions true
```
IF(AND(Caisson_Hotte, Caisson_de_Haut), 0, 1)
```
*From `Hotte Dessous` row.* Returns 0 (hide) if both caisson flags are set; otherwise 1 (show).

### Show only when a master switch is on
```
IF([1]!Construction_de_Dos_Annexe=1, 1, 0)
```
*From `Dos_Rainuré_Annexe`.* Show this prompt only if the parent library says rear-construction-annex mode is 1.

### Show with multi-condition AND
```
IF(AND(trouhottecentre<>1, Caisson_Hotte, Caisson_de_Haut, hottencastre), 0, 1)
```
*From `Distance du Devant`.* Hide only when ALL conditions: not centered + caisson hotte + caisson haut + encastré.

## Validation message patterns

### Empty when OK, warning text otherwise
```
IF(ISNUMBER(SEARCH("OK", validation_sense_porte)), "", "ATTENTION Revalider le sense de penturage de porte")
```
The visible prompt is empty string when OK, shows warning otherwise. `SEARCH` returns the position number if "OK" is in the validation string.

### Complex multi-step validation
```
IF(Nombre_de_Section=1,
   IF(OR(
      AND(VHLOOKUP(Section_1_Choix_de_Section, "Penturage", [1]!LookUpTableTypedeSection, 1, 1, FALSE, FALSE, FALSE)="L", Porte_Penturée_Gauche=1),
      AND(Porte_Penturée_Droite=1, VHLOOKUP(Section_1_Choix_de_Section, "Penturage", [1]!LookUpTableTypedeSection, 1, 1, FALSE, FALSE, FALSE)="R"),
      AND(Porte_Double=1, VHLOOKUP(...)="D")
   ), "OK", "ERROR"),
   ...)
```
Pattern: VHLOOKUP fetches the expected hinging type from the lookup table, AND it against the user's selection, OR multiple cases together, return "OK" or "ERROR".

## Dimension calculation patterns

### Lookup-based default with bath variant
```
VLOOKUP(Type_de_Caisson, [1]!LookUpTableHauteurCaisson, IF(Caisson_de_Salle_de_Bain, 3, 2), FALSE)
```
The column index switches between regular (col 2) and bathroom (col 3) variants of the lookup table.

### System-variable calculation with adjustments
```
VLOOKUP(Type_de_Caisson, [1]!LookUpTableHauteurCaisson, IF(Caisson_de_Salle_de_Bain,3,2), FALSE)
- IF(AND(Caisson_de_Haut=0, Type_de_Base="Suspendu"), Hauteur_Coup_de_Pied, 0)
```
This is `Height` (system variable). Default from lookup, minus toe-kick if base + suspended.

### Door height with auto/manual mode
```
IF(Section_Calcul_Automatique=1,
   IF(Section_1_Type_de_Section="Ouvert",
      Section_1_Hauteur_Ouverture + Épaisseur_Total_Fond - Retrait_de_Porte_du_Bas - IF(Nombre_de_Section=1, Retrait_de_Porte_du_Haut, Section_1_Retrait_de_Porte_du_Haut),
      Calcul_Reste_Section),
   IF(Section_1_Type_de_Section="Porte",
      Section_1_Hauteur_Porte + IF(Section_1_Quantité_de_Tiroir=0.1, Section_1_Hauteur_Façade_1 + IF(Ajout_Face_Frame, ...), 0),
      ...))
```
Two-mode prompt: auto-calculated vs. manual. Branches by section type ("Ouvert", "Porte", "Tiroir").

## Cumulative-across-sections pattern

```
IF(Nombre_de_Section>=2,
   IF(Section_2_Type_de_Section<>"Ouvert", Section_2_Retrait_de_Porte_du_Bas, 0)
   + IF(Section_1_Type_de_Section<>"Ouvert", Section_1_Retrait_de_Porte_du_Haut,
        IF(Section_2_Type_de_Section="Ouvert", Épaisseur_Séparateur_S1H, 0)),
   0)
+ IF(Nombre_de_Section>=3,
   IF(Section_3_Type_de_Section<>"Ouvert", Section_3_Retrait_de_Porte_du_Bas, 0)
   + IF(Section_2_Type_de_Section<>"Ouvert", Section_2_Retrait_de_Porte_du_Haut, ...),
   0)
+ ... (repeat for sections 4, 5, 6)
```
Each section's contribution is gated by `Nombre_de_Section>=X`. Inside, the section's own type determines what to add.

## String building patterns

### Cabinet name from section choices
```
Début_ProductName & Option_ProductName & " " & S1_ProductName
& IF(Nombre_de_Section>=2, " "&S2_ProductName, "")
& IF(Nombre_de_Section>=3, " "&S3_ProductName, "")
& IF(Nombre_de_Section>=4, " "&S4_ProductName, "")
& IF(Nombre_de_Section>=5, " "&S5_ProductName, "")
& IF(Nombre_de_Section>=6, " "&S6_ProductName, "")
& Fin_ProductName
```
Concatenates a final product name like "Bas 1P Standard". Each section appends conditionally on `Nombre_de_Section`.

### Comment block (HTML-formatted)
```
IF(typeclair="Aucun", "",
   IF(typeclair="LED Strip",
      typeclair
      & IF(ledposition="Centre", " Centré", " a "&distdos&" du dos")
      & "<br>"
      & "Reinures: "&lrgreinure
      & "<br>" & "..."
   ))
```
Used in `Commentaire_*` variables. `<br>` tags break lines in Microvellum's report rendering.

## Encoding compound values with `delimitedstring`

```
delimitedstring("|", "Calculateur",
   Height - Hauteur_Coup_de_Pied - IF(INDIRECT("Type_de_Section_"&Nombre_de_Section)="Ouvert", Retrait_de_Porte_du_Haut, Retrait_de_Porte_du_Haut + Hauteur_Valence_Haut) - IF(Type_de_Section_1="Ouvert", Retrait_de_Porte_du_Bas, Retrait_de_Porte_du_Bas + Hauteur_Valence_Bas),
   Total_Gap / Qte_Total_Gap)
```
Pipe-delimited string passed to a downstream component (e.g., a Calculator subassembly that expects "type|param1|param2").

## Lookup-driven dropdown source

In **Control Type Data** column for a combo prompt:
```
RANGETOSTRING([1]!LookUpTableTypedeSection, ",", TRUE)
```
The dropdown options are auto-populated from the master lookup table, comma-delimited.

## Combinatorial pattern (mutually exclusive flags)

When checking "is this any kind of corner cabinet":
```
Caisson_de_Coin
+ Caisson_de_Coin_Dos_Diagonal
+ Caisson_de_Coin_2_Sections
+ Caisson_de_Coin_Diagonal
+ Caisson_de_Coin_Diagonal_Dos_Diagonal = 1
```
Sums booleans (each is 0 or 1). If exactly one is set, the sum equals 1. Used in:
```
IF(Caisson_de_Coin + Caisson_de_Coin_Dos_Diagonal + ... = 1,
   IF(Caisson_de_Haut, [1]!Défaut_Largeur_Caisson_Haut_Coin, [1]!Défaut_Largeur_Caisson_Bas_Coin),
   VHLOOKUP(...))
```

## "Don't show this on the cutlist" pattern

For HardwareParts/CutParts that should sometimes be excluded:
- The **quantity** column gets a formula that returns 0 when the part shouldn't appear: `IF(condition, normal_qty, 0)`.
- Microvellum skips parts with qty=0 in the output.

## "Conditional product name" in Subassemblies

```
IF(Caisson_de_Coin_2_Sections, "Rien ", "Bâti ") & [1]!VersionVitrée
```
The subassembly name itself can be a formula. "Rien " (nothing) effectively makes it an empty subassembly when the condition matches.
