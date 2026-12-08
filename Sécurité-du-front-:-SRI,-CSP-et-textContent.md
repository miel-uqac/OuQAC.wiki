> Mesures ajoutées dans le cadre du projet libre 8WEB101 (automne 2026), sur la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101). Elles ne sont pas dans `main`.
> PR d'origine : [#7 (M6, SRI et hygiène)](https://github.com/miel-uqac/OuQAC/pull/7) et [#8 (M6 bis, textContent et CSP)](https://github.com/miel-uqac/OuQAC/pull/8).

OùQAC n'a pas de serveur applicatif : tout se passe dans le navigateur. Les risques restants viennent donc de deux sources : **les librairies chargées depuis des CDN** (Leaflet, Font Awesome...) et **les données affichées** (noms de nœuds venant de `graph.json` ou d'un fichier importé dans le panel admin). Trois mesures couvrent ces deux sources, dans les deux panels.

## 1. SRI : vérifier les fichiers des CDN

Chaque `<script>` et `<link>` qui pointe vers un CDN porte un attribut `integrity` :

```html
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
        integrity="sha384-cxOPjt7s7Iz04uaHJceBmS+qpjv2JkIHNVcuOrM+YHwZOmJGBXI00mdUXEq65HTH"
        crossorigin="anonymous"></script>
```

Le navigateur calcule l'empreinte SHA-384 du fichier reçu et **refuse de l'exécuter** si elle ne correspond pas. Si le CDN est piraté ou sert un autre fichier, le site ne charge pas le code modifié. `crossorigin="anonymous"` est obligatoire pour que le navigateur puisse faire cette vérification sur un autre domaine.

Fichiers protégés : `leaflet.css`, `leaflet.js` et `Leaflet.ImageOverlay.Rotated.js` dans les deux panels, plus la feuille de style de Font Awesome dans le panel communauté. Avant ce changement, l'admin n'avait d'empreinte que sur la CSS de Leaflet, et ni le plugin de rotation ni Font Awesome n'en avaient. Les empreintes ont été calculées sur les fichiers réels des CDN.

**En pratique :** si on change la version d'une librairie, il faut recalculer l'empreinte, sinon la librairie ne se charge plus du tout. Par exemple :

```bash
curl -s https://unpkg.com/leaflet@1.9.4/dist/leaflet.js | openssl dgst -sha384 -binary | openssl base64 -A
```

puis écrire `sha384-` suivi du résultat. Penser aussi à `PRECACHE_URLS` et `CACHE_VERSION` dans `communaute/sw.js` (voir [[Mise à jour d'un plan ou d'un fichier précaché]]).

## 2. CSP : limiter ce que la page a le droit de charger

Chaque `index.html` déclare une *Content Security Policy* dans une balise `<meta http-equiv="Content-Security-Policy">`. C'est une liste blanche : tout ce qui n'y figure pas est bloqué par le navigateur.

| Directive | Autorisé | Pourquoi |
|---|---|---|
| `default-src` | `'self'` | Par défaut, seulement les fichiers du site lui-même. |
| `script-src` | le site, `unpkg.com`, `cdn.jsdelivr.net` | Leaflet et son extension de rotation. Aucun script en ligne (`onclick="..."`, `<script>` sans `src`) n'est autorisé. |
| `style-src` | le site, `unpkg.com`, `cdnjs.cloudflare.com`, `'unsafe-inline'` | Feuilles de Leaflet et Font Awesome. `'unsafe-inline'` reste nécessaire car le code et Leaflet posent des styles directement sur les éléments. |
| `font-src` | `cdnjs.cloudflare.com` | Polices des icônes Font Awesome. |
| `img-src` | le site, `data:`, `blob:`, `tile.openstreetmap.org`, `unpkg.com` | Plans SVG, tuiles OpenStreetMap, icônes de marqueurs Leaflet. |
| `connect-src` | `'self'` | `fetch` ne peut lire que le site (par exemple `graph.json`). |
| `worker-src`, `manifest-src` | `'self'` | Service worker et manifeste de la PWA. |
| `object-src` | `'none'` | Aucun plugin (`<object>`, `<embed>`). |
| `base-uri`, `form-action` | `'self'` | Empêche de détourner les adresses relatives ou l'envoi des formulaires. |

**En pratique :** si on ajoute une ressource externe (nouveau CDN, nouvelle source de tuiles), il faut l'ajouter à la bonne directive dans les **deux** `index.html`. Sinon elle est bloquée et la console du navigateur affiche « Refused to load ... because it violates the following Content Security Policy directive ».

## 3. `textContent` plutôt que `innerHTML`

Dans `admin/js/views/ui.js`, les noms de nœuds (liste des salles, liaisons d'un nœud) étaient insérés avec `innerHTML`. Un nom comme `<img src=x onerror=alert(1)>` dans un `graph.json` importé aurait été **interprété comme du HTML et exécuté** (faille XSS).

Ils sont maintenant construits avec `document.createElement` et `textContent`, qui affiche le texte tel quel :

```js
const nodeName = document.createElement('b');
nodeName.textContent = node.userData.name;   // jamais interprété comme du HTML
item.append(nodeName, ' ', nodeDetails);
```

**Règle à suivre :** tout texte qui vient des données (graphe, import, paramètre d'adresse) passe par `textContent`. `innerHTML` reste acceptable pour du HTML écrit en dur dans le code, sans aucune donnée dedans.

## Ce que ces mesures ne couvrent pas

- La CSP passe par une balise `<meta>` car GitHub Pages ne permet pas d'envoyer d'en-têtes HTTP personnalisés. Certaines directives (`frame-ancestors`, `report-uri`) ne fonctionnent pas en `<meta>`.
- `'unsafe-inline'` dans `style-src` laisse passer des styles injectés. Le risque est faible (pas de scripts), mais on pourrait le retirer en déplaçant tous les styles dans des classes CSS.
