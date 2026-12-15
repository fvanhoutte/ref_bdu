# Nomenclature des objets de l'espace public

Référentiel de nomenclature pour le levé et la gestion des objets de l'espace public : **184 objets**, classés selon les familles GéoBretagne, avec un thème fonctionnel transverse, un code stable, une icône et un schéma de données versionné.

## Contenu du dépôt

| Fichier / dossier | Description |
| --- | --- |
| `nomenclature.csv` | Table complète : 1 ligne = 1 objet, 10 colonnes (code + 9 attributs) |
| `nomenclature.md` | Table lisible en Markdown (même contenu) |
| `schemas/modele-donnees.yaml` | Schéma de données (v1.2.0) : champs, types, listes de valeurs |
| `docs/methodologie.md` | Règles de structuration et conventions |
| `docs/comparatif-rtge.md` | Comparaison avec le référentiel RTGE |
| `assets/icones/` | 184 icônes SVG + `CODES.csv` (code, objet, thème) |
| `illustrations/bibliotheque.html` | Galerie HTML autonome de toutes les icônes |

## Principes clés

- **2 niveaux obligatoires** : famille GéoBretagne → objet. Le thème fonctionnel est transverse. Jamais de 3e niveau.
- **1 ligne = 1 objet** : les variantes (matière, forme, crosse, nombre de volets…) sont des **attributs** avec des listes de valeurs reprises du vocabulaire RTGE.
- **Passage piéton** : un seul objet (famille M – Marquage au sol) ; le zébrage levé en polygonale est décrit au CCTP 3.4.4. La bande d'éveil à la vigilance reste un objet distinct ; sa présence en approche est un attribut (`tactile_paving=yes`).
- **Bec de gargouille** : coupure d'écoulement dans la bordure au pied de la descente EP, distinct de l'avaloir et de l'abaissement de trottoir.
- **Attribut « réseau »** (EP, EU, AEP, télécom, indéterminé) pour les tampons non marqués.
- Les références CCTP citées sont d'usage interne ; elles ne constituent pas un document contractuel.

## Codes

Chaque objet porte un code stable `OEP-XXX` (ex. `OEP-041` = Passage piéton). La correspondance code ↔ objet ↔ thème est dans `assets/icones/CODES.csv`.

## Version

v1.2.0 — voir `schemas/modele-donnees.yaml`.
