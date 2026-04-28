# 🎯 Missions & Objectifs du Projet

Voici les piliers fondateurs et les objectifs principaux qui guident la conception et le développement de l'application cartographique **OùQAC**.

---

## 🎓 1. Au service de la communauté universitaire

L'objectif premier est de **livrer un outil fonctionnel, stable et immédiatement utile**. Que ce soit pour les nouveaux étudiants, le personnel ou les visiteurs occasionnels, l'application doit simplifier l'orientation au sein du campus et réduire le stress lié à la recherche d'une salle.

> **Notre promesse :** Que plus personne ne se perde dans le dédale des couloirs de l'UQAC !

## ♿ 2. Accessibilité & Inclusion

Nous voulons que cette application soit utilisable par tous, sans exception. Une attention particulière est portée aux fonctionnalités d'assistance, intégrées directement au cœur de notre algorithme de navigation :

* **Itinéraires PMR :** Calcul de trajets strictement adaptés aux Personnes à Mobilité Réduite (exclusion automatique des escaliers et priorisation des ascenseurs).
* **Assistance Audio :** Intégration d'un guidage vocal étape par étape pour accompagner les personnes malvoyantes.
* **Design Inclusif (*Mobile-First*) :** Une interface utilisateur épurée, contrastée et pensée pour être lisible et manipulable à une main sur smartphone.

## 🧭 3. Navigation sur mesure

Les besoins de déplacement varient selon la rudesse de la météo ou l'emploi du temps de chacun. L'application propose des réglages contextuels :

* **Filtres d'environnement :**
  * ❄️ **Indoor (Intérieur) :** Privilégier les passerelles et tunnels pour rester au chaud durant l'hiver québécois.
  * ☀️ **Outdoor (Extérieur) :** Emprunter les chemins à l'air libre pour profiter du beau temps entre les pavillons.
* **Trajets multi-étapes :** Possibilité de configurer des **arrêts intermédiaires** lors de son trajet (ex: faire un détour par la cafétéria avant de rejoindre un amphithéâtre).

## 🛠️ 4. Administration & Maintenabilité

Pour garantir la pérennité du projet sur le long terme, la maintenance de la carte doit pouvoir se faire sans écrire une seule ligne de code. Un **Panel Admin** complet et intuitif a été développé pour :

* **Édition visuelle :** Placer, déplacer ou supprimer des nœuds (salles) et des liaisons directement sur la carte de l'université.
* **Configuration rapide :** Définir en un clic les attributs d'un chemin (Accessibilité PMR, Intérieur/Extérieur, Distance).
* **Gestion multi-étages :** Lier facilement des bâtiments et des étages complexes entre eux.

## 📖 5. Documentation & Philosophie Open Source

Un projet communautaire ne survit et n'évolue que par le partage des connaissances. Nous nous engageons à livrer une documentation **transparente, complète et accessible**, incluant :

* L'explication de l'architecture technique (MVC, Modèles de données).
* Le fonctionnement de nos choix algorithmiques (Moteur de *Pathfinding* A*).
* Des guides clairs d'installation locale, de déploiement et de contribution pour les futurs développeurs.
* La mise en valeur des contributeurs et des crédits du projet.