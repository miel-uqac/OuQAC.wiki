> Fonctionnalité développée dans le cadre du projet libre 8WEB101 (automne 2026) par Malo Besson. Elle est proposée à la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101) par la PR [#17](https://github.com/miel-uqac/OuQAC/pull/17) (mergée le 16 décembre 2026). Elle n'est pas encore dans `main`.
> Journal détaillé des choix, passe par passe : [`docs/parcours-public.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/parcours-public.md). Fonctionnement interne : [[Architecture du panel communauté]].

Le panel communauté (`communaute/`) est l'application que le public utilise pour trouver une salle et s'y rendre. La PR #17 le transforme en **application mobile installable**, utilisable hors ligne, pensée d'abord pour un téléphone tenu d'une main dans un couloir. Sur ordinateur, la même application s'affiche dans un panneau latéral.

Cette page décrit **ce que fait l'application aujourd'hui**, fonctionnalité par fonctionnalité. Pour savoir pourquoi un choix a été fait, voir le journal `docs/parcours-public.md`.

## Le parcours en un coup d'œil

1. **Accueil** : la carte du campus et une barre de recherche flottante.
2. **Recherche** : on tape une salle, un service ou un type de lieu (« toilettes »). Les résultats sont numérotés sur le plan.
3. **Fiche du lieu** : pavillon, niveau, et le bouton pour y aller.
4. **Départ** : « D'où pars-tu ? », avec la même recherche.
5. **Aperçu du trajet** : durée estimée, niveaux traversés, options (sans escalier, intérieur ou extérieur, arrêt intermédiaire).
6. **Guidage** : une consigne à la fois, la carte tournée dans le sens de la marche.
7. **Arrivée** : le trajet complet en vert, et « Terminer » (ou « Continuer vers… » s'il y a un arrêt).

La fiche du bas a trois hauteurs (réduite, moitié, pleine) : la carte reste visible au-dessus.

## Recherche

- **Tolérante aux fautes** : les correspondances exactes passent d'abord. S'il n'y en a aucune, une faute de frappe par mot est acceptée (deux au-delà de 7 lettres, aucune sous 4 lettres). Les mots qui contiennent un chiffre restent exacts : V2-1450 et V2-1451 sont deux salles différentes.
- **Indifférente à la façon de taper** : majuscules, accents, tirets, espaces, caractères pleine largeur ou invisibles. `P3-3`, `p 3 3`, `P3_3` et `p33` trouvent la même salle (`normalizeText`, `shared/js/places.js`).
- **Le plus proche** : barre de recherche vide, l'application propose les toilettes, l'ascenseur et la sortie les plus proches. Le GPS ne donne pas l'étage : la référence est le niveau affiché, puis la distance.
- **Lieux récents** : les cinq derniers lieux guidés, gardés sur l'appareil seulement, effaçables.
- **Identifiants techniques jamais affichés** : un nœud de couloir comme `P2-C2` devient « couloir », « entrée », « ascenseur »…

## Aperçu du trajet

- **Durée estimée** : marche à 1,2 m/s (1,0 m/s sans escalier), plus le temps des ascenseurs et des escaliers (`extras.js`).
- **Sans escalier (PMR)** : option dans l'en-tête de l'aperçu, toujours visible. Le trajet est recalculé sans escalier.
- **Intérieur, Le plus court, Extérieur** : trois boutons. « Intérieur » est le choix par défaut. Le choix est gardé sur l'appareil.
- **Arrêt intermédiaire** : « Ajouter un arrêt » ajoute une étape (par exemple les toilettes avant le cours). À l'arrêt, « Continuer vers… » lance la seconde partie avec les mêmes préférences.
- **Points du trajet cliquables** : toucher le départ, l'arrêt ou la destination permet de les changer.
- **Départ identique à la destination** : l'application le dit (« Tu es déjà à destination ») au lieu de calculer un trajet vide.

## Guidage

- **Une consigne par étape**, plus une seconde ligne facultative (repère, changement de niveau). Les étapes brutes du moteur sont regroupées en consignes lisibles (`stepGrouper.js`).
- **Changement de niveau** : le titre, le pictogramme et le bouton disent tous le niveau d'arrivée. Le bouton devient « Je suis au niveau X ».
- **Carte orientée** : la carte tourne dans le sens de la marche. Le plan change de niveau en fondu.
- **Étape en grand** : affiche la consigne en plein écran, avec les mêmes boutons.
- **Je me suis perdu** : permet de choisir un nouveau départ sans perdre la destination. « Reprendre le trajet précédent » revient en arrière si besoin.
- **Arrêter** : quitte le guidage après confirmation.
- **Vibration** à chaque étape et à l'arrivée (désactivable ; non disponible sur iPhone).

## Reprise, Retour et liens

- **Trajet gardé** : fermer l'application ou recharger la page en plein guidage reprend à la même étape (`persistence.js`).
- **Retour** : le bouton Retour de la fiche et celui du navigateur font la même chose. Pendant le guidage, Retour ne quitte pas l'application.
- **Liens directs** : `?depuis=` et `?vers=` ouvrent l'aperçu d'un trajet (voir [[Liens de destination et niveaux]]). Un lien vers la même destination reprend le trajet en cours ; un lien avec un autre départ ouvre un nouvel aperçu.
- **Raccourcis de l'icône** (Android) : appui long sur l'icône installée pour « Toilettes », « Ascenseur » ou « Reprendre ».

## Installation et hors ligne

- **Hors ligne** : après une première visite en ligne, la page, le graphe et les plans sont gardés sur l'appareil. Seul le fond de carte OpenStreetMap a besoin du réseau. Détails : [[Mise à jour d'un plan ou d'un fichier précaché]].
- **Mise à jour sûre** : une nouvelle version se télécharge en entier avant de remplacer l'ancienne, et ne s'applique jamais en plein guidage (« appliquée à la fin du trajet »).
- **Écran d'installation sur mobile** : sur téléphone ou tablette ouverts dans un navigateur, un écran invite à installer l'application. Un lien « Continuer dans le navigateur » reste disponible, car l'installation est impossible sur Firefox ou en navigation privée (constante `GATE_SKIPPABLE`, `install.js`). Jamais sur ordinateur ni dans l'application installée.

## Accessibilité et réglages

- **Réglages et aide** (bouton sur la carte) : taille du texte (normale, grande, très grande), thème (auto, clair, sombre), contraste (auto, élevé, normal).
- **Lecteurs d'écran** : chaque étape est annoncée (zone `role="status"`), le titre du nouvel écran reçoit le focus, les avertissements sont annoncés tout de suite (`role="alert"`).
- **Clavier** : les menus Pavillon et Niveau s'ouvrent avec Entrée et se parcourent avec les flèches, Début, Fin et Échap.
- **Zoom** : la balise viewport n'interdit plus le zoom. Sur ordinateur, la carte se zoome à la molette, aux boutons + et - et au pincement du trackpad. Sur iOS, le pincement de la page entière est intercepté pour laisser la carte zoomer : pour agrandir le texte, utiliser le réglage « Taille du texte ».
- **Mouvements réduits** : avec le réglage système « réduire les animations », les transitions sont presque instantanées.
- **Repère de salle** : il est dessiné à l'intérieur de la salle, pas sur la porte (`anchor.js`). Seul l'affichage change, le calcul du trajet garde le point d'origine.

## Plans et extérieur du campus

- **Plans en couleur** pour les pavillons Alphonse-Desjardins (PH) et Sciences de la santé (PSS) : chaque pièce est colorée, générés par `npm run plans:couleur`. Les plans d'origine ne sont pas modifiés et l'admin les garde.
- **Pavillon Alphonse-Desjardins, niveaux 0 à 7** : le sélecteur indique « Plan seul » ou « Guidage » selon que le graphe contient des points à ce niveau ([`docs/plans-ph.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/plans-ph.md)).
- **Chemins extérieurs** : `graph/exterieur.json`, tiré d'OpenStreetMap, est chargé en plus du graphe de l'équipe, sans le modifier. Il relie le pavillon principal aux autres bâtiments du campus.
- **Pavillons sans plan** (arts, sportif, aréna…) : chacun est trouvable par son nom ou « pavillon A ». La fiche indique « plan intérieur non disponible ».
- **Contrôle du calibrage** : ajouter `?debug=1` à l'adresse (en local) dessine le contour réel de chaque bâtiment par-dessus son plan.

## Vie privée

- **Ma position** recentre la carte, seulement à moins de 1,2 km du campus. Elle ne sert jamais au guidage et n'est jamais envoyée. L'autorisation n'est demandée qu'au toucher du bouton.
- **Signaler un problème** copie un message (version, départ, destination, étape, niveau) sans position ni donnée personnelle.
- Préférences, récents et trajet en cours restent dans le `localStorage` de l'appareil.

## Limites connues

- Pas encore essayé sur un vrai iPhone ni sur Android pour le clavier et la fluidité : les vérifications ont été faites dans Chrome en simulant le téléphone.
- Le graphe ne compte que 3 liaisons extérieures entre les pavillons V1 et P1 : le choix « Extérieur » ne change un trajet que si celui-ci peut passer dehors.
- Un trajet ne peut sortir du pavillon principal que par les sorties documentées dans le graphe. Ajouter des sorties dans le panel admin règle cela sans toucher au code.
- Les chemins extérieurs sont tous au niveau 1, et seuls les escaliers sont exclus du mode « sans escalier » (OpenStreetMap ne donne ni pente ni déneigement).
- Aucun nœud n'est encore saisi dans le pavillon Alphonse-Desjardins : on y voit les plans, sans guidage.

## Vérifier

Depuis la racine du dépôt, sur la branche `projet-libre-8web101` :

```bash
npm test
```

```bash
npm run e2e
```

`npm run e2e` rejoue un parcours complet (recherche, départ, aperçu, guidage, arrivée) sur téléphone puis sur ordinateur, dans Chrome (`CHROME_PATH` pour un autre emplacement). Il n'est pas lancé par la CI.

À la main : `python3 -m http.server 8000`, puis `http://localhost:8000/communaute/?nosw=1` (`nosw=1` coupe le service worker pendant le développement).
