![Hani Esreb — Software and Data Engineering in Vienna, Austria](assets/profile-banner.svg)

[**Portfolio ↗**](https://www.haniesreb.com/)　 ·　 [LinkedIn](https://www.linkedin.com/in/hani-esreb-b76b412a4)　 ·　 [Email](mailto:haniassreb@hotmail.com)

I'm Hani, an MSc Data Science student at **TU Wien**. I build applications that help people explore data, from portfolio risk to Vienna’s public transport network. I’m looking for working student, internship and junior roles in Vienna.

## QuantScope

[**Try the live demo ↗**](https://quantscope-demo.onrender.com/) · [Source code](https://github.com/Haniesreb312/QuantScope) · [API guide](https://github.com/Haniesreb312/QuantScope/blob/main/docs/api.md) · [v0.1.0](https://github.com/Haniesreb312/QuantScope/releases/tag/v0.1.0)

How much do trading costs change a strategy’s performance? I built QuantScope to explore questions like this. Try running a backtest twice with different transaction costs, then compare the results against the same benchmark.

[![QuantScope dashboard showing the research overview and price chart](https://raw.githubusercontent.com/Haniesreb312/QuantScope/v0.1.0/docs/screenshots/overview.png)](https://quantscope-demo.onrender.com/)

The public demo uses synthetic data and may take a moment to wake up. You can also [view the portfolio optimizer](https://github.com/Haniesreb312/QuantScope/blob/v0.1.0/docs/screenshots/portfolio.png) or [preview a Monte Carlo simulation](https://github.com/Haniesreb312/QuantScope/blob/v0.1.0/docs/screenshots/simulation.png).

<details>
<summary><b>How I built and tested QuantScope</b></summary>

- **Data and API** — I built a Python pipeline to validate market prices, store them in PostgreSQL and serve analytics through FastAPI.
- **Research** — I implemented constrained portfolio optimization, walk-forward backtesting and volatility forecasting.
- **Interface** — I built the dashboard in React and TypeScript with Plotly charts and generated API types from OpenAPI.
- **Delivery** — I packaged the demo with Docker and configured GitHub Actions to check the frontend, Python services and PostgreSQL integration.

[Engineering notes](https://github.com/Haniesreb312/QuantScope/blob/main/docs/engineering-notes.md) · [CI runs](https://github.com/Haniesreb312/QuantScope/actions)

</details>

## More projects

| Project | My contribution |
| --- | --- |
| [**ViennaTransitLab**](https://github.com/faresajeb/ViennaTransitLab) | On a two-person team, I built a pipeline for 10.7 million Wiener Linien timetable records across nine tables. Converting the data to Parquet cut storage from 864 MiB to 72 MiB. |
| [**HealthAI**](https://github.com/Haniesreb312/AI--Powered-Symptom-Checker) | For my [bachelor’s thesis](https://hdl.handle.net/2437/404358), I combined Spring Boot, pgvector and a local language model to research symptom assessment using document retrieval. |
| [**TerraScope**](https://github.com/Haniesreb312/TerraScope) | I built a React and TypeScript app for comparing countries through maps, economic indicators and multilingual summaries. |
| [**WealthWise**](https://github.com/Haniesreb312/Financial-Advisor) | I worked with a team on a financial planning app for budgets, portfolios and retirement planning using React, Express and Supabase. |

## Tools I use

![Python, Java, TypeScript, R, FastAPI, Spring, React, PostgreSQL, Docker, Git and GitHub Actions](https://skillicons.dev/icons?i=python,java,ts,r,fastapi,spring,react,postgres,docker,git,githubactions&perline=11)

**Data & ML**　SQL · pandas · NumPy · scikit-learn · PostGIS · Parquet  
**Testing & visualization**　pytest · Vitest · Plotly · ggplot2

## Background

**TU Wien** · MSc Data Science, in progress  
**University of Debrecen** · BSc Computer Science Engineering, 4.53/5  
**Languages** · English (C1) and Arabic (native)

<details>
<summary>GitHub activity</summary>

[![Hani’s contribution activity](https://github-readme-activity-graph.vercel.app/graph?username=Haniesreb312&bg_color=081629&color=c6e2fb&line=54efe2&point=2896ed&hide_border=true&area=true)](https://github.com/Haniesreb312?tab=repositories)

[Browse my repositories](https://github.com/Haniesreb312?tab=repositories)

</details>
