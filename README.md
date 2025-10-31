#  Analyse textuelle de l’œuvre de Marcel Proust : *À la recherche du temps perdu*

##  Objectif du projet
Ce projet vise à analyser la **richesse lexicale et stylistique** de l’œuvre de **Marcel Proust**, *À la recherche du temps perdu*, à l’aide du langage **R**.  
L’objectif est d’explorer :
- la fréquence et la distribution des mots,
- les thématiques dominantes,
- la structure du vocabulaire et la tonalité générale du texte.

Cette étude s’inscrit dans une démarche de **text mining** et de **visualisation linguistique**, typique des analyses de données appliquées aux humanités numériques.

---

##  Méthodologie
L’analyse s’effectue à travers les étapes suivantes :

1. **Téléchargement du texte** depuis la base Gutenberg (`gutenbergr`)
2. **Nettoyage du corpus** et **tokenisation** (`tidytext`)
3. **Suppression des mots vides** (stopwords en français)
4. **Analyse de fréquence** des mots les plus courants
5. **Analyse des émotions** à partir du lexique NRC
6. **Visualisation** des résultats (diagrammes, nuages de mots)

---

##  Outils et packages utilisés
Langage : **R 4.x**

Bibliothèques :
- [`tidyverse`](https://www.tidyverse.org/)
- [`tidytext`](https://cran.r-project.org/package=tidytext)
- [`gutenbergr`](https://cran.r-project.org/package=gutenbergr)
- [`stopwords`](https://cran.r-project.org/package=stopwords)
- [`SnowballC`](https://cran.r-project.org/package=SnowballC)
- [`ggplot2`](https://ggplot2.tidyverse.org/)
- [`knitr`](https://cran.r-project.org/package=knitr)
- [`kableExtra`](https://cran.r-project.org/package=kableExtra)

---

## 🗂 Structure du projet

Projet_Proust/
├── data/ # Données textuelles et corpus
├── scripts/ # Scripts R utilisés pour l'analyse
├── output/ # Graphiques et tableaux générés
├── Projet_Proust.Rmd # Rapport RMarkdown principal
└── README.md # Présentation du projet


---

##  Exécution du projet
1. **Ouvrir** le fichier `Projet_Proust.Rmd` dans RStudio.  
2. **Installer** les packages manquants :
   ```r
   install.packages(c("tidyverse", "tidytext", "gutenbergr", "stopwords", "SnowballC", "ggplot2", "kableExtra"))
3. Exécuter chaque chunk ou cliquer sur le bouton Knit → HTML pour générer le rapport complet.

4. Les résultats (tableaux, figures et graphiques d’émotions) s’afficheront dans le document final.

 Résultats attendus

-Identification des mots les plus fréquents dans le texte.

-Visualisation de la distribution des émotions (joie, confiance, tristesse, etc.).

-Interprétation qualitative des thématiques dominantes de l’œuvre proustienne.

-Intégration des résultats dans un rapport professionnel (HTML ou PDF).

 Auteur

Franck SÈGBÉDJI — Data Analyst
Université du Québec à Chicoutimi (UQAC)
gtsegbedji@etu.uqac.ca
Octobre 2025
