<div align="center">

# David Novakovic

**Backend Engineer · Full-Stack Developer · Software Engineering Student**

[![GitHub](https://img.shields.io/badge/GitHub-nole78-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nole78)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Novakovic%20David-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/novakovic-david)
[![Email](https://img.shields.io/badge/Email-Contact%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:daki.nole@gmail.com)

</div>

## Profile

Fourth-year Applied Software Engineering student at the Faculty of Technical Sciences, University of Novi Sad, with a GPA of **9.90/10**. I focus on backend engineering, distributed systems, full-stack web applications, and game backend architecture.

I enjoy designing maintainable systems, working with layered and clean architecture, and turning complex domain requirements into reliable software. I have experience collaborating in Agile/Scrum teams using GitHub and Jira.

## Technical Skills

### Languages

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### Backend and Systems

![.NET](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20APIs-02569B?style=flat-square&logo=swagger&logoColor=white)

### Frontend and Game Development

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

### Data, Infrastructure, and Workflow

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgresSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![Microsoft SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

## Experience

### Software Engineering Intern, Schneider Electric

*Nov 2026 – Dec 2026 (3-week internship)*

Part of a two-person team building a Fortran-to-C++ migration tool with C# (.NET 10) and C++20.

- Responsible for the back end of the tool: C++ code generation, the runtime library, and verification
- Built a verification pipeline that compiles the original and the translated program, runs both on the same inputs, and compares output, exit codes, and stop messages
- Developed a header-only C++20 runtime library that preserves Fortran behavior: 1-based column-major arrays, fixed-length strings, and list-directed input and output

## Featured Projects

### DORAi — AI-Assisted DORA Compliance Platform

A self-hosted platform built by a team of four at **LauzHack 2026 (EPFL Hackathon)** that keeps a financial entity's DORA Register of Information in sync with its real Azure and AWS cloud. It scans cloud resources and Terraform plans, checks them against the register with fixed rules, and uses AI to classify resources and explain findings, always with a citation from the regulation.

**My part: the AI and RAG layer**

- Ingestion of the DORA regulation PDFs with Apache PDFBox, chunked by document structure (recitals, article paragraphs, annex template columns, service types) so every citation points to a real article
- Embeddings with `text-embedding-3-small` stored in PostgreSQL with pgvector, searched by nearest-neighbour cosine similarity over an HNSW index
- Idempotent ingestion: chunks hashed with the model id, synced in batches, stale vectors removed
- Chat and embedding model calls through Koog, with structured JSON replies validated against the retrieved evidence and a single retry on bad output
- First prototyped in C# with Microsoft.Extensions.AI, then ported to Kotlin and Koog so the AI layer fits the Kotlin Multiplatform codebase
- Grounded AI services: resource classifier, business function suggester, finding explainer, and report drafter; no matching evidence means no model call and no made-up answer
- Offline fake embedder and chat model so the whole pipeline runs and is tested without an API key

**Stack:** Kotlin, Ktor, Koog, OpenAI, PostgreSQL, pgvector, Apache PDFBox, Compose Multiplatform

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/DORAi)  
[![Website & Download](https://img.shields.io/badge/Website%20%26%20Download-000000?style=flat-square&logo=vercel&logoColor=white)](https://dorai-tau.vercel.app)
### Turn-Based RPG — Full-Stack Game

A playable turn-based RPG prototype developed for the **Nordeus Challenge 2026**, built with Unity and ASP.NET Core. The backend is authoritative for combat resolution, while the client reconstructs battles from domain events.

**Highlights**

- Server-authoritative turn-based combat
- Event-driven battle reconstruction for damage, healing, and status effects
- Five-node encounter map with replayable fights
- Move learning and loadout management
- XP-based progression and stat scaling
- Single-slot save and load system
- Modular client architecture built around `GameManager`, `BattleManager`, and `ApiClient`

**Stack:** Unity, C#, ASP.NET Core, .NET 8, REST APIs, ScriptableObject architecture

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/nordeus-rpg)
[![Gameplay Demo](https://img.shields.io/badge/Gameplay%20Demo-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/XRCgYCd0nDU)

### Esports Tournament Platform

A distributed full-stack platform developed by a team of four students for managing esports teams, tournaments, matches, and player participation.

The system includes a React client, a layered Express API, a MySQL data layer, and a custom Node.js load balancer. Production traffic is routed through the load balancer to multiple backend instances deployed across Render and Railway.

**Highlights**

- Tournament, team, lineup, and player management
- Automated bracket generation and match progression
- JWT authentication and role-based authorization
- Audit logging and administrative dashboards
- Custom load balancer with health monitoring
- Weighted Round Robin, Round Robin, Least Connections, and IP Hash strategies
- Layered architecture, Dependency Injection, Repository Pattern, Result Pattern, and SOLID principles
- N+1 query reduction through bulk retrieval operations

**Stack:** React, TypeScript, Vite, Node.js, Express, MySQL, Docker, Render, Railway, Vercel

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/esports-tournament-platform)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://odp-c2-s-tim-01.vercel.app)

### Security Lab — Interactive Laboratory Platform

A modular monolith built by 120+ students as a shared project for the Fundamentals of Information Security course. I work on the identity module.

**My part**

- TOTP multi-factor authentication: enrollment, verification, lockout, and replay protection
- Unit and PostgreSQL integration tests for MFA, including race conditions between parallel requests
- Refactoring of the identity module into clear layers
- Reviews of pull requests from other contributors, and the AGENTS.md rules on code structure and testing

**Stack:** C#, ASP.NET Core (.NET 10), EF Core, PostgreSQL, React, TypeScript, NUnit, Moq

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/owlCoder/security-lab)

### Hack2On — Electricity Analytics Platform

A hackathon project for detecting non-technical losses, analyzing electricity consumption, and monitoring grid outages over a large-scale dataset.

**Highlights**

- Non-technical loss analytics and top-offender detection
- Feeder anomaly scoring and classification
- Interactive power-grid visualization
- Real-time and historical outage tracking
- Data-driven dashboards backed by optimized queries

**Stack:** Next.js, React, TypeScript, Tailwind CSS, Leaflet, ASP.NET Core Web API, Dapper, SQL Server

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/electricity-ntl-detection)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://ntl-detection-system-iota.vercel.app)

### Winery Management System

A team-based .NET application featuring role-based authentication, XML-based persistence, layered architecture, and SOLID-oriented development practices.

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/ers_T02_tim04)

## Engineering Interests

- Distributed systems and service reliability
- Backend and game server architecture
- Scalable API design
- Clean and layered architecture
- Event-driven systems
- Performance optimization and database design
- System design and cloud deployment

## Current Focus

- Building the C++ code generator for the Fortran-to-C++ migration tool at Schneider Electric
- Working on the identity module of Security Lab
- Next: returning to the Esports Tournament Platform to expand its tests, improve client-side caching, and add Redis

## Contact

- **Email:** [daki.nole@gmail.com](mailto:daki.nole@gmail.com)
- **LinkedIn:** [linkedin.com/in/novakovic-david](https://linkedin.com/in/novakovic-david)
- **GitHub:** [github.com/nole78](https://github.com/nole78)
