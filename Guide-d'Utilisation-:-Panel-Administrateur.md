Le **Panel Administrateur** est l'outil d'édition visuelle d'OùQAC. C'est ici que vous allez "dessiner" le réseau de navigation de l'université. 

L'objectif de cet outil est de créer un **graphe** : un ensemble de points (les salles, intersections, ascenseurs) reliés par des lignes (les couloirs, chemins extérieurs). C'est ce réseau que l'algorithme GPS utilisera pour guider les utilisateurs.

---

## 👁️ 1. Présentation de l'Interface

L'interface se divise en deux zones principales :

1. **Le Panneau Latéral (à gauche) :** C'est votre centre de contrôle. Il contient :
   * Le **Sélecteur d'étage** (ex: *Étage 1*).
   * Les **Onglets de Mode** (*Vue, Nœuds, Chemins*).
   * La zone de recherche et la liste des éléments (qui s'adapte selon l'onglet actif).
   * Les boutons de gestion des données (**Sauvegarder** et **Importer**) tout en bas.
2. **La Carte (au centre/droite) :** Votre espace de travail visuel. Vous y placez vos points et tracez vos lignes sur les plans de l'université. Un outil rétractable **"Calibrer les plans"** se trouve en bas à droite pour ajuster les images de fond si nécessaire.

## 🔍 2. Mode Vue : Explorer les Données

L'onglet **Vue** est le mode par défaut. Il vous permet de consulter ce qui a déjà été créé sans risquer de modifier la carte par erreur.
* Utilisez la **barre de recherche** ou le **filtre par type** (Salle, Couloir, Ascenseur...) pour trouver rapidement un lieu précis dans la liste.
* Cliquez sur un élément dans la liste : la carte se centrera automatiquement dessus et passera en mode édition pour cet élément.

## 📍 3. Mode Nœuds : Placer des Lieux

Un **Nœud** représente un point d'intérêt précis (une salle de classe) ou un simple point de passage (un croisement dans un couloir).

### Créer un nœud
1. Cliquez sur l'onglet **Nœuds** dans le panneau de gauche.
2. Assurez-vous d'être sur le bon étage grâce au menu déroulant tout en haut.
3. Cliquez n'importe où sur la carte pour faire apparaître un nouveau point.

### Modifier un nœud
Une fois le point créé (ou en cliquant sur un point existant sur la carte), le panneau de gauche affiche ses propriétés :
* **Nom :** Donnez un nom clair si c'est une destination recherchable (ex: "P1-1020"). Laissez vide s'il s'agit d'un simple croisement.
* **Type :** Définissez la nature du lieu (Salle, Couloir, Ascenseur, Escalier, WC). La couleur du point s'adaptera automatiquement.
* **Coordonnées :** Définissez manuellement l'emplacement du nœud sur la carte, cela s'applique dynamiquement sur la carte. Les coordonnées s'adaptent automatiquement quand le nœud est déplacé à l'aide de la souris.
* **Chemins vers autres étages :** Affiche la liste des chemins reliant ce nœud à d'autres niveaux (s'il y en a). Un simple clic sur l'une de ces liaisons vous permet de l'éditer instantanément.
* **Supprimer :** Un bouton permet d'effacer ce point (et tous les chemins qui y sont attachés).

## 🔗 4. Mode Chemins : Relier les Lieux

Un **Chemin** est une ligne reliant deux nœuds. L'utilisateur ne pourra se déplacer qu'en suivant ces lignes.

### Tracer un chemin
1. Cliquez sur l'onglet **Chemins**.
2. Cliquez sur un premier point (Nœud A) sur la carte.
3. Cliquez sur un deuxième point (Nœud B). La ligne se dessine automatiquement !

### Configurer un chemin
Dans le panneau de gauche, vous devez définir les propriétés de ce segment pour que le GPS prenne les bonnes décisions :
* **Type :** Est-ce un chemin en intérieur (*Indoor*) ou en extérieur (*Outdoor*) ?
* **Accès PMR :** Cochez la case correspondante si le chemin est accessible en fauteuil roulant. *(Ne la cochez pas s'il y a des marches sans rampe).*
* **Distance :** Calculée automatiquement selon l'échelle de la carte. Vous pouvez entrer une distance manuelle.
* **Nœuds de départ et d'arrivée :** Cela indique clairement les deux nœuds qui composent le chemin, vous pouvez vous éditer rapidement l'un d'eux en cliquant sur son nom.

## 🏢 5. Gérer plusieurs Étages

Pour qu'un utilisateur puisse changer de niveau, il faut relier des nœuds se trouvant sur des étages différents.

**Exemple pour un escalier :**
1. Allez au **Niveau 0**, créez un nœud nommé "Escalier Principal" de type `Escalier`.
2. Changez l'étage (menu déroulant en haut à gauche) pour aller au **Niveau 1**, créez le nœud d'arrivée exactement au-dessus.
3. Passez en onglet **Chemins**.
4. Sélectionnez le nœud du Niveau 1.
5. Utilisez le sélecteur d'étages pour redescendre au Niveau 0.
6. Cliquez sur le nœud du Niveau 0. Le lien inter-étage est créé !

## 💾 6. Sauvegarder et Importer

L'éditeur possède un système de **sauvegarde automatique**. À chaque modification, la carte est enregistrée temporairement dans le navigateur (*LocalStorage*). Si vous rafraîchissez la page, vous ne perdez rien.

Cependant, pour valider définitivement vos modifications et mettre à jour le système global :
1. Cliquez sur le bouton bleu **Sauvegarder** en bas à gauche.
2. Un fichier `graph.json` sera téléchargé sur votre ordinateur.
3. Remplacez l'ancien fichier situé dans le dossier `OuQAC/graph/` par ce nouveau fichier.

Si vous souhaitez reprendre un travail depuis un autre appareil, cliquez sur le bouton orange **Importer** et sélectionnez votre dernier fichier JSON !