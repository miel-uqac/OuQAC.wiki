> Procédure développée dans le cadre du projet libre 8WEB101 (automne 2026), pour la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101). Elle n'est pas dans `main`.
> Explication complète du service worker : [`docs/pwa.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/pwa.md). Cette page n'en garde que la liste à suivre au moment de modifier un plan ou un fichier.

Le panel communauté fonctionne hors ligne grâce à un service worker (`communaute/sw.js`) qui range une copie des fichiers dans le navigateur. Si on change un fichier sans prévenir ce service worker, les utilisateurs qui ont déjà visité le site peuvent continuer à voir l'ancienne version, ou perdre le mode hors ligne.

## Qu'est-ce qui demande une action ?

| Ce que tu changes | Ce qu'il faut faire |
|---|---|
| `graph.json`, un fichier JS, CSS ou HTML existant | **Rien.** Ces fichiers sont servis « réseau d'abord » : en ligne, la nouvelle version arrive au prochain chargement. |
| Un **plan SVG modifié** (même nom de fichier) | Incrémenter `CACHE_VERSION`. |
| Un fichier **ajouté, renommé ou supprimé** (nouveau plan, nouveau module JS...) | Mettre à jour `PRECACHE_URLS` **et** incrémenter `CACHE_VERSION`. |
| Une **version de librairie** changée dans `index.html` (Leaflet, Font Awesome...) | Mettre la même URL dans `PRECACHE_URLS` et incrémenter `CACHE_VERSION`. |

Pourquoi les plans ? Ils sont servis « cache d'abord » (11 Mo environ, ils changent rarement) : si le nom ne change pas et que la version du cache non plus, le navigateur resservira l'ancien.

## Les étapes

1. **Faire la modification** (par exemple remplacer `plans/pp/pp_nv3.svg`).
2. **Si un nom de fichier a changé** : ouvrir `communaute/sw.js` et mettre à jour la liste `PRECACHE_URLS` (ajouter le nouveau chemin, retirer l'ancien s'il n'est plus utilisé). Les chemins sont relatifs à `communaute/` : `'../plans/pp/pp_nv3.svg'`.
3. **Incrémenter `CACHE_VERSION`** dans le même fichier : `'ouqac-v1'` devient `'ouqac-v2'`. C'est ce changement d'un seul octet qui pousse le navigateur à installer le nouveau cache, puis à supprimer l'ancien.
4. **Lancer les tests** :
   ```bash
   npm test
   ```
   (ou seulement `node --test tests/pwa.test.js`). Le test nomme le fichier manquant si tu as oublié l'étape 2. **Aucun test ne vérifie l'étape 3** : c'est à la relecture de la PR de le contrôler.
5. **Ouvrir la PR** vers `projet-libre-8web101`, en cochant la case « plan SVG ou fichier du panel communauté changé » du modèle de PR.
6. **Vérifier dans le navigateur** (voir plus bas).

## Exemple réel : merger `modifs-carte`

La branche `modifs-carte` (Nicolas) déclare dans `shared/js/config.js` les plans recadrés `pp_nv3-cropped.svg` et `pp_nv4-cropped.svg`. Le précache, lui, ne liste que `pp_nv3.svg` et `pp_nv4.svg`. Après le merge, le test échoue :

```
✖ chaque plan déclaré dans shared/js/config.js est précaché
```

Correction : dans `PRECACHE_URLS`, ajouter `'../plans/pp/pp_nv3-cropped.svg'` et `'../plans/pp/pp_nv4-cropped.svg'` (retirer les deux anciens si plus aucune page ne les utilise), puis passer `CACHE_VERSION` à la valeur suivante, et relancer `npm test`.

## Vérifier dans le navigateur

Tester en **navigation privée** (aucun cache de visites précédentes) puis, pour la mise à jour, dans une fenêtre normale :

1. Lancer le serveur local : `python3 -m http.server 8000`, ouvrir `http://localhost:8000/communaute/`.
2. Outils de développement, onglet *Application* :
   - *Service workers* : `sw.js` est « activated and is running ». Cocher **Update on reload** pendant le développement.
   - *Cache storage* : il ne reste que le cache de la **nouvelle** version (`ouqac-v2`), avec le bon nombre d'entrées. L'ancien est supprimé à l'activation.
3. Simuler le hors ligne : cocher *Offline* (onglet *Network*) et recharger : la carte, les plans et le calcul d'itinéraire doivent marcher.
4. Sur un utilisateur qui avait déjà visité le site : la mise à jour est silencieuse (aucun message), donc un **second chargement** peut être nécessaire pour voir le nouveau plan.

Si le test hors ligne échoue alors que l'installation semble réussie, c'est presque toujours un fichier de `PRECACHE_URLS` qui n'existe pas : l'installation est « tout ou rien » et l'ancienne version reste en place.
