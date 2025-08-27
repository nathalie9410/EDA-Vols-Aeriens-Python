# Python – Bases de l’Analyse Exploratoire (EDA)

## 🎯 Contexte
Ce projet présente les étapes fondamentales de l’analyse exploratoire des données (EDA) avec Python. 
Il s’agit d’un notebook pédagogique/mémo (pas d’analyse métier poussée).

## 🗂 Objectifs
- Charger/explorer un dataset avec Pandas ; obtenir des stats descriptives.
- Vérifier la qualité des données (NA, doublons, types).
- Nettoyer/ préparer les variables.
- Créer des visualisations simples pour dégager des tendances.

## 🔎 Étapes principales
1) Imports (Pandas, Numpy, Matplotlib, Seaborn)  
2) Chargement & `df.head()`  
3) `df.describe()`  
4) Nettoyage (colonne inutile, valeurs manquantes)  
5) `df.dtypes`  
6) Histogrammes / bar charts

## 📑 Variables du dataset (version courte)
Airline (catégorielle), Flight (catégorielle), Source City (catégorielle), Departure Time (catégorielle dérivée), Stops (catégorielle), Arrival Time (catégorielle dérivée), Destination City (catégorielle), Class (Business/Economy), Duration (heures), Days Left (dérivée), Price (cible continue).

## ❓ Questions traitées
Q1. Quelles compagnies aériennes et leurs fréquences ?  
Q2. Graphiques en barres des heures de départ et d’arrivée.  
Q3. Graphiques en barres des villes de départ et d’arrivée.  
Q4. Le prix varie-t-il selon la compagnie ?  
Q5. Le prix change-t-il selon l’heure de départ/arrivée ?  
Q6. Effet du couple ville de départ / ville d’arrivée sur le prix.  
Q7. Impact d’un achat 1 à 2 jours avant le départ.  
Q8. Différence de prix entre Économie et Affaires.  
Q9. Prix moyen d’un vol **Vistara** de **Delhi** à **Hyderabad** en **classe Affaires**.

## 🛠️ Technologies
Python 3 • Pandas • Numpy • Matplotlib • Seaborn • Jupyter Notebook

## 📊 Aperçu
![Histogramme des compagnies aériennes](images/screenshot.png)

## 📁 Données
- Fichier: `data/airlines_flights_data.csv`
