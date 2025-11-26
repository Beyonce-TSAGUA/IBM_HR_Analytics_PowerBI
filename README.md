# 📊 Projet Data – Analyse de l’Attrition des Employés

![Python](https://img.shields.io/badge/python-3.10-blue)
![Power BI](https://img.shields.io/badge/PowerBI-DataViz-yellow)
![Status](https://img.shields.io/badge/status-en%20cours-orange)
![Licence](https://img.shields.io/badge/licence-MIT-green)

---

## 🎯 Objectif du projet

Ce projet vise à analyser le phénomène d’attrition des employés afin d’identifier les facteurs clés qui poussent certains collaborateurs à quitter l’entreprise. L’objectif est double :

* Comprendre les profils les plus à risque de départ.
* Fournir des recommandations opérationnelles aux équipes RH pour améliorer la rétention, la performance et l’engagement des collaborateurs.

Ce travail s’inscrit dans une logique d’aide à la décision stratégique pour la direction RH, en combinant analyse data, visualisation et interprétation métier.

---

## 🗂️ Données utilisées

Les données proviennent d’un dataset RH public simulant les informations personnelles et professionnelles des employés :

* Âge
* Département
* Poste
* Ancienneté (Years at Company)
* Satisfaction (environnement, manager)
* Heures supplémentaires (OverTime)
* Attrition (Oui / Non)

📌 Dataset de référence souvent utilisé : IBM HR Analytics Employee Attrition Dataset (Kaggle - données publiques).

---

## 🔄 Étapes de traitement

1. Compréhension du besoin métier RH

2. Nettoyage et préparation des données

   * Suppression des valeurs inutiles
   * Normalisation de certaines variables

3. Analyse exploratoire (EDA)

   * Étude des corrélations entre attrition et variables clés
   * Segmentation par âge, poste et ancienneté

4. Modélisation visuelle sur Power BI

   * Création de KPI et indicateurs d’attrition
   * Tableaux de bord interactifs

5. Interprétation stratégique

   * Identification des zones critiques
   * Mise en relation avec les problématiques RH terrain

---

## 📈 Résultats & Insights clés

### 🔍 Analyse de l’attrition

Les analyses ont révélé plusieurs tendances majeures :

Les jeunes employés de moins de 30 ans présentent un taux d’attrition nettement plus élevé, révélant un besoin d’accompagnement renforcé en début de carrière. Certains postes comme Sales, Laboratory Technician et Human Resources sont particulièrement exposés, traduisant une pression opérationnelle plus importante ou des perspectives perçues comme limitées.

L’attrition est fortement corrélée à un faible niveau de satisfaction, notamment vis-à-vis de l’environnement de travail et du management. Il apparaît que les facteurs organisationnels ont un impact plus significatif que le salaire. Par ailleurs, la surcharge de travail, identifiée par la variable OverTime, constitue un facteur déterminant dans les départs.

Enfin, la période comprise entre 2 et 5 ans d’ancienneté se révèle critique, correspondant à une phase où l’employé remet en question son évolution et sa place dans l’entreprise.

---

## ✅ Recommandations RH

Suite à l’analyse, plusieurs actions prioritaires ont été proposées :

Renforcer l’onboarding et le suivi des nouveaux employés via un système de mentorat, des objectifs clairs et une formation adaptée au poste.

Revoir la charge de travail des équipes les plus exposées grâce à une meilleure répartition des tâches, l’automatisation de certains processus et une limitation des heures supplémentaires excessives.

Mettre en place un programme d’évolution de carrière structuré pour les employés ayant entre 2 et 5 ans d’ancienneté, incluant plans de progression, mobilité interne et accompagnement par la formation et les certifications.

---

## 📊 Visualisations réalisées

* Taux global d’attrition
* Attrition par tranche d’âge
* Attrition par département et poste
* Impact de la satisfaction sur l’attrition
* Corrélation OverTime / Départ
* Analyse de l’attrition selon l’ancienneté

Dashboard principal réalisé sur Power BI avec filtres interactifs.

---

## ⚙️ Comment exécuter le projet

### Prérequis

* Python 3.10+
* Power BI Desktop
* Bibliothèques Python :

  ```bash
  pandas
  numpy
  matplotlib
  seaborn
  ```

### Installation

```bash
git clone https://github.com/votre-nom/attrition-analysis.git
cd attrition-analysis
pip install -r requirements.txt
```

### Lancement de l’analyse (EDA)

```bash
python eda_attrition.py
```

Pour accéder au dashboard, ouvrir le fichier :

```bash
Attrition_Dashboard.pbix
```

---

## 🧠 Compétences mobilisées

* Analyse de données RH
* Data storytelling
* Visualisation Power BI
* Compréhension des enjeux RH
* Aide à la décision stratégique

---

## 👤 Auteur

Projet réalisé dans un objectif de montée en compétences en Data Science RH & Business Intelligence.

---

## 📬 Contact

Pour toute collaboration ou amélioration :
📧 Email : tsaguayb@3il.fr
💼 LinkedIn : https://www.linkedin.com/in/beyonc%C3%A9-tsagua/

---

🚀 Un projet conçu pour transformer la donnée RH en levier de performance humaine et straté
