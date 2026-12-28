<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg">
  <img src="assets/signature-light.svg" width="100%" alt="Yassine Zairi — ياسين الزايري, élève ingénieur Data et IA à l'EMSI Casablanca. La route du citoyen vers le service public.">
</picture>

[Français](README.md) · [English](README.en.md)

**Élève ingénieur Data & IA — EMSI Casablanca**

**Statut : à la recherche d'un stage PFE de 6 mois, à partir de février 2027.**

Je construis des systèmes d'IA qui servent à quelque chose de précis : aider un citoyen à comprendre une démarche, poser une question à des données financières sans écrire de SQL, repérer une transaction frauduleuse au moment où elle passe. Le fil rouge, c'est le Maroc. Ses administrations, ses banques, ses services publics, et l'idée qu'on peut les rendre plus simples sans brader la confidentialité des données.

Je cherche un stage PFE de 6 mois à partir de février 2027. La direction qui m'intéresse est celle de mes projets : digitaliser les services publics et les services financiers, avec une IA sécurisée, souveraine et pensée pour le citoyen.

Casablanca, Maroc · Arabe (natif) · Français courant (B2) · English (B2)

---

## Projets

### [MAA — Morocco Administrative Agent](https://github.com/zairi-yassine/AdminIA)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/maa-diagram-dark.svg">
  <img src="assets/maa-diagram-light.svg" width="100%" alt="Schéma de fonctionnement de MAA : le citoyen pose sa question, l'agent ReAct cherche dans 27 documents officiels, puis remet un plan d'action PDF.">
</picture>

Un agent conversationnel qui guide les citoyens marocains dans leurs démarches administratives — création de SARL, CNSS, OMPIC — et leur remet un plan d'action PDF personnalisé. Derrière, un pattern ReAct et un RAG branché sur 27 documents officiels (ChromaDB), pour que les réponses s'appuient sur des textes réels plutôt que sur l'imagination du modèle. L'architecture est LLM-agnostique : OpenAI, Groq, ou Ollama en 100 % local quand les données citoyennes ne doivent pas quitter la machine.

Python, Chainlit, React · 95 tests unitaires

### [BAM Financial Analytics & Text-to-SQL](https://github.com/zairi-yassine/bam-finance-ai)

![Capture réelle de BAM Financial AI : une question en français sur le taux de change moyen de l'EUR en 2023, la réponse de l'agent et le bouton pour voir la requête SQL générée.](assets/bam-demo.jpg)

Douze rapports PDF de Bank Al-Maghrib et un CSV de 65 000 lignes, transformés en un agent qu'on interroge en langage naturel. Le travail de fond est dans les données : un pipeline ELT sous dbt, un star schema hybride pensé pour que le LLM génère du SQL juste. Et parce qu'un modèle ne doit pas avoir les clés de la base, un SQL Guard bloque toute requête DML ou DDL non autorisée.

Azure, dbt, LangGraph, FastAPI, Next.js, Docker

### [FraudLens — Détection de fraude en temps réel](https://github.com/zairi-yassine/FraudLens)

![Capture réelle du dashboard Grafana de FraudLens : pics de fraude prédite, flux de transactions et total des fraudes prédites en temps réel.](assets/fraudlens-grafana.jpg)

Une plateforme Big Data complète, de l'ingestion au tableau de bord. Kafka et Debezium CDC font entrer les transactions et les clients ; Spark les nettoie en Bronze, Silver puis Gold dans Delta Lake sur MinIO, orchestré par Airflow. Les modèles Random Forest et GBT sont suivis dans MLflow, et le meilleur score chaque transaction en streaming vers PostgreSQL, que Grafana affiche en temps réel pendant que Superset raconte l'histoire en différé.

[Architecture interactive](https://zairi-yassine.github.io/FraudLens/architecture-archify.html) — le schéma complet, à ouvrir dans le navigateur.

Ma part du projet : l'architecture, l'orchestration, les dashboards, le scoring temps réel et l'intégration finale. Le lot ingestion a été réalisé par un coéquipier.

### [Reviewly — Revue de code assistée par agents IA](https://github.com/zairi-yassine/Reviewly)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/reviewly-diagram-dark.svg">
  <img src="assets/reviewly-diagram-light.svg" width="100%" alt="Schéma de fonctionnement de Reviewly : une pull request déclenche Bandit et Semgrep plus quatre agents LangGraph, les remarques sont publiées sur les lignes de code et dans un rapport web.">
</picture>

Un projet collaboratif qui relit les pull requests GitHub et publie ses remarques directement sur les lignes de code concernées. L'analyse statique (Bandit, Semgrep) travaille aux côtés de quatre agents LLM LangGraph en parallèle — Sécurité, Qualité, Performance, Tests. Les remarques sont agrégées, dédupliquées, puis publiées en commentaires sur la PR et dans un rapport web Next.js.

Le flux complet a été vérifié sur une PR de test : 10 commentaires publiés sur les bonnes lignes, 116 tests backend. Les agents et l'interface sont encore dans une [PR ouverte](https://github.com/zairi-yassine/Reviewly/pull/22), pas encore mergée dans `main` ; je préfère le dire plutôt que de le maquiller.

## Expérience

**Stagiaire développeur web full-stack — Banque Centrale Populaire (BCP)**, Casablanca, juillet–août 2025.
J'y ai développé [BankIT-Track](https://github.com/zairi-yassine/BankIT-Track), une application de gestion des incidents IT pour quatre profils utilisateurs (Django, MySQL) : tableaux de bord par rôle, alertes automatiques à J-30, reporting.

Autre projet : [gestion-locative](https://github.com/zairi-yassine/gestion-locative), une application de gestion locative en TypeScript.

## Compétences

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
    <img src="assets/skills-light.svg" alt="Python, TypeScript, JavaScript, Kafka, scikit-learn, Grafana, Azure, Docker, Git, GitHub Actions, FastAPI, Django, Next.js, React, Tailwind CSS, PostgreSQL, MySQL, SQLite">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/skills-extra-dark.svg">
    <img src="assets/skills-extra-light.svg" alt="LangGraph, LangChain, Ollama, Apache Spark, Apache Airflow, dbt, MLflow, Apache Superset, Debezium, Delta Lake, ChromaDB, SQL">
  </picture>
</p>

Concepts : RAG, ReAct, Text-to-SQL.

## Formation

- **Master Data & Intelligence Artificielle** — EMSI Casablanca (2025–2027)
- **Licence en Ingénierie Informatique et Réseaux** — EMSI Casablanca (2022–2024)

## Contact

[yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com) · [GitHub](https://github.com/zairi-yassine) · [LinkedIn](https://linkedin.com/in/yassine-zairi-4a87771ba)
