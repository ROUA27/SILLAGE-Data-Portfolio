# SILLAGE | Data Science & AI Portfolio — Roua Cherni

**Data Science · Machine Learning · Deep Learning · Generative AI · Data Engineering**

Portfolio individuel construit à partir de mon travail sur **SILLAGE**, projet collectif réalisé lors du hackathon HETIC × Givaudan (décembre 2026), puis approfondi par des expérimentations reproductibles en Python.

**[Projet collectif SILLAGE Smart IA](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia)** · **[Architecture technique](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia/blob/main/docs/ARCHITECTURE.md)** · **[LinkedIn](https://www.linkedin.com/in/roua-cherni-8bb6542a7/)**

## Le projet : de la donnée à l'aide à la décision

Comment distinguer un buzz alimentaire temporaire d'une tendance potentiellement durable, anticiper l'évolution de l'intérêt et contextualiser les signaux sur plusieurs marchés ?

SILLAGE combine des méthodes statistiques, des modèles de Machine Learning et de Deep Learning, ainsi qu'un assistant conversationnel enrichi par RAG (Retrieval-Augmented Generation). L'objectif est de faciliter la veille et la priorisation des investigations métier, sans prétendre prédire les ventes.

### Chiffres clés

| Indicateur | Résultat |
|---|---:|
| Concepts alimentaires collectés | 150 |
| Marchés étudiés (FR, US, JP, KR, AE) | 5 |
| Séries concept–marché auditées | 724 |
| Observations mensuelles conservées | 66 889 |
| Séries techniquement admissibles | 636 / 724 (87,8 %) |
| Observations validées techniquement | 59 784 |
| Historique | 94 mois (2019–2026) |
| Entrées candidates des catalogues OFF / CAA | 76 830 |
| Architecture collective | 3 agents, 5 modules, 1 API |

## Mes contributions individuelles au hackathon

| Domaine | Réalisations et responsabilités |
|---|---|
| Data Engineering | Collecte et préparation du GT150, harmonisation multi-marchés, contrôle qualité, traçabilité, structuration CSV/JSON et SQLite. Préparation des catalogues Open Food Facts et CAA Japon. |
| Machine Learning — M2 | Développement et évaluation du classifieur buzz/tendance : feature engineering temporel, StandardScaler, K-Means sur 94 concepts réels, détecteur d'incertitude ExtraTrees, tests et analyse des erreurs. |
| Deep Learning — M3 | Développement et validation de modèles de prévision temporelle CNN 1D, fenêtres glissantes, comparaison à des baselines et prévisions à 1, 3 et 6 mois. |
| IA générative — M5 | Développement de l'Agent 3 : recherche documentaire BM25, ChromaDB, embeddings locaux, intégration Qwen 3.5 via Ollama, contrôle de provenance et de citations. |
| Architecture et intégration | Conception de l'architecture Smart IA, intégration M1–M3 dans l'Agent 1, orchestration des agents, API REST FastAPI unique, Swagger/OpenAPI, chatbot contextualisé, tests et documentation technique. |
| Analyse et visualisation | Exploration statistique, séries temporelles, visualisations Python et utilisation de Microsoft Power BI dans les travaux Data. |

**Périmètre collectif :** le détecteur statistique M1 original et le module comparatif M4 sont des contributions de l'équipe. Mon travail comprend leur intégration et, pour M1, des expérimentations individuelles complémentaires dans ce portfolio.

### Architecture fonctionnelle

```mermaid
flowchart TD
    GT["Google Trends / GT150"] --> M1["M1 — Détection statistique"]
    M1 --> M2["M2 — Classification ML"]
    M2 --> M3["M3 — Prévision CNN 1D"]
    GT --> M4["M4 — Comparaison internationale"]
    OFF["Open Food Facts / CAA"] --> M5["M5 — Catalogue et RAG"]
    M3 --> API["FastAPI — Orchestration"]
    M4 --> API
    M5 --> API
    API --> CHAT["Chatbot Qwen 3.5 — Synthèse contextualisée"]
```

### Résultats et validation

- **M2 :** 95,83 % d'exactitude (115/120) sur un jeu de test synthétique de cas clairs. Ce résultat ne représente pas une précision commerciale sur les concepts réels, qui ne disposent pas de labels indépendants.
- **M3 :** prévisions d'indices relatifs à trois horizons, avec séparation des concepts d'entraînement et d'évaluation et comparaison à des baselines.
- **Intégration :** inférence gelée réelle documentée sur la pistache dans cinq marchés ; vérification des empreintes des modèles et absence de réentraînement pendant l'inférence.
- **M5 :** séparation des candidats produits et des preuves documentaires admissibles ; signalement explicite de l'absence de documents et contrôle ciblé des réponses générées.

**Preuves techniques :** [Model Card M2](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia/blob/main/M2/docs/MODEL_CARD_V43.md) · [M3](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia/tree/main/M3) · [Agent 3 / M5](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia/tree/main/agent3_m5) · [Recette et limites](https://github.com/Hetic-Hackathon-Givaudan-2026-Groupe-22/sillage-smart-ia/blob/main/docs/RECETTE_ET_LIMITES.md)

## Notebooks individuels

Ces travaux prolongent le hackathon et mettent en évidence ma démarche d'analyse, d'expérimentation et d'évaluation. Les notebooks sont rédigés en français.

| Notebook | Compétences démontrées | Accès |
|---|---|---|
| 01 — Exploration et qualité des données | Audit de 724 séries, EDA sur 1 316 observations, moyennes mobiles, comparaison de règles qualité | [GitHub](01_Exploration_Donnees.ipynb) · [Colab](https://colab.research.google.com/github/ROUA27/SILLAGE-Data-Portfolio/blob/main/01_Exploration_Donnees.ipynb) |
| 02 — Tests et amélioration du détecteur M1 | 9 tests contrôlés, 9 combinaisons de seuils, validation des entrées, non-régression | [GitHub](02_Tests_et_Amelioration_M1.ipynb) · [Colab](https://colab.research.google.com/github/ROUA27/SILLAGE-Data-Portfolio/blob/main/02_Tests_et_Amelioration_M1.ipynb) |
| 03 — Analyse statistique descriptive GT150 | Statistiques sur 636 séries, distributions, boxplots, trajectoires, sensibilité du contrôle qualité | Réalisé localement — publication à venir |
| 04 — Expérimentation IA générative Qwen | Comparaison de prompts, fidélité des chiffres, complétude, pertinence, format et limites des réponses | Expérimentation locale — finalisation et revue avant publication |

## Stack technique

| Domaine | Technologies et méthodes |
|---|---|
| Data Science & BI | Python, pandas, NumPy, Jupyter, Matplotlib, Power BI |
| Data Engineering | SQL, SQLite, CSV, JSON/JSONL, pipelines, contrôles qualité, SHA-256 |
| Machine Learning | scikit-learn, K-Means, ExtraTrees, feature engineering, évaluation |
| Deep Learning | CNN 1D, forecasting, fenêtres temporelles, baselines |
| Generative AI | Qwen 3.5, Ollama, RAG, BM25, ChromaDB, nomic-embed-text, prompt engineering |
| Software Engineering | FastAPI, REST, Swagger/OpenAPI, Git, GitHub, pytest, documentation |

## Reproduire les notebooks

```bash
git clone https://github.com/ROUA27/SILLAGE-Data-Portfolio.git
cd SILLAGE-Data-Portfolio
python -m pip install -r requirements.txt
jupyter lab
```

Les notebooks 01 et 02 incluent leurs extraits et résultats sauvegardés ; ils sont également accessibles via Colab. Le notebook 03 utilise les fichiers GT150 du clone autorisé de SILLAGE. Le notebook 04 analyse des réponses archivées ; rejouer les appels nécessite une instance locale opérationnelle de SILLAGE et Ollama. Les modèles, données et index non redistribuables ne sont pas fournis automatiquement par un clone.

## Rigueur scientifique et attribution

Les indices Google Trends sont relatifs et normalisés rétrospectivement. Ils ne mesurent ni ventes ni parts de marché. Les décalages entre marchés ne démontrent pas de causalité. Les entrées OFF/CAA sont des candidats à vérifier, non des preuves indépendantes. Les tests synthétiques sont distingués des données réelles ; la validation technique est distinguée de la validation métier.

Ce portfolio présente mes contributions individuelles et des expérimentations académiques complémentaires au projet collectif HETIC × Givaudan, groupe 22. Il ne revendique pas la propriété exclusive du travail de l'équipe. Les droits des sources et des documents internes doivent être respectés ; aucune clé API ni donnée confidentielle ne doit être publiée.

**Roua Cherni** — Mastère Data & IA, HETIC | Data Science, ML, IA générative et Computer Vision.
