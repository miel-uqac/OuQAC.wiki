# 📅 Planning de Réalisation - OùQAC? (135h)

Ce document détaille la planification des 15 semaines de projet, à raison de 9h par semaine.
**Objectif principal :** Livrer une Web App Mobile permettant de se localiser et de tracer un itinéraire au sein de l'UQAC.

---

## 🟢 Phase 1 : Analyse & Administration (Terminé - Semaines 1-5)
*L'objectif était de créer l'outil de gestion pour générer les données de la carte.*

### Semaine 1 : Lancement ✅
- [x] Mise en place du dépôt GitHub et structure du projet.
- [x] Création des pages Wiki (Présentation, Objectifs).
- [x] Étude comparative des bibliothèques (Leaflet vs autres).
- [x] Définition du planning initial.

### Semaine 2 : Conception & Design (Utilisateur) ✅
- [x] Définition des missions et piliers du projet.
- [x] Conception et création de la maquette Figma pour le **Panel Communauté**.

### Semaine 3 : Conception & Design (Admin) ✅
- [x] Conception et création de la maquette Figma pour le **Panel Admin**.
- [x] Prise en main technique et exploration approfondie de Leaflet.

### Semaine 4 : Développement Admin (Fondations) ✅
- [x] Mise en place de la carte interactive sur le panel admin.
- [x] Implémentation fonctionnelle de la création de nœuds et de chemins.
- [x] Développement du système d'importation/exportation JSON.

### Semaine 5 : Développement Admin (Finalisation) ✅
- [x] Correction de bugs et refonte de l'ergonomie des outils de dessin.
- [x] Implémentation de la gestion des plans et des étages.
- [x] Finalisation du Panel Admin : Outil prêt pour la digitalisation du campus.

---

## 🔵 Phase 2 : Développement Panel Communauté (Semaines 6-9)
*L'objectif est de créer l'application utilisateur finale accessible aux étudiants.*

### Semaine 6 : Architecture de l'App Utilisateur
- [ ] Initialisation de la structure de la Web App Mobile (Panel Communauté).
- [ ] Intégration de la carte Leaflet côté utilisateur.
- [ ] Chargement dynamique des données JSON exportées depuis l'Admin.
- [ ] Mise en place du menu de recherche de salles.

### Semaine 7 : Système de Navigation
- [ ] Développement de la logique de parcours du graphe.
- [ ] Fonction de recherche de l'itinéraire entre deux points (Départ/Arrivée).
- [ ] Affichage visuel du tracé du chemin sur la carte Leaflet.

### Semaine 8 : UI/UX Mobile & Accessibilité
- [ ] Intégration du design Figma (CSS responsive pour mobile).
- [ ] Gestion des étages côté utilisateur.
- [ ] Implémentation des filtres d'accessibilité.

### Semaine 9 : Finalisation et détails
- [ ] Système de points d'intérêts.
- [ ] Visualisation de la météo.
- [ ] Système de scan (optionnel) : Permettre de scanner un numéro de salle pour définir son point de départ.
- [ ] Optimisation des performances de la carte sur mobile.

---

## 🟡 Phase 3 : Données & Tests (Semaines 10-12)
*Digitalisation réelle et fiabilisation.*

### Semaine 10 : Digitalisation du Campus (Saisie des données)
- [ ] Utilisation intensive de l'outil Admin pour créer les nœuds/chemins du pavillon principal.
- [ ] Vérification de la cohérence des données (liaisons entre étages, escaliers, ascenseurs).

### Semaine 11 : Raffinement de l'Itinéraire
- [ ] Gestion des trajets multi-étages (indicateurs visuels "monter/descendre").
- [ ] Tests de robustesse de l'algorithme de navigation.

### Semaine 12 : Version Beta & Recette
- [ ] Tests utilisateurs en conditions réelles dans les couloirs de l'UQAC.
- [ ] Correction des bugs critiques remontés.
- [ ] Optimisation du temps de chargement des images de plans.

---

## 🔴 Phase 4 : Livraison & Clôture (Semaines 13-15)
*Documentation et présentation finale.*

### Semaine 13 : Documentation Technique & Wiki
- [ ] Finalisation du Wiki GitHub (Documentation du format JSON, guide de l'algo).

### Semaine 14 : Rapport Final & Guide Utilisateur
- [ ] Rédaction de la documentation du projet.
- [ ] Création d'un guide d'utilisation rapide intégré à l'application.

### Semaine 15 : Livraison
- [ ] Polissage final.
- [ ] Mise en production.
- [ ] **LIVRAISON FINALE DU PROJET.**