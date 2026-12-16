<!-- SQA / ENGINEERING PORTFOLIO v4. Keeps existing assets/ directory. -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed — Backend Systems, Real-Time Infrastructure, Applied AI" src="assets/hero-dark.svg" width="100%">
</picture>

**Backend Systems · Real-Time Infrastructure · Applied AI**

B.Tech. IT ’27, KITSW · **Batch Rank 1** · **9.30/10 CGPA** · Seeking **SDE Internships & 2027 New-Grad Roles**

[Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp; [CodeChef](https://www.codechef.com/users/bin_brilliance) &nbsp;·&nbsp; [Codolio](https://codolio.com/profile/BinaryBrilliance8)

[Systems](#selected-systems) · [Experience](#experience) · [Competitive Programming](#competitive-programming) · [Stack](#engineering-stack) · [Activity](#activity) · [Background](#background)

</div>

---

## Selected Systems

I build at the intersection of algorithms and backend systems: low-latency state synchronization, strict API contracts, and production ML pipelines.

### [Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whiteboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/whiteboard-light.svg">
  <img alt="Architecture: Canvas client to WebSocket room server to PostgreSQL snapshots" src="assets/whiteboard-dark.svg" width="100%">
</picture>

Low-latency multi-user canvas synchronization engine with durable session recovery across client disconnects.

- **Architecture:** Split the Next.js canvas client, HTTP API, and WebSocket server across a strict TypeScript **Turborepo** monorepo backed by **40+ shared typed contracts** to prevent cross-service schema drift.
- **State & Persistence:** Implemented room-scoped incremental delta broadcasting for **50+ concurrent editors per room** and indexed **PostgreSQL** board snapshotting delivering **<50 ms p95** recovery queries.

`TypeScript` `Next.js` `Node.js` `WebSockets` `PostgreSQL` `Turborepo`

### [AI Resume ATS & Semantic Query Engine ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ats-light.svg">
  <img alt="Architecture: Document parsing, 384-dim MiniLM embeddings, cosine ranking, and LLM verification" src="assets/ats-dark.svg" width="100%">
</picture>

Asynchronous semantic retrieval and candidate evaluation service replacing brittle keyword filters with hybrid vector scoring.

- **Pipeline:** Decoupled document parsing, **384-dim** `all-MiniLM-L6-v2` cosine ranking, **spaCy NER** extraction, and **Groq LLM** claim verification into non-blocking **FastAPI** services.
- **Persistence & Scale:** Built structured ingestion, payload validation, and indexed **Supabase PostgreSQL** storage supporting multi-megabyte documents with historical evaluation lookups and PDF exports.

`Python` `FastAPI` `SentenceTransformers` `spaCy` `Groq` `PostgreSQL` `Supabase`

### [SnapClass — Multimodal Biometric Attendance ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snapclass-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/snapclass-light.svg">
  <img alt="Architecture: Face and voice biometric verification backed by Supabase PostgreSQL" src="assets/snapclass-dark.svg" width="100%">
</picture>

Dual-portal classroom verification system combining facial recognition with voice-embedding fallback — **Best Project Award**, deployed for **200+ active students**.

- **Low-Latency Verification:** Cached **dlib** facial encodings in memory with dynamic enrollment indexing to remove disk I/O stalls during live check-ins.
- **Reliability & Data Model:** Paired **Resemblyzer** voice verification with QR/link/code fallback paths atop a normalized **PostgreSQL** schema enforcing referential integrity across courses, enrollments, and attendance logs.

`Python` `dlib` `Resemblyzer` `OpenCV` `PostgreSQL` `Supabase` · [Live Demo ↗](https://snap-class-landing-page-alpha.vercel.app/)

---

## Experience

**Software Development Engineer Intern** — Blackbucks Education (`May 2026 – Jul 2026`)

Core backend and full-stack contributor on **Prescripto**, a clinical healthcare platform processing **5,000+ daily patient records**.

- Built REST APIs and indexed **MongoDB** query paths alongside centralized **React** state management for patient, clinician, and admin portals.
- Enforced tenant and role isolation across **25+ endpoints** using stateless **JWT** authentication and modular **RBAC** middleware.
- Hardened API write paths against malformed payloads and duplicate mutations using strict **Zod** schema validation and standardized error handling.

---

## Competitive Programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arena-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/arena-light.svg">
  <img alt="Competitive programming ratings: LeetCode 2011 Knight, Codeforces 1556 Specialist, AtCoder 1266 Cyan, CodeChef 1722 3-Star" src="assets/arena-dark.svg" width="100%">
</picture>

**1,000+ algorithmic problems solved** across **550+ active days** — verified across four global judges.

| Platform | Rating / Tier | Peak Contest Finishes |
| :--- | :--- | :--- |
| **[LeetCode](https://leetcode.com/u/BinaryBrilliance/)** | **2011** · Knight (Top 2.4%) | **Global #55** (Weekly 525, 4/4 in 22m) · **#102** (Weekly 523) · 4$\times$ consecutive Global Top 500 |
| **[Codeforces](https://codeforces.com/profile/BinaryBrilliance8)** | **1556** · Specialist | **Global #374** (Round 1131, Div. 3) · **#403** (Round 1122) |
| **[AtCoder](https://atcoder.jp/users/Bin_Brilliance8)** | **1266** · Cyan | **Global #296** (ABC 480) |
| **[CodeChef](https://www.codechef.com/users/bin_brilliance)** | **1722** · 3$\star$ | **Global #96** (Starters 260) · **#380** (Starters 262) |

---

## Engineering Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | `C++` · `Python` · `TypeScript` · `JavaScript` · `Java` · `SQL` · `C` · `Bash` |
| **Backend & Web** | `Node.js` · `Express` · `FastAPI` · `Spring Boot` · `WebSockets` · `REST` · `Zod` · `React` · `Next.js` |
| **Data & Infra** | `PostgreSQL` · `MongoDB` · `Redis` · `Supabase` · `Docker` · `AWS` · `GitHub Actions` · `Turborepo` |
| **Applied ML** | `PyTorch` · `Hugging Face` · `SentenceTransformers` · `spaCy` · `dlib` · `RAG` |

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

- **Education:** B.Tech. in Information Technology, Kakatiya Institute of Technology & Science, Warangal (2023–2027) — **Batch Rank 1**, **9.30/10 CGPA** (9.8 Sem IV, 9.6 Sem VI).
- **Mentorship:** Student Coordinator, Training & Placement Cell — ran **25+ mock interviews** on DSA and system design for **150+ peers**; led backend and AI workshops for **80+ students**.

<div align="center">

Open to **2027 SDE Internships & New-Grad Engineering Roles** · [sqa270523@gmail.com](mailto:sqa270523@gmail.com) · [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)

</div>
