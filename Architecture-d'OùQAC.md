L'application **OùQAC** a été pensée pour être légère, performante et maintenable. Elle repose entièrement sur du **Vanilla JavaScript (Modules ES6)**, couplé à la bibliothèque cartographique Leaflet.

Le projet est divisé en deux grandes applications indépendantes mais complémentaires : l'**Admin** (pour créer la carte) et la **Communauté** (pour l'utiliser).

---

## 📁 Arborescence Globale

Voici à quoi ressemble la structure principale du dépôt :

    OuQAC/
    ├── admin/              # Interface de création et d'édition de la carte
    ├── communaute/         # Interface utilisateur (GPS mobile-first)
    ├── graph/              # Dossier de sauvegarde du graphe (fichier JSON)
    ├── images/             # Ressources graphiques (icônes, logos, UI)
    └── plans/              # Images des plans de l'université (superposées à la carte)

---

## 🧩 Structure des Applications (`admin` & `communaute`)

Les deux dossiers principaux (`admin` et `communaute`) partagent exactement la même philosophie d'architecture. Ils sont découpés de manière modulaire pour séparer la logique métier de l'interface visuelle.

Chaque application contient à sa racine :
* **`index.html`** : La structure de l'interface.
* **`style.css`** : Les styles et variables globales du thème.
* **`js/`** : Le cœur de l'application.

### Détail du dossier `js/`

Pour éviter d'avoir un fichier JavaScript géant et illisible, le code est segmenté par responsabilités. *(Note : Vous trouverez des commentaires détaillés directement à l'intérieur de chaque fichier pour comprendre leurs fonctions spécifiques).*

#### 1. Les Fichiers Cœurs
* **`state.js`** : C'est la "mémoire" de l'application. Il stocke l'état actuel (l'étage affiché, les nœuds et chemins chargés, l'élément sélectionné, etc.). Tous les autres fichiers viennent lire ou modifier ce state.
* **`map.js`** : Gère exclusivement l'initialisation de Leaflet, le chargement des tuiles/plans (`/plans/`) et la logique de changement d'étage.
* **`config.js`** : Centralise toutes les variables de configuration (couleurs des chemins, icônes, paramètres Leaflet).
* **`main.js`** : Le chef d'orchestre. C'est le point d'entrée de l'application. Il gère principalement les événements du DOM (clics sur les boutons, swipe des menus, gestion de l'historique mobile) et appelle les bons contrôleurs.

#### 2. Les Contrôleurs (`/controllers/`)
C'est ici que se trouve la "logique métier" et les algorithmes.
* **`nodeController.js` & `pathController.js`** : Gèrent la création, la modification, la suppression et le rendu visuel des points et des lignes sur la carte.
* **`ioController.js` / `dataController.js`** : Responsables des entrées/sorties (Sauvegarde dans le LocalStorage, import/export du fichier JSON depuis le dossier `/graph/`).
* **`routeController.js`** *(Communauté uniquement)* : Contient le cœur du GPS, notamment la construction du graphe, l'algorithme de pathfinding (A*) et le générateur d'étapes textuelles directionnelles.

#### 3. Les Vues (`/views/`)
* **`ui.js`** *(Admin uniquement)* : Isole la logique de mise à jour des formulaires latéraux de l'éditeur (remplissage des champs de données, mise à jour des listes de recherche).

---

## 🔄 Flux de données (Data Flow)

Si vous souhaitez contribuer ou modifier le code, voici comment la donnée circule généralement dans l'application :

1. **Action Utilisateur** : L'utilisateur clique sur un bouton dans `index.html`.
2. **Écouteur** : `main.js` intercepte ce clic.
3. **Logique** : `main.js` fait appel à un ou plusieurs Contrôleurs (`routeController.js`, etc.) pour traiter l'action.
4. **Mise à jour** : Les Contrôleurs modifient les données dans `state.js` et mettent à jour les éléments Leaflet via `map.js`.
5. **Rendu** : L'interface (`ui.js` ou `main.js`) est rafraîchie pour refléter le nouvel état.