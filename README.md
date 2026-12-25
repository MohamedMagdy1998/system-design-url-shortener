# URL Shortener: System Design

## Functional Requirements
1- Create Short URL (v1): A user submits a long URL and gets a unique, short URL back.
2- Redirect (v1): The short URL redirects the user to the original long URL using an HTTP redirect (302 Found not to be cached in the browser).
3- Link Expiration (v1): Users can set (TTL) for a short link. After it expires, it stops redirecting and returns 410 Gone.
4- Custom Alias (v1): Users can choose a custom short code.
5- Basic Analytics (Out of Scope for v1): Track total click count and timestamp.
User Accounts & Authentication (Out of Scope for v1): Login/signup so users can manage, edit, or delete their links.

## Non-Functional Requirements
1. Low Redirect Latency: 99% of redirects (p99) must complete in under 100 ms.
2. High Availability over Consistency: The system must stay up 99.9% of the time.
3. Scale/Throughput: Support 100M new URLs/month and a 100:1 read-to-write ratio.
4. High Read Performance: Reads (redirects) happen 100× more often than writes, so the system must be read-heavy optimized.
5. Durability: Once a short URL is created, it must not be lost for at least 5 years (unless it expires earlier).
6. Security (Out of Scope for simplicity for v1): Rate limiting on URL creation.

## Capacity Estimation
1. Write Request/Second = 100M / 30*24*3600 = 39 Writes/Second
2. Read Request/Second = 39 * 100 = 3900 Reads/Second
3. Assume peak_factor = 3
   - Peak Write Request/Second = 3*39 = 117 Writes/Second
   - Peak Read Request/Second = 3*3900 = 11700 Reads/Second
4. Total months = 5 years * 12 = 60 months
5. Total URLs = 60 * 100M = 6 Billion
6. Storage = 6 Billion * 500 MB (Record Size) = 3 TB
7. Incoming (Write Bandwidth) = 39 * 500 = 19500 Bytes / Sec (19500 * 3 if you need it in peek)
8. Outgoing (Read Bandwidth) = 3900 * 500 = 1,950,000 Bytes / Sec (1,950,000 * 3 if you need it in peek)
9. Caching by following the Pareto rule (80/20):
   - Daily Read = 3900 * 24 * 3600 = 337 M Reads/Day
   - Cache Layer Calculations = 337M * 500 bytes * 0.20 (Ratio) = 34 GB

## Architecture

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

## Request Flows

### A. Create Short URL Flow (POST /api/v1/urls)
1. The client sends long_url (and optional custom_alias/expires_at) to the load balancer.
2. The load balancer forwards the request to the stable app server.
3. The app server gets a unique ID from the Counter/ID Service and encodes it to Base62.
4. The app server writes {short_code, long_url, created_at, expires_at} to the cache if it's not found and to the primary DB.
5. The app server returns 201 Created with the short URL.

### B. Redirect Flow (GET /{short_code})
1. Client visits short code and the request hits Load Balancer → App Server.
2. The app server checks Redis Cache first for short code.
3. Cache Hit: Returns long_url immediately
4. Cache Miss: App Server queries the Read Replica DB.
   1. If not found → return 404 Not Found.
   2. If expired → return 410 Gone.
   3. If valid → store it in Redis (with TTL related to five years or explicit expiration time) and return the redirect.
5. App server sends HTTP 302 Found with the Location: {long_url} header, so the browser redirects. (Using 302 instead of 301)

## Role of Each Component (Short Explanation)
1. Client: Sends API requests to create short URLs and clicks short links in the browser or mobile app.
2. Load Balancer: Spreads incoming traffic across multiple app servers, so users never see downtime.
3. App Servers: Handle URL validation, Base62 encoding, cache checks, and HTTP redirects. Because they are stateless, we can easily add more servers when traffic overhead.
4. ID / Counter Service: Hands out unique numeric IDs (often in ranges/batches) so two servers never generate the same short code at the same time. (Another approach of Hash causes a collision problem.)
5. Redis Cache: Keeps the hottest 20% of URLs in RAM so most redirects finish in a few milliseconds without touching the database disk.
6. Primary Database: Stores all URL records permanently and handles all write operations (POST).
7. Read Replica Database: Holds a copy of the Primary DB and handles all read queries (GET on cache miss), so heavy read traffic never slows down writes.

## Decisions with Trade-offs

### 1- Counter + Base62 (a-z, A-Z, 0-9) vs. Hash vs. Pre-Generated Keys:
- My Decision is Counter + Base62(a-z,A-Z,0-9) because ------>>>>
  1. It will guarantee uniqueness and speed, but the drawback is that it is easily predictable.
  - Hash isn't valid because of the collision problem and look-up in DB, despite of the possibility of adding indexing to the DB to solve the second one.
  - Pre-Generated Key Service: Generating billions of random keys ahead of time and storing them in a separate DB adds extra infrastructure complexity we don't need.

### 2- SQL or NoSQL for storage and why:
1. I will use NoSQL (MongoDB), because we don't have complex joins or transactions
2. and we can afford the eventual consistency pitfall in comparison to fast look-up and easy horizontal scaling.

### 3- Where does caching fit, and what eviction policy would you use?
1. It will fit in the request between the app server and replicas (DB).
2. Eviction Policy: LRU (Least Recently Used), because older, unvisited links will fall out of RAM while most visited links stay fast in memory,
3. but it has a cost that the first request of every query will hit the database after useless hitting of caching, which causes extra latency.

### 4- What is the single point of failure in your design, and how do you remove it?
1. Load Balancer: If we run only one load balancer and it crashes, users can't reach any app server even if the servers are healthy.
2. App Servers: Running a single API server means any crash or deployment stops the entire service.
3. We prevent this by running multiple stateless app servers behind the load balancer.
4. Database: A single database server risks total downtime and data loss if it fails. We prevent this with a primary + read replica architecture.

---

🔗 [View Interactive Board on Miro](https://miro.com/app/board/uXjVE_puuA8=/?moveToWidgets=AQAS2YG_lKCFgIAw7rMUlKMGjtUJqwGIA8jqBZuH7gEB2agV17IHAfe5BcaZIQGdv_oN7t5qAQ)
