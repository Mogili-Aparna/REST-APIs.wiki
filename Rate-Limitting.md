## Why Rate Limiting?
- Prevents the **"noisy neighbor problem"** where one client consumes excessive shared resources.  
- Protects against:
  - Traffic spikes from legitimate clients.
  - Load tests from other services.
  - Malicious DDoS attacks.  
- Ensures fair resource usage, lower latency, and reduced request failures.

## Scaling vs. Rate Limiting
- Scaling out (or autoscaling) takes time and may not react quickly enough.  
- Load balancers can throttle requests but:
  - Treat all requests equally.
  - Lack knowledge of operation costs (fast vs. slow/heavy operations).  
- Application-level rate limiting is necessary for finer control.

## Requirements
### Functional
- For each request, return **boolean** → allow or throttle.  

### Non-functional
- **Fast** (per-request check) i.e, low latency
- **Accurate** (avoid unnecessary throttling).  
- **Scalable** (works with many hosts).  
- **Ease of integration** for multiple service teams.  
- **High availability & fault tolerance** → less critical; safe default is *not to throttle* if unsure.

## Simple Single-Host Solution
- **Rules Service + DB**: Stores throttling rules (CRUD).  
- **Rules Retriever**: Polls for updates, caches rules in memory.  
- **Client Identifier**: Builds unique key (login, IP, etc.).  
- **Rate Limiter**: Applies throttling logic using cached rules.  
- **Throttling actions** if exceeded:
  - Reject with error code (`429 Too Many Requests`).  
  - Queue for later.  
  - Drop silently.  

```mermaid
flowchart LR
    subgraph Service_Host [Service Host]
        A[Client Identifier Builder] -->|request| B[Rate Limiter]
        B -->|allow| C[Request Processor]
        B -->|reject| R[Reject Response]
        B --> D[Throttle Rules Cache]
        D <--> E[Throttle Rules Retriever]
    end

    E --> F[Rules Service]
    F --> G[(Rules Database)]
    G -->|"Client A allowed 500 req/sec"| F

    R -->|503 Service Unavailable / 429 Too Many Requests| A
    R --> Q[Queue]
```

## Algorithms
- **Fixed Window** / **Sliding Window**.  
- **Token Bucket Algorithm** (most common):
  - Bucket with max size, refill rate, current tokens, last refill timestamp.  
  - Each request consumes tokens (cost = 1 or more).  
  - Refill tokens over time.  
  - Reject if no tokens available.  

### Example:
- Bucket size = 10, refill = 10/s.  
- Request costs 6 → remaining 4.  
- After 200ms, +2 tokens refilled, then request costs 5 → remaining 1.  

## Object-Oriented Design (Single Host)
- **JobScheduler** → runs periodic rules retrieval.  
- **RulesCache** → stores rules in memory.  
- **ClientIdentifierBuilder** → creates client keys.  
- **RateLimiter (TokenBucketRateLimiter)** → checks/updates tokens.  
- **RetrieveRulesTask** → pulls rules from Rules Service.  

## Distributed Rate Limiting
- Problem: Requests may not be evenly distributed across hosts.  
- Each host must **share token usage info** to stay consistent.  
- Buckets can allow **negative tokens** to adjust across hosts.  

### Communication Strategies
1. **Full Mesh** – every host talks to every other host.  
   - Easy to implement, but not scalable (O(n²) messages).  
2. **Gossip Protocol** – random peer-to-peer info exchange (used at Yahoo).  
3. **Distributed Cache** (e.g., Redis cluster) – central authoritative state.  
4. **Leader-Based Coordination** – leader aggregates info and broadcasts results.  
   - Can use Paxos/Raft.  
   - Multiple leaders possible → more overhead but still correct.  

### Transport Protocol
- **TCP** → accurate but slower.  
- **UDP** → faster, but less reliable.  
- Choice depends on accuracy vs. performance tradeoff.

## Integration Approaches
1. **Library inside service**  
   - Fast, no IPC failures.  
   - Tight code integration.  
2. **Daemon (separate process)**  
   - Language-agnostic.  
   - Isolated memory usage.  
   - Easier adoption by service teams.  
   - Slightly slower (IPC overhead).  

## Failure Modes
- Daemon crash or network partition → fewer requests throttled (fails safe).  
- Buckets for inactive clients can be **evicted** to save memory.  
- Synchronization needed:
  - Token bucket state (thread safety).  
  - Cache operations (use concurrent maps).  

## Client Behavior on Throttling
- Retry with **exponential backoff + jitter**.  
- Queue for later processing.  

## Tradeoffs & Scaling
- Works well for clusters up to a few thousand hosts.  
- For massive clusters (tens of thousands), use **dedicated distributed cache**.  
- Tradeoff: Lower latency vs. higher accuracy & cost.  

---
