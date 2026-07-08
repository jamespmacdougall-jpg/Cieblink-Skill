# Microvellum — Exporter et transférer une bibliothèque

Sources : community.microvellum.com, DuckWorksMW.com, Microvellum University.

---

## Deux niveaux d'export

| Niveau | Quand l'utiliser | Ce que ça inclut |
|---|---|---|
| **Produit unique (.CUTX)** | Partager un produit isolé | Seulement ce produit |
| **Bibliothèque complète** | Changer de machine, backup, sandbox | Produits, sous-assemblages, matériaux, spec groups, rapports, stations d'usinage |

---

## Export d'un produit unique

Dans Microvellum, un produit peut être exporté / importé via :

**Toolbox → Database Management → onglet Products**

Sélectionner le produit → bouton **Transfer** (Export).

Pour importer sur une autre machine : même chemin, choisir le fichier exporté.

Ressource vidéo officielle : *Importing/Exporting a Product* — Microvellum University.

---

## Export de bibliothèque complète — méthode standard

**Menu : Toolbox → Utilities → Database Management → onglet Libraries**

1. Sélectionner la bibliothèque à exporter
2. Choisir le dossier de destination (ou laisser le défaut)
3. Options importantes :
   - ✅ **"Zip Exported Items"** — compresse en ZIP pour le transfert
   - ✅ **"Transfer All Hardware Drawings"** — inclut les graphiques hardware (évite des erreurs à l'import)
4. Cliquer **Transfer** puis **OK**

**Format produit :** fichier `.sdf` (SQL Server Compact Edition) — contient tous les produits, matériaux, spec groups.

⚠️ **Limite :** cette méthode standard peut bloquer au-delà de ~4 Go. Pour les grosses bibliothèques, voir la méthode DuckWorks ci-dessous.

---

## Export complet de configuration — méthode DuckWorks (recommandée pour gros volumes)

Procédure en 6 étapes pour contourner la limite de 4 Go :

1. **Copier le dossier data** — `Help → Browse to Factory Data` → copier sur le bureau
2. **Créer une structure de dossiers** — dossier principal + sous-dossier `Database Exports`
3. **Exporter la base de données** — Database Management → sauvegarder en SDF (exclure orders et projets si pas nécessaires)
4. **Backup des Spec Groups** — copier tous les fichiers spec group via Database Explorer
5. **Exporter le Factory Workbook** — Workbook Designer → sauvegarder `factory.xls`
6. **Compresser et transmettre** — ZIP du dossier complet → WeTransfer ou équivalent

---

## Import sur une nouvelle machine

1. Préparer une configuration de base (ex. DuckWorks Starter Configuration)
2. Copier les dossiers :
   - Clipboard
   - Drawing Templates
   - Graphics
   - Database Exports
3. Ouvrir Microvellum → dupliquer la configuration de base
4. Database Management → importer dans cet ordre :
   - Bibliothèque (records)
   - Produits
   - Sous-assemblages
   - Matériaux
   - Rapports
   - Stations d'usinage
5. Remplacer le Factory Workbook manuellement (via SQL CE Viewer)
6. Ajouter les fichiers Spec Group (drag into Database Explorer)
7. **Redémarrer Microvellum** entre chaque gros import pour éviter les conflits
8. Créer un projet test pour valider

⚠️ **Vérifier les Link IDs** dans SQL CE Viewer — des conflits de Link ID peuvent causer des doublons silencieux.

---

## Backup — bonnes pratiques

- **Avant toute mise à jour** : copier le dossier data complet
  - Chemin typique : `C:\Users\[user]\AppData\Local\Microvellum\Common Microvellum Data\[NomBiblio]\`
  - Raccourci : `Help → Browse to Microvellum Data`
- **Library Update Utility** : crée automatiquement un backup avant chaque mise à jour Microvellum
- Pour SQL Server : utiliser SSMS pour des backups natifs `.bak`

---

## Formats de fichiers

| Extension | Contenu |
|---|---|
| `.sdf` | Base de données SQL CE — export principal de bibliothèque |
| `.xls/.xlsx` | Factory Workbook — formules et paramètres globaux |
| `.CUTX` | Produit individuel — OOXML zip (feuilles CutParts, HardwareParts, Subassemblies, Prompts) |
| `.exp` | Format export générique utilisé par Database Management |
| Dossiers `Graphics/` | Dessins hardware et composants |

---

## Liens de référence

- [How to Export a Library — Database Management](https://community.microvellum.com/portal/en/kb/articles/how-to-export-a-library-using-database-management)
- [Database Management Utilities Overview](https://community.microvellum.com/portal/en/kb/articles/database-management-utilities-overview)
- [Microvellum Data Backup Tips](https://community.microvellum.com/portal/en/kb/articles/microvellum-data-backup-tips)
- [DuckWorks — Set Up a New Config from Export](https://duckworksmw.com/how-to-set-up-a-new-microvellum-configuration-from-an-export/)
- [DuckWorks — Export Config for Sandbox](https://www.duckworksmw.com/how-to-export-your-microvellum-configuration-for-sandbox-creation/)
- [Microvellum University — Import/Export a Product (vidéo)](https://www.microvellum.com/resources/videos/mvu-elearning/import-export-a-product)
