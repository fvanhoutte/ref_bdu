# Méthodologie

## Structuration

1. **Deux niveaux obligatoires** : la famille GéoBretagne (niveau 1) puis l'objet (niveau 2). Le thème fonctionnel est une vue transverse, pas un niveau de hiérarchie. Aucun troisième niveau : les variantes sont des attributs.
2. **1 ligne = 1 objet**. Toute variante (matière, forme, crosse, nombre de volets…) devient un attribut avec une liste de valeurs reprise du vocabulaire RTGE.
3. **Code stable** : chaque objet reçoit un code `OEP-XXX` qui ne doit pas changer une fois publié ; les suppressions ou fusions sont tracées en colonne Observation.

## Choix structurants actés

- **Passage piéton** : fusion en un seul objet (famille M – Marquage au sol). Le zébrage levé en polygonale est décrit au CCTP 3.4.4. La trace de fusion est conservée en colonne Observation.
- **Bande d'éveil à la vigilance** : objet distinct ; sa présence en approche d'une traversée est portée par l'attribut `tactile_paving=yes`.
- **Bec de gargouille** : coupure d'écoulement dans la bordure au pied de la descente EP ; distinct de l'avaloir et de l'abaissement de trottoir ; difficulté d'identification Moyenne (confirmé terrain, rue des Fossés, Compiègne).
- **Attribut « réseau »** : EP, EU, AEP, télécom, indéterminé — pour les tampons non marqués (confirmé terrain, rue des Fossés).

## Périmètre

- Inclus : objets visibles en surface relevant de l'espace public.
- Exclus : réseaux enterrés, lever topographique général, couches de gestion (patrimoine, exploitation).

## Documentation

- Les définitions citent le CCTP ou le standard à titre interne ; le CCTP ARC reste un document d'usage interne et n'est jamais diffusé dans ce dépôt.
- Les difficultés d'identification restantes sont à qualifier lors des campagnes terrain.

## Icônes

- 184 icônes SVG générées : `assets/icones/<slug>.svg`, cercle à la couleur du thème + emoji caractéristique.
- Couleurs par thème : Mobilité #2563EB, Mobilier #7C3AED, Réseau eau #0891B2, Espace vert #16A34A, Limites #78716C, Réseaux secs #DC2626, Signalisation #D97706, Bâti #A16207, Sport & loisirs #DB2777, Hydrographie #0284C7, Accessibilité #059669, Éclairage #EAB308, Hors thème #6B7280.
- Correspondance : `assets/icones/CODES.csv` (format `code|objet|thème`).
