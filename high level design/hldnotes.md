# System Design (HLD) — Complete Master Notes

> **Sources Combined:**
> 1. Full 9h 33m+ transcript ([hld.txt](file:///c:/Users/prash/Desktop/placement%20prep/hld.txt)) — all **62 chapters** (`00:00:00` – `09:33:23`).
> 2. [System Design - Complete Notes (60 Topics).md](file:///c:/Users/prash/Desktop/placement%20prep/System%20Design%20-%20Complete%20Notes%20(60%20Topics).md) — merged all technical clarifications, engineering corrections, formulas, pseudocode, and the Interview Quick-Revision Appendix.
>
> **How each topic is structured:** Concept & Intuition -> Real-World Analogies & Examples -> How It Works (Step-by-Step + Diagrams/Code) -> Trade-Offs & Pitfalls -> Interview Tips.

---

## Master Table of Contents

- **Module 1: System Design & Architecture Fundamentals**
  - **1.** [00:00:00 — What is System Design?](#1-what-is-system-design-000000)
  - **2.** [00:03:32 — HLD vs LLD](#2-hld-vs-lld-000332)
  - **3.** [00:27:07 — Functional and Non-Functional Requirements](#3-functional-and-non-functional-requirements-002707)
  - **4.** [00:40:27 — Client-Server Architecture](#4-client-server-architecture-004027)
  - **5.** [00:54:24 — Monolith vs Microservices](#5-monolith-vs-microservices-005424)
- **Module 2: Internet, Networking & API Communication Protocols**
  - **6.** [01:13:05 — How Internet Works?](#6-how-internet-works-011305)
  - **7.** [01:16:08 — What is DNS?](#7-what-is-dns-011608)
  - **8.** [01:31:42 — HTTP vs HTTPS](#8-http-vs-https-013142)
  - **9.** [01:51:57 — REST API](#9-rest-api-015157)
  - **10.** [02:08:40 — WebSockets](#10-websockets-020840)
  - **11.** [02:21:36 — gRPC](#11-grpc-022136)
  - **12.** [02:31:56 — GraphQL](#12-graphql-023156)
- **Module 3: Scalability, Traffic Routing & Infrastructure**
  - **13.** [02:41:55 — Scaling (Vertical vs Horizontal)](#13-scaling-024155)
  - **14.** [02:57:12 — Stateful vs Stateless Server](#14-stateful-vs-stateless-server-025712)
  - **15.** [03:10:19 — Load Balancer](#15-load-balancer-031019)
  - **16.** [03:37:35 — Forward and Reverse Proxy](#16-forward-and-reverse-proxy-033735)
  - **17.** [03:48:39 — API Gateway](#17-api-gateway-034839)
  - **18.** [04:03:32 — Service Discovery](#18-service-discovery-040332)
  - **19.** [04:10:27 — Auto Scaling](#19-auto-scaling-041027)
- **Module 4: Databases, Replication, Sharding & Transactions**
  - **20.** [04:24:34 — SQL vs NoSQL](#20-sql-vs-nosql-042434)
  - **21.** [04:42:11 — Database Indexing](#21-database-indexing-044211)
  - **22.** [04:52:53 — Database Sharding](#22-database-sharding-045253)
  - **23.** [05:05:05 — Database Replication](#23-database-replication-050505)
  - **24.** [05:17:50 — Read Replica](#24-read-replica-051750)
  - **25.** [05:33:56 — Database Partitioning](#25-database-partitioning-053356)
  - **26.** [05:49:08 — CAP Theorem](#26-cap-theorem-054908)
  - **27.** [06:03:24 — DB Transactions](#27-db-transactions-060324)
  - **28.** [06:14:13 — ACID Properties](#28-acid-properties-061413)
  - **29.** [06:25:30 — Isolation Levels](#29-isolation-levels-062530)
  - **30.** [06:40:44 — MVCC (Multi-Version Concurrency Control)](#30-mvcc-multi-version-concurrency-control-064044)
  - **31.** [06:51:43 — Database Locking](#31-database-locking-065143)
- **Module 5: Caching, CDN & Edge Computing**
  - **32.** [07:00:54 — Caching](#32-caching-070054)
  - **33.** [07:04:15 — Redis Cache](#33-redis-cache-070415)
  - **34.** [07:08:53 — Cache Aside](#34-cache-aside-070853)
  - **35.** [07:13:22 — Write Through and Write Back](#35-write-through-and-write-back-071322)
  - **36.** [07:17:54 — Cache Stampede](#36-cache-stampede-071754)
  - **37.** [07:25:42 — Cache Eviction](#37-cache-eviction-072542)
  - **38.** [07:30:46 — CDN (Content Delivery Network)](#38-cdn-content-delivery-network-073046)
  - **39.** [07:35:59 — Edge Computing](#39-edge-computing-073559)
- **Module 6: Messaging, Distributed Coordination & Consistency**
  - **40.** [07:39:36 — Message Queue](#40-message-queue-073936)
  - **41.** [07:44:50 — YouTube Video Upload Message Queue](#41-youtube-video-upload-message-queue-074450)
  - **42.** [07:51:30 — Kafka vs RabbitMQ](#42-kafka-vs-rabbitmq-075130)
  - **43.** [07:56:16 — DLQ (Dead Letter Queue)](#43-dlq-dead-letter-queue-075616)
  - **44.** [08:00:14 — Consistent Hashing](#44-consistent-hashing-080014)
  - **45.** [08:04:46 — Distributed Lock](#45-distributed-lock-080446)
  - **46.** [08:09:07 — Two Phase Commit (2PC)](#46-two-phase-commit-2pc-080907)
  - **47.** [08:12:43 — Saga Pattern](#47-saga-pattern-081243)
- **Module 7: System Reliability & Resilience Patterns**
  - **48.** [08:16:56 — Rate Limiter](#48-rate-limiter-081656)
  - **49.** [08:22:43 — Rate Limiter Algorithms](#49-rate-limiter-algorithms-082243)
  - **50.** [08:29:09 — Circuit Breaker](#50-circuit-breaker-082909)
  - **51.** [08:34:01 — Retry Pattern](#51-retry-pattern-083401)
  - **52.** [08:39:09 — Exponential Backoff](#52-exponential-backoff-083909)
  - **53.** [08:43:59 — Idempotency](#53-idempotency-084359)
- **Module 8: Search Engines, AI/Vector Systems & Observability**
  - **54.** [08:49:13 — Elastic Search](#54-elastic-search-084913)
  - **55.** [08:54:53 — Full Text Search](#55-full-text-search-085453)
  - **56.** [09:00:28 — Inverted Index](#56-inverted-index-090028)
  - **57.** [09:06:46 — Vector Database](#57-vector-database-090646)
  - **58.** [09:11:37 — What is RAG?](#58-what-is-rag-091137)
  - **59.** [09:18:04 — Semantic Search](#59-semantic-search-091804)
  - **60.** [09:24:06 — Logging](#60-logging-092406)
  - **61.** [09:29:14 — Monitoring](#61-monitoring-092914)
  - **62.** [09:33:23 — Metrics](#62-metrics-093323)
- **Appendix: Quick Revision & Interview Cheat Sheet**
  - [Master Production Architecture](#master-production-architecture)
  - [How to Answer a Design X Interview Question](#how-to-answer-a-design-x-interview-question)
  - [Rapid-Fire One-Line Interview Answers](#rapid-fire-one-line-interview-answers)
  - [Common Interview Pitfalls](#common-interview-pitfalls)

---

# Module 1: System Design & Architecture Fundamentals

## 1. What is System Design? (`00:00:00`)

### Why System Design Matters
- In interviews at product-based companies (**Amazon, Google, Uber, Flipkart, Facebook**, etc.), interviewers ask open-ended prompts such as:
  - *"Design Instagram"*
  - *"Design WhatsApp"*
  - *"How will you design YouTube?"*
- They are **not** testing syntax or DSA coding speed; they are testing **how you think at scale**:
  - How do you design for **millions of users**?
  - How do you prevent **servers from crashing**?
  - How do you **design databases**?
  - How do you build **scalable, reliable applications**?
- On the job as a software engineer, you make these architectural decisions daily. Therefore, **System Design is mandatory, not optional** — and High-Level Design (HLD) is frequently asked even for freshers.

### Analogy: The College Notes App Going Viral
- **College Project Scale (~20 users):** Frontend + Backend + 1 Database -> works smoothly.
- **Viral Scale (Millions of users overnight):** Traffic explodes and non-coding questions appear:
  1. Can one server handle everything?
  2. Will the database survive?
  3. Will every user get the same speed?
  4. What happens if the server crashes?
- These are **System Design** questions, not coding questions.

### Definition & Core Architectural Decisions
**System Design** means designing a software architecture that is **fast, reliable, scalable, and maintainable**, capable of handling **millions of users**. Instead of only writing feature code, you decide:
- How many **servers** are needed?
- Which **database** fits and where is data stored?
- How should **traffic** be divided?
- When should **caching** be used?
- Where should a **load balancer** sit?
- What is the fallback if **one server fails** (avoiding total system downtime)?

### Real-World System Design Examples
| Product | System Design Challenge |
| :--- | :--- |
| **Instagram** | When a photo or reel is uploaded, how does it reach users globally without lag? |
| **Netflix** | How do movies play smoothly without constant buffering? |
| **Google Maps** | How is live traffic computed and displayed accurately? |
| **Swiggy** | How does a delivery partner's live GPS location keep updating in real time? |

- **Key Mindset:** Knowing only coding lets you build *features*; knowing System Design lets you build **entire products** made of many interacting features.

---

## 2. HLD vs LLD (`00:03:32`)

### High-Level Design (HLD)
- Defines the **overall architecture** (bird's-eye / abstract view) of a software system.
- Focuses on **how major components interact** and how the system satisfies core non-functional goals:
  1. **Scalability:** Growing smoothly from 10 users (1 server) to millions (adding servers via **Horizontal** or **Vertical Scaling**).
  2. **Availability:** Minimizing downtime using Load Balancers, Auto Scaling Groups, and redundancy.
  3. **Reliability:** Operating dependably under stress or partial failure.
  4. **Performance:** Speeding up responses (e.g., caching celebrity/politician profiles so repeated reads don't hit the DB).
- **Elements Included:** Client-Server architecture (Frontend + Backend), API Gateway, Monolith vs. Microservices (loose vs. tight coupling), Load Balancers, CDN, Caching (Redis), Message Queues (Kafka), Database Replication & Sharding, Scalability & Fault Tolerance.
- **Output:** A **System Blueprint**.

### Low-Level Design (LLD)
- Defines **module-level implementation details** — specifically **how to write the code**:
  - **Class Diagrams:** Classes, attributes, getters/setters (e.g., creating a Java Spring Boot table schema starts with a class and getter/setter methods).
  - **OOP Concepts**, **Database Schemas** (fields, types, constraints), **Business Logic**, **API Design** (endpoints, query params, path/URL params), **Error/Exception Handling**, **Validation Rules** (e.g., blocking `age < 18`), **DSA optimizations**, and **Object/Table Relationships** (`1:1`, `1:N`, `M:N`).
- **Output:** A **Code Blueprint** (clean, maintainable, reusable, extensible code).

### HLD vs LLD Comparison Table
| Feature | High-Level Design (HLD) | Low-Level Design (LLD) |
| :--- | :--- | :--- |
| **Full Form** | High-Level Design | Low-Level Design |
| **Focus** | Overall system architecture | Module-level implementation (coding details) |
| **Answers** | **What** to build | **How** to build (functions, DSA, code logic) |
| **Abstraction** | Abstract (bird's-eye view) | Detailed (deep-dive) |
| **Scope** | Entire system | Individual components / modules |
| **Audience** | Architects & Senior Engineers | Developers (Frontend, Backend, Full-Stack) |
| **Main Elements** | Services, DBs, Cache, Load Balancer, CDN, Queues | Classes, Objects, Methods, APIs, Schemas |
| **Diagrams** | System Architecture Diagrams | UML, Class Diagrams, ER Diagrams |
| **Database** | Database selection (**SQL vs NoSQL**) | Table schemas, field types, & relationships |
| **Scalability** | Core focus (load balancers, scaling groups) | Not handled in code (handled via cloud/AWS Console) |
| **Design Patterns** | Rarely used | Frequently used (Repository, Service Layer, Factory, DTO) |
| **Output** | System Blueprint | Code Blueprint |

> **Why Developers Must Learn HLD:** Even though developers write LLD daily, HLD is vital for interviews and for making smart backend decisions (such as caching hot data in Redis instead of hammering the DB).

### Example: Designing Instagram (HLD vs LLD)

#### HLD View ("Entire System Architecture")
![instagram_hld](image.png)
```mermaid
flowchart TD
    Clients["Clients (Mobile / Tablet / Desktop / Laptop)"] --> LB["Load Balancer (Distributes Traffic)"]
    LB --> GW["API Gateway (Auth: Google / Facebook / GitHub)"]
    GW --> Auth["Auth Service"]
    GW --> User["User Service"]
    GW --> Feed["Feed Service"]
    GW --> Post["Post Service"]
    GW --> Notif["Notification Service"]
    Feed --> Redis["Redis Cache (Hot Data & Profiles)"]
    Post --> Obj["Object Storage + CDN (Edge Delivery)"]
    User --> DB[("MySQL Database")]
    Post --> MQ["Kafka / Message Queue"]
```
- **CDN Distance Example (US vs India):** If a user in the US uploads a video and a user in India watches it, fetching from US servers causes high latency. A **CDN** serves the video from a nearby Indian edge location for fast playback.

#### LLD View ("Inside the Post Service")
![insta-lld](image-1.png)
- Interview question *"How will the Post Service be implemented?"* is an **LLD** question:
  1. **Classes & Fields:** `User` (`userId: Long`, `name: String`, `username: String`, `email: String`), `Post`, `Comment`, `Like`.
  2. **Methods:** `createPost(body)`, `deletePost()`, `updatePost()`, `likePost()`, `addComment()`.
  3. **ER Relationships:** `1:1`, `1:N`, `M:N` foreign keys across `User`, `Post`, `Comment`, `Like`.
  4. **Endpoints:** `POST /v1/posts`, `GET /v1/posts`, `GET /v1/posts/:id` (path params).
  5. **Validations & Patterns:** Age/input checks, **Repository, Service Layer, Factory, DTO** patterns, and **Exception Handling**.

### When to Use HLD vs LLD
- **Use HLD when:** Planning initial architecture, deciding Monolith vs. Microservices, scaling, designing Cloud Architecture (**AWS, Azure, GCP**), ensuring high availability, or running architecture reviews.
- **Use LLD when:** Developing new features, doing code reviews, building APIs, designing modules, or modeling database schemas.

### Analogy: Building a Shopping Mall
![shopping-mall](image-2.png)
| Perspective | Shopping Mall Decisions |
| :--- | :--- |
| **HLD ("What to build")** | Car/bike parking, number of floors (budget & requirements), elevator placement, food court location, overall layout. |
| **LLD ("How to build")** | Exact door width & height (HLD says "put a door"), wall cement/sand/material ratios (HLD says "build a wall"), electrical wiring, room internals. |

---

## 3. Functional & Non-Functional Requirements (`00:27:07`)

### Rule #1 of System Design Interviews
Never start with *"We'll use MongoDB, Redis, Kafka, Load Balancer"* when asked *"Design Instagram / WhatsApp"*. Always start with **Requirement Gathering** (Functional + Non-Functional).
- **Food Delivery App Analogy:** Features (order, pay, track, history) are worthless if placing an order takes 30+ seconds or crashes at 500 users—users uninstall the next day.

### Functional Requirements (FR)
Define **what the system does** — user-facing features (no DBs, caches, or LBs yet):
- **Instagram:** Sign up/in, Forgot/Reset Password, Upload Photos, Like & Comment, Follow, Stories, Direct Messages.
- **YouTube:** Upload, Watch, Search by title, Subscribe, Like, Comment, Share.
- **WhatsApp:** 1-on-1 chat, group chat, voice/video calls, media/PDF attachments.

### Non-Functional Requirements (NFR)
Define **how well the system performs** — quality attributes engineered by developers:
1. **Performance / Low Latency:** How quickly does video start? (**Buffering** downloads the whole file first = bad; **Streaming** sends small chunks and plays immediately = good NFR engineering). **Latency** = time taken by backend to respond.
2. **Scalability:** Can it handle **1M–5M concurrent viewers** (e.g., Samay Raina uploads a Latent video)? Scale down when quiet, Auto Scaling Groups during spikes.
3. **Availability:** Target e.g. **99.99% uptime** (**~52 minutes of downtime per year**). Multi-server setup + auto-restart if a server dies.
4. **Reliability, Consistency, Durability, Security.**

### Clarifying Requirements Changes Everything (WhatsApp Walkthrough)
- **Scale Edge Case:** Built for **20 office employees** -> **1 single server** suffices (multiple servers waste money). Built for **millions globally** -> horizontal scaling + load balancers.
- **Availability Edge Case:** 20 local employees -> night downtime is fine. **Global users** -> night in India is day in the USA -> must stay up **~100% / 99.99%**.

```mermaid
flowchart LR
    S1["1. Clarify FR"] --> S2["2. Clarify NFR"] --> S3["3. Estimate Scale"] --> S4["4. High-Level Diagram"] --> S5["5. Deep Dive"] --> S6["6. Trade-Offs"]
```

| Dimension | Functional Requirements (FR) | Non-Functional Requirements (NFR) |
| :--- | :--- | :--- |
| **Core Question** | **What** should the system do? | **How well** should it perform? |
| **YouTube Example** | Upload, watch, search, like, comment, subscribe | Streaming vs buffering, 5M concurrent views, low latency |
| **Tech Mentions** | None yet | Drives HLD choices (LB, Auto Scaling, Cache, CDN, Kafka) |

---

## 4. Client-Server Architecture (`00:40:27`)

### Definition & Golden Rule
A **distributed computing model** where a **Client** (frontend UI: mobile, laptop, tablet) sends requests and a **Server** (backend) processes them and returns responses.
- **Golden Rule:** **The client NEVER touches the database directly.** Every DB access goes through the server.
- **Instagram Feed Example:** Refreshing fetches latest posts from Instagram's Server -> Database -> UI (posts are not pre-stored in phone RAM).

```mermaid
sequenceDiagram
    participant C as "Client (Mobile / Web UI)"
    participant S as "Server (Backend Brain)"
    participant DB as "Database"

    C->>S: "1. HTTP Request (Email + Password)"
    S->>S: "2. Validate Format & Account Status"
    S->>DB: "3. Query User Record"
    DB-->>S: "4. Return User Data"
    S->>S: "5. Verify Password (bcrypt.js) & Generate JWT Token"
    S-->>C: "6. Return Response + JWT Token (Milliseconds)"
```

### Client vs Server & Why Not Client-Side Storage?
| Component | Role | Responsibilities |
| :--- | :--- | :--- |
| **Client** | Frontend UI | Show UI, capture inputs, send API requests, render responses (cannot validate auth securely) |
| **Server** | **Brain of the App** | Auth, business logic, DB operations, security (JWT, `bcrypt.js` password hashing), logging |

- **5 Reasons Not to Store Everything on the Client:** (1) Huge storage limits (millions of photos/videos), (2) Security risk if device is stolen, (3) Data inconsistency across mobile vs. laptop, (4) Hard updates, (5) Impossible to sync millions of users.
- **Benefits of Server-Centric Model:** Separation of concerns, scalability, centralized security, easy maintenance, multi-client support (1 backend serves mobile, tablet, web).
- **Limitations of Basic Single-Server Setup:** Single point of failure, traffic overload crashes, network latency (solved later by LB, cache, CDN, replication, microservices).

---

## 5. Monolith vs Microservices (`00:54:24`)

*(Asked in ~80% of System Design interviews.)*

### Monolithic Architecture
![monolith-img](image-4.png)
- **All components** (UI, Business Logic, Auth, Payments, DB Access, APIs) live in **one codebase** (single repo), share **one database**, and deploy/scale as **one unit**.
- **5 Problems:**
  1. **Tight Coupling & Team Blocking:** 10 devs in one repo block each other (e.g., Payment devs wait on Auth devs in Amazon's codebase).
  2. **Single Point of Failure:** One bug/crash in Payment Service brings down the **entire app**.
  3. **Hard Onboarding / Readability:** Massive codebase takes days/weeks to learn.
  4. **Single Tech Stack Lock-in:** Locked into one language (e.g., JavaScript).
  5. **Wasteful Scaling:** Must scale the whole app even if only Payments is busy.

### Microservices Architecture
![ms-img](image-3.png)

- Splits the app into **small, independent services** per feature/domain, each with its **own codebase** and **own database** (no shared DB bottleneck), deployed/scaled independently, communicating via **APIs** (Axios/gRPC) -> **Loose Coupling**.
- **Fault Isolation:** Payment Service calls Notification Service via API; even if Notification Service is down, **the payment succeeds**.
- **Polyglot Tech:** User Service in **Node.js**, Payment Service in **Java Spring Boot**, another in **Python**.



### Comparison & Decision Guide
| Dimension | Monolithic | Microservices |
| :--- | :--- | :--- |
| **Codebase & DB** | 1 codebase, 1 shared DB | Independent codebases, separate DB per service |
| **Coupling** | Tightly coupled | Loosely coupled (network API calls vs in-process calls) |
| **Deployment** | Simple (single unit) | Complex (many deployments, configs, env vars) |
| **Scaling** | Whole app together | Independent scaling per service |
| **Fault Tolerance** | Single point of failure | Fault isolation |
| **Monitoring/Logging** | Easy (1 place) | Complex (distributed logs/traces) |

- **Used by:** Netflix, Amazon, Uber, Spotify, Google, LinkedIn.
- **When to Choose:** Start with a **Monolith** for MVPs/startups (~10k–20k users) to ship fast and find product-market fit; migrate to **Microservices** as users (millions), team size, and scaling waste grow.

---

# Module 2: Internet, Networking & API Communication Protocols

## 6. How Internet Works? (`01:13:05`)

### Key Realities & Myths
- **Myth 1 — "The internet is one big cloud machine":** In reality, it is a **Network of Networks** — a massive global mesh of millions of servers, laptops, phones, and routers linked via physical cables, fiber optics, wireless links, and satellites.
- **Myth 2 — "Internet traffic runs mainly on satellites":** Virtually all global internet traffic travels through **undersea fiber optic cables** laid along ocean floors, transmitting data as **light signals** (much faster than electrical signals). Satellites serve remote regions and specialized links.

### Step-by-Step Request Lifecycle (`www.google.com`)
![internet-works](image-5.png)
1. You enter `www.google.com` and press Enter (network round-trip takes milliseconds; total page load ~2–3 seconds).
2. **Browser Cache:** Browser first checks if website resources/IP are already cached locally.
3. **Local Network -> ISP:** If not cached, the request leaves over Wi-Fi/mobile data to your **ISP (Internet Service Provider)** (e.g., **Jio, Airtel, BSNL**).
4. **Routers & Fiber Optic Backbone:** The ISP forwards packets across routers and undersea fiber cables to Google's destination server.
5. **Server Processing & Packets:** The server prepares the response. Large responses (webpages, images, videos) are **not** sent as one giant blob; they are split into small chunks called **Packets**. Each packet can travel an independent route across the network and is **reassembled in the exact original order** on your device — making the internet both **fast** and **resilient** to link failures.
6. **Rendering:** The browser parses and renders **HTML, CSS, and JavaScript** onto your screen.

![data-travel-in-internet](image-6.png)

---

## 7. What is DNS? (`01:16:08`)

### Core Problem & Phonebook Analogy
- **Servers do NOT understand human names** like `google.com`, `amazon.com`, `flipkart.com`, `myntra.com`, or `netflix.com`. Every server, mobile, and laptop is addressed by a numeric **IP Address** (typing a site's raw IP directly into the browser also loads the site).
- Just as memorizing every friend's 10-digit mobile number is impossible so you rely on your smartphone's **Phonebook (Contacts)**, **DNS (Domain Name System)** acts as the **Phonebook of the Internet**, translating domain names into IP addresses.

### Why DNS Matters in System Design (Beyond Name-to-IP)
DNS is the **biggest scalable component of the internet** and powers:
1. **Scalability:** Distributes global user demand without collapsing.
2. **Load Balancing:** Spreads traffic across multiple server IPs.
3. **High Availability:** Routes around unhealthy servers.
4. **Geo-Routing:** Directs users to the nearest data center/region IP.
5. **Disaster Recovery & Failover:** Automatically switches traffic to backup IPs if a primary region fails.
6. **CDN & Auto-Scaling Routing / Multi-Region Architecture:** Essential for **Google, Netflix, Amazon, Meta, Cloudflare**.
- **TTL (Time To Live):** Every DNS record specifies a TTL controlling how long caches hold the resolved IP before refreshing.

### 7-Step DNS Resolution Hierarchy
1. **Browser Cache:** Checks if you visited `google.com` recently. *Hit* -> instant load (zero DNS queries). *Miss* -> Step 2 (explains why a site's first load is slightly slower than revisiting 4–5 hours later).
2. **OS DNS Cache:** Checks Windows/Linux/macOS cache. *Miss* -> Step 3.
3. **Recursive DNS Resolver (ISP / Google DNS / Cloudflare):** Checks its own shared cache (has *anyone* requested this domain recently?). *Hit* -> returns IP immediately. *Miss* -> begins hierarchical lookup.
4. **Root DNS Server:** Does **not** know the exact IP; inspects the TLD extension (`.com`) and directs the resolver to the **`.com` TLD Server**.
5. **TLD (Top-Level Domain) Server:** Does **not** hold the final IP; tells the resolver which **Authoritative DNS Server** owns `google.com`.
6. **Authoritative DNS Server:** Stores the official DNS records for `google.com` and **returns the actual IP address**.
7. **Response Caching & Connection:** As the IP travels back, it is cached at **Recursive Resolver -> OS Cache -> Browser Cache** (respecting TTL), and the browser opens the connection to the resolved IP.

```mermaid
sequenceDiagram
    autonumber
    participant User as User / Browser
    participant BCache as Browser Cache
    participant OSCache as OS DNS Cache
    participant Resolver as Recursive DNS Resolver
    participant Root as Root DNS Server
    participant TLD as TLD Server (.com)
    participant Auth as Authoritative DNS Server
    participant Web as Web Server (google.com)

    User->>BCache: Type google.com
    BCache-->>User: Cache Miss
    User->>OSCache: Check OS DNS Cache
    OSCache-->>User: Cache Miss
    User->>Resolver: Query IP for google.com
    Note over Resolver: Resolver Cache Miss
    Resolver->>Root: Where is google.com?
    Root-->>Resolver: Ask .com TLD Server
    Resolver->>TLD: Where is google.com?
    TLD-->>Resolver: Ask Authoritative DNS Server
    Resolver->>Auth: What is the IP of google.com?
    Auth-->>Resolver: Returns Actual IP Address
    Note over Resolver,BCache: Cached (with TTL) at Resolver, OS, and Browser
    Resolver-->>User: Returns IP Address
    User->>Web: HTTP/HTTPS Request to IP
```

---

## 8. HTTP vs HTTPS (`01:31:42`)

### HTTP & Man-in-the-Middle (MITM) Vulnerability
- **HTTP (HyperText Transfer Protocol):** Application-layer protocol defining client-server request/response communication.
- **Critical Flaw:** All traffic travels as **unencrypted plain text**.
- **MITM Attack:** Any attacker positioned on the network path can **read** passwords, credit cards, Aadhaar/PAN details, API keys (e.g., integrated ChatGPT tokens), and session cookies (enabling session hijacking in another tab), **modify requests** (corrupting backend data), or **tamper with responses** (showing fake UI data).

### HTTPS = HTTP + SSL/TLS Encryption
- Encrypts both requests and responses into unreadable ciphertext, guaranteeing **Confidentiality**, **Data Integrity**, and **Server Authentication**.

### Step-by-Step TLS Handshake (Conceptual Model + Modern TLS 1.3 Note)
1. **Client Request:** Browser initiates connection to `example.com`.
2. **Server Sends SSL/TLS Certificate (Government ID Analogy):** Like an Aadhaar/PAN card proving server identity, containing: (a) Domain Name, (b) Server's **Public Key**, (c) **Certificate Authority (CA)** Signature, (d) **Expiry Date**.
   - **Lockbox Analogy:** Everyone can use the **Public Key** to **lock (encrypt)** data into the box; **only the server** holds the **Private Key** (which never leaves the server) to **unlock (decrypt)** it.
3. **Browser Verifies 4 Checks:** (1) Not expired, (2) Domain name matches requested website, (3) Issued by a trusted **Certificate Authority (CA)**, (4) Not tampered/modified. *(If any fails, browser blocks the connection.)*
4. **Browser Generates & Encrypts Session Key:** Creates a random symmetric **Session Key** valid only for this connection (new connection/refresh = new key), encrypts it using the Server's **Public Key**, and sends it.
5. **Server Decrypts Session Key:** Uses its **Private Key** to obtain the identical Session Key.
6. **Symmetric Encrypted Communication:** Both browser and server encrypt/decrypt all ongoing payloads (images, videos, APIs) using that fast symmetric **Session Key**.

> **Engineering Note (TLS 1.3 Update):** Modern **TLS 1.3** uses ephemeral Diffie-Hellman (**ECDHE**) key exchange rather than sending an RSA-encrypted session key, providing forward secrecy while preserving the exact same goal: authenticate via certificate, agree on a symmetric session key, and encrypt all traffic.

> **Interview Q&A:** *Why not encrypt every request with the Public Key instead of generating a Session Key?*  
> **Answer:** Public/Private (**asymmetric**) cryptography is computationally **very slow**. Encrypting every image, video, and API call asymmetrically would crush performance; asymmetric crypto is used *once* at handshake to safely establish a fast **symmetric Session Key**.

| Feature | HTTP | HTTPS |
| :--- | :--- | :--- |
| **Encryption** | Plain text (unencrypted) | SSL/TLS encrypted |
| **MITM Protection** | Vulnerable (sniffing & tampering) | Protected |
| **Server Identity** | None | Verified via CA-signed Certificate |
| **When to Use** | Localhost development only | **Mandatory** in production |

---

## 9. REST API (`01:51:57`)

### API Analogy: Restaurant Waiter
- **Customer** = Client/Frontend | **Order** = Request | **Kitchen/Cook** = Backend Server (business logic) | **Waiter** = **API**.
- You never enter the kitchen directly; the waiter takes your order to the cook and delivers the prepared food (Response) back to your table.

### What is REST?
- **REST (Representational State Transfer)** — introduced by **Roy Fielding (2000)**.
- **Interview Clarification:** REST is **NOT** a programming language, framework (unlike React/Spring Boot), or library. It is an **architectural style (set of rules)** for designing APIs; compliant APIs are called **RESTful APIs**.

### HTTP Methods in REST
| Method | Purpose | Real-World & Payload Example | Idempotent? |
| :--- | :--- | :--- | :--- |
| **`GET`** | Fetch/read data | `GET /users` (loading Swiggy home screen) -> `[...]` | **Yes** |
| **`POST`** | Create a **new resource** (Body) | `POST /users` `{"name": "John"}` -> `201 Created` | **No** |
| **`PUT`** | Replace/update an **entire resource** | `PUT /users/1` (full resource payload in Body) | **Yes** |
| **`PATCH`** | **Partial update** of specific fields | `PATCH /users/1` (update only `address` or `email`) | **Usually** *(unless relative increment)* |
| **`DELETE`** | Delete an existing resource | `DELETE /users/1` -> `"User deleted successfully"` | **Yes** |

Idempotent --> an operation that produces the same result whether you run it once or multiple times

### HTTP Status Code Families

![status-code](image-7.png)
| Range | Meaning | Common Codes & Scenarios |
| :--- | :--- | :--- |
| **`1xx`** | Informational | `100 Continue` (rare in standard app APIs) |
| **`2xx`** | **Success** | `200 OK` (fetched/updated), `201 Created` (`POST` created resource), `204 No Content` |
| **`3xx`** | **Redirection** | `301 Moved Permanently` (retired API URL redirects to new URL), `302 Found`, `304 Not Modified` |
| **`4xx`** | **Client Error** | `400 Bad Request` (invalid input), `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| **`5xx`** | **Server Error** | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

---

## 10. WebSockets (`02:08:40`)

### Why Standard HTTP Fails for Real-Time Apps
- In **WhatsApp** (live chat), **Uber / Swiggy** (live GPS movement), **Cricbuzz** (live cricket score), **Groww** (stock tickers), **Instagram** (instant likes), and **PUBG** (multiplayer 1v1), HTTP is one-way request-response: even if your friend sends a message (`POST`), your screen must keep polling (`GET` *"Any new data?"*), wasting bandwidth, overloading servers, and adding latency.

### How WebSockets Work
- **Definition:** A protocol establishing a **persistent, full-duplex (two-way) communication channel** over a **single open TCP connection** (commonly used in Node.js via `socket.io`).
- **Analogy:** **HTTP = Mailing Letters** (write a new letter every time you speak); **WebSocket = Phone Call** (dial once, talk continuously in both directions).
- **3-Step Lifecycle:**
  1. Client sends an HTTP `GET` request with `Upgrade: websocket` headers.
  2. Server responds **`101 Switching Protocols`** (HTTP -> WebSocket).
  3. One persistent TCP socket stays open; both client and server push messages freely at any moment without polling.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Browser / App)
    participant S as Backend Server

    C->>S: 1. HTTP GET (Upgrade: websocket)
    S-->>C: 2. 101 Switching Protocols (HTTP -> WebSocket)
    Note over C,S: 3. Single Persistent Full-Duplex TCP Connection
    C->>S: Send Chat Message / Game Move
    S-->>C: Instant Push (Score / Driver GPS / Message)
    S-->>C: Real-Time Notification (Zero Polling)
```

---

## 11. gRPC (`02:21:36`)

### Why gRPC? (Google, Netflix, Uber, Spotify)
- In **Microservices**, backend services (Payment, Inventory, Notification) communicate heavily. Using REST over HTTP/1.1 + large JSON payloads introduces connection and serialization latency.
- **gRPC (Google Remote Procedure Call):** Open-source RPC framework created by **Google** enabling one service to invoke methods on another service **as if they were local functions** (e.g., calling `createOrder()` directly via generated stubs instead of crafting `POST /createOrder`).

### 3 Reasons gRPC Excels & Trade-Offs
1. **Protocol Buffers (Protobuf):** Compact **binary** serialization instead of verbose JSON text -> tiny payloads, faster parsing, and **`.proto` contract** auto-generates client/server code.
2. **HTTP/2 Multiplexing:** Multiple concurrent requests/responses share a **single TCP connection** simultaneously (eliminating HTTP/1.1 head-of-line request waiting and cutting latency).
3. **Streaming:** Native support for client, server, and bidirectional **chunked streaming** (ideal for real-time uploads/downloads, chat, live tracking).
- **Trade-Offs:** Binary payloads are harder to human-debug than JSON; browsers lack direct native support without a proxy (gRPC-Web), so it shines in **internal backend microservice-to-microservice** calls.

```mermaid
flowchart LR
    subgraph REST["REST (HTTP/1.1 + JSON)"]
        R1["Large JSON Text Payload"] --> R2["Sequential Req/Resp -> Higher Latency"]
    end
    subgraph GRPC["gRPC (HTTP/2 + Protobuf)"]
        G1["Compact Binary (Protobuf + .proto Stubs)"] --> G2["Multiplexed Simultaneous Streams on 1 TCP Socket -> Ultra-Low Latency"]
    end
```

---

## 12. GraphQL (`02:31:56`)

### Problems Solved (Instagram Home Screen & Over/Under-Fetching)
1. **Multiple Round Trips:** Loading Instagram's home screen (Stories, Feed, Notifications, Messages) takes 4–5 separate REST calls, hurting UI speed and server load. GraphQL combines them into **1 single query**.
2. **Over-Fetching & Under-Fetching:** Suppose `GET /users/101` returns 8 fields (`id, name, email, phone, address, age, salary, profilePic`), while a screen only needs `name, email, profilePic`. REST sends 5 wasted fields (**Over-fetching**), bloating payloads and risking UI lag/crashes — or misses a field requiring a second call (**Under-fetching**).

### Restaurant Combo Analogy & Query Syntax
- **REST = Fixed Restaurant Combo** (forced to take Fries + Burger + Coke even if you only want Fries + Coke).
- **GraphQL = Custom Order** (developed by **Facebook**, a **Query Language for APIs** where the **client requests exact fields** — *"no extra data, no missing data"*).
```graphql
# REST: GET /users/101 -> {id, name, email, phone, address, age, salary, profilePic}
# GraphQL:
query {
  user(id: 101) { name email profilePic }
}
```
- **Used by:** Facebook, GitHub API, Shopify, Airbnb, Netflix — especially valuable for **mobile apps**, **complex UIs**, and **aggregating multiple microservices**.

### API Styles Summary
| Style | Best For |
| :--- | :--- |
| **REST** | General CRUD web & public APIs |
| **WebSocket** | Real-time bidirectional chat, live GPS, scores, multiplayer games |
| **gRPC** | High-speed internal microservice-to-microservice RPC & streaming |
| **GraphQL** | Client-driven exact queries, mobile bandwidth savings, complex multi-service UIs |

---

# Module 3: Scalability, Traffic Routing & Infrastructure

## 13. Scaling (`02:41:55`)

### Why Scaling Is Required
An app (MERN / Java Spring Boot) deployed on 1 AWS EC2 server runs fine for ~1,000 users. When traffic jumps overnight to **1M, 5M, or 100M concurrent users**, that server hits **100% CPU** and **100% RAM** and **crashes**. **Scaling** increases system capacity to handle more users, requests, and data.

### Vertical Scaling (Scale Up) vs Horizontal Scaling (Scale Out)
- **Vertical Scaling:** Upgrade hardware on **1 existing server** (more CPU cores, RAM `8->16->32->64->128GB`, storage, network).
  - *Analogies:* Giving **1 cook** more pans/ovens/steamers; adding a **5th/6th floor** onto one 4-floor building.
  - *Limits:* Hard **hardware ceiling** (can't scale infinitely) + **Single Point of Failure (SPOF)** (1 machine dies -> app dies).
- **Horizontal Scaling:** Add **more servers** (`S1, S2, S3...` -> `5 -> 50 -> 500+`) behind a **Load Balancer** splitting traffic (`R1->S1, R2->S2, R3->S3...`).
  - *Analogies:* Hiring **3+ cooks** instead of overloading 1; building **more 4-floor buildings side-by-side**.
  - *Benefits:* Virtually unlimited scale, fault tolerant, cost-flexible.
- **Beyond App Servers:** Horizontal scaling also applies to **Databases (replicas/shards)**, **Queue Workers**, and **Redis Cache clusters**.

```mermaid
flowchart LR
    subgraph Vertical["Vertical Scaling (Scale Up)"]
        V1["1 Server (4 CPU / 8GB RAM)"] --> V2["Same 1 Server (32 CPU / 128GB RAM)"]
    end
    subgraph Horizontal["Horizontal Scaling (Scale Out)"]
        LB["Load Balancer"] --> H1["Server 1"] & H2["Server 2"] & H3["Server 3"]
    end
```

---

## 14. Stateful vs Stateless Server (`02:57:12`)

- **State:** Previous client interaction info (e.g., *"User 1 is logged in"*) needed by future requests (*"Get my profile/orders"*).
- **Stateful Server ("I remember you"):** Saves `session_key` (e.g., `abcd123`) in **local server RAM**.
  - **Why it breaks horizontal scaling:** User 1's login (`R1`) hits `S1` (which saves `session_key` locally). When User 1 requests posts (`R2`), the Load Balancer routes `R2` to `S2`. `S2` doesn't have the key and rejects the user (*"Please login again"*).
- **Stateless Server ("Tell me who you are every time"):** Stores **no** client session state locally; every request carries a **JWT token** (or auth payload) that **any** server (`S1`, `S2`, or `S3`) can independently validate.
- **Fixes for Stateful Systems:** (1) **Sticky Sessions (IP Hash)** at the LB, OR (2) **Externalize sessions into Redis**. **Best Practice:** Keep app servers **stateless** and push state to shared stores (**Redis / DB**).

```mermaid
sequenceDiagram
    autonumber
    participant U as User 1
    participant LB as Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2

    Note over U,S2: STATEFUL FAILURE IN HORIZONTAL SCALING
    U->>LB: R1 (Login)
    LB->>S1: Routes to S1 (saves session_key locally)
    S1-->>U: Login OK
    U->>LB: R2 (Get Posts)
    LB->>S2: Routes to S2 (no session_key!)
    S2-->>U: Error: Please login again!

    Note over U,S2: STATELESS SOLUTION (JWT / SHARED REDIS)
    U->>LB: R1 (Login) -> S1 returns JWT
    U->>LB: R2 (Get Posts + JWT)
    LB->>S2: S2 validates JWT independently -> Returns Posts
```

---

## 15. Load Balancer (`03:10:19`)

Like pouring water past a bottle's neck, overwhelming 1 server crashes the app. A **Load Balancer (LB)** acts as the **Traffic Controller**:
1. **Distributes traffic** across servers via an algorithm.
2. **Continuous Health Checks:** Detects crashed servers (e.g., `S2` fails heartbeat).
3. **High Availability:** Drops unhealthy servers and routes only to healthy nodes (`S1, S3`).
4. **Optional:** SSL termination, caching, rate limiting.
- **Preventing LB SPOF:** Run **multiple Load Balancers** (`LB 1` + `LB 2`) with **automatic failover**.

### Load Balancing Algorithms
| Algorithm | How It Works | Example & Nuance |
| :--- | :--- | :--- |
| **Round Robin (RR)** | Sequential cycle (`R1->S1, R2->S2, R3->S3, R4->S1...`) | Simple & fair when servers have identical specs |
| **Weighted Round Robin (WRR)** | Assigns weights by CPU/RAM/network (`S1=5 (256GB, 50%)`, `S2=3 (64GB, 30%)`, `S3=2 (16GB, 20%)`) | **Interleaves** requests (`S1,S2,S3,S1,S2...`), doesn't dump 5 straight onto `S1`; saves infra cost (`100+50+25 = ₹175` vs `₹300`) |
| **Least Connections** | Routes to server with fewest active open connections | At `12:12`, `S1=50, S2=30, S3=20` -> routes to `S3`; later `S2` drops to `10` -> routes to `S2` (dynamic finishing prevents permanent ties) |
| **IP Hash** | `hash(client_IP) % N` (`102%3=0->S1`, `103%3=1->S2`, `104%3=2->S3`) | **Session Affinity (Sticky Sessions)** — same IP hits same server `100/100` times |

```mermaid
flowchart TB
    U["Users (Mobile / Laptop / Tablet)"] --> DNS["DNS"]
    DNS --> CDN["CDN (Static Assets: JS, CSS, Images)"]
    CDN --> LB1["Load Balancer 1 (Active)"] & LB2["Load Balancer 2 (Failover)"]
    LB1 --> S1["App Server 1"] & S2["App Server 2"]
    LB2 --> S2 & S3["App Server 3"]
    S1 & S2 & S3 --> Cache["Redis Cache (Hit = Fast Return)"]
    Cache -->|"Cache Miss"| DB[("Database")]
```

---

## 16. Forward & Reverse Proxy (`03:37:35`)

### Core Idea: Same Concept, Opposite Sides
A **Proxy** is an intermediary server sitting between clients and destination servers to inspect, filter, cache, route, or secure network traffic. Both a **Forward Proxy** and a **Reverse Proxy** act as middlemen, but they sit on **opposite sides** of the connection and serve completely different purposes:
- **Forward Proxy (Client-Side):** Sits in front of **clients (users)** and acts on their behalf when making outbound requests to the internet.
- **Reverse Proxy (Server-Side):** Sits in front of **backend servers** and intercepts incoming requests from the internet before passing them to the appropriate internal server.

---

### 1. Forward Proxy (Client-Side)
When you use a forward proxy, your device sends its request to the proxy server instead of directly to the target website. The proxy evaluates the request against its rules, forwards it to the target server using **the proxy's own IP address**, and returns the response back to you. **To the destination website, it looks like the request came from the proxy—not you.**

**How It Is Used:**
1. **Anonymity & Privacy:** Hides the client's real IP address and geographic location from external destination servers.
2. **Content Filtering & Access Control:** Used by schools, workplaces, and corporate networks to enforce policies and block employees or students from visiting restricted sites (e.g., `youtube.com`, `facebook.com`, or malicious domains) before the request ever reaches the internet.
3. **Bypassing Geo-Restrictions, Censorship & VPNs:** Routes requests through a proxy in another region to access blocked or region-locked content.
   - **How a VPN Relates:** A **VPN** is a type of forward proxy where **control lies with the user** instead of an organization—allowing you to bypass corporate, ISP, or regional blocks (e.g., accessing restricted apps like CapCut).
4. **Caching Outbound Requests:** If many users in an office or network request the same large file or viral content (e.g., a trending MrBeast video getting millions of views), the forward proxy caches it locally to save external bandwidth and speed up load times.
5. **Web Scraping:** Prevents rate-limiting or IP bans by rotating outbound requests across a pool of forward proxy IP addresses.

---

### 2. Reverse Proxy (Server-Side)
When you visit a modern website, your request almost always hits a reverse proxy first rather than the actual application server. The reverse proxy decides which internal backend server should handle the request, fetches the response, and sends it back to you. **To the client, it looks like the reverse proxy *is* the destination server**—clients never see internal server IPs or topology.

**How It Is Used:**
1. **Load Balancing:** Distributes incoming traffic evenly across a cluster of backend servers so no single server is overwhelmed, ensuring high availability and fault tolerance.
2. **Security, DDoS Mitigation & WAF:** Shields internal server IPs and architecture from direct exposure. Absorbs **DDoS** floods and often integrates a **Web Application Firewall (WAF)** to block SQL injection, XSS, and malicious bots.
3. **SSL / TLS Termination:** Handles the CPU-intensive work of decrypting incoming HTTPS requests and encrypting outgoing responses centrally—offloading SSL certificates and TLS overhead from backend application servers.
4. **Caching & Compression:** Caches frequently requested static/API responses (images, CSS, JS) and compresses payloads (e.g., **Gzip, Brotli**) to reduce latency and server load.
5. **API Gateway & Path Routing:** Routes requests to different internal microservices based on URL path (e.g., `/api/auth` -> Authentication Service, `/api/payments` -> Billing Service).
- **Common Tools:** **NGINX, Apache HTTP Server, Cloudflare, AWS Application Load Balancer (ALB), HAProxy, Envoy**.

---

### End-to-End Proxy Architecture & IP Visibility Flow

```mermaid
flowchart LR
    subgraph ClientNet["Client Side (Controlled by User / Org)"]
        C1["Client 1 (Real IP Hidden)"] --> FP["Forward Proxy / VPN"]
        C2["Client 2 (Real IP Hidden)"] --> FP
    end
    FP -->|"1. Outbound via Proxy IP (Filters / Caches / Hides Client)"| Net["Internet"]
    Net -->|"2. Hits Public Entry Point (Server IPs Hidden)"| RP["Reverse Proxy (NGINX / Cloudflare / ALB / HAProxy)"]
    subgraph ServerNet["Backend Infrastructure (Controlled by App Owner)"]
        RP -->|"SSL Terminated, WAF Checked, Routed"| WS1["Backend Server 1"]
        RP -->|"Load Balanced"| WS2["Backend Server 2"]
    end
```

```mermaid
sequenceDiagram
    participant C as Client (IP: 10.0.0.5)
    participant FP as Forward Proxy (IP: 203.0.113.9)
    participant RP as Reverse Proxy (IP: 198.51.100.1)
    participant S as Internal Server (IP: 172.16.0.12)

    C->>FP: Request target site (checks filter/cache)
    FP->>RP: Forwards using Proxy IP 203.0.113.9 (Client IP hidden!)
    Note over RP: SSL Termination + WAF + Rate Limit + Cache Check
    RP->>S: Routes internally to 172.16.0.12 (Server IP hidden from internet!)
    S-->>RP: Internal Response
    RP-->>FP: Compressed Encrypted Response (Client sees Reverse Proxy as server)
    FP-->>C: Delivers Response to Client
```

---

### Quick Comparison: Forward Proxy vs Reverse Proxy

| Feature | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| **Placement** | `Client -> Forward Proxy -> Internet -> Server` | `Client -> Internet -> Reverse Proxy -> Backend Servers` |
| **Protects / Represents** | **Clients** (Users) | **Servers** (Backends) |
| **Hides Identity Of** | The **client's IP & location** from destination servers | The **backend servers' IPs & topology** from clients |
| **Who Configures It** | The client (VPN) or internal network admin (org/school) | The website / application owner |
| **Primary Goal** | Privacy, outbound filtering, bypassing blocks, outbound caching, scraping rotation | Load balancing, security/DDoS/WAF, SSL offloading, response caching/compression, routing |
| **Examples / Tools** | Corporate/school proxies, VPNs | NGINX, Apache HTTP Server, Cloudflare, AWS ALB, HAProxy, Envoy |

---

## 17. API Gateway (`03:48:39`)

### Definition
- An **API Gateway** acts as a **single, unified entry point** between external clients (web, mobile, third-party apps) and internal backend microservices.
- **Primary Request Flow:** `Client -> API Gateway -> Load Balancers -> Microservice Instances` *(Note: an alternative placement puts a Load Balancer in front of the API Gateway tier, though `Client -> API Gateway -> LB -> Microservices` is most common in production.)*

### Core Problems Solved
Without an API Gateway, clients must talk directly to individual microservice URLs, creating major bottlenecks:
1. **Eliminates Hardcoded Service URLs:** The frontend no longer tracks dozens of separate service addresses. When an API upgrades (`v1 -> v2`) or a service changes host/port, only the gateway updates—preventing broken client apps.
2. **Removes Duplicated Cross-Cutting Logic:** Instead of repeating authentication, rate limiting, logging, and CORS handling across every microservice, the gateway centralizes them in one place.
3. **Decouples Frontend & Backend:** Shields internal microservice topology, protocols, and refactoring from external consumers, lowering maintenance overhead.

### The 6 Key Responsibilities
1. **Request Routing (Reverse Proxying):**
   - Exposes a single base endpoint (e.g., `/api/gateway`) and routes incoming calls by URL path, headers, or HTTP method:
     - `/users` -> **User Service**
     - `/orders` -> **Order Service**
     - `/payment` -> **Payment Service**
     - `/notifications` -> **Notification Service**
2. **Authentication & Authorization:**
   - Performs centralized token verification (**JWT validation** or OAuth2 checks) at the edge before requests ever reach internal services.
   - Missing, expired, or invalid tokens are rejected immediately with **`401 Unauthorized`**.
3. **Rate Limiting & Throttling:**
   - Caps requests per user/client per time window (e.g., `5 requests/minute`) to protect backend services from spikes, bots, and DDoS floods—returning **`429 Too Many Requests`** when exceeded.
4. **Centralized Logging & Monitoring:**
   - Records uniform telemetry across all incoming traffic in one place: **timestamp**, **HTTP method**, **request path**, **user ID**, **response status code**, **request rate**, and **latency**.
5. **Request & Response Transformation:**
   - Bridges contract/schema mismatches between frontend payloads and internal microservices (e.g., translating `"userId": 101` from the frontend into `"id": 101` for a backend service, or aggregating multiple service responses into one payload).
6. **Caching & SSL/TLS Termination:**
   - **Caching:** Caches frequently requested read responses at the gateway layer to reduce backend load and latency.
   - **SSL Termination:** Decrypts incoming HTTPS traffic at the gateway so internal service-to-service communication avoids redundant cryptographic overhead.

```mermaid
flowchart LR
    C["Client (/api/gateway)"] --> AG["API Gateway (Routing, JWT Auth -> 401, Rate Limit -> 429, Logging, Transform, Cache, SSL)"]
    AG -->|"/users"| LBU["LB (User)"] --> U1["User 1"] & U2["User 2"]
    AG -->|"/orders"| LBO["LB (Order)"] --> O1["Order 1"] & O2["Order 2"]
    AG -->|"/payment"| LBP["LB (Payment)"] --> P1["Payment 1"]
    AG -->|"/notifications"| LBN["LB (Notification)"] --> N1["Notification 1"]
```

### Popular API Gateway Tools
- **Kong:** Open-source, plugin-driven, built on NGINX/OpenResty.
- **AWS API Gateway:** Fully managed serverless gateway in AWS.
- **NGINX / NGINX Plus:** High-performance reverse proxy & API gateway.
- **Spring Cloud Gateway / Envoy:** Common in Java/Spring and cloud-native service mesh ecosystems.

### API Gateway vs. Load Balancer

| Dimension | API Gateway | Load Balancer (LB) |
| :--- | :--- | :--- |
| **Primary Role** | Manages **API-level business & security logic** (deciding *which* microservice handles a request). | Manages **network/traffic distribution** (deciding *which instance* of a service handles a request). |
| **Key Features** | Path routing, JWT auth, rate limiting, payload transformation, logging, API versioning. | Health checks, round-robin / least-connections routing, failover across replicas. |
| **OSI Layer** | **Layer 7** (Application Layer — inspects paths, headers, tokens, payloads). | **Layer 4** (Transport — TCP/UDP) or **Layer 7** (HTTP/HTTPS). |
| **Position in Flow** | Sits at the outer edge in front of all microservices. | Typically sits between the API Gateway and multiple replicas of a specific service. |

> **Interview Tip:** If asked *"Where do you handle authentication/authorization and rate limiting in a microservices architecture?"* -> Answer: **At the API Gateway**, centralizing cross-cutting checks before traffic hits Load Balancers and microservice instances.

---

## 18. Service Discovery (`04:03:32`)

### Core Idea: A Live Phonebook for Microservices
**Service Discovery** is the mechanism that lets microservices automatically locate and talk to each other in a distributed system **without hardcoding IP addresses or port numbers** (e.g., avoiding fragile calls like `axios.get("http://10.0.0.21:1021")`).

In cloud and containerized environments (Kubernetes, AWS, Spring Cloud), service instances spin up, scale out, crash, and restart constantly—so their `IP:Port` locations change dynamically. Service discovery solves this by maintaining a live, automated registry of healthy instances.
![service-discovery](image-8.png)

### How It Works (4 Steps)
1. **Service Registration:** When an instance starts (e.g., `Payment Service` at `10.0.0.21:3002`), it registers its `IP:Port` and metadata with a central **Service Registry**.
2. **Health Checks / Heartbeats:** Registered instances send periodic **heartbeats ("I am alive"**, e.g., every 1 minute) or get pinged by the registry. If an instance (say `:22`) crashes and misses heartbeats, the registry automatically removes it so traffic isn't sent to a dead node (leaving `[:21, :23]`).
3. **Service Lookup (Discovery):** When `Order Service` needs `Payment Service`, it queries the registry by logical name (`payment-service`).
4. **Routing & Communication:** The registry returns only currently healthy instances, and `Order Service` (with a Load Balancer algorithm like Round Robin) routes the request to one of them.

### Client-Side vs Server-Side Discovery

| Pattern | How It Works | Pros & Cons | Examples |
| :--- | :--- | :--- | :--- |
| **Client-Side Discovery** | Caller queries the **Service Registry** directly, gets the healthy instance list, and picks one using a built-in load balancer. | **Pro:** Fewer network hops. **Con:** Couples discovery & LB logic to client code/SDK. | Netflix Eureka + Spring Cloud LoadBalancer, Consul |
| **Server-Side Discovery** | Caller sends requests to a **Load Balancer / Router** at a fixed address; the router queries the Registry and forwards to a healthy node. | **Pro:** Client stays simple and language-agnostic. **Con:** Extra network hop & router component. | Kubernetes Services (`kube-proxy` / CoreDNS), AWS ALB/ELB, NGINX |

```mermaid
flowchart LR
    subgraph ClientSide["Client-Side Discovery"]
        OS1["Order Service + Built-in LB"] -->|"1. Query healthy list"| SR1["Service Registry"]
        OS1 -->|"2. Call directly"| P1["Payment Instances (:21, :23)"]
    end
    subgraph ServerSide["Server-Side Discovery"]
        OS2["Order Service"] -->|"1. Fixed address"| LB["Load Balancer / Router"]
        LB <-->|"2. Lookup healthy list"| SR2["Service Registry"]
        LB -->|"3. Forward"| P2["Payment Instances (:21, :23)"]
    end
```

```mermaid
sequenceDiagram
    participant P21 as Payment (:21)
    participant P22 as Payment (:22)
    participant P23 as Payment (:23)
    participant SR as Service Registry (Eureka / Consul)
    participant OS as Order Service + LB

    P21->>SR: Heartbeat ("I am alive")
    P22--xSR: Missed Heartbeat (Crashed)
    P23->>SR: Heartbeat ("I am alive")
    Note over SR: Removes :22 -> Healthy List [:21, :23]
    OS->>SR: Lookup "payment-service"
    SR-->>OS: Returns [:21, :23]
    OS->>P21: Request 1 (Round Robin)
    OS->>P23: Request 2 (Round Robin)
```

### Why It Matters
- **No Hardcoded Config:** Zero manual IP edits during deployments or scaling.
- **Seamless Auto-Scaling:** Newly spun-up instances register themselves and receive traffic within seconds.
- **Fault Tolerance:** Dead instances are automatically deregistered, preventing cascading failures.

### Popular Tools
- **Netflix Eureka:** Popular in Java / Spring Boot microservices (client-side discovery).
- **HashiCorp Consul:** Multi-cloud registry with built-in health checks and DNS/HTTP APIs.
- **Kubernetes DNS / CoreDNS:** Built-in server-side discovery assigning stable DNS names (e.g., `payment-service.default.svc.cluster.local`) to dynamic Pods.
- **Apache ZooKeeper / etcd:** Distributed key-value stores often powering service coordination and discovery under the hood.

---

## 19. Auto Scaling (`04:10:27`)

### Definition
- **Auto Scaling** is the process of automatically increasing (**Scale Out**) and decreasing (**Scale In**) the number of active server instances in response to real-time application demand.

### Core Motivation (The Flash-Sale Scenario)
- **Handling Traffic Spikes (Scale Out):** During peak events (e.g., Amazon Great Indian Festival / Flipkart Big Billion Days), concurrent users surge from thousands to **millions**. Two baseline servers hit capacity and crash, so Auto Scaling automatically launches extra servers (e.g., scaling out from `2 -> 10` servers) to distribute the load. *(Why manual scaling fails: human admins are slow and may scale down right before an unexpected spike.)*
- **Cost Optimization (Scale In):** Once the sale ends and traffic drops back to thousands, keeping `10` servers running wastes money (at `₹10/server`: `10` servers cost `₹100` vs. `2` servers at `₹20`). Auto Scaling terminates excess instances so you pay only for the capacity you actually use.

### AWS Auto Scaling Group (ASG) Architecture
Traffic flows as `Users -> Load Balancer -> AWS Auto Scaling Group (ASG) -> EC2 Instances`, bounded by three capacity settings:

| Capacity Parameter | Meaning | Example ASG Config |
| :--- | :--- | :--- |
| **Minimum Capacity** | The floor — ASG never drops below this count, even at zero traffic. | `2` instances *(or `3` for HA)* |
| **Desired Capacity** | Current target count the ASG actively maintains (`Min <= Desired <= Max`). | `2` instances |
| **Maximum Capacity** | The ceiling — ASG never exceeds this count, protecting against runaway cloud bills. | `6` instances |

- **Self-Healing:** The ASG continuously runs health checks (heartbeats). If an instance crashes, freezes, or becomes unresponsive, the ASG terminates the unhealthy node and automatically launches a healthy replacement to preserve Desired/Minimum capacity.

### Scaling Metrics & Policies (e.g., Amazon CloudWatch Alarms)
- **Target Tracking Policy:** Pick a metric (e.g., *Average CPU utilization*) and a target value (e.g., `60%`); the ASG automatically scales in and out to keep fleet average near `60%`.
- **Step / Threshold-Based Rules:**
  - **Scale-Out Trigger (e.g., Avg CPU > 80%):** If 2 servers climb past `77.5%` to `80%+` average CPU utilization, the ASG launches Server 3 and the Load Balancer begins routing traffic to it.
  - **Scale-In Trigger (e.g., Avg CPU < 30%):** When traffic drops and 3 servers sit at `15%`, `20%`, and `25%` CPU (`Avg = (15 + 20 + 25) / 3 = 20% < 30%`), the ASG terminates Server 3 to save cost.
- **Other Common Scaling Triggers:**
  - **RAM / Memory Utilization** (e.g., scaling when total fleet memory usage crosses `20 GB` out of `8 GB + 16 GB = 24 GB`).
  - **Request Count per Target** (incoming HTTP requests per server).
  - **Queue Length** (pending messages in SQS/Kafka waiting for worker processing).

![auto-scaling](image-10.png)
```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer (ALB / ELB) + Health Checks"]
    LB --> EC1["EC2 1"] & EC2["EC2 2"]
    ASG["AWS Auto Scaling Group (Min: 2 | Desired: 2 | Max: 6)"] -->|"Avg CPU > 80% or Target > 60%"| UP["Scale Out: Boot Pre-Configured AMI (#3)"]
    ASG -->|"Avg CPU < 30%"| DOWN["Scale In: Terminate Excess EC2"]
    ASG -->|"Health Check Fails"| HEAL["Self-Heal: Replace Unhealthy Instance"]
```

### Crucial Architectural Caveats
1. **Pre-Configured Machine Images (Launch Templates / AMIs):** Newly launched instances cannot boot empty — they must start from a pre-configured **Amazon Machine Image (AMI)** or **Launch Template** containing application code, runtime dependencies, environment settings, and startup scripts.
2. **Health Check Warm-Up:** A newly booted server must pass **Load Balancer (ALB/ELB) health checks** before receiving live traffic, preventing dropped requests during boot.
3. **Stateless Server Design:** Auto Scaling pairs best with **stateless servers** (storing user sessions and files externally in Redis, S3, or a DB rather than local disk). Because any instance can be terminated at any moment during **Scale-In**, local server state would otherwise be lost.

---

# Module 4: Databases, Replication, Sharding & Transactions

## 20. SQL vs NoSQL (`04:24:34`)

### SQL (Relational Databases / RDBMS)
- **Full Form:** **Structured Query Language** *(frequently asked in fresher interviews)*.
- **Examples:** **MySQL**, **PostgreSQL**, **SQL Server**.
- **Structure & Schema:** Stores data in **tables** (rows & columns) with a **predefined, rigid schema** (`Users(id, name, email)`, `Orders(id, user_id, amount)`). Adding columns later requires schema **migrations** (existing rows get `NULL`).
- **Relationships & Guarantees:** Uses **Foreign Keys** (`user_id` referencing `Users`) for `1:1`, `1:N`, and `M:N` relations combined with **`JOIN`s**, and provides strong **ACID** transaction guarantees.

### NoSQL (Non-Relational Databases)
- **Full Form:** **Not Only SQL**.
- **Flexible / Schema-less:** Different records/documents can add new fields (`age`, `blood_group`, `hobby`) without migrations. Reduces/avoids costly `JOIN`s using **Embedding** and **Denormalization**.
- **4 NoSQL Categories:**
  1. **Document:** JSON-like documents (**MongoDB**).
  2. **Key-Value:** Fast key-value lookups (**Redis**, **DynamoDB**).
  3. **Wide-Column:** Column families (**Cassandra**).
  4. **Graph:** Nodes & edges (**Neo4j**).

### Comparison & Polyglot Persistence
| Dimension | SQL (RDBMS) | NoSQL (Not Only SQL) |
| :--- | :--- | :--- |
| **Examples** | MySQL, PostgreSQL, SQL Server | MongoDB, DynamoDB, Cassandra, Redis, Neo4j |
| **Schema** | Predefined, rigid | Flexible / schema-less |
| **Relationships** | Foreign keys & `JOIN`s | Embedding & Denormalization |
| **Scaling** | Traditionally Vertical (modern: replication, sharding) | Built natively for **Horizontal Scaling** |
| **Consistency** | Strong (**ACID**) | Often eventual (**BASE**: Basically Available, Soft state, Eventual consistency) / tunable |
| **Best Use Cases** | Banking, payments, ERP, e-commerce orders, accounting | Chat (WhatsApp), social feeds, IoT, real-time analytics, CMS |

- **Performance & Selection Rule:** Neither is universally faster — speed depends on data model, indexes, hardware, and query patterns. Ask: *"What type of data does my app have, and how will it be accessed?"* Major apps (**Instagram, Facebook, YouTube**) use **Polyglot Persistence** (both SQL + NoSQL).

---

## 21. Database Indexing (`04:42:11`)

### Definition
- A **Database Index** is a specialized lookup data structure (most commonly a **B-Tree** or **B+ Tree**) maintained alongside a database table that allows the engine to locate rows quickly without scanning the entire table.

### The Core Problem: Full Table Scan
- Running a query on an unindexed column across millions of records:
```sql
SELECT * FROM users WHERE email = 'john@example.com';
```
- Without an index, the database performs a **Full Table Scan** ($O(N)$), reading every single row from top to bottom. At scale, this causes high disk I/O, slow API responses, and database timeouts.
- **The 500-Page Book Analogy:** Finding the *"Database"* chapter in a 500-page textbook without a Table of Contents / Index forces you to flip pages `1` to `400` one by one. Checking the Index page lets you jump straight to page `400` in seconds.

### How B-Tree / B+ Tree Indexing Works
Instead of checking every row, a B-Tree / B+ Tree organizes sorted index keys into a balanced tree structure ($O(\log N)$ lookup):

```text
                [ 50 | 100 ]               <-- Root Node (routes by range)
               /      |      \
          (<50)   (50-100)   (>100)
                      |
                   [ 75 ]                  <-- Internal Node (narrows range)
                  /      \
             (50-74)    (75-100)
                |
        [ 50, 51, 52 ... 60 ]              <-- Leaf Node (points to disk row)
```

```mermaid
flowchart TD
    Q["Query: Find user_id = 51"] --> R["B-Tree Root (Splits: 50, 100)"]
    R -->|"< 50"| L1["1 - 49 (Skipped)"]
    R -->|"50 - 100"| M["Internal Node (Split: 75)"]
    R -->|"> 100"| R1["101 - 200 (Skipped)"]
    M -->|"< 75"| ML["Leaf Bucket: 50 - 60 (Scan ~10 rows -> Found 51!)"]
    M -->|">= 75"| MR["75 - 100 (Skipped)"]
```

**200-User Walkthrough (`WHERE user_id = 51`):**
1. **Root Node (`50 | 100`):** Compares `51` against boundary keys, immediately skips everything `< 50` and `> 100`, and follows the middle pointer (`50–100`).
2. **Internal Node (`75`):** Sees `51 < 75` and routes left into the `50–60` bucket.
3. **Leaf Node (`50..60`):** Scans only ~10 candidate entries in that leaf block and uses the stored pointer to fetch row `51` directly from disk—inspecting **~10 entries instead of all 200 rows**.

**Creating an Index in SQL:**
```sql
CREATE INDEX idx_users_email ON users (email);
```

### Trade-Offs ("Indexes Are Not Free")
Every index improves read speed at the expense of storage and write performance:

| Impact Area | What Happens |
| :--- | :--- |
| **1. Storage & Memory Overhead** | Each index is stored separately on disk (increasing cloud DB storage costs) and consumes RAM in the database buffer pool/cache so hot index pages stay fast. |
| **2. Slower Write Operations** | Every `INSERT`, `UPDATE`, or `DELETE` must modify the main table **plus** update and rebalance *every* index attached to that table (e.g., `email_index`, `name_index`, `phone_index`). Over-indexing turns fast writes into a bottleneck. |

### Best Practices for Designing Indexes
- **Target High-Selectivity Query Clauses:** Create indexes primarily on columns frequently used in **`WHERE`**, **`JOIN`**, **`ORDER BY`**, and **`GROUP BY`** clauses on large tables.
- **Skip Tiny Tables:** On small tables (a few hundred rows), a full sequential scan in memory is often faster than traversing an index tree.
- **Design From Real Query Patterns:** Avoid blindly indexing every column (*"more indexes != better performance"*). Inspect slow queries (e.g., using `EXPLAIN` / `EXPLAIN ANALYZE`) and index only the columns and composite column orders your application actually queries.

---

## 22. Database Sharding (`04:52:53`)

### Definition
- **Database Sharding** is a **horizontal database scaling** technique that splits one massive database into smaller, independent parts called **Shards**, with each shard hosted on its own **separate database server**. *(If all shards lived on the same server, that server would still be a single point of failure.)*
- **100M Users Example:** Split **100M users** into **4 shards of 25M users each** (`1–25M`, `25M–50M`, `50M–75M`, `75M–100M`). Every shard holds the exact same schema but a distinct subset of rows—meaning **combined shards = the complete dataset**. If traffic grows to 200M users, simply add more shards.

### Why Sharding Is Needed
- On massive platforms (like **YouTube** or **Instagram**), a single database machine eventually hits hard physical ceilings across **RAM**, **Disk Storage**, **Network Bandwidth**, and **CPU**.
- Because vertical scaling (`8 GB -> 16 GB -> 64 GB...`) cannot continue indefinitely and becomes exponentially expensive, a single monolithic database turns into a severe **performance bottleneck** and a **Single Point of Failure (SPOF)**—threatening 100% availability.

### Core Concept: The Shard Key
- A **Shard Key** is a chosen column from the table (e.g., `user_id`, `tenant_id`, or `region` in SQL/MongoDB) inspected by the application/DB router to decide which specific shard stores and serves a record.
- Choosing a meaningful, high-cardinality shard key is critical: a poor or arbitrary key causes uneven data or traffic distribution (**data skew / hotspots**).

```mermaid
flowchart TD
    App["Application / Router (Inspects Shard Key: user_id)"]
    App --> S1[("Shard 1 DB: 1 - 25M")]
    App --> S2[("Shard 2 DB: 25M - 50M")]
    App --> S3[("Shard 3 DB: 50M - 75M")]
    App --> S4[("Shard 4 DB: 75M - 100M")]
```

### Sharding Strategies

| Sharding Strategy | Mechanism & Example | Trade-Off / Pitfall |
| :--- | :--- | :--- |
| **1. Range-Based Sharding** | Splits records into contiguous ranges: `0–1M` -> **Shard 1**, `1M–2M` -> **Shard 2**, `2M–3M` -> **Shard 3**. | Simple to implement and query by range, but prone to **hotspots** (e.g., auto-incrementing `user_id` or timestamps concentrate active writes on the newest shard while older shards sit idle). |
| **2. Hash-Based Sharding** | Applies a hash modulo shard count (`hash(shard_key) % N`). Example (`n % 3`): `0` -> **Shard 1**, `1` -> **Shard 2**, `2` -> **Shard 3**. | Guarantees an even spread of data and writes, but changing `N` (adding/removing shards) forces massive resharding across servers *(solved in production with **Consistent Hashing**)*. |
| **3. Geographical (Location) Sharding** | Routes records to regional shards: Indian users -> **India Shard**, US users -> **USA Shard**, European users -> **Europe Shard**. | Delivers **low regional latency** and **data-residency compliance** (e.g., GDPR, local data laws), though uneven regional growth can unbalance shard capacity. |

### Operational Challenges & Engineering Trade-Offs
1. **Expensive Cross-Shard `JOIN`s:** Joining or querying data spanning multiple shards requires fetching rows over the network from different servers and merging them in the application layer, hurting query latency.
2. **Complex Distributed Transactions:** Enforcing strict ACID guarantees across shards requires heavy coordination (e.g., Two-Phase Commit / 2PC) that reduces throughput and availability.
3. **Difficult Data Rebalancing:** Migrating records when a shard outgrows capacity or new nodes join requires careful zero-downtime online migration.
4. **Harder Backups, Schema Migrations & Monitoring:** Teams must coordinate backups, schema changes, connection pools, and health checks across dozens of separate DB servers instead of one.
5. **Shard Key Skew:** Low-cardinality or skewed keys (e.g., a celebrity account or default value) overload one shard while others stay idle.

### Golden Rule of System Design: "Shard Last, Not First"
Because sharding adds steep operational complexity, treat it as a **last resort**—exhaust simpler scaling techniques first:
1. **Database Indexing** (eliminate full table scans)
2. **Query Optimization & Connection Pooling**
3. **Caching** (offload frequent reads to Redis / Memcached)
4. **Read Replicas** (scale read-heavy workloads across follower nodes)
5. **Vertical Scaling** (upgrade hardware where cost-effective)
6. **Database Sharding** (only when write volume or total dataset size exceeds what a single primary node can handle)

> **Interview Tip:** If asked *"How do you horizontally scale a database like you horizontally scale app servers?"* -> Answer **Database Sharding**, walk through the single-DB hardware bottleneck, shards + shard key, the 3 strategies (Range, Hash, Geographical), and finish by noting *"Shard last, not first."*

---

## 23. Database Replication (`05:05:05`)

### Definition
- **Database Replication** is the process of continuously copying the **exact same dataset** from a primary database node (**Primary / Master**) to one or more secondary nodes (**Replicas / Followers / Slaves**) using a **Replication Log** (such as MySQL's `binlog` or PostgreSQL's Write-Ahead Log / `WAL`).

### Sharding vs. Replication

| Dimension | Database Sharding | Database Replication |
| :--- | :--- | :--- |
| **Data Distribution** | Splits **different subsets** of data across servers (`Shard 1` + `Shard 2` = full dataset). | Copies the **exact same dataset** across multiple servers (each replica holds a full copy). |
| **Primary Goal** | Scaling **storage capacity** and **write throughput**. | Scaling **read throughput**, **high availability**, and **fault tolerance**. |

### The 4 Core Goals of Replication
1. **High Availability (Failover):** Eliminates the database as a Single Point of Failure (SPOF). If the Primary server crashes, an automated failover process promotes a Replica to become the new Primary—minimizing application downtime.
2. **Read Scalability (The 90/10 Rule — e.g., Instagram):**
   - Most production applications are heavily read-skewed: roughly **90% Reads** (`GET` — scrolling Reels/feeds, viewing profiles) and **10% Writes** (`POST`/`PUT`/`DELETE` — uploading posts, updating profiles), such as **10,000 reads vs. 1,000 writes** (`11,000` total requests).
   - All **writes** go strictly to the **Primary**, while **reads** are distributed via a Load Balancer across multiple **Replicas** so a single DB doesn't overload and crash.
3. **Disaster Recovery:** Maintaining replicas across geographically separate data centers or cloud regions (AWS, GCP, Azure) protects data against localized hardware failures, power outages, or regional disasters.
4. **Better Performance:** Offloading heavy read queries (including analytics and reporting) onto replicas frees up CPU, RAM, and disk I/O on the Primary so it can process write transactions faster.

```mermaid
flowchart LR
    App["Application"] --> LB["Load Balancer"]
    LB -->|"Writes (10%: POST/PUT/DELETE)"| Primary[("Primary / Master DB")]
    LB -->|"Reads (90%: GET)"| R1[("Replica DB 1")] & R2[("Replica DB 2")]
    Primary -->|"Replication Log / WAL (binlog)"| R1 & R2
```

### Synchronous vs. Asynchronous Replication

| Feature | Synchronous Replication | Asynchronous Replication |
| :--- | :--- | :--- |
| **How It Works** | Primary waits until Replicas confirm they have written the data to their logs before acknowledging success to the client. | Primary responds to the client immediately after writing locally, and streams changes to Replicas in the background via the Replication Log. |
| **Consistency** | **Strong consistency** — every replica always reflects the latest committed write. | **Eventual consistency** — replicas trail behind by a small **replication lag** (typically `1–5 seconds`), causing temporary **stale reads**. |
| **Durability / Data Loss** | **Zero data loss** if the Primary crashes right after a commit. | **Small risk of data loss** if the Primary crashes before unsynced log entries reach a Replica. |
| **Write Latency & Availability** | **Higher write latency** (slowed down by network round-trips; a slow/dead replica can block writes). | **Lower write latency** (fast client responses independent of replica speed). |
| **Best Use Cases** | Banking, financial ledgers, payments, inventory balances. | Social media feeds, likes/views, user profiles, activity logs. |

---

## 24. Read Replica (`05:17:50`)

### Definition
- A **Read Replica** is a read-only copy of a Primary database that continuously syncs changes from the Primary's transaction/replication log (`binlog` / `WAL`) to offload read traffic (`GET` queries) and improve global read latency. *(Apps at massive scale can maintain multiple Read Replicas.)*

### Why Read Replicas Are Needed
- **Extreme Read Skew:** On platforms like **YouTube**, everyday user activity (watching videos, reading comments, browsing feeds) is ~99–100% reads, whereas profile/channel writes (such as updating a channel name via `PUT`) are rare.
- **Preventing Primary Overload:** Sending **90M reads + 10M writes** (or 90% reads + 10% writes out of 10M/day) to a single Primary DB exhausts **CPU cores**, saturates **database connection pools**, and causes severe **disk I/O latency**. Offloading those reads across Read Replicas keeps the Primary fast and responsive for writes.

### Crucial Architectural Rules
1. **No Direct Application Writes:** Read Replicas are strictly read-only—applications never send `INSERT`, `UPDATE`, or `DELETE` queries directly to them.
2. **Asynchronous Log Syncing:** Replicas stay updated exclusively by replaying the Primary's transaction log asynchronously (via background replication workers/message queues).
3. **Multi-Region Deployment:** Read Replicas can be placed in different geographic regions closer to global users to reduce network latency and serve as warm standby nodes for Disaster Recovery (DR).

### The Stale Read Problem & How to Fix It
Because replication is asynchronous, there is a small synchronization delay (**replication lag**, e.g., `3 seconds`):
1. **T = 0s (`PUT` on Primary):** You update your YouTube channel name from `"V0"` to `"Danish"`. The Primary writes `"Danish"` immediately.
2. **T = 2s (`GET` on Read Replica):** Another user loads your channel page before the 3-second replication lag finishes. The Read Replica returns the old `"V0"` value (**stale data / बासी डेटा**).
3. **T = 3s+ (Sync Completes):** The replication log catches up, and subsequent reads return `"Danish"`.

```mermaid
sequenceDiagram
    participant U as User / App
    participant P as Primary DB
    participant Log as Replication Log (WAL)
    participant R as Read Replica

    U->>P: PUT Channel Name ("V0" -> "Danish") at T = 0s
    P-->>U: Write Acknowledged
    P->>Log: Record Change (3s async lag)
    U->>R: Non-Critical GET (at T = 2s)
    R-->>U: Returns Stale Data ("V0")
    U->>P: Consistency-Sensitive GET (Read-Your-Own-Write)
    P-->>U: Returns Latest Data ("Danish")
    Log->>R: Sync Completes (at T = 3s -> "Danish")
```

**Production Routing Rule (How to Handle Stale Reads):**
- **Route to Read Replicas:** Non-critical, eventual-consistency reads (video view counts, comments, feed browsing, analytics dashboards).
- **Route to Primary DB:** Consistency-sensitive reads where stale data breaks user trust or correctness—such as **read-your-own-writes** immediately after an update, **bank account balances**, **inventory stock checks**, and **payment/order statuses**.

### Crucial Distinction: A Read Replica is NOT a Backup
- Because a Read Replica faithfully replays every transaction from the Primary, running a destructive query like `DELETE FROM users;` or `DROP TABLE orders;` on the Primary immediately replicates to every Read Replica—wiping them all out too.
- You must still maintain **scheduled, point-in-time database backups** isolated from live traffic (ideally stored in a separate cloud region or object storage).

| Feature | Read Replica | Database Backup |
| :--- | :--- | :--- |
| **Purpose** | Scale live `GET` read queries and reduce read latency | **Disaster recovery** (regional outage, ransomware/hack, accidental `DELETE`) |
| **Updates** | Continuously synced in near real-time via transaction log | Point-in-time scheduled snapshots (e.g., daily at 9:00 AM) |
| **Serves Live App Queries?** | **Yes** (actively handles production read traffic) | **No** (stored offline/isolated from live traffic until restored) |

---

## 25. Database Partitioning (`05:33:56`)

### Definition
- **Database Partitioning** is the process of splitting a single massive database table (and its indexes) into smaller, more manageable logical pieces called **Partitions**, while keeping all partitions inside the **same database instance/server**.
- To the application layer, the table still appears and behaves as a single logical table, while the database engine manages where rows physically reside.
- **School Analogy:** As student enrollment grows, a school splits **Class 7** into sections **7A, 7B, 7C, and 7D** so each classroom stays manageable—yet every student still belongs to Class 7.

### How Partition Pruning Works (With Walkthroughs)
When a query filters on the **partition key**, the query optimizer uses **Partition Pruning (Partition Elimination)** to skip irrelevant partitions entirely and scan only matching partition(s):
1. **100M-Row User Table Example:**
   - A `users` table with 100M rows is partitioned by `id` into 4 equal ranges: **Partition 1** (`1–25M`), **Partition 2** (`25M–50M`), **Partition 3** (`50M–75M`), and **Partition 4** (`75M–100M`).
   - Querying `WHERE id = 76000000` immediately skips Partitions 1, 2, and 3 (75M rows ignored) and reads **only Partition 4**.
2. **Amazon 500M-Row Orders Table Example (2023–2026):**
   - An `orders` table spanning 500M rows across multiple years is partitioned by `order_date`.
   - Running `SELECT * FROM orders WHERE order_date >= '2026-01-01';` triggers **Partition Pruning**, scanning **only the `2026` partition** and completely ignoring `2023`, `2024`, and `2025` data.

### PostgreSQL Declarative Partitioning Example
```sql
-- 1. Create the parent partitioned table (defines schema & partition key)
CREATE TABLE orders (
    id INT,
    user_id INT,
    amount INT,
    order_date DATE
) PARTITION BY RANGE (order_date);

-- 2. Create child partitions for specific date ranges
CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

CREATE TABLE orders_2026 PARTITION OF orders
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- 3. Insert normally into the parent table; DB auto-routes to orders_2026
INSERT INTO orders (user_id, amount, order_date)
VALUES (101, 500, '2026-05-10');
```

### The 3 Main Types of Partitioning

| Partitioning Type | How It Splits Data | Example | Key Trade-Off / Pitfall |
| :--- | :--- | :--- | :--- |
| **1. Range Partitioning** | Divides rows based on continuous intervals of a partition key (dates, timestamps, numeric IDs). | `orders_2024` (`2024-01-01` to `2025-01-01`), `id` `1–25M` | Ideal for time-series/historical data, but risks **write hotspots** if all new inserts land in the latest active partition. |
| **2. List Partitioning** | Maps explicit, predefined discrete values to specific partitions. | Region/Country: `'India'`, `'USA'`, `'UK'` | Clean logical grouping, but **updating a row's partition key** (e.g., a user relocating from India to the USA) forces the DB to delete the row from one partition and re-insert it into another. |
| **3. Hash Partitioning** | Applies a hash function to the partition key (`hash(key) % N`) to assign rows across `N` buckets. | `hash(user_id) % 4` -> Partitions `0, 1, 2, 3` | Guarantees **even data and write distribution** when no natural range/list exists, but does not support range-based pruning. |

*(Note: Databases also support **Composite / Sub-Partitioning**, such as Range-Hash, where a table is first partitioned by date and sub-partitioned by `user_id` hash.)*

### Benefits vs. Engineering Challenges

**Key Benefits:**
- **Faster Query Performance:** Partition pruning drastically cuts disk I/O and CPU work by scanning only relevant slices.
- **Smaller, Hotter Indexes:** Each partition maintains its own smaller B-Tree index, fitting comfortably in RAM/buffer cache instead of thrashing memory with one giant index.
- **Cheap & Instant Archival / Deletion:** Purging old data (e.g., 2022 orders) is an instantaneous metadata operation (`DROP TABLE orders_2022;`) instead of a slow, lock-heavy `DELETE` that fragments storage and bloats transaction logs.
- **Faster Maintenance:** Vacuuming, index rebuilds, and statistics updates can run per partition without locking the entire table.

**Key Challenges & Limitations:**
- **No Speedup Without the Partition Key:** Queries filtering on non-partition columns (e.g., `WHERE user_id = 101` on a table partitioned by `order_date`) cannot use partition pruning and must scan **all partitions** (scatter-gather).
- **Data Skew from a Poor Partition Key:** A skewed key (e.g., one high-volume merchant or country) creates one huge overloaded partition and several tiny ones.
- **Slow Cross-Partition Operations:** Queries, aggregations, or `JOIN`s spanning many partitions incur overhead merging results across multiple partitions/indexes.
- **Rebalancing & Schema Management:** Splitting, merging, or altering partition boundaries on live tables requires operational care, and unique constraints/primary keys typically must include the partition key.

### Database Partitioning vs. Database Sharding *(Library & Chetan Bhagat Book Analogy)*

| Aspect | Database Partitioning | Database Sharding |
| :--- | :--- | :--- |
| **Architecture / Structure** | **1 Database server/instance** divided internally into smaller logical table sections. | **Multiple separate database servers** (independent nodes), each holding a subset of rows. |
| **Scaling Type** | **Vertical / Intra-Node Optimization** (organizes data on one machine; still bounded by that server's CPU, RAM, and disk). | **Horizontal Scaling** (adds more machines to scale storage, RAM, and write throughput beyond one server's limits). |
| **Library Analogy** | **1 single library building** with labeled sections inside (`2024`, `2025`, `2026`) so you walk straight to the right shelf for a Chetan Bhagat book. | **3 separate library buildings** across town (**Lib 1:** `2024`, **Lib 2:** `2025`, **Lib 3:** `2026`), each with its own space and checkout counter. |
| **Operational Complexity** | Low — handled natively by the RDBMS query planner with standard local ACID transactions. | High — requires app/proxy routing, distributed transactions, cross-shard join workarounds, and multi-node ops. |

```mermaid
flowchart TB
    subgraph Part["Partitioning (1 Library, Internal Sections)"]
        DB["Single DB: Orders (500M rows)"] --> P1["2023"] & P2["2024"] & P3["2025"] & P4["2026"]
    end
    subgraph Shard["Sharding (3 Separate Libraries)"]
        S1[("Shard 1 DB: 2024")]
        S2[("Shard 2 DB: 2025")]
        S3[("Shard 3 DB: 2026")]
    end
```

---

## 26. CAP Theorem (`05:49:08`)

### Definition (Brewer's Theorem)
- Contrasting **Centralized Systems** (1 server + 1 DB) with **Distributed Systems** (multiple servers, shards, and replicas), **CAP Theorem**—formulated by Eric Brewer (2000) and proven by Seth Gilbert & Nancy Lynch (2002)—states that in any distributed data store, you can simultaneously guarantee at most **two out of three** properties (**Consistency**, **Availability**, **Partition Tolerance**) when a network failure occurs.

### The 3 Core Properties
1. **C — Consistency (Linearizability):**
   - Every read receives the **most recent successful write** or an error—all nodes reflect the exact same data at the same time.
   - **Banking Walkthrough:** Your account holds `₹10,000`. You withdraw `₹2,000` on Node 1 (`₹8,000`). Immediately afterward, Nodes 1, 2, and 3 must **all** show `₹8,000`. If a 5-second replication lag leaves Node 2 showing `₹10,000`, a second withdrawal could read stale balance and cause **double-spending** and business loss.
2. **A — Availability:**
   - Every request received by a non-failing node **must return a valid (non-error) response**, without guaranteeing it contains the most recent write.
   - **Load Balancer Example:** Even if one node goes down, health checks detect the outage and the Load Balancer routes requests to healthy nodes so users still receive valid responses instead of timeouts or errors.
3. **P — Partition Tolerance:**
   - The distributed system continues operating despite arbitrary message loss, delays, or a broken network link (**network partition**) between groups of nodes.
   - **Microservices Example:** If the network link between the **Order Service** and **Payment Service** breaks, the entire system does not collapse—each side keeps operating according to its partition policy.

### Why "CA" Is Unrealistic in Distributed Systems
- **Network Partitions Are Unavoidable:** Across racks, Availability Zones, and regions, switches fail, cables break, and packets drop—you cannot opt out of network partitions.
- Therefore, **Partition Tolerance (P) is mandatory** in any distributed system.
- **The Real Choice (`CP` vs. `AP`):** CAP forces a trade-off **only during an active network partition**—when nodes cannot communicate, you choose **Consistency (`CP`)** or **Availability (`AP`)**. *(When the network is healthy, a system can offer both C and A. Traditional standalone RDBMS nodes like a single-server PostgreSQL/MySQL instance are called "CA" only because they are not distributed—if that single node fails, the DB goes offline.)*

### CP vs. AP Systems

| System Type | Behavior During a Network Partition | Trade-Off | Real-World Use Cases & Databases |
| :--- | :--- | :--- | :--- |
| **CP (Consistency + Partition Tolerance)** | **Sacrifices Availability:** Rejects, blocks, or times out requests on the isolated side until nodes re-sync, preventing stale reads or conflicting writes. | Users may see *"Link fail / Server down / Try again later"*, but data is **never** corrupted or out of sync. | **Use Cases:** Banking & UPI/payments, e-commerce inventory stock, airline/movie seat booking, distributed locks. **Databases:** MongoDB (default primary writes), HBase, Redis Cluster (consistency config), ZooKeeper / etcd. |
| **AP (Availability + Partition Tolerance)** | **Sacrifices Immediate Consistency:** Reachable nodes keep accepting reads and writes independently even if they diverge temporarily, syncing later via **Eventual Consistency**. | Users are never blocked, but may temporarily see stale/mismatched numbers until sync completes. | **Use Cases:** YouTube view counts (App shows `1,000` views while YouTube Studio shows `990`), social media feeds, likes/comments, shopping carts. **Databases:** Apache Cassandra, Amazon DynamoDB, CouchDB. |

```mermaid
flowchart TD
    CAP["Distributed System (Partition Tolerance P is Mandatory)"]
    CAP --> CP["CP: Consistency + Partition Tolerance (Sacrifice Availability -> Banking, Seat Booking)"]
    CAP --> AP["AP: Availability + Partition Tolerance (Eventual Consistency -> YouTube Views, Feeds, Likes)"]
    PACELC["PACELC Extension: Else (No Partition)"] --> LAT["Choose Latency (L: Async Sync) vs Consistency (C: Sync Replication)"]
```

### Important Additions for System Design Interviews
1. **CAP Consistency != ACID Consistency:**
   - In **ACID**, *Consistency* means data obeys all schema rules, constraints, and foreign keys (e.g., balance cannot go negative).
   - In **CAP**, *Consistency* specifically means **linearizability** (every replica returns the latest write).
2. **Tunable Consistency (Not Strictly Binary):**
   - Databases like **Apache Cassandra** and **Amazon DynamoDB** are AP-oriented by default but allow **tunable consistency** per query via quorum math ($R + W > N$, where $N$ = replication factor, $W$ = write acknowledgments required, $R$ = read replicas queried).
   - Setting $R + W > N$ (e.g., `QUORUM` on $N=3$: $W=2, R=2$) achieves strong consistency (**CP behavior**); $W=1, R=1$ maximizes low latency and availability (**AP behavior**).
3. **PACELC Theorem (Extending CAP):**
   - CAP only describes behavior *during a partition (P)*. **PACELC** adds normal operation (**E — Else**, no partition): *"If there is a **P**artition, choose **A**vailability vs. **C**onsistency; **E**lse (normal network), choose **L**atency vs. **C**onsistency."* Even with zero network failures, waiting for synchronous cross-region replication adds **Latency (L)**, whereas asynchronous replication trades immediate **Consistency (C)** for speed.

> **Interview Tip:** Always ask *"What matters more for this specific feature—strict correctness or uninterrupted uptime?"* Typical split: payments, inventory, seat booking -> **CP**; feeds, likes, view counts -> **AP**.

---

## 27. DB Transactions (`06:03:24`)

### Definition
- A **Database Transaction** is a sequence of one or more database operations (reads, inserts, updates, deletes) treated as a **single indivisible logical unit of work**.
- **All-or-Nothing Execution:** Either **every** operation in the transaction succeeds and is permanently saved (**`COMMIT`**), or if any single step fails, **none** of the changes take effect and the database reverts cleanly to its prior state (**`ROLLBACK`**).

### How a Transaction Works (SQL Walkthrough)
```sql
BEGIN;  -- Start transaction

  -- Step 1: Debit ₹1,000 from Account A (₹5,000 -> ₹4,000)
  UPDATE accounts SET bal = bal - 1000 WHERE id = 'A';

  -- Step 2: Credit ₹1,000 to Account B (₹2,000 -> ₹3,000)
  UPDATE accounts SET bal = bal + 1000 WHERE id = 'B';

COMMIT; -- Both succeeded -> make changes permanent
```
- **Failure & Rollback Behavior:** If the server crashes, network drops, or a constraint fails during **Step 2** (even after retries), the database executes **`ROLLBACK`**, undoing Step 1 so Account A is automatically restored to `₹5,000`—ensuring money never vanishes into thin air.

### Real-World Production Walkthroughs

| Scenario | Transaction Steps | What Happens on Crash / Failure |
| :--- | :--- | :--- |
| **1. UPI Money Transfer** *(Google Pay / PhonePe / BHIM)* | **Op 1:** Debit `₹1,000` from Sender (`₹5,000 -> ₹4,000`). **Op 2:** Credit `₹1,000` to Receiver (`₹2,000 -> ₹3,000`). | If the receiver bank or link times out after Op 1, the system waits briefly and retries; if it still fails, Op 1 is rolled back / reversed—explaining why pending UPI refunds typically take **1–2 working days** across banking ledgers. |
| **2. E-Commerce Checkout** *(Amazon / Flipkart / Myntra)* | **Op 1:** Insert row in `orders` table. **Op 2:** Decrement product `stock` by `2`. **Op 3:** Record `payment` transaction. | If the user cancels payment or the payment gateway crashes at Op 3, **`ROLLBACK`** restores inventory stock (`+2`) and deletes the incomplete order record so stock is never leaked. |

```mermaid
sequenceDiagram
    participant U as Sender (Bal: 5,000)
    participant TX as UPI / DB Transaction Manager
    participant F as Receiver (Bal: 2,000)

    U->>TX: Send 1,000
    TX->>U: Op 1: Deduct 1,000 (Bal -> 4,000)
    TX-xF: Op 2: Credit 1,000 (Server Crash!)
    Note over TX: Retries fail -> ROLLBACK
    TX->>U: Undo Op 1 -> Credit 1,000 back (Bal -> 5,000)
```

### Core Transaction Foundation (ACID Snapshot)
Every reliable DB transaction rests on **ACID** *(expanded with full examples in Section 28)*:
- **A — Atomicity:** *"All or nothing"* (Account A isn't debited `₹1,000` unless Account B is credited `₹1,000`).
- **C — Consistency:** Moves DB from one valid state to another obeying all schema rules/constraints (`CHECK (bal >= 0)`).
- **I — Isolation:** Concurrent transactions don't corrupt each other (two buyers on the last IRCTC/movie seat can't both succeed).
- **D — Durability:** Once `COMMIT` succeeds, changes persist on non-volatile storage (`WAL`) even if power fails 1 ms later.

### Key Transaction Commands & Architectural Caveats
- **`BEGIN` / `START TRANSACTION`:** Marks the start of a transaction block.
- **`COMMIT`:** Permanently persists all changes made within the transaction.
- **`ROLLBACK`:** Undoes all uncommitted changes back to `BEGIN` (or to a named **`SAVEPOINT`** for partial rollbacks).
- **Concurrency & Distributed Transactions:** Real production databases execute thousands of transactions simultaneously—requiring **Isolation Levels**, **MVCC**, and **Database Locks** (Sections 29–31). Moreover, native ACID transactions work fast inside a **single database**, whereas spanning multiple microservices or shards requires distributed patterns like **Saga (compensating transactions)** or **Two-Phase Commit (2PC)** because cross-service locks are expensive.

---

## 28. ACID Properties (`06:14:13`)

| Letter | Property | Meaning & Real-World Example (₹5,000 Order / Last iPhone) | 1-Line Memory Question |
| :--- | :--- | :--- | :--- |
| **A** | **Atomicity** | **All or Nothing:** Mobile order reduces stock (`-1`), charges payment, creates order — if payment fails, rollback restores stock (`+1`). | *"What happens?"* |
| **C** | **Consistency** | **Valid State:** Validation rules + Primary/Foreign keys enforce valid states (`balance >= 0`, no `-1` stock, no orphan payment). | *"Is it valid?"* |
| **I** | **Isolation** | **Safe Concurrent Execution:** Only **1** user gets the last **1 iPhone** when two click Buy together; the other sees out-of-stock. | *"Who can see what?"* |
| **D** | **Durability** | **Committed Data Survives:** Once `₹1,000` transfer commits, data survives an immediate DB server crash. | *"Will it stay?"* |

---

## 29. Isolation Levels (`06:25:30`)

### Definition & Core Trade-Off
- **Isolation Levels** govern the degree to which concurrent database transactions are isolated from one another—specifically defining **what intermediate or committed changes made by one active transaction are visible to other concurrent transactions**.
- **Key Mental Model (`UPDATE` vs. `COMMIT`):**
  - `UPDATE` / `INSERT` / `DELETE` = temporary, uncommitted in-transaction change.
  - `COMMIT` = permanent finalization visible to the outside world.
- **Core Trade-Off:** Higher isolation prevents subtle data-corruption bugs (**concurrency anomalies**) at the cost of lower concurrency throughput and higher locking/retry overhead.

### The 3 Concurrency Anomalies *(BookMyShow Seat `A10` Walkthrough)*
1. **Dirty Read:**
   - **What Happens:** Transaction `T2` reads an **uncommitted** change made by `T1` that `T1` later rolls back.
   - **Walkthrough:** `T1` runs `UPDATE seats SET status = 'Booked' WHERE seat = 'A10'` (payment still processing, not yet committed). `T2` queries seat `A10`, sees `'Booked'`, and the user abandons booking. Seconds later, `T1`'s payment fails and rolls back `A10` to `'Available'`—causing lost business because `T2` acted on uncommitted data.
2. **Non-Repeatable Read (Fuzzy Read):**
   - **What Happens:** Reading the **exact same row twice** inside the same transaction returns **two different values** because another transaction committed an update in between.
   - **Walkthrough:** Inside `T2`, the first `SELECT` reads `A10 = 'Available'`. Meanwhile, `T1` books `A10` and executes `COMMIT`. When `T2` re-reads `A10` later in the same transaction, it now sees `'Booked'`.
3. **Phantom Read:**
   - **What Happens:** Re-running the **same range/filter query** within a single transaction returns a **different set of rows** because another concurrent transaction inserted or deleted rows matching the `WHERE` condition and committed.
   - **Walkthrough:** `T2` runs `SELECT * FROM seats WHERE row = 'A' AND status = 'Available'` and gets 3 rows. Before `T2` finishes, `T1` inserts (or releases) another row in Row `A` and commits. Re-running the same range query inside `T2` reveals a new "phantom" row.

### The 4 Standard SQL Isolation Levels

| Isolation Level | Prevents | Allows | Real DB Defaults & Key Notes |
| :--- | :--- | :--- | :--- |
| **1. Read Uncommitted** | **Nothing** | Dirty Reads, Non-Repeatable Reads, Phantom Reads | Transactions can read uncommitted changes from other transactions. Rarely used except rough non-critical counts. |
| **2. Read Committed** | **Dirty Reads** | Non-Repeatable Reads, Phantom Reads | Guarantees a transaction only sees data that has been **`COMMIT`ted**. **Default in PostgreSQL, Oracle, and SQL Server.** |
| **3. Repeatable Read** | **Dirty + Non-Repeatable Reads** | Phantom Reads *(per ANSI SQL standard)* | *"Same Transaction = Same Read"* — takes a consistent snapshot so re-reading a row returns the same value throughout the transaction. **Default in MySQL (InnoDB)** *(InnoDB's MVCC + Next-Key Locking also prevents most Phantom Reads in practice)*. |
| **4. Serializable** | **All Anomalies** (Dirty, Non-Repeatable, Phantom) | None | Executes transactions as if they ran **strictly one after another** (serial order). Safest integrity, lowest concurrency & highest lock/retry overhead. |

```mermaid
flowchart LR
    RU["1. Read Uncommitted (Allows Dirty, Non-Repeatable, Phantom)"] --> RC["2. Read Committed (Prevents Dirty; Default: Postgres/Oracle/SQL Server)"]
    RC --> RR["3. Repeatable Read (Same Txn = Same Read; Default: MySQL InnoDB)"]
    RR --> SR["4. Serializable (Strict Serial Order; Prevents All Anomalies)"]
```

### Practical Concurrency Control Mechanisms
- **Pessimistic Locking (`SELECT ... FOR UPDATE`):** Explicitly locks the target row (e.g., seat `A10`) on read so no other transaction can modify or book it until the holder commits or rolls back—ideal for high-contention ticket booking or inventory checkout.
- **Optimistic Concurrency Control (Version Column):** Reads a `version` number without locking (`WHERE seat = 'A10' AND version = 1`), and updates conditionally (`SET status = 'Booked', version = 2 WHERE seat = 'A10' AND version = 1`); if `0` rows are affected, the application retries.
- **MVCC (Multi-Version Concurrency Control):** Used by PostgreSQL and MySQL InnoDB to retain timestamped row versions so **readers never block writers and writers never block readers** under `Read Committed` and `Repeatable Read`.

---

## 30. MVCC — Multi-Version Concurrency Control (`06:40:44`)

### Definition & Golden Rule
- **MVCC (Multi-Version Concurrency Control)** is a concurrency control mechanism used by modern databases (PostgreSQL, MySQL InnoDB, Oracle) to let multiple transactions read and write data simultaneously without blocking each other.
- **Core Idea:** Instead of overwriting rows in place on an `UPDATE` (e.g., changing roll number `1 -> 2` or deducting `10,000 -> 8,000`) or immediately erasing them on `DELETE`, the database retains **multiple timestamped/transaction-tagged versions** (`v1`, `v2`, `v3`...) so each transaction reads the version appropriate for its isolation level.
- **Golden Rule:** **Readers do not block writers, and writers do not block readers.**

### Step-by-Step Walkthrough (`accounts` Table)
Suppose an `accounts` row starts with committed version **`v1`**: `balance = 1,000` (created at `txn_id = 10`).
1. **T1 Starts a Write (`txn_id = 20`):**
   - `T1` runs `UPDATE account SET balance = 1400 WHERE id = 1;`
   - Instead of overwriting `v1`, the database appends a new row version **`v2`**: `balance = 1,400` (`xmin = 20`, currently **uncommitted**).
2. **T2 Starts a Concurrent Read (`txn_id = 21`, `Read Committed`):**
   - While `T1` is still running, `T2` runs `SELECT balance FROM account WHERE id = 1;`.
   - The DB checks `v2`, sees `txn_id = 20` is uncommitted, skips `v2`, and immediately serves **`v1 = 1,000`**—**zero lock wait time** and **no Dirty Read**.
3. **T1 Commits (`COMMIT`):**
   - `txn_id = 20` is marked committed. Version **`v2` (`1,400`)** becomes the active committed version for new queries (and for subsequent statements in `T2` under `Read Committed`, whereas `T2` continues seeing `v1` under `Repeatable Read`).

```mermaid
sequenceDiagram
    participant T1 as T1 (Writer, txn=20)
    participant DB as MVCC Storage
    participant T2 as T2 (Reader, txn=21)

    Note over DB: Committed v1 (Balance = 1000, txn=10)
    T1->>DB: UPDATE balance = 1400 (creates uncommitted v2, xmin=20)
    T2->>DB: SELECT balance (Read Committed)
    DB-->>T2: Serves v1 (1000) immediately - zero blocking!
    T1->>DB: COMMIT (v2 = 1400 becomes active)
    Note over DB: Obsolete v1 cleaned up (VACUUM / Undo Purge) once T2 ends
```

### Version Lifecycle & Cleanup Overhead

| Aspect | How It Works |
| :--- | :--- |
| **Retention Window** | Old row versions (`v1`) are retained only as long as at least one active, long-running transaction might still need that historical snapshot. *(If no concurrent readers overlap, old versions quickly become obsolete.)* |
| **Garbage Collection** | Once no active transaction can see `v1`, it becomes obsolete ("dead tuple") and is reclaimed by background cleanup—such as **`VACUUM` / `autovacuum` in PostgreSQL**, **Purge threads in MySQL InnoDB** (via Undo Logs), and **Undo Tablespaces in Oracle**. |
| **Key Trade-Offs** | **1. Extra Storage / Table Bloat:** Keeping multiple versions increases disk and memory footprint. **2. Cleanup CPU & I/O Overhead:** Background vacuuming/purging consumes CPU and I/O (long-running open snapshots prevent cleanup and bloat tables). **3. Write-Write Conflicts Still Lock:** Reads never block writes, but two concurrent writers modifying the *same* row still serialize via row-level locks. |

### MVCC vs. Traditional Lock-Based Concurrency

| Dimension | Traditional Locking (2PL) | MVCC |
| :--- | :--- | :--- |
| **Read vs. Write Blocking** | Readers take shared locks blocking writers; writers take exclusive locks blocking readers. | **Non-blocking:** Readers read an older committed snapshot while writers create a new version. |
| **Snapshot Isolation** | Requires holding locks across entire transactions, hurting throughput. | Naturally provides consistent point-in-time snapshots (`Read Committed` / `Repeatable Read`). |
| **Storage & Maintenance** | Updates happen in place (minimal extra row versions). | Requires version metadata (`xmin`/`xmax` or undo logs) and periodic background garbage collection. |

---

## 31. Database Locking (`06:51:43`)

### Definition & Lock Lifecycle
- **Database Locking** is a pessimistic concurrency control mechanism that restricts simultaneous access to shared database resources (rows, pages, or entire tables) so concurrent transactions cannot corrupt data or trigger race conditions (two main benefits: **prevents conflicting operations** and **maintains data consistency**).
- **Movie Ticket Example:** User A and User B click Book on the same last seat simultaneously. `T1` acquires a lock on that seat; `T2` requests a conflicting lock and **waits** until `T1` commits payment or rolls back, then sees updated availability.
- **Standard Lock Lifecycle:** `Acquire Lock -> Execute Transaction -> Commit / Rollback & Release Lock`

### The 2 Core Lock Types *(With Library Analogies)*

| Lock Type | Purpose & SQL Operations | Concurrency Behavior | Library Analogy |
| :--- | :--- | :--- | :--- |
| **1. Shared Lock (`S-Lock` / Read Lock)** | Acquired when reading data (`SELECT ... LOCK IN SHARE MODE` / `FOR SHARE`). | **Compatible with other `S-Locks`**, **blocks `X-Locks`**. Multiple readers can hold `S-Locks` on the same record simultaneously, preventing writers from editing it mid-read. | **Two friends reading the same book** at a library table—both read together, while the librarian must wait until both finish before editing pages. |
| **2. Exclusive Lock (`X-Lock` / Write Lock)** | Acquired when modifying data (`INSERT`, `UPDATE`, `DELETE`, or `SELECT ... FOR UPDATE`). | **Blocks ALL other locks** (`S-Locks` and `X-Locks`). Only one transaction holds an `X-Lock` at a time; other readers (without MVCC) and writers must wait. | **Librarian taking the book into a private room** to edit pages—nobody else can read or edit that book until returned. |

### Lock Granularity *(Scope of Locking)*

| Granularity | What Gets Locked | Library Analogy | Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Table-Level Locking** | Locks the **entire table** at once (used in DDL like `ALTER TABLE`, bulk imports, or older engines like MyISAM). | Locking an **entire bookshelf** just to replace a single page in one book. | **Pro:** Minimal memory & CPU bookkeeping. **Con:** Very low concurrency—blocks all other rows in the table. |
| **Row-Level Locking** | Locks **only the specific target row(s)** affected by the query (**default in MySQL InnoDB and PostgreSQL**). | Holding **one specific book** while leaving the rest of the shelf open to everyone else. | **Pro:** Maximum concurrency for high-traffic OLTP workloads. **Con:** Higher memory/CPU tracking overhead *(can trigger **Lock Escalation** to page/table locks if too many row locks accumulate)*. |

*(Note: Many engines also use **Page-Level Locks** and **Intent Locks** (`IS` / `IX`) at the table level to quickly signal that a transaction holds or plans to acquire row-level locks inside that table.)*

### Deadlocks: How They Happen & How Databases Handle Them
- **What Is a Deadlock?** A **circular wait** where two or more transactions permanently block each other:
  1. `T1` holds an `X-Lock` on **Row A**, then requests an `X-Lock` on **Row B** (waits for `T2`).
  2. `T2` holds an `X-Lock` on **Row B**, then requests an `X-Lock` on **Row A** (waits for `T1`).
  3. Neither can proceed without external intervention.
- **Automatic Detection & Resolution:** Modern databases run a background **Deadlock Detector** that builds a **Wait-For Graph** and checks for cycles (or uses lock wait timeouts):
  1. **Detect Cycle:** Identifies the circular wait between `T1` and `T2`.
  2. **Pick a Victim:** Chooses one transaction as the **victim** (typically the one that modified fewer rows so rollback is cheapest).
  3. **Rollback & Release:** Rolls back the victim (returning an error like `Deadlock found when trying to get lock`), freeing its locks so the surviving transaction finishes immediately.

```mermaid
flowchart LR
    T1["T1 (Holds Lock A)"] -- "Waits for Lock B" --> T2["T2 (Holds Lock B)"]
    T2 -- "Waits for Lock A" --> T1
    Det["DB Deadlock Detector (Wait-For Graph)"] -. "Picks Victim (T2) -> Rolls Back -> T1 Proceeds" .-> T2
```

- **Deadlock Prevention Best Practices:**
  1. **Consistent Lock Ordering:** Always acquire locks in a deterministic global order across all code paths (e.g., always lock `user_id` ascending: lock `id = 1` before `id = 2`).
  2. **Keep Transactions Short & Fast:** Keep external network calls, API requests, and heavy compute *outside* `BEGIN ... COMMIT` blocks so locks are held for milliseconds, not seconds.
  3. **Use Proper Indexes:** Unindexed queries scan and lock far more rows than needed (even non-matching rows in InnoDB), sharply increasing deadlock probability.
  4. **Application-Level Retries:** Wrap transactional DB calls with bounded exponential-backoff retry logic to safely re-execute victim transactions after a deadlock rollback.

---

# Module 5: Caching, CDN & Edge Computing

## 32. Caching (`07:00:54`)

### Definition
- **Caching** is the technique of storing copies of frequently accessed data in a high-speed, temporary storage layer (typically in-memory **RAM**, such as **Redis** or **Memcached**) so future requests for that data are served significantly faster without repeatedly hitting the slower underlying database or recomputing expensive operations.

### Why Caching Is Needed *(Study Room Analogy)*
- Modern consumer applications (**Instagram, LinkedIn, Netflix, Swiggy**) must render feeds, profiles, and menus in **under 1 second (`<1s`)**, even when millions of concurrent users would otherwise overload the database.
- **The Study Room Analogy:**
  - **Cupboard / Almirah = Primary Database (Disk):** Huge storage capacity holding all your books/records, but slow to walk over, unlock, and search every 10 minutes.
  - **Study Desk = Cache (RAM):** Small surface area right within arm's reach—holds only the frequently needed notebook/reference items for **microsecond access**.

### Request Flow: Cache Hit vs. Cache Miss
1. Client sends a request to the App Server.
2. App Server checks the **Cache first** (never the DB first).
3. **Cache Hit:** The key exists in RAM -> value is returned immediately in **microseconds / sub-millisecond**, bypassing the database completely.
4. **Cache Miss:** The key is absent (never cached, expired, or evicted) -> App queries **Primary DB** -> writes a copy into Cache -> returns response so subsequent requests become fast **Cache Hits**.

```text
1. Cache Hit:   Client --> App Server --> Cache (Found! Microseconds) --> Client

2. Cache Miss:  Client --> App Server --> Cache (Not found)
                                |
                                v
                           Primary DB --> Fetch data & store in Cache --> Client
```

```mermaid
flowchart LR
    Req["Client Request"] --> App["App Server"]
    App -->|"1. Check Cache First"| Cache["Cache (RAM)"]
    Cache -->|"Cache Hit (Microseconds)"| App
    Cache -->|"Cache Miss"| DB[("Primary DB")]
    DB -->|"2. Fetch & Populate Cache"| Cache
```

### Benefits vs. The Catch *(Engineering Trade-Offs)*

| Dimension | Details |
| :--- | :--- |
| **Key Benefits** | **1. Dramatically Lower Latency:** RAM reads (~0.1–1 ms) beat disk/DB queries (~10–100+ ms) by orders of magnitude. **2. Higher Throughput:** In-memory stores easily absorb hundreds of thousands of reads/sec without crashing. **3. Lower DB Load & Cloud Cost:** Offloading 80–95% of repetitive reads avoids expensive DB vertical scaling and SQL CPU/I/O saturation. |
| **The Catch (Trade-Offs)** | **1. Expensive & Limited Capacity:** RAM costs far more per GB than SSD/HDD storage, so you cannot cache the whole database. **2. Stale Data / Cache Inconsistency:** When underlying records change in the Primary DB, cached copies go stale unless properly invalidated or expired. |

### Essential Cache Management Mechanisms
1. **TTL (Time-To-Live):** Assign every key an expiration timer (e.g., `TTL = 60s` or `5 mins`). Once expired, the key auto-purges so the next request fetches fresh data from the DB.
2. **Cache Invalidation (Keeping Data Fresh):** Explicitly delete or update the cache key whenever the underlying DB record changes (e.g., deleting `user:101` from Redis immediately after `UPDATE users ... WHERE id = 101`).
3. **Cache Eviction Policies (When RAM Is Full):** Rules deciding what to remove when memory fills *(expanded in Section 37)*:
   - **LRU (Least Recently Used):** Evicts the item untouched for the longest time *(most widely used default)*.
   - **LFU (Least Frequently Used):** Evicts the item with the lowest total access count.
   - **FIFO (First-In, First-Out):** Evicts the oldest inserted item regardless of access frequency.

### Common Caching Strategies *(Quick Reference -> Sections 34–35)*
- **Cache-Aside (Lazy Loading):** App checks cache first; on miss, reads DB and populates cache *(most common)*.
- **Write-Through:** Writes go synchronously to **both** cache and Primary DB—keeps cache fresh at the cost of higher write latency.
- **Write-Behind (Write-Back):** Writes go to cache first and flush asynchronously to DB in batches—ultra-fast writes, but risks data loss if the cache crashes before flushing.

---

## 33. Redis Cache (`07:04:15`)

### Definition
- **Redis (Remote Dictionary Server)** is an open-source, ultra-fast **in-memory (RAM) key-value data structure store** widely used as a distributed cache, message broker, session store, and real-time analytics engine.
- Because data lives directly in RAM rather than on disk, Redis delivers **sub-millisecond latency** and handles hundreds of thousands of operations per second on a single node (using a single-threaded event loop that avoids thread-lock contention).

### Core Data Structures
Unlike simple key-value caches (such as Memcached) that store only flat strings, Redis natively supports rich data structures—letting you manipulate collections directly in memory without serializing/deserializing entire blobs:

| Data Structure | What It Stores | Common System Design Use Cases |
| :--- | :--- | :--- |
| **Strings** | Simple text, JSON blobs, serialized objects, or integers/counters. | Caching API responses/user profiles (`user:101 -> Rahul`), atomic rate-limit counters (`INCR`). |
| **Hashes** | Field-value maps inside one key (like a mini JSON object or DB row). | Storing user session objects or shopping cart items where individual fields update frequently. |
| **Lists** | Ordered linked lists of strings (fast push/pop from head or tail). | Lightweight task/job queues (`LPUSH` / `RPOP`), recent activity feeds, message buffers. |
| **Sets** | Unordered collections of unique strings ($O(1)$ membership check, union, intersection). | Unique daily active visitors, tags, mutual friends/followers. |
| **Sorted Sets (`ZSET`)** | Unique elements scored by a floating-point number, kept automatically sorted by score. | **Real-time gaming/coding leaderboards**, sliding-window rate limiters (timestamps as scores), priority queues. |

*(Every Redis key can also attach an independent **TTL (Time-To-Live)** for automatic expiration so stale data doesn't stay forever.)*

### Essential Redis Commands Walkthrough
```redis
# 1. Basic Key-Value Caching & TTL Expiration
SET user:101 "Rahul"
GET user:101                         # -> "Rahul"
EXPIRE user:101 60                   # Auto-deletes key after 60 seconds (TTL)

# 2. Atomic Distributed Lock (e.g., BookMyShow Seat Locking)
# NX = Set only if key does NOT exist | PX 10000 = Auto-expire in 10,000 ms (10s)
SET lock:seat:H7 "srv1" NX PX 10000  # Returns "OK" if acquired, nil if already locked
```

### Optional Persistence *(Durability Options)*
While Redis stores data in RAM for speed, it supports optional disk persistence so data can recover after a restart (durability depends on configuration):
- **RDB (Redis Database Snapshots):** Takes point-in-time binary snapshots of memory at configured intervals (e.g., every 5 minutes). Fast restarts and compact backups, but writes between snapshots are lost on a sudden crash.
- **AOF (Append-Only File):** Logs every write operation (`SET`, `INCR`, `LPUSH`) sequentially to disk as it happens. Offers much higher durability (configurable `fsync` every second or every command) at the cost of larger log files and slightly slower recovery.
- *(Production setups often combine **RDB + AOF** together, or disable persistence entirely when using Redis purely as a replaceable cache.)*

### 6 Core System Design Use Cases
1. **Application & API Caching:** Caching hot DB rows (user profiles, product pages, Swiggy/Zomato restaurant menus, API responses) to cut DB load by 80–95%.
2. **Distributed Session Storage:** Storing user login sessions/tokens in Redis so stateless backend servers behind a Load Balancer share session state seamlessly.
3. **Real-Time Leaderboards:** Using **Sorted Sets (`ZADD`, `ZREVRANGE`)** to rank millions of players or contest participants in $O(\log N)$ time.
4. **Rate Limiting:** Tracking per-user or per-IP request counts (`INCR` + `EXPIRE`, or Sorted Set sliding windows) at the API Gateway to block abuse and DDoS bursts.
5. **Pub/Sub & Lightweight Queues:** Broadcasting real-time events via Redis Pub/Sub or processing background jobs via Lists / Redis Streams.
6. **Distributed Locks:** Coordinating mutually exclusive access across microservice instances (e.g., preventing two servers from booking seat `H7` or deducting inventory simultaneously using `SET ... NX PX`, or multi-node **Redlock**).

```mermaid
flowchart LR
    Apps["Stateless App Servers / API Gateway"] --> Redis["Redis In-Memory Store (RAM - Sub-ms Latency)"]
    Redis --> C1["Caching (Profiles / APIs)"]
    Redis --> C2["Distributed Sessions"]
    Redis --> C3["Leaderboards (Sorted Sets)"]
    Redis --> C4["Rate Limiting (INCR + EXPIRE)"]
    Redis --> C5["Distributed Locks (SET NX PX)"]
    Redis -.->|"Optional Persistence"| Disk[("Disk: RDB Snapshots + AOF Log")]
```

### Golden Engineering Rules for Redis
- **Never Use Redis as Your Primary Database:** RAM is expensive and capacity-bounded—never dump your entire database into Redis. Keep your source of truth in a durable DB (PostgreSQL/MySQL) and cache only hot, frequently read data.
- **Plan Cache Strategy Upfront:** Always define **(1) What to cache**, **(2) Appropriate TTLs** (preventing stale data and memory bloat), **(3) Invalidation logic** on writes, and **(4) An eviction policy** (such as `allkeys-lru`) so Redis degrades gracefully when memory fills up.

## 34. Cache Aside (`07:08:53`)

### Definition
- **Cache-Aside (Lazy Loading)** is the most widely used caching pattern where the **Cache sits independently alongside the Database** as passive ("dumb") storage—the Cache and Database **never communicate directly** with each other.
- Instead, the **Application Server** orchestrates all reads and writes between both layers, populating the cache **on demand** only when data is actually requested.

### Read Flow *(Lazy Loading Walkthrough)*
```python
def get_user(key):
    data = cache.get(key)            # 1. Check Cache first
    if data is None:                 # 2. Cache Miss
        data = db.query(key)         # 3. Query Primary DB
        cache.set(key, data, ttl=600)# 4. Populate Cache with TTL (e.g., 10 mins)
    return data                      # 5. Return data (subsequent reads = Cache Hit)
```
1. **Cache Hit:** `cache.get(key)` returns the value immediately in sub-millisecond time—the database is never touched.
2. **Cache Miss:** `cache.get(key)` returns `None`, so the application queries the Primary DB, writes the result into Redis/Memcached with a **TTL**, and returns it to the user.

### Write Flow: Why You Should DELETE Instead of Update
When data is created or modified, the application follows **Invalidate-on-Write**:
1. Write the updated record to the **Primary Database** first.
2. **DELETE (`DEL` / `INVALIDATE`)** the corresponding key from the cache—do **not** overwrite/update the cached value directly.

**3 Crucial Reasons to DELETE Instead of Update:**
1. **Prevents Race Conditions:** If two concurrent updates (`Write A` and `Write B`) happen simultaneously, `Write B` might finish updating the DB *after* `Write A`, while `Write A`'s slower network call overwrites the cache *after* `Write B`—leaving stale data (`A`) permanently stuck in the cache while the DB holds `B`. Deleting the key forces the next read to fetch the true latest DB value (`B`).
2. **Avoids Wasting RAM & Compute:** Updated records might never be read again soon (e.g., updating a rarely viewed settings field). Lazy loading ensures RAM is spent only when someone actually requests that key next.
3. **Simplicity:** Avoids duplicating complex serialization, DTO mapping, or aggregation logic on the write path—the read path already knows how to build and cache the object cleanly.

```mermaid
sequenceDiagram
    participant App as App Server
    participant Cache as Redis / Memcached
    participant DB as Primary Database

    Note over App,DB: READ PATH (Lazy Loading)
    App->>Cache: 1. cache.get("user:101")
    Cache-->>App: Miss (None)
    App->>DB: 2. SELECT * FROM users WHERE id=101
    DB-->>App: Returns User Data
    App->>Cache: 3. cache.set("user:101", data, ttl=600)

    Note over App,DB: WRITE PATH (Invalidate-on-Write)
    App->>DB: 1. UPDATE users SET name='Rohit' WHERE id=101
    DB-->>App: Write OK
    App->>Cache: 2. DEL "user:101" (Do NOT overwrite!)
```

### Pros, Cons & Mitigations

| Aspect | Details |
| :--- | :--- |
| **Pros** | **1. Memory Efficient:** Only actively requested ("hot") data consumes expensive RAM. **2. High Resilience:** If the cache cluster crashes or restarts, the system doesn't go down—requests gracefully fall back to the Primary DB while the cache warms back up. **3. Simple Data Model:** Cached objects don't have to match raw DB table schemas 1:1 (you can cache pre-joined/computed API payloads). |
| **Cons & Mitigations** | **1. Cold Start Penalty:** The very first request after boot, eviction, or invalidation suffers a Cache Miss (3 hops: check cache -> query DB -> write cache). *Mitigation: Pre-warm critical keys before traffic spikes.* **2. Stale Data Risk:** If the app updates the DB and crashes before deleting the cache key (or a dev forgets `DEL`), stale data lingers. *Safety Net: **Always attach a TTL** (e.g., `ttl=600`) so stale entries expire automatically.* **3. Scattered App Logic & Cache Stampede:** Every write path must remember invalidation, and hot-key expiry causes simultaneous DB hits (*Mitigation: singleflight/mutex lock or jittered TTLs — Section 36*). |

### Best Use Cases
- Ideal for **read-heavy workloads** where data changes infrequently compared to how often it is viewed: **user profiles**, **e-commerce product pages**, **blog posts/articles**, and **configuration/catalog metadata**.

---

## 35. Write Through & Write Back (`07:13:22`)

### Overview
While **Cache-Aside** focuses on populating the cache during *reads*, **Write-Through** and **Write-Back** define how data enters the cache during **writes**—trading off **write latency**, **data consistency**, and **durability**.

### 1. Write-Through ("Together" / Synchronous)
- **How It Works:** Every write is sent **synchronously** to **both** the Cache and the Primary Database (e.g., User `101` renames `Rahul -> Rohit`: app runs `SET user:101 Rohit` AND `UPDATE users SET name='Rohit' WHERE id=101`). The application returns `OK` to the client **only after both writes succeed**.
- **Read & Write Speed:**
  - **Reads:** Very fast (`Cache Hit` immediately after any write—zero cold start on newly written items).
  - **Writes:** Slower (higher latency because every write pays the cost of **two synchronous I/O operations**: Cache write + DB write).
- **Consistency & Risk:**
  - **Strong Consistency:** Cache and DB are always in sync—never serves stale data after a write, and data stays safe in DB if the cache crashes.
  - **Memory Bloat Risk:** Every written item lands in RAM even if nobody ever reads it again. *(Mitigation: Pair with an **LRU eviction policy** and **TTLs** so unread entries evict automatically.)*
- **Best For:** Consistency-critical workflows where stale reads cannot be tolerated—such as **bank app name/account settings**, **order creation/status**, **payment records**, and **inventory counts**.

### 2. Write-Back / Write-Behind ("Later" / Asynchronous)
- **How It Works:** The application writes **only to the Cache (RAM)** and returns `OK` to the client immediately. A background sync worker/queue then asynchronously flushes and **batches** those dirty cache updates into the Primary Database later.
- **Real-World Example (Instagram Likes):** On Instagram or YouTube, **10,000 rapid likes/sec or video views** hit Redis in milliseconds; instead of crashing the Primary DB with 10,000 separate `UPDATE` queries, a background worker flushes **1 batched update** (`likes = likes + 10000`) periodically.
- **Read & Write Speed:**
  - **Writes:** **Fastest possible** (operates at pure in-memory RAM speed without waiting on disk/DB I/O).
  - **Reads:** Ultra-fast directly from the cache.
- **Consistency & Risk:**
  - **Eventual Consistency:** The Primary DB temporarily lags behind the cache until the next batch flush completes, and async sync logic is more complex to build.
  - **Data-Loss Risk:** If the cache node crashes or loses power *before* pending dirty entries flush to disk/DB, those recent writes are permanently lost. *(Mitigation: Enable **Redis AOF persistence**, use **replicated cache clusters**, or buffer writes through a durable queue like **Kafka**.)*
- **Best For:** High-throughput, write-heavy workloads where extreme write speed matters more than minor loss risk—such as **Instagram likes**, **YouTube view counters**, **real-time analytics**, **application logs**, and **live gaming leaderboards/scores**.

```mermaid
flowchart TD
    subgraph CA["Cache-Aside (Lazy Loading)"]
        A1["App"] -->|"1. Read -> Miss"| C1["Cache"]
        A1 -->|"2. Query DB"| D1[("DB")]
        A1 -->|"3. Populate"| C1
        A1 -.->|"Write: Update DB + DELETE Key"| D1
    end
    subgraph WT["Write-Through (Sync)"]
        A2["App"] -->|"1. Sync Write"| C2["Cache"]
        A2 -->|"1. Sync Write"| D2[("DB")]
    end
    subgraph WB["Write-Back (Async)"]
        A3["App"] -->|"1. Write & Return OK"| C3["Cache"]
        C3 -.->|"2. Async Batch Flush"| D3[("DB")]
    end
```

### Side-by-Side Comparison: Cache-Aside vs. Write-Through vs. Write-Back

| Pattern | How Writes Work | Read / Write Speed | Consistency & Risk | Best Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** | Update DB first -> **Delete** Cache key (populated lazily on next read). | **Reads:** Fast after 1st read (cold start miss). **Writes:** Normal (1 DB write + 1 cache delete). | **Eventual consistency** (needs TTL safety net against stale data). | **Read-heavy apps:** user profiles, product catalogs, blog posts. |
| **Write-Through ("Together")** | Write synchronously to **Cache AND DB**; return `OK` only after both succeed. | **Reads:** Very fast (always pre-warmed). **Writes:** Slow (2 synchronous writes). | **Strong consistency**; risks caching unread keys (needs LRU + TTL). | **Consistency-critical:** bank settings, orders, payments, inventory. |
| **Write-Back / Write-Behind ("Later")** | Write only to **Cache** -> instant `OK`; flush batches to DB asynchronously. | **Reads:** Very fast. **Writes:** Fastest (pure RAM speed). | **Eventual consistency** + **data-loss risk** if cache crashes before flush. | **Write-heavy:** likes, views, analytics, telemetry logs, game scores. |

### System Design Interview Tip
- **Never claim one caching pattern is universally best.** Always open with **"It depends on the read/write ratio and consistency requirements,"** and explain how real production systems **combine them** across different features of the same app:
  - *Example (Instagram / E-Commerce):* Use **Cache-Aside** for user profiles and product descriptions, **Write-Through** for order placement and payment status, and **Write-Back** for high-frequency post likes and view counters.

---

## 36. Cache Stampede (`07:17:54`)

### Definition
- A **Cache Stampede** (also called the **Thundering Herd** or **Dog-Pile Effect**) occurs when a heavily requested cached item expires or is evicted, causing thousands of concurrent requests to hit a **Cache Miss** at the exact same moment and simultaneously hammer the underlying database with the same expensive query.

### How a Cache Stampede Happens *(Midnight Sale Walkthrough)*
1. **Cached Hot Key:** During a midnight flash sale, `"Top 10 Deals"` (backed by a heavy **2-second** SQL aggregation query) is cached in Redis with a **5-minute TTL** (100,000 users get 1ms responses).
2. **Simultaneous Expiry (`05:00`):** At `05:00:00`, the TTL expires and Redis deletes the key.
3. **10,000 Concurrent Cache Misses:** Within milliseconds, 10,000 active users refresh the homepage, hit a Cache Miss, and **all 10,000 app threads fire the exact same 2-second query** directly at the Primary DB.
4. **Cascading Failure:**
   - Primary DB hits **100% CPU** and saturates its connection pool.
   - Queries stall and time out after 2–5 seconds.
   - Client/app retry logic fires *even more* duplicate queries at the dying DB.
   - **Result:** The database crashes completely—and because queries never finish, the cache never refills, trapping the system in a continuous outage loop.

```mermaid
flowchart LR
    subgraph Bad["Without Stampede Protection"]
        R1["10,000 Requests at 05:00 (TTL Expired)"] -->|"All 10,000 Miss"| DB1[("Primary DB: 100% CPU -> Crash!")]
    end
    subgraph Good["With Locking / Coalescing / SWR"]
        R2["10,000 Requests"] -->|"1 Lock Winner / Coalesced Query"| DB2[("Primary DB: 1 Query -> Refills Cache")]
        R2 -.->|"Others Wait or Get Stale-While-Revalidate"| C2["Redis Cache"]
    end
```

### 6 Solutions to Prevent Cache Stampede

| Solution | Mechanism & Real-World Analogy | Notes & Caveats |
| :--- | :--- | :--- |
| **1. Locking (Distributed Mutex / Single Flight)** | Only the **first** thread/server on a Cache Miss acquires a lock (always with a **lock TTL** so deadlocks can't occur if the holder crashes) and queries the DB; other concurrent requests wait briefly or poll cache until the winner populates it. *Analogy:* **1 waiter enters the kitchen** with an `"Occupied"` sign while other waiters wait outside. | Adds wait latency for concurrent callers; needs a distributed lock (e.g., Redis `SET lock:key NX PX 5000`) when running multiple app servers. |
| **2. Request Coalescing (In-Process Singleflight)** | Within a **single app server**, 500 concurrent requests for the same uncached key merge into **1 shared in-flight promise/future** executing 1 DB query and sharing the result with all 500 callers. *Analogy:* A **teacher writes the answer once on the whiteboard** for 40 students. | **Per-server only:** 20 app servers still send 20 DB queries (still far better than 10,000). Best paired with distributed **Locking** across servers (e.g., Go `singleflight` + Redis lock). |
| **3. TTL with Jitter (Randomized Expiration)** | Add a random offset to every key's base TTL (e.g., `300s +/- 30s` -> `4m40s`, `5m10s`, `5m25s`) so 1,000 keys cached together don't expire together. *Analogy:* Office workers leaving between **5:50–6:15 PM** instead of all 1,000 crowding the elevator at **6:00 PM** sharp. | **Almost zero drawbacks**—trivial to implement (`ttl = base_ttl + random(-jitter, +jitter)`). **Always use it** in production. |
| **4. Early Probabilistic Refresh (PER / XFetch)** | Before TTL actually expires, reads probabilistically trigger an early background refresh (probability rises as expiry nears; heavier queries refresh earlier). *Analogy:* **Refueling your car when the needle nears Reserve** before running dry. | Occasional unnecessary background refreshes; slightly harder math/logic to tune vs. TTL jitter. |
| **5. Stale-While-Revalidate (Soft vs. Hard TTL)** | Set a **Soft TTL** (freshness, e.g., 5 mins) and **Hard TTL** (retention, e.g., 15 mins). After Soft TTL passes, users instantly get the **slightly stale value** while **1 background worker** fetches fresh data. *Analogy:* **Reading yesterday's newspaper** until today's fresh paper arrives. | Built into CDNs, HTTP `Cache-Control`, and frontend libs. **Avoid for strict consistency data** (bank balances, ticket inventory). |
| **6. Cache Warming (Pre-Population)** | Proactively run background jobs to compute and load known hot keys into Redis **before** scheduled surges (midnight sales, IPL matches, ticket drops), refreshing periodically before expiry. | Requires knowing hot keys ahead of time (great for homepages/deals, not long-tail queries). |

### Production Best Practice *(Defense-in-Depth)*
Never rely on just one defense. In high-scale production systems, combine:
1. **TTL with Jitter** (spreads out expirations naturally)
2. **Stale-While-Revalidate** (keeps read latency near 0 ms during refreshes)
3. **Distributed Locking / Request Coalescing** (guarantees at most 1 DB query executes per key on cold misses)

---

## 37. Cache Eviction (`07:25:42`)

### Definition & Fridge Analogy
- **Cache Eviction** is the process by which a cache removes existing entries when its allocated memory reaches capacity so it can make room for newly arriving data.
- **Fridge Analogy:** A fixed-size **10-item fridge** cannot hold unlimited groceries—once all 10 slots are full, you must choose which item to remove before storing a new one. Because a cache cannot see the future, eviction policies use **past access patterns** (recency, frequency, or expiration) to predict which items are least likely to be needed again soon.

### Core Eviction Algorithms

#### 1. LRU (Least Recently Used)
- **Mechanism:** Evicts the item that has gone the **longest without being accessed** (read or written).
- **Real-World Analogy:** **Smartphone Recent Apps Switcher**—every time you open an app, it jumps to the front of the list; when memory gets tight, the OS closes the app sitting untouched at the very back.
- **Classic $O(1)$ Data Structure Implementation *(High-Frequency DSA / LLD Interview Question)*:**
  - **HashMap (`key -> Node`):** Provides $O(1)$ lookup to verify if a key exists and jump directly to its node in memory.
  - **Doubly Linked List (`Head <-> ... <-> Tail`):** Maintains access order in $O(1)$ without shifting elements:
    - **Head:** Most Recently Used (**MRU**) item.
    - **Tail:** Least Recently Used (**LRU**) item.
    - **On `get(key)` / `put(key)`:** Move the accessed/updated node straight to the **Head** ($O(1)$ pointer rewiring).
    - **On Eviction (Cache Full):** Drop the node at the **Tail** and delete its entry from the HashMap ($O(1)$).
- **Limitation:** Vulnerable to **scan pollution**—a single sequential scan of 10,000 one-time items can flush out genuinely hot, frequently used items.

```mermaid
flowchart LR
    HM["HashMap (O(1) Lookup: key -> Node)"] -.->|"Points directly to nodes"| H["HEAD (MRU: Most Recent)"]
    H <--> N2["Node B"] <--> T["TAIL (LRU: Evict First When Full)"]
    Acc["On get/put: Move Node to HEAD (O(1))"] -.-> H
```

#### 2. LFU (Least Frequently Used)
- **Mechanism:** Tracks an access counter for each key and evicts the item with the **lowest access count** (if multiple keys tie for the lowest count, ties are broken using **LRU**).
- **Walkthrough Example:** Suppose a 3-slot cache holds `A (5 hits)`, `B (2 hits)`, and `C (1 hit)`. When new item `D` arrives, **`C` (`1 hit`) is evicted**.
- **Best Use Cases:** Workloads with stable, consistently popular items—such as **top 100 e-commerce products**, **homepage banners**, and **static configuration assets**.
- **Major Pitfall — Cache Pollution:** An old viral item that accumulated **10 lakh (1,000,000) hits** yesterday can sit in RAM forever even after its popularity dies, blocking brand-new trending items (starting at `1 hit`) from staying cached.
- **Fix — Frequency Decay:** Periodically halve or decrement historical access counters over time so old hits fade away and fresh trending items compete fairly.

*(Other standard algorithms include **FIFO** [First-In, First-Out], **Random**, and **ARC / W-TinyLFU** [used in libraries like Caffeine to combine recency + frequency].)*

### Redis Eviction Configuration (`maxmemory` + `maxmemory-policy`)
In Redis, eviction triggers automatically once memory usage hits **`maxmemory`**, governed by **`maxmemory-policy`**:

| Redis Eviction Policy | Target Keys | Behavior When `maxmemory` Is Reached |
| :--- | :--- | :--- |
| **`noeviction`** *(Default)* | None | **Evicts nothing.** Rejects new write commands (`SET`, `LPUSH`, etc.) with an `OOM` (Out of Memory) error while continuing to serve reads. Use for non-replaceable data (queues/locks). |
| **`allkeys-lru`** *(Most Common)* | **All keys** | Evicts the **Least Recently Used** keys across the entire keyspace—ideal for general-purpose caching. |
| **`volatile-lru`** | Only keys **with a TTL** (`EXPIRE`) | Evicts the **Least Recently Used** keys among those that have an expiration set (protects permanent keys). |
| **`allkeys-lfu`** | **All keys** | Evicts the **Least Frequently Used** keys across the entire keyspace (with built-in counter decay). |
| **`volatile-lfu`** | Only keys **with a TTL** | Evicts the **Least Frequently Used** keys among those with an expiration set. |
| **`volatile-ttl`** | Only keys **with a TTL** | Evicts keys with the **shortest remaining Time-To-Live** (closest to expiring anyway). |
| **`allkeys-random` / `volatile-random`** | All keys / TTL keys | Randomly selects keys to evict—lowest CPU overhead when all keys have roughly equal access probability. |

- **How Redis Optimizes Memory & CPU:** Maintaining a true global doubly linked list across millions of keys wastes significant pointer RAM. Instead, Redis uses **Approximated LRU / LFU**—it randomly samples a small pool of keys (default `maxmemory-samples 5`), evicts the worst candidate from that sample, and includes a **built-in logarithmic counter + time-based decay** in its LFU implementation.

---

## 38. CDN — Content Delivery Network (`07:30:46`)

### Definition
- A **CDN (Content Delivery Network)** is a geographically distributed network of proxy/cache servers—called **Edge Servers**—deployed across strategic global locations known as **Points of Presence (PoPs)** (e.g., Mumbai, Delhi, Chennai, Singapore, London, Frankfurt).
- Its primary job is to store copies of static and cacheable content physically closer to end users so requests do not have to travel across continents to the central **Origin Server**.

### The Core Problem: Physical Latency & Origin Overload
- Suppose your **Origin Server** is hosted in the US (`us-east-1`), and a user in **Kolkata, India** opens your web app:
  - Every packet travels halfway around the globe over undersea cables, adding **200–300 ms per round trip**.
  - Modern web pages load dozens of assets (HTML, JS bundles, CSS, fonts, images, video thumbnails), multiplying that delay into seconds of load time.
  - Serving millions of global users directly from one origin server also **overloads origin CPU/bandwidth** and creates **massive cloud egress bandwidth bills**.

### How a CDN Works *(Request Flow: Hit vs. Miss)*

```text
1. Cache Hit:   User (Kolkata) --> Nearest PoP (Mumbai/Chennai) --> Instant Response (<15 ms)

2. Cache Miss:  User (Kolkata) --> Nearest PoP (Mumbai) [Miss]
                                        |
                                        v
                                   Origin Server (US) --> Returns Asset --> PoP caches copy --> User
```

```mermaid
flowchart LR
    U["User (Kolkata)"] -->|"Geo-DNS / Anycast BGP"| PoP["Nearest CDN Edge (Mumbai / Chennai PoP)"]
    PoP -->|"Cache Hit (10-20 ms; ~90% of traffic)"| U
    PoP -->|"Cache Miss -> Fetch Once & Cache"| Orig["Origin Server (US)"]
```

1. **Intelligent Edge Routing (Geo-DNS / Anycast):** When a user requests `cdn.example.com/banner.jpg`, **Geo-DNS** or **Anycast BGP routing** automatically directs the request to the closest, healthiest PoP (e.g., Mumbai or Chennai).
2. **Edge Cache Hit:** If the PoP already holds a valid copy, it serves it from edge memory/SSD in **10–20 ms**—the Origin Server never sees the request.
3. **Edge Cache Miss:** If the PoP lacks the file (or its TTL expired), the Edge Server fetches it **once** from Origin, saves a local regional copy, and returns it to the user. Subsequent regional users get instant **Cache Hits**.

**Key Benefits at Scale:**
- **~90%+ Drop in Origin Load & Bandwidth Costs:** Offloads the vast majority of static traffic from origin infrastructure.
- **Sub-20ms Global Latency:** Serves users from a nearby city rather than an overseas data center.
- **DDoS Absorption & Edge Security:** Absorbs massive volumetric DDoS floods across hundreds of distributed PoPs before malicious traffic reaches origin (often paired with WAF & TLS termination).
- **High Availability & PoP Failover:** If one PoP goes offline, Anycast automatically reroutes users to the next-nearest healthy PoP.

### Pull CDN vs. Push CDN

| Type | How Content Reaches Edge Servers | Best Use Cases | Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Pull CDN** *(Most Common)* | **On-demand (Lazy):** You point the CDN to your Origin URL; edge servers automatically pull and cache files on the **first Cache Miss** and keep them until TTL expires. | Websites, SaaS apps, e-commerce catalogs, apps with user-uploaded media, general static assets. | Zero manual upload management, but the **first regional user** after expiry pays a Cache Miss latency penalty. |
| **Push CDN** | **Proactive (Pre-populated):** You explicitly upload/push files directly to CDN storage ahead of time before users request them. | Large, planned high-traffic releases where cold misses hurt—**game patches**, **OS/software updates**, **major OTT movie/series premieres**, large binaries. | Guarantees **100% instant Cache Hits** from second zero, but requires manual storage management and old-file cleanup. |

### Cache Freshness, Invalidation & Cache Busting
CDNs control caching duration via HTTP response headers from Origin:
- **`Cache-Control: public, max-age=86400`:** Allows browsers and CDN PoPs to cache the asset for `86,400 seconds` (1 day) without revalidating at Origin.
- **`Cache-Control: no-store` / `private`:** Explicitly forbids shared CDN edge servers from caching sensitive or user-specific responses.

**How to Deploy Updated Assets (e.g., New Website Logo / JS Bundle) Without Stale Files:**
1. **CDN Purge / Invalidation:** Instruct the CDN via dashboard/API to delete cached paths (e.g., `/app.js`) across all global PoPs. *Caveat:* Can take seconds to minutes to propagate globally and often incurs extra invalidation costs at scale.
2. **File Versioning / Cache Busting *(Preferred Best Practice)*:** Embed a version number or content hash directly into the filename—e.g., `app.v1.js -> app.v2.js` (or `main.8f3a9c.js`). Because the URL changes, the CDN treats it as a brand-new asset and fetches it immediately—letting you set huge TTLs (`max-age=31536000`, 1 year) on JS/CSS bundles with **zero invalidation delay** *(automated by React, Next.js, Vite, and Webpack)*.

### What to Cache vs. What Never to Cache
- **Always Cache on CDN:** Images, product photos, avatars, icons; video files & HLS/DASH adaptive streaming chunks (**Netflix, Disney+ Hotstar, YouTube**); bundled JS, CSS stylesheets, web fonts (`.woff2`), and static HTML pages.
- **Never Cache on Public CDN Edge:** User-specific, authenticated, or real-time transactional data—such as **shopping carts**, **bank account balances**, **user profile settings**, and **checkout/payment APIs** (caching one user's response for another is a critical security breach).

### Major CDN Providers
- **Cloudflare** | **Akamai** *(largest legacy global edge footprint)* | **AWS CloudFront** | **Fastly** *(instant purges & edge compute)* | **Google Cloud CDN**

---

## 39. Edge Computing (`07:35:59`)

### Definition
- **Edge Computing** is a distributed computing paradigm that brings **computation, code execution, and real-time decision-making** physically closer to the source of data generation (end users, IoT sensors, vehicles, or local edge nodes) rather than sending every raw byte back to a centralized cloud data center.

### The Core Motivation *(Self-Driving Car Analogy)*
- Imagine an autonomous car traveling at **80 km/h** (~22 meters per second) when a pedestrian suddenly steps onto the road:
  - Sending camera/LiDAR frames over cellular to a distant cloud server (`100–300 ms` round trip) to ask *"Should I brake?"* means the car moves **2 to 6+ meters** before getting an answer—causing a fatal crash (and if the network drops, the car is blind).
  - **Solution:** Object detection and emergency braking must execute **locally on the car's onboard edge computer** in single-digit milliseconds, while non-urgent telemetry (trip summaries, map updates) syncs to the cloud later.

### CDN vs. Edge Computing

| Dimension | CDN (Content Delivery Network) | Edge Computing |
| :--- | :--- | :--- |
| **What Moves Closer** | **Static Content / Data** (images, videos, CSS, JS bundles) cached at regional PoPs. | **Computation / Logic** (custom code, ML inference, routing, auth checks) run near the user or device. |
| **Relationship** | The simplest, read-only form of edge infrastructure. | Full evolution of the edge—running programmable code on devices, local gateways, cell towers, or CDN edge nodes. |
| **Examples** | Cloudflare CDN, AWS CloudFront, Akamai serving cached `.mp4` chunks or `.js` files. | **Cloudflare Workers**, **AWS Lambda@Edge**, Fastly Compute, onboard IoT/vehicle processors. |

### 4 Real-World Production Examples
1. **Self-Driving Cars *(Onboard Edge)*:** Onboard GPUs/NPUs process camera, radar, and LiDAR streams locally in real time for lane keeping, obstacle avoidance, and braking without relying on internet connectivity.
2. **Smart CCTV & Security Cameras *(Bandwidth Filtering)*:** Instead of streaming 24/7 raw 4K video to the cloud (wasting massive bandwidth/storage), an on-camera AI chip runs local motion/person detection and uploads **only the 10-second clips where movement occurs**.
3. **Industrial / Factory IoT Sensors *(Instant Safety Shutdown)*:** Sensors monitoring turbine temperature or pressure trigger an **instant local shutdown** via a local edge gateway the millisecond overheating is detected—preventing explosions without waiting for cloud round-trips.
4. **Website & API Edge Functions *(CDN Edge Compute)*:** Lightweight serverless functions (**Cloudflare Workers**, **AWS Lambda@Edge**) run inside CDN PoPs milliseconds from the user to handle:
   - **Geo-redirects & localization** (routing users to `/in` or `/eu` before hitting origin)
   - **Edge JWT authentication / token verification** (blocking unauthorized traffic at the edge)
   - **Zero-latency A/B testing & feature flags** (assigning experiment buckets without origin round-trips)

```mermaid
flowchart LR
    subgraph Edge["The Edge (Milliseconds / Local / Offline-Capable)"]
        Car["Self-Driving Car (Instant Braking)"]
        Cam["Smart CCTV (Motion Filter -> Clips Only)"]
        IoT["Factory IoT Gateway (Instant Shutdown)"]
        Fn["Cloudflare Workers / Lambda@Edge (Auth, Redirects, A/B)"]
    end
    Edge -->|"Only Summaries, Filtered Clips & Heavy Jobs"| Cloud["Centralized Cloud (DB Transactions, ML Training, Batch Analytics)"]
```

### Pros & Cons *(System Design Trade-Offs)*

| Benefits (Pros) | Challenges & Limitations (Cons) |
| :--- | :--- |
| **1. Millisecond / Sub-Millisecond Latency:** Eliminates long-haul round trips to centralized cloud regions. **2. Massive Bandwidth & Cloud Cost Savings:** Filters and aggregates raw data locally instead of streaming everything upstream. **3. Offline / Partition Resilience:** Critical devices (cars, factories, retail POS) keep operating even if internet drops. **4. Data Privacy & Compliance:** Sensitive data (biometrics, medical readings, raw CCTV) stays local or anonymized on-device/in-country. | **1. Constrained Compute & Memory:** Edge/IoT nodes have strict CPU, RAM, battery, and execution-time caps (e.g., Workers allow only milliseconds of CPU per request). **2. Fleet Management Complexity:** Deploying updates, monitoring, and debugging across thousands/millions of edge nodes is hard. **3. Wider Attack Surface:** Physical field devices (cameras, sensors, routers) face physical tampering risk. **4. Edge Data Consistency:** Keeping state synced across hundreds of edge nodes is hard (usually read-heavy or eventually consistent KV stores). |

### System Design Interview Rule of Thumb
> **"Run latency-sensitive, lightweight work at the Edge; run heavy, stateful, or batch processing in the Cloud."**  
> *(e.g., verify auth tokens, route traffic, and detect immediate anomalies at the Edge; run complex DB transactions, analytics pipelines, and ML training in the Cloud.)*

# Module 6: Messaging, Distributed Coordination & Consistency

## 40. Message Queue (`07:39:36`)

### Definition
- A **Message Queue** is an asynchronous communication middleware component sitting between services, allowing a **Producer** (sender) to publish messages/events onto a durable buffer (**Queue**) so one or more **Consumers** (workers/services) can pick them up and process them independently at their own pace.

### The Core Problem: Synchronous Bottlenecks *(Swiggy 11 PM Biryani Order)*
Imagine clicking **"Place Order"** for biryani on Swiggy at 11:00 PM. Behind the scenes, placing an order triggers four downstream tasks:
1. Notifying the restaurant (tablet alert)
2. Assigning a delivery rider
3. Sending an SMS/push confirmation
4. Generating the PDF invoice

If the **Order Service** calls all four services **synchronously** one after another:
- **Cumulative Latency (~30s Wait):** The user's screen freezes with a loading spinner until the slowest downstream service finishes (`Payment 1s + Restaurant 2s + Notification 1s...`).
- **Cascading Failures:** If the non-critical **SMS Service** is down or timing out, the entire checkout fails—meaning **you don't get your biryani just because an SMS couldn't be sent**.
- **Tight Coupling:** Adding any new feature (e.g., **Loyalty Points** or **Analytics**) forces engineers to modify and risk breaking the core `Order Service`.

### Real-World & Kitchen Analogies

| Analogy | Synchronous Processing | Asynchronous Processing (Message Queue) |
| :--- | :--- | :--- |
| **Communication** | **Phone Call:** You dial and stay blocked on the line doing nothing until the other person picks up and finishes talking. | **WhatsApp Message:** You hit send and immediately move on with your work; the recipient reads and replies whenever free. |
| **Restaurant Kitchen** | The waiter stands frozen in front of the chef waiting 20 minutes for Biryani #1 before taking Table 2's order. | The **Waiter (Producer)** clips the order slip onto the **Order Counter Rail (Queue)** and immediately serves other tables, while the **Chef (Consumer)** pulls slips and cooks at their own steady pace. |

### How Asynchronous Flow Works *(With Message Queue)*

```text
User ("Place Order") --> Order Service (Producer) --> [ Message Queue / Broker ]
                              |                                 |
                        ("Order Placed"                  +------+------+----------+----------+
                         in ~50 ms!)                     v      v      v          v          v
                                                    Restaurant Rider  SMS      Invoice    Analytics
                                                     Service  Service Service  Service     Service
                                                    (Consumers processing independently)
```

```mermaid
flowchart LR
    U["User Taps Place Order"] --> OS["Order Service (Producer)"]
    OS -->|"Returns in ms: Order Placed"| U
    OS -->|"Enqueue: Order #12345"| MQ["Message Queue / Broker"]
    MQ --> RS["Restaurant Service"] & DS["Delivery Rider Service"] & NS["Notification / SMS"] & INV["Invoice Service"] & AS["Analytics Service"]
```

1. **Order Service** saves the order in the database, pushes an `OrderCreated` (`Order #12345`) message into the **Message Queue**, and immediately returns **`"Order Placed"` in milliseconds**.
2. Downstream **Consumers** (Restaurant, Rider, Notification, Invoice, Analytics/Loyalty services) independently pull from the queue and execute their tasks in the background.

### 5 Major System Design Benefits
1. **Millisecond UI Response:** Decouples instant user confirmation from slow background I/O (PDF generation, third-party SMS gateways, email delivery).
2. **Downtime Resilience & Automatic Retries:** If the Notification/SMS service crashes for 10 minutes, messages persist safely inside the queue; once the service recovers, it drains the backlog and sends the SMS—zero lost orders.
3. **Traffic Spike Shock Absorber (Load Leveling):** During flash surges (New Year's Eve, IPL Final), orders flood into the queue at 50,000/sec while consumers drain them steadily at sustainable DB capacity instead of crashing downstream services.
4. **Loose Coupling & Easy Extensibility:** Adding a **Loyalty Points Service** or **Fraud Detection Service** requires **zero edits** to `Order Service`—the new service simply subscribes to `OrderCreated`.
5. **Independent Horizontal Scaling:** If invoice generation lags during dinner rush, you auto-scale **only** `Invoice Consumer` workers without touching `Order Service`.

### Popular Message Queue & Event Streaming Tools

| Tool | Model & Strength | Best Use Cases |
| :--- | :--- | :--- |
| **Amazon SQS** | Fully managed, serverless pull-based queue (Standard & FIFO queues). | AWS microservices needing zero-maintenance task queues and decoupled background jobs. |
| **RabbitMQ** | Traditional broker with smart routing (exchanges, routing keys, DLQs); deletes messages once acknowledged. | Complex task routing, priority queues, background worker jobs, RPC-style messaging. |
| **Apache Kafka** | High-throughput **distributed event streaming log**; retains messages for days/weeks so multiple consumer groups can replay events independently. | Massive-scale event streaming, real-time analytics, audit logs, event-driven microservice architectures. |

### Key Production Patterns to Know
- **Dead-Letter Queue (DLQ):** If a message fails repeatedly (e.g., malformed JSON after 3–5 retries), move it to a separate **DLQ** so it doesn't block healthy messages in the main queue *(Section 43)*.
- **Idempotent Consumers:** Because queues typically guarantee **at-least-once delivery** (network glitches can deliver the same message twice), consumers must be **idempotent** (checking `order_id` before crediting loyalty points or charging a card twice — *Section 53*).

---

## 41. YouTube Video Upload Message Queue (`07:44:50`)

### Scale & Scenario
- Globally, creators upload **5+ hours of new video every minute** onto YouTube.
- Uploading a **2 GB raw video** and waiting synchronously for transcoding (`360p`, `480p`, `720p`, `1080p`, `4K`), thumbnail extraction, copyright scanning, and subtitle generation would freeze the browser for 10–30+ minutes (and a crash mid-way forces restarting from zero).
- Instead, within **~2 seconds**, YouTube responds *"Processing... You can close this tab"* and executes the pipeline asynchronously in the background.

### Step 1: The Golden Rule — Never Put Large Files in a Message Queue
- **Anti-Pattern:** Pushing a 2 GB binary file into Kafka, RabbitMQ, or SQS crashes broker RAM/disk, saturates network bandwidth, and violates message size limits (e.g., SQS caps at `256 KB`; Kafka defaults to `1 MB`).
- **The Claim-Check Pattern *(Correct Flow)*:**
  1. **Upload Binary to Object Storage:** Client uploads the 2 GB raw video directly to distributed blob storage (**Amazon S3 / GCS**, via chunked multipart upload).
  2. **Save Metadata in Database:** **Upload Service** writes a DB record with `status = 'PROCESSING'`.
  3. **Enqueue Lightweight Pointer:** Upload Service publishes **only a tiny JSON metadata message** (`< 1 KB`, like a waiter placing an order slip instead of carrying the dish) into the queue:
```json
{
  "videoId": "vid_98765",
  "location": "s3://raw-uploads-bucket/2026/12/vid_98765.mp4",
  "uploaderId": "user_101"
}
```

### Step 2: Pub/Sub Pattern *(Fan-Out to Parallel Pipelines)*
- **WhatsApp Group Analogy:** Posting one message in a group delivers it simultaneously to every member—no one messages each member individually.
- **How It Works:** Upload Service publishes a single `video.uploaded` event to a **Pub/Sub Topic** (e.g., Kafka Topic or AWS SNS fanning out to multiple SQS queues). Four independent services subscribe and run **in parallel**:
  1. **Transcoding Service** (encodes multiple resolutions & bitrates)
  2. **Thumbnail Generator** (extracts key frames and preview thumbnails)
  3. **Copyright / Content ID Check** (scans audio/video fingerprints)
  4. **Subtitle / Speech-to-Text Service** (generates closed captions & transcripts)
- **Zero-Coupling Extensibility:** Adding a new **AI Chapters Service** or **Content Moderation Service** requires simply subscribing to `video.uploaded` with **zero changes** to Upload Service.

### Step 3: Competing Consumers Pattern *(Parallel Chunk Processing)*
- **10 Bank Counters Analogy:** Instead of 10 separate lines where one slow customer stalls everyone behind them, all customers stand in **1 single queue** and move to whichever of the **10 bank counters** frees up next.
- **How YouTube Accelerates Encoding:**
  1. A **Splitter Worker** breaks a 1-hour video into **360 small 10-second segments** (`seg_001.mp4 ... seg_360.mp4`).
  2. All 360 segment tasks enter a **Segment Transcoding Queue**.
  3. Hundreds of stateless **Transcoding Workers** act as **Competing Consumers**—each grabs whichever segment is next, encodes it, and uploads the output chunk (**each segment processed by at most one worker**).
  4. **Why `360p` Finishes Before `4K`:** Lower-resolution chunks (`360p`/`480p`) need far less CPU compute per segment than `1080p`/`4K` HDR chunks—so `360p` drains in seconds and goes live first while `4K` workers finish in the background.

### Step 4: Fault Tolerance, DLQs & Event-Driven Chaining

```text
[Upload Service] --> S3 (2GB Video) + DB (status=PROCESSING)
       |
       v (Pub/Sub: video.uploaded)
+------+--------------+------------------+------------------+
v                     v                  v                  v
[Transcode Splitter] [Thumbnail]    [Copyright Check]  [Subtitles]
  | (360 x 10s chunks)
  v (Competing Consumers)
[Worker 1] [Worker 2] ... [Worker N] --(fail 3x)--> [Dead-Letter Queue (DLQ)]
  | (All segments ACKed & merged)
  v (Event: video.published)
[Notifications] + [Search Indexing] + [Recommendation Engine]
```

```mermaid
flowchart TD
    UP["Upload Service"] -->|"Store 2GB File"| ST["Object Storage (S3) & DB (status=PROCESSING)"]
    UP -->|"Publish: video.uploaded"| TOP["Pub/Sub Topic"]
    TOP --> TR["Transcoding"] & TH["Thumbnail"] & CR["Copyright"] & SB["Subtitles"]
    TR -->|"360 x 10s Segments"| SQ["Segment Queue (Competing Consumers)"]
    SQ --> W1["Worker 1"] & W2["Worker 2"]
    W1 -.->|"Poison Segment (fail 3x)"| DLQ["Dead Letter Queue (DLQ)"]
    TR -->|"video.published"| BUS["Event Bus"]
    BUS --> NOTIF["Notifications"] & SRCH["Search Index"] & REC["Recommendations"]
```

| Mechanism | How It Ensures Reliability & Scale |
| :--- | :--- |
| **ACK & Visibility Timeout *(Crash Recovery)*** | The queue deletes a segment message **only after** the worker sends an explicit **`ACK`**. If **Segment #47's worker crashes** mid-encode, the **Visibility Timeout** expires without an `ACK`, and the queue automatically re-exposes Segment #47 for another healthy worker to pick up. |
| **Dead-Letter Queue (DLQ)** | If a corrupted segment (poison pill) crashes workers **2–3 times** (`maxReceiveCount`), the queue stops retrying and moves it to a **DLQ** so healthy videos aren't blocked while engineers inspect the failure. |
| **Event-Driven Completion Chain** | Each finished stage emits events (`video.transcoded`, `copyright.checked`); once all segments merge, DB updates to `PUBLISHED` and emits **`video.published`**, triggering **Subscriber Notifications**, **Search Indexing (Elasticsearch)**, and **Recommendations** (*domino effect*). |
| **Queue-Depth Auto-Scaling** | Monitoring tracks **Queue Depth** (backlog size). During evening or New Year's Eve upload spikes, high queue depth automatically **Auto-Scales** hundreds of extra workers, then scales back down at night to save cloud cost. |

---

## 42. Kafka vs RabbitMQ (`07:51:30`)

### Overview
Both **Apache Kafka** and **RabbitMQ** enable asynchronous, decoupled communication between microservices, but they are built on fundamentally different architectures:
- **RabbitMQ:** A traditional **Message Broker** (*"Smart Broker, Simple Consumer"*).
- **Apache Kafka:** A **Distributed Event Streaming Platform** (*"Simple Broker, Smart Consumer"*).

### 1. RabbitMQ *("Smart Post Office / Courier Service")*
- **Core Metaphor:** Like a courier parcel—once delivered and signed for, it leaves the post office and cannot be re-requested later.
- **How It Works:**
  1. **Producer** publishes a message to an **Exchange** with a routing key/headers (not directly to a queue).
  2. The **Exchange** evaluates routing rules (**Direct**, **Topic**, **Fanout**, or **Headers**) and routes the message into the target **Queue(s)** (e.g., `order.created` -> `Payment Queue` + `Email Queue`).
  3. The broker **pushes** messages to subscribed **Consumers** (using prefetch limits so slow workers aren't overwhelmed).
  4. Once the consumer sends an **`ACK`**, RabbitMQ **permanently deletes** the message from the queue.
- **Design Philosophy:** **Smart Broker, Simple Consumer**—the broker tracks message state, executes complex routing/retries, and deletes consumed messages while consumers just execute tasks.

### 2. Apache Kafka *("Append-Only Diary / Newspaper Archive")*
- **Origin & Core Metaphor:** Built by **LinkedIn** as a high-throughput distributed commit log—like an append-only diary or newspaper archive where past editions stay on the shelf for anyone to read at their own pace.
- **How It Works:**
  1. **Producer** appends immutable events to a logical **Topic** (e.g., `orders`, `payments`, `user-clicks`).
  2. Each **Topic** is split into multiple **Partitions** distributed across **Kafka Brokers**—this partitioning is Kafka's **horizontal scaling superpower**, enabling **millions of messages per second** and parallel consumption.
  3. **Consumers** **pull** batches at their own speed and track position using a numeric bookmark called an **Offset** (e.g., `Offset #4205`).
  4. Events are **not deleted when read**—they stay persisted on disk for a configured **retention period** (e.g., **7 days**, 30 days, or indefinitely via log compaction).
- **Key Superpowers:**
  - **Event Replay:** After fixing a bug or launching a new service (e.g., a brand-new `Analytics Service`), a consumer can reset its offset back to `0` (or days ago) and replay historical events—impossible in RabbitMQ because read messages are deleted.
  - **Independent Consumer Groups:** Multiple distinct services (`Notification Service`, `Analytics Service`) read the exact same `orders` topic independently at their own pace with separate offsets and zero interference.
- **Design Philosophy:** **Simple Broker, Smart Consumer**—Kafka focuses purely on ultra-fast sequential disk I/O and log append/read, while consumers manage their own offsets and state.

```mermaid
flowchart LR
    subgraph RMQ["RabbitMQ (Smart Broker, Push)"]
        RP["Producer"] --> EX["Exchange (Direct / Topic / Fanout)"] --> RQ1["Payment Q"] & RQ2["Email Q"]
        RQ1 -->|"Push + Delete on ACK"| RC1["Consumer"]
    end
    subgraph KFK["Apache Kafka (Smart Consumer, Pull + Replay)"]
        KP["Producer"] --> KT["Topic: orders"] --> P0["Partition 0"] & P1["Partition 1"]
        P0 -->|"Pull via Offset (Retained 7d)"| CG1["Consumer Group: Notifs"]
        P1 -->|"Replayable History"| CG2["Consumer Group: Analytics"]
    end
```

### Side-by-Side Comparison

| Feature | RabbitMQ | Apache Kafka |
| :--- | :--- | :--- |
| **Metaphor** | Smart Post Office / Courier Service | Append-Only Diary / Newspaper Archive |
| **Philosophy** | **Smart Broker, Simple Consumer** | **Simple Broker, Smart Consumer** |
| **Delivery Model** | **Push-based** (broker pushes to consumers) | **Pull-based** (consumers pull via **Offsets**) |
| **Retention** | **Deleted immediately after `ACK`** | **Retained for a retention period** (e.g., 7 days) after reads |
| **Throughput** | **Tens of thousands** of messages/sec | **Millions** of messages/sec (scaled horizontally via **Partitions**) |
| **Routing & Replay** | **Flexible Exchange routing** (Direct, Topic, Fanout); **No replay** once ACKed | **Simple Topic/Partition** structure; **Full Replay** & multi-group reads |
| **Ordering** | Per-queue ordering (breaks with parallel competing consumers) | Strict ordering **within each Partition** (using Partition Key like `order_id`) |
| **Best Use Cases** | Background task queues (emails, PDFs, image resizing), complex routing, priority queues, per-message TTL & DLX | High-volume event streams (clickstreams, logs, IoT/GPS telemetry), real-time analytics, event sourcing & audit logs needing replay |

### Production Reality & Managed Alternatives
- **Using Both Together:** Many large companies run **both** in the same architecture—**Kafka** as the central event backbone (clickstreams, order events, analytics) and **RabbitMQ** for fine-grained background worker queues (email dispatch, PDF invoicing, retry delays).
- **Managed Cloud Alternatives:** **Amazon SQS** *(managed queue alternative to RabbitMQ)* / **Amazon SNS + SQS** *(Pub/Sub fan-out)* | **Amazon MSK / Confluent Cloud** *(managed Kafka)* | **Google Cloud Pub/Sub**.

---

## 43. DLQ — Dead Letter Queue (`07:56:16`)

### Definition
- A **Dead-Letter Queue (DLQ)** is a secondary, isolated holding queue (*"parking area for failed messages"*) where messages that fail processing repeatedly after a configured retry limit are automatically routed—preventing poison messages from blocking healthy traffic in the main queue while ensuring zero customer orders/data are lost.
- **Scenario:** You place a Swiggy order -> `order.placed` enters the queue -> Payment Service fails to process it because the Payment Gateway is down or the payload is invalid. How do we prevent losing the order or stalling the queue?

### The 2 Types of Message Failures

| Failure Type | Cause & Examples | How the System Should Handle It |
| :--- | :--- | :--- |
| **1. Transient Failure** *(Temporary)* | External service timeout, brief network glitch, temporary DB lock/busyness, or rate limit (`429`). | **Retry with backoff:** Usually resolves itself and succeeds once the dependency recovers. |
| **2. Permanent Failure ("Poison Message")** | Corrupted/malformed JSON payload, missing required field (`order_id` is `null`), invalid schema, or unhandled `NullPointerException` bug. | **Route to DLQ:** Even 100 retries will fail **100/100 times**; must be moved out of the main queue so it stops blocking healthy messages. |

### Retry Protection Strategy *(Before Moving to DLQ)*
Never retry failed messages immediately in a tight loop—if a payment gateway or DB is struggling, thousands of instant retries create a **Thundering Herd / Retry Storm** that crushes the recovering service (like a crowd rushing a store gate). Combine three mechanisms:
1. **Exponential Backoff:** Double the wait delay after each failed attempt (`1s -> 2s -> 4s -> 8s`) so downstream services get breathing room to recover (like calling a friend who doesn't answer: wait 1 min -> 5 min -> 30 min).
2. **Jitter (Randomness):** Add a small random variance to each backoff interval (e.g., `4.2s`, `3.7s`, `4.5s` instead of all workers retrying at `4.0s` sharp) to desynchronize retry waves.
3. **Max Retries (`maxReceiveCount`):** Cap retry attempts at **3 to 5 tries**. Once exceeded, classify the message as a poison message and move it to the **DLQ**.

### The 3-Step DLQ Operational Workflow

```text
[Main Queue] --(Fails 3-5x with Backoff + Jitter)--> [Dead-Letter Queue (DLQ)]
                                                               |
      +--------------------------------------------------------+
      v
1. Alert Engineers (PagerDuty / Slack when DLQ depth > 0)
      |
      v
2. Investigate Root Cause (Bad payload vs. application code bug)
      |
      v
3. Fix & Redrive (Replay cleaned messages back into Main Queue)
```

```mermaid
flowchart TD
    MQ["Main Queue"] --> C["Consumer"]
    C -->|"Success"| ACK["ACK (Done)"]
    C -->|"Fail"| CHK{"Retries < Max (3-5)?"}
    CHK -->|"Yes"| EB["Wait: Exponential Backoff + Jitter"] --> MQ
    CHK -->|"No (Poison Message)"| DLQ["Dead Letter Queue (DLQ)"]
    DLQ --> AL["1. Alert (Slack / PagerDuty)"] --> INV["2. Investigate (Payload vs Bug)"] --> RD["3. Redrive to Main Queue"] --> MQ
```

1. **Alert:** Configure monitoring alarms (CloudWatch / Datadog / Prometheus) to notify on-call engineers via Slack or PagerDuty the moment `DLQ message count > 0` (or crosses a threshold).
2. **Investigate:** Inspect the failed message body, headers, and stack trace in the DLQ to see if it was a **bad client payload** (patch/clean the JSON) or a **consumer code bug** (deploy a bugfix first).
3. **Redrive (Replay):** Once fixed, trigger a **DLQ Redrive** to move messages safely back into the main queue for normal reprocessing—recovering affected orders without data loss.

### Platform Support & Crucial Pairing Rule

| Platform | How DLQ Is Implemented |
| :--- | :--- |
| **RabbitMQ** | Native **Dead-Letter Exchange (`DLX`)** configured via `x-dead-letter-exchange` on queues; rejected (`NACK` without requeue) or expired messages route automatically to the DLQ. |
| **Amazon SQS** | Native **Redrive Policy** on the source queue specifying `deadLetterTargetArn` and **`maxReceiveCount`** (e.g., `3`), plus a one-click **Start DLQ Redrive** in AWS Console. |
| **Apache Kafka** | No built-in DLQ out of the box—implemented via a **custom Retry Topic** (with delayed consumers) and a **DLQ Topic** (`orders-dlq`) where error handlers publish unprocessable records. |

- **Crucial Production Pairing — Idempotent Consumers:** Because retries and DLQ redrives guarantee **at-least-once delivery** (a worker might partially charge a card before crashing and later replay the message), always make consumers **idempotent** (checking a unique `idempotency_key` / `order_id` in Redis or the DB) so replaying a message never double-charges a customer *(Section 53)*.

---

## 44. Consistent Hashing (`08:00:14`)

### Definition
- **Consistent Hashing** is a distributed hashing technique that maps both **servers (nodes)** and **data keys** onto a fixed circular hash space (a **Hash Ring**) so that adding or removing a server requires remapping only a minimal fraction of keys ($\approx \frac{K}{N}$), rather than reshuffling nearly the entire dataset.

### The Problem: Why Standard Modulo Hashing Fails (`hash(key) % N`)
- Suppose Instagram stores millions of photos across **4 cache/storage servers** (`N = 4`) using `server = hash(photo_id) % 4` (similar to assigning students to 4 school sections A, B, C, D via `roll_number % 4`):
  - `hash("photo_10") % 4 = 2` -> **Server 2**
  - `hash("photo_11") % 4 = 3` -> **Server 3**
- **The Diwali Traffic Spike (`N = 4 -> N = 5`):** Traffic surges on Diwali, so you scale out and add **Server 5**. Every lookup now computes `hash(photo_id) % 5`:
  - `hash("photo_10") % 5 = 0` -> **Moves to Server 0!**
  - `hash("photo_11") % 5 = 1` -> **Moves to Server 1!**
- **Catastrophic Impact:** Almost **~75–80%+ of all keys remap** to different servers simultaneously—like reassigning nearly every student across school sections `A–D` just because you opened **Section E**. In production, this triggers **massive data migration** across shards or a **near-100% Cache Miss storm** that crashes the database.

### How Consistent Hashing Works *(Hash Ring / Clock & Tea Stall Analogy)*
Imagine a circular hash space ranging from **$0$ to $2^{32} - 1$** (wrapped around like a **12-hour clock**, or a circular road lined with tea stalls where `2^32 - 1` meets `0` at `12:00`):

```text
                  Server A (12:00)
                  /              \
    Server D (9:00)              Server B (3:00)
                  \              /
                   \   [Photo X @ 4:00] --> walks clockwise to Server E (5:00)
                    \          /
                  Server C (6:00) <-- Server E (5:00) [Newly Added!]
```

```mermaid
flowchart LR
    A["Server A (12:00)"] --> B["Server B (3:00)"] --> P["Photo X (4:00)"]
    P -->|"Walk Clockwise -> First Server"| E["New Server E (5:00): Only 3:00-5:00 (~K/N) moves"]
    E --> C["Server C (6:00)"] --> D["Server D (9:00)"] --> A
```

1. **Place Servers on the Ring:** Hash each server's IP/ID (`hash(server_id)`) onto the ring: **Server A** @ `12:00`, **B** @ `3:00`, **C** @ `6:00`, **D** @ `9:00`.
2. **Route Keys Clockwise:** Hash the data key (`hash("Photo X")`, e.g., `@ 4:00`), and walk **clockwise** until you reach the **first server**—**Server C @ `6:00`** (*like walking straight down a circular road until the first tea stall you reach*).
3. **Adding a Server (`Server E` @ `5:00`):** Only keys in the narrow arc between **`3:00` and `5:00`** now stop at **Server E** instead of continuing to **Server C**. All keys in `5:00–12:00`, `12:00–3:00`, and `3:00` stay untouched! *(Opening a new tea stall only shifts people right before it; the rest of the city stays at their old stalls.)*
4. **Removing / Crashing a Server (`Server C` @ `6:00` goes down):** Only keys owned by Server C (`5:00–6:00`) walk clockwise to the next neighbor (**Server D @ `9:00`**).
- **Mathematical Guarantee:** For **$K$ total keys** and **$N$ servers**, adding or removing 1 server moves only **$\approx \frac{K}{N}$ keys** on average—the theoretical minimum possible.

### Solving Data Skew: Virtual Nodes (`vnodes`)
- **The Skew Problem:** With only 4 physical servers placed randomly on a ring, uneven spacing can leave one server owning **50% of the ring** (a hot spot) while another owns **5%**. Also, if Server C dies, 100% of its traffic dumps onto one neighbor (Server D), risking a cascading failure.
- **The Solution — Virtual Nodes (`vnodes`):** Instead of placing each physical server at **1 point**, hash it multiple times (`A1, A2, A3...` — typically **100–200 `vnodes` per physical server**) scattered evenly around the circle.
  - *Tea Stall Chain Analogy:* Instead of opening 1 giant shop in one corner of town, a tea chain opens **multiple small branches across every neighborhood** so load balances city-wide.
- **3 Benefits of Virtual Nodes:**
  1. **Uniform Load Distribution:** Many points smooth out variance so every server holds an equal share of keys.
  2. **Heterogeneous Hardware Support:** Stronger machines get more `vnodes` proportional to capacity (e.g., `64 GB RAM` server gets `200 vnodes`; `16 GB` server gets `50 vnodes`).
  3. **Graceful Failover:** When a server dies, its dozens of `vnodes` spread orphaned keys evenly across **all remaining healthy servers** instead of crushing one neighbor.

### Real-World Production Usage
- **Amazon DynamoDB:** Partitioning data across storage nodes on a consistent hash ring.
- **Apache Cassandra:** Distributing token ranges across ring nodes using `vnodes`.
- **CDNs (Akamai, Cloudflare):** Routing asset URLs consistently to specific edge cache servers to maximize cache hit ratios.
- **Distributed Caches (Memcached / Redis Cluster clients):** Client-side libraries (`ketama`) route keys with no central proxy bottleneck.
- **Load Balancers (NGINX / Envoy):** Sticky routing of requests/sessions to upstream servers with minimal churn during auto-scaling.

---

## 45. Distributed Lock (`08:04:46`)

### Definition
- A **Distributed Lock** is a mutual-exclusion mechanism used across multiple independent servers or microservices to ensure that **only one node at a time** can access or modify a shared critical resource (such as booking the last seat, deducting inventory, processing payments, or running a singleton cron job).

### The Core Problem: Why Local Locks Fail in Distributed Systems
- **BookMyShow Last Seat `H7` Scenario:** You and your friend Rahul simultaneously tap **Book** on the very last seat `H7` (First Day First Show) from separate phones. A Load Balancer routes your request to **App Server 1** and Rahul's to **App Server 2**.
- **Why Local Locks Fail:** A local language-level mutex (`synchronized` in Java, `std::mutex` in C++, `threading.Lock` in Python) works like a home bathroom with 1 door and a latch—it only locks threads inside **one server's RAM**. In a multi-server fleet, it's like latching **1 door of a 4-door washroom** while the other 3 doors stay open! Both Server 1 and Server 2 acquire their own local locks, read `seat H7 = Available`, and **both book seat `H7`** (causing a fight at the theater!).
- **The Solution:** Move the lock outside the app servers into a **centralized Shared Lock Service**—such as **Redis**, **Apache ZooKeeper**, or **etcd** (*like keeping one physical washroom key at Office Reception that every server must check out before entering*).

### The 4 Critical Pitfalls & Production Fixes

#### 1. Lock Holder Crashes *(Permanent Deadlock)*
- **The Pitfall:** Server 1 acquires the lock for `seat:H7` and immediately crashes (power outage, OOM kill, network drop) before releasing it. Because unlock never runs, `seat:H7` stays locked **forever**, blocking all future buyers.
- **The Fix — Attach a TTL (Lease / Expiration):** Always set an automatic expiration time (e.g., `10 seconds`) when acquiring the lock—like a **14-day library book loan** that automatically expires if not returned. *(For long-running jobs, a background watchdog thread extends the TTL via heartbeats while the worker stays healthy.)*

#### 2. Wrong Owner Unlocks Someone Else's Lock
- **The Pitfall:** Server 1 gets `lock:seat:H7` (`10s` TTL), stalls for `12s`, and Redis expires the lock at `10s`. Server 2 acquires the lock at `10s`. At `12s`, Server 1 wakes up and blindly calls `DEL lock:seat:H7`—accidentally **deleting Server 2's active lock**, letting Server 3 enter too!
- **The Fix — Unique Owner ID + Atomic Check-and-Delete (Lua Script):** Store a unique owner token as the lock value (like writing your name on the reception key: `srv1:uuid_99`), and delete **only if the value matches** using an atomic **Redis Lua script** (because `GET` + `DEL` as two separate commands isn't atomic):
```lua
-- Atomic unlock in Redis: delete key ONLY if owner token matches
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

#### 3. Lock Creation Race Condition
- **The Pitfall:** Checking `GET lock:seat:H7` and then calling `SET lock:seat:H7` in two separate network round-trips creates a race window where two servers both see `nil` and both think they won the lock.
- **The Fix — Single Atomic Acquire Command:**
```redis
# NX = Set ONLY if key does NOT exist | PX 10000 = Auto-expire after 10,000 ms (10s)
SET lock:seat:H7 "srv1:uuid_99" NX PX 10000
```
*(Redis's single-threaded execution guarantees **only one server** gets `"OK"`; all others get `nil`.)*

#### 4. Frozen Server / Stale Lock *(Fencing Tokens)*
- **The Pitfall:** Even with TTLs and Owner IDs, a server can freeze during a long **JVM Garbage Collection (GC) pause** or OS stall:
  1. **Server 1** acquires the lock (`TTL = 10s`) and receives monotonically increasing **Fencing Token `33`**.
  2. **Server 1 freezes for 15 seconds** right before writing to the DB.
  3. At `10s`, the lock expires. **Server 2** acquires the lock, gets **Fencing Token `34`**, writes `seat H7 = Booked (Rahul)`, and the DB updates `max_token = 34`.
  4. At `15s`, **Server 1 wakes up**, assumes it still holds the lock, and sends its stale write (`token = 33`) to the DB—overwriting Rahul's booking unless stopped!
- **The Fix — Fencing Tokens *(Bank Queue Token Analogy)*:** Every lock grant returns a **strictly increasing sequence number** (`33, 34, 35...`). Every write to the DB includes that token, and the DB rejects any write carrying a lower token than the highest seen (`33 < 34`)—just like an **expired bank teller queue token** rejected once the counter moves to Token 34.

```mermaid
sequenceDiagram
    participant S1 as Server 1 (You)
    participant LS as Lock Service (Redis/ZK)
    participant S2 as Server 2 (Rahul)
    participant DB as Database

    S1->>LS: SET NX PX 10000 (H7)
    LS-->>S1: Granted (Token = 33)
    Note over S1: S1 Freezes 15s (GC Pause) -> TTL Expires at 10s
    S2->>LS: Acquire Lock (H7)
    LS-->>S2: Granted (Token = 34)
    S2->>DB: Book H7 (Token = 34)
    DB-->>S2: OK (Max Token = 34)
    S1->>DB: Wakes up -> Write with Stale Token 33
    DB-->>S1: REJECTED (33 < 34)
```

### Summary Table: Distributed Lock Implementation Checklist

| Requirement | Mechanism | Example |
| :--- | :--- | :--- |
| **Mutual Exclusion** | Atomic set-if-absent (`NX`) | `SET lock:key <owner_id> NX PX 10000` |
| **Deadlock Safety** | Mandatory TTL / Lease (`PX`) | `10,000 ms` auto-expiry |
| **Safe Release** | Unique Owner ID + Atomic Lua Script | `if GET == owner_id then DEL` |
| **Stale-Write Protection** | Monotonic **Fencing Tokens** validated by DB | Reject write if `incoming_token < current_max_token` |

*(Note: For extreme correctness where single-node Redis failover could briefly lose a lock, consensus-backed stores like **ZooKeeper**, **etcd**, or **Raft-based locks** provide built-in monotonic fencing IDs (`zxid` / `revision`) out of the box.)*

---

## 46. Two Phase Commit (2PC) (`08:09:07`)

### Definition & Roles
- **Two-Phase Commit (2PC)** is an atomic commitment protocol used to guarantee **cross-node atomicity** (all-or-nothing execution) for a distributed transaction spanning multiple separate databases, shards, or services.
- **Roles:**
  - **Coordinator (Transaction Manager):** Orchestrates the transaction and makes the final global decision (`COMMIT` or `ABORT`).
  - **Participants (Resource Managers):** Individual database nodes (e.g., **Mumbai DB** and **Delhi DB**) holding the affected records.

### How 2PC Works *(₹5,000 Cross-Region Bank Transfer Walkthrough)*
Suppose a user transfers **₹5,000** from an account on **Mumbai DB** (`balance = ₹10,000`) to an account on **Delhi DB** (`balance = ₹2,000`):

```text
Coordinator                        Mumbai DB (Participant 1)        Delhi DB (Participant 2)
    |                                         |                                |
    |------- Phase 1: PREPARE? -------------->|                                |
    |------- Phase 1: PREPARE? ---------------+- - - - - - - - - - - - - - - ->|
    |                                   (Lock row, check                 (Lock row, write
    |                                    bal >= 5000, WAL)                undo/redo WAL)
    |<------ Vote: YES (Binding) -------------|                                |
    |<------ Vote: YES (Binding) -------------+- - - - - - - - - - - - - - - -|
    |  (Coordinator logs COMMIT to disk)      |                                |
    |                                         |                                |
    |------- Phase 2: GLOBAL COMMIT --------->|                                |
    |------- Phase 2: GLOBAL COMMIT ----------+- - - - - - - - - - - - - - - ->|
    |                                   (Persist & unlock)               (Persist & unlock)
    |<------ ACK -----------------------------|                                |
    |<------ ACK -----------------------------+- - - - - - - - - - - - - - - -|
```

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P1 as Mumbai DB (Participant 1)
    participant P2 as Delhi DB (Participant 2)
    C->>P1: Phase 1: PREPARE?
    C->>P2: Phase 1: PREPARE?
    P1-->>C: Vote YES (Locked + WAL Logged)
    P2-->>C: Vote YES (Locked + WAL Logged)
    Note over C: Coordinator logs COMMIT to disk
    C->>P1: Phase 2: GLOBAL COMMIT (or ABORT if any NO)
    C->>P2: Phase 2: GLOBAL COMMIT
    P1-->>C: ACK (Persisted & Unlocked)
    P2-->>C: ACK (Persisted & Unlocked)
```

#### Phase 1: Prepare *(Voting Phase)*
1. The **Coordinator** sends a `PREPARE` message to both **Mumbai DB** and **Delhi DB**.
2. Each participant runs local checks (`balance >= 5000`), acquires **exclusive row locks**, and writes undo/redo entries to its durable **Write-Ahead Log (WAL)** on disk—**without** releasing locks or committing yet.
3. Each participant votes:
   - **`YES` (Prepared):** A **binding promise** that it *will* commit if instructed, even after a crash/reboot—it can **no longer abort unilaterally**.
   - **`NO` (Abort):** Returned if any constraint fails, a lock times out, or a local error happens.

#### Phase 2: Commit / Abort *(Decision Phase)*
- **Marriage Ceremony Analogy:** The priest (Coordinator) asks both bride and groom *"Do you accept?"* (Phase 1). Only if **both** answer *"Yes"* does the ceremony finalize (Phase 2); if either says *"No"*, it is called off.
- **Case A — All Participants Vote `YES`:** Coordinator writes `COMMIT` to its own durable log (point of no return) -> sends **`GLOBAL COMMIT`** -> Mumbai & Delhi DBs finalize writes, release locks, and return `ACK`.
- **Case B — Any Participant Votes `NO` (or Times Out):** Coordinator writes `ABORT` to log -> sends **`GLOBAL ROLLBACK / ABORT`** -> every participant uses its undo log to roll back changes and release locks.

### Major Drawbacks in Distributed Systems

| Drawback | Why It Happens & Production Impact |
| :--- | :--- |
| **1. Blocking Protocol *(Coordinator Crash Hazard)*** | If participants vote **`YES`** in Phase 1 and the **Coordinator crashes** before sending Phase 2's decision, participants enter an **in-doubt state**—unable to commit or abort unilaterally, holding row locks indefinitely until the Coordinator recovers. |
| **2. Single Point of Failure (SPOF)** | The entire transaction pipeline stalls if the central Coordinator node crashes or becomes network-isolated. |
| **3. High Latency & Low Throughput** | Requires at least **2 full network round trips** plus multiple synchronous disk `fsync` writes across nodes—while holding exclusive locks the entire time, hurting concurrency. |
| **4. Limited Ecosystem Support** | Unsupported by many distributed NoSQL DBs (Cassandra, DynamoDB) and modern message brokers (Kafka uses its own internal transaction coordinator rather than cross-system XA/2PC). |

### Modern Alternatives to 2PC
- **Saga Pattern *(Most Common in Microservices)*:** Breaks a distributed transaction into sequential **local ACID transactions** coordinated via events/orchestration; on failure, **compensating transactions** undo earlier steps asynchronously without cross-service locks *(Section 47)*.
- **Three-Phase Commit (3PC):** Splits Phase 2 into `CanCommit -> PreCommit -> DoCommit` with timeouts so participants aren't blocked forever on Coordinator failure—still vulnerable to network partitions and rarely used in practice.
- **Consensus Algorithms (Paxos / Raft):** Used inside distributed SQL databases (**CockroachDB, Google Spanner, TiDB, YugabyteDB**) to replicate state safely without a single blocking coordinator.

---

## 47. Saga Pattern (`08:12:43`)

### Definition & Why Saga Replaces 2PC in Microservices
- The **Saga Pattern** manages data consistency across multiple microservices **without** distributed locks or Two-Phase Commit (2PC).
- **Database-per-Service Reality:** In microservices, Order Service, Payment Service, Restaurant Service, and Delivery Service each own separate databases (often across NoSQL stores or brokers that don't support 2PC). Holding distributed locks across network hops destroys throughput and causes cascading outages.
- **How It Works:** A Saga breaks a distributed business workflow into a **sequence of independent local ACID transactions**. Each microservice updates its own private DB and triggers the next step.
- **Failure Recovery (Compensating Transactions):** Because earlier steps have already committed locally, a true database `ROLLBACK` is impossible. Instead, if any step fails, the Saga runs **Compensating Transactions** in **reverse order**—new forward actions that semantically undo earlier business effects (e.g., issuing a **Refund**, not rolling back a committed payment row).

### End-to-End Walkthrough *(Food Delivery Order Flow)*

```text
Happy Path (Forward Local Transactions):
1. Order Service      --> Create Order (status = PENDING)
2. Payment Service    --> Charge Customer ₹500 (status = CHARGED)
3. Restaurant Service --> Confirm Kitchen Prep (status = ACCEPTED) --> Delivery Rider Assigned -> CONFIRMED

Failure Path (Restaurant Rejects / Out of Stock -> Reverse Compensations):
3. Restaurant Service --> Rejects Order (Kitchen closed / item unavailable)
2. Payment Service    --> Compensate: Issue ₹500 Refund (status = REFUNDED)
1. Order Service      --> Compensate: Mark Order Cancelled (status = CANCELLED)
```

### The 2 Saga Coordination Models

1. **Choreography *("No Boss" / Event-Driven Dance)*:**
   - **How It Works:** No central coordinator. Each service listens for events on a broker (Kafka/RabbitMQ), runs its local transaction, and emits the next event (`OrderCreated` -> Payment charges & emits `PaymentSucceeded` -> Restaurant accepts/rejects -> `OrderRejected` triggers Payment to refund and Order to cancel).
   - **Best For:** Simple workflows across **2–3 microservices**.
   - **Drawback:** At 6–10 steps, workflow logic fragments across dozens of listeners, creating cyclic-dependency risks and making end-to-end debugging difficult.
2. **Orchestration *("Central Conductor")*:**
   - **How It Works:** A dedicated **Saga Orchestrator** (**Temporal**, **Camunda**, **AWS Step Functions**) acts as the central brain—commanding each participant step-by-step, tracking state, and triggering reverse compensations on failure.
   - **Best For:** Complex multi-step workflows (4+ services), conditional branching, timeouts, and clear centralized visibility.
   - **Drawback:** Adds an extra orchestrator component to operate (though engines like Temporal manage durable state/recovery natively).

```mermaid
flowchart LR
    subgraph Choreography["Choreography (Event-Driven, No Boss)"]
        O1["Order Service"] -->|"OrderCreated"| P1["Payment Service"] -->|"PaymentSucceeded"| R1["Restaurant Service"]
        R1 -.->|"OrderRejected (Compensate)"| P1 -.->|"PaymentRefunded"| O1
    end
    subgraph Orchestration["Orchestration (Central Conductor)"]
        ORCH["Saga Orchestrator (Temporal / Step Functions)"] <-->|"1. Create / Cancel"| O2["Order Service"]
        ORCH <-->|"2. Charge / Refund"| P2["Payment Service"]
        ORCH <-->|"3. Accept Order"| R2["Restaurant Service"]
    end
```

### 2PC vs. Saga Pattern

| Feature | Two-Phase Commit (2PC) | Saga Pattern |
| :--- | :--- | :--- |
| **Mechanism** | Distributed locks + two-phase synchronous voting (`Prepare -> Commit/Abort`). | Independent local ACID commits + reverse **compensating actions** via events/orchestrator. |
| **Consistency Model** | **Strong Consistency (Atomic)** — intermediate states hidden behind locks. | **Eventual Consistency** — intermediate states (`PENDING`) temporarily visible until completion. |
| **Resilience & Scale** | **Blocking, fragile, slow** — coordinator crash stalls locks; low throughput. | **Non-blocking, highly resilient & scalable** — ideal for distributed microservices. |

### 4 Critical Production Watch-Outs *(Interview Golden Rules)*
1. **Make Compensating Transactions Idempotent & Retriable:** Network retries can deliver a `Refund` or `CancelInventory` command twice. Track a unique `saga_id` / `transaction_id` so compensations are **idempotent** (never double-refund!) and retry until they succeed.
2. **Use Semantic Locks (`PENDING` Status) to Mitigate Dirty Reads:** Because Saga lacks ACID isolation (`I`), another request can read an in-flight order. Mark records with transitional states like **`PENDING` / `PAYMENT_IN_PROGRESS`** (**Semantic Lock**) until `CONFIRMED` or `CANCELLED`.
3. **Execute Non-Undoable Steps (Pivot / External Side Effects) Last:** You cannot "un-send" an email or SMS. Structure Sagas as: **Compensatable Steps** (reserve stock, authorize hold) -> **Pivot Transaction** (point of no return, e.g., final payment capture) -> **Retriable Forward Steps** (send confirmation SMS/email, award loyalty points).
4. **Propagate a Correlation / Saga ID Across Every Service & Log:** Attach a unique **`saga_id`** (e.g., `saga_9f82a1`) to every event header, DB record, and structured log so engineers can trace a multi-service flow end-to-end in Kibana or Grafana.

# Module 7: System Reliability & Resilience Patterns

*(Reliability keeps systems standing during traffic surges, attacks, and dependency failures.)*

## 48. Rate Limiter (`08:16:56`)

### Definition & Analogy
- A **Rate Limiter** controls the rate of traffic sent by a client or service within a specified time window (e.g., capping requests at `100 req/min` per user; the `101st` request is rejected).
- **Restaurant Bouncer Analogy:** A 50-seat restaurant places a bouncer at the door—letting 500 guests rush in simultaneously collapses the kitchen and ruins service for everyone inside.
- **Everyday Examples:** OTP resend cooldowns (*"Try again after 10 min"*), ATM/banking PIN locks after 3–4 failed attempts, and public API quotas (X/Twitter, GitHub, OpenAI).

### 4 Core Reasons to Use Rate Limiting
1. **DDoS & Traffic Spike Protection:** Prevents malicious floods or runaway scripts from exhausting server CPU, memory, and database connections.
2. **Brute-Force Prevention:** Blocks automated credential stuffing, password guessing, and OTP enumeration (*"5 tries done, stop"*).
3. **Cost Control:** Caps usage of expensive downstream paid APIs (SMS gateways, LLM inference endpoints, payment processors).
4. **Fairness & Resource Allocation:** Prevents a single noisy tenant from monopolizing shared bandwidth or compute capacity.

### Placement & Distributed Implementation
- **Placement:** Enforce at the **API Gateway** or **Reverse Proxy** edge (**NGINX, Kong, Envoy, AWS API Gateway**)—never rely solely on client-side checks, which attackers bypass trivially.
- **Identifier Keys:** Track counters per **User ID**, **Client IP Address**, or **API Key** (depending on whether the endpoint is authenticated or public).
- **Distributed State (Redis):** Across multiple gateway instances, store counters atomically in **Redis** using `INCR` + `EXPIRE` (or atomic Lua scripts) so all nodes share a single consistent quota view.
- **HTTP Rejection Standard:** Reject throttled requests with **`HTTP 429 Too Many Requests`** along with a **`Retry-After`** response header (and optional `X-RateLimit-Remaining` / `X-RateLimit-Reset` headers).

```mermaid
flowchart LR
    C["Client (User ID / IP / API Key)"] --> GW["API Gateway + Rate Limiter (NGINX / Kong / AWS)"]
    GW <-->|"Atomic INCR + EXPIRE"| R["Redis Distributed Counters"]
    GW -->|"Within Quota"| S["Backend Microservices"]
    GW -->|"Quota Exceeded"| ERR["HTTP 429 Too Many Requests (Retry-After: 30)"]
```

---

## 49. Rate Limiter Algorithms (`08:22:43`)

### 1. Token Bucket *(Used by Amazon, Stripe)*
- **Mechanism:** A bucket holds up to a fixed **capacity** (e.g., `10` tokens) and refills at a steady **refill rate** (e.g., `2 tokens/sec`). Each request consumes `1` token; if the bucket is empty, the request is dropped (`429`). Idle periods allow tokens to accumulate up to the bucket's cap.
- **Strengths:** Naturally handles legitimate short **traffic bursts** while enforcing a long-term average rate; tiny memory footprint (stores only `tokens` + `last_refill_timestamp`).

### 2. Leaky Bucket
- **Mechanism:** Incoming requests enter a fixed-size **FIFO queue** and leak out to downstream services at a **constant, fixed rate** (e.g., `2 req/sec`); if the queue is full, new requests overflow and are dropped.
- **Contrast with Token Bucket:** **Token Bucket allows short bursts** up to bucket capacity; **Leaky Bucket enforces a strictly smooth, constant outflow**—meaning queued older requests can delay urgent new requests during spikes.

### 3. Fixed Window Counter
- **Mechanism:** Divides time into discrete fixed intervals (e.g., `12:00–12:01`, `12:01–12:02`), increments a counter per window up to the limit (`100`), and resets to `0` at `:00`.
- **Critical Flaw — Edge Burst (Boundary Spike):** If a client sends `100` requests at `12:00:59` and `100` more at `12:01:01`, both windows pass individually—allowing **`200` requests in 2 seconds** (`2x` the intended rate limit).

### 4. Sliding Window Log
- **Mechanism:** Stores the exact Unix timestamp of every request in a sorted log/set (e.g., Redis `ZSET`). On each new request, deletes timestamps older than `now - 60s` and checks if `count < limit`.
- **Trade-Off:** **100% accurate** with zero boundary burst flaw, but consumes **high RAM** across millions of active users because every individual request timestamp is stored.

### 5. Sliding Window Counter *(Used by Cloudflare)*
- **Mechanism:** A hybrid approach storing only **2 integer counters** per client (`previous_window` and `current_window`) and estimating the rolling count via weighted overlap:

$$\text{estimated\_count} = \text{current\_count} + \left(\text{previous\_count} \times \text{overlap\_percentage}\right)$$

- **Walkthrough (`100 req/min` limit):** Suppose `previous_window = 80`, `current_window = 30`, and we are `15 seconds` (`25%`) into the current minute (`75%` overlap with the previous minute):

$$\text{estimated} = 30 + (80 \times 0.75) = 30 + 60 = 90 < 100 \implies \textbf{Allow}$$

- **Trade-Off:** Combines **near-zero memory** (2 integers) with **high accuracy**, sacrificing only exact boundary precision (approximation).

| Need | Best Algorithm | Key Trade-Off |
| :--- | :--- | :--- |
| **Allow short bursts** | **Token Bucket** | Requires tuning bucket capacity & refill rate |
| **Smooth constant load** | **Leaky Bucket** | No bursts allowed; queued old requests add latency |
| **Simplest & cheapest** | **Fixed Window Counter** | Vulnerable to `2x` **Edge Burst** at window boundaries |
| **Exact 100% accuracy** | **Sliding Window Log** | High RAM usage storing every timestamp at scale |
| **Accuracy + low memory** | **Sliding Window Counter** | Uses an approximate weighted estimate |

```mermaid
flowchart TD
    Start["Choose Rate Limiter Algorithm"] --> Q1{"Need to absorb short traffic bursts?"}
    Q1 -->|"Yes"| TB["Token Bucket (Amazon, Stripe)"]
    Q1 -->|"No -> Need smooth constant outflow"| LB["Leaky Bucket (FIFO Queue)"]
    Q1 -->|"Need window-based counting"| Q2{"Is 2x Edge Burst acceptable?"}
    Q2 -->|"Yes (Simplest)"| FW["Fixed Window Counter"]
    Q2 -->|"No"| Q3{"Can afford storing all timestamps in RAM?"}
    Q3 -->|"Yes (100% Exact)"| SWL["Sliding Window Log (Redis ZSET)"]
    Q3 -->|"No (Low RAM + High Accuracy)"| SWC["Sliding Window Counter (Cloudflare)"]
```

> **Interview Tip:** Never just name one algorithm—always state the **trade-offs** behind your choice.

---

## 50. Circuit Breaker (`08:29:09`)

### The Problem — Cascading Failure
- If **Payment Service** stalls for `30s` due to a database slowdown, every **Order Service** thread calling it blocks waiting for a response. Thread pools saturate, upstream API Gateways hang, and a single slow dependency brings down the **entire application**.
- **Home MCB / Fuse Analogy:** When an electrical surge occurs, the miniature circuit breaker (MCB) trips immediately to cut power—sacrificing one circuit so expensive appliances (TV, fridge, wiring) don't burn out.

### The 3 Circuit Breaker States

```text
   [CLOSED] --(Failure threshold exceeded, e.g., 5/10 fails)--> [OPEN]
      ^                                                            |
      |                                                   (Cooldown timer, e.g., 30s)
      |                                                            v
      +-------(Test calls succeed)------- [HALF-OPEN] <------------+
                                               |
                                      (Test call fails) --> Back to [OPEN]
```

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : "Failure threshold exceeded (e.g. 5/10 fail)"
    Open --> HalfOpen : "Cooldown timer elapsed (e.g. 30s)"
    HalfOpen --> Closed : "Probe test calls succeed"
    HalfOpen --> Open : "Probe test call fails"
```

1. **Closed (Normal Operation):** Requests flow freely to the downstream service while the breaker tracks error rates/timeouts. Once failures cross a threshold (e.g., `5` failures out of `10` requests, or `>50%` error rate), it trips to **Open**.
2. **Open (Fail Fast):** Immediately rejects incoming calls with an error or fallback response **without** making any network call to the unhealthy service for a cooldown period (e.g., `30s`), protecting caller thread pools and giving the downstream service breathing room to recover.
3. **Half-Open (Recovery Probe):** After `30s`, allows a limited number of **test requests** through. If they succeed, resets to **Closed**; if any test fails, trips immediately back to **Open**.

### Fallback *(Graceful Degradation)* & Tools
- **Fallbacks:** Return degraded but useful responses instead of a blank error screen—e.g., **Netflix** falls back from *Personalized Recommendations* to cached *Popular Movies*; an e-commerce page hides *Product Reviews* while keeping *Add to Cart* functional.
- **Tools:** **Resilience4j** (Java/Spring Boot), **Polly** (.NET), **Istio / Envoy** (service mesh), and **Netflix Hystrix** *(legacy)*.
- **Mantra:** *"Fail fast, recover gracefully."*

---

## 51. Retry Pattern (`08:34:01`)

### Definition & Analogy
- Automatically re-attempting a failed network or service call to silently recover from temporary hiccups—like **redialing a busy phone line** until the call connects.

### When to Retry vs. Never Retry

| Retry? | HTTP Status / Failure Type | Why |
| :--- | :--- | :--- |
| **YES (Retry)** | Network timeouts, connection resets, `503 Service Unavailable`, `502 Bad Gateway`, `504 Gateway Timeout`, `429 Too Many Requests` | **Transient failures** caused by brief network blips, node restarts behind a Load Balancer, or temporary rate limits that often succeed moments later. |
| **NO (Never Retry)** | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity` | **Permanent client/logic errors**—retrying an invalid payload or wrong password 50 times will never succeed and only wastes compute. |

### The Retry Storm Hazard & 5 Golden Rules
- **Retry Storm:** If `10,000` concurrent requests fail because a server is overloaded and every client immediately retries `3x`, the server gets slammed with **`30,000` requests**—turning a minor slowdown into a total outage.
- **5 Golden Rules for Safe Retries:**
  1. **Cap Max Retries:** Limit retries strictly (typically **3–5 attempts**); never retry infinitely.
  2. **Use Exponential Backoff + Jitter:** Space out attempts gradually with randomness so recovering servers aren't hammered.
  3. **Enforce Per-Attempt & Overall Timeouts:** Set tight timeouts per retry so a single request doesn't hang for minutes.
  4. **Pair with a Circuit Breaker:** Stop retrying altogether once the Circuit Breaker opens.
  5. **Retry Only Idempotent Operations (and Obey `Retry-After`):** Ensure retries cannot duplicate side effects (via idempotency keys), and respect server `Retry-After` headers on `429`/`503` responses.

---

## 52. Exponential Backoff (`08:39:09`)

### Why Exponential Backoff?
- **Real-World Example:** Gmail's offline banner (*"Reconnecting in 5s -> 10s -> 30s"*). Fixed short delays (every `100ms`) crush recovering servers, while fixed long delays (`30s` on first try) frustrate users when a glitch lasted only `100ms`.

### Formula, Cap & Full Jitter *(AWS / Google Cloud Standards)*
- **Base Formula:**

$$\text{Wait Time} = \text{Base Delay} \times 2^{\text{attempt}} \quad (1\text{s} \rightarrow 2\text{s} \rightarrow 4\text{s} \rightarrow 8\text{s} \rightarrow 16\text{s}\dots)$$

- **Capped / Truncated Backoff:** Always enforce a **maximum ceiling (`cap`, e.g., `30s` or `60s`)** alongside a max retry count so exponential doubling never balloons into a 17-minute wait (Google Cloud standard).
- **Preventing Synchronized Waves — Full Jitter (AWS Standard):** Even with backoff, if `10,000` clients fail at `12:00:00`, they will all sleep `1s` and strike together at `12:00:01`, then all sleep `2s` at `12:00:03`. Add randomness:

$$\text{sleep} = \text{random}\Big(0,\; \min(\text{cap},\; \text{base} \times 2^{\text{attempt}})\Big)$$

  *(Spreads wake-ups randomly across the interval, e.g., `0.7s`, `1.3s`, `0.9s`, flattening spikes into a smooth trickle.)*
- **Golden Rule:** Always honor the server's **`Retry-After`** header if returned.
- **Mantra:** *"Try fast, back off slowly, stay slightly random."*

```mermaid
flowchart TD
    Req["Send Request (with Idempotency-Key & Timeout)"] --> CB{"Circuit Breaker Open?"}
    CB -->|"Yes"| FB["Fail Fast / Return Fallback"]
    CB -->|"No"| Call["Call Downstream Service"]
    Call -->|"2xx Success"| OK["Return Success"]
    Call -->|"4xx Permanent (400/401/403/404)"| Fail["Abort Immediately (Do Not Retry)"]
    Call -->|"Transient (502/503/504/429/Timeout)"| Max{"Attempts < Max (3-5)?"}
    Max -->|"No"| Trip["Record Failure (May Trip Breaker) -> Error"]
    Max -->|"Yes"| RA{"Retry-After Header?"}
    RA -->|"Yes"| WaitRA["Sleep Retry-After Seconds"] --> Req
    RA -->|"No"| WaitExp["Sleep random(0, min(cap, base * 2^attempt))"] --> Req
```

---

## 53. Idempotency (`08:43:59`)

### Definition & Real-World Problem
- An operation is **idempotent** if executing it **once** or **multiple times** with the exact same parameters produces the **exact same system state and outcome**.
- **Flipkart "Pay Now" Problem:** On flaky mobile internet, a user taps **"Pay ₹2,000"** three times because the spinner hangs—without idempotency, the backend processes three separate charges and debits **₹6,000**!

### Everyday Analogies & HTTP Method Semantics
- **Idempotent Analogy:** **Elevator Call Button**—pressing it `1` time or `10` times summons **one** elevator to your floor.
- **Non-Idempotent Analogy:** **TV Remote Volume Up**—pressing it `10` times increases volume by **`+10`**.

| HTTP Method | Idempotent? | Why |
| :--- | :--- | :--- |
| **`GET`** | **Yes** | Read-only; fetching a resource 10 times leaves server state unchanged. |
| **`PUT`** | **Yes** | Full replacement (`SET name = 'Rahul'`); running 10 times leaves `name = 'Rahul'`. |
| **`DELETE`** | **Yes** | Deleting `Order #101` once removes it; subsequent deletes leave `Order #101` deleted (`404`/`204`). |
| **`POST`** | **No** | Creates a new resource each time—3 `POST /payments` calls create **3 distinct charges**. |

### How Production APIs Make `POST` Idempotent *(Stripe Idempotency-Key Pattern)*
1. **Client Generates a Unique Key:** Before submitting a payment or order, the client generates a fresh UUID (e.g., `Idempotency-Key: abcd-123`) and sends it in the HTTP header. On network drops, the client **reuses the exact same `Idempotency-Key`** on all retries *(generating a brand-new key only for a genuinely new order)*.
2. **Atomic Lock / DB Unique Constraint Check:** Server checks the idempotency store (Redis or a DB table with a **`UNIQUE` constraint** on `idempotency_key`):
   - **Unseen Key:** Atomically inserts/locks the key (preventing **same-millisecond race double-charges** when two taps arrive simultaneously), charges the card **once**, stores `(idempotency_key -> response_payload)` with a **TTL** (e.g., 24 hours), and returns `200 OK`.
   - **Already Seen Key:** Skips charging completely and immediately returns the **saved original response**.

```mermaid
flowchart TD
    CL["Client Generates UUID (Idempotency-Key: abcd-123)"] -->|"Tap 1 / Retry 2 / Retry 3"| SRV["Payment Server"]
    SRV --> CHK{"Key Seen in Redis / DB?"}
    CHK -->|"No (First Request)"| LOCK["Acquire DB UNIQUE Constraint / Lock"]
    LOCK --> PAY["Charge Card Once"]
    PAY --> SAVE["Save (key -> response) with 24h TTL"] --> R1["Return 200 OK"]
    CHK -->|"Yes (Duplicate / Retry)"| R2["Skip Payment Gateway -> Return Saved Response"]
```
---

# Module 8: Search Engines, AI/Vector Systems & Observability

## 54. Elastic Search (`08:49:13`)

### Why SQL Fails at Search
Typing a typo like `iphone 15 covr` on Amazon/Flipkart returns `iPhone 15 Cover` ranked #1 in **<0.5s**. Running `SELECT * FROM products WHERE name LIKE '%cover%';` fails for **3 reasons**: (1) **Very slow** full-table scan across crores of rows, (2) **Zero typo tolerance** (`covr` = 0 results), (3) **No relevance ranking**.

### Architecture, Terminology & Production Rule
- Built on **Apache Lucene** to be **distributed, scalable**, storing **JSON documents** with a **REST API** (open-source fork/sibling: **OpenSearch**).
- **DB Terminology Mapping:** `Document` = Row | `Index` = Table | `Node` = Single Server | `Cluster` = Server Fleet | `Shards` = Horizontal index slices across nodes | `Replicas` = Shard copies on other nodes for failover/reads.
- **Capabilities:** Full-text search, **Fuzzy search** (typo tolerance), **Relevance scoring**, **Autocomplete**, **Aggregations** (sidebar brand counts), **Near Real-Time (~1s)**. Also powers **ELK Stack** (**E**lasticsearch + **L**ogstash + **K**ibana) and Wikipedia.
- **Golden Rule:** **Never use Elasticsearch as your primary DB.** Keep source of truth in MySQL/PostgreSQL/MongoDB and sync asynchronously via **Kafka / CDC** (**Eventual Consistency**). *"Databases store data; Elasticsearch finds data."*

```mermaid
flowchart LR
    App["App Service"] -->|"Writes (Source of Truth)"| PDB[("Primary DB: MySQL / Postgres / Mongo")]
    PDB -->|"CDC / Events"| K["Kafka"]
    K -->|"Async Index (~1s NRT)"| ES["Elasticsearch Cluster (Inverted Index)"]
    App -->|"REST Search Queries"| ES
```

---

## 55. Full Text Search (`08:54:53`)

- **YouTube Example:** Searching `"how to learn system design fast"` returns `"Learning System Design Quickly for Beginners"` despite zero exact word matches!
- **Exact Match vs Full-Text:** `WHERE city = 'Kolkata'` is all-or-nothing (good for IDs/emails); Full-Text Search analyzes text, handles forms/synonyms, and ranks by relevance.
- **5-Step Text Analysis Pipeline** (e.g., `"The runners are running fast!"`):
  1. **Tokenization:** Split words & strip `!` -> `["The", "runners", "are", "running", "fast"]`
  2. **Lowercasing:** `["the", "runners", "are", "running", "fast"]`
  3. **Stop-Word Removal:** Strip `the, is, are, a` -> `["runners", "running", "fast"]`
  4. **Stemming / Lemmatization:** Root words (`runners/running/runs -> run`; lemmatization uses grammar: `better -> good`) -> `["run", "run", "fast"]`
  5. **Synonyms:** `fast <-> quick`, `mobile <-> phone`.
- **Golden Rule:** Run the **exact same analyzer** on both indexed documents and user queries (`"running shoes" -> ["run", "shoe"]`).
- **Relevance Ranking & Extras:** **TF-IDF** (Term Frequency x Inverse Document Frequency — rare terms like `"system design"` outrank common `"tutorial"`) and Elasticsearch's **BM25**. Plus **Levenshtein Edit Distance** (`covr -> cover` = 1 edit) and **Phrase Search** (`"New York" != "York New"`).

```mermaid
flowchart LR
    Raw["'The runners are running fast!'"] --> T["1. Tokenization"] --> L["2. Lowercase"] --> S["3. Stop Words"] --> St["4. Stem / Lemma -> run"] --> Sy["5. Synonyms (fast <-> quick)"]
```

---

## 56. Inverted Index (`09:00:28`)

- **Forward Index (`Document -> Words`):** Scanning 1 crore (10M) products for `LIKE '%red%'` hangs for 10 seconds on sale day.
- **Textbook Analogy:** Flipping to the back index maps `Word -> Pages` (`"photosynthesis" -> [45, 112, 389]`).
- **Structure (3 Products):** Sorted **Term Dictionary** (`O(log n)` lookup whether 3 docs or 3 crore!) -> **Posting List**:
  - `red -> [1, 3]`, `running -> [1, 2]`, `shoe -> [1]`, `blue -> [2]`, `jacket -> [2]`, `cotton -> [3]`, `shirt -> [3]`.
  - Query `"red running"`: `AND` = intersection `[1]`; `OR` = union `[1, 2, 3]`.
- **Two Extra Secrets in Posting Lists:** **Term Frequency** (powers TF relevance ranking) and **Word Positions** (powers adjacent **Phrase Search** `"New York"`).
- **Trade-Off (Library Catalog Analogy):** Millisecond **reads**, slower **writes** (every write updates multiple posting lists + consumes extra disk/RAM), explaining ~1s **Near Real-Time** refresh delay.

---

## 57. Vector Database (`09:06:46`)

- **Keyword Search Limit:** Searching `"cheap phone for gaming"` shares zero words with `"Budget Smartphone with Powerful Processor"` (`car` != `automobile`).
- **Embeddings (Google Maps Analogy):** AI embedding models convert text/images/audio into numeric **Vectors** across thousands of dimensions, creating a **"map of meaning"** where `"cheap phone"` and `"budget smartphone"` sit close together and `"aloo paratha recipe"` sits far away.
- **Similarity Metrics:** **Cosine Similarity**, **Euclidean Distance**, **Dot Product**.
- **Scaling with ANN (Approximate Nearest Neighbor — Chai Stall Analogy):** Trade 100% brute-force precision for **99% accuracy** at ultra-low latency using **HNSW** (graph-based) and **IVF** indexes.
- **Options:** Dedicated (**Pinecone, ChromaDB, Milvus, Weaviate, Qdrant**) vs Vector-enabled DBs (**PostgreSQL `pgvector`, MongoDB Atlas Vector Search, Elasticsearch/OpenSearch, Redis, Amazon DynamoDB**). *(Verification Note: the transcript mentions DynamoDB adding native vector search in Aug 2026; verify current AWS docs before relying on it in production.)*
- **Mantra:** *"Keyword search finds words; vector search finds meaning."* Best practice: **Hybrid Search** (Keyword + Vector).

---

## 58. What is RAG (`09:11:37`)

- **3 Plain LLM Problems:** (1) **Knowledge Cutoff**, (2) **No Private Data** (internal HR policy: 18 leaves vs. hallucinated 30), (3) **Hallucinations** (predicting plausible words instead of truth).
- **Why Not Prompt Stuffing or Fine-Tuning?** Context window limits, high cost/latency, lost-in-the-middle; fine-tuning teaches *style*, not constantly changing *facts*.
- **Open-Book Exam Analogy:** **Retrieval** (find page) -> **Augmentation** (attach page to question) -> **Generation** (answer strictly from context with citations).

```mermaid
flowchart TB
    subgraph Offline["1. Offline Ingestion Pipeline"]
        D["Docs (PDF, Notion, Confluence)"] --> C["Chunking (~500 tokens + overlap)"] --> E["Embedding Model"] --> VDB[("Vector DB + Metadata")]
    end
    subgraph Online["2. Online Query Pipeline"]
        Q["User Question"] --> QE["Same Embedding Model"] --> SS["Semantic Search (Top-K)"]
        VDB -.->|"Top Chunks + Metadata"| SS
        SS --> AUG["Prompt: 'Answer ONLY from context' + Chunks + Question"] --> LLM["LLM"] --> ANS["Grounded Answer + Page Citations"]
    end
```

- **4 Real Causes of RAG Failure (Usually Retrieval, Not LLM) & Fixes:**
  1. **Bad Chunking** (tables cut mid-way) -> Chunk by **headings/sections** with overlap.
  2. **Missed Exact Codes (`ERR4021`)** -> **Hybrid Search** (Keyword + Vector).
  3. **Weak Top-K Ranking** -> **Re-ranker** (fetch top 20, re-score, pass best 3).
  4. **Data / Permission Leaks** (intern seeing salary sheets) -> **Metadata Filtering** *before* retrieval.
- **Used in:** ChatGPT file uploads, Perplexity, Notion AI, GitHub Copilot, enterprise support bots.

---

## 59. Semantic Search (`09:18:04`)

- Matches **intent and meaning** rather than exact keywords (`"how to improve website performance"` -> `"Techniques to make web applications faster"`).
- **Vector Proximity Example:** `"I love programming"` and `"I enjoy writing code"` sit close together; `"I like eating pizza"` sits far away.
- **End-to-End Pipeline:** Chunk 50-page docs -> embed with **same model** at index & query time -> store in Vector DB (**Pinecone, Weaviate, Qdrant, `pgvector`**) -> similarity search via **Cosine Similarity / Dot Product / Euclidean Distance** + **ANN (HNSW / IVF)**.
- **Role:** Semantic search is the **retrieval half of RAG** and powers chatbots, product recommendations, documentation search, and enterprise search.

| Search Type | Matches | Synonyms / Intent? | Exact IDs (`ERR4021`)? | Core Engine |
| :--- | :--- | :--- | :--- | :--- |
| **SQL Exact (`=`)** | Exact string | No | Best | B-Tree / Hash Index |
| **Full-Text Search** | Normalized tokens, BM25 | Partially | Yes | **Inverted Index** |
| **Semantic Search** | Embedding similarity | **Yes** | Weak alone | **Vector DB + HNSW/IVF** |
| **Hybrid Search** | Combined score | **Yes** | **Yes** | Inverted Index + Vector DB |

---

## 60. Logging (`09:24:06`)

- **Why Observability Matters (*"You can't fix what you can't see"*):** Without it at 2 AM across 50 servers, you learn of outages from user tweets, guess blindly, and restart servers without fixing root causes.
- **3 Pillars of Observability:**
  1. **Logs:** **What** happened (*"Order #123 payment failed: card declined"*).
  2. **Metrics:** **How much** happened (*"5% error rate in last 5 min"*).
  3. **Traces:** **Where** time went (*"3s inside Payment Service"*).
- **Log Levels:** `DEBUG` (dev only — off in prod to save storage bills), `INFO`, `WARN`, `ERROR`, `FATAL`.
- **Structured JSON Logging (vs Plain Text):**
```json
{"level": "error", "service": "payment", "user_id": 42, "order_id": 123, "trace_id": "abc-987", "msg": "payment failed"}
```
- **Centralized Pipeline (ELK Stack / Loki + Grafana):** 50 Server Log Agents -> **Kafka** (buffers spikes) -> **Elasticsearch** (stores/indexes) -> **Kibana** (UI).
- **5 Production Rules:** JSON format; always attach `trace_id`; **never log passwords, cards, OTPs, or PII**; **Retention Policy** (hot -> archive to **S3**); **Sampling** high-volume successes while logging **100% of errors**.

```mermaid
flowchart LR
    S["50 Servers + Log Agents"] --> K["Kafka (Spike Buffer)"] --> ES["Elasticsearch (Index)"] --> Kib["Kibana (Search UI)"]
```

---

## 61. Monitoring (`09:29:14`)

- **Logging = Reactive** vs **Monitoring = Proactive** (alerts before/as users leave at 3 AM).
- **3 Monitoring Levels:** **1. Infrastructure** (CPU, RAM, disk at 95%, network), **2. Application** (RPS, latency, error rate), **3. Business Monitoring** (orders/min, payments/min — catches silent UI bugs like a broken "Buy" button when servers look green).
- **Google SRE Four Golden Signals:** **Latency** (track success vs. failure latency separately!), **Traffic** (RPS), **Errors** (`5xx` rate), **Saturation** (how full CPU/queues are).
- **Health Checks (`/health`):** LB polls and removes unhealthy nodes.
- **Alerting & Alert Fatigue:** Alert on sustained conditions (*"Error rate > 5% for 5 consecutive minutes"*), separate **Critical (page/call)** vs **Warning (Slack)**, and ensure **every alert is actionable** (200 noisy alerts/day trains engineers to ignore real outages).

---

## 62. Metrics (`09:33:23`)

- **Average Latency Trap:** 99 requests at `50ms` + 1 at `5,000ms` = `~100ms` average — hides a terrible 5s freeze! Always quote **P99 (Tail Latency)**, never average (in microservices, 1 user call hits 10–20 services, compounding slow tails).
- **Metric Anatomy:** `Name` (`http_requests_total`) + `Value` (`1500`) + `Timestamp` + `Labels/Tags` (`service="payment", method="POST", status="500"`). Far cheaper/faster for dashboards than scanning 3.6 crore (36M) log lines/hour at 10k RPS.
- **4 Metric Types:** **Counter** (only goes up; track rate), **Gauge** (goes up & down like speedometer: CPU, RAM, queue depth, active users), **Histogram** (buckets `<100ms, 100–500ms, >500ms` — **preferred** because aggregatable across servers), **Summary** (in-app percentiles — can't combine across servers).
- **Pull vs Push:** **Pull (`Prometheus`)** scrapes `/metrics` (knows if service is down; needs **Service Discovery**); **Push (`StatsD, Datadog`)** suits short-lived 10s batch jobs (risks collector overload).
- **TSDB & Downsampling:** Store in **Prometheus, InfluxDB, TimescaleDB** (append-only, time-range queries). Downsample: **10s** resolution (1 day) -> **5m** avg (1 month) -> **1h** avg (1 year) -> visualize in **Grafana** *(followed in series by Grafana & Distributed Tracing)*.

```mermaid
flowchart LR
    Svc["Microservices (/metrics or Agent)"] -->|"Pull (Prometheus) or Push (StatsD/Datadog)"| TSDB["TSDB (Prometheus / InfluxDB / TimescaleDB)"]
    TSDB -->|"Downsampling (10s -> 5m -> 1h)"| TSDB
    TSDB -->|"Alertmanager"| Alert["Slack / PagerDuty"]
    TSDB -->|"Visualization"| Graf["Grafana Dashboards"]
```

---

# Appendix: Quick Revision & Interview Cheat Sheet

## Master Production Architecture
```mermaid
flowchart TB
    U["Clients (Web / Mobile)"] --> DNS["DNS (Geo-Routing / Failover)"]
    DNS --> CDN["CDN (Static Media + Edge Functions)"]
    CDN --> GW["API Gateway (Auth, Rate Limiter, Routing, Logs)"]
    GW --> LB["Load Balancer (Health Checks)"]
    LB --> SVC["Stateless Auto-Scaled Microservices (Circuit Breaker, Retry + Jitter, Idempotency)"]
    SVC --> CACHE["Redis Cache (Cache-Aside / Write-Through / Distributed Lock)"]
    CACHE -->|"Miss / Writes"| DBW[("Primary DB + Shards")]
    DBW -->|"WAL / Binlog"| DBR[("Read Replicas")]
    SVC --> MQ["Message Queue (Kafka / RabbitMQ + DLQ)"]
    MQ --> WRK["Async Workers"]
    DBW -->|"CDC / Kafka"| SRCH["Search (Elasticsearch / Vector DB)"]
    SVC -.->|"Logs, Metrics, Traces"| OBS["Observability (ELK + Prometheus + Grafana + Alertmanager)"]
```

## How to Answer a "Design X" Interview Question
1. **Clarify Functional Requirements (FR):** Core features users interact with.
2. **Clarify Non-Functional Requirements (NFR):** Scale (users, QPS), latency, availability (`99.99%` = ~52 min downtime/year), consistency (`CP` vs `AP`).
3. **Back-of-the-Envelope Estimates:** Read/write ratio (often 90/10), QPS, storage, bandwidth.
4. **High-Level Diagram:** Clients -> DNS -> CDN -> API Gateway -> LB -> Stateless Services -> Cache -> DB + Queues.
5. **Data Model & DB Choice:** SQL vs NoSQL justification, schemas, indexes, partitioning/sharding.
6. **Scale & Reliability Deep Dive:** Replicas, caching patterns + stampede fixes, consistent hashing, async queues + DLQ, rate limiting, circuit breakers, retries + backoff + idempotency.
7. **Trade-Offs & Observability:** CAP choices, cost vs latency, logs/metrics/traces/alerts (`P99` latency, Four Golden Signals).

## Rapid-Fire One-Line Interview Answers
| Question | Crisp Answer |
| :--- | :--- |
| **HLD vs LLD** | HLD = *what* to build (architecture, scaling); LLD = *how* to build (classes, schemas, APIs, code). |
| **Monolith vs Microservices** | Single deployable unit vs independent domain services with own DBs; start monolith, split at scale. |
| **Vertical vs Horizontal Scaling** | Bigger machine vs more machines; horizontal removes hardware ceilings and SPOF. |
| **Stateful vs Stateless** | Stateless servers scale freely via JWTs or shared Redis; stateful breaks behind LBs without sticky sessions. |
| **LB Algorithms** | Round Robin, Weighted RR (interleaved, saves cost), Least Connections, IP Hash (sticky sessions). |
| **Forward vs Reverse Proxy** | Forward hides clients (filtering, VPN); Reverse hides servers (LB, SSL termination, DDoS). |
| **API Gateway vs LB** | Gateway handles API-level routing, auth, rate limiting, transformation; LB distributes traffic across instances. |
| **SQL vs NoSQL** | Rigid tables + JOINs + ACID vs flexible schema + horizontal scale + eventual/tunable consistency (BASE). |
| **Database Index** | B-Tree/B+ Tree avoiding full scans; speeds reads, slows writes, uses disk/RAM. |
| **Partitioning vs Sharding** | Logical splits inside 1 DB (Partitioning) vs separate DB servers (Sharding). |
| **Replication & Read Replicas** | Copies for HA & 90% read scale; async lag causes stale reads (send critical reads to Primary); **not a backup**. |
| **CAP Theorem** | Under network partitions (`P`), pick Consistency (`CP`, e.g., banking) or Availability (`AP`, e.g., YT views). |
| **ACID & Isolation** | Atomicity, Consistency, Isolation, Durability; Dirty/Non-Repeatable/Phantom reads controlled by isolation tiers. |
| **MVCC** | Row versioning so readers don't block writers and writers don't block readers (`VACUUM` cleans old versions). |
| **Cache Patterns** | Cache-Aside (read-heavy, delete on write), Write-Through (consistent), Write-Back (write-heavy, data-loss risk). |
| **Cache Stampede Fixes** | Locking (Single Flight + TTL), Request Coalescing, TTL Jitter, Early Refresh, Stale-While-Revalidate, Warming. |
| **LRU Implementation** | HashMap + Doubly Linked List for `O(1)` get/put/eviction. |
| **CDN & Edge Computing** | CDN caches static content at PoPs (Pull/Push, cache-busting versioning); Edge runs latency-sensitive code nearby. |
| **Kafka vs RabbitMQ** | Retained pull log for high-throughput streaming & replay vs smart-routing push queue for background jobs. |
| **Consistent Hashing** | Hash ring (`0..2^32-1`) + virtual nodes; only `~K/N` keys move on node changes. |
| **Distributed Lock** | Shared store (Redis `SET NX PX` / ZK) + TTL + unique owner ID + monotonic **Fencing Token**. |
| **2PC vs Saga** | Blocking atomic two-phase commit vs non-blocking local transactions with reverse compensating actions. |
| **Rate Limiter Algorithms** | Token Bucket (bursts), Leaky Bucket (smooth), Fixed Window (edge burst), Sliding Log (exact), Sliding Counter (balanced). |
| **Circuit Breaker & Retry** | Closed/Open/Half-Open fail-fast + fallback; retry only transient errors with capped Exponential Backoff + Jitter. |
| **Idempotency** | Same effect on 1x or 10x calls; protect `POST` payments with unique `Idempotency-Key` + DB unique constraint. |
| **Inverted Index & Search** | `Term -> Posting List` (`O(log n)` lookup, BM25, Levenshtein); Elasticsearch is NRT search, never primary DB. |
| **Vector DB & RAG** | Embeddings + ANN (`HNSW/IVF`) for meaning search; RAG retrieves top chunks (Hybrid + Re-rank + Metadata filter) to ground LLMs. |
| **Observability** | Logs (What), Metrics (How much — Counter/Gauge/Histogram, `P99` latency), Traces (Where); monitor 4 Golden Signals. |

## Common Interview Pitfalls
- Jumping straight to tools (Kafka, Redis, MongoDB) before clarifying FR & NFR.
- Quoting **average latency** instead of **P99 tail latency**.
- Treating a **Read Replica** as a backup or **Elasticsearch** as a primary database.
- Retrying non-idempotent `POST` requests without an `Idempotency-Key` (double-charging users).
- Caching without invalidation or TTL (or forgetting TTL Jitter on hot keys).
- Sharding too early before exhausting indexing, caching, and read replicas.
