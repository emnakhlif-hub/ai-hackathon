# EcoRoute-LLM & GreenPrompt Optimizer

> **Plateforme d'Éco-Routage Dynamique et de Compression de Prompts pour une IA Générative Frugale**  
> *Développé pour le Hackathon MindShift 3.0 — IA et Durabilité Environnementale*

---

## 📌 Présentation du Projet

L'utilisation croissante des grands modèles de langage (**LLM**) engendre une empreinte énergétique, carbone et hydrique considérable. Lors d'une inférence, la consommation se divise en deux phases :
1. **Phase de Prefill** (Lecture du prompt) : Très gourmande en calcul GPU lors de l'ingestion de contextes RAG ou Few-Shot très longs.
2. **Phase de Decode** (Génération) : Très gourmande en bande passante mémoire.

**EcoRoute-LLM & GreenPrompt Optimizer** apporte une réponse concrète à ce défi grâce au double pipeline **"Compress & Route"** :
* **GreenPrompt** : Élimine la redondance des contextes et préambules pour réduire jusqu'à **70 % des tokens d'entrée**.
* **EcoRoute-LLM** : Analyse la complexité de la tâche et oriente dynamiquement la requête vers la catégorie de modèle la plus sobre (**Nano 8B**, **MoE 13B/8x7B**, ou **Large 70B+**), préservant la qualité tout en réduisant l'empreinte globale de **85 % à 95 %**.

---

## 🚀 Fonctionnalités Clés

- **🗜️ Compression Intelligente (GreenPrompt)** : Traitement des prompts pour éliminer le superflu sans altérer les entités et la question principale.
- **🎯 Éco-Routage Guidé par les Données (EcoRoute-LLM)** : Moteur de décision s'appuyant sur l'analyse de **7 076 évaluations MMLU** sur 27 domaines académiques et professionnels.
- **📊 Bilan d'Impact en Temps Réel** : Estimation instantanée des économies réalisées en **Watt-heures (Wh)**, **grammes de CO₂e (gCO₂e)** et **millilitres d'eau (mL)**.
- **👤 Profilage Utilisateur** : Adaptation des seuils d'exigence selon le profil (Étudiant, Développeur, Entreprise / Acheteur RSE, Chercheur).

---

## 📊 Preuve Conceptuelle (Analyse du Dataset MMLU)

Notre moteur de routage s'appuie sur une analyse empirique directe des performances comparées entre **Mixtral-8x7B (MoE)** et **GPT-4-1106-preview** :

| Catégorie de Tâche | Taux d'Accord Mixtral vs GPT-4 | Recommandation d'Éco-Routage | Gain Énergétique GPU |
| :--- | :---: | :--- | :---: |
| **Sociologie, Marketing, Politique** | **89 % - 92 %** | 🟢 Modèle Nano / MoE (8B - 13B) | **-90 %** |
| **Philosophie, Droit, Médecine** | **78 % - 85 %** | 🔵 Modèle MoE (Mixtral / Qwen-A3B) | **-80 %** |
| **Maths, Machine Learning, Scénarios Moraux** | **54 % - 69 %** | 🔴 Modèle Large (70B+ / GPT-4) | *Justifié* |

---

## 🏗️ Architecture du Code & Dépôt

```text
ecoroute-greenprompt/
├── app.py                   # Interface utilisateur Streamlit & Tableau de bord KPI
├── prompt_compressor.py     # Module GreenPrompt (Compression & Métriques prefill)
├── decision_engine.py       # Moteur d'Éco-Routage EcoRoute (Matrice MMLU & Profils)
├── master_dataset.csv       # Jeu de données d'impact environnemental des modèles
├── requirements.txt         # Dépendances Python (Streamlit, Tiktoken, Pandas, Plotly)
└── README.md                # Documentation officielle du projet
```

---

## ⚙️ Installation & Démarrage Rapide

### 1. Prérequis
Python 3.9+ installé sur votre système (Linux, Windows ou macOS).

### 2. Installation des dépendances
```bash
pip install -r requirements.txt
```

### 3. Lancement de l'application Streamlit
```bash
streamlit run app.py
```
L'interface s'ouvrira automatiquement dans votre navigateur.

---

## 👥 Équipe & Répartition des Rôles (Hackathon 6h)

- **Personne 1 (Data Lead & Moteur de Routage)** : Structuration du dataset MMLU, matrice de correspondance et algorithme `decision_engine.py`.
- **Personne 2 (AI Lead - Compression)** : Implémentation du module `prompt_compressor.py` (mesure des tokens & économies de prefill).
- **Personne 3 (Frontend UI Lead)** : Conception de l'interface Streamlit `app.py`, jauges comparatives "Avant / Après" et intégration générale.

---

## 📜 Licence

Ce projet est sous licence **MIT**. Développé dans le cadre du défi **MindShift 3.0** (GDSC).
