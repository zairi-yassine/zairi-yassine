# Yassine Zairi

[🇫🇷 Français](README.md) · [🇬🇧 English](README.en.md)

**Élève ingénieur Data & IA — EMSI Casablanca**
Agents IA · RAG · Data Engineering · Digitalisation des services publics

Je conçois des systèmes d'IA **sécurisés, souverains et orientés citoyen** pour moderniser l'administration et les services financiers marocains.

> 🎯 **À la recherche d'un stage PFE de 6 mois à partir de février 2027**, idéalement dans la digitalisation des services publics, la data ou l'IA appliquée.
> 📍 Casablanca, Maroc · 🇲🇦 Arabe (natif) · 🇫🇷 Français (B2) · 🇬🇧 English (B2)

---

## Projets phares

### [MAA — Morocco Administrative Agent](https://github.com/zairi-yassine/AdminIA)
Agent IA conversationnel (pattern ReAct) qui guide les citoyens marocains dans leurs démarches administratives (SARL, CNSS, OMPIC…) et génère un plan d'action PDF personnalisé.
- RAG sur 27 documents officiels (ChromaDB) pour limiter les hallucinations
- Architecture LLM-agnostique : OpenAI, Groq ou **Ollama 100 % local** pour la confidentialité des données citoyennes
- Python, Chainlit + React · **95 tests unitaires**

### [BAM Financial Analytics & Text-to-SQL](https://github.com/zairi-yassine/bam-finance-ai)
Plateforme Azure qui transforme 12 rapports PDF de Bank Al-Maghrib et un CSV de 65 000 lignes en un agent IA interrogeable en langage naturel.
- Pipeline ELT (dbt), Star Schema hybride optimisé pour la génération SQL par les LLMs
- Agent Text-to-SQL (LangGraph) avec **SQL Guard** bloquant les requêtes DML/DDL non autorisées
- Docker, Azure Container Apps, FastAPI, Next.js

### [FraudLens — Détection de fraude en temps réel](https://github.com/zairi-yassine/FraudLens)
Plateforme Big Data de bout en bout qui détecte les transactions frauduleuses en temps réel et les visualise dans des tableaux de bord métier.
- Ingestion Kafka + Debezium CDC, traitement Spark (batch et Structured Streaming), Delta Lake sur MinIO
- Orchestration Airflow (Bronze → Silver → Gold), modèles Random Forest / GBT suivis dans MLflow
- Scoring en streaming vers PostgreSQL, dashboards Grafana (temps réel) et Superset (analyse)
- Ma contribution : architecture, orchestration, dashboards, scoring temps réel et intégration finale — le lot ingestion a été réalisé par un coéquipier

### [Reviewly — Revue de code assistée par agents IA](https://github.com/zairi-yassine/Reviewly)
Plateforme collaborative qui relit automatiquement les pull requests GitHub et publie ses remarques directement sur les lignes de code concernées.
- Analyse statique Bandit / Semgrep combinée à **4 agents LLM LangGraph en parallèle** : Sécurité, Qualité, Performance, Tests
- Remarques agrégées et dédupliquées, publiées en commentaires sur la PR et dans un rapport web Next.js
- Flux complet vérifié sur une PR de test : 10 commentaires publiés sur les lignes concernées · 116 tests backend

## Expérience

- **Stagiaire développeur web full-stack — Banque Centrale Populaire (BCP)**, Casablanca (juil.–août 2025)
  Développement de [BankIT-Track](https://github.com/zairi-yassine/BankIT-Track), application de gestion des incidents IT pour 4 profils utilisateurs (Django, MySQL), avec tableaux de bord, alertes automatiques J-30 et reporting.

## Compétences

- **Langages** : Python, SQL (T-SQL), TypeScript, JavaScript
- **IA & LLM** : LangGraph, LangChain, RAG (ChromaDB), ReAct, agents multi-LLM, Text-to-SQL, Prompt Engineering, Ollama, OpenAI API
- **Data Engineering** : Apache Spark, Kafka, Debezium CDC, Delta Lake, Airflow, dbt, ELT, Star Schema, pandas
- **ML & visualisation** : scikit-learn, MLflow, Grafana, Superset
- **Cloud & DevOps** : Microsoft Azure (Container Apps, ADLS Gen2, Azure SQL), Docker, Git, GitHub Actions
- **Backend & Frontend** : FastAPI, Django, Next.js, React, Tailwind CSS, MySQL, SQLite, PostgreSQL

## Formation

- **Master Data & Intelligence Artificielle** — EMSI Casablanca (2025–2027)
- **Licence en Ingénierie Informatique et Réseaux** — EMSI Casablanca (2022–2024)

## Contact

📧 [yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com) · 💻 [github.com/zairi-yassine](https://github.com/zairi-yassine) · 🔗 [LinkedIn](https://linkedin.com/in/yassine-zairi-4a87771ba)
