Problème du Voyageur de Commerce (TSP)

Étude comparative de métaheuristiques

. Présentation du projet

Ce projet présente une étude expérimentale comparative de plusieurs métaheuristiques appliquées au Problème du Voyageur de Commerce (TSP).

L’objectif principal est d’analyser et de comparer les performances des algorithmes selon :

La qualité des solutions obtenues

Le temps d’exécution

La robustesse (écart-type)

L’impact de la taille des instances


Trois tailles d’instances ont été étudiées : 20, 50 et 80 villes.


. Description du problème

Le Problème du Voyageur de Commerce (TSP) consiste à déterminer le plus court tour qui :

Visite chaque ville exactement une fois

Revient à la ville de départ


Il s’agit d’un problème d’optimisation combinatoire NP-difficile.

Les villes sont représentées par des coordonnées euclidiennes et l’objectif est de minimiser la distance totale du tour.

. Métaheuristiques implémentées

Les algorithmes étudiés sont :

Hill Climbing – First Improvement

Hill Climbing – Best Improvement

Multi-Start Hill Climbing

Recuit Simulé (Simulated Annealing)

Recherche Tabou


Le voisinage utilisé est basé sur l’opérateur swap (échange de deux villes).


. Structure du projet

.
├── data_generator.py     # Génération des instances TSP
├── algorithms.py         # Implémentation des métaheuristiques
├── experiment.py         # Exécution du protocole expérimental
├── data/                 # Instances générées (format JSON)
├── results/              # Résultats expérimentaux
├── figures/              # Graphiques générés
└── README.md



. Protocole expérimental

3 tailles d’instances : 20, 50, 80 villes

30 exécutions indépendantes par algorithme

Graines aléatoires fixes pour la reproductibilité

Métriques évaluées :

Meilleur coût

Coût moyen

Écart-type

Temps d’exécution

Nombre d’évaluations de la fonction objectif




. Principaux résultats

Le Recuit Simulé et la Recherche Tabou offrent généralement les meilleures performances en qualité de solution.

Les méthodes Hill Climbing sont rapides mais sensibles aux optimums locaux.

L’écart de performance augmente avec la taille des instances.

Un compromis clair apparaît entre qualité de solution et temps de calcul.



. Technologies utilisées

Python 3

NumPy

Matplotlib

JSON



. Exécution du projet

1. Générer les instances :



python data_generator.py

2. Lancer les expériences :



python experiment.py

Les résultats et graphiques seront enregistrés dans :

results/

figures/



. Perspectives d’amélioration

Intégration d’opérateurs plus performants (2-opt, 3-opt)

Développement d’approches hybrides

Étude approfondie du réglage des paramètres

Évaluation sur des instances de référence (TSPLIB)

Parallélisation des exécutions


. Références

Glover, F. (1989). Tabu Search – Part I.

Kirkpatrick, S., Gelatt, C. D., & Vecchi, M. P. (1983). Optimization by Simulated Annealing.

Lawler, E. L. et al. (1985). The Traveling Salesman Problem.

Reinelt, G. (1991). TSPLIB – A Traveling Salesman Problem Library.

