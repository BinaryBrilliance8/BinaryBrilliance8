<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed — Systems, Distributed Backend, and Applied AI" src="./assets/hero-dark.svg" width="100%">
</picture>

<br>

[Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp;
[LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp;
[Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp;
[AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp;
[CodeChef](https://www.codechef.com/users/bin_brilliance) &nbsp;·&nbsp;
[Codolio](https://codolio.com/profile/BinaryBrilliance8)

</div>

## Selected Systems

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

#### Earlier Public Repositories
- [Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard) — `Turborepo` monorepo (`40+` shared TS interfaces, `50` concurrent users/room, sub-50 ms PG recovery).
- [AI Resume ATS & Semantic Query Engine ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System) — `FastAPI`, `all-MiniLM-L6-v2` (384-dim), `spaCy NER`, `Groq LLM`, `Supabase PostgreSQL`.
- [SnapClass — Biometric Attendance ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System) — Best Project Award (`200+` cohort, in-memory `dlib` + `Resemblyzer` voice fallback).

</details>

## Experience

**Software Development Engineer Intern** · Blackbucks Education Pvt. Ltd. &nbsp;·&nbsp; `May 2026 – Jul 2026` · Hyderabad
<sub>Prescripto clinical platform · `5,000+` daily patient records · Node.js, Express, React, MongoDB</sub>

- Built multi-tier REST APIs and synchronized React state across patient, doctor, and admin portals.
- Isolated **`25+` endpoints** with modular **RBAC** middleware and stateless **JWT** authentication.
- Enforced strict **Zod** schema validation, idempotent handling, and structured boundary error recovery.

## Competitive Programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/telemetry-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/telemetry-light.svg">
  <img alt="Competitive Telemetry: LeetCode 2011 Knight, Codeforces 1556 Specialist, CodeChef 1722 3-Star, AtCoder 1266 Cyan" src="./assets/telemetry-dark.svg" width="100%">
</picture>

<div align="center">

<sub>[LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [CodeChef](https://www.codechef.com/users/bin_brilliance) &nbsp;·&nbsp; [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp; [Codolio](https://codolio.com/profile/BinaryBrilliance8)</sub>

</div>

## Core Stack & Background

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `C++` · `TypeScript` · `Python` · `SQL` · `JavaScript` · `Java` · `Bash` · `C` |
| **Backend & Distributed** | `Node.js` · `Express` · `FastAPI` · `PostgreSQL` · `Prisma` · `Kafka` · `Redis (Lua, Pub/Sub)` · `WebSockets` · `Yjs` · `MongoDB` · `Zod` |
| **Infra & Observability** | `Docker` · `Kubernetes (kind, HPA)` · `Helm` · `Argo CD` · `Argo Rollouts` · `Prometheus` · `Grafana` · `k6` · `GitHub Actions` · `AWS` |
| **Applied AI & ML** | `PyTorch` · `XGBoost` · `scikit-learn` · `Hybrid RAG (pgvector, RRF)` · `Hugging Face` · `SentenceTransformers` · `spaCy` · `PTQ / SVD` |

- **Education:** B.Tech. IT, Kakatiya Institute of Technology & Science, Warangal (`2023–2027`) — **Batch Rank #1**, **`9.28/10.0` CGPA** (`9.76` Sem IV · `9.57` Sem VI).
- **Credentials:** HarvardX **CS50x** & **CS50AI** · Linux Foundation **Rust (`LFEL1002`)** · **IBM** Machine Learning with Python.
- **Leadership:** Student Coordinator, Training & Placement Cell — **`25+` mock interviews** (`150+` peers) and backend/AI workshops (`80+` students).

---

<div align="center">

<sub>Open to 2027 SDE, Backend, Distributed Systems, and Applied AI roles · [Email](mailto:sqa270523@gmail.com) · [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)</sub>

</div>
