# Yassine Zairi

[🇫🇷 Français](README.md) · [🇬🇧 English](README.en.md)

**Data & AI engineering student — EMSI Casablanca**
AI agents · RAG · Data engineering · Digitalisation of public services

I build **secure, sovereign, citizen-oriented AI systems** to help modernise Moroccan administration and financial services.

> 🎯 **Looking for a 6-month final-year internship (stage PFE) from February 2027**, ideally in public-service digitalisation, data, or applied AI.
> 📍 Casablanca, Morocco · 🇲🇦 Arabic (native) · 🇫🇷 French (B2) · 🇬🇧 English (B2)

---

## Flagship projects

### [MAA — Morocco Administrative Agent](https://github.com/zairi-yassine/AdminIA)
A conversational AI agent (ReAct pattern) that guides Moroccan citizens through administrative procedures (SARL company creation, CNSS, OMPIC…) and generates a personalised PDF action plan.
- RAG over 27 official documents (ChromaDB) to limit hallucinations
- LLM-agnostic architecture: OpenAI, Groq, or **100% local Ollama** for citizen-data confidentiality
- Python, Chainlit + React · **95 unit tests**

### [BAM Financial Analytics & Text-to-SQL](https://github.com/zairi-yassine/bam-finance-ai)
An Azure platform that turns 12 Bank Al-Maghrib PDF reports and a 65,000-row CSV into an AI agent you can query in natural language.
- ELT pipeline (dbt) with a hybrid star schema optimised for LLM SQL generation
- Text-to-SQL agent (LangGraph) with a **SQL Guard** that blocks unauthorised DML/DDL queries
- Docker, Azure Container Apps, FastAPI, Next.js

### [FraudLens — Real-time fraud detection](https://github.com/zairi-yassine/FraudLens)
An end-to-end Big Data platform that detects fraudulent transactions in real time and visualises them in business dashboards.
- Kafka + Debezium CDC ingestion, Spark processing (batch and Structured Streaming), Delta Lake on MinIO
- Airflow orchestration (Bronze → Silver → Gold), Random Forest / GBT models tracked in MLflow
- Streaming scoring into PostgreSQL, Grafana (real-time) and Superset (analytics) dashboards
- My contribution: architecture, orchestration, dashboards, real-time scoring and final integration — the ingestion lot was built by a teammate

### [Reviewly — AI-agent-assisted code review](https://github.com/zairi-yassine/Reviewly)
A collaborative platform that automatically reviews GitHub pull requests and publishes its remarks directly on the relevant code lines.
- Bandit / Semgrep static analysis combined with **4 parallel LangGraph LLM agents**: Security, Quality, Performance, Tests
- Remarks aggregated and deduplicated, published as PR comments and in a Next.js web report
- Full flow verified on a test PR: 10 comments published on the relevant lines · 116 backend tests

## Experience

- **Full-stack web development intern — Banque Centrale Populaire (BCP)**, Casablanca (Jul–Aug 2025)
  Built [BankIT-Track](https://github.com/zairi-yassine/BankIT-Track), an IT incident-management application for four user profiles (Django, MySQL), with role-based dashboards, automatic J-30 deadline alerts, and reporting.

## Skills

- **Languages**: Python, SQL (T-SQL), TypeScript, JavaScript
- **AI & LLMs**: LangGraph, LangChain, RAG (ChromaDB), ReAct, multi-LLM agents, Text-to-SQL, prompt engineering, Ollama, OpenAI API
- **Data engineering**: Apache Spark, Kafka, Debezium CDC, Delta Lake, Airflow, dbt, ELT, star schema, pandas
- **ML & visualisation**: scikit-learn, MLflow, Grafana, Superset
- **Cloud & DevOps**: Microsoft Azure (Container Apps, ADLS Gen2, Azure SQL), Docker, Git, GitHub Actions
- **Backend & frontend**: FastAPI, Django, Next.js, React, Tailwind CSS, MySQL, SQLite, PostgreSQL

## Education

- **Master's in Data & Artificial Intelligence** — EMSI Casablanca (2025–2027)
- **Bachelor's in Computer Engineering and Networks** — EMSI Casablanca (2022–2024)

## Contact

📧 [yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com) · 💻 [github.com/zairi-yassine](https://github.com/zairi-yassine) · 🔗 [LinkedIn](https://linkedin.com/in/yassine-zairi-4a87771ba)
