# 20 System Design Concepts Every Engineer Must Know

Adapted from the visual guide by @Jayraidxyz (free textbook style, 2027 edition). Uses a fictional shopping app called **Snapcart** that grows from 1,000 to 10 million users.

Agents can write the code. System design is deciding how the pieces fit when a million people show up at once.

---

## How it handles more users

### 1. Vertical vs Horizontal Scaling
- **Vertical**: Bigger machine (more CPU/memory). Simple, but hits a ceiling and is a single point of failure.
- **Horizontal**: More machines. No practical ceiling, but needs coordination. Others keep serving if one dies.
- Most systems start vertical and go horizontal when it hurts.

### 2. Load Balancing
Sits in front of servers and spreads requests. Skips servers that are down.
- Common methods: round robin, least connections, hashing (same user → same server).
- Health checks: load balancer pings servers and stops sending traffic to failed ones.
- Users never know which server answered.

### 3. Caching
Keeps answers to common questions in fast memory so you don’t hit the database every time. The fastest request is the one that never reaches the database.
- **Hit**: answer from cache. **Miss**: ask database, then save it.
- Common problems: stale data (fix with TTL), cache full (LRU eviction), stampede (let one request refill).
- Tools: Redis, Memcached.

### 4. CDN
Copies images, videos, and files to servers around the world so users download from nearby. Distance is speed.
- Snapcart serves product photos from a CDN and only hits its own servers for prices and carts.

### 5. SQL vs NoSQL
- **SQL**: Tables, fixed schema, strong at joins and transactions. Used for orders and payments.
- **NoSQL**: Documents, key-value, wide columns. Flexible and scales easily. Used for activity feed and sessions.
- Pick by how you’ll read the data, not by what’s fashionable. Most real systems use both.

### 6. Indexing
Like the index at the back of a book. Without an index the database scans every row; with one it jumps straight to the right rows.
- Trade-off: indexes make reads fast and writes slower. Index what you search by.

### 7. Replication
Keep copies of the database on several machines. One leader takes writes; followers copy and serve reads.
- Protects you from losing a machine.
- Replication lag: followers are a moment behind, so a read right after a write may show old data.

### 8. Sharding
When one database can’t hold all the data, split the rows across several databases by a key.
- Protects you from outgrowing one machine.
- Bad shard key creates a hot spot (most traffic on one shard).

### 9. Consistent Hashing
Spreads data across servers so adding or removing one moves only a small share of the keys instead of reshuffling everything.
- Used by caches and distributed databases (Cassandra, DynamoDB).

### 10–11. CAP and Consistency
Trade-off among Consistency, Availability, and Partition tolerance. You can only guarantee two of the three under network partitions.
- Many systems choose eventual consistency for scale and availability.

---

## How it stays correct and alive

### 12. Message Queues
Put a message on a queue and let workers handle it in the background. Turns a traffic spike into a to-do list.
- Checkout replies in milliseconds; emails and invoices happen later.
- Tools: RabbitMQ, SQS, Kafka.

### 13. Pub/Sub and Event-Driven Design
One service announces “order placed”; any number of other services react without the first one knowing they exist.
- Loose coupling. Adding a new consumer gets its own copy.
- Dead-letter queue: where messages go after failing too many times.

### 14. API Gateway
One front door for all services. Routes requests, handles login checks, logging, and limits in one place.
- Clients talk to one address; the gateway hides the mess behind it.

### 15. Rate Limiting
Cap how many requests a user or app can make in a time window.
- Methods: fixed window, sliding window, token bucket (allows short bursts).
- Returns HTTP 429 (Too Many Requests). Tell the client when to try again.

### 16. Monolith vs Microservices
- **Monolith**: One app, one deploy. Simple and fast to start; grows hard to change.
- **Microservices**: Many small services. Teams ship independently; more network calls and harder debugging.
- Start with a monolith. Split out a service only when a team or a scaling need clearly demands it.

### 17. Idempotency
Doing an operation twice has the same effect as doing it once. Networks retry and users double-click; idempotency stops charging someone twice.
- Use an Idempotency-Key header. Same key → return the first result, don’t change again.

### 18. Circuit Breaker
If a service keeps failing, stop calling it for a while instead of piling on. After a pause, let a few test requests through.
- States: Closed (normal), Open (fail fast), Half-open (testing).
- Prevents cascading failure.

### 19. Observability
You can’t fix what you can’t see.
- **Logs**: What happened, line by line.
- **Metrics**: How much, how fast, how often.
- **Traces**: Where did this request spend its time?
- Set alerts on what users feel: errors and slow responses.

### 20. Back-of-the-Envelope Estimates
Before designing, do rough maths: users, requests per second (QPS), storage.
- A design that’s right for 1,000 users is wrong for 10 million.
- Rough latencies (order of magnitude): memory ~100 ns, SSD ~100 µs, same data centre ~0.5 ms, across ocean ~150 ms.
- Interview framework: Requirements → Estimates → High-level design → Deep dive → Trade-offs.

---

## Interview Framework

1. **Requirements** — What must it do? How many users?
2. **Estimates** — Requests per second, storage per year.
3. **High-level design** — Boxes: clients, load balancer, services, data.
4. **Deep dive** — Cache, shard, queue where it hurts.
5. **Trade-offs** — What breaks first, and what you chose.

The real skill is naming the trade-off you made, and why.

---

## Relevance to ML / AI Roles

See [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md) for how these map to model serving, feature stores, RAG, and agent systems.

---

*Source: visual series by @Jayraidxyz — “20 System Design Concepts Every Engineer Must Know” (Snapcart example).*
