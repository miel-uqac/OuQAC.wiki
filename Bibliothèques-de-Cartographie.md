# Étude comparative : Bibliothèques de Cartographie

Dans le cadre du module de navigation intérieure ("Indoor Mapping"), nous avons analysé trois bibliothèques JavaScript pour l'affichage des plans de l'université.

### 1. Leaflet
* **Lien :** https://leafletjs.com
* **Type :** Bibliothèque de rendu 2D (Raster/Vector)
* **Status :** Sélectionnée

Leaflet est un standard pour les applications cartographiques légères. Sa conception modulaire et sa popularité en font une bonne solution.

* **Pourquoi ce choix :**
    * **Performance Mobile :** Conçue nativement pour le mobile ("Mobile-First"), elle est extrêmement légère ce qui garantit de bonne performance en réseau pour les mobiles.
    * **Faible complexité :** La courbe d'apprentissage est rapide, permettant de délivrer un prototype fonctionnel (MVP) dans les délais du projet.
* **Fonctionnalité clé pour le projet :**
    * Utilisation de la classe `L.ImageOverlay`. Elle permet de superposer une image statique (plan d'étage PNG/JPG) et de lui attribuer un système de coordonnées géographiques sans avoir à générer des tuiles cartographiques complexes.
* **Verdict :** C'est la solution la plus **logique** pour notre projet. Elle offre le meilleur ratio *Temps de développement / Résultat* pour notre cas d'usage spécifique (plans statiques).

### 2. MapLibre GL JS
* **Lien :** https://maplibre.org/maplibre-gl-js/docs/
* **Type :** Moteur de rendu WebGL (Vector tiles)
* **Status :** Plan B (Si besoin de rendu vectoriel)

Fork open-source de Mapbox GL, cette bibliothèque utilise l'accélération matérielle (GPU) pour le rendu.

* **Pourquoi ce choix :**
    * **Rendu fluide :** L'utilisation de WebGL permet des transitions à 60fps et une fluidité parfaite lors des zooms.
    * **Rotation de la carte :** Permet d'orienter la carte selon la direction de l'utilisateur, une fonctionnalité utile pour la navigation en temps réel.
* **Contraintes :**
    * La mise en place d'un système de coordonnées locales pour l'intérieur est plus complexe qu'avec Leaflet.
    * Nécessite idéalement des plans vectoriels pour tirer parti de sa puissance.
* **Verdict :** Une option très puissante pour un rendu "Premium" mais qui introduit une complexité technique plus élevée pour la configuration initiale.

### 3. OpenLayers
* **Lien :** https://openlayers.org
* **Type :** Framework SIG complet
* **Status :** Rejeté (Trop complexe / Overkill)

OpenLayers est reconnue comme la bibliothèque la plus exhaustive du marché, capable de gérer des projections complexes et des formats de données très spécifiques.

* **Pourquoi ce rejet :**
    * **Poids :** La bibliothèque est significativement plus lourde que Leaflet, ce qui peut impacter les performances sur des appareils mobiles plus anciens.
    * **Complexité :** L'API est très complexe. Pour un besoin simple de navigation intérieure, OpenLayers représente une solution "Overkill".
* **Verdict :** À conserver uniquement en dernier recours si des limitations bloquantes étaient découvertes sur Leaflet concernant la gestion des systèmes de coordonnées.