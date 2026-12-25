# URL Shortener — System Design (HLD)

A high-level system design for a scalable URL shortening service (like bit.ly), covering functional and non-functional requirements, capacity estimation, architecture, request flows, component roles, and key engineering decisions.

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
| **Write Requests/sec (Avg)** | `100M / (30 * 24 * 3600)` | **~39 writes/s** |
| **Read Requests/sec (Avg)** | `39 * 100` | **3,900 reads/s** |
| **Peak Writes/sec (`peak_factor = 3`)** | `3 * 39` | **117 writes/s** |
| **Peak Reads/sec (`peak_factor = 3`)** | `3 * 3,900` | **11,700 reads/s** |
| **Total Months** | `5 years * 12` | **60 months** |
| **Total URLs (5 Years)** | `60 * 100M` | **6 billion URLs** |
| **Storage (5 Years)** | `6 billion * 500 bytes` | **3 TB** |
| **Incoming (Write) Bandwidth** | `39 * 500 bytes` | **19,500 bytes/s** (`x3` at peak) |
| **Outgoing (Read) Bandwidth** | `3,900 * 500 bytes` | **1,950,000 bytes/s** (`x3` at peak) |
| **Daily Reads (80/20 Rule)** | `3,900 * 24 * 3600` | **~337M reads/day** |
| **Cache Size (80/20 Rule)** | `337M * 500 bytes * 0.20` | **~34 GB** |

---

## 3. System Architecture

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
