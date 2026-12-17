> Procédure développée dans le cadre du projet libre 8WEB101 (automne 2026), pour la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101). Elle n'est pas dans `main`.
> Depuis la PR [#17](https://github.com/miel-uqac/OuQAC/pull/17) (mergée le 16 décembre 2026), la liste de précache est **générée** : l'ancienne méthode manuelle (`PRECACHE_URLS` et `CACHE_VERSION` écrits dans `sw.js`) n'existe plus.
> Explication complète du service worker : [`docs/pwa.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/pwa.md).

Le panel communauté fonctionne hors ligne grâce à un service worker (`communaute/sw.js`) qui range une copie des fichiers dans le navigateur. La liste de ces fichiers, et le numéro de version du cache, sont dans **`communaute/precache.js`, un fichier généré** : on ne l'écrit jamais à la main.

## La règle à retenir

**Après toute modification d'un fichier du panel communauté, d'un plan ou du graphe : lancer `npm run precache`, puis committer `communaute/precache.js` avec le reste.**

```bash
npm run precache
```

C'est tout. Il n'y a plus de liste ni de version à tenir à jour à la main.

## Ce que fait `npm run precache`

Le script `scripts/gen-precache.mjs` :

1. **trouve les fichiers** :
   - les modules JavaScript, en suivant les `import` depuis `communaute/js/main.js` (un nouveau module ne peut pas être oublié) ;
   - les plans déclarés dans la configuration (plans en couleur compris) ;
   - `graph/graph.json` et `graph/exterieur.json` ;
   - les bibliothèques des CDN, lues dans `communaute/index.html`, et les polices de Font Awesome ;
2. **calcule une version** : une empreinte SHA-256 du contenu de tous ces fichiers. Un seul octet modifié donne une nouvelle version ;
3. **écrit** `communaute/precache.js`.

## Pourquoi c'est sûr

| Situation | Ce qui se passe |
|---|---|
| Un fichier change | Nouvelle version, donc nouveau cache entier `ouqac-<empreinte>`. |
| Un fichier manque pendant le téléchargement | L'installation de la nouvelle version échoue. L'ancienne, complète, reste active. « Réessayer » ne retélécharge que ce qui manque. |
| La personne est en plein guidage | La nouvelle version attend. Elle s'applique à la fin du trajet (bannière « appliquée à la fin du trajet »). |
| Après l'activation | Graphe, plans et scripts viennent tous du cache de la même version : jamais un nouveau graphe avec d'anciens plans. |

Seules les tuiles du fond de carte OpenStreetMap passent par le réseau : hors ligne, le fond de carte manque, les plans restent.

## Si j'oublie

`npm test` lance `npm run precache:check`, qui **échoue si `precache.js` n'est pas à jour**. La CI le refuse donc dans la PR. Correction : lancer `npm run precache` et committer le fichier.

En cas de **conflit de merge** sur `communaute/precache.js` : ne pas le résoudre à la main. Prendre n'importe quelle des deux versions, puis relancer `npm run precache`.

## Pendant le développement

Le service worker garde les anciens fichiers en cache, ce qui peut cacher une modification. Deux solutions :

- ajouter **`?nosw=1`** à l'adresse (`http://localhost:8000/communaute/?nosw=1`) : le service worker est désactivé et ses caches vidés ;
- ou relancer `npm run precache` après chaque modification, puis recharger.

## Vérifier dans le navigateur

1. `python3 -m http.server 8000`, puis `http://localhost:8000/communaute/` (sans `nosw`).
2. Outils de développement, onglet *Application* :
   - *Service workers* : `sw.js` est « activated and is running » ;
   - *Cache storage* : un seul cache `ouqac-<empreinte>`, dont l'empreinte est celle de `precache.js`.
3. Cocher *Offline* (onglet *Network*) et recharger : la carte, les plans et le calcul d'itinéraire fonctionnent.
