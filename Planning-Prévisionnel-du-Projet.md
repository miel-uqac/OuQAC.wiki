# Planning Prévisionnel - Projet Indoor Mapping (135h)

Ce document détaille la planification des 15 semaines de stage, à raison de 9h par semaine.
**Objectif principal :** Livrer une application web mobile permettant de se localiser et de tracer un itinéraire dans l'université.

---

## Phase 1 : Analyse, Choix Techniques & POC (Semaines 1-3)
*L'objectif est de valider la faisabilité technique avant de coder l'application entière.*

### Semaine 1 : Lancement ✅
- [x] Mise en place du dépôt GitHub et structure du projet
- [x] Création des pages Wiki (Présentation, Objectifs)
- [x] Étude comparative des bibliothèques (Leaflet vs autres, ngraph vs autres)
- [x] Définition du planning (ce document)

### Semaine 2 : Conception des Données & Mockups
- [ ] **Data Structure :** Définir le format JSON des données
    - *Exemple : Comment stocker un nœud ? (id, x, y, nom) ? Comment stocker un lien ? (source, target, poids)*
- [ ] **Maquettes :** Dessiner sur papier/Figma l'interface "Étudiant" (Recherche + Carte) et l'interface "Admin" (Ajout de points)
- [ ] Récupérer les plans de l'université (images haute qualité) et les nettoyer si nécessaire

### Semaine 3 : Proof of Concept (POC)
- [ ] **POC Leaflet :** Réussir à afficher une image statique du plan avec `L.ImageOverlay` et récupérer les coordonnées (x, y) au clic de la souris
- [ ] **POC ngraph :** Créer un petit script JS isolé qui calcule le chemin le plus court entre 3 points fictifs
- [ ] **Validation :** Confirmer que les coordonnées de Leaflet peuvent être utilisées par ngraph

---

## Phase 2 : Le Cœur du Réacteur & Outil Admin (Semaines 4-7)
*L'objectif est de créer les outils pour que la carte fonctionne.*

### Semaine 4 : Développement "Admin Panel" (Partie 1 - Éditeur)
*Note : Il est crucial de faire ça tôt pour pouvoir créer les données de test.*
- [ ] Créer une interface simple affichant la carte.
- [ ] Fonctionnalité : "Click-to-Create". Je clique sur la carte, ça ajoute un marqueur visuel
- [ ] Fonctionnalité : "Link-Nodes". Je sélectionne deux marqueurs, ça trace un trait entre eux

### Semaine 5 : Développement "Admin Panel" (Partie 2 - Export)
- [ ] Gérer les métadonnées : Pouvoir donner un nom à un nœud (ex: "Salle P2-1020", "Cafétéria")
- [ ] **Bouton Export :** Un bouton qui génère/télécharge le fichier `graph.json` final contenant tous les nœuds et liens créés
- [ ] *Livrable : Un outil brut permettant de digitaliser les couloirs*

### Semaine 6 : Intégration du Pathfinding
- [ ] Importer le fichier `graph.json` généré par l'admin dans l'app principale
- [ ] Connecter `ngraph.path` aux données réelles
- [ ] Créer la fonction qui traduit le résultat du pathfinding (liste de nœuds) en `L.Polyline` (ligne visuelle) sur la carte Leaflet

### Semaine 7 : Prototype Fonctionnel (Alpha)
- [ ] Assemblage : L'utilisateur peut cliquer sur un point A et un point B et la ligne se dessine
- [ ] Test sur mobile : Vérifier que le zoom et le déplacement fonctionnent bien sur téléphone
- [ ] **Revue mi-stage :** Démo technique (même si l'interface est encore brute)

---

## Phase 3 : Interface Utilisateur & Expérience (Semaines 8-11)
*Maintenant que ça marche, on rend l'application utilisable pour un étudiant.*

### Semaine 8 : UI/UX Mobile (Interface Étudiant)
- [ ] 
- [ ] 
- [ ] 

### Semaine 9 : Système de Navigation ("Wayfinding")
- [ ] 
- [ ] 
- [ ] 

### Semaine 10 : Finalisation Admin & Gestion des données
- [ ] 
- [ ] 
- [ ] 

### Semaine 11 : Optimisation & Refactoring
- [ ] 
- [ ] 
- [ ] 

---

## Phase 4 : Livraison & Documentation (Semaines 12-15)
*Préparation de la fin de stage.*

### Semaine 12 : Version Beta (Feature Complete)
- [ ] L'application possède toutes ses fonctionnalités principales
- [ ] Tests utilisateurs : Demander à 2-3 amis d'essayer de trouver une salle avec l'appli
- [ ] Correction des bugs critiques remontés par les tests

### Semaine 13 : Documentation Technique
- [ ] Rédiger le `README.md`
- [ ] Rédiger la documentation
- [ ] Finaliser le Wiki GitHub

### Semaine 14 : Documentation Utilisateur & Rapport
- [ ] Créer un petit guide utilisateur (ou une page d'aide dans l'app).
- [ ] Rédaction du rapport de stage / projet.
- [ ] Préparation de la présentation de soutenance.

### Semaine 15 : Polissage final & Soutenance
- [ ] Derniers ajustements cosmétiques (Logo, Favicon, Titres).
- [ ] Vérification finale du dépôt GitHub (Code propre, pas de fichiers inutiles).
- [ ] **LIVRAISON FINALE.**