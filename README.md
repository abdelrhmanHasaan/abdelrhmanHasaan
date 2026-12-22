<p align="center"><img src="assets/header.svg" alt="Abdelrhman Hassan - I build systems where the model has to be right, or say it does not know. Python, FastAPI, Postgres, TypeScript, React, local models." width="100%"/></p>

AI engineer in Giza, Egypt. Arabic document and speech tooling, agent pipelines, and the tests that show where each one breaks. Python with FastAPI and Postgres, TypeScript and React, local models where a cloud call is not needed.

[abdelrhman14hassan@gmail.com](mailto:abdelrhman14hassan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/abdelrhman-ai/)

<img src="assets/divider.svg" alt="" width="100%"/>

## Selected work

**[Warraq](https://github.com/abdelrhmanHasaan/warraq)** — a local Arabic document server. Point it at a folder of Arabic PDFs, scans and phone photos, ask in Arabic, and every answer carries the page and line it came from, or it refuses. On its own 30-question evaluation it cited the right page first 22 times out of 26, refused 4 of 4 unanswerable questions, and invented nothing. Python, SQLite FTS5, Tesseract, no model.

**[Threshold](https://github.com/abdelrhmanHasaan/threshold)** — a multi-tenant foundation where Postgres row level security holds the tenant boundary, and an attack suite that tries to cross it through every route the product exposes: 51 attempts, 51 refused, nothing leaked, and four guards broken on purpose were each caught. Node, Postgres, one command to run.

**[Talaqi](https://github.com/abdelrhmanHasaan/talaqi)** — an offline-first sync engine for Arabic text. A sequence CRDT over atoms, a letter plus the marks that cannot be separated from it, so a merge never lands inside a letter. 0 diverged across all 720 delivery orders and 5,000 random histories on three replicas. Zero dependencies.

**[Nutq](https://github.com/abdelrhmanHasaan/nutq)** — a word-error-rate benchmark for Egyptian Arabic speech: 120 clips, 2,212 reference words, four open models on one CPU core. whisper-small reaches 26.7% WER at 4.2x real time, and every per-utterance row is committed. [All 120 clips, playable](https://abdelrhmanhasaan.github.io/nutq/).

**[Iysal](https://github.com/abdelrhmanHasaan/iysal)** — per-field OCR accuracy on Egyptian receipts: merchant, date, total, VAT, line items, reported field by field with the failures shown. Best exact match is 32.5% on merchant, and the parser's own ceiling on perfect text is 70-94% on four of five fields. [The results page](https://abdelrhmanhasaan.github.io/iysal/) says what the dataset is and is not.

**[Iqrar](https://github.com/abdelrhmanHasaan/iqrar)** — an Arabic message or a photo goes in, a typed record comes out, and nothing is written until a person approves it. The approval is a type, not a flag: an unapproved record cannot reach `commit`. 229 tests, `mypy --strict`.

**[SchemaForge.v2](https://github.com/abdelrhmanHasaan/SchemaForge.v2)** — a visual PostgreSQL designer. Draw the ERD, describe a change in plain English, review the AI's proposals as action cards, then deploy idempotent DDL in a single transaction. 53 backend tests and 10 Playwright browser tests, checked against a real PostgreSQL 16.2.

**[ResearchMultiAgentSystem](https://github.com/abdelrhmanHasaan/ResearchMultiAgentSystem)** — a five-agent research pipeline: plan, scrape, index, draft, then a critic that can reject the draft and force a rewrite, ending in a PDF with its sources. 65 tests with no network and no API key. A measured run took 13 s and cost $0, and the report says on its first page that the critic did not run.

<img src="assets/divider.svg" alt="" width="100%"/>

## Experience

**AI Engineer, freelance** — self-employed, Cairo (remote) · Feb 2024 – present
Production LLM, RAG and agentic systems for clients in healthcare, travel, education and SaaS, from requirements to release. Multi-agent workflows on LangGraph and LangChain, retrieval over ChromaDB, FAISS and Pinecone, local 4-bit models where cost or latency mattered, and FastAPI services on Postgres and Redis.

**LLM Engineer, Product MasterZ** — Egypt (remote, contract) · Apr 2023 – Dec 2023
Trained and adapted specialised LLMs for internal domains: curated the datasets, ran LoRA fine-tuning and prompt optimisation, evaluated the outputs, and integrated the models into the company backend over REST.

<img src="assets/divider.svg" alt="" width="100%"/>

## Also on this account

- **[wa-agent-sdk](https://github.com/abdelrhmanHasaan/wa-agent-sdk)** — WhatsApp agents on your own number, with a router that picks a model by complexity, budgets the spend and fails over.
- **[fortyguard-temperature-client](https://github.com/abdelrhmanHasaan/fortyguard-temperature-client)** — an evaluation of FortyGuard's Free plan: a Python client, a tested API harness, and a report of 38 dashboard defects and 8 MCP defects.
- **[ReplayLens](https://github.com/abdelrhmanHasaan/ReplayLens)** — records what an agent did, replays it against a changed prompt or model, and diffs the behaviour instead of the strings.
- **[DevMate](https://github.com/abdelrhmanHasaan/DevMate)** — a FastAPI and React coding agent built as ten teaching modules, each with working code and its own README.
- **[JobFidner](https://github.com/abdelrhmanHasaan/JobFidner)** — parses a CV, scores job listings against it, and drafts a tailored CV and cover letter.
- **[Medical-system](https://github.com/abdelrhmanHasaan/Medical-system)** — RAG medical question answering on LangChain, Pinecone and Flask.
- **[agentic-chatbot-template](https://github.com/abdelrhmanHasaan/agentic-chatbot-template)** — a written guide plus a working template for tool-calling chatbots with JWT auth, Postgres history and PDF parsing.
- **[ml-svm-knn-project](https://github.com/abdelrhmanHasaan/ml-svm-knn-project)** — an interactive notebook that trains SVM and KNN on the same data and draws the decision boundaries.
- **[Daftrhaa](https://abdelrhmanhasaan.github.io/daftar-site/)** — the one-page site for Daftrhaa, an expense ledger for building sites: a message becomes a line, and the owner approves it.

Open to AI engineering roles and freelance work: [abdelrhman14hassan@gmail.com](mailto:abdelrhman14hassan@gmail.com).
