
# 🚀 Assistant IA Métier - TechCorp (RAG System)

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&style=flat-square)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-orange?logo=streamlit&style=flat-square)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)]()

---

## 📌 Vue d'ensemble

**Assistant IA Métier** est un **Proof of Concept (POC)** d'un système de chat intelligent basé sur l'architecture **RAG (Retrieval-Augmented Generation)**.

### Cas d'usage
Permet aux collaborateurs d'une entreprise d'interroger en langage naturel la base de connaissances interne :
- 📋 Procédures administratives
- 📖 Guides métier
- 🏢 Politiques RH
- 💼 Documentation technique

### ✨ Points forts
- **Réponses contextées** : Basées sur les documents réels de l'entreprise
- **Interface intuitive** : Aucune expertise technique requise
- **Sécurisé** : Les données sensibles restent internes
- **Performant** : Recherche vectorielle + LLM moderne

---

## 🏗️ Architecture Technique

### Stack Technologique

```
┌─────────────────────────────────────────┐
│          Streamlit (UI/Frontend)        │
└──────────────────┬──────────────────────┘
                   │
    ┌──────────────┴──────────────┐
    │                             │
┌───▼──────┐          ┌──────────▼──┐
│ Retriever │          │  Generator   │
│(ChromaDB) │          │ (Groq/Llama) │
└───┬──────┘          └──────────┬───┘
    │                             │
    └──────────────┬──────────────┘
                   │
         ┌─────────▼──────────┐
         │ Vector Embeddings  │
         │ (HuggingFace)      │
         └────────────────────┘
```

### Composants clés

| Couche | Technologie | Rôle |
|--------|-------------|------|
| **UI** | Streamlit | Interface conversationnelle |
| **LLM** | Llama 3.1 (Groq API) | Génération de réponses naturelles |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` | Vectorisation des documents |
| **Vector DB** | ChromaDB | Stockage et recherche vectorielle |
| **Extraction** | PyPDFLoader + RecursiveCharacterTextSplitter | Ingestion des PDFs (chunks: 1500 chars) |

---

## 📂 Structure du Projet

```
Assistant_IA/
├── app/
│   └── chat.py                    # 🎨 Interface Streamlit
├── rag/
│   ├── retriever.py               # 🔍 Moteur de recherche vectorielle
│   ├── generator.py               # 🧠 Logique de génération (Groq)
│   └── __init__.py
├── Data/
│   └── Documents/                 # 📄 PDFs source
├── .env.example                   # 🔑 Template de configuration
├── .gitignore                     # 🚫 Fichiers exclus du suivi
├── requirements.txt               # 📦 Dépendances Python
├── LICENSE                        # 📜 MIT License
└── README.md                      # 📖 Ce fichier
```

---

## 🛠️ Installation

### Prérequis
- Python 3.11+
- Une clé API Groq (gratuite sur [console.groq.com](https://console.groq.com))
- pip ou conda

### Instructions

#### 1️⃣ Cloner le repository
```bash
git clone https://github.com/USERNAME/Assistant_IA.git
cd Assistant_IA
```

#### 2️⃣ Créer un environnement virtuel
```bash
# Linux/Mac
python -m venv env
source env/bin/activate

# Windows
python -m venv env
env\Scripts\activate
```

#### 3️⃣ Installer les dépendances
```bash
pip install -r requirements.txt
```

#### 4️⃣ Configurer les variables d'environnement
```bash
# Copier le fichier template
cp .env.example .env

# Éditer .env et ajouter votre clé API
# GROQ_API_KEY=gsk_xxxxxxxxxxxxx
```

#### 5️⃣ Ajouter vos documents
```bash
# Placer vos PDFs dans le dossier
cp /chemin/vers/vos/documents.pdf Data/Documents/
```

#### 6️⃣ Lancer l'application
```bash
streamlit run app/chat.py
```

L'application s'ouvrira sur `http://localhost:8501`

---

## 💬 Utilisation

### Exemple d'interaction

```
👤 User: Quelle est la procédure pour demander une augmentation ?

🤖 Assistant: 
Selon la politique RH de TechCorp, voici les étapes :
1. Prendre RDV avec votre manager direct
2. Préparer un dossier avec vos réalisations (KPIs, projets)
3. Discuter pendant l'entretien (2-3 semaines avant)
4. Votre manager présente au département RH
5. Réponse dans les 2 semaines
```

### Fonctionnalités
- ✅ Chat conversationnel en temps réel
- ✅ Historique de la conversation visible
- ✅ Sources citées (traçabilité)
- ✅ Interface responsive
- ✅ Support du français et anglais

---

## 🔒 Sécurité

### Bonnes pratiques appliquées
- **Clés API** : Stockées dans `.env` (exclu du Git via `.gitignore`)
- **Données sensibles** : Base vectorielle non versionée
- **Permissions** : Repository privé recommandé pour les données réelles
- **Audit** : Logs des requêtes (optionnel)

### Variables d'environnement requises
```
GROQ_API_KEY=gsk_xxxxxxxxxxxxx
```

⚠️ **IMPORTANT** : Ne jamais commiter de clés API publiquement !

---

## 🧪 Développement

### Ajouter un nouveau modèle LLM

Éditer `rag/generator.py` :
```python
# Remplacer Groq par OpenAI, Hugging Face, etc.
from langchain.llms import OpenAI

llm = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

### Améliorer la qualité des embeddings

Tester d'autres modèles HuggingFace :
```python
embeddings = HuggingFaceEmbeddings(
    model_name="intfloat/multilingual-e5-large"  # Meilleur multilangue
)
```

### Ajouter des métadonnées aux chunks

```python
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1500,
    chunk_overlap=200,
    separators=["\n\n", "\n", " "]
)
```

---

## 🤝 Contribution

Les contributions sont les bienvenues ! 🎉

### Processus
1. **Fork** le repository
2. **Créer une branche** : `git checkout -b feature/ma-feature`
3. **Commiter** : `git commit -m "feat: ajout de X"`
4. **Pusher** : `git push origin feature/ma-feature`
5. **Pull Request** : Décrire les changements

### Conventions de commit
```
feat:   Nouvelle fonctionnalité
fix:    Correction de bug
docs:   Mise à jour documentation
refactor: Refactorisation du code
test:   Ajout de tests
```

---

## 📊 Performance & Limitations

### Avantages
- ⚡ Réponses rapides (< 3s) grâce à ChromaDB
- 🎯 Haute pertinence avec embeddings modernes
- 💰 Coût API faible (Groq gratuit à faible usage)
- 🌐 Scalable pour 1000+ documents

### Limitations actuelles
- ⏱️ Temps d'indexation initial (~2-5min pour 100 docs)
- 📄 Documents longs peuvent nécessiter chunking optimisé
- 🔒 Pas de contrôle d'accès par rôle (À implémenter)
- 📊 Pas de dashboard analytics (À ajouter)

---

## 🗺️ Roadmap

- [ ] Dashboard d'analytics (utilisation, queries populaires)
- [ ] Système de feedback utilisateur (👍👎)
- [ ] Support multi-langues automatique
- [ ] Contrôle d'accès basé sur les rôles (RBAC)
- [ ] API REST pour intégration
- [ ] Tests unitaires + CI/CD
- [ ] Docker containerization
- [ ] Monitoring & logging avancé

---

## 📚 Ressources & Documentation

- [Langchain Docs](https://python.langchain.com/)
- [Streamlit Docs](https://docs.streamlit.io/)
- [ChromaDB Guide](https://docs.trychroma.com/)
- [Groq API](https://console.groq.com/docs)
- [RAG Concepts](https://aws.amazon.com/what-is/retrieval-augmented-generation/)

---

=======
# Assistant_IA
POC d'assistant IA avec RAG pour interroger la base de connaissances interne
>>>>>>> 0e83584effc1473a83b4e0e6eb46f901600648e8
