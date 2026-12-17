# OùQAC

> **Ne vous perdez plus jamais à l'UQAC.**
> Une application web mobile pour trouver une salle du campus et s'y rendre, étape par étape.

OùQAC s'ouvre dans un navigateur et s'installe comme une application sur le téléphone. On cherche une salle, un service ou des toilettes, on indique d'où l'on part, et l'application guide jusqu'à destination, d'un niveau à l'autre et d'un pavillon à l'autre. Elle fonctionne aussi hors ligne, dans les couloirs où le réseau passe mal.

## Le projet

- **Création** : Baptiste Crepon, qui a conçu OùQAC et développé sa première version (panel communauté, panel administrateur, moteur d'itinéraire).
- **Projet libre 8WEB101 (UQAC, automne 2026)** : le projet est repris et prolongé par Malo Besson ([MaleauBSN](https://github.com/MaleauBSN)), Nicolas Derouet ([SKamRa](https://github.com/SKamRa)), William Lefebvre ([WilliamLefebvreAlma](https://github.com/WilliamLefebvreAlma)) et Noé Devemy ([no-wayyy](https://github.com/no-wayyy)).

Le travail de l'équipe est intégré à la branche [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101), par pull request. La branche `main` et le site GitHub Pages présentent encore la version d'origine.

## Deux applications

| Application | Pour qui | Adresse (en local) |
|---|---|---|
| **Panel communauté** | Étudiants, personnel, visiteurs : recherche et guidage | `http://localhost:8000/communaute/` |
| **Panel administrateur** | L'équipe : saisie du graphe (salles, couloirs, escaliers, ascenseurs) sur les plans | `http://localhost:8000/admin/` |

Lancer le serveur local depuis la racine du dépôt : `python3 -m http.server 8000`.

## Utiliser OùQAC

- [[Parcours public (application mobile)]] : tout ce que fait l'application publique (recherche, aperçu du trajet, guidage, installation, accessibilité, hors ligne)
- [[Liens de destination et niveaux]] : ouvrir l'application sur un trajet (QR codes, partage) et la convention des niveaux
- [[Lieux courants]] : les lieux les plus demandés proposés dans la recherche

## Maintenir les données

- [[Guide d'Utilisation : Panel Administrateur]] : saisir et modifier le graphe
- [[Validation du graphe]] : contrôler le graphe avant de l'exporter
- [[Mise à jour d'un plan ou d'un fichier précaché]] : la règle à suivre pour que le mode hors ligne reste à jour

## Comprendre et contribuer au code

- [[Architecture d'OùQAC]] : l'organisation d'origine du projet
- [[Architecture du panel communauté]] : les modules de l'application publique mobile
- [[Bibliothèques de Cartographie]] : le choix de Leaflet
- [[Optimisation de la navigation cartographique]] : le comportement du zoom
- [[Contribuer au projet]] : branches, pull requests, relecture
- [[Outillage : tests, ESLint et CI]] : lancer les tests et l'analyse statique
- [[Sécurité du front : SRI, CSP et textContent]] : les protections du code côté navigateur

## Évaluer l'expérience

- [[Tests d'utilisabilité]] : le protocole de test avec de vrais utilisateurs

## Origines du projet

- [[Missions et objectifs]] : les objectifs fixés au départ
- [[Planning Prévisionnel du Projet]] : le calendrier d'origine
- [[Maquettes figma]] : les maquettes d'origine

## Objectifs

1. **Une solution concrète pour la communauté** : un outil fiable, utilisable au quotidien.
2. **Accessibilité et inclusion** : trajets sans escalier, taille du texte, contraste, lecteurs d'écran.
3. **Navigation au choix** : chemin intérieur, plus court ou extérieur, arrêt intermédiaire.
4. **Gestion par les données** : le panel administrateur permet de modifier la carte sans toucher au code ; les plans sont un fond remplaçable, séparé des données du graphe.
5. **Documentation et transparence** : chaque fonctionnalité a sa page dans ce wiki et sa documentation dans le dossier `docs/` du dépôt.
