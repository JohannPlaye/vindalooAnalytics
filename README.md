# VindalooAnalytics

## 🧭 Vision

**VindalooAnalytics** est une plateforme visant à transformer les jeux de données publiés sur **data.gouv.fr** en objets analytiques gouvernés, interrogeables en langage naturel, en s’appuyant exclusivement sur des briques **open source** et des **LLMs libres**.

L’objectif n’est pas seulement d’ingérer des données publiques, mais de :

* comprendre leur structure réelle,
* garantir une couche sémantique maîtrisée,
* et offrir une interface conversationnelle fiable, explicable et traçable.

---

## 🎯 Objectifs

* Découvrir et analyser automatiquement les jeux de données de data.gouv.fr
* Ingerer les données de manière brute et traçable dans ClickHouse
* Générer une modélisation sémantique via Cube.dev (assistée par LLM)
* Permettre l’interrogation des données via un chatbot en langage naturel
* Maintenir un contrôle humain sur les étapes critiques (ingestion, modélisation)

---

## 🚫 Hors périmètre

* Nettoyage ou enrichissement métier avancé des données
* Remplacement complet d’outils BI traditionnels
* Mise à jour temps réel ou streaming
* Déploiement automatique de modèles analytiques sans validation humaine
* Utilisation de modèles propriétaires ou fermés

---

## 🧱 Architecture générale

```
[data.gouv.fr]
      │
      ▼
[Catalog Analyzer]
      │
      ▼
[Admin UI] ── validation humaine
      │
      ▼
[Ingestion Pipeline]
      │
      ▼
[ClickHouse RAW]
      │
      ▼
[LLM Data Modeler]
      │
      ▼
[Cube.dev]
      │
      ▼
[LLM Analyst]
      │
      ▼
[Chatbot UI]
```

---

## 🗂️ Composants

### 1. Catalogue & analyse des datasets

* Scan automatique ou manuel du catalogue data.gouv.fr
* Normalisation des métadonnées (titre, description, organisation, licence)
* Analyse des ressources (CSV, API, fichiers structurés)
* Détection automatique :

  * schéma
  * types
  * granularité
  * dimensions et mesures potentielles

---

### 2. Interface d’administration

Fonctionnalités :

* Sélection des jeux de données à intégrer
* Paramétrage de l’ingestion (source, fréquence)
* Visualisation du schéma détecté
* Validation ou édition des modèles Cube.dev proposés
* Suivi des statuts :

  * découvert
  * analysé
  * ingéré
  * modélisé
  * exposé

---

### 3. Ingestion des données

Principes :

* Ingestion **append-only**
* Stockage **brut** (RAW)
* Aucune transformation métier destructive

Schéma type ClickHouse :

```
raw.dataset_<dataset_id>
- _ingestion_date
- _source_url
- _hash
- <colonnes source>
```

---

### 4. Modélisation sémantique (Cube.dev)

* Analyse du schéma RAW
* Génération assistée par LLM de schémas Cube.dev
* Définition :

  * dimensions
  * mesures
  * granularité
* Validation humaine obligatoire
* Versioning des cubes (Git)

---

### 5. Chatbot utilisateur

* Interface conversationnelle (Next.js)
* Traduction langage naturel → requêtes Cube.dev
* Restitution des résultats avec :

  * chiffres
  * contexte
  * sources
  * limites connues du dataset
* Aucun accès direct au SQL ou à ClickHouse

---

## 🤖 LLMs utilisés

Le projet repose sur **plusieurs LLMs spécialisés**, chacun ayant un rôle clairement délimité. Cette séparation permet de maximiser la qualité, la robustesse et la gouvernance du système.

### Rôles et modèles

| Rôle                             | Fonction                                                                    | Modèle retenu        |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------- |
| **Data Analyzer / Cube Modeler** | Analyse des schémas, génération de code Cube.dev, sorties structurées       | **Qwen‑2.5‑Coder**   |
| **Analyst NL → Cube**            | Compréhension des questions utilisateur, génération de requêtes Cube (JSON) | **Mistral Instruct** |
| **Narrateur**                    | Explication des résultats, contextualisation, reformulation en français     | **Mistral Instruct** |

### Principes clés

* Qwen est utilisé exclusivement pour les tâches **code, structure et modélisation analytique**
* Mistral est utilisé exclusivement pour les tâches **conversationnelles et explicatives**
* Aucun LLM n’a accès direct à ClickHouse
* Cube.dev constitue l’unique contrat entre les LLMs et les données

Tous les modèles sont **libres**, **auto‑hébergés** (vLLM, Ollama, etc.).

---

## 🧑‍💻 Stack technique

* **Frontend** : Next.js
* **Backend** : API Routes / Server Actions
* **Ingestion** : Python / shell
* **Base analytique** : ClickHouse
* **Couche sémantique** : Cube.dev
* **LLMs** : open source uniquement

---

## 🔐 Principes de gouvernance

* Séparation stricte : RAW / Sémantique / Présentation
* Human-in-the-loop à chaque étape critique
* Le LLM est un assistant, jamais une source de vérité
* Traçabilité complète des données et des réponses
* Reproductibilité des analyses

---

## 📈 Critères de succès

* Un dataset peut être découvert → ingéré → modélisé → interrogé en moins d’une heure (hors validation humaine)
* Les réponses utilisateur sont sourcées et explicables
* Aucun accès direct au SQL depuis l’interface utilisateur
* Les modèles Cube sont versionnés et auditables

---

## 🛣️ Roadmap indicative

### Phase 0 – Spike

* 2–3 datasets
* CSV uniquement
* Cube semi-manuel

### Phase 1 – MVP

* Scan automatique data.gouv.fr
* Ingestion ClickHouse RAW
* Cube généré + validé
* Chatbot fonctionnel

### Phase 2 – Industrialisation

* Versioning avancé
* Monitoring ingestion
* Amélioration prompts LLM
* Gestion multi-datasets avancée

---

## 🗃️ Organisation du dépôt

Le dépôt est organisé de manière à refléter la séparation stricte des responsabilités :

```
/
├─ apps/
│  ├─ web/              # Next.js (admin + chatbot)
│
├─ services/
│  ├─ catalog-analyzer/ # Scan et analyse data.gouv.fr (Python)
│  ├─ ingestion/        # Pipelines ingestion ClickHouse (Python / sh)
│  ├─ llm-orchestrator/ # Appels LLM, prompts, contrats JSON
│
├─ cubes/
│  ├─ schemas/          # Schémas Cube.dev versionnés
│
├─ infra/
│  ├─ clickhouse/
│  ├─ cube/
│  ├─ llm/
│
├─ docs/
│  ├─ architecture.md
│  ├─ prompts.md
│  ├─ governance.md
│
└─ README.md
```

---

## 📄 Licence

Projet conçu pour être publié sous une licence open source (à définir : Apache 2.0 / MIT).

---

## ✨ Philosophie

> Rendre les données publiques réellement exploitables, sans sacrifier la rigueur analytique ni la transparence.
