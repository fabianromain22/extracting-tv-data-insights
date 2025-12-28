Projet d'analyse de données


Par Fabian Romain
Projet guidé inspiré d'un exercice DataCamp, adapté avec mes propres analyses, visualisations et étapes de manipulation de données.


⦁ Description :

Ce projet consiste à analyser trois fichiers CSV contenant des informations sur les Super Bowls (jusqu'en 2018) : les statistiques télévisuelles (audience, ratings, share), les données des matchs (scores, lieux, équipes gagnantes) et les artistes ayant performé lors des spectacles de mi-temps. L'objectif principal était d'extraire des insights pertinents à partir de ces données.



⦁ Mandat :

1. Analyser l'évolution de l'audience télévisuelle 
Étapes réalisées :
- Calcul de la corrélation entre super_bowl et avg_us_viewers
- Interprétation : corrélation positive → l’audience augmente avec le temps
- Visualisation avec matplotlib :
- Courbe montrant l’évolution de l’audience au fil des éditions


2. Identifier les matchs avec un écart de points élevé
Étapes réalisées:
- Création d’une série booléenne (True si écart > 40)
- Utilisation de .value_counts() pour compter les occurrences
- Résultat : 1 seul match présente un écart supérieur à 40 points
- Visualisation :
- Histogramme des écarts de points pour tous les Super Bowls


3. Analyser les performances musicales du halftime show
Étapes réalisées:
- Calcul du maximum avec .max()
- Extraction du nom de l’artiste correspondant via .loc[]
- Résultat : Justin Timberlake, avec 11 chansons



⦁ Visualisations  :
- Évolution de l’audience TV (graphique linéaire)
- Distribution des écarts de points (histogramme)

Ces graphiques permettent de mieux comprendre les tendances générales des Super Bowls.



⦁ Technologies utilisées:
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / DataLab



⦁ Commentaires personnels :

Ce projet m'a permis de renforcer mes compétences en manipulation de données avec Pandas, en création de visualisations pertinentes, une interpretation statistique importante (corrélation) et en analyse de données exploratoires.