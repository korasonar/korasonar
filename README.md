# David Alejandro Bustamante (`korasonar`)

**Data Analyst & AI Operations Engineer** · Necochea / Quequén, Buenos Aires, Argentina

Diseño y despliego sistemas autónomos de **Document AI**, **evaluación determinista de LLMs**, **auditoría RAG con citas verificadas** y **pipelines cuantitativos ETL/SQL** corriendo en producción sobre **Python 3.11+ (stdlib)**, **BigQuery SQL**, **Gemini 2.5 Flash API** y **GitHub Actions**.

- **Live Telemetry & DCA Terminal:** [korasonar.github.io](https://korasonar.github.io) *(LOG POSE — Live BTC Spot + Autonomous Macro Briefing)*
- **Interactive Macro Backtest (Tableau Public):** [BTC Macro Cycles & Drawdown Backtest (2014–2026)](https://public.tableau.com/views/BTCMacroCyclesDrawdownBacktest2014-2026/Dashboard1)
- **LinkedIn:** [linkedin.com/in/davidbustamante-ar](https://www.linkedin.com/in/davidbustamante-ar/) · **Contact:** `davidbustamante39@gmail.com`

---

## Production Architecture — 7 Autonomous Systems

| System | Domain | Core Stack & Deterministic Guarantees |
| :--- | :--- | :--- |
| **[autonomous-3way-procurement-auditor](https://github.com/korasonar/autonomous-3way-procurement-auditor)** | Enterprise Document AI & AP Audit | Conciliación tripartita (PO + Remito + Factura) con resolución semántica 1-a-1, bucle *self-healing* en Gemini 2.5 Flash y 4 compuertas financieras auditables. |
| **[autonomous-macro-ai-agent](https://github.com/korasonar/autonomous-macro-ai-agent)** | Agentic Orchestration | Orquestador multi-fuente que sintetiza liquidez de la Fed, telemetría LLM y auditoría RAG con verificación numérica estricta. |
| **[llm-structured-eval-pipeline](https://github.com/korasonar/llm-structured-eval-pipeline)** | Deterministic AI Ops | Extracción estructurada en vivo de noticias financieras con validación de esquema JSON y tasa de aprobación del 100%. |
| **[rag-financial-docs-auditor](https://github.com/korasonar/rag-financial-docs-auditor)** | Grounded RAG & Compliance | Motor RAG léxico con citas cerradas `[DOC-ID]` y abstención verificada (`0.00%` alucinaciones) ante consultas fuera de contexto. |
| **[macro-liquidity-etl-warehouse](https://github.com/korasonar/macro-liquidity-etl-warehouse)** | Data Engineering ETL | Ingesta automatizada de indicadores macroeconómicos de la Reserva Federal (`DFF`, `DXY`, `WALCL`) hacia modelos SQL Medallion. |
| **[crypto-dca-live-ledger](https://github.com/korasonar/crypto-dca-live-ledger)** | Treasury & DCA Execution | Libro mayor auditado de acumulación semanal de Bitcoin (`ARS -> USDT -> BTC`) hacia el Halving 2028 con métricas de deslizamiento en BigQuery. |
| **[btc-cycles-macro-analysis](https://github.com/korasonar/btc-cycles-macro-analysis)** | Quantitative Research | Backtesting cuantitativo de ventanas pre-Halving, drawdowns históricos y correlaciones de liquidez global. |

---

## Engineering Principles

1. **Zero-Dependency Core:** Pipelines críticos escritos sobre la librería estándar de Python para máxima portabilidad, auditoría línea por línea y latencia mínima en CI/CD.
2. **Deterministic Guardrails over Probabilistic Outputs:** Todo output generado por LLMs pasa por validadores de esquema, citas cerradas o compuertas aritméticas antes de impactar reportes o tablas SQL.
3. **Continuous Autonomous Execution:** Cada repositorio opera con workflows programados en GitHub Actions que publican artefactos verificables (`CSV`, `JSON`, `Markdown`) sin intervención manual.