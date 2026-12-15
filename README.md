# Prince Cattolico

Python & SQL developer building local-first tools, relational data warehouses, and lightweight Flask dashboards.

**Portfolio:** [princecattolico.github.io](https://princecattolico.github.io)

---

## Projects

| # | Repository | Summary | SQL & Python Stack | CI |
| :---: | :--- | :--- | :--- | :---: |
| `01` | **[CS-Resume-Checker](https://github.com/PrinceCattolico/CS-Resume-Checker)** | ATS resume matcher and skill-gap warehouse | Normalized SQLite schema, `DENSE_RANK()`, `LAG()`, cosine keyword matching, Flask + CLI | [![Tests](https://github.com/PrinceCattolico/CS-Resume-Checker/actions/workflows/tests.yml/badge.svg)](https://github.com/PrinceCattolico/CS-Resume-Checker/actions/workflows/tests.yml) |
| `02` | **[Game-Deal-Scout](https://github.com/PrinceCattolico/Game-Deal-Scout)** | PC game discount and all-time-low price tracker | CheapShark ETL, `MIN() OVER` & `LAG()` window functions, watchlist alerts, SVG charts, GitHub Actions digest | [![Tests](https://github.com/PrinceCattolico/Game-Deal-Scout/actions/workflows/tests.yml/badge.svg)](https://github.com/PrinceCattolico/Game-Deal-Scout/actions/workflows/tests.yml) |
| `03` | **[HackathonPlus-Scout](https://github.com/PrinceCattolico/HackathonPlus-Scout)** | Hackathon, grant, scholarship & fellowship radar | SQLite **FTS5** + triggers, RSS/JSON deduplication, RFC-5545 `.ics` export, GitHub Actions digest | [![Tests](https://github.com/PrinceCattolico/HackathonPlus-Scout/actions/workflows/tests.yml/badge.svg)](https://github.com/PrinceCattolico/HackathonPlus-Scout/actions/workflows/tests.yml) |
| `04` | **[Northampton-Job-Scout](https://github.com/PrinceCattolico/Northampton-Job-Scout)** | Automated Northampton, UK part-time job alert bot | Adzuna UK API, SQLite deduplication (`seen_jobs.db`), Discord embeds, daily GitHub Actions cron | [![Daily Run](https://github.com/PrinceCattolico/Northampton-Job-Scout/actions/workflows/daily.yml/badge.svg)](https://github.com/PrinceCattolico/Northampton-Job-Scout/actions/workflows/daily.yml) |
| `05` | **[Salary-Bench-API](https://github.com/PrinceCattolico/Salary-Bench-API)** | Tech salary & COL purchasing-power benchmark ETL + REST API | FastAPI + Swagger `/docs`, `PERCENT_RANK()` & `NTILE(4)`, CSV ETL audit log, Docker + PostgreSQL | [![Tests](https://github.com/PrinceCattolico/Salary-Bench-API/actions/workflows/tests.yml/badge.svg)](https://github.com/PrinceCattolico/Salary-Bench-API/actions/workflows/tests.yml) |

---

## Stack

- **Languages:** Python, SQL, HTML/CSS/JavaScript
- **Databases:** SQLite (FTS5, CTEs, Window Functions, Triggers), PostgreSQL
- **Tooling:** FastAPI, Flask, Docker, Git, GitHub Actions, Codespaces
