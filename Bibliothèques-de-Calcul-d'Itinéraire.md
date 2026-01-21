# Étude comparative : Bibliothèques de Calcul d'Itinéraire (Pathfinding)

Pour permettre la navigation de salle à salle au sein de l'université, nous avons besoin d'un moteur de calcul capable de trouver le chemin le plus court entre deux salles.

### 1. ngraph.path
* **Lien :** https://github.com/anvaka/ngraph.graph
* **Type :** Moteur de pathfinding sur graphes
* **Status :** Sélectionnée

Cette bibliothèque se concentre exclusivement sur la logique mathématique de la recherche de chemin sans se soucier du rendu visuel.

* **Pourquoi ce choix :**
    * **Performance :** Elle est ultra-rapide et totalement découplée de l'interface utilisateur.
    * **Topologie complexe :** Elle gère nativement les structures non-linéaires, ce qui est crucial pour modéliser des étages multiples connectés par des "liens" verticaux (escaliers/ascenseurs).
* **Fonctionnement :**
    * Modélisation de l'école sous forme de graphe mathématique : `Nœuds` (salles/intersections) et `Liens` (couloirs).
    * La bibliothèque retourne une suite de coordonnées pour aller de A à B.
* **Verdict :** La solution la plus efficace. Elle implémente l'algorithme $A^*$ (A-Star) de manière optimisée pour les graphes de navigation garantissant une réponse instantanée sur mobile.

### 2. PathFinding.js 
* **Lien :** https://github.com/qiao/PathFinding.js
* **Type :** Pathfinding sur grille
* **Status :** Plan B (Approche matricielle)

Bibliothèque conçue initialement pour les jeux vidéo 2D.

* **Pourquoi ce choix :**
    * **Simplicité conceptuelle :** L'approche est très visuelle. On transforme le plan en une grille géante (Matrice) où 0 = mur et 1 = chemin.
* **Contraintes identifiées :**
    * **Précision :** Moins adaptée à l'architecture réelle d'une université (couloirs en diagonale, formes courbes) car elle impose une grille rectangulaire stricte.
    * **Consommation mémoire :** Si la précision demandée est élevée (ex: 1 pixel = 10cm), la matrice devient gigantesque ce qui peut saturer la mémoire d'un téléphone.
* **Verdict :** Très facile à comprendre pour un débutant mais techniquement limitante pour une cartographie précise hors d'un contexte "jeu vidéo".

### 3. Graphology
* **Lien :** https://graphology.github.io
* **Type :** Bibliothèque généraliste de manipulation de graphes
* **Status :** Option pour besoins complexes

Considérée comme la "librairie standard" pour les graphes en JS, elle permet une manipulation très fine des données.

* **Pourquoi ce choix :**
    * **Richesse des métadonnées :** Elle excelle si le graphe contient beaucoup d'attributs (ex: pondération des arêtes selon l'accessibilité PMR, sens uniques, horaires d'ouverture des couloirs).
* **Fonctionnement :**
    * Utilise l'extension dédiée `graphology-shortest-path` pour le calcul.
* **Verdict :** Un excellent choix si le projet évolue vers une gestion complexe des contraintes d'accessibilité (ex: éviter les escaliers pour les fauteuils roulants), mais potentiellement plus complexe que `ngraph` pour un besoin simple.