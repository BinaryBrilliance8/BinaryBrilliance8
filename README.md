<!-- SQA · GitHub Profile README v5.0 — Obsidian + Warm Gold editorial system (dark/light adaptive) -->
<!-- Repo URLs for the 7 flagship systems are omitted where unconfirmed; add your exact GitHub repo slugs before pushing. -->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed — Systems, Distributed Backend & Applied AI" src="assets/hero-dark.svg" width="100%">
</picture>

<br>

[Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp;
[LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp;
[Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp;
[AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp;
[CodeChef](https://www.codechef.com/users/bin_brilliance) &nbsp;·&nbsp;
[Codolio](https://codolio.com/profile/BinaryBrilliance8)

<sub><a href="#flagship-systems">Systems</a> · <a href="#experience">Experience</a> · <a href="#competitive-programming">CP</a> · <a href="#stack">Stack</a> · <a href="#background">Background</a> · <a href="#activity">Activity</a></sub>

</div>

<br>

## Flagship Systems

I engineer **failure-tested backend infrastructure, LLM serving/eval systems, and low-latency algorithms** — publishing reproducible benchmarks and explicit framing of mock/synthetic boundaries instead of inflated demos.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/systems-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/systems-light.svg">
  <img alt="Architecture overview of 7 audited flagship engineering systems" src="assets/systems-dark.svg" width="100%">
</picture>

<br>

<!-- Add exact GitHub repo links for ModelGate, FlowForge, LedgerCore, AgentForge, CanaryOps, QuantBench, and PeerRun once confirmed. -->

| System | Track | Verified Proof | Scope |
| :--- | :--- | :--- | :--- |
| **ModelGate** | LLM Gateway · Hybrid RAG | **`239.94 req/s` · `0%` errors · `138 ms` p99 · R@5 `0.60 → 0.70`** | k6 mock provider + RRF challenge set |
| **FlowForge** | Distributed DAG · Kafka | **`500/500` runs · `0` duplicates · `10.8 s` SIGKILL recovery** | 40,960 synthetic drift events · Helm |
| **LedgerCore** | Double-Entry · WAL Matcher | **`1,000` racing withdrawals (`0` drift) · `50k`-order WAL replay** | Bit-exact SHA-256 + fail-closed ML |
| **AgentForge** | Sandboxed Agent · CI Eval | **Harness `pass@1 0.740 → pass@3 0.990` · `18` tests** | No-net Docker · scripted CI harness |
| **CanaryOps** | K8s GitOps · SRE | **`kind` v1.34.0 · Argo CD/Rollouts · `9` verifier tests** | Local `kind` cluster · PromQL SLOs |
| **QuantBench** | PyTorch PTQ + SVD | **`33` multi-seed ablations · `17` unit tests (`0` NaN/Inf)** | Pythia-70M (Apple MPS) · Pareto |
| **PeerRun** | CRDT · Sandbox Executor | **`2×` WS replicas (Yjs) · no-net `128 MiB` / `64` PID / `5 s`** | Redis Lua admission queue + PG |

### Spotlight Deep-Dives

#### ModelGate — Multi-Provider LLM Gateway & Hybrid RAG
- **Problem:** Multi-tenant LLM traffic suffers from tail latency spikes, provider outages, runaway token budgets, and silent retrieval regressions.
- **Design:** Express/TypeScript SSE proxy with **atomic Redis Lua RPM/TPM token buckets**, per-replica circuit breakers, exact + semantic caching, 2-pass JSON schema repair, and a FastAPI **BM25 (`tsvector`) + `pgvector` RRF** retrieval pipeline gated in CI.
- **Proof:** `239.94 req/s`, `0%` errors, `138 ms` p99 proxy overhead (k6 deterministic mock provider); challenge-set `Recall@5` improved **`0.60 → 0.70`** (hybrid vs. vector-only).
- **Stack:** `TypeScript` `Node.js` `Express` `Python` `FastAPI` `PostgreSQL (pgvector)` `Redis (Lua)` `Prometheus` `Grafana` `Docker` `k6`

#### FlowForge — Fault-Tolerant Distributed Workflow & Drift Engine
- **Problem:** Dual-writing to PostgreSQL and Kafka loses workflows or fires duplicate webhooks the moment a worker crashes between commits.
- **Design:** Single-ACID **transactional outbox** (`FOR UPDATE SKIP LOCKED`), partitioned Kafka consumers, worker leases + **fencing tokens**, composite `(run_id, step_id)` idempotency locks, replayable DLQ, WebSocket live timelines, and a FastAPI **Isolation Forest** drift detector benchmarked against static p95 / sliding-median baselines.
- **Proof:** Chaos test killed workers mid-task across **500 concurrent workflows** → **`500/500` completed, `0` duplicates/drops, `10.8 s` recovery**. Helm validated with `kubeconform`.
- **Stack:** `TypeScript` `PostgreSQL` `Prisma` `Apache Kafka` `Redis Pub/Sub` `WebSockets` `FastAPI` `scikit-learn` `Kubernetes` `Helm`

#### LedgerCore — ACID Double-Entry Ledger, WAL Matcher & Risk Kill-Switch
- **Problem:** Race conditions, unsafe retries, or fail-open fraud outages silently corrupt balances in payment and matching engines.
- **Design:** DB-enforced double-entry bookkeeping (`SUM(debits) == SUM(credits)`), deadlock-safe deterministic `SELECT ... FOR UPDATE` ordering, mandatory `Idempotency-Key` guards, single-threaded **price-time priority orderbook** with append-only **WAL**, and a **fail-closed XGBoost + Isolation Forest** risk gate holding withdrawals in `PENDING_REVIEW` during outages.
- **Proof:** **`1,000` competing withdrawals** with **`0` negative balances, `0` duplicate debits, and `0` drift**; **bit-exact SHA-256 reconstruction** across **`50,000` replayed orders**.
- **Stack:** `C++20 / TypeScript` `PostgreSQL` `Apache Kafka` `Redis` `Python` `FastAPI` `XGBoost` `scikit-learn` `OpenAPI 3.1` `Prometheus`

<details>
<summary><strong>More Flagships &amp; Prior Shipped Work (AgentForge · CanaryOps · QuantBench · PeerRun · Whiteboard · ATS · SnapClass)</strong></summary>

<br>

- **AgentForge** — Self-verifying coding agent & multi-seed eval harness in ephemeral `--network=none` Docker sandboxes with AST syntax guards and fresh hidden-test grading (`18` tests; scripted harness `pass@1 0.740 → pass@3 0.990`; injected broken patch blocked CI with `0` repairs).
- **CanaryOps** — GitOps progressive delivery on `kind` Kubernetes `v1.34.0` integrating Helm, Argo CD, Argo Rollouts, Prometheus `AnalysisTemplate` gates, and SLO burn-rate alerts across `9` anti-silent-failure verifier tests.
- **QuantBench** — From-scratch PyTorch quantization benchmark (RTN, group-wise asymmetric INT8/4/3, AWQ salience scaling) + alternating **SVD low-rank residual compensation** inside `QuantizedLinear` (`33` multi-seed ablations on Pythia-70M MPS, `17` unit tests, `0` NaN/Inf).
- **PeerRun** — Real-time collaborative code & whiteboard rooms (`Yjs` CRDT across `2` WebSocket replicas, Redis Pub/Sub fan-out, ordered PostgreSQL snapshots) paired with a Redis Lua admission-controlled Docker executor (`--network=none`, RO rootfs, `128 MiB`, `64` PIDs, `5 s` cap).
- **[Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)** — `Turborepo` monorepo (`40+` shared TypeScript interfaces, `50` concurrent users/room, sub-50 ms PG snapshot recovery).
- **[AI Resume ATS & Semantic Query Engine ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)** — `FastAPI` + `384`-dim `all-MiniLM-L6-v2` + `spaCy NER` + `Groq LLM` verification backed by `Supabase PostgreSQL`.
- **[SnapClass — Multimodal Biometric Attendance ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)** · [Live Site ↗](https://snap-class-landing-page-alpha.vercel.app/) — **Best Project Award** (`200+` student cohort, in-memory `dlib` + `Resemblyzer` voice fallback, normalized PG schema).

</details>

---

## Experience

**Software Development Engineer Intern** · Blackbucks Education Pvt. Ltd. &nbsp;·&nbsp; `May 2026 – Jul 2026` · Hyderabad
> Full-stack & backend contributor on **Prescripto** (`5,000+` daily patient records) — `Node.js` · `Express` · `React` · `MongoDB` · `JWT` · `Zod`

- Built multi-tier REST APIs and centralized React state sync across patient, doctor, and admin portals.
- Isolated **`25+` endpoints** with modular **RBAC** middleware and stateless **JWT** authentication.
- Enforced strict **Zod** payload contracts, idempotent handling, and structured boundary error recovery.

---

## Competitive Programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arena-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/arena-light.svg">
  <img alt="Competitive Programming Ratings: LeetCode 2011 Knight, Codeforces 1556 Specialist, CodeChef 1722 3-Star, AtCoder 1266 Cyan" src="assets/arena-dark.svg" width="100%">
</picture>

| Platform | Rating / Tier | Notable Finishes |
| :--- | :--- | :--- |
| **[LeetCode](https://leetcode.com/u/BinaryBrilliance/)** | **`2011` · Knight** (Top 2.4%) | **Global #55** (W525, 4/4 in 22m) · **#102** (W523) · 4× consecutive Top 500 |
| **[Codeforces](https://codeforces.com/profile/BinaryBrilliance8)** | **`1556` · Specialist** | **Global #374** (R1131, Div. 3) · **#403** (R1122) · `+44` pts to Expert |
| **[CodeChef](https://www.codechef.com/users/bin_brilliance)** | **`1722` · 3★** | **Global #96** (Starters 260) · **#380** (Starters 262) |
| **[AtCoder](https://atcoder.jp/users/Bin_Brilliance8)** | **`1266` · Cyan** | **Global #296** (ABC 480) |

---

## Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `C++` · `TypeScript` · `Python` · `SQL` · `JavaScript` · `Java` · `Bash` · `C` |
| **Backend & Distributed** | `Node.js` · `Express` · `FastAPI` · `PostgreSQL` · `Prisma` · `Apache Kafka` · `Redis (Lua, Pub/Sub)` · `WebSockets` · `Yjs` · `MongoDB` · `Zod` |
| **Platform & Observability** | `Docker` · `Kubernetes (kind, HPA)` · `Helm` · `Argo CD` · `Argo Rollouts` · `Prometheus` · `Grafana` · `k6` · `GitHub Actions` · `Turborepo` · `AWS` |
| **Applied AI & ML** | `PyTorch` · `XGBoost` · `scikit-learn` · `Hybrid RAG (pgvector, RRF)` · `Hugging Face` · `SentenceTransformers` · `spaCy` · `PTQ / SVD` |

---

## Background

- **Education:** B.Tech. IT, Kakatiya Institute of Technology & Science, Warangal (`2023–2027`) — **Batch Rank 1**, **`9.28/10` official CGPA** (`9.76` Sem IV · `9.57` Sem VI).
- **Credentials:** HarvardX **CS50x** & **CS50AI** · Linux Foundation **Rust (`LFEL1002`)** · **IBM** Machine Learning with Python.
- **Leadership:** Student Coordinator, Training & Placement Cell — **`25+` mock interviews** (`150+` peers); backend & AI workshops (`80+` students).

---

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <source media="(prefers-color-scheme: light)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_light&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <img alt="GitHub contribution telemetry and language breakdown for BinaryBrilliance8" src="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true" width="100%">
</picture>

<br><br>

<sub>Open to <strong>2027 SDE, Backend, Systems, Infra &amp; Applied AI</strong> Internships / New-Grad Roles · <a href="mailto:sqa270523@gmail.com">sqa270523@gmail.com</a> · <a href="https://www.linkedin.com/in/syed-qadeer-ahmed/">LinkedIn</a></sub>

</div>
