<p align="center">
  <img src="./assets/header.svg" alt="Karima Aleme — M.Sc. Data Science (BGU · RAG Thesis) · B.Sc. Software Engineering" width="100%" />
</p>

<p align="center">
  I build Python backend services, deterministic test harnesses, and RAG evaluation pipelines—because <em>"it looked great in a demo"</em> is not a release strategy.<br/>
  Focused on hybrid retrieval, reproducible benchmarks, and turning edge cases into CI quality gates before production breaks.
</p>

| Capstone Score | Test Suite | Core Architecture |
| :--- | :--- | :--- |
| **99** *(B.Sc. Capstone · `focusflow`)* | **53 passed · 88.13% cov** *(`rag-eval-bench`)* | **FastAPI · pgvector · Redis** *(Hybrid RRF + CI Gate)* |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Flagship Systems

### `01` · [`rag-eval-bench`](https://github.com/karimaaleme11/rag-eval-bench)
`FastAPI` · `PostgreSQL (pgvector HNSW + tsvector GIN)` · `Redis` · `Docker Compose` · `GitHub Actions` · `pytest (53 tests, 88.13% cov)`

Containerized RAG regression harness featuring hybrid RRF retrieval, Redis caching with automatic ingest invalidation, a `/ui` evaluation workbench, and CI regression gates.  
**Why it matters:** Isolates retrieval failures from generation drift so every prompt, chunking, or index change is gated by reproducible tests before merge.

### `02` · [`distributed-ai-agents`](https://github.com/karimaaleme11/distributed-ai-agents)
`Python` · `asyncio` · `Priority Routing` · `Structured Logging`

Asynchronous multi-agent coordination system implementing priority-based task routing, inter-agent messaging, and modular log-analysis orchestration.  
**Why it matters:** Demonstrates predictable concurrent execution and clear message boundaries without brittle shared state.

### `03` · [`focusflow`](https://github.com/karimaaleme11/focusflow)
`Dart` · `B.Sc. Capstone (99)` · `Workflow Validation` · `Defect Analysis`

AI-powered productivity platform built as a B.Sc. capstone project, backed by structured test-case design, edge-case validation, and systematic defect analysis.  
**Why it matters:** Pairs user-facing workflow design with rigorous boundary verification to catch state-transition bugs early.

### `04` · [`ML-Project-Group44`](https://github.com/karimaaleme11/ML-Project-Group44)
`Python` · `pandas` · `Jupyter` · `21,912 Daily Records`

Collaborative machine learning and feature-engineering pipeline trained and evaluated across 21,912 daily weather records.  
**Why it matters:** Applies disciplined preprocessing, feature validation, and reproducible notebook workflows on real-world time-series data.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Engineering Standards

1. **Deterministic Gates** — Every critical pipeline ships with automated assertions, type checks, and CI quality gates rather than manual smoke checks.
2. **Retrieval vs. Generation Isolation** — Measure hybrid retrieval recall and citation grounding independently before tuning prompts or swapping models.
3. **Honest Telemetry** — Validate inputs at the boundary and keep unmeasured claims marked `[ADD METRIC]` until backed by a real corpus and CI run.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Stack & Connect

- **Languages:** ![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=C8B68A) ![C](https://img.shields.io/badge/C-111827?style=flat-square&logo=c&logoColor=94A3B8) ![C++](https://img.shields.io/badge/C%2B%2B-111827?style=flat-square&logo=cplusplus&logoColor=94A3B8) ![Java](https://img.shields.io/badge/Java-111827?style=flat-square&logo=openjdk&logoColor=94A3B8) ![SQL](https://img.shields.io/badge/SQL-111827?style=flat-square&logo=postgresql&logoColor=94A3B8) ![Dart](https://img.shields.io/badge/Dart-111827?style=flat-square&logo=dart&logoColor=94A3B8) ![Bash](https://img.shields.io/badge/Bash-111827?style=flat-square&logo=gnubash&logoColor=94A3B8)
- **Backend & Data:** ![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=flat-square&logo=fastapi&logoColor=C8B68A) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111827?style=flat-square&logo=postgresql&logoColor=94A3B8) ![pgvector](https://img.shields.io/badge/pgvector-111827?style=flat-square) ![Redis](https://img.shields.io/badge/Redis-111827?style=flat-square&logo=redis&logoColor=94A3B8) ![Docker](https://img.shields.io/badge/Docker-111827?style=flat-square&logo=docker&logoColor=94A3B8) ![asyncio](https://img.shields.io/badge/asyncio-111827?style=flat-square&logo=python&logoColor=94A3B8)
- **QA & Tooling:** ![pytest](https://img.shields.io/badge/pytest-111827?style=flat-square&logo=pytest&logoColor=C8B68A) ![mypy](https://img.shields.io/badge/mypy-111827?style=flat-square&logo=python&logoColor=94A3B8) ![ruff](https://img.shields.io/badge/ruff-111827?style=flat-square&logo=ruff&logoColor=94A3B8) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-111827?style=flat-square&logo=githubactions&logoColor=94A3B8) ![Git](https://img.shields.io/badge/Git-111827?style=flat-square&logo=git&logoColor=94A3B8) ![Linux](https://img.shields.io/badge/Linux-111827?style=flat-square&logo=linux&logoColor=94A3B8)
- **AI & Data:** ![PyTorch](https://img.shields.io/badge/PyTorch-111827?style=flat-square&logo=pytorch&logoColor=C8B68A) ![RAG](https://img.shields.io/badge/RAG-111827?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-111827?style=flat-square&logo=pandas&logoColor=94A3B8) ![NumPy](https://img.shields.io/badge/NumPy-111827?style=flat-square&logo=numpy&logoColor=94A3B8) ![Jupyter](https://img.shields.io/badge/Jupyter-111827?style=flat-square&logo=jupyter&logoColor=94A3B8)

<p align="left">
  <a href="https://www.linkedin.com/in/karimaaleme"><img src="https://img.shields.io/badge/LinkedIn-0B0F17?style=for-the-badge&logo=linkedin&logoColor=C8B68A" alt="LinkedIn" /></a>
  <a href="mailto:karimaaleme12@gmail.com"><img src="https://img.shields.io/badge/Email-0B0F17?style=for-the-badge&logo=gmail&logoColor=C8B68A" alt="Email" /></a>
</p>
