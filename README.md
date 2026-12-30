<div align="center">

<img src="assets/banner.svg" alt="Fine-tuning Learning : des pipelines Hugging Face à QLoRA" width="100%">

<br><br>

![Python](https://img.shields.io/badge/Python-3.12-10212a?style=for-the-badge&logo=python&logoColor=ffb627)
![PyTorch](https://img.shields.io/badge/PyTorch-2.7-10212a?style=for-the-badge&logo=pytorch&logoColor=ffb627)
![Transformers](https://img.shields.io/badge/Transformers-4.57-10212a?style=for-the-badge&logo=huggingface&logoColor=ffb627)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-10212a?style=for-the-badge&logo=jupyter&logoColor=ffb627)

**Mon parcours pratique pour apprendre à adapter des Transformers et des LLM<br>à des tâches concrètes : texte, image et conversation.**

[Parcours](#parcours) · [Projets](#projets) · [Installation](#installation) · [Notions](#notions) · [Crédits](#credits)

</div>

---

<h2 id="parcours">🧭 Parcours</h2>

```mermaid
flowchart LR
    A["<b>Découvrir</b><br>Pipelines"] --> B["<b>Classifier</b><br>BERT, DistilBERT"]
    B --> C["<b>Extraire et résumer</b><br>NER, T5"]
    C --> D["<b>Voir</b><br>ViT"]
    D --> E["<b>Adapter un LLM</b><br>LoRA, QLoRA"]

    classDef now fill:#ffb627,stroke:#ffb627,color:#10212a
    classDef next fill:#23404a,stroke:#34606c,color:#f4f1e8
    class A now
    class B,C,D,E next
```

<div align="center"><sub>En jaune : l'étape en cours.</sub></div>

<h2 id="projets">📚 Projets</h2>

| | Projet | Modèles | Données | Statut |
|:-:|---|---|---|:-:|
| **1** | **[Hello Transformers](Hello_transformers/Hello_Transformers.ipynb)**<br>Découverte des pipelines | Modèles pré-entraînés | Exemples simples | 🟡 En cours |
| **2** | **Émotions dans les tweets**<br>Classification multi-classe | BERT | Twitter Sentiment | ⚪ À venir |
| **3** | **Détection de fake news**<br>Comparaison de modèles compacts | DistilBERT, MobileBERT, TinyBERT | Fake News | ⚪ À venir |
| **4** | **Recherche de restaurants**<br>Reconnaissance d'entités (NER) | DistilBERT | MIT Restaurant | ⚪ À venir |
| **5** | **Résumé de dialogues**<br>Génération de résumés | T5-small | SAMSum | ⚪ À venir |
| **6** | **Plats indiens**<br>Classification d'images | ViT | Indian Food Images | ⚪ À venir |
| **7** | **LLM sur données personnalisées**<br>Fine-tuning avec LoRA | Phi-2 | Produits Amazon | ⚪ À venir |
| **8** | **D'un LLM de base à un chatbot**<br>Instruction tuning avec QLoRA | TinyLlama 1.1B | UltraChat 200k | ⚪ À venir |

<details>
<summary><b>Voir les tâches explorées dans Hello Transformers</b></summary>
<br>

| Domaine | Tâches |
|---|---|
| 📝 **Texte** | Classification, NER, questions-réponses, résumé, traduction, génération |
| 🖼️ **Image** | Classification, segmentation |
| 🔊 **Audio** | Synthèse vocale, génération de musique |

</details>

<h2 id="installation">🚀 Installation</h2>

Depuis la racine du projet, sous Windows (PowerShell) :

```powershell
# 1. Créer et activer un environnement virtuel
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1

# 2. Installer les dépendances du cours
pip install -r https://raw.githubusercontent.com/laxmimerit/Fine-Tuning-LLM-with-HuggingFace/main/requirements.txt

# 3. Ouvrir le premier notebook
jupyter notebook Hello_transformers/Hello_Transformers.ipynb
```

> [!TIP]
> Les dépendances installent PyTorch pour CUDA 12.6. Un GPU NVIDIA est recommandé, surtout pour les projets 7 et 8.
> Sans GPU, retirez `device=0` dans les cellules du premier notebook.

<h2 id="notions">🧠 Notions</h2>

| Fondations | Entraînement | LLM |
|---|---|---|
| Architecture des Transformers | Tokenisation | PEFT, LoRA et QLoRA |
| Architecture de BERT | API `Trainer` | Quantification |
| Distillation de connaissances | Métriques d'évaluation | Instruction tuning avec `SFTTrainer` |

<h2 id="credits">🙏 Crédits</h2>

Ce parcours suit le cours **Fine Tuning LLM with HuggingFace Transformers for NLP** de Laxmikant (KGP Talkie). Les notebooks d'origine se trouvent dans son dépôt [Fine-Tuning-LLM-with-HuggingFace](https://github.com/laxmimerit/Fine-Tuning-LLM-with-HuggingFace).
