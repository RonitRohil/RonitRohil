# Ronit Jain — Backend Engineer

I build backend systems for fintech — APIs, document pipelines, GST compliance automation. Currently at AKSSAI ProjExel working on **FINAC**, a GST compliance and accounting SaaS.

Lately I'm pushing into AI engineering — RAG, agents, evals — applied to the same fintech problems I already ship for.

---

### What I've shipped

- **OCR invoice automation** — cut manual invoice creation by 80%, batch processes 1,000 invoices per upload
- **Bank statement parser** — multi-format (PDF/CSV/Excel), 1,000+ transactions per file, per-transaction confidence scoring, UPI/IMPS/NEFT detection
- **GST lifecycle modules** — GSTR-1 filing, E-Way Bill, E-Invoice, GSTR-2A/2B reconciliation on a live fintech product
- **PostgreSQL query optimization** — brought reporting queries from 2–5s down to ~0.5s using recursive stored procedures
- **Redis exhaustion fix** — tracked down a silent production failure killing backend queues, fixed and deployed solo

---

### Building now

Open work I'm shipping over the next few weeks — applying AI to fintech workflows I already understand.

- **Artha — Finance AI RAG** — retrieval-augmented Q&A over financial statements and filings. Document chunking, embeddings, citation-grounded answers.
- **Bank Statement Analyzer — ML layer** — classification on top of the parser: merchant categorization, recurring-charge detection, anomaly flags.
- **Agents + evals workbench** — LangGraph agents for multi-step finance tasks, with eval harnesses to actually measure regressions instead of vibes.

Follow the repos below if you want to watch this land.

---

### Stack

```
Languages   →  JavaScript (Node.js)  ·  Python  ·  TypeScript  ·  SQL
Backend     →  Express.js  ·  Flask  ·  FastAPI  ·  REST APIs  ·  WebSockets  ·  Microservices
Databases   →  PostgreSQL  ·  Redis  ·  MongoDB  ·  MySQL
AI / Agents →  RAG  ·  LangGraph  ·  embeddings  ·  evals  ·  MCP
Cloud       →  Microsoft Azure (AZ-900)  ·  AWS (CLF-C02)
Tools       →  Docker  ·  Prisma  ·  Git  ·  PM2  ·  Apache
```

---

### Pinned projects

| Repo | What it is |
|------|------------|
| [finance-assistant (Artha)](https://github.com/RonitRohil/finance-assistant) | RAG + tool-calling agent for Indian stock markets — FastAPI · LangChain · ChromaDB · Claude/Ollama · Next.js · Postgres. SSE streaming, evals, encrypted broker sync, JWT/CSRF auth, CI. |
| [Bank-Statement-Analyzer](https://github.com/RonitRohil/Bank-Statement-Analyzer) | Multi-format bank statement parser with Flask API + React/TypeScript frontend. Extracts transactions, metadata, confidence scores. |
| [fastapi-boilerplate](https://github.com/RonitRohil/fastapi-boilerplate) | Production-ready FastAPI starter — async Python API scaffold with Docker. |
| [nodejs-api-boilerplate](https://github.com/RonitRohil/nodejs-api-boilerplate) | Production-ready Node.js API starter — Express + Prisma + Docker + TypeScript. |

---

### Certifications

Microsoft Azure Fundamentals (AZ-900) &nbsp;·&nbsp; AWS Cloud Practitioner (CLF-C02)

---

### Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ronitjain0402-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/ronitjain0402/)
[![Portfolio](https://img.shields.io/badge/Portfolio-ronitrohil.github.io-black?style=flat&logo=github)](https://ronitrohil.github.io/Portfolio/)
[![Email](https://img.shields.io/badge/Email-ronitrohil@gmail.com-EA4335?style=flat&logo=gmail)](mailto:ronitrohil@gmail.com)

---

*Open to backend, AI engineering, and Forward Deployed roles at product companies and fintech startups across India. Remote-friendly.*
