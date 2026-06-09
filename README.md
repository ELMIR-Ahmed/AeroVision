# ✈️ Dashboard Trafic Aérien avec PySpark & Streamlit

## 📌 Description

Ce projet est une application de visualisation de données en temps réel du trafic aérien, basée sur les données de l'API OpenSky.

L'application permet :
- de récupérer les données des vols en temps réel
- de filtrer par région géographique
- de traiter les données avec PySpark (Big Data)
- d'afficher les résultats dans un dashboard interactif avec Streamlit

---

## 🚀 Fonctionnalités

### 🌍 Sélection de région
L'utilisateur peut choisir une zone géographique depuis une liste :
- Maroc
- Europe
- France
- Afrique du Nord

Chaque région correspond à des coordonnées :
- `lamin` → latitude minimum
- `lomin` → longitude minimum
- `lamax` → latitude maximum
- `lomax` → longitude maximum

---

### 📡 Collecte des données
Les données sont récupérées via l'API OpenSky :
    https://opensky-network.org/api/states/all

---

### ⚙️ Traitement Big Data (PySpark)

Les traitements effectués :

- Nettoyage des données (suppression des nulls)
- Conversion des types (float)
- Calculs :
  - vitesse moyenne
  - altitude moyenne
  - nombre de vols
- Agrégation :
  - top 5 des pays avec le plus de vols (densité)

---

### 📊 Dashboard (Streamlit)

Le dashboard affiche :

- Nombre total d'avions
- Vitesse moyenne
- Altitude moyenne
- Graphique des pays les plus actifs
- Bouton de rafraîchissement des données

---

## 🧱 Stack Technique

- **Python**
- **Streamlit** → interface utilisateur
- **PySpark** → traitement Big Data
- **Pandas** → prétraitement
- **Requests** → appels API

---

## 📂 Structure du projet
    projet_vols/
    │
    ├── app.py # Application principale
    ├── requirements.txt
    └── README.md