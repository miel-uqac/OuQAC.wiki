> Architecture du panel communauté après la PR [#17](https://github.com/miel-uqac/OuQAC/pull/17) (mergée le 16 décembre 2026), projet libre 8WEB101 (automne 2026). Elle complète la page [[Architecture d'OùQAC]], qui décrit l'organisation d'origine.
> Ce que fait l'application, vu de l'utilisateur : [[Parcours public (application mobile)]].

Le panel communauté reste une application **sans framework ni étape de compilation** : HTML, CSS et modules JavaScript natifs (`import` / `export`), servis tels quels. La carte utilise Leaflet. Le code partagé avec le panel admin est dans `shared/js/`.

## Le principe : règles pures d'un côté, affichage de l'autre

La PR #17 sépare le code en deux familles :

- les **règles pures** : des fonctions sans DOM ni Leaflet, qui prennent des données et renvoient un résultat. Elles se testent dans Node avec `node --test`, sans navigateur ;
- l'**affichage** : le code qui touche la page, la carte ou le navigateur. Il appelle les règles pures et applique leur résultat.

Exemple : savoir si un lien doit reprendre le trajet en cours est une règle pure (`shouldResumeOverLink`, `flow.js`, testée par `tests/flow.test.js`). L'afficher est le travail de `main.js` et `views/ui.js`.

## Les modules

### Point d'entrée

| Fichier | Rôle |
|---|---|
| `communaute/js/main.js` | Chef d'orchestre : charge les données, branche les boutons, enchaîne les écrans (accueil, recherche, fiche, aperçu, guidage, arrivée) |
| `communaute/js/state.js` | État central partagé (nœuds, chemins, trajet en cours, niveau affiché) |
| `communaute/js/config.js` | Configuration propre au panel, fusionnée avec `shared/js/config.js` |

### Données et calcul du trajet

| Fichier | Rôle |
|---|---|
| `controllers/dataController.js` | Charge `graph/graph.json` et `graph/exterieur.json` et les fusionne |
| `controllers/nodeController.js`, `controllers/pathController.js` | Construisent les nœuds et les chemins en mémoire |
| `controllers/routeController.js` | Moteur d'itinéraire (A* avec file de priorité, coûts d'étage, mode sans escalier, préférence intérieur ou extérieur) |
| `stepGrouper.js` | Transforme les étapes brutes du moteur en consignes lisibles groupées |
| `progress.js` | Suit l'avancement du guidage sur les tronçons réels du trajet |

### Règles pures (testées dans Node)

| Fichier | Rôle | Test |
|---|---|---|
| `flow.js` | Navigation entre écrans : Retour, reprise, « je me suis perdu », toucher sur le plan | `tests/flow.test.js` |
| `extras.js` | Durée estimée, lieux récents, le plus proche, message de signalement, zoom au trackpad | `tests/extras.test.js` |
| `install.js` | Quand proposer l'installation, selon l'appareil et le navigateur | `tests/install.test.js` |
| `anchor.js` | Où dessiner le repère d'une salle (dedans, pas sur la porte) | `tests/anchor.test.js` |
| `viewport.js` (calcul) | Hauteur visible réelle, présence du clavier | `tests/viewport.test.js` |
| `stepGrouper.js`, `progress.js` | Voir plus haut | `tests/stepGrouper.test.js`, `tests/progress.test.js` |
| `shared/js/places.js` | Recherche tolérante, normalisation du texte, libellés publics | `tests/places.test.js` |
| `shared/js/buildings.js` | Pavillons, niveaux, « plan seul » ou « guidage » | `tests/buildings.test.js` |
| `shared/js/links.js` | Liens `?depuis=`, `?vers=`, `?action=` | `tests/links.test.js` |

### Affichage

| Fichier | Rôle |
|---|---|
| `views/ui.js` | Rendu des écrans : recherche, fiche, aperçu, guidage, arrivée, toasts, dialogues |
| `sheet.js` | Fiche du bas à trois hauteurs (réduite, moitié, pleine) |
| `map.js` | Plans par niveau (avec fondu), cadrage, rotation, zoom, toucher sur une salle |
| `routeLayer.js` | Dessin du trajet, de la progression et des repères sur la carte |
| `viewport.js` | Publie la hauteur visible (`--vvh`) et celle du clavier (`--kb`) pour le CSS |
| `debug.js` | Contrôle du calibrage des plans, chargé seulement avec `?debug=1` |

### Hors ligne et appareil

| Fichier | Rôle |
|---|---|
| `sw.js` | Service worker : une version égale un cache complet, mise à jour jamais en plein guidage |
| `precache.js` | **Généré** par `npm run precache` : liste des fichiers et version (voir [[Mise à jour d'un plan ou d'un fichier précaché]]) |
| `js/pwa.js` | Enregistre le service worker et relaie son état (téléchargement, mise à jour prête) à la page |
| `js/persistence.js` | Sauvegarde locale du trajet en cours, des récents et des préférences |
| `manifest.webmanifest` | Nom, icônes, couleurs et raccourcis de l'application installée |

## Où sont gardées les données de l'utilisateur

Tout reste sur l'appareil, dans le `localStorage` :

| Donnée | Rôle |
|---|---|
| Trajet en cours | Reprendre le guidage après fermeture ou rechargement |
| Lieux récents (5) | Les proposer dans la recherche |
| Préférences | Taille du texte, thème, contraste, vibration, intérieur ou extérieur, rappel d'installation |

Rien n'est envoyé à un serveur. La position n'est jamais enregistrée.

## Scripts de l'outillage

| Commande | Rôle |
|---|---|
| `npm test` | Tous les tests Node (`tests/*.test.js`), dont le contrôle de `precache.js` |
| `npm run lint` | ESLint |
| `npm run e2e` | Parcours complet dans Chrome, téléphone puis ordinateur (`scripts/e2e-parcours.mjs`), pas dans la CI |
| `npm run precache` | Régénère `communaute/precache.js` |
| `npm run plans:couleur` | Génère les plans en couleur de `plans/couleur/` à partir des SVG d'origine |
| `node scripts/extraire-exterieur.mjs` | Régénère `graph/exterieur.json` depuis l'export OpenStreetMap |
| `node scripts/extraire-empreintes.mjs` | Régénère les contours de bâtiments utilisés par `?debug=1` |
