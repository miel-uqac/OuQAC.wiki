> Travail réalisé dans le cadre du projet libre 8WEB101 (automne 2026) par Malo Besson, pour la séance « Tests d'utilisabilité et d'expérience ». Il vit **uniquement** sur la branche [`feat/tests-utilisateurs`](https://github.com/miel-uqac/OuQAC/tree/feat/tests-utilisateurs), qui reste ouverte et séparée : il n'est pas destiné à être mergé dans la branche d'équipe.
> Protocole complet : [`docs/tests-utilisabilite/`](https://github.com/miel-uqac/OuQAC/tree/feat/tests-utilisateurs/docs/tests-utilisabilite). Code du test : [`tests-utilisateurs/`](https://github.com/miel-uqac/OuQAC/tree/feat/tests-utilisateurs/tests-utilisateurs).

## La question posée

Est-ce qu'un étudiant de l'UQAC qui n'a jamais vu OùQAC peut l'utiliser pour trouver son chemin, **sans aide**, dans des situations réalistes de campus ?

## La méthode

Un **test à distance non modéré** : le participant ouvre une adresse sur son téléphone ou son ordinateur. L'application lui donne une tâche à la fois, **détecte seule la réussite**, puis enchaîne jusqu'au questionnaire final. Un repli **modéré** (en présence) est prévu pour la démonstration en classe.

Cette méthode permet de faire passer plus de personnes, plus vite. Elle ne permet pas la pensée à voix haute ni les relances : une question ouverte en fin de test compense en partie.

## Les hypothèses

Chaque hypothèse dit à l'avance ce qui la réfuterait.

| | Hypothèse | Réfutée si |
|---|---|---|
| H1 | Au moins 4 personnes sur 5 lancent un itinéraire entre deux salles de pavillons différents en moins de 90 s | Moins de 3 sur 5, ou temps médian au-delà de 90 s |
| H2 | Au moins 3 personnes sur 5 trouvent l'option « sans escalier » seules | Moins de 3 sur 5, ou plus de 30 s de recherche |
| H3 | Au moins 4 personnes sur 5 localisent une salle sans construire d'itinéraire en moins de 60 s | Moins de 3 sur 5, ou la majorité construit un itinéraire inutile |
| H4 | La satisfaction globale est acceptable | Score SUS moyen sous 68 |

## Les tâches

Une base de **24 scénarios**, répartis en cinq catégories : recherche, plan, itinéraire, accessibilité et guidage. Chaque participant en reçoit **5**, tirés au hasard à raison d'un par catégorie. Exemples :

| Tâche | Ce qu'on demande |
|---|---|
| T1 | Itinéraire entre deux salles de deux niveaux |
| T2 | Itinéraire adapté à un fauteuil roulant |
| T3 | Localiser une salle sans itinéraire |
| T4 | Changer de niveau |
| T5 | Passer par l'extérieur |
| T6 | Trouver des toilettes |
| T7 | Suivre le guidage jusqu'à l'arrivée (scénario déjà commencé) |
| T8 | Se repérer pendant un guidage (scénario déjà commencé) |

Les scénarios « déjà commencés » placent le participant en plein guidage, pour tester la suite du parcours sans lui faire refaire le début.

## Les mesures

| Mesure | Question | Outil |
|---|---|---|
| Efficacité | La tâche est-elle réussie ? | Détection automatique dans l'application |
| Efficience | Combien d'effort ? | Durée et nombre d'actions, tracés par le test |
| Satisfaction par tâche | Était-ce facile ? | SEQ (une question de 1 à 7 après chaque tâche) |
| Satisfaction globale | L'outil est-il utilisable ? | SUS (10 questions, en fin de test) |

Limite assumée : la détection automatique voit que le bon écran est **affiché**, pas que le participant l'a **compris**. La question ouverte finale sert à repérer ces cas.

## Comment ça marche techniquement

- Le test charge l'application réelle avec un paramètre `?testSession=…`. Un bouton « Consigne 1/N » rappelle la tâche en cours.
- Entre deux tâches, la mémoire de l'application (trajet, préférences) est vidée, pour que chaque tâche parte du même état.
- La réussite de chaque tâche, sa durée, les actions effectuées et les réponses SEQ et SUS sont enregistrées pour l'analyse, sans donnée personnelle (identifiant de session anonyme).

## Où en est le test

| Étape | État |
|---|---|
| Protocole, tâches, mesures, questionnaire | Rédigés |
| Application de test (`tests-utilisateurs/`) | Prête |
| Consentement, script d'accueil, recrutement, grille d'observation | Rédigés |
| Analyse et rapport (`08-analyse.md`, `09-rapport.md`) | À remplir après les passages |

## Limites

- Petit échantillon (3 à 5 personnes) : les scores sont indicatifs, pas statistiques.
- Pas de pensée à voix haute en non modéré.
- Le site GitHub Pages (`main`) n'est pas à jour : le test utilise la version de la branche `feat/tests-utilisateurs`.
