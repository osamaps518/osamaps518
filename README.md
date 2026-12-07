<h1 align="center">Osama Quttenh</h1>

<p align="center">
  <b>Backend Software Engineer</b> · Python · FastAPI · SQLAlchemy · PostgreSQL
  <br>
  <sub>Jerusalem, Palestine · B.Sc. Computer Science, Birzeit University (2026)</sub>
</p>

<p align="center">
  <a href="https://osamazuhdi.com"><img alt="Website" src="https://img.shields.io/badge/osamazuhdi.com-111827?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://linkedin.com/in/osama-zuhdi"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-111827?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:osamaps5181346@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-111827?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://osamazuhdi.com/osama-quttenh-cv.pdf"><img alt="CV" src="https://img.shields.io/badge/CV-PDF-111827?style=flat-square&logo=readthedocs&logoColor=white"></a>
</p>

---

I build backend systems in Python: APIs, data models, and the tests and pipelines that keep them working. I contribute to the Litestar ecosystem: **[Advanced Alchemy](https://github.com/litestar-org/advanced-alchemy)**, the SQLAlchemy toolkit for Litestar and FastAPI, and **[pytest-databases](https://github.com/litestar-org/pytest-databases)**, real databases as pytest fixtures. Most of what I build for myself is Arabic-first, which keeps leading me into search problems.

**Open to backend engineering roles.**

## Open Source

**[Advanced Alchemy](https://github.com/litestar-org/advanced-alchemy)** · 5 merged pull requests

| PR | What changed |
| --- | --- |
| [#856](https://github.com/litestar-org/advanced-alchemy/pull/856) | **OpenTelemetry support.** Found why OpenTelemetry's SQLAlchemy instrumentation silently missed the library's engines (engine factories were bound at import time, before the instrumentor patched them) and fixed it by resolving factories at call time across sync, async and read-replica routing configs; wrote the integration docs (#856) |
| [#839](https://github.com/litestar-org/advanced-alchemy/pull/839), [#840](https://github.com/litestar-org/advanced-alchemy/pull/840) | **Oracle & SQL Server errors.** Classified constraint violations into `DuplicateKeyError` and `ForeignKeyError` instead of generic `IntegrityError`, tested against Oracle 23ai and SQL Server 2022. |
| [#869](https://github.com/litestar-org/advanced-alchemy/pull/869) | **Litestar query services.** Fixed service providers failing requests for query and async read services, with typed overloads. |
| [#865](https://github.com/litestar-org/advanced-alchemy/pull/865) | **Cache protocols.** Exported cache-region protocols on the public API. |

**[pytest-databases](https://github.com/litestar-org/pytest-databases)** · 1 merged pull request

| PR | What changed |
| --- | --- |
| [#201](https://github.com/litestar-org/pytest-databases/pull/201) | **Worker-isolated SQLite & DuckDB fixtures.** Gave each pytest-xdist worker its own database file in a self-cleaning temp directory, fixing lock errors and cross-test data from workers sharing one single-writer file. |

## Projects

* **[Mutabiq](https://github.com/osamaps518/Mutabiq) · مطابق** `in progress` — Arabic search for PostgreSQL: normalizes spelling variants in Python and SQL with parity tests, adds regional alias packs (بندورة / طماطم), and ships `doctor` and `bench` CLIs.
* **[GHBot](https://github.com/osamaps518/GHBot)** `in progress` — Arabic-first training and nutrition tracker with a modular FastAPI backend and Flutter Android client; will be Mutabiq's first real consumer for Arabic food search.
* **[Souq Al-Balad](https://github.com/osamaps518/souq_al_balad) · سوق البلد** — Peer-to-peer Arabic marketplace (graduation project): FastAPI modular monolith, React/TypeScript frontend, Meilisearch + Gemini hybrid search, Socket.IO chat, AI listing assistant, Azure/Docker, and 1,000+ automated tests in CI.

## Core Stack

`Python` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Django / DRF` · `Pytest` · `Docker` · `GitHub Actions` · `Linux`
