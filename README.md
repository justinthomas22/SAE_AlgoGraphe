# SAE – Algorithmique et Graphes

Projet universitaire réalisé dans le cadre du BUT Informatique, portant sur l'utilisation des algorithmes de graphes pour optimiser les déplacements au sein d'un magasin.

Le projet se compose de deux applications permettant de configurer un magasin, de positionner ses produits et de calculer un parcours optimisé en fonction d'une liste de courses.

## Fonctionnalités

### Application 1 — Gestion du magasin

Destinée aux gestionnaires de magasins.

- Importation et affichage d'un plan.
- Quadrillage du plan du magasin.
- Gestion du catalogue de produits par catégorie.
- Recherche de produits.
- Positionnement des produits dans les rayons correspondants.
- Vérification des zones de placement autorisées.
- Sauvegarde et ouverture des projets.
- Exportation du catalogue au format JSON.

### Application 2 — Optimisation du parcours client

Destinée aux clients du magasin.

- Recherche et sélection d'un magasin.
- Consultation des produits disponibles.
- Création d'une liste de courses personnalisée.
- Localisation des produits sur le plan.
- Calcul d'un parcours optimisé.
- Prise en compte des obstacles et des zones inaccessibles.
- Visualisation du trajet depuis l'entrée jusqu'à la caisse.

## Architecture du projet

Les deux applications sont développées selon une organisation Modèle-Vue-Contrôleur (MVC).

```mermaid
flowchart LR
    A[Application 1] --> B[Positionnement des produits]
    B --> C[Export JSON]
    C --> D[Application 2]
    D --> E[Liste de courses]
    E --> F[Algorithmes de graphes]
    F --> G[Parcours optimisé]
```

### Arborescence

```text
SAE_AlgoGraphe/
├── Algorithme_Parcour/
│   └── algo_parcour.py
├── Exemples_Projets_Application1/
│   ├── Auchan.json
│   ├── Auchan_liste_produits.json
│   └── test_liste_produits.json
├── Notice_Utilisation/
│   └── Notice_Utilisation_app1.pdf
├── Plan/
│   └── plan_magasin.jpg
├── Script_Application/
│   ├── Scripts_Application1/
│   │   ├── main.py
│   │   ├── model.py
│   │   ├── view.py
│   │   ├── controller.py
│   │   ├── liste_produit.json
│   │   └── listes_produits_entreprise/
│   └── Scripts_Application2/
│       ├── model.py
│       ├── view.py
│       └── controller.py
├── CompteRendu.xlsx
├── sae_sujet.pdf
└── README.md
```

## Stack technique

| Technologie | Utilisation |
| --- | --- |
| Python | Développement des applications et des algorithmes |
| PyQt6 | Création des interfaces graphiques |
| JSON | Stockage et échange des données |
| `heapq` | Gestion des files de priorité |
| Dijkstra | Recherche du plus court chemin entre deux points |
| Algorithme glouton | Ordonnancement des produits à visiter |
| MVC | Organisation du code source |
| Git / GitHub | Gestion de versions et travail collaboratif |

## Temps consacré au projet

| Indicateur | Valeur |
| --- | --- |
| Début du projet | 26 mai 2025 |
| Fin du projet | 13 juin 2025 |
| Période de réalisation | Environ 3 semaines |
| Nombre de participants | 4 |
| Nombre de commits à la fin du projet | 77 |

Le développement a été réparti entre les membres du groupe. Les différentes tâches réalisées sont documentées dans le [compte rendu du projet](CompteRendu.xlsx).

Le volume d'heures de travail effectives reste à renseigner.

## Prérequis

- [Python 3.10 ou supérieur](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)
- PyQt6

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/justinthomas22/SAE_AlgoGraphe.git
cd SAE_AlgoGraphe
```

### 2. Installer la dépendance graphique

```bash
python -m pip install PyQt6
```

Les autres modules utilisés, notamment `json`, `os`, `heapq` et `typing`, sont inclus dans la bibliothèque standard de Python.

## Lancement des applications

### Application 1 — Gestion du magasin

Depuis la racine du projet :

```bash
python Script_Application/Scripts_Application1/main.py
```

Une fois l'application lancée :

1. Importer le plan disponible dans le dossier `Plan/`.
2. Renseigner les informations du magasin.
3. Sélectionner les produits du catalogue.
4. Positionner les produits dans les rayons correspondants.
5. Enregistrer le projet.
6. Exporter le catalogue au format JSON.

La notice complète est disponible ici :

[Notice d'utilisation de l'application 1](Notice_Utilisation/Notice_Utilisation_app1.pdf)

### Application 2 — Optimisation du parcours

Depuis la racine du projet :

```bash
python Script_Application/Scripts_Application2/controller.py
```

Pour tester l'application avec les données fournies :

1. Rechercher le magasin `Auchan`.
2. Sélectionner plusieurs produits.
3. Ajouter les produits à la liste de courses.
4. Cliquer sur le bouton d'affichage du parcours.
5. Visualiser le trajet calculé sur le plan du magasin.

Le fichier d'exemple utilisé se trouve dans :

`Exemples_Projets_Application1/Auchan_liste_produits.json`

## Algorithmes utilisés

### Algorithme de Dijkstra

L'algorithme de Dijkstra permet de calculer le plus court chemin entre deux positions accessibles du magasin.

Le plan est représenté sous forme de graphe pondéré.

- Chaque case accessible représente un sommet.
- Les déplacements possibles représentent des arêtes.
- Un déplacement horizontal ou vertical possède un coût de 1.
- Un déplacement diagonal possède un coût de 1,4.
- Les obstacles et les rayons interdits sont exclus du parcours.

Une file de priorité est utilisée pour traiter les positions selon leur distance minimale.

### Algorithme glouton

Lorsqu'une liste contient plusieurs produits, une stratégie gloutonne sélectionne successivement le produit accessible le plus proche de la position actuelle.

Dijkstra est utilisé pour calculer les distances entre les positions.

Cette méthode permet d'obtenir un parcours efficace avec un coût de calcul maîtrisé. Le parcours global constitue une approximation de l'itinéraire optimal.

## Pipeline de calcul du parcours

```mermaid
flowchart TD
    A[Liste de courses] --> B[Récupération des coordonnées]
    B --> C[Identification des cases accessibles]
    C --> D[Prise en compte des obstacles]
    D --> E[Calcul des distances avec Dijkstra]
    E --> F[Sélection successive des produits]
    F --> G[Assemblage du parcours]
    G --> H[Trajet vers la caisse]
    H --> I[Affichage graphique]
```

Le trajet débute à l'entrée du magasin, passe par les positions accessibles proches des produits sélectionnés, puis se termine à la caisse.

## Tests

Le projet repose actuellement sur des scénarios de tests manuels.

### Vérification de la syntaxe Python

```bash
python -m compileall Script_Application Algorithme_Parcour
```

### Tests fonctionnels

| Fonctionnalité | Résultat attendu |
| --- | --- |
| Importation du plan | Affichage du magasin quadrillé |
| Positionnement d'un produit | Placement dans une zone autorisée |
| Sauvegarde d'un projet | Création d'un fichier JSON |
| Recherche d'un magasin | Chargement du catalogue correspondant |
| Ajout à la liste de courses | Affichage du produit sélectionné |
| Calcul avec un seul produit | Parcours passant par ce produit |
| Calcul avec plusieurs produits | Parcours utilisant la stratégie gloutonne |
| Gestion des obstacles | Contournement des cases bloquées |
| Affichage du parcours | Visualisation du trajet jusqu'à la caisse |

Les fichiers d'exemple permettent de reproduire les principaux scénarios d'utilisation. Certains projets sauvegardés contiennent un chemin absolu vers le plan, qui peut nécessiter une adaptation sur un autre ordinateur.

## Documentation

- [Sujet de la SAE](sae_sujet.pdf)
- [Notice d'utilisation de l'application 1](Notice_Utilisation/Notice_Utilisation_app1.pdf)
- [Compte rendu et répartition des tâches](CompteRendu.xlsx)

## Participants au projet

| Participant | Contributions principales |
| --- | --- |
| [Thomas Justin](https://github.com/justinthomas22) | Application 1, positionnement des produits et algorithmes de parcours |
| [Jordan Sow](https://github.com/jordy005) | Quadrillage, catalogue de produits et architecture MVC |
| [Gabin Bonnier](https://github.com/GabinBonnier) | Application 2, sauvegarde des projets et documentation |
| Mahana Bernard | Classification des produits par rayon et notice d'utilisation |
