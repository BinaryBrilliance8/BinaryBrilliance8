<!-- Profile artwork is local, static, and theme-aware. No external widget services. -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed · Software engineering, real-time systems, applied AI · KITSW 2027 · Rank 1 · 9.30 CGPA · 1,000+ problems · 550+ active days" src="assets/hero-dark.svg" width="100%">
</picture>

[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp; [Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [Codolio](https://codolio.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/BinaryBrilliance8)

**Open to SDE internships and 2027 new-grad roles.**

[Systems](#01--systems-ive-built) · [Experience](#02--industry-experience) · [Competitive programming](#03--competitive-programming) · [Toolkit](#04--engineering-toolkit) · [Beyond code](#05--beyond-code)

</div>

## 01 / Systems I've built

I enjoy problems where correctness, latency and a clean abstraction all matter. My work spans real-time collaboration, backend APIs and applied machine learning.

### [Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whiteboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/whiteboard-light.svg">
  <img alt="Canvas client to WebSocket room server to PostgreSQL snapshots. Reported: 50 concurrent users per room, sub-50 ms snapshot queries, 40+ shared interfaces." src="assets/whiteboard-dark.svg" width="100%">
</picture>

**Engineering problem:** keep multiple clients synchronized while preserving board state across sessions.

- Separated the web client, HTTP API and WebSocket server in a Turborepo monorepo with shared TypeScript contracts.
- Implemented room-scoped event delivery, incremental canvas updates and persisted board snapshots for reconnection and recovery.

`TypeScript` · `Next.js` · `Node.js` · `WebSockets` · `PostgreSQL` · `Turborepo`

### [AI Resume ATS & Semantic Analysis Engine ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ats-light.svg">
  <img alt="Document parsing, 384-dimensional MiniLM embeddings, cosine ranking and LLM-assisted analysis. Reported: seven REST endpoints, 5 MB documents." src="assets/ats-dark.svg" width="100%">
</picture>

**Engineering problem:** move beyond keyword matching to structured, context-aware resume evaluation.

- Organized parsing, matching, scoring and reporting into distinct backend modules behind FastAPI.
- Combined MiniLM embeddings, cosine similarity, spaCy extraction and LLM-assisted skill validation; integrated analysis history and PDF reports.

`Python` · `FastAPI` · `SentenceTransformers` · `spaCy` · `Groq` · `Supabase`

### [SnapClass — AI Attendance ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snapclass-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/snapclass-light.svg">
  <img alt="Face and voice capture, biometric verification and Supabase attendance records. Reported: 200+ student cohort, five relational tables, Best Project Award." src="assets/snapclass-dark.svg" width="100%">
</picture>

**Engineering problem:** simplify classroom attendance while providing a fallback when face verification is unavailable.

- Built student and teacher portals, face-enrollment flows, voice-based verification and teacher review.
- Modeled students, teachers, subjects, enrollments and attendance records in a relational schema.

`Python` · `dlib` · `Resemblyzer` · `Streamlit` · `Supabase` &nbsp;·&nbsp; [Project site ↗](https://snap-class-landing-page-alpha.vercel.app/)

<sub>* Project metrics and award are self-reported; the diagrams are simplified conceptual flows, not complete architecture specifications.</sub>

## 02 / Industry experience

**Software Development Engineer Intern — Blackbucks Education**  
`May 2026 — Jul 2026` · [Internship certificate ↗](https://drive.google.com/file/d/1YCTJ-v3SCWUBVmkgFTkMXTHglw_J8S7p/view?usp=sharing)

Worked on **Prescripto**, a healthcare platform built with Node.js, Express, MongoDB and React.

- Developed REST APIs and shared frontend state for patient, doctor and admin workflows.
- Secured **25+ endpoints** using role-based access control and JWT authentication.
- Introduced Zod request validation to enforce payload contracts during an eight-week development cycle.

## 03 / Competitive programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arena-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/arena-light.svg">
  <img alt="Rating snapshot: LeetCode 2011 Knight, Codeforces 1556 Specialist, AtCoder 1266 Cyan, CodeChef 1722 3-star. 1,000+ problems and 550+ active days." src="assets/arena-dark.svg" width="100%">
</picture>

| Platform | Selected contest result |
| :--- | :--- |
| [LeetCode](https://leetcode.com/u/BinaryBrilliance/) | **Global rank 55** · Weekly 525 · 4/4 in 22 min |
| [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) | **Global rank 374** · Round 1131 (Div. 3) |
| [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) | **Global rank 296** · ABC 480 |
| [CodeChef](https://www.codechef.com/users/bin_brilliance) | **Global rank 96** · Starters 260 |

[Combined progress on Codolio ↗](https://codolio.com/profile/BinaryBrilliance8)

<sub>Ratings and contest achievements are a portfolio snapshot, not live data.</sub>

## 04 / Engineering toolkit

| Layer | Tools I work with |
| :--- | :--- |
| **Problem solving** | C++, Java, Python, TypeScript, JavaScript, SQL |
| **Application engineering** | Node.js, Express, FastAPI, Spring Boot, React, Next.js, WebSockets |
| **Data & infrastructure** | PostgreSQL, MongoDB, Redis, Supabase, Docker, AWS, GitHub Actions, Turborepo |
| **Applied AI** | SentenceTransformers, spaCy, PyTorch, Hugging Face, dlib, RAG |

## 05 / Beyond code

**Kakatiya Institute of Technology & Science, Warangal** · B.Tech. IT, 2027  
**Batch rank 1** · **9.30/10 CGPA** · [HarvardX CS50x & CS50AI credentials ↗](https://drive.google.com/drive/folders/1PRuR5cP9Lfri0etSg6L-p3t67krs0BEA?usp=sharing)

- **Training & Placement Cell:** mentored 150+ peers through 25+ mock technical interviews on DSA and system design.
- **Technical Club:** led hands-on engineering and AI workshops for 80+ students.

---

<div align="center">

**Curious about a system, an implementation detail, or an opportunity to build something together?**

[Get in touch](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)


</div>
