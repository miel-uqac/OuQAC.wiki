> Fonctionnalité développée dans le cadre du projet libre 8WEB101 (automne 2026) par Malo Besson. Elle est intégrée à la branche d'équipe [`projet-libre-8web101`](https://github.com/miel-uqac/OuQAC/tree/projet-libre-8web101) par la PR [#5](https://github.com/miel-uqac/OuQAC/pull/5) (mergée le 4 décembre 2026). Elle n'est pas encore dans `main`.
> Sources de cette page : [`docs/liens-destination.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/liens-destination.md) et [`docs/convention-niveaux.md`](https://github.com/miel-uqac/OuQAC/blob/projet-libre-8web101/docs/convention-niveaux.md).

Cette page regroupe deux conventions liées : **ouvrir l'application directement sur un trajet** par son adresse, et **nommer les étages en « niveaux »**, comme l'UQAC.

## Liens de destination

On peut ouvrir le panel communauté sur un itinéraire en ajoutant des paramètres à son adresse :

| Adresse | Effet |
|---|---|
| `communaute/?vers=P1-4000` | La destination P1-4000 est choisie. |
| `communaute/?depuis=Entrée%20Est&vers=Cafétéria` | Le départ et la destination sont choisis. |
| `communaute/` | Comportement habituel. |

L'utilisateur voit l'aperçu du trajet et lance lui-même le guidage : il ne démarre jamais tout seul. La racine du site (`index.html`) redirige vers `communaute/` en gardant ces paramètres.

### À quoi ça sert

- **QR codes** : un QR code collé à une entrée (`?depuis=Entrée Est`) ou sur une affiche d'événement (`?vers=P1-4000`) contient simplement un de ces liens. L'appareil photo du téléphone suffit pour l'ouvrir.
- **Partage** : envoyer un trajet par courriel, Moodle ou Discord.

### Règles

- Les noms sont ceux des nœuds du graphe (champ `name`), comparés **sans tenir compte des majuscules, des accents ni des espaces en trop** : `?vers=v2-1450` fonctionne.
- La comparaison est **exacte** : `?vers=P1-4` n'ouvre pas `P1-40`.
- Tout nœud nommé convient : salle, toilettes, lieu courant, ou une entrée nommée « Entrée Est ».
- Nom introuvable : un message « Lieu introuvable : … » s'affiche en haut de l'écran et est annoncé par les lecteurs d'écran. Le reste de l'application fonctionne.
- Si deux nœuds portent le même nom, le premier trouvé est utilisé, sans avertissement. Il faut donc des noms uniques dans le graphe (le validateur du panel admin les contrôle, voir [[Validation du graphe]]).

### Écrire un lien correctement

Les espaces et les accents doivent être encodés (`Entrée Est` devient `Entr%C3%A9e+Est`). La fonction `buildDestinationUrl` de `shared/js/links.js` le fait :

```bash
node --input-type=module -e "import { buildDestinationUrl } from './shared/js/links.js'; console.log(buildDestinationUrl('https://miel-uqac.github.io/OuQAC/communaute/', { depuis: 'Entrée Est', vers: 'Cafétéria' }))"
```

Résultat : `https://miel-uqac.github.io/OuQAC/communaute/?depuis=Entr%C3%A9e+Est&vers=Caf%C3%A9t%C3%A9ria`

Le site GitHub Pages est publié depuis `main`, qui n'a pas encore cette fonctionnalité. En local : `http://localhost:8000/communaute/?vers=P2-1`.

### Avec l'application mobile (PR #17)

- Si un trajet vers la même destination est en cours, le lien le **reprend** à l'étape où on en était. Avec un autre départ, il ouvre un **nouvel aperçu** (`shouldResumeOverLink`, `communaute/js/flow.js`).
- Un troisième paramètre, `?action=`, sert aux raccourcis de l'icône installée : `toilettes`, `ascenseur`, `reprendre`. Seule cette liste fermée est acceptée (`parseActionParam`). Un lien de trajet garde la priorité.

## Convention des niveaux

OùQAC désigne les étages par leur **niveau**, comme l'UQAC sur ses plans et dans ses codes de salle.

| Valeur dans les données (`floor`) | Affiché dans l'application | Sur place à l'UQAC |
|---|---|---|
| `"0"` | Niveau 0 | NIVEAU 0 |
| `"1"` | Niveau 1 | NIVEAU 1, salles `P1-…`, `V1-…` |
| `"2"` | Niveau 2 | NIVEAU 2, salles `P2-…` |

La valeur stockée et le texte affiché sont **le même nombre**.

### Pourquoi

Avant, l'interface affichait « Étage N+1 » (convention nord-américaine), alors que les consignes d'itinéraire affichaient la valeur brute. Pour la salle V1-1010 (`"floor": "1"`), le menu indiquait « Étage 2 » et la consigne « jusqu'à l'étage 1 » : deux nombres pour le même endroit. Parler en niveaux supprime ce décalage et correspond à ce qu'on lit sur les portes.

### Pour la saisie du graphe

Dans le panel admin, choisir le niveau qui correspond au **premier chiffre du code de salle** : `P1-4000` est au niveau 1.

### Où c'est appliqué

| Fichier | Texte |
|---|---|
| `admin/index.html`, `admin/js/views/ui.js` | Sélecteur et liste des nœuds : « Niveau N » |
| `communaute/` | Menu des niveaux, consignes « Prendre l'ascenseur jusqu'au niveau N », bouton « Je suis au niveau N » |
| `communaute/js/controllers/routeController.js` | Les virages disent « Tourner à gauche près de P1-C1 » (et non plus « au niveau de », devenu ambigu) |

## Tests

```bash
node --test tests/links.test.js
```
