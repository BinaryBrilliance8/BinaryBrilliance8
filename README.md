<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed — Systems, Distributed Backend, and Applied AI" src="./assets/hero-dark.svg" width="100%">
</picture>

**Backend Systems · Real-Time Infrastructure · Applied AI**

B.Tech. IT ’27, KITSW · **Batch Rank 1** · **9.28/10 CGPA** · Open to **SDE Internships & 2027 New-Grad Roles**

[Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp; [CodeChef](https://www.codechef.com/users/bin_brilliance) &nbsp;·&nbsp; [Codolio](https://codolio.com/profile/BinaryBrilliance8)

[Systems](#selected-systems) · [Experience](#experience) · [Competitive Programming](#competitive-programming) · [Stack](#engineering-stack) · [Activity](#activity) · [Background](#background)

</div>

---

## Selected Systems

I build at the intersection of algorithms and backend systems: low-latency state synchronization, strict API contracts, fault-tolerant infrastructure, and production ML pipelines.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
  <img alt="Three flagship system blueprints: ModelGate, FlowForge, and LedgerCore" src="./assets/architecture-dark.svg" width="100%">
</picture>

<br>

| System | Track | Architecture & Scope | Verified Proof |
| :--- | :--- | :--- | :--- |
| **ModelGate** | LLM Gateway · RAG | SSE proxy, Redis Lua RPM/TPM, breakers, BM25 + `pgvector` RRF | `239.9 req/s` · `0%` err · `138 ms` p99 · R@5 `0.60→0.70` |
| **FlowForge** | Distributed DAG | Postgres outbox, Kafka, fencing tokens, Isolation Forest drift | `500/500` SIGKILL · `0` dup · `10.8 s` recovery |
| **LedgerCore** | Core Systems · FinTech | Double-entry PG, ordered locks, WAL matcher, fail-closed risk ML | `1,000` races · `0` drift · `50k`-order SHA-256 replay |
| **AgentForge** | AI Agent · Eval | `--network=none` Docker loop, AST guard, hidden-test CI gate | `18` tests · harness `pass@1 0.740 → pass@3 0.990` |
| **CanaryOps** | K8s GitOps · SRE | `kind` v1.34, Helm, Argo CD/Rollouts, PromQL burn-rate gates | `9` verifier tests · auto-abort rollback |
| **QuantBench** | ML Systems · PTQ | From-scratch INT8/4/3, AWQ scaling, alternating SVD residual | `33` multi-seed runs (Pythia-70M MPS) · `17` unit tests |
| **PeerRun** | Real-Time · Sandbox | `2×` WS replicas (`Yjs` CRDT), Redis Lua quota, Docker runner | `--network=none` · RO root · `128 MiB` / `64` PID / `5 s` |

<details>
<summary><strong>Architectural Deep-Dives (ModelGate · FlowForge · LedgerCore + 4 more)</strong></summary>

<br>

#### ModelGate — Multi-Provider LLM Gateway & Hybrid RAG
- **Problem:** Multi-tenant LLM traffic suffers tail-latency spikes, provider outages, runaway token spend, and silent retrieval regressions.
- **Design:** TypeScript/Express SSE proxy with atomic Redis Lua token buckets (RPM/TPM), per-replica circuit breakers, exact + semantic caching, 2-pass JSON schema repair, and a FastAPI `tsvector` + `pgvector` RRF service gated in CI.
- **Proof:** `239.94 req/s`, `0%` errors, `138 ms` p99 proxy overhead (k6 deterministic mock provider); challenge-set `Recall@5` rose `0.60 → 0.70` (hybrid vs. vector-only).
- **Stack:** `TypeScript` `Express` `Python` `FastAPI` `PostgreSQL (pgvector)` `Redis (Lua)` `Prometheus` `Grafana` `Docker` `k6`

#### FlowForge — Fault-Tolerant Distributed Workflow Engine
- **Problem:** Dual-writing to PostgreSQL and Kafka drops workflows or duplicates webhooks when workers crash mid-commit.
- **Design:** Single-ACID transactional outbox (`FOR UPDATE SKIP LOCKED`), partitioned Kafka consumers, worker leases + fencing tokens, composite `(run_id, step_id)` locks, replayable DLQ, WebSocket state streaming, and a FastAPI Isolation Forest drift detector benchmarked against static p95 / sliding median on `40,960` synthetic events.
- **Proof:** Killed workers mid-flight across `500` concurrent runs — `500/500` completed, `0` duplicates/drops, `10.8 s` recovery. Helm validated via `kubeconform`.
- **Stack:** `TypeScript` `PostgreSQL` `Prisma` `Apache Kafka` `Redis Pub/Sub` `WebSockets` `FastAPI` `scikit-learn` `Kubernetes` `Helm`

#### LedgerCore — ACID Double-Entry Ledger, WAL Matcher & Risk Gate
- **Problem:** Race conditions, unsafe retries, or fail-open fraud outages silently corrupt settlement balances.
- **Design:** DB-enforced double-entry entries (`SUM(debits) == SUM(credits)`), deadlock-safe deterministic `SELECT ... FOR UPDATE` ordering, `Idempotency-Key` guards, single-threaded price-time priority orderbook backed by an append-only WAL, and a fail-closed XGBoost + Isolation Forest risk gate holding withdrawals in `PENDING_REVIEW` during outages.
- **Proof:** `1,000` competing withdrawals produced `0` negative balances, `0` duplicates, and `0` drift; bit-exact SHA-256 reconstruction across `50,000` replayed orders.
- **Stack:** `C++20 / TypeScript` `PostgreSQL` `Apache Kafka` `Redis` `FastAPI` `XGBoost` `scikit-learn` `OpenAPI 3.1` `Prometheus`

#### AgentForge · CanaryOps · QuantBench · PeerRun
- **AgentForge:** Closed-loop coding agent and multi-seed eval harness in ephemeral `--network=none` Docker sandboxes with AST syntax checks and fresh hidden-test grading (`18` tests; scripted harness `pass@1 0.740 → pass@3 0.990`; injected broken patch blocked CI with `0` repairs).
- **CanaryOps:** GitOps progressive delivery on `kind` Kubernetes `v1.34.0` integrating Helm, Argo CD, Argo Rollouts, PromQL `AnalysisTemplate` gates, and SLO burn-rate alerts (`9` verifier tests rejecting empty queries and stale revisions).
- **QuantBench:** Vectorized PyTorch RTN, group-wise asymmetric INT8/4/3, AWQ scaling, and alternating SVD residual compensation inside `QuantizedLinear` (`33` multi-seed ablations on Pythia-70M MPS, `17` unit tests, `0` NaN/Inf).
- **PeerRun:** `2×` WebSocket replicas syncing `Yjs` CRDT rooms with Redis Pub/Sub and ordered PostgreSQL snapshots, paired with a Redis Lua admission-controlled Docker executor (`--network=none`, RO rootfs, `128 MiB`, `64` PIDs, `5 s` cap).

</details>

### Earlier Public Systems

- **[Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)** — Multi-user canvas sync engine split across a strict TypeScript **Turborepo** monorepo (`40+` shared interfaces, `50` concurrent users/room, sub-50 ms PostgreSQL snapshot recovery). `TypeScript` `Next.js` `Node.js` `WebSockets` `PostgreSQL` `Turborepo`
- **[AI Resume ATS & Semantic Query Engine ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)** — Separated parsing, `384`-dim `all-MiniLM-L6-v2` cosine ranking, **spaCy NER**, and **Groq LLM** skill verification into FastAPI services backed by **Supabase PostgreSQL** with PDF exports. `Python` `FastAPI` `SentenceTransformers` `spaCy` `Groq` `Supabase`
- **[SnapClass — Multimodal Biometric Attendance ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)** · [Project site ↗](https://snap-class-landing-page-alpha.vercel.app/) — **Best Project Award** (`200+` student cohort). In-memory **dlib** facial encodings with **Resemblyzer** voice verification, QR/link/code fallbacks, and normalized **Supabase PostgreSQL** schema. `Python` `dlib` `Resemblyzer` `OpenCV` `Streamlit` `Supabase`

<details>
<summary><strong>Architecture Diagrams (Whiteboard · ATS · SnapClass)</strong></summary>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/whiteboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/whiteboard-light.svg">
  <img alt="Architecture: Canvas client to WebSocket room server to PostgreSQL snapshots" src="./assets/whiteboard-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/ats-light.svg">
  <img alt="Architecture: Document parsing, 384-dim MiniLM embeddings, cosine ranking, and LLM analysis" src="./assets/ats-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/snapclass-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/snapclass-light.svg">
  <img alt="Architecture: Face and voice biometric verification backed by Supabase PostgreSQL" src="./assets/snapclass-dark.svg" width="100%">
</picture>

</details>

---

## Experience

**Software Development Engineer Intern** — Blackbucks Education Pvt. Ltd. (`May 2026 – Jul 2026` · Hyderabad)

Full-stack and backend contributor on **Prescripto**, a clinical healthcare platform handling **5,000+ daily patient records**.

- Built REST APIs and centralized **React** state synchronization over **Node.js**, **Express**, and **MongoDB** for patient, doctor, and admin workflows.
- Enforced role isolation across **25+ endpoints** using stateless **JWT** authentication and modular **RBAC** middleware.
- Added strict **Zod** schema validation, idempotent handling, and structured boundary error recovery to enforce request payload contracts.

---

## Competitive Programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/telemetry-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/telemetry-light.svg">
  <img alt="Competitive Telemetry: LeetCode 2011 Knight, Codeforces 1556 Specialist, CodeChef 1722 3-Star, AtCoder 1266 Cyan" src="./assets/telemetry-dark.svg" width="100%">
</picture>

**1,000+ algorithmic problems solved** across **550+ active days**.

| Platform | Rating / Tier | Selected Contest Finishes |
| :--- | :--- | :--- |
| **[LeetCode](https://leetcode.com/u/BinaryBrilliance/)** | **2011** · Knight (Top 2.4%) | **Global #55** (Weekly 525, 4/4 in 22m) · **#102** (Weekly 523) · 4× consecutive Global Top 500 |
| **[Codeforces](https://codeforces.com/profile/BinaryBrilliance8)** | **1556** · Specialist | **Global #374** (Round 1131, Div. 3) · **#403** (Round 1122) |
| **[AtCoder](https://atcoder.jp/users/Bin_Brilliance8)** | **1266** · Cyan | **Global #296** (ABC 480) |
| **[CodeChef](https://www.codechef.com/users/bin_brilliance)** | **1722** · 3★ | **Global #96** (Starters 260) · **#380** (Starters 262) |

[Combined progress on Codolio ↗](https://codolio.com/profile/BinaryBrilliance8)

---

## Engineering Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | `C++` · `Python` · `TypeScript` · `JavaScript` · `Java` · `SQL` · `C` · `Bash` |
| **Backend & Web** | `Node.js` · `Express` · `FastAPI` · `Spring Boot` · `WebSockets` · `Yjs` · `REST` · `Zod` · `React` · `Next.js` |
| **Data, Infra & Obs.** | `PostgreSQL` · `Prisma` · `MongoDB` · `Kafka` · `Redis (Lua, Pub/Sub)` · `Supabase` · `Docker` · `Kubernetes (kind, HPA)` · `Helm` · `Argo CD/Rollouts` · `Prometheus` · `Grafana` · `k6` · `AWS` · `GitHub Actions` · `Turborepo` |
| **Applied ML** | `PyTorch` · `XGBoost` · `scikit-learn` · `Hugging Face` · `SentenceTransformers` · `spaCy` · `dlib` · `Hybrid RAG (pgvector, RRF)` · `PTQ / SVD` |

---

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <source media="(prefers-color-scheme: light)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_light&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <img alt="GitHub contribution telemetry and language breakdown" src="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true" width="100%">
</picture>

</div>

---

## Background

- **Education:** B.Tech. in Information Technology, Kakatiya Institute of Technology & Science, Warangal (`2023–2027`) — **Batch Rank 1**, **9.28/10 CGPA** (`9.76` Sem IV · `9.57` Sem VI).
- **Credentials:** HarvardX **CS50x** & **CS50AI** · Linux Foundation **Rust (`LFEL1002`)** · **IBM** Machine Learning with Python.
- **Mentorship:** Student Coordinator, Training & Placement Cell — conducted **25+ mock interviews** on DSA and system design for **150+ peers**; led backend and AI workshops for **80+ students**.

---

<div align="center">

Open to **2027 SDE Internships & New-Grad Engineering Roles** · [sqa270523@gmail.com](mailto:sqa270523@gmail.com) · [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)

</div>
