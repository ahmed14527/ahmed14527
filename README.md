<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Ahmed Shawky — AI Backend Engineer" src="./assets/hero-dark.svg" width="100%">
</picture>

<br />

<p>
  <a href="https://linkedin.com/in/ahmed-bin-shawky"><img src="https://img.shields.io/badge/LinkedIn-ahmed--bin--shawky-0A66C2?style=flat-square&labelColor=1F2937" alt="LinkedIn: ahmed-bin-shawky" /></a>
  <a href="mailto:ahmed890magdy@gmail.com"><img src="https://img.shields.io/badge/Email-ahmed890magdy%40gmail.com-2563EB?style=flat-square&labelColor=1F2937" alt="Email: ahmed890magdy@gmail.com" /></a>
  <a href="https://github.com/ahmed14527"><img src="https://img.shields.io/badge/GitHub-ahmed14527-374151?style=flat-square&labelColor=1F2937" alt="GitHub: ahmed14527" /></a>
  <a href="https://careeroo.tech/"><img src="https://img.shields.io/badge/Careeroo-Live_Platform-0F766E?style=flat-square&labelColor=1F2937" alt="Careeroo Live Platform" /></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg">
  <img alt="Production Engineering Impact Highlights" src="./assets/metrics-dark.svg" width="100%">
</picture>

</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Engineering Overview

**AI Backend Engineer** with **3+ years of experience** building production Python services and LLM-powered products. I specialize in **FastAPI, Django, PostgreSQL data modeling, distributed background processing, and production RAG / multi-agent systems** with multi-provider LLM orchestration.

In production, I founded **[Careeroo](https://careeroo.tech/)**—a bilingual Arabic/English AI career platform serving **5,000+ users**—and engineered a Saudi real estate ERP/CRM from scratch for **[Aouj Estates](https://www.aoujestates.com/)**, consolidating **7+ disconnected tools** into one platform with **four financial ledgers** and **ZATCA Phase 2 e-invoicing** in four months.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
    <img alt="Production AI and Backend System Architecture" src="./assets/architecture-dark.svg" width="100%">
  </picture>
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Work Experience

### Backend & AI Engineer (Founder) · [Careeroo](https://careeroo.tech/)
*Jan 2026 – Present · Cairo, Egypt*

- Founded and built an Arabic/English AI career platform as sole engineer—owning the React frontend, Django/DRF backend, and full LLM layer—launched in August 2026 and scaled to **5,000+ users in 4.5 months**.
- Designed the backend as **10 containerized services** (Django, DRF, PostgreSQL, Redis, Celery), isolating **15,000+ daily background tasks** across three dedicated worker pools.
- Architected the RAG layer behind CV rewriting using embeddings and vector search to ground every rewrite in candidate evidence, with **multi-provider LLM routing (Groq & Gemini)**, streaming, and automatic failover at **50+ concurrent requests**.
- Cut **LLM running costs by 30%** and **CV processing latency by 25%** through token optimization, query tuning, and production monitoring.
- Built a job aggregation pipeline ingesting **21 job boards and ATS platforms** on **8 reusable adapters** with normalization, deduplication, and freshness tracking.
- Maintained **8,300+ automated tests** behind a **16-job GitHub Actions CI/CD pipeline** covering parallel testing, security scanning, Docker builds, and deployment validation.

---

### AI Automation Specialist & Full-Stack Engineer · [Aouj Estates](https://www.aoujestates.com/)
*Jul 2026 – Nov 2026 · Remote (Tabuk, Saudi Arabia)*

- Built an Arabic-first real estate ERP/CRM from zero in four months, replacing **7+ disconnected business tools** with **57 API modules, 53 database models, 26 background workers, and 58 frontend screens**.
- Engineered the **four-ledger financial core** using PostgreSQL transactions, **advisory locking**, and idempotency controls so duplicate payments, payouts, and invoices cannot be created.
- Delivered **Saudi ZATCA Phase 2 e-invoicing**: EGS onboarding, cryptographically signed tax invoices, and VAT workflows.
- Deployed a 24/7 **Arabic WhatsApp assistant** on **Claude and GPT-4o** qualifying leads, matching properties, and coordinating viewings across four automated operational workflows.
- Integrated multi-tenant RBAC, approval workflows, immutable audit trails, and bi-directional sync of **1,000+ files** with SharePoint and Excel via **Microsoft Graph API**.
- Validated financial and business invariants with **4,000+ automated tests across 247 suites**, while concurrently operating Careeroo and executing freelance contracts.

---

### AI & Backend Engineer (Freelance) · Independent
*Jan 2024 – Present · Cairo, Egypt*

- Delivered **5+ client projects end to end**—from system architecture through deployment and maintenance—in Python, Django, FastAPI, and PostgreSQL, including secure RBAC REST APIs and asynchronous workflows.
- Built **OCR and LLM invoice-processing pipelines** extracting structured accounting data from unstructured documents, reducing manual data entry by **up to 90%**.
- Shipped lightweight RAG retrieval services and real-time AI customer support backends with WebSocket streaming and automated human escalation.

<img src="./assets/divider.svg" width="100%" alt="" />

## Selected Engineering Projects

### 1. [Telecom Billing & Log Investigation AI Agent Platform](https://telecom-billing-ai-agent.vercel.app) — Multi-Agent Dispute Resolution System
**Problem:** Telecom billing disputes require cross-checking thousands of transaction logs while preserving strict financial safety, PCI compliance, and human oversight on high-risk actions.  
**What I Engineered:** A live multi-agent billing investigation platform achieving an **85% dispute resolution success rate** while enforcing transaction safety at every API boundary.  
**Key Architectural Decisions:**
- Orchestrated a supervisor-based **LangGraph** workflow of **7 subgraphs** with **PostgreSQL checkpointing** and **row-level locking** for human-in-the-loop (HITL) billing investigations.
- Cut **LLM prompt payloads by 85%** and reduced response latency from **15–26 seconds down to 1–2 seconds** via retrieval quality measurement and database index optimization.
- Secured **10,000+ transaction logs** with prompt injection defense, PCI data redaction, and tamper-proof audit trails; built an idempotent streaming Excel/CSV pipeline with SHA-256 fingerprinting and **sub-5ms record lookups**, validated by **90 automated integration and safety tests**.

**Stack:** `Python` · `FastAPI` · `LangGraph` · `OpenAI` · `Groq` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `React` · `TypeScript` · `Docker` · `pytest`

---

### 2. [AI Invoice Reader](https://github.com/ahmed14527/Ai-invoice-reader) — Automated Bilingual (EN/AR) Invoice Extraction Pipeline
**Problem:** Extracting structured accounting records and line items from noisy English and Arabic invoices manually is slow, error-prone, and unsuitable for synchronous HTTP request lifecycles.  
**What I Engineered:** An automated document pipeline converting **500+ invoices/month** into structured records, backed by Django/DRF, PostgreSQL 15, Redis 7, Celery 5, Gunicorn, Nginx, and OpenAPI (`drf-spectacular`).  
**Key Architectural Decisions:**
- Combined **OpenCV preprocessing**, **Tesseract OCR (`eng+ara`)**, **spaCy NER**, and **LLM tool/function calling** with conditional graph routing, model fallbacks, and durable checkpointing.
- Modeled an explicit async job lifecycle (`PENDING → PROCESSING → COMPLETED | FAILED`) with `/reprocess/` recovery, per-field confidence scoring, health checks, and automated `pytest` coverage.

**Stack:** `Python` · `Django` · `DRF` · `Celery` · `Redis` · `PostgreSQL` · `OCR (OpenCV / Tesseract)` · `spaCy` · `LLM APIs` · `Nginx` · `Docker` · `pytest`

---

### 3. [RAG-MINI](https://github.com/ahmed14527/RAG-MINI) — Citation-Backed Document Q&A & Multi-Transport RAG Platform
**Problem:** Document Q&A systems frequently hallucinate beyond source material, leak passages across users, or break down on corrupted and duplicate uploads.  
**What I Engineered:** A full-stack, containerized RAG platform (Django 5, DRF, Channels/Daphne, Next.js 16, TypeScript) delivering strictly grounded answers with inline `[n]` passage citations.  
**Key Architectural Decisions:**
- Enforced **owner-scoped vector retrieval** (`owner_id` filtering in ChromaDB) and **SHA-256 upload deduplication** (`409 Conflict`) alongside page/heading-aware deterministic chunking (`doc{id}-chunk{n}`).
- Implemented cosine similarity thresholding (`RAG_MIN_SCORE`), duplicate passage removal, and a **zero-LLM-call fallback** when no grounded passages qualify; exposed unified **JSON, SSE, and authenticated WebSocket** chat transports validated by **41 mocked backend tests** plus frontend tests, lint, and typecheck.

**Stack:** `Python` · `Django 5` · `DRF` · `Django Channels` · `ChromaDB` · `OpenAI-compatible LLMs` · `Next.js` · `TypeScript` · `Docker Compose`

---

### 4. [Wallet Engine](https://github.com/ahmed14527/wallet-engine) — Concurrency-Safe Multi-Currency Ledger & Holds Engine
**Problem:** Financial ledger engines face race conditions, deadlocks, partial-capture rounding drift, daily-limit bypasses on partial releases, and idempotency collisions under concurrent retries.  
**What I Engineered:** A zero-dependency Python 3.11 multi-currency wallet engine supporting atomic transfers, authorization holds with partial capture/release, lazy/sweep expiration, DST-aware daily limits, optimistic versioning, and expiring idempotency keys.  
**Key Architectural Decisions:**
- Built **immutable published state** (`MappingProxyType`, frozen records) with a **prepare-then-commit draft pattern** and a strict **global lock hierarchy** (`idempotency-key → sorted accounts → publish`) eliminating deadlocks without a global lock.
- Verified with **125 unit/regression/concurrency/DST tests** (`-W error`), an independent **6,000-operation randomized `ShadowWallet` oracle** (`Fraction` + integer minor units), and **8/8 mutation tests killed**.

**Stack:** `Python 3.11` · `Concurrency & Lock Ordering` · `Exact Decimal Arithmetic` · `Idempotency` · `Mutation Testing` · `Oracle Testing`

---

### 5. [Real-Time Smart Support Chat System](https://github.com/ahmed14527/Real-Time-Smart-Support-Chat-System-) — WebSocket AI Support & Escalation Backend
**Problem:** Automated support bots trap users in unhelpful loops on low-confidence queries, while real-time chat servers must scale horizontally across ASGI workers.  
**What I Engineered:** A stateless Django 5.2 + Channels 4 (Daphne) + Redis + PostgreSQL backend integrating Groq (`llama-3.3-70b-versatile`) with custom **WebSocket JWT authentication middleware** (`4001` close on invalid tokens) and **confidence-gated human escalation** (`AI_CONFIDENCE_THRESHOLD`).

**Stack:** `Python` · `Django 5` · `DRF` · `Django Channels` · `Daphne` · `WebSockets` · `Redis` · `PostgreSQL` · `Groq LLM` · `JWT`

---

### 6. [Tawtheeq](https://github.com/ahmed14527/Tawtheeq) — NICU Clinical Milk Safety & Dual-Nurse Verification Platform
**Problem:** Neonatal Intensive Care Units require auditable, role-isolated workflows and dual verification to prevent infant feeding mismatches.  
**What I Engineered:** A full-stack bilingual (EN/AR) clinical safety platform (Django 5, DRF, PostgreSQL 16, SimpleJWT rotation/blacklist, React 19, TypeScript, Nginx, GitHub Actions CI) enforcing a **Two-Nurse Milk Verification Protocol** (`nurse_two != nurse_one`), QR mismatch safety stops, strict RBAC (`Admin` / `Nurse` / read-only `Parent`), and `/health/` + `/ready/` probes.

**Stack:** `Python` · `Django 5` · `DRF` · `PostgreSQL 16` · `SimpleJWT` · `drf-spectacular` · `React 19` · `TypeScript` · `Nginx` · `Docker` · `GitHub Actions`

---

### Additional Engineering Systems

| Repository | Domain & Engineering Highlights | Stack |
| :--- | :--- | :--- |
| **[Laravel Financial Posting Engine](https://github.com/ahmed14527/laravel-financial-posting-engine)** | Operational sub-ledger and credit-note reversal engine with float-free minor-unit math (`ROUND_HALF_UP`), MySQL 8.0 generated-column unique indexes, `SELECT ... FOR UPDATE`, SHA-256 `Idempotency-Key`, immutability triggers, and multi-process concurrency tests. | `Laravel 13` · `PHP` · `MySQL 8.0` · `Docker` |
| **[Django Org Manager](https://github.com/ahmed14527/django-org-manager)** | Multi-tenant SaaS organization backend with tenant-scoped RBAC, PostgreSQL GIN full-text search, audit logs, an AI audit-query endpoint, and `pytest` coverage. | `Django` · `DRF` · `PostgreSQL` · `JWT` · `Docker` · `pytest` |
| **[Real-Estate Ingestion Service](https://github.com/ahmed14527/-real-estate-platform)** | Bilingual (AR/EN) messy listing ingestion API with LLM structured extraction, natural-language query parsing, phone normalization, and `select_for_update()` deduplication with ±1 m² range tolerance. | `Django` · `DRF` · `PostgreSQL` · `Groq LLM` · `Docker` |

<img src="./assets/divider.svg" width="100%" alt="" />

## Technical Skills

| Domain | Technologies & Engineering Capabilities |
| :--- | :--- |
| **Backend Development & API Engineering** | Python, FastAPI, Django, Django REST Framework, REST API Design, Async Programming, WebSockets, Server-Sent Events (SSE), RBAC, API Security, React, TypeScript |
| **AI & LLM Engineering** | LLM Integration (Claude, GPT-4o, Gemini, Groq), Multi-Provider Routing & Failover, RAG, Embeddings, Vector Databases (`ChromaDB`, `pgvector`), Tool & Function Calling, Structured Outputs, Prompt Engineering, Model Fallbacks, Streaming, LLM Observability |
| **AI Agent Engineering** | Multi-Agent Systems, LangGraph, Supervisor Architecture, Agentic Workflow Orchestration, Human-in-the-Loop (HITL), Conditional Graph Routing, Durable Agent Checkpointing, Controlled Tool Execution, Agent State & Memory Management |
| **Databases & Data Management** | PostgreSQL, Redis (Caching, Broker & Session Management), MySQL, MongoDB, SQLAlchemy, Alembic, ACID Transactions, Row-Level Locking, Advisory Locking, Query Optimization, Database Indexing |
| **Distributed Systems & Background Processing** | Celery, Message Queues, Dedicated Worker Pools, Transactional Outbox Pattern, Concurrency Control, Idempotent Workflows, Distributed Systems Design |
| **Enterprise Backend & Security** | Financial Transaction Safety, Multi-Ledger Accounting, API Idempotency, PCI Data Redaction, Prompt Injection Defense, Multi-Tenant Data Isolation, Immutable Audit Trails |
| **Performance & Quality Engineering** | LLM Latency & Token Optimization, Workflow Tracing, Retrieval Quality Measurement, `pytest`, `Vitest`, Unit/Integration/API/DB Testing, Concurrency & Mutation Testing, Production Evaluation Metrics |
| **Architecture, DevOps & Integrations** | System Design, Clean Architecture, Design Patterns, End-to-End Ownership, Docker, Linux, Git, GitHub Actions CI/CD, Production Monitoring & Debugging, AWS (EC2), Azure, Microsoft Graph API, WhatsApp Business Cloud API, ZATCA Phase 2 E-Invoicing, Payment & Billing Workflows |

<img src="./assets/divider.svg" width="100%" alt="" />

## Engineering Philosophy

- **Reliability Over Complexity:** Prefer deterministic architectures, explicit failure boundaries, and clean service separation over speculative complexity.
- **Financial & Concurrency Integrity:** Enforce state invariants at the database and API boundary via ACID transactions, row/advisory locking, deterministic lock ordering, and idempotency keys.
- **Failure-Aware Production AI:** Treat model outputs and retrieved context as untrusted data—enforce grounding thresholds, prompt injection defense, PCI redaction, provider failover, and human-in-the-loop escalation.
- **Verification as Infrastructure:** Back critical business and ledger paths with deep automated test suites, CI/CD security checks, and retrieval/latency evaluation metrics.

<img src="./assets/divider.svg" width="100%" alt="" />

## Education & Languages

- **B.Sc. in Computer Science** · Tanta University *(2020 – 2024)*
- **Languages:** Arabic *(Native)* · English *(Fluent)*

<img src="./assets/divider.svg" width="100%" alt="" />

## GitHub Activity

<div align="center">
  <a href="https://github.com/ahmed14527">
    <img src="https://ghchart.rshah.org/2ea44f/ahmed14527" alt="Ahmed Shawky's GitHub Contribution Graph" width="100%" />
  </a>
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Contact

Open to **AI Backend Engineer**, **Backend Engineer**, and **Python / LLM Systems Engineer** opportunities.

- **LinkedIn:** [linkedin.com/in/ahmed-bin-shawky](https://linkedin.com/in/ahmed-bin-shawky)
- **Email:** [ahmed890magdy@gmail.com](mailto:ahmed890magdy@gmail.com)
- **Phone:** `+20 102 983 9856`
- **GitHub:** [github.com/ahmed14527](https://github.com/ahmed14527)
- **Live Platforms:** [careeroo.tech](https://careeroo.tech/) · [aoujestates.com](https://www.aoujestates.com/) · [telecom-billing-ai-agent.vercel.app](https://telecom-billing-ai-agent.vercel.app)

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
    <img alt="Ahmed Shawky — Engineered for Reliability, Verified in Production" src="./assets/footer-dark.svg" width="100%">
  </picture>
</div>
