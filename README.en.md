# Yassine Zairi

[Français](README.md) · [English](README.en.md)

**Data & AI engineering student — EMSI Casablanca**

I build AI systems that do one precise thing well: help a citizen understand an administrative procedure, let someone question financial data without writing SQL, catch a fraudulent transaction the moment it goes through. The common thread is Morocco — its administration, its banks, its public services — and the belief that they can become simpler without giving up data confidentiality.

From February 2027, I am preparing a six-month final-year internship (stage PFE). The direction is clear: digitalising public services with AI that is secure, sovereign, and built for the citizen.

Casablanca, Morocco · Arabic (native) · French fluent (B2, TCF) · English (B2)

---

## Projects

### [MAA — Morocco Administrative Agent](https://github.com/zairi-yassine/AdminIA)

A conversational agent that guides Moroccan citizens through administrative procedures — SARL company creation, CNSS, OMPIC — and hands them a personalised PDF action plan. Underneath: a ReAct pattern and RAG over 27 official documents (ChromaDB), so answers rest on real texts rather than the model's imagination. The architecture is LLM-agnostic: OpenAI, Groq, or fully local Ollama when citizen data must not leave the machine.

Python, Chainlit, React · 95 unit tests

### [BAM Financial Analytics & Text-to-SQL](https://github.com/zairi-yassine/bam-finance-ai)

Twelve Bank Al-Maghrib PDF reports and a 65,000-row CSV, turned into an agent you can question in natural language. The real work sits in the data: a dbt ELT pipeline and a hybrid star schema shaped so the LLM generates correct SQL. And because a model should not hold the keys to the database, a SQL Guard blocks any unauthorised DML or DDL query.

Azure, dbt, LangGraph, FastAPI, Next.js, Docker

### [FraudLens — Real-time fraud detection](https://github.com/zairi-yassine/FraudLens)

A complete Big Data platform, from ingestion to dashboard. Kafka and Debezium CDC bring in transactions and customers; Spark cleans them through Bronze, Silver and Gold in Delta Lake on MinIO, orchestrated by Airflow. Random Forest and GBT models are tracked in MLflow, and the best one scores every transaction in streaming into PostgreSQL, which Grafana shows in real time while Superset tells the story afterwards.

[Interactive architecture](https://zairi-yassine.github.io/FraudLens/architecture-archify.html) — the full diagram, open it in your browser.

My part of the project: architecture, orchestration, dashboards, real-time scoring and final integration. The ingestion lot was built by a teammate.

### [Reviewly — AI-agent-assisted code review](https://github.com/zairi-yassine/Reviewly)

A collaborative project that reviews GitHub pull requests and publishes its remarks directly on the relevant code lines. Static analysis (Bandit, Semgrep) works alongside four parallel LangGraph LLM agents — Security, Quality, Performance, Tests. Remarks are aggregated, deduplicated, then published as PR comments and in a Next.js web report.

The full flow was verified on a test PR: 10 comments published on the right lines, 116 backend tests. The agents and interface are being finalised in an open PR; I would rather say so than dress it up.

## Experience

**Full-stack web development intern — Banque Centrale Populaire (BCP)**, Casablanca, July–August 2025.
There I built [BankIT-Track](https://github.com/zairi-yassine/BankIT-Track), an IT incident-management application for four user profiles (Django, MySQL): role-based dashboards, automatic J-30 deadline alerts, reporting.

## Skills

- **Languages**: Python, SQL (T-SQL), TypeScript, JavaScript
- **AI & LLMs**: LangGraph, LangChain, RAG (ChromaDB), ReAct, multi-LLM agents, Text-to-SQL, Ollama, OpenAI API
- **Data engineering**: Apache Spark, Kafka, Debezium CDC, Delta Lake, Airflow, dbt, ELT, star schema, pandas
- **ML & visualisation**: scikit-learn, MLflow, Grafana, Superset
- **Cloud & DevOps**: Microsoft Azure (Container Apps, ADLS Gen2, Azure SQL), Docker, Git, GitHub Actions
- **Backend & frontend**: FastAPI, Django, Next.js, React, Tailwind CSS, PostgreSQL, MySQL, SQLite

## Education

- **Master's in Data & Artificial Intelligence** — EMSI Casablanca (2025–2027)
- **Bachelor's in Computer Engineering and Networks** — EMSI Casablanca (2022–2024)

## Contact

[yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com) · [GitHub](https://github.com/zairi-yassine) · [LinkedIn](https://linkedin.com/in/yassine-zairi-4a87771ba)
