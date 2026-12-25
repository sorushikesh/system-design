# Scalability

**Level:** Java architect. **Versions used:** Java 25, Spring Boot 4.2,
PostgreSQL, Kubernetes. Throughput and latency figures are examples, not
benchmarks. Measure your own system before you decide.

------------------------------------------------------------------------

## 1. Scalability as a Design Property

**Scalability is a system's ability to handle more load by adding resources,
at an acceptable cost and without breaking its latency target.**

A claim such as "it scales" is incomplete. State it as a testable
requirement:

> Handle 5,000 requests per second with P99 below 300 ms, after losing one
> availability zone, and grow to 10,000 by adding instances only.

### Scalability vs performance

| Aspect      | Performance                    | Scalability                             |
|-------------|--------------------------------|-----------------------------------------|
| Question    | How fast is it at this load?   | What does the next unit of load cost?   |
| Measured by | Latency and throughput         | Throughput gained per added resource    |
| Improved by | Better queries, code, caching  | Removing contention and shared state    |

The two can conflict. An in-process cache is faster than Redis, but each
instance then holds its own copy, which costs consistency as you scale out.

### Dimensions of growth

Ask which one is growing, because each needs a different answer:

| Dimension       | First thing to break      | Typical answer                     |
|-----------------|---------------------------|------------------------------------|
| Request rate    | App CPU, DB connections   | Stateless instances, caching       |
| Data volume     | Index size, backup time   | Partitioning, archiving            |
| Write rate      | Primary database          | Batching, then sharding            |
| Tenants         | Noisy neighbours          | Quotas, isolated cells             |
| Number of teams | Release coordination      | Clear modules, then services       |

------------------------------------------------------------------------

## 2. Why Throughput Stops Growing

**Amdahl's Law** says that work which cannot run in parallel limits the
speedup. The **Universal Scalability Law (USL)** adds the cost of instances
co-ordinating with each other.

``` text
Amdahl:  C(N) = N / (1 + a(N - 1))
USL:     C(N) = N / (1 + a(N - 1) + b x N(N - 1))

N = instances
a = contention: waiting for something shared, such as a lock or hot row
b = coherency: keeping instances in agreement, such as cache invalidation
```

![Throughput as instances are added](../../images/scalability-throughput-curve.png)

With a = 0.03 and b = 0.0005:

| Instances | Amdahl | USL   |
|-----------|--------|-------|
| 10        | 7.9x   | 7.6x  |
| 20        | 12.7x  | 11.4x |
| 44        | 19.2x  | 13.6x |
| 80        | 23.7x  | 12.3x |

**Design consequences**

-   Contention gives diminishing returns. Coherency makes the system
    **slower** as you add instances. Here, instance 45 is a loss.
-   Broadcasting to every instance is a coherency cost. Prefer expiry times
    or partitioned ownership.
-   Fit the curve from load tests at several sizes, such as 1, 2, 4, 8 and
    16 instances. Treat the prediction as a guide, not a guarantee.

------------------------------------------------------------------------

## 3. Finding the Bottleneck

A **bottleneck is the resource that reaches its limit first and so caps the
whole system**.

![Database bottleneck](../../images/scalability-bottleneck.png)

| Resource | Signal                                | Typical cause in Java systems             |
|----------|---------------------------------------|-------------------------------------------|
| CPU      | High usage, run queue, throttling     | JSON, TLS, encryption, GC                 |
| Memory   | Frequent GC, container killed         | Unbounded caches, large result sets       |
| I/O      | Disk wait, slow queries               | Missing index, N+1 queries                |
| Network  | Bandwidth limit, retransmits          | Large payloads, chatty service calls      |
| Pools    | Threads waiting while CPU is low      | Slow dependency, small connection pool    |
| Locks    | Throughput flat as load rises         | Hot row, `synchronized` around I/O        |

### Little's Law sizes the pools

``` text
L = lambda x W
concurrent requests = arrival rate x time in system
```

At 5,000 requests per second and 80 ms, the system holds
5,000 x 0.080 = **400 requests** at any moment.

The same law explains sudden collapse. Tomcat uses up to 200 worker threads
by default:

| Average time | Maximum per instance (200 threads) |
|--------------|------------------------------------|
| 80 ms        | 2,500 requests per second          |
| 2 seconds    | 100 requests per second            |

A slow dependency cut capacity by 96%, and CPU stayed low the whole time.
Autoscaling on CPU would not react.

### Keep headroom

Waiting time rises sharply near full use. In a simple single-server queue
(M/M/1), time in system is service time / (1 - utilisation):

| Utilisation | Time compared with an idle system |
|-------------|-----------------------------------|
| 50%         | 2x                                |
| 80%         | 5x                                |
| 90%         | 10x                               |

Real systems have many servers and behave better than this, but the shape is
the same. This is why 60% to 70% is a sensible CPU target.

------------------------------------------------------------------------

## 4. Choosing How to Scale

![Vertical vs horizontal scaling](../../images/vertical-vs-horizontal-scaling.png)

| Aspect        | Scale up                          | Scale out                                  |
|---------------|-----------------------------------|--------------------------------------------|
| Limit         | Largest machine available         | Contention and coherency                   |
| Failure       | One machine takes everything down | Lose 1/N of capacity                       |
| Cost          | Steeper for the largest machines  | Close to linear, plus platform work        |
| Team effort   | Low                               | Needs automation, tracing, shared state    |
| Reversibility | Easy                              | Easy if stateless, hard once data is split |
| Best for      | Primary database, early stage     | Stateless services                         |

### Order of preference

Take the cheapest and most reversible step that meets the requirement:

1.  **Remove work:** fix queries, add indexes, batch calls.
2.  **Avoid repeated work:** CDN, HTTP caching, Redis.
3.  **Defer work:** move slow tasks to a queue.
4.  **Scale up** the constrained part, often the database.
5.  **Scale out** the stateless tier.
6.  **Add read replicas**, if the business accepts replication lag.
7.  **Partition by function**, giving a module its own database.
8.  **Shard**, when writes or data no longer fit on one primary.

Steps 1 to 5 can be undone in days. Step 8 can take months to undo, and it
costs you cross-shard joins, transactions and unique constraints.

### When not to scale out

-   The bottleneck is downstream. More instances add pressure to it.
-   One machine meets the target with headroom, and the business accepts the
    recovery time.
-   The work is strictly ordered and cannot be partitioned.

------------------------------------------------------------------------

## 5. Stateless Design

A **stateless instance keeps nothing between requests that another instance
would need**. The state moves to a store that is built to manage it.

![Stateful vs stateless servers](../../images/stateful-vs-stateless-servers.png)

Statelessness makes instances replaceable. That is what makes autoscaling,
rolling deployments and zone failover safe.

### Where should the session live?

| Option               | Strength                       | Cost                                         |
|----------------------|--------------------------------|----------------------------------------------|
| Sticky sessions      | No code change                 | Sessions lost with the instance, uneven load |
| Redis session        | Instant logout, small cookie   | A network call, and Redis becomes critical   |
| Signed token (JWT)   | No lookup, no shared store     | Hard to revoke before expiry, larger request |
| Short token + refresh | Limits the revocation gap     | More complex client and auth service         |

**Default choice:** Redis sessions for a browser application that needs
reliable logout. Short-lived tokens for APIs called by several services.

### Hidden state to look for

| State                     | Problem with many instances        | Fix                                       |
|---------------------------|------------------------------------|-------------------------------------------|
| `@Scheduled` job          | Runs on every instance             | ShedLock, or a job run by the platform    |
| `synchronized` or `ReentrantLock` | Protects one JVM only      | Unique constraint, row lock, version column |
| In-memory cache           | Instances disagree                 | Short expiry, or Redis                    |
| In-memory rate limiter    | Real limit is N times larger       | Limit at the gateway or in Redis          |
| Files on local disk       | Missing on other instances         | Object storage                            |
| In-memory event or queue  | Lost on restart                    | Transactional outbox and a broker         |

Prefer database constraints to distributed locks when correctness matters. A
lock with an expiry can be lost while its owner is paused by GC. Make the
operation idempotent, or use a fencing token.

------------------------------------------------------------------------

## 6. Java and Spring Boot in Production

### 6.1 Virtual threads move the limit

Virtual threads make waiting cheap. They do not add CPU, database
connections or downstream capacity.

| Concern              | Platform threads              | Virtual threads                          |
|----------------------|-------------------------------|------------------------------------------|
| Limit on concurrency | Tomcat's 200 worker threads   | None by default, so you must add one     |
| Best for             | CPU-heavy work                | Requests that mostly wait on I/O         |
| Under a slow database | Requests queue at Tomcat     | Requests pile up at the connection pool  |

The 200-thread limit was also accidental protection. When you remove it,
add an explicit limit:

``` java
private final Semaphore permits = new Semaphore(50);

Quote fetchQuote(String id) {
    if (!permits.tryAcquire()) {
        throw new ServiceBusyException(); // mapped to HTTP 503
    }
    try {
        return pricingClient.quote(id);
    } finally {
        permits.release();
    }
}
```

Before Java 24, a virtual thread that blocked inside `synchronized` pinned
its carrier thread. JEP 491 removed nearly all of these cases in Java 24.
On Java 21, check libraries for this before you enable virtual threads.

### 6.2 The connection pool equation

``` text
(max instances + deployment surge) x pool size <= usable DB connections
```

HikariCP defaults to 10 connections per instance. PostgreSQL normally
defaults to `max_connections = 100`, with a few reserved for superusers. So
the defaults can already fail at 10 instances.

Raising `max_connections` is rarely the best answer, because each connection
costs memory and too many active queries compete for the same CPU. Shorten
transactions, shrink the pools, and then consider PgBouncer. In transaction
pooling mode, check that your use of session features still works.

Never hold a connection during a remote call. A 200 ms HTTP call inside
`@Transactional` keeps the connection busy for all of that time.

### 6.3 Configuration

``` yaml
spring:
  threads:
    virtual:
      enabled: true              # default: false
  datasource:
    hikari:
      maximum-pool-size: 4       # default: 10
      connection-timeout: 2000   # ms, default: 30000
  data:
    redis:
      host: redis.internal
      timeout: 500ms
  session:
    timeout: 30m
  lifecycle:
    timeout-per-shutdown-phase: 20s   # default: 30s
```

-   Spring Boot 4 uses `spring-boot-starter-session-data-redis` for sessions.
    Spring Boot 3 uses `spring-session-data-redis` with
    `spring-boot-starter-data-redis`.
-   A 30-second wait for a connection is too long when users give up after a
    few seconds. Fail early instead.
-   Graceful shutdown is on by default. The platform's termination period
    must be longer than the shutdown timeout.

### 6.4 JVM in containers

-   The JVM uses 25% of container memory for the heap by default. In a 2 GB
    container that is about 512 MB. Set `-XX:MaxRAMPercentage` on purpose,
    and leave room for metaspace, threads and direct buffers.
-   Fewer large instances share caches and compiled code better. Many small
    instances reduce the impact of a failure. Load test two sizes.
-   A new instance is slow until the JIT compiler warms up. Delay readiness
    until it can take real traffic, or raise its share gradually.
-   CPU limits can throttle GC and JIT threads and create latency spikes.
    Watch throttling, not only average CPU.

### 6.5 Autoscaling

Kubernetes calculates:

``` text
desired = ceil(current replicas x current metric / target metric)
```

With 13 replicas at 90% CPU and a 60% target: ceil(13 x 90 / 60) = **20**.

-   Autoscaling is reactive. Metric delay, node start and JVM warm-up add up
    to minutes, so headroom must absorb the first part of a spike.
-   For known peaks such as dinner time, scale on a schedule beforehand.
-   For I/O-heavy services, scale on concurrent requests or queue length
    rather than CPU.
-   The maximum replica count must respect the connection pool equation.
-   Scale-down waits through a 300-second stabilisation window by default,
    which prevents flapping.

------------------------------------------------------------------------

## 7. Failure Modes

Scaling out creates new ways to fail. The most dangerous is a loop that
feeds itself.

![Overload loop](../../images/scalability-overload-loop.png)

If three layers each make up to three attempts, one user request can become
3 x 3 x 3 = **27 calls** to the database. The system can stay down even
after the original cause has gone.

| Failure                    | Spread                             | Detect                         | Contain and recover                           |
|----------------------------|------------------------------------|--------------------------------|-----------------------------------------------|
| One instance dies          | 1/N of requests in flight          | Health checks                  | Load balancer removes it, retry safe calls    |
| Zone lost                  | A third of capacity                | Zone error rate                | Enough capacity in the other zones            |
| Cache lost                 | Database load jumps                | Hit rate, DB queries           | Limit DB concurrency, serve stale, warm up    |
| Database slow              | Every instance                     | Pool wait time                 | Timeouts, load shedding, circuit breaker      |
| Database primary fails     | All writes                         | Replication and health alerts  | Fail over, clients reconnect with jitter      |
| Health check includes the DB | All instances removed together   | Ready instances drop to zero   | Keep shared dependencies out of liveness      |

To limit the spread further, split users into **cells**, each with its own
instances and data. One bad deployment or tenant then affects one cell. The
cost is routing, duplicated infrastructure and harder reporting.

------------------------------------------------------------------------

## 8. Operations

### What to watch

| Area      | Metric                                   | Example alert                            |
|-----------|------------------------------------------|------------------------------------------|
| Users     | P99 latency, error rate                  | SLO error budget burning too fast        |
| Pool      | `hikaricp.connections.pending`           | Above 0 for 2 minutes                    |
| JVM       | GC pause time, heap after GC             | Heap after GC keeps rising               |
| Capacity  | Requests per second per instance         | Above 80% of the load-tested limit       |
| Cache     | Hit rate                                 | Falls 10 points below normal             |
| Database  | Active connections, replication lag      | Above 80% of usable connections          |
| Cost      | Cost per 1,000 orders                    | Rises while traffic is flat              |

### Security

-   More instances mean more places that hold secrets. Use short-lived
    credentials from a secret manager.
-   Redis now holds sessions. Require authentication, TLS and a private
    network.
-   Autoscaling can turn an attack into a large bill. Apply rate limits at
    the edge and a maximum instance count.

### Moving from one instance to many

| Step                                   | Check                               | Roll back by                    |
|----------------------------------------|-------------------------------------|---------------------------------|
| 1. Load test and record a baseline     | Bottleneck is known                 | Not needed                      |
| 2. Move files, jobs and locks out      | Two instances pass tests in staging | Feature flag                    |
| 3. Move sessions to Redis              | Users stay logged in after restart  | Old version, users log in again |
| 4. Run two instances                   | No errors when one is stopped       | Return to one instance          |
| 5. Reduce pools, set replica limits    | Connections stay in budget          | Previous configuration          |
| 6. Enable autoscaling                  | Load test and zone-loss test pass   | Fixed replica count             |

Old and new versions run together during a rolling deployment. Database and
session changes must therefore work with both.

------------------------------------------------------------------------

## 9. Worked Scenario: Priya's Food Ordering Platform

### Requirements

-   2 million daily users, about 20 requests each
-   300,000 orders a day, 40% of them in a two-hour dinner peak
-   P99 below 300 ms, and it must survive the loss of one zone
-   Team of 12 developers, one Spring Boot application, one PostgreSQL
    database

### Estimates

| Item                  | Calculation                        | Result                |
|-----------------------|------------------------------------|-----------------------|
| Average load          | 2,000,000 x 20 / 86,400            | About 463 per second  |
| Peak load             | 10 x average, rounded up           | 5,000 per second      |
| Peak orders           | 300,000 x 40% / 7,200              | About 17 per second   |
| Orders with 3x burst  | 17 x 3                             | About 50 per second   |
| Instances needed      | 5,000 / 400 each, at 60% CPU       | 13                    |
| With one zone lost    | 13 across 2 zones is 7 per zone    | 21 across 3 zones     |

**Database load**, assuming 2 queries per request and 5 ms per query:

| Case                 | Queries per second | Busy connections (Little's Law) |
|----------------------|--------------------|---------------------------------|
| No cache             | 10,000             | 10,000 x 0.005 = 50             |
| Cache answers 80%    | 2,000              | 2,000 x 0.005 = 10              |

**Connections:** the default pool needs 21 x 10 = 210, which is too many. A
pool of 4 needs 84. Kubernetes' default 25% surge adds 6 instances, giving
27 x 4 = 108, which is still too many. Limiting the surge to 2 gives
23 x 4 = **92**.

### Options

| Option                                 | Benefit                         | Problem                                       |
|----------------------------------------|---------------------------------|-----------------------------------------------|
| A. One larger server                   | Least work                      | Does not survive a zone loss                  |
| B. Stateless monolith, Redis, one primary | Meets the target, easy to undo | Database is still the limit for writes        |
| C. Microservices and sharding          | Highest ceiling                 | Months of work for only 50 orders per second  |

### Decision: option B

![Worked architecture](../../images/scalability-worked-architecture.png)

The load is mostly reads, and 50 orders per second is small for one
PostgreSQL primary. Sharding would solve a problem Priya does not have.

### Consequences

-   Redis becomes critical, so it needs a replica and automatic failover.
-   If the menu cache is lost, 50 connections are busy. After a zone loss
    only 14 x 4 = 56 exist, so losing both together leaves almost no
    headroom. The platform must shed low-priority traffic then.
-   The connection budget allows 24 instances at most, including surge.
    Growing further needs PgBouncer first.
-   Menus may be up to 60 seconds old. The price is checked again when the
    order is placed.

### Revisit the decision when

-   Peak traffic passes 8,000 requests per second
-   The primary stays above 60% CPU at peak after query tuning
-   Teams regularly block each other's releases

------------------------------------------------------------------------

## 10. Common Mistakes

-   Scaling out before finding the bottleneck.
-   Setting the autoscaler maximum without checking database connections.
-   Forgetting deployment surge in the connection budget.
-   Enabling virtual threads without limiting concurrency elsewhere.
-   Retrying in every layer.
-   Sizing for normal traffic but not for a lost zone or an empty cache.
-   Choosing sharding or microservices for a load that one primary can
    handle.
-   Load testing with a small dataset or a cache that is always warm.

------------------------------------------------------------------------

## 11. Quick Revision

-   **Scalability** is about the cost of the next unit of load.
-   **Contention** flattens the curve. **Coherency** bends it down.
-   **Little's Law** (L = lambda x W) sizes threads and connections.
-   **Order:** remove, cache, defer, scale up, scale out, replicate, split,
    shard.
-   **Stateless** instances are replaceable instances.
-   **Virtual threads** move the bottleneck, they do not remove it.
-   **Pool equation:** (instances + surge) x pool size must fit the
    database.
-   **Plan capacity** for failure, not for a normal day.

------------------------------------------------------------------------

## 12. Architect Interview Questions

1.  After Meera's team enables virtual threads, CPU is low but P99 rises
    from 200 ms to 25 seconds at peak. What happened, and what would you
    change?
2.  A load test gives 1,000 requests per second on 2 instances, 1,800 on 4
    and 1,700 on 8. What does this suggest, and what do you investigate?
3.  The product owner wants to shard now, "to be ready for growth". The
    primary runs at 30% CPU. How do you respond?
4.  Redis holds both sessions and the menu cache. What are the risks, and
    how would you change the design?
5.  How do you choose the autoscaler's minimum and maximum?

<details>
<summary>Answers</summary>

1.  Requests are probably waiting for database connections. Tomcat's thread
    limit used to hold back the load, and now far more requests reach the
    pool and wait up to HikariCP's 30-second default. Confirm it with the
    pending connections metric. Limit concurrency, shorten the connection
    timeout, reject early with 503, and reduce the time each request holds a
    connection.
2.  Throughput falls between 4 and 8 instances, so something shared gets
    worse with size: a coherency cost, or an overloaded database. Compare
    database CPU, lock waits, connection counts and invalidation traffic in
    each run. First check that the load generator was not the limit.
3.  Ask for the growth forecast and work out when the primary would reach
    its limit. Explain the cost: cross-shard queries, lost constraints and a
    move that is hard to reverse. Offer cheaper steps first, agree on a
    trigger such as 60% CPU, and keep the option open by choosing a good
    partition key now.
4.  They need different treatment. A cache may evict entries, but evicting a
    session logs a user out. A burst of menu traffic can also harm logins.
    Use separate Redis deployments, with eviction for the cache, and
    replication and no eviction for sessions.
5.  The minimum must carry normal load with one zone lost, plus the growth
    that arrives while new instances start. The maximum is the smallest of
    the database connection limit, the capacity of other dependencies and
    the budget. Include deployment surge, then prove both with a load test.

</details>
