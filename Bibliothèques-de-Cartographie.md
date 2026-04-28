# 🗺️ Étude comparative : Bibliothèques de Cartographie

Dans le cadre de la conception du module de navigation intérieure (*Indoor Mapping*), nous avons mené une étude comparative sur trois bibliothèques JavaScript majeures. L'objectif était de déterminer la solution la plus adaptée pour l'affichage interactif des plans de l'université.

---

## 🥇 1. Leaflet (Solution Sélectionnée)

* **Lien :** [leafletjs.com](https://leafletjs.com)
* **Type :** Bibliothèque de rendu 2D (Raster/Vector)
* **Statut :** ✅ Sélectionnée

Leaflet est le standard de facto pour les applications cartographiques web légères. Sa conception modulaire et sa grande communauté en font une solution robuste et documentée.

**Pourquoi ce choix ?**
* 📱 **Performance Mobile :** Conçue nativement pour le mobile (*Mobile-First*), son poids minimaliste garantit d'excellentes performances réseau et matérielles sur smartphone.
* ⚡ **Faible complexité :** La courbe d'apprentissage est rapide, ce qui a permis de délivrer un prototype fonctionnel (MVP) dans les délais impartis.

**Fonctionnalité clé pour OùQAC :**
L'utilisation native de la classe `L.ImageOverlay`. Elle nous permet de superposer extrêmement facilement une image statique (les plans d'étages architecturaux au format SVG) et de lui attribuer un système de coordonnées géographiques virtuel, sans avoir à générer une infrastructure de tuiles cartographiques complexe.

> **Verdict :** C'est la solution la plus **logique et pragmatique**. Elle offre de très loin le meilleur ratio *Temps de développement / Résultat final* pour notre cas d'usage spécifique axé sur des plans statiques.


## 🥈 2. MapLibre GL JS (Plan B)

* **Lien :** [maplibre.org](https://maplibre.org/maplibre-gl-js/docs/)
* **Type :** Moteur de rendu WebGL (Vector tiles)
* **Statut :** ⚠️ Plan B (Alternative vectorielle)

Fork open-source de Mapbox GL, cette bibliothèque utilise l'accélération matérielle (GPU) du navigateur pour offrir un rendu extrêmement pointu.

**Pourquoi cette option était envisagée ?**
* 🏎️ **Rendu fluide :** L'utilisation de WebGL permet des transitions à 60 fps et une fluidité parfaite, notamment lors des zooms profonds sur la carte.
* 🧭 **Rotation dynamique :** Permet d'orienter très naturellement la vue de la carte entière, une fonctionnalité très prisée pour la navigation GPS en temps réel.

**Contraintes :**
* La mise en place d'un système de coordonnées locales (pour l'intérieur d'un bâtiment fermé) est beaucoup plus laborieuse qu'avec Leaflet.
* Nécessite idéalement un workflow de données vectorielles pures pour réellement tirer parti de sa puissance.

> **Verdict :** Une option très impressionnante pour un rendu "Premium", mais qui introduit une barrière à l'entrée technique (*overhead*) trop élevée pour la configuration initiale de l'application.


## ❌ 3. OpenLayers (Solution Rejetée)

* **Lien :** [openlayers.org](https://openlayers.org)
* **Type :** Framework SIG (Système d'Information Géographique) complet
* **Statut :** 🚫 Rejetée

OpenLayers est historiquement reconnue comme la bibliothèque la plus exhaustive du marché open-source, capable de gérer des projections mathématiques complexes et des formats de données institutionnels.

**Pourquoi ce rejet ?**
* 🏋️ **Poids conséquent :** Le framework est significativement plus lourd que Leaflet, ce qui est un frein direct aux performances de chargement sur des téléphones d'anciennes générations ou en données cellulaires faibles.
* 🧠 **Complexité ("Overkill") :** L'API est gigantesque. Pour un besoin relativement contenu de navigation intérieure sur un campus, OpenLayers représente une usine à gaz non justifiée.

> **Verdict :** Solution écartée. À conserver uniquement dans un tiroir si des limitations techniques critiques et bloquantes avaient été découvertes sur Leaflet concernant la logique de superposition de notre graphe, ce qui n'a pas été le cas.