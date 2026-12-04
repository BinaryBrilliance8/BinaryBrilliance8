<!-- SQA / ENGINEERING PORTFOLIO v3. Keep the existing assets/ directory. Live telemetry is provided by GitHub Insights; skill icons are provided by Skill Icons. -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Syed Qadeer Ahmed · Software engineering, real-time systems, applied AI · KITSW 2027 · Rank 1 · 9.30 CGPA · 1,000+ problems · 550+ active days" src="assets/hero-dark.svg" width="100%">
</picture>

[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/) &nbsp;·&nbsp; [Email](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [Codolio](https://codolio.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/BinaryBrilliance/) &nbsp;·&nbsp; [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) &nbsp;·&nbsp; [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) &nbsp;·&nbsp; [CodeChef](https://www.codechef.com/users/bin_brilliance)

**Software engineering · Real-time systems · Applied AI**

B.Tech. IT ’27 · KITSW · **Batch rank 1** · **9.30/10 CGPA**

Open to SDE internships and 2027 new-grad roles.

[Systems](#01--systems-ive-built) · [Experience](#02--industry-experience) · [Competitive programming](#03--competitive-programming) · [Telemetry](#04--developer-telemetry) · [Toolkit](#05--engineering-toolkit) · [Beyond code](#06--beyond-code)

</div>

## 01 / Systems I've built

I like the intersection of algorithms and systems: keeping shared state consistent, enforcing API contracts, and turning machine-learning models into usable software. These are three systems that put those ideas into practice.

### [Real-Time Collaborative Whiteboard ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whiteboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/whiteboard-light.svg">
  <img alt="Canvas client to WebSocket room server to PostgreSQL snapshots. Reported: 50 concurrent users per room, sub-50 ms snapshot queries, 40+ shared interfaces." src="assets/whiteboard-dark.svg" width="100%">
</picture>

**Engineering problem:** keep multiple clients synchronized while preserving board state across sessions.

- Separated the web client, HTTP API and WebSocket server in a Turborepo monorepo with shared TypeScript contracts.
- Implemented room-scoped event delivery, incremental canvas updates and persisted board snapshots for reconnection and recovery.

**Reported engineering results:** 50 concurrent users per room · snapshot queries under 50 ms · 40+ shared TypeScript interfaces.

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

**Implementation scope:** 7 REST endpoints · 5 MB document support · 384-dimensional MiniLM embeddings.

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

**Reported project scope:** 200+ student cohort · five relational tables · Best Project Award.

`Python` · `dlib` · `Resemblyzer` · `Streamlit` · `Supabase` &nbsp;·&nbsp; [Project site ↗](https://snap-class-landing-page-alpha.vercel.app/)

<sub>* Project metrics and award are self-reported; the diagrams are simplified conceptual flows, not complete architecture specifications.</sub>

## 02 / Industry experience

**Software Development Engineer Intern — Blackbucks Education**  
`May 2026 — Jul 2026` · [Internship certificate ↗](https://drive.google.com/file/d/1YCTJ-v3SCWUBVmkgFTkMXTHglw_J8S7p/view?usp=sharing)

Worked on **Prescripto**, a healthcare platform built with Node.js, Express, MongoDB and React, reported to handle 5,000+ daily patient records.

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
| [LeetCode](https://leetcode.com/u/BinaryBrilliance/) | **Global rank 55** · Weekly 525 · 4/4 in 22 min; rank 102 · Weekly 523 |
| [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) | **Global rank 374** · Round 1131 (Div. 3); rank 403 · Round 1122 |
| [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) | **Global rank 296** · ABC 480 |
| [CodeChef](https://www.codechef.com/users/bin_brilliance) | **Global rank 96** · Starters 260; rank 380 · Starters 262 |

[Combined progress on Codolio ↗](https://codolio.com/profile/BinaryBrilliance8)

<sub>Ratings and contest achievements are a portfolio snapshot, not live data. The aggregate problem count and active days refer to competitive programming, not the GitHub streak below.</sub>

## 04 / Developer telemetry

The activity behind the work — contributions, collaboration, repository languages and consistency.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <source media="(prefers-color-scheme: light)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_light&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <img alt="GitHub Insights: contribution calendar, total contributions, commits, pull requests, issues, stars, repository languages, current and longest contribution streak" src="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true" width="100%">
</picture>

[Contribution history ↗](https://github.com/BinaryBrilliance8#contribution-graph) &nbsp;·&nbsp; [Repositories ↗](https://github.com/BinaryBrilliance8?tab=repositories) &nbsp;·&nbsp; [Stars ↗](https://github.com/BinaryBrilliance8?tab=stars)

</div>

<sub>Live dashboard via [GitHub Insights](https://github.com/nishatrhythm/GitHub-Insights). Values depend on the provider's data access and caching. Repository language distribution is not a measure of proficiency. The contribution streak is distinct from my competitive-programming active days.</sub>

## 05 / Engineering toolkit

**Languages & problem solving**

<img src="https://skillicons.dev/icons?i=c,cpp,java,py,ts,js,bash&amp;theme=dark" alt="C, C++, Java, Python, TypeScript, JavaScript, Bash" />

C · C++ · Java · Python · TypeScript · JavaScript · SQL · Bash

**Application engineering & real-time systems**

<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,spring,react,nextjs&amp;theme=dark" alt="Node.js, Express, FastAPI, Spring Boot, React, Next.js" />

Node.js · Express · FastAPI · Spring Boot · React · Next.js · WebSockets · REST · Zod

**Data, cloud & infrastructure**

<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,supabase,docker,aws,githubactions&amp;theme=dark" alt="PostgreSQL, MongoDB, Redis, Supabase, Docker, AWS, GitHub Actions" />

PostgreSQL · MongoDB · Redis · Supabase · Docker · AWS · GitHub Actions · Turborepo

**Applied AI & architecture**

<img src="https://skillicons.dev/icons?i=pytorch&amp;theme=dark" alt="PyTorch" />

PyTorch · Hugging Face · SentenceTransformers · spaCy · dlib · LangChain · RAG · System design (HLD/LLD)

## 06 / Beyond code

**Kakatiya Institute of Technology & Science, Warangal** · B.Tech. IT, 2027  
**Batch rank 1** · **9.30/10 CGPA** · [HarvardX CS50x & CS50AI credentials ↗](https://drive.google.com/drive/folders/1PRuR5cP9Lfri0etSg6L-p3t67krs0BEA?usp=sharing)

- **Training & Placement Cell:** mentored 150+ peers through 25+ mock technical interviews on DSA and system design.
- **Technical Club:** led hands-on engineering and AI workshops for 80+ students.

---

<div align="center">

**Think in algorithms. Build in systems. Learn through iteration.**

If you are hiring for software engineering roles or want to discuss a project, I would love to connect.

[Get in touch](mailto:sqa270523@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)


</div>
