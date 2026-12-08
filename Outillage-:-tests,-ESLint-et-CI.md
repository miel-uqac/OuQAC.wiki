> Outillage ajouté dans le cadre du projet libre 8WEB101 (automne 2026), sur la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101). Il n'est pas dans `main`.
> PR d'origine : [#6 (M5, outillage)](https://github.com/miel-uqac/OuQAC/pull/6) et [#9 (M6 ter, version unique)](https://github.com/miel-uqac/OuQAC/pull/9).

OùQAC reste un site statique : aucune étape de compilation, le navigateur charge directement les fichiers. Node.js ne sert **qu'aux vérifications** (tests et analyse du code). Un visiteur du site n'en a jamais besoin.

## Installer

Il faut Node.js 20.19 ou plus (champ `engines` de `package.json`), puis, une seule fois à la racine du dépôt :

```bash
npm install
```

Cela installe les trois dépendances de développement : `eslint`, `@eslint/js` et `globals`. Elles vont dans `node_modules/`, ignoré par git.

## Les trois commandes

| Commande | Ce qu'elle fait |
|---|---|
| `npm start` | Lance le serveur local `python3 -m http.server 8000`. Ouvrir ensuite `http://localhost:8000/communaute/` ou `/admin/`. |
| `npm test` | Lance tous les fichiers `tests/*.test.js` avec l'exécuteur de tests intégré à Node (`node --test`), sans librairie externe. |
| `npm run lint` | Lance ESLint sur tout le dépôt. |

## Les tests

| Fichier | Ce qu'il vérifie |
|---|---|
| `tests/graphValidator.test.js` | Le validateur du graphe et le vrai `graph/graph.json` (voir [[Validation du graphe]]). |
| `tests/links.test.js` | Les liens de destination `?depuis=` et `?vers=`. |
| `tests/places.test.js` | Les lieux courants (voir [[Lieux courants]]). |
| `tests/pwa.test.js` | Chaque fichier déclaré est bien précaché (voir [[Mise à jour d'un plan ou d'un fichier précaché]]). |
| `tests/version.test.js` | Le numéro de version n'a qu'une seule source (voir plus bas). |

Pour un seul fichier : `node --test tests/pwa.test.js`.

## ESLint

La configuration est dans `eslint.config.js`. Elle part des règles recommandées d'ESLint (`js.configs.recommended`) : variable non définie, code inatteignable, etc.

- **Erreur** (la CI échoue) : toutes les règles recommandées, en particulier `no-undef`. C'est elle qui a trouvé la variable `newLatLngs` jamais déclarée dans `admin/js/controllers/pathController.js`, corrigée par la PR #12.
- **Simple alerte** : `no-unused-vars` (variables et imports inutilisés). Le code existant en contient beaucoup ; on le nettoie par étapes sans bloquer les PR.

Le fichier décrit aussi l'environnement de chaque partie, pour qu'ESLint sache quelles variables globales existent :

| Fichiers | Environnement |
|---|---|
| `admin/`, `communaute/`, `shared/` | modules ES du navigateur, plus `L` (Leaflet, chargé par une balise `<script>`) |
| `communaute/js/pwa.js` | script classique (pas un module) |
| `communaute/sw.js` | service worker |
| `tests/`, `eslint.config.js` | Node |

Sont ignorés : `node_modules/`, `Prise en main/` (tutoriels) et les sorties locales `brag-output-*/`.

## La CI (GitHub Actions)

Le fichier `.github/workflows/ci.yml` définit un seul travail, `verifier`, qui tourne sur une machine Ubuntu de GitHub :

1. récupère le code ;
2. installe Node 22 et les dépendances (`npm ci`, qui suit exactement `package-lock.json`) ;
3. lance `npm run lint` ;
4. lance `npm test`.

Il se déclenche sur **chaque pull request** vers `projet-libre-8web101` ou `main`, et à **chaque push** sur `projet-libre-8web101`. Le résultat (coche verte ou croix rouge) s'affiche en bas de la PR. Une croix rouge se lit en cliquant sur « Details » : la ligne qui commence par `✖` nomme le test ou la règle en échec.

Le workflow n'a que la permission de **lire** le dépôt (`permissions: contents: read`) : même s'il était détourné, il ne pourrait rien modifier.

## Un seul numéro de version

Le numéro de version de l'application est écrit dans `shared/js/version.js` (`APP_VERSION`). Le panel admin l'importe pour l'inscrire dans les métadonnées du `graph.json` exporté.

Pour publier une nouvelle version, changer **ce fichier et** le champ `version` de `package.json`. `tests/version.test.js` vérifie que :

- la version est au format `MAJEUR.MINEUR.CORRECTIF` ;
- le panel admin utilise bien la valeur de `version.js` ;
- `package.json` porte le même numéro.

Avant, la version était recopiée à plusieurs endroits et pouvait diverger sans que personne ne le voie.

## Le `.gitignore`

Il empêche de commiter par erreur : les fichiers macOS (`.DS_Store`), les réglages locaux d'éditeur, `node_modules/`, les journaux, les sorties de génération locales et **les fichiers de secrets** (`.env`, `.env.*`).

## Ce qui n'est pas publié sur GitHub Pages

`_config.yml` exclut du site public ce qui ne sert qu'aux développeurs : `Prise en main/`, `tests`, `package.json`, `package-lock.json`, `eslint.config.js`, `node_modules`. Attention : ajouter un fichier `.nojekyll` à la racine désactiverait cette exclusion. GitHub Pages publie depuis `main` : l'exclusion ne prendra effet que lorsque `main` recevra ce fichier.
