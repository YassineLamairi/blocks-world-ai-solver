# blocks-world-ai-solver
Résolution du problème 'Le Monde des Blocs' en Java via plusieurs approches d'IA : Planification (A*, BFS...), Satisfaction de Contraintes (CSP, MAC) et Data Mining (Apriori)
# 🏗️ Le Monde des Blocs - IA & Algorithmes de Décision

Ce projet est une exploration complète des techniques d'**Intelligence Artificielle** appliquées au problème classique du "Monde des Blocs" (Blocks World).

Il a été réalisé dans le cadre de l'UE "Aide à la Décision en IA" et implémente de zéro (from scratch) des moteurs de résolution complexes sans dépendre de librairies externes pour la logique algorithmique.

## 🧠 Fonctionnalités & Modules

Le projet est divisé en 4 modules majeurs, chacun explorant une facette de l'IA :

### 1. Modélisation (CSP Framework)
Définition du problème sous forme de **Variables** et de **Contraintes**.
* **Contraintes implémentées :** Unicité, Fixed (bloc coincé), Free (pile libre), Croissance, Régularité.
* **Vérification :** Validation d'états cohérents vs incohérents.

### 2. Planification (Planning)
Recherche d'un plan d'actions optimal pour passer d'un état initial à un état but.
* **Algorithmes implémentés :** * 🔍 **BFS** (Parcours en largeur)
    * 🕵️ **DFS** (Parcours en profondeur)
    * ⚡ **Dijkstra** (Coût uniforme)
    * ⭐ **A* (A-Star)** : Avec heuristiques personnalisées.
* **Heuristiques :** * *Misplaced Goal* (Nombre de blocs mal placés).
    * *Block Freeing* (Pénalité pour les blocs bloqués).

### 3. Satisfaction de Contraintes (Constraint Programming)
Résolution de configurations complexes (ex: trouver une disposition croissante et régulière).
* **Solveurs :** * **Backtracking** (Approche naïve).
    * **MAC (Maintaining Arc Consistency)** : Utilise l'algorithme AC-1 pour élaguer les domaines.
    * **Heuristic MAC** : Optimisation avec choix de variable (MRV - Minimum Remaining Values) et choix de valeur (Aléatoire).

### 4. Extraction de Connaissances (Data Mining)
Analyse d'une base de données d'états pour découvrir des règles cachées.
* **Algorithme :** Implémentation de **Apriori**.
* **Résultats :** Extraction d'Itemsets fréquents et génération de règles d'association (ex: "Si X est sur Y, alors Z est libre") avec calcul de confiance et fréquence.

## 🛠️ Stack Technique
* **Langage :** Java
* **Architecture :** Modulaire (Séparation claire : `modelling`, `planning`, `cp`, `datamining`).
* **Visualisation :** Interface graphique Swing (`BWIntegerGUI`) pour visualiser les états et animer les plans.

## 🚀 Installation et Exécution

### Compilation
Placez-vous à la racine du projet et compilez les sources :
```bash
javac -d out -cp "lib/blocksworld.jar:lib/bwgenerator.jar" -sourcepath src src/blocksworld/*.java
