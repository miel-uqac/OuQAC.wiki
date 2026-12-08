> Règles mises en place dans le cadre du projet libre 8WEB101 (automne 2026), sur la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101). Elles ne sont pas dans `main`.
> PR d'origine : [#10 (M6 quater, CONTRIBUTING, modèle de PR et CODEOWNERS)](https://github.com/miel-uqac/OuQAC/pull/10). Texte complet : [`CONTRIBUTING.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/CONTRIBUTING.md).

Cette page résume comment proposer un changement, et explique les trois fichiers qui encadrent les pull requests : `CONTRIBUTING.md`, le modèle de PR et `CODEOWNERS`.

## Le parcours d'un changement

1. Partir à jour de `projet-libre-8web101` : `git switch projet-libre-8web101 && git pull`.
2. Créer une branche avec le bon préfixe (tableau ci-dessous).
3. Faire des commits courts, chacun avec un message `type: phrase en français`.
4. Vérifier en local : `npm test` et `npm run lint` (voir [[Outillage : tests, ESLint et CI]]), puis tester à la main dans le navigateur.
5. Pousser la branche et ouvrir la PR **vers `projet-libre-8web101`**, jamais vers `main`. En brouillon (*draft*) si le travail n'est pas fini.
6. Remplir la liste du modèle de PR, attendre la CI verte et au moins une relecture d'un autre membre de l'équipe.
7. Après le merge, la branche peut être supprimée (bouton « Delete branch » de la PR). L'historique reste dans la base et sur la page de la PR, et le bouton « Restore branch » la recrée si besoin.

**Pourquoi jamais `main` ?** `main` est la version rendue au client et celle que publie GitHub Pages. L'équipe intègre son travail dans `projet-libre-8web101`, qui ne rejoindra `main` qu'une fois validée.

## Nommer sa branche

| Préfixe | Usage | Exemple |
|---|---|---|
| `feat/` | nouvelle fonctionnalité | `feat/marqueurs-interactifs` |
| `fix/` | correction de bug | `fix/bugs-admin` |
| `docs/` | documentation seulement | `docs/wiki-astar` |
| `chore/` | outillage, dépendances, hygiène du dépôt | `chore/ci-outillage` |

Les mêmes mots servent de type dans les messages de commit :

```
fix: affiche les niveaux dans les messages du validateur
feat: ajoute la logique des liens de destination
```

## Le modèle de pull request

`.github/PULL_REQUEST_TEMPLATE.md` pré-remplit la description de chaque nouvelle PR avec trois parties : ce que fait la PR, la tâche liée (par exemple M5, N6), et **comment vérifier** (branche, URL locale, étapes, résultat attendu).

Sa liste de relecture rappelle les oublis les plus fréquents :

- la PR vise `projet-libre-8web101` ;
- `npm test` et `npm run lint` passent ;
- test à la main dans le navigateur, sur les pages concernées ;
- si un plan SVG ou un fichier du panel communauté a changé : `CACHE_VERSION` et `PRECACHE_URLS` mis à jour (voir [[Mise à jour d'un plan ou d'un fichier précaché]]) ;
- documentation à jour (README, `docs/`, wiki) ;
- conflits avec les autres branches ouvertes vérifiés ;
- brouillon si le travail n'est pas terminé.

## `CODEOWNERS` : qui relit quoi

`.github/CODEOWNERS` associe chaque zone du dépôt à son responsable. GitHub **demande automatiquement sa relecture** quand une PR modifie un de ses fichiers. Si plusieurs lignes correspondent à un fichier, c'est la dernière qui compte.

| Zone | Responsable |
|---|---|
| tout le reste (coordination, outillage, sécurité, documentation) | Malo (@MaleauBSN) |
| moteur d'itinéraire et chargement des données (`routeController.js`, `dataController.js`) | Noé (@no-wayyy) |
| graphe, plans et panel admin (`/graph/`, `/plans/`, `/admin/`) | Nicolas (@SKamRa) |
| interface du panel communauté (`main.js`, `map.js`, `views/`, `nodeController.js`, `style.css`) | William (@WilliamLefebvreAlma) |

## Conflits et graphe

- Si deux branches modifient les mêmes lignes, **celle qui est mergée en second** résout le conflit, en gardant ce que voulaient les deux côtés, puis relance `npm test`.
- `graph/graph.json` est produit par le panel admin (bouton « Sauvegarder »). On évite de le modifier à la main, et on lance « Valider le graphe » avant de le commiter (voir [[Validation du graphe]]).
