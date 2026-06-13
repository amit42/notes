# Master Index

Personal notes across 9 CS topics. Each tome has its own `00_Index.md` with chapter-level navigation.

## The tomes

| Tome | Files | Words | Focus |
|---|---:|---:|---|
| [**DevOps**](./DevOps/00_Index.md) | 60 | 91,626 | Cloud fundamentals, Docker, Kubernetes, AWS, serverless, CI/CD, GitOps, SSH, well-architected |
| [**Cpp**](./Cpp/00_Index.md) | 53 | 75,434 | Modern C++ — fundamentals → C++20, concurrency, embedded, competitive programming, DSA-from-scratch |
| [**System_Design**](./System_Design/00_Index.md) | 44 | 65,741 | SDI framework + distributed systems theory + case studies + patterns/anti-patterns |
| [**Backend**](./Backend/00_Index.md) | 44 | 61,111 | Web fundamentals → networking → architecture → microservices → web security + micro frontends + mobile |
| [**Low_Level_Design**](./Low_Level_Design/00_Index.md) | 36 | 57,847 | OOD process, SOLID, the 23 GoF design patterns, UML, case studies (Parking, ATM, Hotel, Elevator, Amazon, Facebook, …) |
| [**Databases**](./Databases/00_Index.md) | 39 | 41,550 | SQL, NoSQL, transactions, replication, sharding + MEAN-stack tutorial |
| [**Golang**](./Golang/00_Index.md) | 26 | 29,301 | Go language — foundations through advanced concurrency + web/networking ecosystem |
| [**Java**](./Java/00_Index.md) | 16 | 24,039 | Java concurrency (threads, locks, JMM) + named interview problems + Kubernetes operations |
| [**Behavioral_Interview**](./Behavioral_Interview/00_Index.md) | 33 | 16,656 | Behavioral / cultural interview prep — STAR, story bank, body language |

---

## Reading paths

### Senior software engineering interview prep (3-4 weeks)

1. **Week 1 — Foundations**:
   - [Backend chapters 1-2](./Backend/00_Index.md) (web + networking)
   - [Databases](./Databases/00_Index.md) chapters 1-3 (SQL + indexing + transactions)
2. **Week 2 — Distributed / Scale**:
   - [Backend](./Backend/00_Index.md) chapter 3
   - [System_Design](./System_Design/00_Index.md) foundations + building blocks + theory
   - [Databases](./Databases/00_Index.md) chapters 4-5
3. **Week 3 — Language depth + LLD**:
   - Pick a language tome ([C++](./Cpp/00_Index.md), [Java](./Java/00_Index.md), [Golang](./Golang/00_Index.md))
   - [Low_Level_Design](./Low_Level_Design/00_Index.md) (principles → design patterns → OOD process → case studies)
4. **Week 4 — Practice + behavioral**:
   - [System_Design](./System_Design/00_Index.md) case studies
   - [Behavioral_Interview](./Behavioral_Interview/00_Index.md)
   - Mock interviews

### Backend engineer building a new service

1. [Backend](./Backend/00_Index.md) — full read
2. [Databases](./Databases/00_Index.md) — chapters 1-4
3. [Java](./Java/00_Index.md) or [Golang](./Golang/00_Index.md) — your stack
4. [DevOps](./DevOps/00_Index.md) — containers + K8s + your cloud
5. [System_Design](./System_Design/00_Index.md) — reliability + operations chapters

### Modern C++

1. [Cpp](./Cpp/00_Index.md) — chapters 1-3 (foundations + functions + OOP)
2. [Cpp](./Cpp/00_Index.md) — chapter 6 (Modern C++)
3. [Cpp](./Cpp/00_Index.md) — chapter 5 (STL) and 4 (Templates)
4. [Cpp](./Cpp/00_Index.md) — chapter 7 (Concurrency)
5. [Cpp](./Cpp/00_Index.md) — chapter 10 (Cross-cutting: testing, builds, style)
6. (Optional) chapters 8 (Embedded), 9 (Competitive programming)

### SRE / DevOps

1. [DevOps](./DevOps/00_Index.md) — full read
2. [Java](./Java/00_Index.md) chapter 4 (K8s operations)
3. [Backend](./Backend/00_Index.md) chapter 3 + chapter 4
4. [System_Design](./System_Design/00_Index.md) — reliability chapters
5. [Databases](./Databases/00_Index.md) — replication chapters

### System design interview tomorrow

1. [System_Design](./System_Design/00_Index.md) — Foundations + Building Blocks
2. [System_Design](./System_Design/00_Index.md) — Case Studies
3. [Backend](./Backend/00_Index.md) chapter 3 + chapter 4
4. [Databases](./Databases/00_Index.md) chapter 4
5. (Skim) [Behavioral_Interview](./Behavioral_Interview/00_Index.md) — STAR + asking questions

### LLD / OOD interview tomorrow

1. [Low_Level_Design](./Low_Level_Design/00_Index.md) — Principles + OOD Process
2. [Low_Level_Design](./Low_Level_Design/00_Index.md) — 3-4 case studies
3. [LLD — Design Patterns](./Low_Level_Design/02_Design_Patterns/00_Index.md) — Creational + Behavioral patterns
4. [Cpp](./Cpp/00_Index.md) chapter 3 (OOP) or [Java](./Java/00_Index.md)

### Behavioral round

1. [Behavioral_Interview](./Behavioral_Interview/00_Index.md) — full read
2. Build a story bank (10 STARs)
3. Practice out loud on video

---

## Cross-tome topic map

| Topic | Primary | Also in |
|---|---|---|
| CAP theorem | [Backend 3.9](./Backend/03_Architecture_Scalability/09-cap-and-consistency.md) | System_Design, Databases |
| Load balancing | [Backend 3.4](./Backend/03_Architecture_Scalability/04-load-balancing.md) | System_Design, DevOps |
| Caching | [Backend 3.5](./Backend/03_Architecture_Scalability/05-caching.md) | System_Design, Databases |
| Kubernetes | [Java chapter 4](./Java/04_Kubernetes_Operations/01-pod-autoscaling.md) | Backend 4.8, DevOps |
| Microservices | [Backend chapter 4](./Backend/04_Microservices/01-microservices-overview.md) | DevOps, System_Design |
| GoF design patterns | [LLD ch.2 — Design Patterns](./Low_Level_Design/02_Design_Patterns/00_Index.md) | |
| SOLID | [LLD — Design Patterns 01](./Low_Level_Design/02_Design_Patterns/01-introduction-and-principles.md) | LLD ch.1 Principles |
| RAII | [Cpp 3.2](./Cpp/03_OOP/02-raii.md) | Cpp throughout |
| Move semantics | [Cpp 6.2](./Cpp/06_Modern_Cpp/02-move-semantics.md) | Cpp throughout |
| Concurrency primitives | [Cpp 7](./Cpp/07_Concurrency/01-threads.md), [Java 1-3](./Java/00_Index.md), [Golang 6](./Golang/06_Concurrency/01-concurrency-fundamentals.md) | |
| Docker | [DevOps chapter 2](./DevOps/00_Index.md) | Backend 4.8 |
| HTTPS / TLS | [Backend 5.2](./Backend/05_Web_Security/02-http-https-encryption.md) | DevOps |
| OAuth / JWT | [Backend 5.4](./Backend/05_Web_Security/04-cookies-and-session-security.md) | |
| OWASP Top 10 | [Backend 5.5](./Backend/05_Web_Security/05-common-vulnerabilities.md) | |
| SQL vs NoSQL | [Databases](./Databases/00_Index.md) | System_Design |
| Sharding | [Databases](./Databases/00_Index.md) | System_Design, Backend 3 |
| STAR technique | [Behavioral 08-09](./Behavioral_Interview/08-star-technique.md) | |

---

## Conventions

- Each tome: `00_Index.md` (TOC).
- Chapters organised by topic.
- Each chapter: TL;DR intro, body, common pitfalls, summary table, "Next:" pointer.
- 2026 best practices throughout; "default to X" / "when NOT to use Y" sections.
- ASCII diagrams; no images.
- Cross-tome links use relative paths.
