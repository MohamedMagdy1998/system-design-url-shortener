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

    Cache -.->|Cache Miss| DBReplica
    DBPrimary -->|Replication| DBReplica
```
