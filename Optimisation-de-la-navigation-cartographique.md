> Modifications apportées dans le cadre du projet libre 8WEB101 (automne 2026). Elles se trouvent actuellement dans la branche [`fix/Comportement-zoom`](https://github.com/miel-uqac/OuQAC/tree/fix/Comportement-zoom) et ne sont pas encore intégrées à `main`.

L'objectif de ces modifications est d'améliorer le comportement du zoom et des déplacements de la carte, particulièrement sur les appareils mobiles, en éliminant les effets de rebond aux limites.

## Pourquoi ce changement

Auparavant, deux problèmes étaient observables lors de la navigation sur les appareils mobiles :

- Un effet de rebond lorsque l'utilisateur atteignait le zoom maximal.
- Un effet de rebond lors des déplacements "NORD-SUD" aux limites géographiques, principalement observable au dézoom maximal.

Le premier problème était lié au paramètre `bounceAtZoomLimits` de Leaflet, dont la valeur par défaut est `true`. Celui-ci devait être défini à `false` pour obtenir le comportement souhaité.Le second problème était lié à une incompatibilité géométrique entre les dimensions de la zone visible à l'écran et les limites géographiques définies.

Ces problèmes ont été corrigés en utilisant les paramètres natifs de Leaflet et en ajustant les limites géographiques.

## Paramètres de navigation

Les paramètres suivants ont été ajoutés à l'initialisation de la carte dans `shared/js/map.js`.

| Paramètre | Valeur | Rôle |
| --- | --- | --- |
| `bounceAtZoomLimits` | `false` | Empêche le dépassement temporaire des limites du zoom tactile. |
| `maxBoundsViscosity` | `1.0` | Empêche le dépassement des limites géographiques lors du déplacement. |
| `inertia` | `false` | Empêche la carte de poursuivre son déplacement après le relâchement du doigt. |
| `minZoom` | `16.25` | Définit le niveau de dézoom maximal autorisé. |
| `zoomSnap` | `0` | Désactive l'arrondi automatique des niveaux de zoom. |

## Limites géographiques

Les coordonnées des points définissant les limites géographiques (`MAP_BOUNDS`) ont été modifiées dans `shared/js/config.js`.

### Avant

MAP_BOUNDS: [
    [48.416396, -71.060311], // Sud-Ouest
    [48.421910, -71.046623]  // Nord-Est
],

### Après

MAP_BOUNDS: [
    [48.413639, -71.060311], // Sud-Ouest
    [48.424667, -71.046623]  // Nord-Est
],

Seules les latitudes ont été modifiées afin de doubler la hauteur de la zone géographique autorisée, sans modifier sa largeur.

Cet agrandissement permet d'éviter l'incompatibilité géométrique entre les limites géographiques et les dimensions du conteneur de la carte au dézoom maximal sur les appareils mobiles testés.

## Problème secondaire identifié

À la suite de ces modifications, un nouveau problème d'affichage a été observé sur les appareils mobiles.

Lors du chargement initial de la page, si l'utilisateur dézoome rapidement, les calques SVG représentant les plans de l'UQAC se décalent temporairement par rapport à leur position géographique. Un léger zoom avant permet de les repositionner correctement.

Ce comportement semble lié à la synchronisation des calques SVG avec l'animation du zoom de Leaflet. Ce problème n'empêche pas l'utilisation de l'application, mais affecte temporairement son affichage. Une analyse supplémentaire sera nécessaire afin de le corriger sans compromettre la fluidité de la navigation.

<img width="504" height="879" alt="image" src="https://github.com/user-attachments/assets/555c60a5-ede5-4b30-b1e9-83274ce83884" />

## Fichiers modifiés

| Fichier | Modifications |
| --- | --- |
| `shared/js/map.js` | Ajout des paramètres Leaflet contrôlant le zoom et les déplacements. |
| `shared/js/config.js` | Ajustement des limites géographiques sur l'axe nord-sud. |

Aucune nouvelle fonction ni dépendance externe n'a été ajoutée.
