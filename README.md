
<!--
  SYED QADEER AHMED | ENGINEERING PORTFOLIO
  Software Engineering · Systems · Algorithms · Applied AI
  Preserve the existing assets/ directory.
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-dark.svg" alt="Syed Qadeer Ahmed — Software Engineering, Systems and Algorithms" width="100%">
</picture>

### Software Engineering · Systems · Algorithms · Applied AI

**B.Tech. Information Technology, 2027 · 9.30/10 CGPA · Semester Rank 1**

I build software at the intersection of algorithms, backend engineering,
real-time systems, and applied machine learning.

My interests include system architecture, efficient computation,
state synchronization, and engineering reliable software.

**LeetCode Knight · Global Rank 55 · 1,000+ Algorithmic Problems**

[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)
&nbsp;·&nbsp;
[Email](mailto:sqa270523@gmail.com)
&nbsp;·&nbsp;
[LeetCode](https://leetcode.com/u/BinaryBrilliance/)
&nbsp;·&nbsp;
[Codeforces](https://codeforces.com/profile/BinaryBrilliance8)
&nbsp;·&nbsp;
[Codolio](https://codolio.com/profile/BinaryBrilliance8)

**Open to Software Engineering Internships & 2027 New Graduate Opportunities**

[Experience](#01--engineering-experience) ·
[Projects](#02--selected-engineering-projects) ·
[Algorithms](#03--competitive-programming) ·
[Technical Skills](#04--technical-expertise) ·
[Education](#05--education--leadership) ·
[Activity](#06--engineering-activity)

</div>

---

## 01 / Engineering Experience

### Blackbucks Education — Software Development Engineer Intern

**May 2026 – July 2026**  
Backend Engineering · Full-Stack Development · Application Security

Contributed to the development of **Prescripto**, a healthcare
platform designed to support patient, physician, and administrative
workflows.

- Developed REST APIs and integrated application state across
  clinical workflows for a platform reported to handle
  **5,000+ daily patient records**.

- Secured **25+ API endpoints** through reusable role-based access
  control (RBAC) middleware and JWT-based authentication,
  enforcing authorization boundaries between user roles.

- Implemented Zod-based request validation to enforce API contracts
  and reject malformed payloads before downstream processing.

- Worked across backend services, database operations, frontend
  integration, and application development throughout an
  eight-week engineering cycle.

**Technology:** `TypeScript / JavaScript` · `Node.js` ·
`Express.js` · `React` · `MongoDB` · `JWT` · `Zod`

[Internship Credential ↗](https://drive.google.com/file/d/1YCTJ-v3SCWUBVmkgFTkMXTHglw_J8S7p/view?usp=sharing)

---

## 02 / Selected Engineering Projects

A selection of projects exploring real-time communication,
backend architecture, semantic retrieval, and applied machine learning.

### 01 — [Real-Time Collaborative Whiteboard](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)

**Real-Time Systems · Event-Driven Architecture · State Synchronization**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/whiteboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/whiteboard-light.svg">
  <img src="assets/whiteboard-dark.svg" alt="Real-time collaborative whiteboard architecture" width="100%">
</picture>

A multi-user collaborative drawing platform with persistent
workspace state and bidirectional WebSocket communication.

**Engineering highlights**

- Designed a modular architecture separating the web client,
  HTTP API, and WebSocket server within a Turborepo monorepo.

- Implemented room-scoped event broadcasting and incremental
  canvas updates to synchronize shared drawing state across clients.

- Developed a PostgreSQL persistence layer with indexed queries
  and board snapshots to support session recovery and reconnection.

- Centralized **40+ shared TypeScript interfaces** to maintain
  consistent data contracts across application boundaries.

| Engineering metric | Result |
| :--- | :--- |
| Concurrent users per room | **50+** |
| Snapshot query latency | **Under 50 ms** |
| Shared type contracts | **40+** |
| Communication protocol | WebSockets |

**Technical stack**

`TypeScript` · `Next.js` · `Node.js` · `WebSockets` ·
`PostgreSQL` · `Canvas API` · `Turborepo`

**[Explore Repository ↗](https://github.com/BinaryBrilliance8/Excalidraw-Style-Real-Time-Collaborative-Whiteboard)**

---

### 02 — [AI Resume ATS & Semantic Analysis Engine](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)

**Information Retrieval · NLP · Backend Engineering**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/ats-light.svg">
  <img src="assets/ats-dark.svg" alt="Semantic document analysis and ranking pipeline" width="100%">
</picture>

A semantic document analysis platform that evaluates candidate
profiles against job requirements using contextual embeddings,
structured information extraction, and LLM-assisted analysis.

**Engineering highlights**

- Implemented a semantic ranking pipeline using
  **384-dimensional MiniLM embeddings** and cosine similarity
  to evaluate candidate-role relevance beyond exact keyword matching.

- Designed modular backend components for document ingestion,
  information extraction, matching, scoring, and report generation.

- Integrated spaCy-based named entity recognition with
  LLM-assisted skill analysis to extract structured information
  from unstructured documents.

- Developed REST API endpoints, persistent analysis history,
  and downloadable PDF reports through a FastAPI and
  PostgreSQL-backed architecture.

| Engineering metric | Implementation |
| :--- | :--- |
| Embedding dimensionality | **384** |
| REST API endpoints | **7** |
| Document size support | **5 MB** |
| Semantic ranking | Cosine similarity |
| Embedding model | all-MiniLM-L6-v2 |

**Technical stack**

`Python` · `FastAPI` · `SentenceTransformers` · `spaCy` ·
`Groq` · `PostgreSQL` · `Supabase`

**[Explore Repository ↗](https://github.com/BinaryBrilliance8/AI-Resume-ATS-System)**

---

### 03 — [SnapClass: Multimodal Biometric Attendance](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)

**Applied Machine Learning · Computer Vision · Relational Data Modeling**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snapclass-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/snapclass-light.svg">
  <img src="assets/snapclass-dark.svg" alt="Multimodal biometric verification and attendance architecture" width="100%">
</picture>

A classroom attendance platform combining facial recognition,
speaker embeddings, and structured attendance management.

**Engineering highlights**

- Developed separate student and instructor interfaces for
  biometric enrollment, identity verification, attendance
  management, and instructor review.

- Integrated facial-encoding models and voice embeddings to
  provide alternative verification workflows when facial
  recognition is unavailable.

- Designed a normalized relational database schema covering
  students, instructors, subjects, enrollments, and
  attendance records.

- Supported multiple enrollment workflows through join codes,
  invitation links, and QR-based enrollment.

| Project metric | Result |
| :--- | :--- |
| Student cohort | **200+** |
| Verification modalities | Face and voice |
| Relational entities | **5** |
| Enrollment mechanisms | **3** |
| Recognition | **Best Project Award** |

**Technical stack**

`Python` · `dlib` · `OpenCV` · `Resemblyzer` ·
`Streamlit` · `PostgreSQL` · `Supabase`

**[Explore Repository ↗](https://github.com/BinaryBrilliance8/SnapClass-Ai_Attendance_System)**
&nbsp;·&nbsp;
**[Project Website ↗](https://snap-class-landing-page-alpha.vercel.app/)**

<sub>Project metrics are self-reported. Architecture illustrations
represent simplified system components and data flows.</sub>

---

## 03 / Competitive Programming

Algorithmic problem solving is a core part of my engineering practice,
with an emphasis on correctness, computational complexity,
and efficient implementation.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arena-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/arena-light.svg">
  <img src="assets/arena-dark.svg" alt="Competitive programming ratings and contest performance" width="100%">
</picture>

### 1,000+ Problems · 550+ Active Days · Global Rank 55

</div>

### Competitive Performance

| Platform | Rating | Division / Title | Best Selected Rank |
| :--- | ---: | :--- | ---: |
| [LeetCode](https://leetcode.com/u/BinaryBrilliance/) | **2011** | Knight | **55** |
| [Codeforces](https://codeforces.com/profile/BinaryBrilliance8) | **1556** | Specialist | **374** |
| [AtCoder](https://atcoder.jp/users/Bin_Brilliance8) | **1266** | Cyan | **296** |
| [CodeChef](https://www.codechef.com/users/bin_brilliance) | **1722** | 3-Star | **96** |

### Selected Contest Achievements

| Competition | Global Rank | Performance |
| :--- | ---: | :--- |
| LeetCode Weekly 525 | **55** | 4/4 in 22 minutes |
| LeetCode Weekly 523 | **102** | 4/4 in 24 minutes |
| LeetCode Weekly 524 | **408** | Global Top 500 |
| LeetCode Weekly 526 | **413** | Global Top 500 |
| CodeChef Starters 260 | **96** | Global Top 100 |
| CodeChef Starters 262 | **380** | Global Top 500 |
| AtCoder ABC 480 | **296** | Global Top 300 |
| Codeforces Round 1131 | **374** | Global Top 500 |
| Codeforces Round 1122 | **403** | Global Top 500 |

**Four consecutive global Top-500 finishes across LeetCode
Weekly Contests 523–526.**

### Algorithmic Foundations

- Data Structures & Algorithms
- Dynamic Programming & State Optimization
- Graph Algorithms & Tree Data Structures
- Greedy Algorithms & Combinatorial Problem Solving
- Computational Complexity Analysis
- Binary Search & Mathematical Algorithms

**[View Combined Competitive Programming Profile ↗](https://codolio.com/profile/BinaryBrilliance8)**

<sub>Ratings and contest results represent a portfolio snapshot.
Active days refer to algorithmic problem-solving activity.</sub>

---

## 04 / Technical Expertise

### Programming Languages

<img src="https://skillicons.dev/icons?i=cpp,c,java,py,ts,js,bash&theme=dark" alt="Programming languages" />

`C++` · `C` · `Java` · `Python` · `TypeScript` ·
`JavaScript` · `SQL` · `Bash`

### Backend Engineering & Application Architecture

<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,spring&theme=dark" alt="Backend engineering" />

`Node.js` · `Express.js` · `FastAPI` · `Spring Boot` ·
`REST APIs` · `WebSockets` · `JWT` · `RBAC` · `Zod`

### Databases & Infrastructure

<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,supabase,docker,aws,githubactions&theme=dark" alt="Databases and infrastructure" />

`PostgreSQL` · `MongoDB` · `Redis` · `Supabase` ·
`Docker` · `AWS` · `GitHub Actions` · `Turborepo`

### Frontend & Full-Stack Engineering

<img src="https://skillicons.dev/icons?i=react,nextjs,html,css&theme=dark" alt="Frontend engineering" />

`React` · `Next.js` · `HTML` · `CSS` ·
`Canvas API` · `Streamlit`

### Applied Machine Learning & Information Retrieval

<img src="https://skillicons.dev/icons?i=pytorch,py,opencv&theme=dark" alt="Applied machine learning" />

`PyTorch` · `Hugging Face` · `SentenceTransformers` ·
`spaCy` · `OpenCV` · `dlib` · `LangChain` ·
`Vector Embeddings` · `Semantic Search` · `RAG`

### Computer Science & Engineering Foundations

| Domain | Areas of Focus |
| :--- | :--- |
| Algorithms | Data structures, optimization, complexity analysis |
| Systems | Operating systems, networking, distributed computing |
| Software Design | OOP, SOLID principles, design patterns, HLD/LLD |
| Data Management | Relational modeling, indexing, transactions, caching |
| Application Security | Authentication, authorization, API validation |
| Architecture | Event-driven systems, modular services, API contracts |
| Mathematics | Linear algebra, discrete mathematics, optimization |

---

## 05 / Education & Leadership

### Kakatiya Institute of Technology & Science, Warangal

**Bachelor of Technology — Information Technology**  
2023 – 2027

| Academic achievement | Result |
| :--- | :--- |
| Cumulative GPA | **9.30 / 10.00** |
| Semester batch rank | **1st — IV & VI Semesters** |
| IV Semester GPA | **9.80 / 10.00** |
| VI Semester GPA | **9.60 / 10.00** |
| Project recognition | **Best Project Award — SnapClass** |

**Academic focus:** Algorithms, operating systems,
computer networks, distributed computing, database systems,
object-oriented design, and mathematical optimization.

### Technical Leadership

**Student Coordinator — Training & Placement Cell**

- Mentored **150+ students** in algorithmic problem solving,
  complexity analysis, and technical interview preparation.

- Conducted **25+ mock technical interviews** covering
  data structures, algorithms, and software design.

**Core Member — Technical Club**

- Led hands-on engineering workshops for **80+ students**
  across application development, algorithms, and applied AI.

- Supported peer learning through technical discussions,
  implementation exercises, and project-oriented workshops.

### Additional Computer Science Education

- **HarvardX CS50x** — Introduction to Computer Science
- **HarvardX CS50AI** — Introduction to Artificial Intelligence with Python

[Academic & Technical Credentials ↗](https://drive.google.com/drive/folders/1PRuR5cP9Lfri0etSg6L-p3t67krs0BEA?usp=sharing)

---

## 06 / Engineering Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <source media="(prefers-color-scheme: light)" srcset="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_light&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true">
  <img src="https://yourinsights.vercel.app/api/insight?username=BinaryBrilliance8&amp;theme=github_dark&amp;profile=false&amp;header=false&amp;summary=true&amp;stats=true&amp;languages=true&amp;streak=true&amp;graph=true" alt="GitHub engineering activity and contribution history" width="100%">
</picture>

[Repositories ↗](https://github.com/BinaryBrilliance8?tab=repositories)
&nbsp;·&nbsp;
[Contribution History ↗](https://github.com/BinaryBrilliance8#contribution-graph)
&nbsp;·&nbsp;
[Starred Projects ↗](https://github.com/BinaryBrilliance8?tab=stars)

</div>

<sub>Dynamic contribution data provided by
<a href="https://github.com/nishatrhythm/GitHub-Insights">GitHub Insights</a>.
Repository language distribution reflects repository composition,
not individual language proficiency.</sub>

---

<div align="center">

### Engineering Philosophy

**Correctness before optimization.**  
**Clarity before complexity.**  
**Evidence before assumptions.**

I am interested in engineering problems that demand strong
computer science fundamentals, thoughtful system design,
and disciplined implementation.

Open to software engineering opportunities, technical
collaborations, and discussions on systems and algorithms.

[LinkedIn](https://www.linkedin.com/in/syed-qadeer-ahmed/)
&nbsp;·&nbsp;
[Email](mailto:sqa270523@gmail.com)
&nbsp;·&nbsp;
[LeetCode](https://leetcode.com/u/BinaryBrilliance/)
&nbsp;·&nbsp;
[Codeforces](https://codeforces.com/profile/BinaryBrilliance8)
&nbsp;·&nbsp;
[AtCoder](https://atcoder.jp/users/Bin_Brilliance8)
&nbsp;·&nbsp;
[CodeChef](https://www.codechef.com/users/bin_brilliance)
&nbsp;·&nbsp;
[Codolio](https://codolio.com/profile/BinaryBrilliance8)

**Syed Qadeer Ahmed · Software Engineering · Class of 2027**

</div>
