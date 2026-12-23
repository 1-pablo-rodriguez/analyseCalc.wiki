# Fonctionnement d'AnalyseCalc

[← Accueil du site officiel](https://github.com/1-pablo-rodriguez/analyseCalc/wiki)

## Parcours d'une évaluation

```mermaid
flowchart TD
    subgraph P["1. Préparation de l'évaluation"]
        A["Classeur de correction ODS"] --> B["Génération du fichier d'analyse XML"]
        B --> C["Sélection des critères et attribution des points"]
        C --> Z[("Base de données des évaluations")]
    end

    subgraph E["2. Préparation de la liste des étudiants"]
        H["Fichier CSV des étudiants"] --> N[("Base de données des listes d'étudiants")]
    end

    subgraph Q["3. Correction et notation"]
        D["Évaluation automatique des classeurs ODS"]
        F["Notation manuelle POINTSPLUS facultative"]
        D --> G["Calcul de la note finale"]
        F --> G
    end

    Z --> D
    N --> D
    M["Dossier contenant les classeurs des étudiants"] --> D
    C -.-> D

    subgraph R["4. Résultats de l'évaluation"]
        G --> K["Feedbacks HTML dans une archive ZIP"]
        G --> I["Fichier CSV des notes"]
        G --> J["Bilan statistique dans AnalyseCalc"]
    end

    K --> L["Importation dans Moodle"]
    I --> L

    style P fill:#233e63,stroke:#80a9de,color:#ffffff,stroke-width:2px
    style E fill:#49355f,stroke:#b79cdb,color:#ffffff,stroke-width:2px
    style Q fill:#254c3c,stroke:#80bb94,color:#ffffff,stroke-width:2px
    style R fill:#60431f,stroke:#e0b56c,color:#ffffff,stroke-width:2px
    style L fill:#7c3c1b,stroke:#f1a66e,color:#ffffff,stroke-width:2px
```

Le fichier d'analyse définit ce qui est évalué et le nombre de points attribué à chaque critère. Il peut être réutilisé d'une année à l'autre ou adapté à un autre exercice. Le classeur de correction sert à construire ce fichier, puis les classeurs rendus par les étudiants sont comparés aux critères définis.

Le fichier d'analyse permet également de personnaliser le feedback grâce aux nœuds de communication, qui peuvent contenir des explications, des illustrations et des captures d'écran. Des titres peuvent être associés aux différentes parties de l'évaluation (feuilles, lignes, cellules, etc.) afin de structurer les résultats présentés à l'étudiant.

Il contient aussi les propriétés de sécurité et de contrôle des classeurs remis, notamment la présence du suivi des modifications, l'auteur initial du fichier, la date de création, la date minimale des modifications et la durée minimale d'édition. L'enseignant configure ces contrôles selon les conditions de l'évaluation.

## Préparer une évaluation

L'enseignant importe le classeur de correction ODS. Il choisit les éléments à évaluer, ajoute des points et peut préciser les tolérances de comparaison. Il peut aussi définir des groupes de points et des repères statistiques correspondant aux compétences travaillées.

[Créer une évaluation](https://github.com/1-pablo-rodriguez/analyseCalc/blob/main/docs/creer-evaluation.md) · [Codes et groupes de points](https://github.com/1-pablo-rodriguez/analyseCalc/blob/main/docs/codes-evaluation.md)

## Corriger les remises

AnalyseCalc applique les critères aux classeurs des étudiants. La notation automatique peut être complétée par une évaluation manuelle avec POINTSPLUS. Le logiciel génère les notes au format CSV et les feedbacks HTML, qui peuvent être regroupés dans une archive ZIP pour Moodle.

[Corriger les classeurs remis](https://github.com/1-pablo-rodriguez/analyseCalc/blob/main/docs/corriger-classeurs.md)

## Comprendre le calcul de la note

**Note automatique = barème × (points gagnés / points totaux)<sup>coefficient de progression</sup>**

Le coefficient permet à l'enseignant d'adapter le calcul de la note à la difficulté du travail et à ses objectifs pédagogiques.

![Effet du coefficient de progression](https://raw.githubusercontent.com/1-pablo-rodriguez/analyseCalc/main/docs/coefficient-progression.png)

[Calcul de la note et lecture du feedback](https://github.com/1-pablo-rodriguez/analyseCalc/blob/main/docs/feedback-et-notation.md)

## Analyser les résultats

Le bilan permet de consulter la moyenne, la médiane, les notes minimale et maximale, la réussite par repère et la distribution des notes. D'autres panneaux présentent les indicateurs calculés à partir des remises.

[Contrôles et statistiques](https://github.com/1-pablo-rodriguez/analyseCalc/blob/main/docs/controles-et-statistiques.md)
