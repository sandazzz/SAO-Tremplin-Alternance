# Fiche de cadrage - SAO

Algorithmie comparative - M2 Dev Manager Full Stack - EFREI Bordeaux - 2026-2027 - Alexandre STOPPINI

Copiez ce fichier à la racine du dépôt de votre équipe sous le nom `FICHE_DE_CADRAGE.md` puis remplissez-le ensemble. Il se pousse au plus tard le vendredi 27 novembre 2026 au soir. Un exemple rempli est dans `FICHE_DE_CADRAGE_exemple.md`.

Les choix de cette fiche sont ceux de l'équipe : les approches, les prédictions, les seuils. L'IA peut vous aider à la mettre en forme, pas à choisir à votre place. Remplacez chaque `...` ; une ligne incertaine vaut mieux qu'une case vide. Vous pourrez la corriger plus tard : dites-le dans un commit.

## 1. L'équipe

- Nom de l'équipe : SAO
- Adresse du dépôt : https://github.com/sandazzz/SAO-Tremplin-Alternance

| Prénom et nom | Brique dont il ou elle est responsable |
| --- | --- |
| Sandarisoa Rakotovelo | Brique 3 — Parcourir un réseau |
| Amine Sbai | Brique 4 — Optimiser sous contrainte |
| Oumou Touré | Briques 1 et 2 — Retrouver ; Ordonner et prioriser |

En trio, chacun est responsable d'au moins une brique ; en duo, chacun en a deux. Le responsable porte les commits, l'ADR et les questions de sa brique : au pitch du 5 mars, c'est lui qui répond.

## 2. Le sujet

- 5 — Tremplin Alternance, le rapprochement des offres et des candidats.
- Le client, en une ligne (l'entreprise, son activité) : Tremplin Alternance, entreprise fictive qui rapproche alternants et entreprises en Nouvelle-Aquitaine, avec 150 000 offres et 300 000 candidats.
- Sa question, telle que le cahier des charges la pose : « Peut-on calculer les recommandations de 300 000 candidats chaque nuit ou faut-il les calculer à la demande ? Avec quelle architecture ? »
- Ce que votre application vise à lui faire gagner : réduire le temps de calcul des recommandations afin de proposer les dix offres les plus pertinentes à chaque candidat en moins de 8 heures pour un traitement nocturne, ou en moins de 500 ms pour un calcul à la demande. Améliorer également la recherche d'offres en prenant en compte les fautes de frappe.


## 3. Les données

- D'où elles viennent : votre générateur, dans `bench/`, écrit avec le prompt de votre sujet (`PROMPT_GENERATEUR.md`) ; sa graine : ...
- Si vous partez de données ouvertes : la source et la licence : ...

| Échelle | Ce qu'elle représente | Les volumes (ceux du cahier des charges) |
| --- | --- | --- |
| Petite | ... | ... |
| Moyenne | ... | ... |
| Grande | ... | ... |

## 4. Les quatre briques

Une section par brique. Les deux approches se choisissent dans la liste du cours de la famille, recopiée dans votre cahier des charges ; une troisième peut venir d'ailleurs (un moteur de recherche dédié, une bibliothèque, une base de graphes), mesurée comme les autres. La prédiction s'écrit maintenant, avant toute mesure : une prédiction fausse ne coûte rien, elle se compare à la mesure dans l'ADR.

### Brique 1 - Retrouver : ...

| | |
| --- | --- |
| Le besoin du client, en une phrase | ... |
| Le critère d'acceptation (le seuil chiffré) | ... |
| La taille du problème aux trois échelles | petite : ... ; moyenne : ... ; grande : ... |
| Approche A | ... |
| Approche B | ... |
| Une troisième approche, si vous en mesurez une | ... |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | ... |
| L'instance de référence : sa taille, ce qu'elle doit piéger | ... |
| Le ou la responsable | Oumou Touré |

### Brique 2 - Ordonner et prioriser : ...

| | |
| --- | --- |
| Le besoin du client, en une phrase | ... |
| Le critère d'acceptation (le seuil chiffré) | ... |
| La taille du problème aux trois échelles | petite : ... ; moyenne : ... ; grande : ... |
| Approche A | ... |
| Approche B | ... |
| Une troisième approche, si vous en mesurez une | ... |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | ... |
| L'instance de référence : sa taille, ce qu'elle doit piéger | ... |
| Le ou la responsable | Oumou Touré |

### Brique 3 - Parcourir un réseau : ...

| | |
| --- | --- |
| Le besoin du client, en une phrase | ... |
| Le critère d'acceptation (le seuil chiffré) | ... |
| La taille du problème aux trois échelles | petite : ... ; moyenne : ... ; grande : ... |
| Approche A | ... |
| Approche B | ... |
| Une troisième approche, si vous en mesurez une | ... |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | ... |
| L'instance de référence : sa taille, ce qu'elle doit piéger | ... |
| Le ou la responsable | Sandarisoa Rakotovelo |

### Brique 4 - Optimiser sous contrainte : ...

| | |
| --- | --- |
| Le besoin du client, en une phrase | ... |
| Le critère d'acceptation (le seuil chiffré) | ... |
| La taille du problème aux trois échelles | petite : ... ; moyenne : ... ; grande : ... |
| Approche A | ... |
| Approche B | ... |
| Une troisième approche, si vous en mesurez une | ... |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | ... |
| L'instance de référence : sa taille, ce qu'elle doit piéger | ... |
| Le ou la responsable | Amine Sbai |

Si votre brique 4 est un problème de chargement (le sac à dos), la valeur des éléments n'est pas partout égale à leur poids : sinon, tous les rapports valeur sur poids valent 1 et le glouton par ratio ne départage rien.

## 5. Le premier sprint, jusqu'au 2 décembre

Un ticket est une tâche qu'une personne finit en une séance au plus. Il est fini quand son test passe, que son responsable l'explique sans l'IA et que le journal IA est à jour.

| Ticket | Brique | Qui | Fini quand |
| --- | --- | --- | --- |
| ... | ... | ... | ... |
| ... | ... | ... | ... |
| ... | ... | ... | ... |

Les sprints suivants se planifient dans `BACKLOG.md`, au début de chaque séance.

## 6. L'IA dans l'équipe

- Le ou les outils que l'équipe utilise : ...
- Le fichier de contexte que vous donnez à l'IA (`CLAUDE.md`, `AGENTS.md` ou un texte à coller en tête de chaque conversation) et son chemin dans le dépôt : ...
- Où vous commitez l'export complet de vos conversations, à chaque séance : `conversations-ia/`
- Une règle que l'équipe s'impose avec l'IA, en plus de celles du cours : ...

## 7. Vos questions pour le 2 décembre

- ...
