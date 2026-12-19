# System Design Cheatsheet

Short notes for system design interviews, with hand-drawn diagrams: the 45-minute plan, the numbers to know, the building blocks with their default answers, and the classic problems. Each section links to a full explanation with diagrams and follow-up questions on [systemdesigncall.com](https://systemdesigncall.com/system-design-interview).

## Contents

- [The interview in 45 minutes](#the-interview-in-45-minutes)
- [Numbers to know](#numbers-to-know)
- [Building blocks](#building-blocks)
- [Classic problems](#classic-problems)
- [Follow-ups that come up in every design](#follow-ups-that-come-up-in-every-design)
- [How to practice](#how-to-practice)
- [Free tools](#free-tools)

## The interview in 45 minutes

| Step | Minutes | You come out with |
|---|---|---|
| 1. Requirements | 5 | 3–5 functional requirements, the non-functional ones, the scale |
| 2. Estimates | 3–5 | Requests per second (average and peak), storage per year |
| 3. API | 3–5 | The main endpoints with their inputs and outputs |
| 4. Data model | 5 | Tables or documents, keys, the main queries |
| 5. High-level design | 10 | A drawing that covers every requirement |
| 6. Deep dives | 10–15 | The hardest part solved, failures, scaling |
| Wrap-up | 2 | Remaining bottlenecks, what you would do next |

In the deep dives, for each topic: state the problem precisely, give two or three options with their costs, pick one and say why it fits this system, then say what can fail.

→ [System design interview: a complete guide](https://systemdesigncall.com/system-design-interview)

## Numbers to know

**Time.** A day is 86,400 s (say 10^5), a year about 3 × 10^7 s. The shortcut that does most of the work: **1 million a day ≈ 10 a second.**

**Sizes.** KB, MB, GB, TB, PB are 10^3 to 10^15 bytes; treat 1,024 as 1,000. Network speeds are in bits: **8 Gbit/s = 1 GB/s.**

| Thing | Rough size |
|---|---|
| Integer id or timestamp | 8 bytes |
| UUID | 16 bytes binary, 36 as text |
| Short record (a link, a message, a log line) | 200–500 bytes |
| Phone photo | ~2 MB |
| One minute of 1080p video | ~40 MB |

**What one machine handles** (assumptions: say them out loud, real numbers vary 10× either way)

| Component | Rough capacity |
|---|---|
| Stateless app server, simple work | ~1,000 requests/s |
| One SQL database, indexed queries | ~5,000 queries/s |
| One Redis or Memcached node | ~100,000 operations/s |
| One WebSocket gateway | 50,000 connections (conservative) |

**Latency ladder**

| Operation | Time | If 1 ns were 1 second |
|---|---|---|
| Main memory reference | 100 ns | 1.7 minutes |
| Read 4 KB at random from an SSD | 100 µs | 1.2 days |
| Round trip within a data center | 500 µs | 5.8 days |
| Hard disk seek | 10 ms | 3.8 months |
| Round trip California ↔ Netherlands | 150 ms | 4.8 years |

**The estimate chain:** users → requests per second → peak (× 2–3) → storage → bandwidth → machines. Then say what each number changes in the design.

→ [Back-of-the-envelope estimation, explained](https://systemdesigncall.com/learn/back-of-the-envelope-estimation) · [Latency numbers, the full table](https://systemdesigncall.com/tools/latency-numbers)

## Building blocks

### Load balancer
- One address in front of a pool of servers; forwards each request to a healthy one and stops sending to servers that fail health checks.
- Lets you scale out and survive a server failure. L4 routes by connection, L7 by HTTP (path, headers).
- **Default answer:** a managed or redundant-pair load balancer in front of stateless app servers.

→ [Load balancers, explained](https://systemdesigncall.com/learn/load-balancer)

### Caching
- A small, fast in-memory store with copies of data read often, so most reads skip the database.
- Cache-aside: read the cache, on a miss read the database and save a copy.
- Freshness: a TTL plus deleting the key on every write. Watch for hot keys and stampedes.
- **Default answer:** a shared Redis next to the app servers, cache-aside, TTL + delete on write.

→ [Caching, explained](https://systemdesigncall.com/learn/caching)

### Message queue
- A durable to-do list between a producer and workers: the API answers now, the slow work happens later.
- Absorbs bursts and decouples services. Workers ack when done, retry failures, and send jobs that keep failing to a dead-letter queue.
- **Default answer:** save what matters, enqueue a job (SQS, RabbitMQ or Kafka), respond; idempotent workers do the job.

→ [Message queues, explained](https://systemdesigncall.com/learn/message-queue)

### Pub/sub
- A publisher sends each event once to a topic; every subscriber gets its own copy, and new subscribers need no change to the publisher.
- Queue = one consumer per message; topic = every subscriber gets it.
- **Default answer:** publish `order.placed` to Kafka (or SNS with one SQS queue per subscriber); each consumer reads at its own pace and ignores duplicates.

→ [Pub/sub, explained](https://systemdesigncall.com/learn/pub-sub)

### Database scaling
- In order: the right indexes → a bigger machine → read replicas (and a cache) for read load → sharding by a key only when data or writes no longer fit on one primary.
- Do the math before each step. Replicas are not backups.
- **Default answer:** start with Postgres; justify every step with a number.

→ [Database scaling: replicas and sharding](https://systemdesigncall.com/learn/database-scaling)

### CDN
- Edge servers in many cities keep copies of your files close to users: tens of milliseconds instead of hundreds, and most traffic never reaches the origin.
- Versioned file names + long TTL, so a new release is a new URL.
- **Default answer:** images, video and scripts in S3 behind a CDN; personal data goes through your API.

→ [CDN, explained](https://systemdesigncall.com/learn/cdn)

### Rate limiter
- Caps requests per client per period (e.g. 100/min per API key) and rejects the rest with `429 Too Many Requests` and `Retry-After`.
- Lives at the front door (gateway or middleware); counts in a shared store.
- **Default answer:** token bucket, counters in Redis updated atomically.

→ [Rate limiter design, explained](https://systemdesigncall.com/learn/rate-limiter)

### Consistent hashing
- Nodes and keys hashed onto one ring; a key belongs to the first node clockwise.
- Adding or removing a node moves ~1/N of the keys, versus almost all with `hash(key) mod N`.
- Virtual nodes even out the load; copies on the next nodes survive crashes.

![App servers send each key to a hash ring of four cache nodes: about 1/N of the keys move when a node is added, about 100 virtual nodes each for even load, and each key is copied to the next 2 nodes clockwise.](images/consistent-hashing-7.png)

→ [Consistent hashing, explained](https://systemdesigncall.com/learn/consistent-hashing)

### WebSockets vs long polling vs SSE
- The client always opens the connection. Short polling asks every few seconds; long polling holds the request until there is news; SSE streams one way over HTTP; WebSockets stay open both ways.
- **Default answer for chat and games:** WebSockets, pub/sub between servers, and a database to catch up from after a reconnect.

→ [WebSockets vs long polling vs SSE](https://systemdesigncall.com/learn/websockets-vs-long-polling)

### CAP theorem
- During a network partition, choose: refuse some requests to keep copies in agreement (CP), or keep answering with possibly stale data (AP).
- Partitions always happen, so it is CP or AP during a partition, not "two out of three". PACELC adds the latency vs consistency trade-off when there is no partition.
- **Default answer:** choose per feature. Balances and last-item stock: CP. Likes, feeds, carts: AP.

→ [CAP theorem, explained](https://systemdesigncall.com/learn/cap-theorem)

### Idempotency
- Doing it twice has the effect of doing it once. Setting status to "paid" is idempotent; adding $10 is not.
- A timed-out request can't tell "never arrived" from "done, reply lost", so clients must retry, and retries are only safe when the operation is idempotent.
- **Default answer:** idempotency keys on create/charge endpoints, deduplicating consumers behind at-least-once queues, retries with exponential backoff and jitter.

![The client sends POST /charges with an idempotency key; the reply is lost; the client retries with the same key and the API returns the saved reply, so the card is charged once.](images/idempotency-lost-reply.png)

→ [Idempotency and retries, explained](https://systemdesigncall.com/learn/idempotency)

## Classic problems

### Design a URL shortener
- 7-character base62 codes from a counter handed out in ranges (or a hash with collision checks); `code → long URL` in a key-value table.
- Redirect with a 302 served from a cache; about 100 redirects per link created, so the read path is the design.
- Click analytics go through a queue, off the redirect path.

![Users reach stateless app servers through a load balancer. Redirects read the cache first and the links database only on a miss; new links take an id from a counter that hands out ranges and encode it in base62; each redirect drops a click event on a queue for analytics.](images/design-url-shortener-overview.png)

→ [URL shortener system design](https://systemdesigncall.com/problems/design-url-shortener)

### Design a chat app
- Every online device holds a WebSocket to a gateway tier; a session registry maps users to gateways.
- The chat service saves each message first, assigns the next sequence number in its conversation, and publishes to the recipients' gateways over pub/sub; offline devices get a push notification.
- Messages partitioned by conversation id, sorted by sequence number: a reconnecting device asks "what came after the last one I have?".

→ [Chat app system design](https://systemdesigncall.com/problems/design-chat-app)

### Design a notification system
- A stateless API accepts a request with an event id (to drop duplicates), saves it, and puts one job per channel on per-channel queues.
- Workers check preferences, render a template and call the provider (APNs/FCM, an SMS gateway, an email service).
- Retries with backoff, a dead-letter queue, and priority lanes so a 2FA code never waits behind a campaign.

→ [Notification system design](https://systemdesigncall.com/problems/design-notification-system)

### Design a temperature monitoring system (IoT)
- A worker subscribes to the vendor's broker, stores every reading, keeps the latest value per sensor and checks it against that sensor's range.
- The first out-of-range reading opens one incident (open → acknowledged → resolved) and sends one alert.
- 100 sensors is about 3 writes a second: one Postgres is enough. The real work is the data model and the incident logic.

→ [Temperature monitoring system design](https://systemdesigncall.com/problems/design-sensor-dashboard)

## Follow-ups that come up in every design

- **What happens when this component goes down?** For every box on the board.
- **Where is the bottleneck at 10× the traffic?** Usually the database first, then cache, replicas, sharding.
- **What if a message is processed twice?** Make the consumer idempotent.
- **How fresh does this data need to be?** Decides cache TTLs, replica reads, sync vs async, and CP vs AP.
- **What is the hot key or hot partition?** The viral post, the celebrity user, today's date as a shard key.

→ [System design follow-up questions, grouped into eight kinds](https://systemdesigncall.com/blog/system-design-follow-up-questions)

## How to practice

1. Learn each building block until you can explain it in two minutes with a drawing.
2. Work through problems on paper with the six steps and the time budget, then read a worked answer.
3. Practice out loud, under time, with someone who pushes back. Most gaps only show when you have to say it.

→ [How to practice system design interviews (a 4-week plan)](https://systemdesigncall.com/blog/practice-system-design-interviews)

## Free tools

- [Capacity estimator](https://systemdesigncall.com/tools/capacity-estimator): requests per second, storage and bandwidth from a few inputs, with the math shown.
- [Latency numbers](https://systemdesigncall.com/tools/latency-numbers): the full table at human scale, with a tool to compare any two.
- [System design glossary](https://systemdesigncall.com/glossary): short definitions, each linked to a full article.

## About

Maintained by the team behind [System Design Interviewer](https://systemdesigncall.com), a voice and whiteboard mock interviewer for system design. Corrections and suggestions are welcome: open an issue or a pull request.

© 2026 System Design Interviewer (systemdesigncall.com). Text and images licensed under [CC BY 4.0](LICENSE): share and adapt freely, with credit and a link back.
