# Nomenclature des objets de l'espace public — v2

Référentiel de nomenclature pour le levé et la gestion des objets de l'espace public : **340 objets** en codes hiérarchiques, **68 symboles vectoriels partagés**, couleur par objet, galerie et jeu d'icônes prêt pour QGIS.

## Version 2 — ce qui change

- **Codes hiérarchiques `NNN-XX`** : `NNN` = famille (niveau 1), `XX` = objet (niveau 2). Suffixes : `-00` = famille sans précision, `-99` = « autre ».
- **Colonnes nouvelles** : `THEME_SECONDAIRE` (thème transverse), `ANCIENS_CODES` (traçabilité vers les codes `OEP-XXX` v1), `SYMBOLE` (pictogramme partagé `000`-`066` + `999`), `SYMBOLE_V1` (nom d'icône hérité de la v1), `COLOR` / `COLOR_LINE` (couleurs de rendu), `STATUT`.
- **Symboles partagés** : un même pictogramme couvre tous les objets d'une famille (ex. tous les regards/tampons → symbole `052`). Les icônes individuelles reprennent ce pictogramme avec la couleur de l'objet.
- **Couleurs par objet** (et non plus par thème) : ex. arceau de protection `#7c3aed`, arceau vélo `#2dd4bf`.

## Contenu du dépôt

| Fichier / dossier | Description |
| --- | --- |
| `nomenclature.csv` | Table complète : 340 objets, 10 colonnes |
| `nomenclature.md` | Table lisible en Markdown |
| `schemas/modele-donnees.yaml` | Schéma de données v2.0.0 |
| `assets/icones/` | 340 icônes SVG (une par objet) + `CODES.csv` |
| `assets/symboles/` | 68 symboles vectoriels de base (`symbole-NNN.svg`), monochromes, réutilisables dans QGIS |
| `illustrations/bibliotheque.html` | Galerie HTML des icônes |
| `docs/methodologie.md`, `docs/comparatif-rtge.md` | Documentation |

## Codes et fichiers

- Icône d'un objet : `assets/icones/<CODE>_<slug>.svg` (ex. `assets/icones/013-01_passage-pieton.svg`).
- La colonne `FICHIER` de `assets/icones/CODES.csv` donne directement le nom de fichier pour QGIS.
- Symbole de base : `assets/symboles/symbole-<NNN>.svg`.

## Migration v1 → v2

La colonne `ANCIENS_CODES` de `nomenclature.csv` fait le lien avec les codes `OEP-XXX` de la version 1 (plusieurs anciens codes peuvent converger, ex. avaloirs `OEP-150;OEP-151`). Les anciens codes ne doivent plus être utilisés pour la saisie.
