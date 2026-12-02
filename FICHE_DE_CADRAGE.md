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

- D'où elles viennent : votre générateur, dans `bench/seed.ts`, écrit avec le prompt de votre sujet (`PROMPT_GENERATEUR.md`)

| Échelle | Ce qu'elle représente | Les volumes (ceux du cahier des charges) |
| --- | --- | --- |
| Petite | Une université  | 5000 offres, 10 000 candidats, 400 compétences |
| Moyenne | Plusieurs académies | 50 000 offres, 100 000 candidats, 400 compétences |
| Grande | Une ville comme Bordeaux | 150 000 offres, 300 000 candidats, 400 compétences |

## 4. Les quatre briques

Les approches, les prédictions et les seuils proposés ci-dessous sont à valider par l'équipe avant les mesures.

### Brique 1 - Retrouver : rechercher une offre

| | |
| --- | --- |
| Le besoin du client, en une phrase | Retrouver les offres qui correspondent aux mots-clés saisis, même avec une faute de frappe. |
| Le critère d'acceptation (le seuil chiffré) | Sur 150 000 offres, 95 % des requêtes répondent en moins de 200 ms ; toutes les requêtes de référence renvoient exactement les offres attendues. |
| La taille du problème aux trois échelles | Petite : 5 000 offres ; moyenne : 50 000 offres ; grande : 150 000 offres. |
| Approche A | Index inversé dans une `Map`, avec parcours du vocabulaire et vérification de la distance d'édition pour les mots recherchés. |
| Approche B | Index de trigrammes pour présélectionner les mots du vocabulaire, puis même vérification de distance d'édition. Prévoir un parcours du vocabulaire lorsque le filtrage ne peut pas garantir le rappel, notamment pour les mots courts. |
| Une troisième approche, si vous en mesurez une | Aucune prévue. |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | À petite échelle, A peut gagner grâce à ses faibles coûts fixes. À moyenne et grande échelle, B devrait gagner si les trigrammes réduisent suffisamment le nombre de mots à vérifier par rapport au parcours complet de A. |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 3 offres : « développeur web », « développeur mobile » et « comptable ». « développeur » et « dévelopeur » doivent chacun retrouver les deux premières sans renvoyer la troisième. |
| Le ou la responsable | Oumou Touré |

### Brique 2 - Ordonner et prioriser : les dix meilleures offres

| | |
| --- | --- |
| Le besoin du client, en une phrase | Sélectionner les dix offres les mieux notées pour chaque candidat, puis déterminer l'ordre d'envoi des notifications. |
| Le critère d'acceptation (le seuil chiffré) | Top 10 exact et ordre de notification conforme à la règle de priorité sur toutes les instances de référence. À grande échelle : moins de 8 h pour traiter les 300 000 candidats en mode nocturne ou moins de 500 ms pour calculer les recommandations d'un candidat à la demande. |
| La taille du problème aux trois échelles | Petite : 5 000 offres × 10 000 candidats ; moyenne : 50 000 × 100 000 ; grande : 150 000 × 300 000. En traitement nocturne, une notification est mise en file par candidat ayant des recommandations. |
| Approche A | Tri complet des offres par score pour chaque candidat, puis tas binaire pour l'ordre d'envoi des notifications. |
| Approche B | Tas min de taille 10 pour sélectionner les offres, puis tri du résultat ; file à seaux pour les notifications si la priorité est un entier dans un intervalle borné. |
| Une troisième approche, si vous en mesurez une | Aucune prévue. |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | B devrait gagner surtout aux échelles moyenne et grande : la sélection passe de `O(n log n)` à `O(n log 10)` pour `n` offres par candidat. Pour `m` notifications et `p` niveaux de priorité, la file à seaux coûte `O(m + p)`, contre `O(m log m)` pour le tas. Mesurer aussi le calcul des scores, commun aux deux approches. |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 2 candidats et 11 offres. Pour le premier, les offres 1 à 9 dominent, et les offres 10 et 11 sont ex æquo : avec départage par identifiant croissant, seules les offres 1 à 10 entrent dans le top. Donner la priorité au second candidat et vérifier que sa notification sort en premier, même si elle est insérée en dernier. |
| Le ou la responsable | Oumou Touré |

### Brique 3 - Parcourir un réseau : le chemin des compétences

| | |
| --- | --- |
| Le besoin du client, en une phrase | Trouver les parcours demandant le moins d'heures d'apprentissage entre les compétences déjà acquises et celles demandées par une offre. |
| Le critère d'acceptation (le seuil chiffré) | Sur un graphe de 400 compétences, 95 % des requêtes répondent en moins de 50 ms ; toutes les distances de référence sont exactes et les compétences inaccessibles sont signalées. |
| La taille du problème aux trois échelles | Petite, moyenne et grande : 400 sommets ; le nombre d'arêtes dépend du graphe généré. Une requête porte sur un couple candidat–offre, échantillonné dans les jeux de la section 3. |
| Approche A | Matrice d'adjacence et Dijkstra simple, initialisé à zéro sur toutes les compétences acquises. |
| Approche B | Listes d'adjacence et Dijkstra avec tas min, avec la même initialisation. |
| Une troisième approche, si vous en mesurez une | Aucune prévue. |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | B devrait gagner aux trois échelles si le graphe est peu dense : `O((V + E) log V)` avec un tas binaire, contre `O(V²)` avec la matrice. Avec 400 sommets à chaque échelle, la densité du graphe compte davantage que le volume d'offres et de candidats pour le temps d'une requête. |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 5 compétences : A→D coûte 9 h, A→B 2 h, B→D 3 h, C→D 4 h, et E est isolée. Depuis A seule, D est à 5 h ; depuis A et C, D est à 4 h. E reste inaccessible. |
| Le ou la responsable | Sandarisoa Rakotovelo |

### Brique 4 - Optimiser sous contrainte : les formations avant l'entretien

| | |
| --- | --- |
| Le besoin du client, en une phrase | Choisir les formations courtes qui maximisent le gain de score d'un candidat pour une offre sans dépasser son budget d'heures. |
| Le critère d'acceptation (le seuil chiffré) | Aucun dépassement du budget ; gain optimal sur toutes les instances de référence pour l'approche exacte ; 95 % des requêtes traitées en moins de 100 ms sur le catalogue généré à grande échelle. Pour le glouton, mesurer l'écart à l'optimum. |
| La taille du problème aux trois échelles | Petite, moyenne et grande : pour chaque couple candidat–offre testé, `n` formations éligibles et un budget entier de `H` heures. Relever `n` dans les données générées ; le cahier des charges ne fixe ni la taille du catalogue ni le budget. |
| Approche A | Glouton : trier les formations par gain de score par heure, puis prendre celles qui tiennent dans le budget restant. |
| Approche B | Programmation dynamique du sac à dos 0/1, sous l'hypothèse de gains additifs sans double comptage, de durées entières et de formations suivies au plus une fois. |
| Une troisième approche, si vous en mesurez une | Aucune prévue. |
| La prédiction : laquelle gagnera, à quelle échelle et pourquoi (la complexité) | Aux trois échelles, B doit donner le meilleur gain et rester compétitive avec un petit budget. Si `H` augmente, A devrait être plus rapide : `O(n log n)` contre `O(n × H)`, avec un gain potentiellement inférieur. |
| L'instance de référence : sa taille, ce qu'elle doit piéger | 3 formations (durée, gain) : A (3 h, 5), B (2 h, 3), C (2 h, 3). Avec 4 h, le glouton choisit A (gain 5), alors que B et C donnent le gain optimal de 6. |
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
