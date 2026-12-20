<div align="center">

[Português](README.md) · **English**

<br/>

<img src="assets/banner-en.svg" alt="Euller Nogueira — AI Engineer" width="100%"/>

<br/>

[![Contact](https://img.shields.io/badge/Email-eullernog7%40gmail.com-1E293B?style=flat-square&logo=gmail&logoColor=white)](mailto:eullernog7@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-nog7-0F172A?style=flat-square&logo=github&logoColor=white)](https://github.com/nog7)

</div>

---

> [!IMPORTANT]
> **Engineering thesis — Evaluated before going live.**  
> No repository here is a thin API wrapper. Every project ships with an **offline evaluation suite (`eval/`)**, real measured metrics, automated CI checks, and a zero-key deterministic local mode that runs in under 2 minutes — alongside production adapters for **Vertex AI / Gemini**, **Azure OpenAI**, and **BigQuery**.

---

### Core Pillars

| 01 · Generative AI & RAG | 02 · Agents & Automation | 03 · Machine Learning |
| :--- | :--- | :--- |
| Hybrid retrieval (BM25 + vector + RRF), multi-page PDF parsing, deterministic sentence-level citation verification, and governed NL2SQL with numeric auditing. | Tool-calling agent runtimes, declarative policy/HITL engines, confidence-based document triage queues, and structured OpenTelemetry tracing. | Personalized recommendations (collaborative filtering + cold-start fallback), catalog/customer segmentation (UMAP + HDBSCAN), and leak-free temporal splits. |

---

### Engineering Showcase (Public Series)

| Repository | Pillar | Technical Highlights & Measured Evidence | Status |
| :--- | :--- | :--- | :---: |
| [**`hybrid-rag-eval`**](https://github.com/nog7/hybrid-rag-eval) | RAG & Eval | SQLite FTS5 BM25 + Vector + query-adaptive RRF over 14 retail docs · **`94.1%` R@3 · `0.919` MRR · `100%` valid citations** | **Live** |
| `support-agent-runtime` | Agents & Policy | Tool calling + declarative policy/HITL engine + OpenTelemetry tracing + Twilio/WhatsApp | Upcoming |
| `doc-triage-hitl` | Document AI | Structured extraction + confidence-based routing + coverage × precision calibration | Upcoming |
| `nl2sql-governed` | NL2SQL & Data | YAML semantic layer + `sqlglot` read-only AST guardrails + DuckDB/BigQuery + numeric audit | Upcoming |
| `recsys-catalog-segments` | Machine Learning | Temporal split, ALS/SVD vs popularity (`NDCG@10`) + UMAP/HDBSCAN customer segments | Upcoming |
| `verified-bi-briefing` | BI Automation | Automated executive briefings with deterministic numeric verification before dispatch | Upcoming |

---

### Production Stack

| Layer | Technologies |
| :--- | :--- |
| **AI, RAG & Evaluation** | Python 3.12+, Vertex AI / Gemini, Azure OpenAI, SQLite FTS5, `pypdf`, `sqlglot`, OpenTelemetry |
| **Machine Learning & Data** | DuckDB, BigQuery, `scikit-learn`, `implicit`, UMAP, HDBSCAN |
| **Backend & Delivery** | FastAPI, Pydantic v2, Docker, Cloud Run / Jobs, GitHub Actions, Pytest, Ruff |

---

<div align="center">
<sub><strong>Euller Nogueira</strong> · AI Engineer · Applied AI Engineering for B2B operations in Brazil and worldwide</sub>
</div>
