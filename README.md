<div align="center">

**Português** · [English](README.en.md)

<br/>

<img src="assets/banner-pt.svg" alt="Euller Nogueira — AI Engineer" width="100%"/>

<br/>

[![Contato](https://img.shields.io/badge/Email-eullernog7%40gmail.com-1E293B?style=flat-square&logo=gmail&logoColor=white)](mailto:eullernog7@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-nog7-0F172A?style=flat-square&logo=github&logoColor=white)](https://github.com/nog7)

</div>

---

> [!IMPORTANT]
> **Tese de engenharia — Avaliado antes de entrar em uso.**  
> Nenhum repositório aqui é um *wrapper* de API. Todo projeto nasce com **suíte de avaliação offline (`eval/`)**, métricas reais medidas, testes automatizados no CI e modo local determinístico que roda em menos de 2 minutos — mantendo adaptadores prontos para **Vertex AI / Gemini**, **Azure OpenAI** e **BigQuery**.

---

### Pilares de Atuação

| 01 · IA Generativa & RAG | 02 · Agentes & Automação | 03 · Machine Learning |
| :--- | :--- | :--- |
| Busca híbrida (BM25 + vetorial + RRF), extração de PDFs multipágina, verificação determinística de citações e NL2SQL governado com auditoria numérica. | Runtimes de agentes com *tool calling*, motor explícito de regras, aprovação humana (*human-in-the-loop*), triagem documental por confiança e tracing OpenTelemetry. | Recomendação personalizada (filtragem colaborativa + *cold-start*), segmentação de catálogo/clientes (UMAP + HDBSCAN) e avaliação temporal sem *data leakage*. |

---

### Vitrine de Engenharia (Série Pública)

| Projeto | Pilar | Destaque Técnico & Evidência | Status |
| :--- | :--- | :--- | :---: |
| [**`hybrid-rag-eval`**](https://github.com/nog7/hybrid-rag-eval) | RAG & Avaliação | SQLite FTS5 BM25 + Vetorial + RRF adaptativo em 14 docs de varejo · **`94.1%` R@3 · `0.919` MRR · `100%` citações válidas** | **Publicado** |
| `support-agent-runtime` | Agentes & Regras | Tool calling + motor declarativo de políticas/HITL + tracing OpenTelemetry + Twilio/WhatsApp | Em breve |
| `doc-triage-hitl` | Document AI | Extração estruturada + roteamento por limiar de confiança + curva cobertura × precisão | Em breve |
| `nl2sql-governed` | NL2SQL & Dados | Camada semântica YAML + guardrail AST (`sqlglot` read-only) + DuckDB/BigQuery + auditoria numérica | Em breve |
| `recsys-catalog-segments` | Machine Learning | Split temporal real, ALS/SVD vs popularidade (`NDCG@10`) + segmentação UMAP/HDBSCAN | Em breve |
| `verified-bi-briefing` | Automação BI | Relatórios executivos automatizados com verificador numérico determinístico anti-alucinação | Em breve |

---

### Stack de Produção

| Camada | Tecnologias |
| :--- | :--- |
| **IA, RAG & Avaliação** | Python 3.12+, Vertex AI / Gemini, Azure OpenAI, SQLite FTS5, `pypdf`, `sqlglot`, OpenTelemetry |
| **Machine Learning & Dados** | DuckDB, BigQuery, `scikit-learn`, `implicit`, UMAP, HDBSCAN |
| **Backend & Entrega** | FastAPI, Pydantic v2, Docker, Cloud Run / Jobs, GitHub Actions, Pytest, Ruff |

---

<div align="center">
<sub><strong>Euller Nogueira</strong> · AI Engineer · Consultoria e Engenharia de IA para operações B2B no Brasil e no exterior</sub>
</div>
