L'application **OùQAC** a été pensée pour être légère, performante et maintenable. Elle repose entièrement sur du **Vanilla JavaScript (Modules ES6)**, couplé à la bibliothèque cartographique [Leaflet](https://leafletjs.com/).

Le projet est divisé en deux grandes applications indépendantes mais complémentaires : l'**Admin** (pour créer la carte) et la **Communauté** (pour l'utiliser).

---

## 📁 Arborescence Globale

Voici à quoi ressemble la structure principale du dépôt :

    OuQAC/
    ├── admin/              # Interface de création et d'édition de la carte
    ├── communaute/         # Interface utilisateur (GPS mobile-first)
    ├── shared/             # Ressources de développement partagées entres les panels
    ├── graph/              # Dossier de sauvegarde du graphe (fichier JSON)
    ├── images/             # Ressources graphiques (icônes, logos, UI)
    └── plans/              # Images des plans de l'université (superposées à la carte)

## 🧩 Structure des Applications (`shared`, `admin` & `communaute`)

Pour éviter la duplication de code (principe DRY) et faciliter la maintenance, le projet s'articule autour d'un socle commun (`shared`) sur lequel viennent se greffer les deux applications (`admin` et `communaute`). Celles-ci sont découpées de manière modulaire (MVC) pour séparer la logique métier de l'interface visuelle.

### 1. Le socle commun (`shared/`)
Le dossier **`shared`** regroupe les ressources et la logique de base partagées entre les deux applications. Il garantit que si une donnée fondamentale change (ex: un nouveau bâtiment), elle n'est modifiée qu'à un seul endroit.
* **`js/config.js`** : Contient les constantes universelles (coordonnées de l'UQAC, limites de la carte, palettes de couleurs, et le registre global des plans SVG).
* **`js/map.js`** : Agit comme une "boîte à outils" cartographique. Il exporte des fonctions génériques pour instancier Leaflet et pré-charger les calques d'images en mémoire.

### 2. Les Applications (`admin/` & `communaute/`)

Chaque application contient à sa racine une structure classique :
* **`index.html`** : La structure de l'interface.
* **`style.css`** : Les styles et variables globales du thème.
* **`js/`** : Le cœur spécifique de l'application.

#### Détail du dossier `js/` de chaque application

Pour éviter d'avoir un fichier JavaScript géant, le code est segmenté par responsabilités. *(Note : Vous trouverez des commentaires détaillés directement à l'intérieur de chaque fichier pour comprendre leurs fonctions spécifiques).*

**A. Les Fichiers Cœurs**
* **`state.js`** : C'est la "mémoire" locale de l'application. Il stocke l'état actuel (l'étage affiché, les nœuds et chemins chargés, l'élément sélectionné, etc.). Tous les autres fichiers viennent lire ou modifier ce state.
* **`config.js`** : Importe la configuration partagée (`shared`) et la fusionne avec des paramètres exclusifs à l'application (ex: le zoom mobile pour la communauté, ou les réglages d'édition pour l'admin).
* **`map.js`** : Utilise la boîte à outils `shared` pour créer la carte, puis lui applique une logique de filtrage spécifique (ex: masquer les éléments qui ne sont pas dans l'itinéraire pour la communauté, ou activer l'outil de calibrage pour l'admin).
* **`main.js`** : Le chef d'orchestre et point d'entrée. Il écoute les événements globaux (clics, historique mobile) et fait le pont entre les actions de l'utilisateur, les algorithmes (Contrôleurs) et l'affichage visuel (Vues).

**B. Les Contrôleurs (`/controllers/`)**
C'est ici que se trouve la "logique métier" et les algorithmes complexes.
* **`nodeController.js` & `pathController.js`** : Gèrent la création, la modification, la suppression et le rendu des points et des lignes sur la carte.
* **`ioController.js` / `dataController.js`** : Responsables des entrées/sorties (Sauvegarde locale, import/export du graphe JSON depuis `/graph/`).
* **`routeController.js`** *(Communauté uniquement)* : Contient le cœur du GPS (construction du graphe, algorithme de pathfinding A*, et générateur d'étapes textuelles et directionnelles).

**C. Les Vues (`/views/`)**
* **`ui.js`** : Isole toute la logique de manipulation du HTML (le DOM). Dans l'Admin, il gère le remplissage des formulaires de l'éditeur. Dans la Communauté, il s'occupe des résultats de recherche, des animations de menus (swipe) et de l'affichage dynamique du bandeau de navigation GPS.

## 🔄 Flux de données (Data Flow)

Si vous souhaitez contribuer ou modifier le code, voici comment la donnée circule généralement dans l'application :

1. **Action Utilisateur** : L'utilisateur clique sur un bouton dans `index.html`.
2. **Écouteur** : `main.js` intercepte ce clic.
3. **Logique** : `main.js` fait appel à un ou plusieurs Contrôleurs (`routeController.js`, etc.) pour traiter l'action ou les calculs.
4. **Mise à jour** : Les Contrôleurs modifient les données dans `state.js` et mettent à jour les éléments de la carte Leaflet via `map.js`.
5. **Rendu** : L'interface HTML est rafraîchie via le fichier **`ui.js`** pour refléter le nouvel état.