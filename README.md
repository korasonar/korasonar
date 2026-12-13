# David Alejandro Bustamante (`korasonar`)

**Data Analyst** · Necochea / Quequén, Buenos Aires, Argentina

Public labs, not client systems.

Python and SQL check the model: schema, citations, and arithmetic. The LLM only structures messy text, and only when an API key is present. The procurement demo in the browser does not call a model.

- **Procurement lab (no model in the browser):** [korasonar.github.io/auditor.html](https://korasonar.github.io/auditor.html)
- **Other labs:** [korasonar.github.io](https://korasonar.github.io)
- **LinkedIn:** [linkedin.com/in/davidbustamante-ar](https://www.linkedin.com/in/davidbustamante-ar/)

---

## System Architecture & Deterministic Guardrails

```mermaid
flowchart TD
    subgraph Ingestion["1. Data & Document Ingestion"]
        A1["Macro APIs (DFF, DXY, WALCL)"]
        A2["Financial Docs & News Feeds"]
        A3["PO + GRN + Invoice Triads"]
    end

    subgraph Core["2. Processing & LLM Extraction"]
        B1["Python 3.11+ Stdlib ETL"]
        B2["Gemini 2.5 Flash (Self-Healing JSON)"]
    end

    subgraph Gates["3. Deterministic Quality Gates"]
        C1["Schema & Arithmetic Validators"]
        C2["Closed [DOC-ID] Citation Grounding"]
        C3["unittest CI/CD Regression Gates"]
    end

    subgraph Surfaces["4. Decoupled Production Surfaces"]
        D1["korasonar.github.io (Macro & AI Ops Terminal)"]
        D2["korasonar.github.io/auditor.html (B2B AP Audit)"]
        D3["BigQuery SQL & Tableau Public"]
    end

    A1 --> B1 --> C1
    A2 --> B2 --> C2
    A3 --> B2 --> C1
    C1 --> C3
    C2 --> C3
    C3 --> D1
    C3 --> D2
    C3 --> D3
```

---

## Production Architecture — 7 Integrated Systems

| System | Domain | Core Stack & Verified Guarantees |
| :--- | :--- | :--- |
| **[autonomous-3way-procurement-auditor](https://github.com/korasonar/autonomous-3way-procurement-auditor)** | Enterprise Document AI & AP Audit | Reconciles Purchase Orders, Goods Receipt Notes, and Invoices using 1-to-1 token-normalized entity resolution, self-healing JSON extraction, and 4 deterministic financial gates (`unittest` guarded). |
| **[autonomous-macro-ai-agent](https://github.com/korasonar/autonomous-macro-ai-agent)** | Agentic Orchestration | Multi-source orchestrator synthesizing Fed liquidity metrics, LLM schema telemetry, and RAG faithfulness audits with strict numeric verification. |
| **[llm-structured-eval-pipeline](https://github.com/korasonar/llm-structured-eval-pipeline)** | Deterministic AI Ops | Live structured extraction of financial news enforcing strict JSON schema validation (100% schema pass rate across evaluated CI batches). |
| **[rag-financial-docs-auditor](https://github.com/korasonar/rag-financial-docs-auditor)** | Grounded RAG & Compliance | Lexical RAG engine enforcing closed `[DOC-ID]` citations and verified abstention (0 ungrounded claims detected across out-of-context evaluation suites). |
| **[macro-liquidity-etl-warehouse](https://github.com/korasonar/macro-liquidity-etl-warehouse)** | Data Engineering ETL | Automated ingestion of Federal Reserve macro indicators (`DFF`, `DXY`, `WALCL`) modeled into SQL Medallion layers. |
| **[crypto-dca-live-ledger](https://github.com/korasonar/crypto-dca-live-ledger)** | Treasury & DCA Execution | Audited weekly Bitcoin accumulation ledger (`ARS -> USDT -> BTC`) tracking execution slippage and weighted cost basis in BigQuery SQL (`unittest` guarded). |
| **[btc-cycles-macro-analysis](https://github.com/korasonar/btc-cycles-macro-analysis)** | Quantitative Research | Historical backtesting of pre-Halving accumulation windows, drawdown regimes, and global liquidity correlations. |

---

## Engineering Principles

1. **Zero-Dependency Core:** Critical pipelines are built on Python's standard library for deterministic execution, line-by-line auditability, and minimal CI/CD latency.
2. **Deterministic Guardrails over Probabilistic Outputs:** LLM outputs are treated as untrusted inputs until validated by schema assertions, closed citation checks, and arithmetic gates.
3. **Automated Regression & Observability:** Core financial engines are protected by `unittest` CI gates, with live execution health monitored on `korasonar.github.io`.
