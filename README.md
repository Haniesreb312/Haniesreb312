<div align="center">

[![Hani Esreb — Software and Data Engineering, Vienna](assets/profile-banner.svg)](https://www.haniesreb.com/)

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-EXPLORE-c6f36b?style=for-the-badge&logo=googlechrome&logoColor=17210a&labelColor=18251f)](https://www.haniesreb.com/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=18251f)](https://www.linkedin.com/in/hani-esreb-b76b412a4/)
[![CV](https://img.shields.io/badge/CV-DOWNLOAD-c6f36b?style=for-the-badge&labelColor=18251f)](https://www.haniesreb.com/HaniEResume.pdf)

[Projects](#engineering-projects) · [Engineering evidence](#engineering-evidence) · [Tech stack](#technical-stack) · [Background](#background) · [Contact](#contact)

</div>

## About me

I'm a computer science engineering graduate and MSc Data Science student at **TU Wien**. I enjoy turning raw data into reliable systems: ingestion, validation, databases, analytical services, APIs and interfaces people can actually use.

I am currently based in Vienna and open to working student, internship and junior opportunities in software engineering, data engineering and applied AI.

## Engineering projects

### QuantScope — Financial research platform

[![QuantScope CI](https://github.com/Haniesreb312/QuantScope/actions/workflows/ci.yml/badge.svg)](https://github.com/Haniesreb312/QuantScope/actions/workflows/ci.yml)
[![Release v0.1.0](https://img.shields.io/badge/release-v0.1.0-c6f36b?labelColor=18251f)](https://github.com/Haniesreb312/QuantScope/releases/tag/v0.1.0)

[![Actual QuantScope dashboard with research overview and price chart](https://raw.githubusercontent.com/Haniesreb312/QuantScope/v0.1.0/docs/screenshots/overview.png)](https://quantscope-demo.onrender.com/)

A full-stack analytical research environment with market exploration, portfolio optimization, Monte Carlo simulation, strategy backtesting and volatility forecasting.

**Python · FastAPI · PostgreSQL · React · TypeScript · Docker**

[Live demo](https://quantscope-demo.onrender.com/) · [Source code](https://github.com/Haniesreb312/QuantScope) · [API reference](https://github.com/Haniesreb312/QuantScope/blob/main/docs/api.md) · [Technical notes](https://github.com/Haniesreb312/QuantScope/blob/main/docs/engineering-notes.md)

The public demo uses synthetic prices for educational research; the free service may take a moment to wake up.

<details>
<summary><b>Explore QuantScope architecture and engineering decisions</b></summary>

```mermaid
flowchart LR
    A["Market data"] --> B["Ingestion & validation"]
    B --> C[("PostgreSQL")]
    C --> D["Analytics services"]
    D --> E["FastAPI"]
    E --> F["React dashboard"]
```

- Designed validated market-data ingestion and persistence, portfolio analytics, walk-forward backtesting and typed API interfaces.
- Built interactive visualizations with React, TypeScript and Plotly.
- Added automated testing, isolated database integration checks, CI and containerized demo deployment.

[Optimizer preview](https://github.com/Haniesreb312/QuantScope/blob/v0.1.0/docs/screenshots/portfolio.png) · [Simulation preview](https://github.com/Haniesreb312/QuantScope/blob/v0.1.0/docs/screenshots/simulation.png) · [Architecture](https://github.com/Haniesreb312/QuantScope/blob/main/docs/architecture.md)

</details>

---

<table>
<tr>
<td width="50%" valign="top">

### ViennaTransitLab

**Urban mobility · Collaborative engineering**

Building the data layer of a public transport analytics platform using GTFS feeds, Python, PostgreSQL and PostGIS.

[Repository](https://github.com/faresajeb/ViennaTransitLab)

<details>
<summary><b>Explore my contributions</b></summary>

- GTFS ingestion, validation and transformation pipelines.
- PostgreSQL/PostGIS schemas, database engineering and bulk data integration.
- Parquet conversion reduced the dataset storage footprint by 91.7%.
- Collaborating with the backend developer through a shared database architecture.

</details>

</td>
<td width="50%" valign="top">

### HealthAI

**Applied AI · Bachelor's thesis**

Full-stack medical information research prototype using retrieval-augmented generation, local LLMs and vector search.

[Repository](https://github.com/Haniesreb312/AI--Powered-Symptom-Checker) · [Published thesis](https://hdl.handle.net/2437/404358)

<details>
<summary><b>Explore the technical design</b></summary>

- Document ingestion, chunking and embedding storage.
- Spring Boot services, pgvector similarity retrieval and Ollama.
- React interface and Keycloak authentication.
- Academic research prototype, not a medical diagnostic tool.

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### TerraScope

**Full-stack · Geospatial analytics**

Interactive country explorer combining maps, economic indicators, multilingual summaries, weather and external APIs.

[Repository](https://github.com/Haniesreb312/TerraScope) · [Live demo](https://terrascopeai.netlify.app/)

<details>
<summary><b>Explore the implementation</b></summary>

- React and TypeScript frontend.
- Country comparisons and interactive visualizations.
- Integration of Gemini, map and economic data services.

</details>

</td>
<td width="50%" valign="top">

### Personal portfolio

**Frontend · Professional engineering showcase**

[![Portfolio homepage](https://raw.githubusercontent.com/Haniesreb312/MyWebsite/main/docs/preview-home.jpg)](https://www.haniesreb.com/)

Responsive project gallery, accessible case studies, theme persistence and downloadable CV.

[Live portfolio](https://www.haniesreb.com/) · [Source code](https://github.com/Haniesreb312/MyWebsite)

</td>
</tr>
</table>

## Engineering evidence

<div align="center">

| QuantScope API tests | API coverage | Frontend tests | ViennaTransitLab records |
| :---: | :---: | :---: | :---: |
| **563 passing** | **99%** | **175** | **10.7M+** |
| Automated testing | API test milestone | UI test milestone | Across nine GTFS tables |

</div>

*December 2026 project milestones, not live counters. Coverage refers to the tested QuantScope API scope.*

<details>
<summary><b>Data engineering: ViennaTransitLab storage optimization</b></summary>

| Dataset format | Storage footprint |
| :--- | ---: |
| Original | 864.32 MiB |
| Parquet | 71.92 MiB |
| Reduction | **91.7%** |

The conversion made the project dataset more compact. The team's PostgreSQL/PostGIS data layer is designed to provide application-ready data for the shared backend.

</details>

## Technical stack

<table>
<tr>
<td valign="top" width="50%">

**Data engineering & analytics**

![Python](https://img.shields.io/badge/Python-18251f?logo=python&logoColor=c6f36b)
![SQL](https://img.shields.io/badge/SQL-18251f?logo=postgresql&logoColor=c6f36b)
![R](https://img.shields.io/badge/R-18251f?logo=r&logoColor=c6f36b)
![pandas](https://img.shields.io/badge/pandas-18251f?logo=pandas&logoColor=c6f36b)
![NumPy](https://img.shields.io/badge/NumPy-18251f?logo=numpy&logoColor=c6f36b)
![scikit-learn](https://img.shields.io/badge/scikit--learn-18251f?logo=scikitlearn&logoColor=c6f36b)

ETL · Data validation · PostGIS · Parquet · SQLAlchemy · Alembic

</td>
<td valign="top" width="50%">

**Software & API engineering**

![Java](https://img.shields.io/badge/Java-18251f?logo=openjdk&logoColor=c6f36b)
![TypeScript](https://img.shields.io/badge/TypeScript-18251f?logo=typescript&logoColor=c6f36b)
![FastAPI](https://img.shields.io/badge/FastAPI-18251f?logo=fastapi&logoColor=c6f36b)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-18251f?logo=springboot&logoColor=c6f36b)
![React](https://img.shields.io/badge/React-18251f?logo=react&logoColor=c6f36b)

REST APIs · Modular services · Typed contracts

</td>
</tr>
<tr>
<td valign="top">

**Applied AI & visualization**

![Plotly](https://img.shields.io/badge/Plotly-18251f?logo=plotly&logoColor=c6f36b)
![Ollama](https://img.shields.io/badge/Ollama-18251f?logo=ollama&logoColor=c6f36b)
![PostgreSQL](https://img.shields.io/badge/pgvector-18251f?logo=postgresql&logoColor=c6f36b)

RAG · LLM integration · Statistical learning · ggplot2 · Recharts

</td>
<td valign="top">

**Infrastructure & quality**

![Docker](https://img.shields.io/badge/Docker-18251f?logo=docker&logoColor=c6f36b)
![Git](https://img.shields.io/badge/Git-18251f?logo=git&logoColor=c6f36b)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-18251f?logo=githubactions&logoColor=c6f36b)
![pytest](https://img.shields.io/badge/pytest-18251f?logo=pytest&logoColor=c6f36b)

CI/CD · Testing · Linux · Vitest · Ruff

</td>
</tr>
</table>

## Background

| Institution / organization | Role |
| :--- | :--- |
| **TU Wien** | MSc Data Science · October 2026 – present |
| **University of Debrecen** | BSc Computer Science Engineering · 4.53/5 GPA |
| **CFI Global Talent** | IT Specialist Intern · April – July 2025 |
| **SYSTEM – Ceramic & Marble Trading** | Part-Time IT Support Assistant (Remote) · June 2024 – September 2026 |

<details>
<summary><b>Certifications and languages</b></summary>

- IBM — Data Fundamentals; Generative AI Essentials
- Certiport / Pearson — six IT Specialist credentials covering JavaScript, HTML/CSS, databases, networking, HTML5 application development and device management.
- English (C1 IELTS) and Arabic (native).

[View credential links and complete profile](https://www.haniesreb.com/#skills)

</details>

## Development activity

[![Portfolio CI](https://github.com/Haniesreb312/MyWebsite/actions/workflows/ci.yml/badge.svg)](https://github.com/Haniesreb312/MyWebsite/actions/workflows/ci.yml)
[![QuantScope CI](https://github.com/Haniesreb312/QuantScope/actions/workflows/ci.yml/badge.svg)](https://github.com/Haniesreb312/QuantScope/actions/workflows/ci.yml)

<details>
<summary><b>Open contribution activity</b></summary>

[![GitHub contribution activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Haniesreb312&bg_color=101713&color=c4d5ca&line=c6f36b&point=ffffff&hide_border=true&area=true)](https://github.com/Haniesreb312?tab=overview)

The graph is provided by an external service. [View native GitHub activity](https://github.com/Haniesreb312) · [Browse repositories](https://github.com/Haniesreb312?tab=repositories)

</details>

## Contact

**Based in Vienna, Austria · Open to opportunities**

[Portfolio](https://www.haniesreb.com/) · [LinkedIn](https://www.linkedin.com/in/hani-esreb-b76b412a4/) · [Email](mailto:haniassreb@hotmail.com)

<div align="center">

[Back to top ↑](#about-me)

</div>
