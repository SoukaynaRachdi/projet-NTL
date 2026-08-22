# projet-NTL
# 🇲🇦 Moroccan Cities & Monuments Chatbot

## 📌 Description

**Moroccan Cities & Monuments Chatbot** est une application web intelligente développée avec **Python, Flask et des techniques de traitement automatique du langage naturel (NLP)**.

Le chatbot permet aux utilisateurs d'obtenir des informations sur les **villes et monuments du Maroc** à partir de questions formulées en **français, anglais ou arabe**.

L'application analyse automatiquement la question de l'utilisateur afin de détecter son **intention** et l'**entité recherchée**, puis fournit une réponse adaptée à partir de données locales.

## ✨ Fonctionnalités

* 🌍 Support de **3 langues : français, anglais et arabe**
* 🔎 Détection automatique de la langue du message
* 🧠 Analyse NLP avec **SpaCy**
* 🎯 Détection de l'intention de l'utilisateur :

  * Monuments
  * Population
  * Ville / localisation
  * Description / informations
* 🏙️ Recherche d'informations sur les villes marocaines
* 🏛️ Recherche et présentation des monuments
* 🔗 Liens Wikipedia pour obtenir plus d'informations
* 🖼️ Affichage des images des villes et monuments
* 🔤 Gestion des accents et normalisation du texte
* 🔍 Recherche approximative (*fuzzy matching*) pour gérer les fautes ou différentes formulations
* 🌐 Traduction automatique des requêtes et réponses

## 🛠️ Technologies utilisées

### Backend

* **Python**
* **Flask**
* **Pandas**

### NLP & Traitement du langage

* **SpaCy**
* **LangDetect**
* **Deep Translator**
* **RapidFuzz**

### Données

* Fichiers CSV contenant les informations sur les villes et monuments marocains.

## ⚙️ Fonctionnement

Le traitement d'une requête suit principalement les étapes suivantes :

```text
Question de l'utilisateur
        ↓
Détection de la langue
        ↓
Traduction vers le français si nécessaire
        ↓
Analyse NLP avec SpaCy
        ↓
Détection de l'intention
        ↓
Extraction de l'entité (ville / monument)
        ↓
Recherche avec Fuzzy Matching
        ↓
Récupération des informations
        ↓
Traduction de la réponse
        ↓
Affichage de la réponse
```

## 🧠 Traitement NLP

Le chatbot utilise **SpaCy** pour analyser les messages et extraire des entités telles que les lieux et noms. La détection d'intention repose sur des mots-clés associés aux différentes catégories de questions.

Pour améliorer la recherche, **RapidFuzz** est utilisé afin de trouver la meilleure correspondance entre l'entité détectée et les villes ou monuments présents dans la base de données.

## 🌐 Multilingue

Le chatbot détecte automatiquement la langue du message. Les requêtes en arabe ou en anglais sont traduites vers le français pour être analysées, puis la réponse est traduite dans la langue de l'utilisateur.

## 📂 Structure du projet

```text
project/
│
├── app.py
├── monuments_maroc.csv
├── ma.csv
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   └── js/
│
└── README.md
```

## 🚀 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/SoukaynaRachdi/nom-du-repository.git
cd nom-du-repository
```

### 2. Installer les dépendances

```bash
pip install flask pandas spacy langdetect deep-translator rapidfuzz
```

### 3. Télécharger le modèle SpaCy français

```bash
python -m spacy download fr_core_news_md
```

### 4. Lancer l'application

```bash
python app.py
```

L'application sera accessible à l'adresse :

```text
http://localhost:5001
```

## 💬 Exemples de requêtes

```text
Quels sont les monuments célèbres au Maroc ?
```

```text
Quelle est la population de Fès ?
```

```text
Where is Marrakech located?
```

```text
ما هي المعالم التاريخية في المغرب؟
```

## 🎯 Objectif du projet

Ce projet a pour objectif de mettre en pratique des compétences en :

* **Intelligence Artificielle**
* **Traitement du Langage Naturel (NLP)**
* **Python**
* **Développement web**
* **Traitement et recherche de données**
* **Applications multilingues**

## 👩‍💻 Auteur

**Soukaina Rachdi**

licence : informatique décisionnelle 
GitHub: **SoukainaRachdi**
