# Projet Fil Rouge — Althea Systems : Analyse et fiabilisation des données commerciales

Projet réalisé dans le cadre du module **Python Data (Pandas & NumPy)** — Bachelor DATA 3, Ingétis (Année universitaire 2026-2027).

**Auteures :** Yden Ztein Noel KOUMBA ENDAMA, Kseniia LVOVA 
**Date de remise :** 28 novembre 2026  
**Soutenance :** 30 novembre 2026  

---

## Contexte et objectifs

**Althea Systems** développe une plateforme e-commerce spécialisée dans la vente de matériels et d'équipements médicaux aux professionnels de santé. L'objectif de cette étude descriptive est d'auditer, nettoyer et analyser les données commerciales et logistiques de l'entreprise afin d'évaluer ses performances et d'identifier les produits nécessitant une surveillance particulière des stocks.

## Structure du dépôt

    althea-systems-project/
    ├── data/               # Fichiers CSV bruts fournis (conservés intacts)
    ├── notebooks/          # Notebooks Jupyter (préparation, analyses et visualisations)
    ├── report/             # Rapport de synthèse destiné à la direction (PDF, 4 à 6 pages)
    ├── .gitignore          # Exclusion des fichiers temporaires et caches
    └── README.md           # Présentation du projet

## Jeux de données utilisés

Les analyses s'appuient sur cinq fichiers sources situés dans le dossier `data/` :
* `produits.csv` : catalogue des équipements médicaux.
* `clients.csv` : informations sur les clients professionnels.
* `commandes.csv` : historique des commandes, dates et statuts.
* `lignes_commandes.csv` : détail des produits commandés, quantités et prix de vente.
* `historique_stocks.csv` : relevés des niveaux de stock dans le temps.

## Démarche méthodologique

1. **Fiabilisation des données :** audit de qualité (valeurs manquantes, doublons, anomalies), nettoyage justifié, tableau récapitulatif avant/après et contrôles de cohérence automatisés.
2. **Analyse de l'activité commerciale :** jointures contrôlées sans duplication, calcul des indicateurs clés (chiffre d'affaires, volume de commandes, panier moyen, quantités vendues) sur un périmètre de commandes cohérent et étude de la saisonnalité.
3. **Analyse des stocks :** suivi des niveaux de stock en respectant la discontinuité des relevés, croisement avec les ventes et sélection argumentée de 5 produits à surveiller.
4. **Synthèse et recommandations :** bilan critique, limites méthodologiques et recommandations opérationnelles pour Althea Systems.

## Exécution du code

* **Environnement :** Python 3.10+
* **Bibliothèques requises :** `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`

Le notebook principal est conçu pour être exécuté séquentiellement du début à la fin (`Run All`) directement à partir des fichiers bruts du dossier `data/`.
