# URL Shortener: System Design (HLD)

A complete high-level system design for a scalable URL shortening service (similar to bit.ly), covering functional and non-functional requirements, capacity estimation, system architecture, request flows, component roles, and key engineering decisions with trade-offs.

---

## Table of Contents
1. [Functional Requirements](#1-functional-requirements)
2. [Non-Functional Requirements](#2-non-functional-requirements)
3. [Capacity Estimation](#3-capacity-estimation)
4. [Architecture](#4-architecture)
5. [Request Flows](#5-request-flows)
6. [Role of Each Component](#6-role-of-each-component)
7. [Decisions and Trade-offs](#7-decisions-and-trade-offs)
8. [Interactive Board](#8-interactive-board)

---

## 1. Functional Requirements
1. **Create Short URL (v1):** A user submits a long URL and gets a unique, short URL back.
2. **Redirect (v1):** The short URL redirects the user to the original long URL using an HTTP redirect (`302 Found`, not cached in the browser).
3. **Link Expiration (v1):** Users can set a TTL for a short link. After it expires, it stops redirecting and returns `410 Gone`.
4. **Custom Alias (v1):** Users can choose a custom short code.
5. **Basic Analytics *(out of scope for v1)*:** Track total click count and timestamp.
6. **User Accounts & Authentication *(out of scope for v1)*:** Login/signup so users can manage, edit, or delete their links.

---

## 2. Non-Functional Requirements
1. **Low Redirect Latency:** 99% of redirects (p99) complete in **under 100 ms**.
2. **High Availability over Consistency:** The system stays up **99.9%** of the time.
3. **Scale / Throughput:** Support **100M new URLs/month** and a **100:1 read-to-write ratio**.
4. **High Read Performance:** Reads happen 100x more often than writes, so the system is optimized for reads.
5. **Durability:** A created short URL must not be lost for at least **5 years** (unless it expires earlier).
6. **Security *(out of scope for v1)*:** Rate limiting on URL creation.

---

## 3. Capacity Estimation

| Metric | Formula / Calculation | Result |
| :--- | :--- | :--- |
| **Write Requests/sec (Avg)** | `100M / (30 * 24 * 3600)` | **~39 writes/s** |
| **Read Requests/sec (Avg)** | `39 * 100` | **3,900 reads/s** |
| **Peak Writes/sec (`peak_factor = 3`)** | `3 * 39` | **117 writes/s** |
| **Peak Reads/sec (`peak_factor = 3`)** | `3 * 3,900` | **11,700 reads/s** |
| **Total Months** | `5 years * 12` | **60 months** |
| **Total URLs (5 Years)** | `60 * 100M` | **6 billion URLs** |
| **Storage (5 Years)** | `6 billion * 500 bytes (record size)` | **3 TB** |
| **Incoming (Write) Bandwidth** | `39 * 500 bytes` | **19,500 bytes/s** (`x3` at peak) |
| **Outgoing (Read) Bandwidth** | `3,900 * 500 bytes` | **1,950,000 bytes/s** (`x3` at peak) |
| **Daily Reads (80/20 Pareto Rule)** | `3,900 * 24 * 3600` | **~337M reads/day** |
| **Cache Size (80/20 Pareto Rule)** | `337M * 500 bytes * 0.20` | **~34 GB** |

---

## 4. Architecture

```mermaid
flowchart LR
    Client["Client"]
    LB["Load Balancer"]
    App1["App Server 1"]
    App2["App Server 2"]
    KGS["ID / Counter Service (Base62)"]
    Cache["Redis Cache (LRU + Replica)"]
    DBPrimary["Primary DB (Writes)"]
    DBReplica["Read Replica DB (Reads)"]

    Client --> LB
    LB --> App1
    LB --> App2

    App1 --> KGS
    App2 --> KGS

    App1 --> Cache
    App2 --> Cache

    App1 --> DBPrimary
    App2 --> DBPrimary

    Cache -.->|Cache Miss| DBReplica
    DBPrimary -->|Replication| DBReplica
```

---

## 5. Request Flows

### A. Create Short URL (`POST /api/v1/urls`)
1. The client sends `long_url` (and optional `custom_alias` / `expires_at`) to the load balancer.
2. The load balancer forwards the request to a healthy app server.
3. The app server gets a unique ID from the Counter/ID Service and encodes it to Base62.
4. The app server writes `{short_code, long_url, created_at, expires_at}` to the primary DB. *(Not written to the cache on create to follow the Cache-Aside pattern.)*
5. The app server returns `201 Created` with the short URL.

### B. Redirect (`GET /{short_code}`)
1. The client visits the short code. The request goes `Load Balancer -> App Server`.
2. The app server checks the Redis cache first for the short code.
3. **Cache hit:** return `long_url` immediately.
4. **Cache miss:** the app server queries the read replica DB.
   - **Not found:** return `404 Not Found`.
   - **Expired:** return `410 Gone`.
   - **Valid:** store it in Redis (TTL tied to five years or the explicit expiration time) and return the redirect.
5. The app server sends HTTP `302 Found` with the `Location: {long_url}` header, so the browser redirects. *(302 is used instead of 301.)*

---

## 6. Role of Each Component
- **Client:** Sends API requests to create short URLs and clicks short links in the browser or mobile app.
- **Load Balancer:** Spreads incoming traffic across multiple app servers, so users never see downtime.
- **App Servers:** Handle URL validation, Base62 encoding, cache checks, and HTTP redirects. They are stateless, so we can add more servers when traffic grows.
- **ID / Counter Service:** Hands out unique numeric IDs (often in ranges/batches) so two servers never generate the same short code. *(Hashing is another approach, but it causes collisions.)*
- **Redis Cache:** Keeps the hottest 20% of URLs in RAM, so most redirects finish in a few milliseconds without touching the database disk.
- **Primary Database:** Stores all URL records permanently and handles all writes (`POST`).
- **Read Replica Database:** Holds a copy of the primary DB and handles all reads (`GET` on cache miss), so heavy read traffic never slows down writes.

---

## 7. Decisions and Trade-offs

### 1. Counter + Base62 (`a-z`, `A-Z`, `0-9`) vs. Hash vs. Pre-Generated Keys
**Decision:** Counter + Base62.
- It guarantees uniqueness and speed. The drawback is that codes are easily predictable.
- Hash isn't a good fit because of collisions and the DB look-up needed to detect them. Indexing the DB could solve the look-up problem.
- A pre-generated key service means generating billions of random keys ahead of time and storing them in a separate DB. That adds infrastructure complexity we don't need.

### 2. SQL or NoSQL for Storage, and Why
I will use **NoSQL (MongoDB)**. We have no complex joins or transactions, and we can accept eventual consistency in exchange for fast look-ups and easy horizontal scaling.

### 3. Where Does Caching Fit, and What Eviction Policy?
- The cache sits between the **app server** and the **read replica DB**.
- **Eviction policy:** **LRU (Least Recently Used)**. Older, unvisited links fall out of RAM while the most visited links stay fast in memory.
- **Trade-off:** The first request for any link misses the cache and then hits the database, which adds latency.

### 4. Single Points of Failure (SPOF) Analysis & Mitigation
A **Single Point of Failure (SPOF)** is any single component whose failure would bring down the entire system. To meet our **99.9% availability** target, we eliminate SPOFs at every layer using **redundancy and automatic failover**:

- **Load Balancer:** If we run only one load balancer and it crashes, users cannot reach any app server even if the servers are healthy. **Fix:** Deploy an **Active + Standby pair** with automatic failover—if the primary fails, the standby takes over immediately.
- **App Servers:** Running a single API server means any crash or deployment stops the entire service. **Fix:** Run **multiple stateless app servers** behind the load balancer. If one server goes down, traffic is routed to the healthy ones with no downtime.
- **Redis Cache:** If a single cache instance fails, sudden redirect traffic can overload the database and cause downtime. **Fix:** Use a **Primary + Replica Redis setup**. Even if the entire cache goes down, our cache-aside design allows requests to fall back to the read replica database (slightly slower, but the system stays up).
- **Database:** A single database server risks both total downtime and data loss if its hardware fails. **Fix:** Use a **Primary + Read Replica architecture**. Read replicas handle normal redirect misses, and if the primary fails, a replica can be promoted to take over writes.

**Trade-off:** Eliminating SPOFs increases cloud infrastructure costs (for extra standby servers and replicas) and adds a bit more monitoring and DevOps setup, which is a necessary cost for high availability.

---

## 8. Interactive Board

🔗 [View Interactive Board on Miro](https://miro.com/app/board/uXjVE_puuA8=/?moveToWidgets=AQAS2YG_lKCFgIAw7rMUlKMGjtUJqwGIA8jqBZuH7gEB2agV17IHAfe5BcaZIQGdv_oN7t5qAQ)
