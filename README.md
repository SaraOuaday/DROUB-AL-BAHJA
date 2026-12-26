
<h1 align="center">🌴 DROUB AL BAHJA</h1>

<h3 align="center">
L'intelligence artificielle au service du tourisme à Marrakech
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/NLP-Transformers-FFD21E?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/RAG-AI-6366F1?style=for-the-badge"/>
</p>

<p align="center">
  <a href="https://droub-al-bahja.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel"/>
  </a>
</p>

## 📖 Présentation du projet

**DROUB AL BAHJA**, anciennement ORKECH, est un assistant touristique intelligent dédié à la ville de Marrakech.

Développé dans le cadre d'un projet universitaire, il combine l'intelligence artificielle, le traitement automatique du langage naturel (NLP), les systèmes de recommandation et l'analyse de données afin d'améliorer l'expérience touristique.

## 🖥️ Aperçu de l'application

<p align="center">
  <img width="100%" alt="Aperçu de l'application Droub Al Bahja" src="https://github.com/user-attachments/assets/244fbfa8-4d58-4086-a68c-5284bb9df1f0"/>
</p>

<p align="center">
  <img width="100%" alt="Interface de l'application" src="https://github.com/user-attachments/assets/177f5ef9-0497-4d3f-a84c-e56a9742e172"/>
</p>

<p align="center">
  <img width="60%" alt="Aperçu supplémentaire de l'application" src="https://github.com/user-attachments/assets/83734916-8d42-4250-b4db-ce615c1cdad7"/>
  <img width="30%" alt="Aperçu complémentaire" src="https://github.com/user-attachments/assets/9cfb1242-8912-4717-8f25-e6d183fbfbbd"/>
</p>

## ✨ Fonctionnalités principales

| Module | Description |
|---|---|
| 🤖 AI Chatbot | Assistant touristique multilingue avec RAG et streaming |
| 📍 Smart Recommendation | Recommandations personnalisées selon les préférences et le budget |
| 💰 Fair Price Radar | Comparaison des prix proposés |
| 📊 Sentiment Analysis | Analyse de sentiments des avis touristiques |
| 📈 Data Analytics | Analyse statistique et temporelle des données |
| 🌐 Interactive Interface | Interface touristique interactive |

## 🏗️ Architecture du système

Le projet repose sur une architecture monolithique modulaire.

```mermaid
flowchart TD
    A[Utilisateur] --> B[Frontend Web]
    B --> C[Backend FastAPI]
    C --> D[Chatbot RAG]
    C --> E[Moteur de recommandation]
    C --> F[Analyse de sentiments]
    C --> G[Fair Price Radar]
    D --> H[Llama 3.2 3B - Ollama]
    D --> I[Sentence Transformers]
    I --> J[Base de connaissances]
    F --> K[DistilBERT fine-tune]
    E --> L[Donnees touristiques]
    G --> L
```

## 🛠️ Technologies utilisées

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,pytorch,html,css,js,git,github,vercel&perline=9"/>
</p>

| Composant | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | FastAPI, Python |
| Intelligence artificielle | PyTorch, Transformers |
| Chatbot | Llama 3.2 3B, Ollama |
| Recherche sémantique | Sentence Transformers |
| Analyse de sentiments | DistilBERT fine-tuné |
| Stockage | CSV, JSON |
| Déploiement web | Vercel |

## 🧠 Chatbot RAG

Le chatbot repose sur la génération augmentée par récupération (Retrieval-Augmented Generation).

- Base de connaissances : 59 documents.
- Embeddings multilingues : MiniLM, 384 dimensions.
- Recherche par similarité cosinus.
- Récupération des trois documents les plus pertinents.
- Génération locale avec Llama 3.2 3B.
- Streaming et affichage des sources.

```mermaid
flowchart LR
    A[Question] --> B[Embedding]
    B --> C[Recherche semantique]
    D[Base de connaissances] --> C
    C --> E[Top 3 documents]
    E --> F[LLM]
    F --> G[Reponse contextualisee]
```

## 📁 Structure du projet

```text
DROUB-AL-BAHJA/
├── backend/          # API FastAPI
├── frontend/         # Interface finale et ressources
├── src/              # Moteurs et algorithmes
├── data/             # Données brutes et traitées
├── models/           # Modèles entraînés (local)
├── notebooks/        # Entraînement des modèles
├── outputs/          # Résultats et métriques
├── references/       # Prototype historique
├── docs/             # Documentation locale
├── requirements.txt
├── pyproject.toml
├── README.md
└── .gitignore
```

## ⚙️ Installation

### Prérequis

- Python 3.12
- Git
- Ollama

### 1. Cloner le repository

```bash
git clone https://github.com/Sarrah-1/DROUB-AL-BAHJA.git
cd DROUB-AL-BAHJA
```

### 2. Créer un environnement virtuel

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Installer les dépendances

```powershell
python -m pip install -r requirements.txt
```

### 4. Télécharger le modèle LLM

```bash
ollama pull llama3.2:3b
```

## 🚀 Lancement de l'application

Démarrer Ollama, puis lancer le backend :

```powershell
python -m uvicorn backend.main:app --port 8000
```

| Service | Adresse |
|---|---|
| Interface utilisateur | http://127.0.0.1:8000/app |
| Documentation API Swagger | http://127.0.0.1:8000/docs |

## 📊 Données et reproductibilité

Les modèles volumineux et certains jeux de données sont exclus du dépôt Git. Ils doivent être récupérés séparément.

Le modèle DistilBERT complet est nécessaire au fonctionnement de l'API de sentiment.

Les données d'entraînement sont nécessaires pour reproduire les expériences. Les données brutes doivent être restaurées dans data/raw/.

## ⚠️ Limites

- Les prix sont indicatifs et proviennent du catalogue du prototype.
- Certaines associations entre avis et lieux sont synthétiques et ne permettent pas une analyse fiable par lieu touristique.
- La redistribution des données et des ressources doit respecter leurs droits d'utilisation.

## 🎓 Contexte académique

Projet universitaire combinant l'intelligence artificielle, 
l'analyse de données, le développement logiciel et l'innovation 
numérique appliquée au tourisme.

## 🌐 Contact

<p align="center">
  <a href="https://www.linkedin.com/in/sara-ouaday">
    <img src="https://img.shields.io/badge/LinkedIn-Sara%20Ouaday-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/Sarrah-1">
    <img src="https://img.shields.io/badge/GitHub-Sarrah--1-181717?style=for-the-badge&logo=github"/>
  </a>
</p>

---

<p align="center">
  <b>🌴 DROUB AL BAHJA — Discover Marrakech through AI.</b>
</p>
