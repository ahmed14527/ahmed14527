<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Ahmed Shawky — Backend & AI Engineer" src="./assets/hero-dark.svg" width="100%">
</picture>

<br />

<p>
  <a href="https://linkedin.com/in/ahmed-bin-shawky"><img src="https://img.shields.io/badge/LinkedIn-ahmed--bin--shawky-0A66C2?style=flat-square&labelColor=1F2937" alt="LinkedIn: ahmed-bin-shawky" /></a>
  <a href="mailto:ahmed890magdy@gmail.com"><img src="https://img.shields.io/badge/Email-ahmed890magdy%40gmail.com-2563EB?style=flat-square&labelColor=1F2937" alt="Email: ahmed890magdy@gmail.com" /></a>
  <a href="https://github.com/ahmed14527"><img src="https://img.shields.io/badge/GitHub-ahmed14527-374151?style=flat-square&labelColor=1F2937" alt="GitHub: ahmed14527" /></a>
</p>

</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Engineering Overview

I engineer backend platforms and production AI applications where **correctness, concurrency safety, and operational predictability** matter. My core focus is Python backend engineering with **Django, Django REST Framework, and FastAPI**, backed by **PostgreSQL, Redis, and Celery** for transactional integrity, real-time messaging, and asynchronous workloads.

On the AI side, I focus strictly on **production AI engineering**—designing retrieval-augmented generation (RAG) pipelines, semantic search, structured extraction workflows, confidence-gated human escalation, and agentic tool-calling integrations that behave safely when models are slow, uncertain, or off-topic. Across both domains, I build systems with clean service boundaries, explicit failure modes, automated verification, and containerized deployments.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
    <img alt="Production Backend and AI System Architecture" src="./assets/architecture-dark.svg" width="100%">
  </picture>
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Engineering Capabilities

| Domain | Core Technologies & Capabilities |
| :--- | :--- |
| **Backend Engineering & API Architecture** | Python 3.11+, Django, Django REST Framework (DRF), FastAPI, RESTful API Design, OpenAPI (`drf-spectacular`), Async I/O, WebSockets (Django Channels / Daphne), Server-Sent Events (SSE), JWT Auth & RBAC |
| **AI Engineering & LLM Applications** | Production LLM Integrations (OpenAI-compatible APIs, Groq, Ollama), RAG Pipelines, Embeddings & Semantic Search, Vector Databases (`ChromaDB`, `pgvector`), Grounded Prompting & Citation Tracking, Structured Outputs, AI Agents & Tool Calling, Confidence-Based Human Escalation, OCR + NLP Pipelines (Tesseract, OpenCV, spaCy) |
| **Databases, Distributed Systems & Data Infrastructure** | PostgreSQL (Indexing, GIN Full-Text Search, JSONB, Row-Level Locking), MySQL 8.0 (InnoDB, Generated Columns, Triggers), Redis (Caching, Message Broker, Channel Layer), Celery Workers, ACID Transactions, Lock Ordering, Idempotency Keys, Multi-Tenant Data Isolation |
| **Testing, Reliability & Engineering Quality** | `pytest`, `unittest`, Mocked LLM/Embedding Integration Testing, Multi-Process Concurrency Testing, Randomized Oracle Verification, Mutation Testing, Service & Repository Layer Architecture, Rate Limiting & Throttling |
| **DevOps, Deployment & Infrastructure** | Docker, Docker Compose (Multi-Stage & Non-Root Builds), Nginx Reverse Proxy, Gunicorn, Daphne, Uvicorn, GitHub Actions (CI/CD), Linux, Health & Readiness Probes, Structured Logging, AWS |

<img src="./assets/divider.svg" width="100%" alt="" />

## Selected Engineering Projects

### 1. [RAG-MINI](https://github.com/ahmed14527/RAG-MINI) — Citation-Backed Document Q&A & Multi-Transport RAG Platform
**Problem:** Document Q&A systems frequently hallucinate beyond source material, leak passages across users, or break down on corrupted and duplicate uploads.  
**What I Engineered:** A full-stack, containerized RAG platform (Django 5, DRF, Channels/Daphne, Next.js 16, TypeScript) allowing users to ingest PDF, Markdown, and text files and receive strictly grounded answers with inline `[n]` passage citations.  
**Key Architectural Decisions:**
- Enforced strict **owner-scoped vector retrieval** (`owner_id` metadata filtering in ChromaDB) and **SHA-256 upload deduplication** (`409 Conflict`) to prevent cross-tenant leakage and redundant indexing.
- Built page- and heading-aware deterministic chunking (`doc{id}-chunk{n}`), cosine similarity thresholding (`RAG_MIN_SCORE`), duplicate passage removal, and a **zero-LLM-call fallback** when no passages meet the grounding threshold.
- Exposed unified **JSON, Server-Sent Events (SSE), and authenticated WebSocket** chat transports returning cited flags, source snippets, and retrieval/generation latency telemetry; decoupled model providers via `OPENAI_BASE_URL` (supporting OpenAI and local Ollama).
- Verified with **41 mocked backend tests** (parsing, chunking, owner isolation, no-context guards, JSON/SSE/WebSocket flows) plus frontend tests, lint, and typecheck.

**Stack:** `Python` · `Django 5` · `DRF` · `Django Channels` · `ChromaDB` · `OpenAI-compatible LLMs` · `Next.js` · `TypeScript` · `Docker Compose`

---

### 2. [Wallet Engine](https://github.com/ahmed14527/wallet-engine) — Concurrency-Safe Multi-Currency Ledger & Holds Engine
**Problem:** Financial ledger engines face subtle race conditions, deadlocks, rounding drift on partial captures, daily-limit bypasses on partial releases, and idempotency collisions under concurrent retries.  
**What I Engineered:** A zero-dependency Python 3.11 multi-currency wallet engine supporting atomic transfers, authorization holds with partial capture/release, lazy and sweep expiration, timezone/DST-aware daily limits, optimistic versioning, and expiring idempotency keys.  
**Key Architectural Decisions:**
- Implemented **immutable published state** (`MappingProxyType` and frozen records) paired with a **prepare-then-commit draft pattern** so failed operations—including lazy expirations—mutate zero state.
- Eliminated deadlocks via a strict **global lock hierarchy** (`idempotency-key lock → sorted account locks → innermost publish lock`), enabling parallel execution on disjoint accounts without a global lock.
- Engineered **cumulative hold settlement**, **conserved partial-release daily-limit valuation**, and **exact canonical `Decimal` fingerprinting** (via `as_tuple()`) to close precision-truncation replay bugs and rounding overflows.
- Validated with **125 unit/regression/concurrency/DST tests** (`-W error`), an independent **6,000-operation randomized `ShadowWallet` oracle** (`Fraction` + integer minor units), and **8/8 mutation tests killed**.

**Stack:** `Python 3.11` · `Concurrency & Lock Ordering` · `Exact Decimal Arithmetic` · `Idempotency` · `Mutation Testing` · `Property/Oracle Testing`

---

### 3. [AI Invoice Reader](https://github.com/ahmed14527/Ai-invoice-reader) — Asynchronous Bilingual (EN/AR) Invoice Extraction API
**Problem:** Extracting structured vendor, tax, total, and line-item data from noisy English and Arabic invoice scans is CPU-intensive and unsuitable for synchronous HTTP request lifecycles.  
**What I Engineered:** A containerized Django 4.2 + DRF extraction service backed by PostgreSQL 15, Redis 7, Celery 5 workers, Gunicorn, Nginx, and Flower with clean repository/service layer separation and OpenAPI (`drf-spectacular`) documentation.  
**Key Architectural Decisions:**
- Decoupled HTTP ingestion (`202 Accepted`) from heavy processing by dispatching **OpenCV preprocessing** (grayscale, denoise, adaptive thresholding, deskew), **Tesseract OCR (`eng+ara`)**, and **Regex + spaCy NER parsing** to asynchronous Celery workers.
- Modeled an explicit invoice lifecycle (`PENDING → PROCESSING → COMPLETED | FAILED`) with a `/reprocess/` recovery endpoint, per-field and overall **confidence scoring**, and `/api/v1/health/` checks probing PostgreSQL and Redis.
- Covered OCR, parser, repository, and API view layers with an automated `pytest` suite.

**Stack:** `Python` · `Django` · `DRF` · `Celery` · `Redis` · `PostgreSQL` · `OpenCV` · `Tesseract OCR` · `spaCy` · `Nginx` · `Docker` · `pytest`

---

### 4. [Real-Time Smart Support Chat System](https://github.com/ahmed14527/Real-Time-Smart-Support-Chat-System-) — Real-Time AI Support & Human-Escalation Backend
**Problem:** Automated support bots often trap customers in unhelpful loops when queries exceed model confidence, while real-time chat backends must scale horizontally across workers.  
**What I Engineered:** A stateless ASGI support backend using Django 5.2, DRF, Django Channels 4 (Daphne), Redis channel layers, PostgreSQL, SimpleJWT, and Groq (`llama-3.3-70b-versatile`) with a documented WebSocket event protocol.  
**Key Architectural Decisions:**
- Built custom **WebSocket JWT authentication middleware** (rejecting unauthorized connections with close code `4001`) and stateless consumers backed by **Redis pub/sub channel groups** for horizontal multi-worker scaling.
- Implemented **confidence-gated AI routing** (`AI_CONFIDENCE_THRESHOLD`): high-confidence queries receive immediate AI replies, low-confidence queries transition conversations to `pending` and notify the human agents group, and agent-assigned chats automatically bypass AI replies.

**Stack:** `Python` · `Django 5` · `DRF` · `Django Channels` · `Daphne` · `WebSockets` · `Redis` · `PostgreSQL` · `Groq LLM` · `JWT`

---

### 5. [Tawtheeq](https://github.com/ahmed14527/Tawtheeq) — NICU Clinical Milk Safety & Dual-Nurse Verification Platform
**Problem:** Neonatal Intensive Care Units require auditable, role-isolated workflows and dual verification to prevent infant feeding mismatches and unauthorized access to clinical records.  
**What I Engineered:** A full-stack clinical safety platform (Django 5, DRF, SimpleJWT with refresh rotation/blacklist, PostgreSQL 16, React 19, TypeScript, Nginx) supporting bilingual (EN/AR) newborn/mother registries, biometric enrollment, scannable QR bottle labeling, EBM volume accounting, and clinical audit logging.  
**Key Architectural Decisions:**
- Enforced a **Two-Nurse Milk Verification Protocol** at both view and service layers requiring independent dual-nurse separation (`nurse_two != nurse_one`), Admin-approved nurse status, automatic bottle-to-infant QR mismatch detection, and safety-stop escalation.
- Implemented strict **RBAC** (`Admin`, `Nurse`, and read-only `Parent` isolation scoped to linked infants), scoped DRF throttling, `/health/` and `/ready/` probes, non-root Docker production stacks, and **GitHub Actions CI**.

**Stack:** `Python` · `Django 5` · `DRF` · `PostgreSQL 16` · `SimpleJWT` · `drf-spectacular` · `React 19` · `TypeScript` · `Nginx` · `Docker` · `GitHub Actions`

---

### Additional Engineering Systems

| Repository | Domain & Engineering Highlights | Stack |
| :--- | :--- | :--- |
| **[Laravel Financial Posting Engine](https://github.com/ahmed14527/laravel-financial-posting-engine)** | Operational sub-ledger and credit-note reversal engine featuring float-free minor-unit arithmetic (`ROUND_HALF_UP`), MySQL 8.0 virtual generated-column unique indexes, `SELECT ... FOR UPDATE` row locking, SHA-256 `Idempotency-Key` replay protection, DB immutability triggers, and multi-process concurrency tests. | `Laravel 13` · `PHP` · `MySQL 8.0` · `Docker` |
| **[Django Org Manager](https://github.com/ahmed14527/django-org-manager)** | Multi-tenant SaaS organization backend with tenant-scoped RBAC, PostgreSQL GIN full-text search, structured audit trails, an AI audit-log query endpoint, and `pytest` coverage. | `Django` · `DRF` · `PostgreSQL` · `JWT` · `Docker` · `pytest` |
| **[Real-Estate Ingestion Service](https://github.com/ahmed14527/-real-estate-platform)** | Bilingual (AR/EN) free-text listing ingestion API using LLM structured extraction, natural-language query parsing, phone normalization, and `select_for_update()` transactional deduplication with ±1 m² range tolerance. | `Django` · `DRF` · `PostgreSQL` · `Groq LLM` · `Docker` |

<img src="./assets/divider.svg" width="100%" alt="" />

## Engineering Philosophy

- **Reliability Over Complexity:** Choose simple, deterministic architectures and clear service boundaries before introducing distributed complexity.
- **Explicit Transaction & Concurrency Boundaries:** Protect domain invariants with atomic transactions, row-level locking, deterministic lock ordering, and retry-safe idempotency keys.
- **Failure-Aware Production AI:** Treat model outputs and retrieved context as untrusted data—enforce grounding thresholds, structured validation, no-context fallbacks, and explicit human escalation paths.
- **Verification as Architecture:** Isolate business logic from HTTP transport so invariants can be verified continuously via unit, integration, concurrency, oracle, and mutation testing.
- **Security & Observability by Default:** Design endpoints with least-privilege RBAC, strict tenant isolation, scoped rate limiting, health/readiness probes, and structured logging from the first commit.

<img src="./assets/divider.svg" width="100%" alt="" />

## GitHub Activity

<div align="center">
  <a href="https://github.com/ahmed14527">
    <img src="https://ghchart.rshah.org/2ea44f/ahmed14527" alt="Ahmed Shawky's GitHub Contribution Graph" width="100%" />
  </a>
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## Contact & Opportunities

I am open to **Backend Engineer**, **Python Backend Engineer**, and **AI Systems Engineer** opportunities with high-bar engineering teams.

- **LinkedIn:** [linkedin.com/in/ahmed-bin-shawky](https://linkedin.com/in/ahmed-bin-shawky)
- **Email:** [ahmed890magdy@gmail.com](mailto:ahmed890magdy@gmail.com)
- **GitHub:** [github.com/ahmed14527](https://github.com/ahmed14527)

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
    <img alt="Ahmed Shawky — Engineered for Reliability, Built for Production" src="./assets/footer-dark.svg" width="100%">
  </picture>
</div>
