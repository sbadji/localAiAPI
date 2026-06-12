# 🤖 Fondations de l'Ingénierie IA & Multimodalité en Local (Ollama)

Ce dépôt rassemble mes premiers travaux pratiques d'**AI Engineer**, appliqués aux problématiques concrètes de la Supply Chain IT et des processus Agile (contexte industriel type Renault Group). 

L'objectif de ce portfolio est de valider la maîtrise du pilotage de Grands Modèles de Langage (LLM) et de modèles multimodaux s'exécutant **100% en local** sur architecture Apple Silicon (MacBook Air), garantissant la confidentialité absolue des données.

## 🚀 Projets Embarqués dans le Notebook

### 1. Générateur de User Stories (Prompt Engineering & Automatisation)
* **Concept :** Transformation d'une expression de besoin métier brute en une User Story rigoureuse avec critères d'acceptation au format Gherkin (*Given/When/Then*).
* **Technique :** Assignation de rôle, ingénierie de prompt et bridage de la créativité via le contrôle de la température (`temperature: 0.2`) pour un formalisme strict et répétable.

### 2. Traducteur de Logs EDI (Context Engineering & Few-Shot Prompting)
* **Concept :** Traduction de messages d'erreurs techniques bruts de flux logistiques en alertes fonctionnelles claires pour les équipes support.
* **Technique :** Implémentation du **Few-Shot Prompting** et température verrouillée à `0.0`. Ancrage du modèle dans un mini-référentiel documentaire pour supprimer le risque d'hallucination sur des codes d'erreurs industriels.

### 3. Analyseur de Visual Management (Modèles Multimodaux & Vision)
* **Concept :** Extraction automatique de données et génération de plans d'actions à partir de captures visuelles de tableaux Kanban / JIRA.
* **Technique :** Encodage d'images en **Base64**, pilotage du modèle de vision local `llava` avec analyse post-mortem des limites d'acuité visuelle d'un modèle léger face à la densité textuelle d'un outil IT (stratégies de contournement proposées : *visual chunking / cropping*).

## 🛠️ Stack Technique
* **Runtime :** Ollama (exécution locale)
* **Modèles :** `mistral:latest` (Texte), `llava` (Vision)
* **Environnement :** Python 3, Jupyter Notebook (`.ipynb`)