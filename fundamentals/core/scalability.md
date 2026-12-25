# Scalability

------------------------------------------------------------------------

## 1. Definition

**Scalability is the ability of a system to handle more load when more
resources are added.**

-   A scalability goal must be measurable.
-   Example: 5,000 requests per second with P99 below 300 ms, even if one
    zone fails.
-   **P99** is the time within which 99% of requests finish. If P99 is
    300 ms, only 1 in 100 requests is slower.

### Scalability vs performance

| Performance             | Scalability                        |
|-------------------------|------------------------------------|
| How fast is it now?     | What happens when load grows?      |
| Fix: queries, code      | Fix: remove shared bottlenecks     |

### Types of growth

Each type of growth has a different limit and a different solution.

| What grows  | What breaks first         | Usual fix                   |
|-------------|---------------------------|-----------------------------|
| Requests    | App CPU, DB connections   | More servers, cache         |
| Stored data | Big indexes, slow backups | Partition, archive old data |
| Writes      | Main database             | Batch writes, then shard    |
| Teams       | Releases block each other | Clear modules, then services |

------------------------------------------------------------------------

## 2. Limits of Scaling

Two factors reduce the benefit of each added server:

-   **Contention:** servers wait for the same resource, such as a lock or a
    database row. Example: ten cooks sharing one stove.
-   **Coherency:** servers spend time keeping each other up to date.
    Example: ten cooks who often stop to discuss the order.

![Throughput as servers are added](../../images/scalability-throughput-curve.png)

-   **Linear scaling:** twice the servers do twice the work. This is rare in
    practice.
-   **Amdahl's Law:** includes contention only. The curve becomes flat.
-   **Universal Scalability Law (USL):** includes contention and coherency.
    The curve falls after a certain point.

``` text
Amdahl:  C = N / (1 + a(N - 1))
USL:     C = N / (1 + a(N - 1) + b x N(N - 1))

N = servers, a = contention, b = coherency
```

With a = 0.03 and b = 0.0005:

| Servers | Amdahl | USL   |
|---------|--------|-------|
| 10      | 7.9x   | 7.6x  |
| 20      | 12.7x  | 11.4x |
| 44      | 19.2x  | 13.6x |
| 80      | 23.7x  | 12.3x |

-   In this example, throughput falls when more than 44 servers are used.
-   The limit is found by load testing with 1, 2, 4, 8 and 16 servers.

------------------------------------------------------------------------

## 3. Bottlenecks

**A bottleneck is the resource that reaches its limit first.** It limits the
throughput of the whole system.

![Database bottleneck](../../images/scalability-bottleneck.png)

| Resource | Sign                       | Common cause in Java             |
|----------|----------------------------|----------------------------------|
| CPU      | High CPU                   | JSON, encryption, GC             |
| Memory   | GC runs often, container killed | Cache with no size limit    |
| Disk     | Slow queries               | Missing index, N+1 queries       |
| Network  | Slow transfers             | Big responses, too many calls    |
| Pools    | Threads waiting, CPU low   | Slow database or API             |
| Locks    | More load, same throughput | Many updates to one row          |

### Little's Law

Little's Law gives the number of requests inside a system at one time.

``` text
requests in progress = requests per second x time per request
```

-   5,000 x 0.080 s = **400 requests in progress**.
-   Tomcat uses up to 200 threads by default. The time per request decides
    how many requests these threads can handle:
    -   80 ms: up to 2,500 requests per second
    -   2 s: only 100 requests per second
-   A slow database can therefore stop an application while its CPU usage
    stays low. Autoscaling based on CPU does not detect this.

### Utilisation and response time

Response time rises quickly as a server becomes busy.

| How busy | Response time compared with idle |
|----------|----------------------------------|
| 50%      | 2x                               |
| 80%      | 5x                               |
| 90%      | 10x                              |

-   These values come from a simple queue model (M/M/1). Real systems perform
    better, but follow the same pattern.
-   A common CPU target is 60% to 70%.

------------------------------------------------------------------------

## 4. Vertical and Horizontal Scaling

-   **Vertical scaling (scale up):** using a bigger server.
-   **Horizontal scaling (scale out):** using more servers.

![Vertical vs horizontal scaling](../../images/vertical-vs-horizontal-scaling.png)

|              | Scale up (bigger server) | Scale out (more servers)        |
|--------------|--------------------------|---------------------------------|
| Limit        | Biggest server available | Shared parts, like the database |
| If one fails | Everything stops         | Others continue                 |
| Effort       | Low                      | Shared state, automation        |
| Best for     | Database, small systems  | Stateless app servers           |

### Order of scaling steps

The cheapest steps that are easiest to undo come first:

1.  Do less work: fix queries, add indexes
2.  Reuse work: CDN, Redis cache
3.  Do it later: queue
4.  Scale up the full part, often the database
5.  Scale out the app servers
6.  Read replicas (data can be slightly old)
7.  Separate database per module
8.  Sharding: last option

**Sharding** splits the data of one database across many databases. It is very
hard to undo. Simple joins, transactions and unique checks no longer work
across shards.

### When horizontal scaling does not help

-   The database is the bottleneck. More servers increase its load.
-   One server is enough, and a short outage is acceptable.
-   The work must run strictly in order, one item at a time.

------------------------------------------------------------------------

## 5. Stateless Design

**A stateless server does not store data that another server needs for the
next request.** The data is kept in a shared store.

![Stateful vs stateless servers](../../images/stateful-vs-stateless-servers.png)

Any server can then be added, removed or restarted safely.

### Session storage

| Option          | Good                     | Bad                              |
|-----------------|--------------------------|----------------------------------|
| Sticky sessions | No code change           | Server dies, users logged out    |
| Redis           | Logout works at once     | App depends on Redis             |
| JWT             | No shared storage        | Hard to cancel before it expires |

-   Redis suits websites that need instant logout.
-   Short-lived tokens suit APIs used by many services.

### Problems with more than one server

| Code                  | Problem                      | Fix                            |
|-----------------------|------------------------------|--------------------------------|
| `@Scheduled`          | Runs on every server         | ShedLock                       |
| `synchronized`        | Works in one JVM only        | Unique constraint, DB row lock |
| Cache in memory       | Servers show different data  | Short expiry, or Redis         |
| Rate limit in memory  | Real limit is N times higher | Gateway or Redis               |
| Files on local disk   | Other servers cannot see them | S3                            |
| Queue in memory       | Lost on restart              | Kafka, RabbitMQ                |

-   For important data, a database constraint is safer than a shared lock,
    because a lock can expire while its server is paused.
-   An **idempotent** operation gives the same result when it runs twice.
    Repeated work should be idempotent.

------------------------------------------------------------------------

## 6. Java and Spring Boot

### Virtual threads

**Virtual threads are lightweight Java threads that make waiting cheap.**

-   They suit database and API calls, not heavy CPU work.
-   They do not add CPU or database connections.
-   Tomcat's limit of 200 threads also protects the database. Virtual threads
    remove this limit, so a separate limit is needed:

``` java
private final Semaphore permits = new Semaphore(50);

Quote fetchQuote(String id) {
    if (!permits.tryAcquire()) {
        throw new ServiceBusyException(); // return HTTP 503
    }
    try {
        return pricingClient.quote(id);
    } finally {
        permits.release();
    }
}
```

-   Before Java 24, waiting inside `synchronized` could block the real thread
    too. Java 24 fixed almost all of this.

### Database connections

``` text
(servers + extra servers during deployment) x pool size < DB limit
```

-   HikariCP default: 10 per server. PostgreSQL default: usually 100 total,
    a few kept for admins.
-   With these defaults, 10 servers can use all the connections.
-   Solutions, in order: short transactions, smaller pools, then PgBouncer.
    PgBouncer lets many application connections share a few database
    connections.
-   An API call inside `@Transactional` holds a connection without using it,
    and should be avoided.

### Settings

The defaults shown are for Spring Boot 4.2.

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

-   Redis sessions in Boot 4: `spring-boot-starter-session-data-redis`.
-   In Boot 3: `spring-session-data-redis` + `spring-boot-starter-data-redis`.
-   A 30-second wait for a connection is too long for users. A short timeout,
    such as 2 seconds, fails early.
-   Kubernetes stop time must be longer than the shutdown timeout.

### Java in containers

-   Heap is only 25% of container memory by default. 2 GB container = about
    512 MB heap.
-   Change it with `-XX:MaxRAMPercentage`, but leave memory for threads and
    other uses.
-   A new server is slow at first, because the JIT compiler is still
    optimising the code. It should receive traffic only when it is ready.
-   Strict CPU limits can pause the application. This is called CPU
    throttling.

### Autoscaling

**Autoscaling changes the number of servers automatically as load changes.**
Kubernetes uses this formula:

``` text
new count = round up (current count x current value / target value)
```

-   13 servers at 90%, target 60%: 13 x 90 / 60 = 19.5, so **20**.
-   New servers can take minutes to start, so spare capacity is still needed.
-   For a known peak, such as dinner time, servers are added in advance.
-   Applications that mostly wait should scale on requests in progress, not
    CPU.
-   The maximum number of servers must fit the database connection limit.

------------------------------------------------------------------------

## 7. Failure Cases

Overload can grow by itself, because failed requests are retried and add more
load.

![Overload loop](../../images/scalability-overload-loop.png)

-   **Retry growth:** three layers with three tries each can turn one request
    into 3 x 3 x 3 = **27 database calls**. Retries belong in one layer only.
-   **Load shedding:** rejecting some requests early so that the rest succeed.
-   **Circuit breaker:** a control that stops calls to a failing service for
    a short time.

| Problem           | Result                | Detection               | Solution                        |
|-------------------|-----------------------|-------------------------|---------------------------------|
| One server dies   | A few requests fail   | Health check            | Load balancer removes it        |
| One zone fails    | A third of servers lost | Errors from that zone | Enough servers in other zones   |
| Cache lost        | DB much busier        | Hit rate drops          | Limit DB calls, refill slowly   |
| DB slow           | All servers slow      | Waiting for connections | Short timeouts, load shedding   |
| Main DB fails     | No writes             | DB alerts               | Switch to standby               |
| Liveness checks DB | All servers restart together | Ready count drops to 0 | Keep DB out of liveness |

-   **Cells:** groups of users with their own servers and data. A failure in
    one cell does not affect the others. Cells cost more, so they suit very
    large systems.

------------------------------------------------------------------------

## 8. Operations

### Monitoring

| Area     | Measure                        | Alert example               |
|----------|--------------------------------|-----------------------------|
| Users    | P99, error rate                | Worse than the goal         |
| Pool     | `hikaricp.connections.pending` | Above 0 for 2 minutes       |
| Memory   | Heap after GC                  | Keeps growing               |
| Cache    | Hit rate                       | 10 points below normal      |
| Database | Connections in use             | Above 80% of the limit      |
| Cost     | Cost per 1,000 orders          | Rises but traffic does not  |

### Security

-   Passwords belong in a secret manager, not on each server.
-   Redis holds login sessions, so it needs a password, encryption and a
    private network.
-   An attack can make autoscaling add many servers and raise the cost. A rate
    limit and a maximum number of servers prevent this.

### Moving from one server to many

| Step                       | Check                          | Undo                     |
|----------------------------|--------------------------------|--------------------------|
| 1. Load test               | Bottleneck is known            | -                        |
| 2. Move files, jobs, locks | Two servers work in testing    | Feature flag             |
| 3. Sessions to Redis       | Still logged in after restart  | Old version, login again |
| 4. Run two servers         | Stop one, no errors            | Back to one              |
| 5. Set pools and limits    | Connections below the limit    | Old settings             |
| 6. Autoscaling on          | Load test passes               | Fixed count              |

Old and new versions run together during a deployment, so database changes
must work with both.

------------------------------------------------------------------------

## 9. Example: Priya's Food Ordering App

**Needs**

-   2 million users a day, 20 requests each
-   300,000 orders a day, 40% in a two-hour dinner period
-   P99 below 300 ms, must survive one of three zones failing
-   Today: 12 developers, one Spring Boot app, one PostgreSQL

**Load**

-   Average: 2,000,000 x 20 / 86,400 = 463 per second
-   Peak: about 10x, so 5,000 per second
-   Dinner orders: 300,000 x 40% / 7,200 = 17 per second
-   Sudden rush: 17 x 3 = about 50 orders per second

**Servers**

-   One server handles 400 per second at 60% CPU (example load test)
-   5,000 / 400 = 12.5, so 13 servers
-   If one zone fails, the other two need 13, so 7 per zone
-   7 x 3 zones = **21 servers**

**Database** (2 queries per request, 5 ms each)

-   No cache: 10,000 queries x 0.005 = 50 connections in use
-   Cache handles 80%: 2,000 x 0.005 = 10 in use

**Connections** (limit 100)

| Setup                                | Total        | Fits |
|--------------------------------------|--------------|------|
| 21 servers, pool 10                  | 210          | No  |
| 21 servers, pool 4                   | 84           | Yes |
| + 6 during deployment (25% default)  | 27 x 4 = 108 | No  |
| + only 2 during deployment           | 23 x 4 = 92  | Yes |

**Options**

| Option                        | Good                | Bad                             |
|-------------------------------|---------------------|---------------------------------|
| A. One bigger server          | Little work         | Zone fails, everything stops    |
| B. Many copies + Redis        | Meets goal, easy to undo | One DB for all writes      |
| C. Microservices + sharding   | Grows the most      | Months of work for 50 orders/s  |

**Decision: B**

![Worked architecture](../../images/scalability-worked-architecture.png)

**Reason:** most requests read menus, which a cache handles well. A load of 50
orders per second is small for PostgreSQL, so sharding is not needed.

**Trade-offs**

-   Redis is critical now, needs a replica.
-   Zone **and** cache fail together: 14 x 4 = 56 connections, 50 in use.
    Very tight, so reject less important requests.
-   Max 24 servers including deployment extras. After that, PgBouncer.
-   Menu can be 60 seconds old, so check the price again when ordering.

**Review the decision when**

-   peak goes above 8,000 per second
-   DB stays above 60% CPU after fixing slow queries
-   teams keep waiting for each other to release

------------------------------------------------------------------------

## 10. Mistakes to Avoid

-   Adding servers before finding the bottleneck
-   Forgetting the DB connection limit
-   Forgetting extra servers during deployment
-   Virtual threads without a limit
-   Retries in every layer
-   Planning for a normal day only, not a failed zone or empty cache
-   Sharding or microservices too early
-   Load testing with very little data

------------------------------------------------------------------------

## 11. Quick Revision

-   **Scalability:** more load handled by adding resources.
-   **Bottleneck:** the resource that reaches its limit first.
-   **Contention** makes the curve flat. **Coherency** makes it fall.
-   **Little's Law:** requests in progress = rate x time.
-   **Order of steps:** reduce work, cache, queue, scale up, scale out,
    replicas, separate databases, sharding.
-   **Stateless:** any server can handle any request.
-   **Virtual threads:** cheap waiting, but no extra connections.
-   **Connections:** (servers + extra servers) x pool size < database limit.
-   **Capacity** is planned for failure, not for a normal day.

------------------------------------------------------------------------

## 12. Interview Questions

1.  After virtual threads are enabled, CPU stays low but P99 rises from 200 ms
    to 25 seconds at peak. What is the likely cause?
2.  A load test gives 1,000 requests per second on 2 servers, 1,800 on 4 and
    1,700 on 8. What does this show?
3.  A product owner asks for sharding while the database is at 30% CPU. What
    is a suitable response?
4.  What are the risks of one Redis server for both sessions and the menu
    cache?
5.  How are the minimum and maximum number of servers chosen for
    autoscaling?

<details>
<summary>Answers</summary>

1.  Requests are probably waiting for database connections. The limit of 200
    threads no longer applies, and each request can wait up to 30 seconds. The
    pending connections metric confirms this. The solution is a concurrency
    limit, a shorter timeout and an early 503 response.
2.  Throughput falls from 4 to 8 servers, so a shared resource is getting
    worse. The load test tool is checked first, then database CPU, locks and
    connections.
3.  The expected growth shows when the database will be full. Sharding is hard
    to undo, so cheaper steps come first. A trigger, such as 60% CPU, decides
    when to review it.
4.  A full Redis server can delete old items. This is safe for a cache, but
    deleting a session logs a user out. Heavy menu traffic can also slow down
    logins. Two separate Redis servers solve both problems.
5.  The minimum covers normal traffic with one zone down, plus spare capacity
    while new servers start. The maximum is the lowest of the database
    connection limit, the limits of other services and the budget. Extra
    servers during a deployment are included.

</details>
