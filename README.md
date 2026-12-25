# URL Shortener — High-Level Design (HLD)

A high-level system design for a scalable URL shortening service (similar to bit.ly), covering requirements, capacity estimation, architecture, request flows, and key engineering trade-offs.

---

## Table of Contents
1. [Requirements](#1-requirements)
2. [Capacity Estimation](#2-capacity-estimation)
3. [System Architecture](#3-system-architecture)
4. [Request Flows](#4-request-flows)
5. [Role of Each Component](#5-role-of-each-component)
6. [Decisions & Trade-offs](#6-decisions--trade-offs)

---

## 1. Requirements

### Functional Requirements
1. **Create Short URL (v1):** A user submits a long URL and gets a unique, short URL back.
2. **Redirect (v1):** The short URL redirects the user to the original long URL using an HTTP redirect (`302 Found`, not cached in the browser).
3. **Link Expiration (v1):** Users can set a TTL for a short link. After it expires, it stops redirecting and returns `410 Gone`.
4. **Custom Alias (v1):** Users can choose a custom short code.
5. **Basic Analytics *(Out of Scope for v1)*:** Track total click count and timestamp.
6. **User Accounts & Authentication *(Out of Scope for v1)*:** Login/signup so users can manage, edit, or delete their links.

### Non-Functional Requirements
1. **Low Redirect Latency:** 99% of redirects (p99) complete in **under 100 ms**.
2. **High Availability over Consistency:** The system stays up **99.9%** of the time.
3. **Scale / Throughput:** Support **100M new URLs/month** and a **100:1 read-to-write ratio**.
4. **High Read Performance:** Reads happen 100x more often than writes, so the system is optimized for reads.
5. **Durability:** A created short URL must not be lost for at least **5 years** (unless it expires earlier).
6. **Security *(Out of Scope for v1)*:** Rate limiting on URL creation.

---

## 2. Capacity Estimation

| Metric | Formula / Calculation | Result |
| :--- | :--- | :--- |
| **Write Requests/sec (Avg)** | `100M / (30 × 24 × 3600)` | **~39 writes/s** |
| **Read Requests/sec (Avg)** | `39 × 100` | **3,900 reads/s** |
| **Peak Writes/sec (`peak_factor = 3`)** | `3 × 39` | **117 writes/s** |
| **Peak Reads/sec (`peak_factor = 3`)** | `3 × 3,900` | **11,700 reads/s** |
| **Total Duration** | `5 years × 12` | **60 months** |
| **Total URLs (5 Years)** | `60 × 100M` | **6 billion URLs** |
| **Total Storage (5 Years)** | `6B × 500 bytes` | **3 TB** |
| **Incoming Bandwidth (Write)** | `39 × 500 bytes` | **19,500 bytes/s** (`×3` at peak) |
| **Outgoing Bandwidth (Read)** | `3,900 × 500 bytes` | **1,950,000 bytes/s** (`×3` at peak) |
| **Daily Reads** | `3,900 × 24 × 3600` | **~337M reads/day** |
| **Cache Size (80/20 Pareto Rule)** | `337M × 500 bytes × 0.20` | **~34 GB** |

---

## 3. System Architecture

```mermaid
flowchart LR
    classDef client fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef edge fill:#9CE6FF,stroke:#4FB1D3,color:#1C4657
    classDef app fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef svc fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef cache fill:#FFB575,stroke:#CA7933,color:#542700
    classDef db fill:#A0C4FB,stroke:#6A8BBF,color:#14315E

    Client[Client]:::client
    LB[Load Balancer]:::edge
    App1[App Server 1]:::app
    App2[App Server 2]:::app
    KGS["ID / Counter Service (Base62)"]:::svc
    Cache["Redis Cache (LRU + Replica)"]:::cache
    DBPrimary["Primary DB (Writes)"]:::db
    DBReplica["Read Replica DB (Reads)"]:::db

    Client --> LB
    LB --> App1
    LB --> App2

    App1 --> KGS
    App2 --> KGS

    App1 --> Cache
    App2 --> Cache

    App1 --> DBPrimary
    App2 --> DBPrimary

    Cache -.->
