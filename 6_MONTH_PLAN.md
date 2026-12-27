# 6-Month Backend + Applied AI Switch Plan (TCS Digital → SDE-2 / Applied AI)

> [!IMPORTANT]
> You also have an interactive tracking dashboard in `index.html` (hosted live on Vercel) where you can check off DSA problems, System Design topics, project milestones, daily study streaks, and job applications (with local persistence + JSON/Markdown export).

---

## 1. Sustainable Weekly Schedule (~18–20 hrs/week)

Designed to run consistently alongside a full-time TCS schedule without burning out.

### Weekdays (Mon–Fri · 2.5 hrs/day)
| Time Slot | Duration | Focus |
| :--- | :--- | :--- |
| **6:45 – 8:00 AM** | 75 min | **DSA** (fresh mind): 1–2 problems — 35m solve, 20m optimal review, 20m pattern notes |
| **8:30 – 9:45 PM** | 75 min | **Mon/Wed/Fri:** Java, PostgreSQL, LLD/HLD study · **Tue/Thu:** Hands-on Project coding |

### Weekends (Sat–Sun · 8 hrs total)
| Time Slot | Duration | Focus |
| :--- | :--- | :--- |
| **Sat Morning (9:00 – 11:30 AM)** | 2.5 hrs | Timed DSA contest / 3–4 medium-hard problems + revise week's mistakes |
| **Sat Afternoon (3:00 – 5:30 PM)** | 2.5 hrs | Deep Project Sprint (ship a working vertical slice every weekend) |
| **Sun Morning (9:30 – 12:00 PM)** | 2.5 hrs | 1 timed LLD Machine Coding round or HLD architecture write-up + Applied AI lab |
| **Sun Evening (5:00 – 5:30 PM)** | 30 min | Update tracker, plan next week, shut down and rest |

---

## 2. 6-Month / 24-Week Execution Roadmap

```mermaid
flowchart LR
  M1["Months 1–2<br/>DSA Core + Java/PG/Kafka<br/>+ Project 1 Core"] --> M2["Months 3–4<br/>Graphs/DP + LLD/HLD<br/>+ Ship Project 1"]
  M2 --> M3["Months 4–5<br/>Applied AI + pgvector RAG<br/>+ Ship Project 2"]
  M3 --> M4["Months 5–6<br/>Mocks + GCC Wave 1<br/>→ Resign → Product Wave 2"]
```

### Month 1: Core DSA + Java Concurrency & Spring Internals
- **Week 1:** Arrays & Hashing (10–12 problems) · JVM, GC, `HashMap` vs `ConcurrentHashMap` · Set up GitHub + Java 21/Postgres/Docker starter
- **Week 2:** Two Pointers & Sliding Window (12 problems) · Java Memory Model (`volatile`), `ExecutorService`, `ThreadPoolExecutor` · Draft Project 1 HLD & ER schema
- **Week 3:** Monotonic Stack & Binary Search on Answer (12 problems) · Locks (`ReentrantLock`, `Semaphore`), `CompletableFuture`, Java 21 Virtual Threads · Project 1: Spring Boot + Flyway + Postgres schema
- **Week 4:** Linked Lists + LRU Cache + Month 1 revision · Spring IoC, AOP Proxies, `@Transactional` pitfalls · Project 1: Idempotent REST APIs + `@Version` optimistic locking

### Month 2: Trees/Heaps + PostgreSQL Internals + Redis & Kafka
- **Week 5:** Binary Trees & BST (10 problems) · PostgreSQL B-Tree, Composite, Partial, GIN indexes + `EXPLAIN ANALYZE` · Optimize Project 1 queries & record before/after metrics
- **Week 6:** Hard Trees + Tries (8 problems) · Postgres MVCC, Isolation Levels, `FOR UPDATE SKIP LOCKED`, JPA N+1 fixes · Project 1: Redis Token Bucket Rate Limiter (Lua script)
- **Week 7:** Heaps / Two Heaps / K-way Merge (9 problems) · Redis caching & stampede protection, HikariCP, Spring Security JWT · Add Redis caching + JWT auth to Project 1
- **Week 8:** Backtracking (Subsets, Permutations, Word Search, N-Queens) · Kafka architecture (partitions, consumer groups, offsets, DLQ) · Project 1: Transactional Outbox + Kafka events

### Month 3: Graphs/DP + LLD/HLD + Ship Project 1
- **Week 9:** Graphs I (BFS/DFS, Multi-source BFS, Topo Sort) · SOLID, Design Patterns, LLD: Parking Lot & Rate Limiter · Project 1: Resilience4j circuit breaker + DLQ retry
- **Week 10:** Graphs II (DSU, Dijkstra, Bellman-Ford, Word Ladder) · Timed 90m LLD: Splitwise & BookMyShow (seat locking) · Project 1: Docker Compose + Prometheus/Actuator metrics
- **Week 11:** 1D DP (Robber, Coin Change, Word Break, LIS, Partition Subset) · HLD fundamentals (LB, Consistent Hashing, Sharding, CAP) + URL Shortener & Rate Limiter HLD · Project 1: k6 load test & tuning
- **Week 12:** Month 1–3 timed DSA revision · LLD: Thread-Safe LRU/LFU Cache · HLD: Notification System & Payment Ledger · **Ship Project 1** (architecture diagrams + README + short demo)

### Month 4: Advanced Patterns + Applied AI Engineering + Start Project 2
- **Week 13:** 2D DP (LCS, Edit Distance, Unique Paths, Stock Cooldown) · HLD: Chat System & Distributed Job Scheduler · Python FastAPI/Pydantic async refresher (or Spring AI) · Start Project 2 setup (`pgvector` Docker)
- **Week 14:** Greedy & Intervals (Merge Intervals, Meeting Rooms II, Gas Station) · Embeddings, HNSW indexes in `pgvector`, Hybrid Search (BM25 + Vector RRF) · Project 2: Ingestion + Hybrid retrieval
- **Week 15:** 10 timed mixed Medium/Hard DSA problems · Structured JSON outputs, Tool/Function calling, MCP basics · Project 2: Streaming SSE citations + bounded Agent tool calling
- **Week 16:** 10 timed mixed DSA + LLD (Task Scheduler / Ride Sharing) · HLD: Production RAG & LLM Gateway at Scale, Guardrails · Project 2: Redis semantic cache + per-user token/cost limits

### Month 5: LLM Evals + Ship Project 2 + Mock Interviews + Wave 1 Applications
- **Week 17:** 10 timed DSA (no IDE autocomplete) · LLM Evals (Golden dataset, faithfulness, latency/cost tradeoffs) · Project 2: Automated 40-query Eval suite + Langfuse/trace logging · Rewrite 1-page resume
- **Week 18:** Top-50 pattern speed review · Prepare 8 STAR behavioral stories + Java/Spring rapid-fire sheet · **Ship Project 2** (live demo + eval benchmark README) · **Launch Wave 1 GCC applications**
- **Week 19:** 2 timed 45m DSA mocks + 8 targeted problems · 1 LLD mock + 1 HLD mock · Send 15–20 referral requests/week (GCCs & MNCs)
- **Week 20:** Daily 1–2 DSA + fix interview gaps · Active GCC interview loops · Keep LinkedIn/Naukri/Instahyre active daily

### Month 6: First Offer → Resignation → Product/Startup Wave → Negotiation
- **Week 21:** Company-tagged DSA + Project architecture defense · Convert **Offer #1** (GCC/MNC comfortable with 90-day notice)
- **Week 22:** Put down papers (unlocking notice-period countdown) · Update Naukri/Instahyre to *"Serving Notice Period"* · **Launch Wave 2** (Product companies, FinTechs & AI startups)
- **Week 23:** High-frequency SDE-2 DSA warmup + Hiring Manager / Bar-Raiser prep · Run 2–3 competing final loops in parallel
- **Week 24:** Offer comparison & negotiation (fixed base vs bonus/ESOPs, team quality, tech stack) · Finalize offer & complete smooth TCS handover

---

## 3. Two Portfolio Projects (Built to Stand Out)

### Project 1: Resilient Order & Payment Processing Platform *(Java Backend Proof)*
- **Stack:** Java 21, Spring Boot 3, PostgreSQL, Redis, Kafka, Resilience4j, Docker, Prometheus
- **Engineering Highlights:** Double-entry ledger schema, `Idempotency-Key` + `@Version` optimistic locking, Redis Lua token-bucket rate limiter, Transactional Outbox + Kafka DLQ, k6 load-test report with `EXPLAIN ANALYZE` optimizations.

### Project 2: Production Hybrid-RAG & Agentic Engineering Copilot *(Applied AI Edge)*
- **Stack:** Python (FastAPI) or Spring AI, PostgreSQL + `pgvector`, Redis, LLM APIs, Eval Suite, Langfuse/OpenTelemetry
- **Engineering Highlights:** Structure-aware chunking, Hybrid BM25 + `pgvector` HNSW search with RRF reranking, structured JSON citations over SSE, bounded agentic tool calling with guardrails, Redis semantic cache, and a 40-query automated evaluation harness proving measurable retrieval/accuracy gains.

---

## 4. TCS 90-Day Notice Period Strategy

> [!TIP]
> Do not resign without an offer, and do not wait until Month 6 to start applying.

1. **Wave 1 (Month 4.5–5.5):** Prioritize GCCs and established MNCs (Walmart Global Tech, JPMorgan, Morgan Stanley, Visa, Mastercard, Target, Salesforce, ServiceNow, PayPal, Wells Fargo) via referrals—they routinely accept 90-day notice periods.
2. **Trigger the Clock (Month 5.5):** Once Offer #1 is in hand and you resign, your remaining notice period drops into the 30–60 day window.
3. **Wave 2 (Month 6):** Mark your profiles as *"Serving Notice Period"* and target high-paying product companies, fintechs, and AI startups (Razorpay, PhonePe, Flipkart, Swiggy, Intuit, Atlassian, Series B+ AI startups) for stronger comp and competing-offer leverage.
