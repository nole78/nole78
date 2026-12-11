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

*Nov 2026 – Dec 2026 · 3-week internship*

In a team of two, built **Fortran2Cpp**, a tool that translates a subset of Fortran 90 into readable C++20 and checks that the translation behaves exactly like the gfortran build. Released as v1.1.0, installable as a .NET tool and Claude Code plugin.

- Owned the back end: C++ code generation, a header-only C++20 runtime (1-based column-major arrays, fixed-length strings, list-directed I/O), and verification
- Verification pipeline that compiles the original and the translation, runs both on the same inputs, and compares output, exit codes, and `STOP` messages
- Optional local AI (Ollama) that suggests readable names; suggestions are applied through the symbol table and re-verified, so the model can never change program logic
- CLI, release workflow, and a Claude Code plugin that lets agents use the tool

**Stack:** C#, .NET 10, ANTLR, C++20, gfortran, Ollama, xUnit, GitHub Actions

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/fortran-to-cpp)

## Featured Projects

### DORAi — AI-Assisted DORA Compliance Platform

Built by a team of four at **LauzHack 2026 (EPFL Hackathon)**: a self-hosted platform that keeps a financial entity's DORA Register of Information in sync with its real Azure and AWS cloud, using AI to classify resources and explain findings with citations from the regulation.

**My part: the AI and RAG layer**

- Structure-aware ingestion of the DORA regulation, so every citation points to a real article
- Embeddings in PostgreSQL with pgvector, idempotent ingestion, nearest-neighbour search over an HNSW index
- Grounded AI services with validated JSON replies: no matching evidence means no model call
- Offline fake models, so the whole pipeline is tested without an API key

**Stack:** Kotlin, Ktor, Koog, OpenAI, PostgreSQL, pgvector, Compose Multiplatform

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/DORAi)  
[![Website & Download](https://img.shields.io/badge/Website%20%26%20Download-000000?style=flat-square&logo=vercel&logoColor=white)](https://dorai-tau.vercel.app)

### Turn-Based RPG — Full-Stack Game

A playable turn-based RPG prototype for the **Nordeus Challenge 2026**, built with Unity and ASP.NET Core.

- Server-authoritative combat; the client rebuilds battles from domain events
- Encounter map, move loadouts, XP progression, and save/load

**Stack:** Unity, C#, ASP.NET Core, .NET 8, REST APIs, ScriptableObject architecture

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/nordeus-rpg)
[![Gameplay Demo](https://img.shields.io/badge/Gameplay%20Demo-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/XRCgYCd0nDU)

### Esports Tournament Platform

A distributed platform for esports teams, tournaments, and matches, built by a team of four students.

- Automated bracket generation, JWT auth, role-based access, and audit logging
- Custom Node.js load balancer with health checks and four routing strategies, in front of multiple backend instances on Render
- Layered architecture with DI, Repository and Result patterns

**Stack:** React, TypeScript, Vite, Node.js, Express, MySQL, Docker, Render, Vercel

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/esports-tournament-platform)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://odp-c2-s-tim-01.vercel.app)

### Security Lab — Interactive Laboratory Platform

A modular monolith built by 120+ students for the Fundamentals of Information Security course. I work on the identity module.

- TOTP multi-factor authentication with lockout and replay protection, covered by unit and PostgreSQL integration tests
- Refactoring the identity module into clear layers and reviewing other contributors' pull requests

**Stack:** C#, ASP.NET Core (.NET 10), EF Core, PostgreSQL, React, TypeScript, NUnit, Moq

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nole78/security-lab)

### Hack2On — Electricity Analytics Platform

A hackathon project for detecting non-technical losses and monitoring outages on a large electricity dataset.

- Loss analytics, feeder anomaly scoring, and an interactive grid map with real-time and historical outages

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

- Working on the identity module of Security Lab
- Next: returning to the Esports Tournament Platform to expand its tests, improve client-side caching, and add Redis

## Contact

- **Email:** [daki.nole@gmail.com](mailto:daki.nole@gmail.com)
- **LinkedIn:** [linkedin.com/in/novakovic-david](https://linkedin.com/in/novakovic-david)
- **GitHub:** [github.com/nole78](https://github.com/nole78)
