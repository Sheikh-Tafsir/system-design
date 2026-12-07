<a id="top"></a>
# 2. Databases, SQL, NoSQL & Query Optimization (Part 1 of 4)

[⬅ Prev: Page 5](01-system-design-distributed-architecture-p5.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 7 ➡](02-databases-sql-nosql-query-optimization-p2.md)

- **Page:** 6 of 33 | **Questions:** `Q481–Q580` (100 Q&As)
- **Topic Parts:** **Part 1 (`Q481–580`)** · [Part 2 (`Q581–680`)](02-databases-sql-nosql-query-optimization-p2.md) · [Part 3 (`Q681–780`)](02-databases-sql-nosql-query-optimization-p3.md) · [Part 4 (`Q781–879`)](02-databases-sql-nosql-query-optimization-p4.md)

<details>
<summary><strong>📑 Questions on This Page (Q481–Q580)</strong> — click to expand jump links</summary>

481. [Question 481: Server restart hone ke baad kya transaction lost ho jayegi?](#q-481)
482. [Question 482: Database Hygiene: Avoiding Direct Production Schema Changes](#q-482)
483. [Question 483: How do you choose between Supabase, Neon, Firebase, and Convex?](#q-483)
484. [Question 484: How Do the Three Multi-Tenant Database Isolation Models Compare?](#q-484)
485. [Question 485: How do Neon, PlanetScale, and Cloudflare D1 compare for workloads?](#q-485)
486. [Question 486: How do you connect tables in a database?](#q-486)
487. [Question 487: Convex vs. PostgreSQL: What Are the Key Architectural Tradeoffs?](#q-487)
488. [Question 488: Can your database lose data even after sending a SUCCESS response?](#q-488)
489. [Question 489: Your API is not responding. All 50 database connections are occupied. Now what? — What could be wrong?](#q-489)
490. [Question 490: Interview Questions — Is the money lost?](#q-490)
491. [Question 491: Why can a database deadlock happen even when two transactions update different rows?](#q-491)
492. [Question 492: Production Database Disaster Recovery Beyond Nightly Backups](#q-492)
493. [Question 493: What if one database server is not enough?](#q-493)
494. [Question 494: why does one divide data and the other duplicate it?](#q-494)
495. [Question 495: Sharding vs Partitioning — what’s the difference?](#q-495)
496. [Question 496: Ek transaction ke changes doosri transaction ko kab dikhne chahiye?](#q-496)
497. [Question 497: BEGINNER EXPLANATION — but not added to friend?](#q-497)
498. [Question 498: Real talk — it’s rarely the database itself. 90% of the time, the actual culprit is what’s talking to it: —...](#q-498)
499. [Question 499: How Do You Diagnose Slow PostgreSQL Workloads After Adding Indexes?](#q-499)
500. [Question 500: BEGINNER EXPLANATION — Which one defines identity?](#q-500)
501. [Question 501: What is the difference between WHERE and HAVING?](#q-501)
502. [Question 502: Eliminating Database Full Table Scans with Indexes, Field Selection, and Slow Query Logging](#q-502)
503. [Question 503: One capital letter created two users 😳 — Where did my data go?](#q-503)
504. [Question 504: Three Essential Production Database Backup Decisions](#q-504)
505. [Question 505: What is the execution order of an SQL query?](#q-505)
506. [Question 506: How do you fix database connection timeouts using connection pooling?](#q-506)
507. [Question 507: Handling Database Replication Lag and Multi-Region Concurrent Write Conflicts](#q-507)
508. [Question 508: What happens when your primary database goes down?](#q-508)
509. [Question 509: Would you immediately restart the server or promote a Secondary?](#q-509)
510. [Question 510: Bank aisi situation ko kaise handle karta hai?](#q-510)
511. [Question 511: Imagine you transfer ₹2,000 to a friend. — par data sahi hai?](#q-511)
512. [Question 512: how do companies handle millions of users?](#q-512)
513. [Question 513: Let's suppose that we have two tables over here, one for user and one for the posts created by users, right?](#q-513)
514. [Question 514: how do you actually put data into it?](#q-514)
515. [Question 515: What would you investigate first, and how would you fix it?](#q-515)
516. [Question 516: How to start with PostgreSQL like a pro?](#q-516)
517. [Question 517: Multi-Tenant Postgres Architecture Without Cross-Tenant Leaks](#q-517)
518. [Question 518: Database updated successfully... but user still saw OLD data 😳 — Sounds impossible?](#q-518)
519. [Question 519: Neon vs. PlanetScale: How Do You Choose a Serverless Database?](#q-519)
520. [Question 520: REAL LIFE EXAMPLE — So what does the staff do?](#q-520)
521. [Question 521: If scaling is not allowed, problem is NOT capacity... — Lock contention?](#q-521)
522. [Question 522: In what order should you diagnose and scale a slow database?](#q-522)
523. [Question 523: — How would you return the data to the client efficiently?](#q-523)
524. [Question 524: Your POST /orders returns 200 OK, but the order isn't in the database. How?](#q-524)
525. [Question 525: Preventing Data Leaks with PostgreSQL Row-Level Security RLS](#q-525)
526. [Question 526: Preventing Data Loss and Corruption in Large-Scale Migrations](#q-526)
527. [Question 527: Prisma vs. Drizzle: How Do You Choose the Right ORM?](#q-527)
528. [Question 528: Essential Data Backup and Restore Controls for Production Apps](#q-528)
529. [Question 529: Now how do you actually get it back?](#q-529)
530. [Question 530: Layer 3: Relational Database Design vs. AI-Generated Wide Tables](#q-530)
531. [Question 531: How do you scale Postgres when a single instance hits its ceiling?](#q-531)
532. [Question 532: Serverless Postgres and Git-Style Database Branching with Neon](#q-532)
533. [Question 533: As an Engineering Leader, how would you approach the problem?](#q-533)
534. [Question 534: What does this return?](#q-534)
535. [Question 535: One tiny SQL mistake can make your API 100× slower. — But the real culprit?](#q-535)
536. [Question 536: Always ask: “Will this query still work at 10M rows?](#q-536)
537. [Question 537: Ye backend developers ka sabse common myth hai! — Can MongoDB Replace MySQL?](#q-537)
538. [Question 538: Supabase vs. Firebase: How Do You Choose Between Them?](#q-538)
539. [Question 539: REAL LIFE EXAMPLE — ⚔️ CAN YOU ANSWER THIS?](#q-539)
540. [Question 540: Database Indexing In Simple — What is a database index?](#q-540)
541. [Question 541: Question asked during interviews what is n+1 query problem?](#q-541)
542. [Question 542: One of the most important questions asked during interviews is what is ODM and ORM?](#q-542)
543. [Question 543: What Should You Check Before Adding a Database Read Replica?](#q-543)
544. [Question 544: When Should You Migrate Your Database vs. Optimize in Place?](#q-544)
545. [Question 545: Why do companies archive old data instead of keeping everything in one table?](#q-545)
546. [Question 546: even when no code changes were made?](#q-546)
547. [Question 547: Why do databases sometimes ignore an index?](#q-547)
548. [Question 548: Why do databases use B-Trees instead of Binary Trees for indexes?](#q-548)
549. [Question 549: Why do databases use Write-Ahead Logging WAL before writing data?](#q-549)
550. [Question 550: to OFFSET Pagination aaj bhi exist kyun karti hai?](#q-550)
551. [Question 551: Have you ever wondered why a table can have only ONE Clustered Index but multiple Non-Clustered Indexes?](#q-551)
552. [Question 552: Why is COUNT column slower than COUNT ?](#q-552)
553. [Question 553: why do real-world systems duplicate data?](#q-553)
554. [Question 554: So why does performance drop after adding too many indexes?](#q-554)
555. [Question 555: Why do companies use Read Replicas instead of one powerful database?](#q-555)
556. [Question 556: Zero-Downtime Database Schema Migration Practices](#q-556)
557. [Question 557: I just built a multiplayer fishing game where the entire back end is Postgres and I mean the entire back......](#q-557)
558. [Question 558: If your workload is mostly right and your queries are predictable — How does it work and what are the key t...](#q-558)
559. [Question 559: I challenge Rust developers to build an API that could support as many users as possible on a $12 server — ...](#q-559)
560. [Question 560: Most people learning data analysis jump straight to tutorials and never build anything real — How does it w...](#q-560)
561. [Question 561: So if SQLite is that much faster, how come most people still use Postgres in production?](#q-561)
562. [Question 562: Is BUN actually faster than Node?](#q-562)
563. [Question 563: What is System Design Cheat Sheet, and how does it work?](#q-563)
564. [Question 564: Master SQL. Crack Any Interview. — What is it for?](#q-564)
565. [Question 565: How do databases get information so quickly?](#q-565)
566. [Question 566: Okay, and how would you store all that information?](#q-566)
567. [Question 567: For example, how long is the database query taking?](#q-567)
568. [Question 568: Okay, and what happens when we add another node?](#q-568)
569. [Question 569: Are you sure storing the files themselves in a relational database like Postgres is the best approach?](#q-569)
570. [Question 570: Okay, and how do they get to that long URL using the short URL?](#q-570)
571. [Question 571: How does your database recover from failures?](#q-571)
572. [Question 572: What would you do to mitigate this problem?](#q-572)
573. [Question 573: Want to master Microsoft Office and essential productivity tools without spending money on expensive courses?](#q-573)
574. [Question 574: How will you deal with your database?](#q-574)
575. [Question 575: Okay, but what if I want the users to get all the data at once?](#q-575)
576. [Question 576: System design patterns you need to know — How does it work and what are the key takeaways?](#q-576)
577. [Question 577: You want to run this every time somebody uploads a post?](#q-577)
578. [Question 578: How do I improve AI systems over time?](#q-578)
579. [Question 579: Okay, but what if there's a retry from the client due to a network issue or them refreshing the page manually?](#q-579)
580. [Question 580: So, what should you do when your RSUs actually vests?](#q-580)

</details>

---

<a id="q-481" name="q-481"></a>
### Question 481: Server restart hone ke baad kya transaction lost ho jayegi?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/27460956376909285/)* · [⬆ Top](#top)

Server crash ho gaya... data gaya? 😱

Suppose a transaction COMMIT ho chuki hai aur exactly uske baad server crash ho jata hai.

Server restart hone ke baad kya transaction lost ho jayegi?

No. That’s where ACID Durability comes in. 🔥

Once a transaction is committed, its changes should survive a system crash.

Database transaction logs, such as Write-Ahead Logging (WAL), help the database recover committed changes after a crash.

🧠 Remember this:

COMMIT → CRASH → RECOVERY → DATA SURVIVES

That’s D — Durability in ACID.

ACID, Durability, Database Transactions, Transaction Recovery, WAL, Write Ahead Logging, Database Crash Recovery, Database Internals, Backend Engineering, Backend Development, System Design, Software Engineering Interviews, Database Interview

---

<a id="q-482" name="q-482"></a>
### Question 482: Database Hygiene: Avoiding Direct Production Schema Changes

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/893588227051969/)* · [⬆ Top](#top)

**The Problem / Risk:**
- Making schema changes directly in production—such as adding columns, changing field types, or running ad-hoc delete queries—without migration files or version history leaves no record of what changed.
- Without reproducible migrations, you cannot safely roll back failed changes or recreate the database schema from scratch to spin up a new environment.
- Assuming a hosting provider handles backups automatically without ever testing a restore leaves teams exposed to unrecoverable data loss.

**Solution / Hardening Steps:**
1. **Use version-controlled migration files:** Track every schema change in migration files stored in version control so environments can be reproduced and rolled back reliably.
2. **Automate backups and test restores:** Configure fully repeatable automated backups and regularly verify restore procedures rather than assuming backups work.
3. **Isolate database environments:** Maintain separate databases for `dev`, `staging`, and `prod` to prevent accidental deletion or corruption of production data.

**Key Takeaway:**
- You can rebuild application code from source, but you cannot rebuild lost production data—foundational database hygiene is essential before shipping to production.

---

<a id="q-483" name="q-483"></a>
### Question 483: How do you choose between Supabase, Neon, Firebase, and Convex?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1431004332160286/)* · [⬆ Top](#top)

There is no single best database, so evaluate your choice using three criteria:

1. **Match the Database to Your Data Shape:**
   - **Relational data** (e.g., users have orders, orders have items, items belong to categories): Choose **Postgres** via **Supabase** or **Neon**.
   - **Document-shaped data** (self-contained JSON records, especially for mobile apps): **Firebase** or **Convex** can be a better fit.
2. **Evaluate the Surrounding Ecosystem:** Choose the platform that minimizes custom boilerplate:
   - **Supabase:** Built-in auth, storage, and realtime out of the box.
   - **Neon:** Serverless Postgres with database branching.
   - **Firebase:** Google infrastructure and tight mobile integration.
3. **Plan Your Exit Strategy Before Building:** **Supabase** and **Neon** run standard Postgres, making migration straightforward anytime. **Firebase** and **Convex** use proprietary data models, meaning migrating off them later requires rewriting your entire data layer.

**Key Takeaway:** Pick the database that matches your data shape, saves the most custom glue code through its ecosystem, and fits your budget and lock-in tolerance.

---

<a id="q-484" name="q-484"></a>
### Question 484: How Do the Three Multi-Tenant Database Isolation Models Compare?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2865082017176672/)* · [⬆ Top](#top)

Multi-tenant databases typically use one of three isolation models, each trading operational overhead against resource and compliance boundaries:

1. **Shared Schema with Row-Level Security (RLS):** Every tenant's data lives in the same tables while the database enforces who sees what. Because resources are shared, if one tenant generates 80% of traffic, every other tenant feels the performance impact.
2. **Schema per Tenant:** Each tenant gets its own schema inside the database. Performance isolation improves dramatically since tenant traffic stays separated, though schema migrations multiply with tenant count (100 tenants requires running 100 migrations).
3. **Database per Tenant:** Provides complete isolation with separate connection streams, backup plans, and scaling plans. Regulated industries—such as healthcare, finance, and government handling PII—typically require this model to satisfy strict compliance boundaries.

**Key Takeaway:** Multi-tenant isolation is a business decision, not purely a technical one—match your isolation model to the contracts and compliance demands of your customers.

---

<a id="q-485" name="q-485"></a>
### Question 485: How do Neon, PlanetScale, and Cloudflare D1 compare for workloads?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1549611946667738/)* · [⬆ Top](#top)

When moving beyond a standard database free tier like Supabase, each serverless platform optimizes for a different architecture and workload trade-off:

- **Neon (Serverless Postgres):**
  - *Strengths:* Scales to zero when idle and supports instant database branching so you can copy production in seconds to test migrations safely.
  - *Trade-off:* Cold-start latency on the first request after idle, which is noticeable for latency-sensitive apps.
- **PlanetScale (Serverless MySQL):**
  - *Strengths:* HTTP-based connections eliminate connection pool ceilings, and deploy requests let you branch schemas and merge with zero downtime and no table locks during migrations.
  - *Trade-off:* Uses MySQL with no database-level enforced foreign keys, requiring a different query pattern and mental model.
- **Cloudflare D1 (SQLite at the edge):**
  - *Strengths:* Runs in the same data centers as Cloudflare Workers for sub-millisecond reads with zero network hops, tightly integrated with Workers (compute), R2 (storage), KV (key-value), and Durable Objects (state).
  - *Trade-off:* Write concurrency—built for globally distributed, read-heavy workloads rather than heavy concurrent writes.

**Key Takeaway:**
Match the database to your workload—choose Neon for Postgres branching, PlanetScale for lock-free MySQL migrations without pool limits, or Cloudflare D1 for globally distributed, read-heavy edge apps.

---

<a id="q-486" name="q-486"></a>
### Question 486: How do you connect tables in a database?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1555869366227371/)* · [⬆ Top](#top)

This is where **Primary Keys, Foreign Keys, and database relationships** come in.

In PostgreSQL, a **foreign key** lets you connect one table to another.

For example:

→ **Users → Posts:** One-to-Many relationship
One user can create many posts, while each post belongs to one user.

→ **Posts → Comments:** One-to-Many relationship
One post can have many comments, while each comment belongs to one post.

→ **Users → Comments:** One-to-Many relationship
One user can write many comments.

And from the other side, these are **Many-to-One relationships** — many posts belong to one user, many comments belong to one post, etc.

Understanding **Primary Keys, Foreign Keys, One-to-Many, and Many-to-One relationships** is fundamental to designing relational databases.

---

<a id="q-487" name="q-487"></a>
### Question 487: Convex vs. PostgreSQL: What Are the Key Architectural Tradeoffs?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1422614439630749/)* · [⬆ Top](#top)

Choosing between Convex and PostgreSQL comes down to trading out-of-the-box reactivity for relational maturity and portability:

1. **Real-time reactivity:** **Convex** is reactive by default—when data changes, the UI updates automatically without managing WebSockets, polling, SQL, or migrations, giving it a major advantage for dashboards, collaborative tools, and real-time apps. **PostgreSQL** can support real-time updates, but you must build that layer yourself.
2. **Relational modeling & maturity:** **PostgreSQL** brings 40 years of production stability, wide engineer familiarity, universal platform support, and compatibility with virtually every ORM—making it dependable for complex relational schemas (e.g., 15+ tables with relationships).
3. **Portability vs. lock-in:** **Convex** couples your data and query language to its platform, so migrating away means rebuilding. **PostgreSQL** is portable across Neon, Supabase, Railway, or self-hosted servers using the same SQL.

**Key Takeaway:**
Pick Convex when built-in real-time reactivity outweighs platform lock-in; pick PostgreSQL when complex relational models and infrastructure portability are top priorities.

---

<a id="q-488" name="q-488"></a>
### Question 488: Can your database lose data even after sending a SUCCESS response?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1028785630276267/)* · [⬆ Top](#top)

🚨 DAY 3 – DATABASE REPLICATION INTERVIEW SERIES

Can your database lose data even after sending a SUCCESS response? 😳

Imagine this:
🔹 Primary Database has 100 transactions.
🔹 Secondary has replicated only 80.
🔹 Suddenly, the Primary permanently crashes.

Now the Secondary becomes the NEW PRIMARY.

What happens to those remaining 20 transactions? Are they recoverable?

This is where database replication durability becomes critical.

💡 How do we reduce this risk?

✅ MongoDB – Majority Write Concern
✅ PostgreSQL – Synchronous Replication

Remember:

ACKNOWLEDGED ≠ DURABLE

Understanding replication is not just about copying data between servers. It’s about ensuring data survives failures.

👇 **INTERVIEW QUESTION:**
How would you prevent data loss during database failover?

Follow **Sushil Kumar** for more real-world Backend Engineering and System Design interview questions.

---

<a id="q-489" name="q-489"></a>
### Question 489: Your API is not responding. All 50 database connections are occupied. Now what? — What could be wrong?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1743741300048286/)* · [⬆ Top](#top)

🤯 Your API is not responding. All 50 database connections are occupied. Now what?

The problem is called Database Connection Pool Exhaustion 🔥

Imagine your Spring Boot application has a connection pool of 50 connections. All 50 are busy, so new requests must wait for a connection. If none becomes available before the timeout, your API requests may fail.

👇 What could be wrong?

1️⃣ Connection Leak: Connections are not released after use.

2️⃣ Slow SQL Queries: Queries take too long, keeping connections busy.

3️⃣ Long Transactions: Connections remain occupied unnecessarily.

4️⃣ Traffic Spike: Too many concurrent requests compete for limited connections.

5️⃣ Database Locks: Queries get blocked while waiting for other transactions.

✅ How do you fix it?

• Use Java try-with-resources to release JDBC connections safely.

• Analyze slow queries, locks, and long-running transactions.

• Monitor active, idle, and waiting connections.

• Optimize queries and tune the connection pool based on database capacity.

Java example 👇

try (Connection conn = dataSource.getConnection()) {
// Execute database operations
}

The connection is automatically returned to the pool when the block finishes.

⚠️ Interview tip: Don’t blindly increase the pool size! First identify why connections are staying occupied. Increasing the pool size without checking database capacity can make things worse.

💬 What would you check FIRST: connection leaks or slow queries?

Follow Mayank | Developer & Creator ⚡ for more Java, Spring Boot, and backend interview questions. 🚀

---

<a id="q-490" name="q-490"></a>
### Question 490: Interview Questions — Is the money lost?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1477750381162952/)* · [⬆ Top](#top)

Interview Questions #2

[Audio Transcript]
Interview question, what if your primary database fails in the middle of a transaction? Say a payment moves 500 rupees, debit from one account, credit to another. The debit is done, then the database crashes before the credit. Is the money lost? No, because the transaction never committed. Databases write every change to a right ahead log first. On restart, uncommitted work is rolled back. That is, atomacity, the A and acid, all of it happens or none of it. Now, who serves the traffic? A standby replica is promoted to the new primary. This is feel over. With synchronous replication, every committed transaction is already on the replica. Then the client retries with the same item potency key, so the payment is never applied wise. The trade-off, synchronous replication is safer, but each commit must wait for the replica, which adds delay. Real example, Amazon RDS multi-AZ fails over to a standby in about 1-2 minutes. So the answer is, the uncommitted transaction rows back, a replica takes over and the client safely retries. Save this for your next interview.

---

<a id="q-491" name="q-491"></a>
### Question 491: Why can a database deadlock happen even when two transactions update different rows?

> *Source: [Cake Port](https://www.facebook.com/reel/1764331877912899/)* · [⬆ Top](#top)

Day 113 / 365 – Backend Interview Series🚀
Q: Why can a database deadlock happen even when two transactions update different rows?
.
What Actually Happens?
A deadlock isn't only about two transactions updating the same row.
.
It happens when transactions hold locks that the other transaction needs, creating a circular wait.
.
Example:
Transaction A: Locks Row 1 → waits for Row 2
Transaction B: Locks Row 2 → waits for Row 1
.
Now neither can continue. 💀
.
Why Can This Happen?
1️⃣ Different Rows, Different Locks
Transactions may initially lock different rows, but later need a row already locked by the other transaction.
.
2️⃣ Different Lock Order
If Transaction A updates Row 1 → Row 2, while Transaction B updates Row 2 → Row 1, a circular dependency can occur.
.
3️⃣ Indexes & Related Locks
A transaction may acquire additional locks while updating or searching data, depending on the database, indexes, isolation level, and query plan.
.
4️⃣ Database Detects the Cycle
Most production databases detect the deadlock and abort/rollback one transaction so the other can proceed.
.
---
Production Rule:
Keep transactions short and access shared resources in a consistent order to reduce deadlock risk.
.
Always handle deadlock errors with appropriate retry logic where safe.
.
---
Interview One-Liner:
A database deadlock occurs when transactions hold locks the other needs, creating a circular wait—even if they initially update different rows.
.
🔁 Follow backendMorphism for Day 114 / 365

---

<a id="q-492" name="q-492"></a>
### Question 492: Production Database Disaster Recovery Beyond Nightly Backups

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1452367620058485/)* · [⬆ Top](#top)

Nightly snapshots are a 24-hour gamble rather than disaster recovery: a failure at 2:00 PM with only a midnight backup loses 14 hours of transactions, uploads, messages, and account changes. Production database recovery requires three elements:

1. **Point-in-Time Recovery (PITR)**
   - Use continuous **Write-Ahead Log (WAL)** archiving instead of relying solely on nightly snapshots so the database can be restored to any second (e.g., crashing at 2:47 PM and restoring to 2:46 PM loses 1 minute instead of 14 hours).
   - Enable PITR explicitly in your database provider (supported by major providers, including Supabase on paid plans).

2. **Tested restoration runbook**
   - Schedule restoration drills at least quarterly: spin up a clean environment, restore from backup, verify data integrity and application functionality, and document and time every step so recovery speed is measured rather than theoretical.

3. **Defined RTO and RPO**
   - **Recovery Time Objective (RTO):** How long the business can tolerate the database being down.
   - **Recovery Point Objective (RPO):** How much data loss (time window) the business can afford.
   - Define both metrics from business requirements rather than infrastructure defaults so recovery architecture meets actual tolerances.

---

<a id="q-493" name="q-493"></a>
### Question 493: What if one database server is not enough?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/916415474602974/)* · [⬆ Top](#top)

🚀 System Design Series — Episode 07

In this episode, we use our CampusHub Event Management Application to understand three important database concepts:

Database Partitioning vs Sharding vs Replication.

As CampusHub grows, our `users`, `events`, and `registrations` tables become larger. How do we manage this data? Can we split a large table? What if one database server is not enough?

In this video, we cover everything with practical examples and MySQL syntax.

What You'll Learn

✅ Quick recap of Database Replication
✅ CampusHub database structure — Users, Events & Registrations
✅ What is Database Partitioning?
✅ MySQL Partitioning Syntax
✅ Partitioning `registrations` using `college_id` and registration date
✅ Partitioning advantages and disadvantages
✅ Horizontal Scaling and Database Sharding
✅ What is a Shard Key?
✅ Hashing and its limitations
✅ Consistent Hashing and data redistribution problems
✅ Sharding advantages and disadvantages
✅ Cross-shard queries and hot shard problems
✅ Partitioning vs Sharding vs Replication
✅ How these three concepts can work together

Quick Recap

Replication: Same data ki multiple copies.

Partitioning: Large data ko smaller parts mein divide karna.

Sharding: Data ko multiple database nodes par distribute karna.

Related Videos

📌 Database Replication — EP 06:

📌 Consistent Hashing — Detailed Explanation:

📚 Watch the complete System Design Series:

### 💬 Question for You

If your database has multiple shards and one shard fails, how will you keep the system available?

---

<a id="q-494" name="q-494"></a>
### Question 494: why does one divide data and the other duplicate it?

> *Source: [DarpanSharma](https://www.facebook.com/reel/26269605229330559/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If both are used to scale databases... why does one divide data and the other duplicate it?”

🧠 BEGINNER EXPLANATION
Imagine a library with too many books.
🔹 Replication is like making multiple copies of the same library.
Different students can read the same books at different branches.
🔹 Sharding is like dividing books by category:
Science in one building,
Math in another,
History in another.
Replication = copies.
Sharding = partitions.
Both scale.
But in different ways.

⚙️ TECHNICAL BREAKDOWN
🔹 Replication
• Same data copied to multiple servers
• Improves read performance
• Increases availability
• Used for fault tolerance
If one server fails → others still have data.
But:
Write operations still go to primary server.
Does NOT increase write capacity significantly.
🔹 Sharding
• Data is split across multiple servers
• Each shard holds part of the data
• Increases write scalability
• Distributes load
Example:
Users 1–1M → Shard A
Users 1M–2M → Shard B
Each shard handles its own reads and writes.

🚀 SYSTEM LEVEL INSIGHT
Replication solves:
• High read traffic
• High availability
Sharding solves:
• Large dataset size
• High write throughput
But trade-offs:
Replication → consistency challenges
Sharding → complex routing & cross-shard queries
Most large systems use both.
Shard for scale.
Replicate for safety.

🎯 INTERVIEW FLEX
Replication duplicates the same dataset across nodes to improve availability and read scalability, while sharding horizontally partitions data to distribute write load and storage capacity.
They address different scaling dimensions.

🔥 FINAL TRUTH
Replication protects data.
Sharding distributes data.
Scale needs both.

Share with someone preparing for backend interviews.

---

<a id="q-495" name="q-495"></a>
### Question 495: Sharding vs Partitioning — what’s the difference?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1787180899170862/)* · [⬆ Top](#top)

😱 10 CRORE USERS! 1 DATABASE ENOUGH?

Database scale karte waqt ek common interview question hai:

Sharding vs Partitioning — what’s the difference?

Simple way mein:

🔹 Partitioning — data divide karo, ek hi server mein.
🔹 Sharding — data distribute karo, multiple servers mein.

But the real question is: kab partitioning use karoge aur kab sharding? 🤔

Is reel mein simple interview-style example ke saath samjho. 🎯

📌 Interview ke liye useful hai? Save kar lo — revision ke time kaam aayega!

sharding vs partitioning, database sharding, database partitioning, database scaling, horizontal scaling, system design, database interview questions, backend interview, system design interview, distributed systems, scalable architecture, database optimization

---

<a id="q-496" name="q-496"></a>
### Question 496: Ek transaction ke changes doosri transaction ko kab dikhne chahiye?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1613080203378148/)* · [⬆ Top](#top)

₹8,000 ya ₹10,000? 🤔

A database mein agar 2 transactions ek saath execute ho rahi hain, toh ek interesting question hai:

👉 Ek transaction ke changes doosri transaction ko kab dikhne chahiye?

Suppose account mein ₹10,000 hain.
₹2,000 transfer ho raha hai, but transaction abhi complete nahi hui.

Agar doosri transaction ko ₹8,000 dikh gaya aur pehli transaction baad mein rollback ho gayi...

😨 That’s a Dirty Read.

Isi problem ko understand karne ke liye important hai ACID — Isolation.

In this episode:
✅ What is Isolation?
✅ Why can Dirty Reads happen?
✅ When should transaction changes become visible?
✅ Safety vs Performance

Next: Durability 🔥

ACID Isolation, Database Isolation, Dirty Read, Database Transactions, Transaction Isolation, SQL Transactions, Database Concepts, System Design, Backend Engineering, Backend Development, Software Engineering, System Design Interview, Backend Interview, Database Interview

---

<a id="q-497" name="q-497"></a>
### Question 497: BEGINNER EXPLANATION — but not added to friend?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1276776127975415/)* · [⬆ Top](#top)

🧠 BEGINNER EXPLANATION
Imagine sending money 💸
₹100 goes from your account to a friend.
What if:
• Money is deducted... but not added to friend?
• System crashes in between?
That’s chaos.

Transaction ensures:
👉 Either everything happens
👉 Or nothing happens
No half-broken state.

⚙️ TECHNICAL BREAKDOWN
A transaction is a group of operations treated as a single unit
It follows ACID properties:

1. 🧩 Atomicity
All operations succeed OR all fail
👉 No partial updates

2. 🛡️ Consistency
Database moves from one valid state to another
👉 Rules/constraints always maintained

3. 🔒 Isolation
Multiple transactions don’t interfere
👉 No dirty or conflicting reads

4. 💾 Durability
Once committed → data is permanent
👉 Even if system crashes

🚀 REAL PRODUCTION INSIGHT
Without transactions, systems face:
• Partial updates → broken data
• Race conditions → wrong balances
• Dirty reads → inconsistent results
• Lost updates → overwritten changes
That’s why transactions are critical in:
• Banking systems
• Order processing
• Payment flows

🎯 INTERVIEW FLEX
“Transactions ensure atomicity, consistency, isolation, and durability in database operations.”
“They prevent partial writes and concurrency anomalies.”

🔥 FINAL TRUTH
Transactions don’t make systems faster.
They make them correct.

⚔️ Can you answer this?🏆
If transactions guarantee consistency... why do we still need isolation levels?

---

<a id="q-498" name="q-498"></a>
### Question 498: Real talk — it’s rarely the database itself. 90% of the time, the actual culprit is what’s talking to it: —...

> *Source: [Code with Mayank](https://www.facebook.com/reel/1802604474205319/)* · [⬆ Top](#top)

**Full Question:** Real talk — it’s rarely the database itself. 90% of the time, the actual culprit is what’s talking to it: — What’s the first thing you check?

Your database goes down at 3 AM. What’s the first thing you check? 🤔

Real talk — it’s rarely the database itself. 90% of the time, the actual culprit is what’s talking to it:

→ Connection pool exhausted (too many open connections, none released)
→ A slow/unindexed query hogging locks and blocking everything else
→ App-side retry storms hammering the DB during a blip
→ Someone deployed a migration or bad query right before the crash
→ Network/DNS issue between app and DB, not the DB engine at all

The DB is usually just the messenger. Before you touch the database config, check your app logs, connection pool metrics, and recent deploys first.

[database down interview question] [backend engineer on-call] [database debugging tips] [system design interview] [connection pool exhaustion] [backend developer humor]

---

<a id="q-499" name="q-499"></a>
### Question 499: How Do You Diagnose Slow PostgreSQL Workloads After Adding Indexes?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1797202828391694/)* · [⬆ Top](#top)

If you added indexes and PostgreSQL is still slow, stop guessing and measure where time and connections are actually going:

1. **Inspect Execution Plans with `EXPLAIN ANALYZE`:** Run `EXPLAIN ANALYZE` to see what PostgreSQL is actually doing—such as sequential scans, nested loops, or index scans the planner chose not to use.
2. **Find High-Cost Queries with `pg_stat_statements`:** Use `pg_stat_statements` to track every query's execution count, latency, and total time consumed. A query running 10,000 times a day at 40 ms each consumes 400 seconds of total database time—prioritize fixing these expensive, high-frequency queries over a single slow one-off query.
3. **Check Connection Pooling with PgBouncer:** Databases accept a limited number of connections, and opening a new connection per request hits that ceiling before traffic peaks. Use PgBouncer to see how many connections are active and where connections are wasted.

**Key Takeaway:** Diagnose slow Postgres workloads with data—combine `EXPLAIN ANALYZE`, `pg_stat_statements`, and PgBouncer metrics instead of guessing.

---

<a id="q-500" name="q-500"></a>
### Question 500: BEGINNER EXPLANATION — Which one defines identity?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1175801481210821/)* · [⬆ Top](#top)

🧠 BEGINNER EXPLANATION
Think of a student table:
• Roll number → uniquely identifies student
• Email → should also be unique
• Department → links to another table
Now ask:
👉 Which one defines identity?
👉 Which one just prevents duplicates?
👉 Which one connects tables?
That’s where the difference comes in.

⚙️ TECHNICAL BREAKDOWN
👉 Primary Key (PK)
This is the main identity of a row
• Only ONE per table
• Cannot be NULL
• Used internally to identify records
Example: student_id
Even if email changes...
student_id stays same → identity remains stable

👉 Unique Key (UK)
This is a business rule constraint
• Prevents duplicate values
• Can have multiple in a table
• Can be NULL (depends on DB)
Example: email, phone number
These are unique...
but not the core identity of the row

👉 Foreign Key (FK)
This is about relationship between tables
• Refers to primary key of another table
• Ensures valid references
• Maintains consistency
Example:
student.department_id → department.department_id
Without FK:
👉 You can assign student to a department that doesn’t even exist 😬
🧠 IMPORTANT CONFUSION CLEAR (THIS IS WHAT PEOPLE MISS)
👉 PK vs UK difference is NOT just “both are unique”
Real difference:
• PK = identity (system-level)
• UK = constraint (business-level)
👉 FK is not about uniqueness at all
It’s about valid linking

🚀 REAL PRODUCTION INSIGHT
Real systems don’t rely only on PK.
Example:
• User ID → PK
• Email → UK
• Company ID → FK
Why?
Because:
• Identity must be stable
• Business rules must be enforced
• Relationships must be valid

🎯 INTERVIEW FLEX
“Primary key ensures entity integrity.”
“Foreign key ensures referential integrity.”
“Unique key enforces business-level constraints.”

🔥 FINAL TRUTH
Primary key tells who it is
Unique key ensures no duplicates
Foreign key tells where it belongs

⚔️ CAN YOU ANSWER THIS?🏆
Can a table have multiple unique keys
but only one primary key?

👉 Why is that design important?
Best explanation will get a sh

---

<a id="q-501" name="q-501"></a>
### Question 501: What is the difference between WHERE and HAVING?

> *Source: [Cake Port](https://www.facebook.com/reel/1671812140688529/)* · [⬆ Top](#top)

```
Day 26 / 365 – Backend Interview🚀

Q: What is the difference between WHERE and HAVING?
👉 WHERE already filters... why HAVING? 🤔
.
💀 Use WHERE on aggregate column → query fails instantly
.
✅ WHERE (Row-level filtering)
👉 Filters individual rows before grouping
✔ Works on raw column values
✔ Cannot use aggregate functions (SUM, AVG, COUNT)
✔ Executes early → reduces data fed into GROUP BY
.
✅ HAVING (Group-level filtering)
👉 Filters groups after aggregation
✔ Works on aggregated results
✔ Must be used for aggregate conditions
✔ Executes after GROUP BY
.
💻 Example (Most Important)
👉 Get departments where average salary > 50K
.
❌ Wrong (query fails):
SELECT dept, AVG(salary)
FROM employees
WHERE AVG(salary) > 50000 -- ❌ aggregate not allowed here
GROUP BY dept;
.
✅ Correct:
SELECT dept, AVG(salary)
FROM employees
GROUP BY dept
HAVING AVG(salary) > 50000; -- ✅ filters after grouping
.
✅ Using Both Together (Best approach)
SELECT dept, AVG(salary)
FROM employees
WHERE location = 'Mumbai' -- filters rows first
GROUP BY dept
HAVING AVG(salary) > 50000; -- filters groups after
.
👉 WHERE reduces rows early → less data for GROUP BY → faster query ✅
👉 This is the most efficient pattern — use both when possible
.
🔁 SQL Execution Order (Key Insight)
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
.
👉 WHERE runs before GROUP BY → filters raw rows
👉 HAVING runs after GROUP BY → filters aggregated groups
.
💡 Think like this
👉 Cricket match scorecard 🏏
WHERE = pick only matches played in Mumbai
GROUP BY = group by player
HAVING = show only players with avg > 50
👉 Filter venue first (WHERE) → then filter performance (HAVING) ✅
.
🔁 Share with your developer friends
🚀 Follow backendmorphism for Day 27 / 365
```

---

<a id="q-502" name="q-502"></a>
### Question 502: Eliminating Database Full Table Scans with Indexes, Field Selection, and Slow Query Logging

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/4384241861893228/)* · [⬆ Top](#top)

**The Problem / Risk:**
Database queries without indexes perform full table scans on every request. While unnoticeable at 500 rows, by 100,000 rows every lookup scans the entire table—degrading latency, driving up resource usage and billing, and triggering hosting provider throttling. Over-fetching unused columns compounds server and network overhead.

**Solution / Hardening Steps:**
1. **Add indexes on filter and lookup columns:** Identify all application queries, add indexes to columns used in filters and lookups, and benchmark query execution speed before and after using realistic data.
2. **Restrict selected fields:** Audit every query so it selects only the specific columns each page or feature actually uses rather than returning entire rows.
3. **Enable slow query logging:** Configure slow query logging with a latency threshold and build a dashboard tracking which queries exceed it, how frequently they run, and how many resources they consume.

**Key Takeaway:**
Index lookup columns, select only required fields, and monitor slow queries early before table growth forces performance throttling.

---

<a id="q-503" name="q-503"></a>
### Question 503: One capital letter created two users 😳 — Where did my data go?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2480177909111142/)* · [⬆ Top](#top)

One capital letter created two users 😳

API working ✅
Database working ✅
No errors in logs ✅

But users started saying:
"Where did my data go?"

The bug?

Sushil@gmail.com
and
sushil@gmail.com

look same to humans...

but without proper normalization,
systems can treat them differently 😵

Small input mistakes can create BIG production issues 💥

Production-ready backend means:
→ trim spaces
→ handle casing
→ normalize inputs
→ validate consistently

Because backend bugs are not always crashes...

Sometimes they silently create chaos 🔥

Have you faced such a weird production bug? 👇

Backend Development | System Design | Database Design | Production Bugs | Software Engineering | API Design | Distributed Systems | Clean Code | Scalability | Database Optimization | Backend Engineer | Senior Developer | Coding Interview | Real World Engineering

---

<a id="q-504" name="q-504"></a>
### Question 504: Three Essential Production Database Backup Decisions

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1706119297345576/)* · [⬆ Top](#top)

**The Problem / Risk:**
Building an application without a database backup strategy leaves user data unprotected—daily backups alone risk losing up to 24 hours of transactions, local backups die with the server, and untested backups often fail when needed most.

**Solution / Hardening Steps:**
1. **Frequency (Enable PITR):** Turn on Point-in-Time Recovery (supported as a setting on most managed databases) to capture every transaction continuously rather than accepting up to 24 hours of lost payments or data with daily snapshots.
2. **Location (Off-site / Cross-region):** Never store backups on the same server as the primary database—that is just a second copy of the same risk. Store backups cross-region or off-site so they survive primary server failure.
3. **Verification (Monthly Restore Tests):** Restore a backup into a test environment at least once a month, inspect the data, and verify the application runs.

**Key Takeaway:**
A backup that lives on the same server or has never been tested with a real restore is not a safety net—define frequency, off-site storage, and restore drills before an outage occurs.

---

<a id="q-505" name="q-505"></a>
### Question 505: What is the execution order of an SQL query?

> *Source: [Cake Port](https://www.facebook.com/reel/926814356977123/)* · [⬆ Top](#top)

```
Day 12 / 365 – Backend Interview🚀

Q: What is the execution order of an SQL query?

👉 Most people think SELECT runs first... but that’s WRONG ❌

---

✅ Actual Execution Order (Step by Step)

1️⃣ FROM → Select the table
2️⃣ JOIN → Combine tables (if any)
3️⃣ WHERE → Filter rows
4️⃣ GROUP BY → Group rows
5️⃣ HAVING → Filter grouped data
6️⃣ SELECT → Choose columns
7️⃣ ORDER BY → Sort result
8️⃣ LIMIT → Restrict number of rows

---

💡 Simple Way to Understand

👉 SQL does NOT execute top to bottom

It works like this:

First, it decides FROM where data should come

Then filters the data (WHERE)

Then groups it (GROUP BY)

Then selects required columns (SELECT)

Finally sorts and limits the result

---

💻 Example (Step-by-Step Understanding)

SELECT name
FROM users
WHERE age > 18
ORDER BY name;

👉 Execution happens like this:

1. FROM users → Take data from users table

2. WHERE age > 18 → Filter only adults

3. SELECT name → Pick only name column

4. ORDER BY name → Sort names

---

🎯 Key Insight (Important for Interviews)

👉 SQL is written like this:

SELECT → FROM → WHERE

👉 But it actually runs like this:

FROM → WHERE → SELECT

---

🔥 Why this matters

• Avoid wrong query logic
• Write optimized queries
• Debug queries easily
• Answer interview questions confidently

---

🧠 Memory Trick

👉 “FJ WGH S O L”
(FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT)

---

🚀 Final Line (Strong Takeaway)

👉 SQL reads top to bottom, but executes in a completely different order
```

---

<a id="q-506" name="q-506"></a>
### Question 506: How do you fix database connection timeouts using connection pooling?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/993121743707149/)* · [⬆ Top](#top)

When 50 concurrent users hit an app backed by a database limited to 20 connections, users 21 through 50 time out even though the database still has compute headroom—you ran out of connections, not compute.

1. **Enable Supavisor Connection Pooling:** On **Supabase**, switch your connection string from the direct database port (`5432`) to the **Supavisor** pooled port (`6543`). Supavisor multiplexes hundreds of application connections into a small number of underlying database connections.
2. **Use Transaction Mode for Serverless:** Connection poolers support **session mode** (holds a connection for the entire client session) and **transaction mode** (releases the connection after every query). Because serverless functions spin up and down constantly, session mode exhausts connections in minutes—always use **transaction mode** for serverless workloads.
3. **Cap Pool Size in Your Application/ORM:** Configure your client's pool limit (`connection_limit` in the **Prisma** database URL, or `max` in **Drizzle** pool config) so total connections stay below your database plan's limit:
   - Formula: `pool_size <= allowed_connections / server_instances`
   - Example: `10` connections per instance across `3` instances = `30` total connections, safely under a `32`-connection plan limit.

**Key Takeaway:** Route serverless traffic through a transaction-mode connection pooler on port `6543` and explicitly bound per-instance ORM pool sizes so total connections never exceed your database limit.

---

<a id="q-507" name="q-507"></a>
### Question 507: Handling Database Replication Lag and Multi-Region Concurrent Write Conflicts

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/3116953925164946/)* · [⬆ Top](#top)

When an application scales to a primary database and read replicas, a user's write goes to the primary while their immediate follow-up read hits a replica lagging behind (e.g., by **3 seconds**), showing stale data and creating two conflicting versions of the truth.

**How to handle replication lag and multi-region writes:**
1. **Read-after-write consistency routing:** Implement session-aware read routing that pins a user's reads to the primary database for a configurable consistency window immediately after they perform a write, while all other traffic continues reading from replicas.
2. **Replica lag monitoring with automatic failover thresholds:** Monitor replication lag (which spikes under heavy load, large transactions, or schema changes—e.g., falling **10 seconds** behind) and set a threshold that automatically reroutes all reads to the primary until the replica catches up.
3. **Conflict resolution for concurrent multi-region writes:** When users in two regions edit the same record concurrently and both writes succeed on their local primaries, standard replication lets one silently overwrite the other. Implement timestamp-based **last-write-wins** resolution or **operational transforms** to resolve or merge concurrent changes deterministically.

---

<a id="q-508" name="q-508"></a>
### Question 508: What happens when your primary database goes down?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1987825918594154/)* · [⬆ Top](#top)

🚀 SYSTEM DESIGN SERIES – COMPLETE PLAYLIST

Learn System Design from scratch with practical examples.

What happens when your primary database goes down? 🚨

In Episode 06 of the System Design Series, we’ll understand Database Replication and how it helps build highly available systems.

In this video, we cover:

✅ What is Database Replication?
✅ Primary DB vs Replica DB
✅ Read & Write Routing
✅ Synchronous vs Asynchronous Replication
✅ Replication Lag
✅ Read-After-Write Consistency
✅ Database Failover
✅ What happens when the Primary DB fails?
✅ High Availability & Data Durability
✅ Quorum & Acknowledgements
✅ Why Replication is not a replacement for Backups
✅ Real-world example using CampusHub

🔥 What you'll understand

We’ll build the architecture step by step and see why simply adding replicas is not enough.

You'll understand the trade-offs between latency, consistency, availability, and durability when designing a replicated database system.

This is part of my System Design from Scratch series, where we build a scalable backend architecture step by step instead of learning isolated concepts.

📌 Next Episode: Database Sharding

If you're preparing for System Design Interviews, Backend Engineering, or Distributed Systems, this series is for you.

---

<a id="q-509" name="q-509"></a>
### Question 509: Would you immediately restart the server or promote a Secondary?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1163243899558477/)* · [⬆ Top](#top)

🚨 It’s 2 AM. Your Production Database Primary has crashed. What would you do first?

Imagine you’re the on-call engineer, and suddenly your production database becomes unavailable.

Would you immediately restart the server or promote a Secondary?

⚠️ Be careful! One wrong decision can lead to data loss.

Before taking any recovery action, check these 5 things:

1️⃣ Server Health – Is the server actually down or is it a network issue?

2️⃣ Cluster Health – Are the majority of nodes healthy and connected?

3️⃣ Primary Election – Has a new Primary already been elected?

4️⃣ Application Impact – Are users experiencing failed database operations?

5️⃣ Data Safety – Is there any replication lag or risk of losing recent writes?

💡 **Remember:** Production incidents mein jaldi action lene se zyada zaroori hai, sahi problem identify karna aur safely recover karna.

💬 What would you check first during this incident?

Follow **Sushil Kumar** for practical Backend & System Design interview questions.

---

<a id="q-510" name="q-510"></a>
### Question 510: Bank aisi situation ko kaise handle karta hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/4435449380056462/)* · [⬆ Top](#top)

💸 Socho...

Tumhare account se ₹1000 deduct ho gaye...

Lekin saamne wale ke account mein paise aaye hi nahi! 😨

Bank aisi situation ko kaise handle karta hai?

👉 Yahin kaam aati hai Atomicity — ACID Properties ka pehla principle.

Simple Rule:
✅ Ya transaction poora hoga
❌ Ya hoga hi nahi

Beech mein half transaction allowed nahi hai.

Isliye bank transactions reliable hote hain.

👇 Comments mein batao:
Rollback kya hota hai?

---

<a id="q-511" name="q-511"></a>
### Question 511: Imagine you transfer ₹2,000 to a friend. — par data sahi hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2214787809306052/)* · [⬆ Top](#top)

₹2,000 gaya... par data sahi hai? 😱

Imagine you transfer ₹2,000 to a friend.

Your balance decreases by ₹2,000...
but your friend's balance doesn't increase.

Problem! 🚨

That's where Consistency in ACID comes in.

👉 Atomicity = Poora transaction ya kuch nahi
👉 Consistency = Transaction ke baad data ka hisaab sahi

Simple way to remember:

A = All or Nothing
C = Data stays correct ✅

Next up: Isolation — what happens when two transactions hit the same data at the same time? 👀

ACID properties, database consistency, consistency in database, database transactions, atomicity vs consistency, SQL transactions, database concepts, system design, backend development, backend engineering, software engineering, system design interview, database interview, SQL interview, distributed systems

---

<a id="q-512" name="q-512"></a>
### Question 512: how do companies handle millions of users?

> *Source: [DarpanSharma](https://www.facebook.com/reel/943199205050004/)* · [⬆ Top](#top)

If databases run on a single server...

🧠 BEGINNER EXPLANATION
Imagine a library with only one librarian.
If thousands of people ask for books at the same time, the librarian becomes overwhelmed.
The solution is to add more librarians and split the work.
Databases scale in a similar way.

⚙️ TECHNICAL BREAKDOWN
There are three common strategies.
1️⃣ Vertical Scaling
Increase power of the same machine.
More CPU
More RAM
Faster storage
Simple but has a hardware limit.

2️⃣ Read Replicas
Copy the database to multiple servers.
Writes → Primary DB
Reads → Replica DBs
Helps handle large read traffic.

3️⃣ Sharding
Split data across multiple databases.
Example:
Users A–M → Server 1
Users N–Z → Server 2
Now queries are distributed across machines.

🚀 SYSTEM LEVEL INSIGHT
Scaling databases is harder than scaling servers because:
• data consistency must be preserved
• transactions become complex
• cross-shard queries are difficult
That’s why many systems try to scale the application first before the database.

🎯 INTERVIEW FLEX
Databases scale using vertical scaling, read replicas for read-heavy workloads, and sharding to distribute data across multiple machines.

🔥 FINAL TRUTH
Scaling servers is easy.
Scaling data is the real engineering challenge.

---

<a id="q-513" name="q-513"></a>
### Question 513: Let's suppose that we have two tables over here, one for user and one for the posts created by users, right?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1996054404435047/)* · [⬆ Top](#top)

If INNER JOIN still feels confusing, remember this one thing 👇

It only gives you the rows that have a match in **both tables**.

No match? That row disappears.

Once you understand this, JOINs in Postgres become a lot easier to reason about.

[Audio Transcript]
Let's suppose that we have two tables over here, one for user and one for the posts created by users, right? And we only want the data which is common between both of them. Like for example, this first two post has been created by a push and this last post has been created by Ronnie, right? But Carol does not have any posts. So inner join basically means that we want the data which is overlapping between both of the tables. So let me show you actually, if I take this query and I paste it right here, so basically I'm saying over here, get the name of the user and the title of the posts from user stable, you and I'm going to say inner join posts p. So this will now get us the overlapping data on p.user id is equals to u.id. That means we're comparing the posts for in key with user stable key. And if I run this, check this out, we get the display name of the user and the title of the post that that user has created.

---

<a id="q-514" name="q-514"></a>
### Question 514: how do you actually put data into it?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1105521408582180/)* · [⬆ Top](#top)

You created your PostgreSQL table.

Now... how do you actually put data into it? 👀

That’s where `INSERT INTO` comes in.

It looks simple, but understanding how INSERT works is one of the fundamentals you need before working with real databases.

---

<a id="q-515" name="q-515"></a>
### Question 515: What would you investigate first, and how would you fix it?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1255375886715812/)* · [⬆ Top](#top)

🔥 Scenario-Based Backend Interview Question

Interviewer:
Your API normally responds in 100 ms, but suddenly response time increases to 5–10 seconds. CPU and memory on your servers look normal, but your database CPU is at 95%.

What would you investigate first, and how would you fix it?

💡 Answer

I’d first determine whether the database is the bottleneck by checking:

- Slow query logs
- Query execution plans
- Missing or inefficient indexes
- N+1 queries
- Connection pool exhaustion
- Lock contention
- Sudden increase in query volume

For example, if an API executes:

SELECT * FROM orders WHERE user_id = ?;

and user_id isn’t indexed, the database may perform a full table scan as the table grows.

✅ Possible Fix

**Flow:** `API → Cache (Redis) → Database`

Use appropriate indexes, optimize expensive queries, introduce caching for frequently accessed data, and control database connection pools.

🎯 Interview Tip:
Don’t immediately say “add more database servers.” First identify why the database is slow using metrics, query plans, and workload analysis.

Key concept:
👉 Measure → Identify bottleneck → Optimize → Scale

---

<a id="q-516" name="q-516"></a>
### Question 516: How to start with PostgreSQL like a pro?

> *Source: [Roadside Coder](https://www.facebook.com/reel/700944852951996/)* · [⬆ Top](#top)

Tables → Queries → Indexes → Relations → Real projects.

Don’t memorize SQL. Build with it. 🐘

[Audio Transcript]
First of all, my recommendation would be to create a very simple, crud app that is create read update and delete type of app. And also, if you are starting with post your SQL database, understand post your SQL basic and use an ORM. So basically, ORM helps you query your database in much more easier ways. And again, I have created projects like this doctor's appointment platform over here as well where I have created a complete project around post SQL database. So comment below project and I will send you the link to this complete tutorial.

---

<a id="q-517" name="q-517"></a>
### Question 517: Multi-Tenant Postgres Architecture Without Cross-Tenant Leaks

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1710269233758989/)* · [⬆ Top](#top)

**The Problem / Risk:**
Building a multi-tenant platform (such as a school management system with 20,000 users across 50 schools and admin, staff, and student portals) in a single database risks cross-tenant data leaks and severe query slowdowns if isolation and indexing are treated as afterthoughts.

**Solution / Hardening Steps:**
1. **Add `tenant_id` to Every Table:** Every row across every table (e.g., students, tenants, fee records) must explicitly record which organization it belongs to so one tenant cannot see another's data.
2. **Enforce Isolation at the Database Level:** Use Postgres Row-Level Security (RLS) rather than relying solely on application code. Application code is the first line of defense; RLS is the last line of defense that blocks cross-tenant access even if a developer forgets a `WHERE` clause.
3. **Design Schemas and Indexes for Real Access Patterns:** Create targeted indexes matching how queries actually run—for example, students queried by school, attendance by date, and fees by status.

**Key Takeaway:**
Postgres easily handles 20,000 users across 50 schools, whereas a poorly indexed schema makes even 400 users feel slow. Multi-tenancy is an architecture decision you make before building, not after scaling.

---

<a id="q-518" name="q-518"></a>
### Question 518: Database updated successfully... but user still saw OLD data 😳 — Sounds impossible?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1581030616888698/)* · [⬆ Top](#top)

Database updated successfully... but user still saw OLD data 😳

Sounds impossible?

This happens in real production systems because of **MySQL Replication Lag** 🔥

When we scale databases:

WRITE → Primary Database
READ → Replica Database

But replicas are not always updated instantly.

That small delay can return stale data and create confusing production bugs 🤯

How to solve?

✅ Read-after-write consistency
✅ Route critical reads to Primary DB
✅ Monitor replication lag

Remember:

Speed is important...

but showing wrong data faster is never a solution 🔥

MySQL replication, database scaling, read replica, primary database, replica lag, stale data, eventual consistency, read after write consistency, backend architecture, distributed systems, production bugs, system design interview, scalability, backend development, software engineering

---

<a id="q-519" name="q-519"></a>
### Question 519: Neon vs. PlanetScale: How Do You Choose a Serverless Database?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1041906648520874/)* · [⬆ Top](#top)

When evaluating Neon and PlanetScale for serverless SQL, focus on three factors:

1. **Database Engine:** **Neon** is full serverless PostgreSQL, whereas **PlanetScale** is serverless MySQL built on Vitess (the technology behind YouTube). Run Neon if your team knows Postgres, and PlanetScale if your team knows MySQL—do not switch database engines for marketing reasons.
2. **Database Branching:** Both platforms let you branch your database like source code: create a copy, test schema migrations, and merge changes back without breaking production.
3. **Free Tier vs. Production Scale:** PlanetScale removed its free tier while Neon still offers one, which is helpful when testing prototypes. However, choose a production database based on how it performs at scale (e.g., 10,000 users), not on its free tier.

**Key Takeaway:** Choose the platform backed by the SQL engine your team already knows, and use database branching to make schema migrations safe.

---

<a id="q-520" name="q-520"></a>
### Question 520: REAL LIFE EXAMPLE — So what does the staff do?

> *Source: [DarpanSharma](https://www.facebook.com/reel/2082789819243651/)* · [⬆ Top](#top)

🧠 REAL LIFE EXAMPLE
Imagine a long line outside a movie theatre 🎬
You ask:
👉 “Give me tickets starting from the 100th person”
So what does the staff do?
👉 counts 1 → 2 → 3 → ... → 100
👉 then starts serving
Now imagine doing this every time someone asks...
👉 slow + inefficient
Now imagine instead:
👉 “Start from THIS person” (pointing to someone)
Staff directly continues from there.
👉 no counting needed
That’s exactly:
👉 OFFSET vs CURSOR

⚙️ OFFSET PAGINATION
Example:
SELECT * FROM posts LIMIT 10 OFFSET 1000
👉 DB skips first 1000 rows
👉 then returns next 10

⚠️ PROBLEMS
1️⃣ Performance Issue
DB still scans those 1000 rows
👉 larger offset = slower query
2️⃣ Inconsistent Results
If new data is added:
👉 records shift
User may see:
• duplicate data
• missing data

🚀 CURSOR PAGINATION
Instead of position, use reference:
Example:
WHERE id > 1000 LIMIT 10
👉 directly fetch next set

✅ WHY IT’S BETTER
⚡ Faster
No skipping rows
🔒 Consistent
You asked:
👉 “give me data after id = 10”
Even if new rows are inserted:
• they will have higher ids
• or appear before/after consistently
👉 your position doesn’t shift
New inserts don’t break pagination
📈 Scales Better
Works smoothly with large datasets

⚠️ WHERE OFFSET IS OKAY
• small datasets
• admin panels
• low traffic apps

🧠 REAL SYSTEMS
Instagram / Twitter feeds:
👉 use cursor-based pagination
Because:
👉 millions of rows
👉 constant updates

🎯 INTERVIEW FLEX
Offset pagination scans and skips rows, leading to performance and consistency issues at scale, while cursor pagination uses a reference point to fetch the next set efficiently.

🔥 FINAL TRUTH
Offset is easy.
Cursor is scalable.

⚔️ CAN YOU ANSWER THIS?
If your data is frequently updated (inserts/deletes)...but at small level..
which pagination would you choose and why?

---

<a id="q-521" name="q-521"></a>
### Question 521: If scaling is not allowed, problem is NOT capacity... — Lock contention?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1629125805039507/)* · [⬆ Top](#top)

👉 If scaling is not allowed, problem is NOT capacity...
It’s inefficiency in design.

🔍 Step 1: Identify the Bottleneck
Slow queries? (check EXPLAIN plan)
Lock contention?
Missing indexes?
Disk I/O saturation?
👉 First rule: Don’t guess. Measure.

⚡ Step 2: Fix Reads (Usually the biggest pain)
Add proper indexing (not over-indexing)
Use query optimization (avoid full table scans)
Introduce caching (Redis / in-memory)
Use read replicas (if allowed logically, not scaling infra blindly)

🔥 Step 3: Fix Writes
Use batching instead of single inserts
Enable async writes / queues (Kafka)
Reduce unnecessary transactions
Optimize indexes (too many indexes slow writes)

🧠 Step 4: Reduce DB Load
Avoid N+1 queries
Denormalize selectively (for heavy reads)
Use pagination (never load full data)

💡 Interview Gold Line
“Before scaling a database, you optimize access patterns — because most performance issues are query problems, not hardware problems.”

🚀 Real-World Insight

At scale: 👉 80% issues = bad queries
👉 15% = poor indexing
👉 5% = actual infra limits

📤 Share with backend engineers

---

<a id="q-522" name="q-522"></a>
### Question 522: In what order should you diagnose and scale a slow database?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1021530490331538/)* · [⬆ Top](#top)

Before spending money on larger database instances or read replicas, work through these three diagnostic branches in strict order:

1. **Connections first (Connection vs. Capacity):** Roughly 90% of the time, the database can handle the queries, but too many connections (e.g., 200 connections competing for 50 slots) cause the bottleneck. Fix this for $0 using a connection pooler such as **PgBouncer**, **Supavisor**, or built-in managed pooling. Adding a read replica before a pooler doubles infrastructure cost to solve a free problem.
2. **Queries second (Query vs. Volume):** Use `pg_stat_statements` to identify which queries consume the most cumulative database time. The culprit is often not your slowest query, but your most frequent one (e.g., 10,000 executions/day at 40 ms each = 400 seconds of DB time). Fix it with an index, caching, or query optimization.
3. **Replicas third (Read vs. Write):** Around 80% of database operations are reads, which read replicas scale effectively. However, if writes or write contention are the bottleneck, read replicas make performance worse—use queue processing, background jobs, and write batching instead.

**Key Takeaway:**
Scale databases in order—connection pooling, then query optimization, then read/write separation—to avoid spending tens of thousands on the wrong bottleneck.

---

<a id="q-523" name="q-523"></a>
### Question 523: — How would you return the data to the client efficiently?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/902378562638103/)* · [⬆ Top](#top)

🎯 Interview Question

Scenario:
You are implementing an API that returns users to the client, but the database contains 100,000 users.

Question:
How would you return the data to the client efficiently?

💡 Answer

Never return all 100,000 users in a single API response. Use pagination.

A typical approach is:

1. Accept page and size parameters.
2. Fetch only the required records from the database.
3. Use database-level pagination rather than loading everything into application memory.
4. Return pagination metadata such as total records and current page.
5. For very large datasets or frequently changing data, prefer cursor/keyset pagination over OFFSET.

Example:

GET /users?page=1&size=20

The API returns only 20 users instead of 100,000.

For large-scale systems:

**Flow:** `Client → API → Pagination / Cursor → Database → Only required records`

👉 Key interview point:
Pagination reduces database load, memory consumption, response size, and network latency.

---

<a id="q-524" name="q-524"></a>
### Question 524: Your POST /orders returns 200 OK, but the order isn't in the database. How?

> *Source: [Cake Port](https://www.facebook.com/reel/918165334481328/)* · [⬆ Top](#top)

Day 141 / 365 – Backend Interview Series🚀
Q: Your POST /orders returns 200 OK, but the order isn't in the database. How?
.
What Actually Happens?
200 OK only means the server responded. It doesn't mean the data was committed.
.
---
Common Causes:
1️⃣ Transaction Not Committed
↳ @Transactional didn't apply (self-invocation, private method) or the transaction rolled back.
.
2️⃣ Async Processing
↳ API returns 200, then the background job or consumer fails. Use 202 Accepted instead.
.
3️⃣ Swallowed Exception
↳ try/catch logs the error but still returns success.
.
4️⃣ Stale Read
↳ Data was saved, but a cache or lagging read replica shows old data.
.
5️⃣ Wrong Database
↳ App wrote to a different DB, schema, or environment than the one you're checking.
.
6️⃣ Update Matched 0 Rows
↳ The query ran fine but affected nothing, and the code never checked the row count.
.
---
How to Fix It:
✅ Return success only after commit
✅ Check affected row count
✅ Never swallow exceptions
✅ Use 202 for async work, with a status endpoint
✅ Use the Outbox pattern for events
.
---
Production Rule:
A successful response ≠ saved data. Verify the write, not just the status code.
.
---
Interview One-Liner:
"A 200 only proves the request was handled. I'd check transaction commit, swallowed exceptions, async failures, and stale reads before trusting the response."
.
🔁 Follow backendMorphism for Day 142 / 365
.
Tomorrow: Why does a JWT still work after logout? 👀

---

<a id="q-525" name="q-525"></a>
### Question 525: Preventing Data Leaks with PostgreSQL Row-Level Security RLS

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/863813823440995/)* · [⬆ Top](#top)

**The Problem / Risk:**
Relying solely on application-level query filtering is fragile—a single missed `WHERE` clause can expose one customer's records to another user.

**How RLS Protects Data:**
1. **Database-Level Firewall:** With Row-Level Security (RLS), you define a policy directly in the database (for example, allowing users to see only rows where `tenant_id` matches their own ID). Every query passes through the policy first, so unauthorized rows effectively do not exist.
2. **Protection Against App Bugs:** Because the database itself enforces the access rule, customer data remains protected even if application code executes a buggy query.
3. **Per-Table Enforcement:** Platforms such as Supabase make RLS straightforward to enable per table so every query respects policies automatically.

**Key Takeaway:** For any data one user must never see from another, treat Row-Level Security as foundational protection at the database source rather than relying on application filtering alone.

---

<a id="q-526" name="q-526"></a>
### Question 526: Preventing Data Loss and Corruption in Large-Scale Migrations

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1990270988512831/)* · [⬆ Top](#top)

**The Problem / Risk:**
Migrations that succeed on 50, 100, or 10,000 test records often fail catastrophically at 1 million records. Teams treat migrations as a simple export-and-import task without testing at scale early, leading to missing data and corrupted customer records:
- **Unrecognized formatting:** As many as 40% of records may have formatting the target system cannot parse.
- **Corrupted fields:** Dates end up backwards and phone numbers lose country codes.
- **Duplicate records:** Critical customer records get duplicated multiple times (e.g., six copies across different locations).

**Solution / Hardening Steps:**
1. **Dry-run at full scale early:** Execute the full migration multiple times (e.g., three full runs) before going live rather than testing only on small samples like 50 records.
2. **Validate every field:** Verify formats, dates, phone numbers, and deduplication across all fields.
3. **Prepare a rollback plan:** Have a tested rollback procedure ready before starting the production cutover.

**Key Takeaway:**
Large-scale data migrations require full-volume dry runs, field-level validation, and a pre-built rollback plan to avoid months of manual data cleanup.

---

<a id="q-527" name="q-527"></a>
### Question 527: Prisma vs. Drizzle: How Do You Choose the Right ORM?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/876961368790886/)* · [⬆ Top](#top)

While both Prisma and Drizzle solve database access, they reflect opposite engineering philosophies:

- **Prisma (Built for Safety):** Uses a schema file to define your entire data model, generates migrations automatically, and enforces end-to-end type safety. It gives teams guardrails and predictability to eliminate an entire category of database mistakes before production—at the cost of a heavier generated client and noticeable cold starts.
- **Drizzle (Built for Control):** Queries look like SQL because they are SQL, with no abstraction layer guessing your intent. It delivers lighter runtimes and faster cold starts for builders who understand their database and want to stay close to it—at the cost of owning every optimization and mistake.

**Key Takeaway:** Neither ORM is objectively better; they serve different engineering cultures. Match the ORM to your team's practices and priorities.

---

<a id="q-528" name="q-528"></a>
### Question 528: Essential Data Backup and Restore Controls for Production Apps

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1570995027931101/)* · [⬆ Top](#top)

Application code—frontend, auth, database schema, and deployments—is easy to rebuild; users' production data is not. Shipping an application safely requires defining and validating data-protection fundamentals up front:

- **Backup schedule:** Automated, recurring snapshots or backups of production data.
- **Retention policy:** Explicit rules for how long backups are preserved.
- **Tested restore:** Proven ability to restore data cleanly when a failure occurs.

---

<a id="q-529" name="q-529"></a>
### Question 529: Now how do you actually get it back?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1603476460785324/)* · [⬆ Top](#top)

So you have data in your PostgreSQL database...

Now how do you actually get it back? 👀

That’s where SELECT comes in.

From getting every row to filtering exactly what you need, SELECT is one of the most important SQL commands you’ll ever learn.

If you understand this properly, querying databases starts to make a lot more sense.

---

<a id="q-530" name="q-530"></a>
### Question 530: Layer 3: Relational Database Design vs. AI-Generated Wide Tables

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1240253727999430/)* · [⬆ Top](#top)

**The Problem / Risk:**
AI tools often generate tables per prompt rather than designing a relational database—appending columns to a single table (username, preferences, orders, etc.) until one table has 47 columns with no relationships, no indexes, and no migration files. This leads to 8-second query times that drive users away (users typically bounce after 2 seconds).

**Solution / Hardening Steps:**
Proper database architecture requires:
- **Normalized Tables & Relationships:** Split distinct entities into properly linked tables instead of bloating a single flat table.
- **Proper Indexes:** Index columns used in frequent queries to keep response times fast.
- **Migration Files:** Track schema changes cleanly via migrations.
- **Backup Strategies & Query Optimization:** Plan for data recovery and optimize slow queries early.

**Key Takeaway:**
Nobody notices a well-designed database, but every user feels a poorly designed one.

---

<a id="q-531" name="q-531"></a>
### Question 531: How do you scale Postgres when a single instance hits its ceiling?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1193229697198875/)* · [⬆ Top](#top)

When a table reaches around 10 million rows and queries slow from 20ms to 4–5 seconds even with indexes, scale Postgres progressively rather than jumping straight to sharding:

1. **Indexes First, Logical Partitioning Second:** Use Postgres native partitioning to split large tables by range or list (e.g., partitioning an events table by month or user data by region). Postgres prunes irrelevant partitions at query time so scans only touch matching data.
2. **Shard by Tenant (`org_id`):** If your multi-tenant schema already uses an `org_id` column, treat it as a natural shard key. Give large tenants dedicated databases (e.g., isolated **Supabase** projects per tenant) while small tenants share a pooled instance, routing queries at the application layer via `org_id`.
3. **Use Citus for Transparent Sharding:** **Citus** extends Postgres with distributed tables across multiple nodes using a distribution column (typically `tenant_id` or `user_id`). Citus routes queries to the proper shard automatically so your SQL and ORM code stay unchanged.

**Key Takeaway:** Follow the progression—indexes first, native partitioning second, and full sharding (tenant-level or Citus) only when monitoring proves you need it.

---

<a id="q-532" name="q-532"></a>
### Question 532: Serverless Postgres and Git-Style Database Branching with Neon

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1463566825798967/)* · [⬆ Top](#top)

**The Problem / Risk:**
Traditional databases run on always-on servers that cost money even during idle hours, and maintaining separate development, staging, and production servers triples hosting bills—often tempting teams to test schema changes or migrations directly against production.

**Solution / Hardening Steps:**
1. **Use Serverless Postgres:** Platforms like Neon scale down to zero when idle and scale up on demand, aligning billing with actual usage rather than worst-case server capacity.
2. **Use Git-Style Database Branching:** Branch your database the same way you branch code in Git to safely test schema changes and run migrations in isolation without risking production or restoring from backups.
3. **Separate Environments Cleanly:** Maintain distinct development (e.g., reset daily), staging (mirrors production), and production (untouchable) branches without paying for three separate database servers.

**Key Takeaway:**
Database branching lets you isolate development, staging, and migration testing from production while serverless scaling eliminates idle server costs.

---

<a id="q-533" name="q-533"></a>
### Question 533: As an Engineering Leader, how would you approach the problem?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2311557276310846/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your platform handles customer transactions successfully, but during peak hours the database becomes the bottleneck. Adding more application servers doesn’t help because all of them compete for the same database connections.

As an Engineering Leader, how would you approach the problem?

💡 Answer

I would first determine why the database is saturated instead of immediately scaling the database vertically.

I’d investigate:

- Slow queries and execution plans
- Missing or inefficient indexes
- Connection-pool configuration
- Lock contention
- Read/write workload
- N+1 queries
- Traffic patterns and hot data

**Flow:** `Clients → Load Balancer → Application Instances → ┌───────────────────────┐`

│ Cache → Read Replica │
│ ↓ │
│  Primary DB │
└───────────────────────┘

Then I would apply the appropriate strategy:

1️⃣ Optimize queries — Fix inefficient SQL and indexing.

2️⃣ Reduce database traffic — Introduce caching for suitable read-heavy workloads.

3️⃣ Separate read and write workloads — Use read replicas where consistency requirements allow.

4️⃣ Control connection pools — Prevent application instances from overwhelming the database.

5️⃣ Scale only when justified — Consider partitioning, sharding, or database scaling when simpler optimizations are no longer sufficient.

🎯 Leadership Insight

A strong engineering leader doesn’t measure scalability by how many application servers can be added.

The real question is:

“Where is the system’s true bottleneck, and what is the most cost-effective way to remove it?”

👉 Key concept:
Measure → Find Bottleneck → Optimize → Protect → Scale

---

<a id="q-534" name="q-534"></a>
### Question 534: What does this return?

> *Source: [Cake Port](https://www.facebook.com/reel/4430993760512782/)* · [⬆ Top](#top)

Day 49 / 365 – SQL Interview🚀
Q: What does this return?
.
SELECT *
FROM employees
WHERE department IN (NULL);
.
A) Rows where department is NULL
B) Empty result
C) Error
.
👉 Most developers think:
“A) NULL rows” 🤔
.
✅ Correct Answer: B) Empty result
.
🔁 Why?
👉 In SQL:
department = NULL
is NEVER true ❌
.
👉 NULL is not a value
👉 NULL means UNKNOWN
.
So this: IN (NULL)
.
internally behaves like: department = NULL
.
👉 And no row matches it ✅
.
✔ Correct way to check NULL:
WHERE department IS NULL
-----
⚠️ Senior Insight
👉 SQL uses:
✔ IS NULL
✔ IS NOT NULL
❌ Never use: = NULL  or  IN (NULL)
-----
🎯 Key Point
NULL cannot be compared using = operator in SQL.

---

<a id="q-535" name="q-535"></a>
### Question 535: One tiny SQL mistake can make your API 100× slower. — But the real culprit?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1902031424535299/)* · [⬆ Top](#top)

🚨 One tiny SQL mistake can make your API 100× slower.

Imagine your API suddenly goes from 80ms 🚀 to 8 seconds 🐢 in production.

Everyone starts blaming the database...
❌ More CPU
❌ More RAM
❌ Bigger server

But the real culprit?

YEAR(created_at)

A small function prevented the database from using the index efficiently.

✅ Rewrite the query using a date range, and performance comes back.

Production Tip #1: Never blindly wrap indexed columns in functions. Always verify with EXPLAIN.

👉 Have you ever debugged a slow SQL query in production? Share your experience below.

SQL Performance, SQL Optimization, MySQL Performance, PostgreSQL Performance, Database Indexing, SQL Index, Query Optimization, Backend Development, Software Engineering, API Performance, EXPLAIN, EXPLAIN ANALYZE, Production Issues, Database Tuning, Slow Query, SQL Tips, Backend Engineer, System Design, Performance Optimization, Coding Tips

---

<a id="q-536" name="q-536"></a>
### Question 536: Always ask: “Will this query still work at 10M rows?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1296512209008773/)* · [⬆ Top](#top)

❌ WHAT MOST PEOPLE THINK
“Query is correct, logic is fine... must be server issue.”
Or the classic: “Works on my machine.”

🧠 WHAT ACTUALLY HAPPENS
Dev: → 1K rows
→ Full scan = fast
Production: → 1M+ rows
→ Same scan = disaster
Your query didn’t change.
Your data size did.
⚙️ REAL REASONS / BREAKDOWN
User → API → DB
DB sees: → No usable index
→ Falls back to full table scan
That means: • Reads every row
• Applies filter after scan
• Eats CPU + I/O like it’s free
And then: → concurrent users pile up
→ latency spikes
→ timeout hits
Now your “perfect query” becomes a bottleneck.

🚀 PRODUCTION INSIGHT
Indexes are not optional optimizations.
They are: 👉 the difference between milliseconds and seconds
Always ask: “Will this query still work at 10M rows?”
If you don’t... production will answer for you. Rudely.

🎯 INTERVIEW FLEX
A missing index forces the database to perform a full table scan, resulting in O(n) complexity instead of O(log n), which becomes a major bottleneck at scale.

🔥 FINAL TRUTH
Your query didn’t break.
Your assumptions about data size did.

---

<a id="q-537" name="q-537"></a>
### Question 537: Ye backend developers ka sabse common myth hai! — Can MongoDB Replace MySQL?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2561380280949366/)* · [⬆ Top](#top)

🤯 Can MongoDB Replace MySQL?

Ye backend developers ka sabse common myth hai! 🚀

Bahut log sochte hain ki MongoDB aane ke baad MySQL ki zarurat hi nahi rahi. Lekin reality kuch aur hai.

✅ MySQL aur MongoDB ek dusre ke replacement nahi hain.
✅ Dono alag-alag problems solve karte hain.
✅ Real production systems mein kai companies dono databases ek saath use karti hain.

Remember this:

❌ Don't choose the most popular database.
✅ Choose the right database for your use case.

MongoDB, MySQL, SQL, NoSQL, Database, Backend Development, Backend Engineer, System Design, Software Engineer, Database Design, SQL vs NoSQL, MongoDB vs MySQL, ACID, Transactions, Backend Architecture, Scalable Systems, Tech Interviews, Programming, Coding, Developer

---

<a id="q-538" name="q-538"></a>
### Question 538: Supabase vs. Firebase: How Do You Choose Between Them?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1001744732665130/)* · [⬆ Top](#top)

While both platforms include authentication, storage, and a database, choosing between them comes down to data ownership, query complexity, and project timeline:

1. **Data Ownership & Portability:** **Firebase** is Google's proprietary database that you rent—leaving it later requires a full migration project. **Supabase** is PostgreSQL with a dashboard on top, giving you standard SQL portability if you decide to move.
2. **Query Capabilities:** **Firebase** is a document store that is fast for simple reads, but starts fighting your architecture as soon as you need to join tables, filter by multiple conditions, and sort by another. **Supabase** is relational PostgreSQL underneath, so joins and complex filters are native.
3. **Timeline Fit:** **Firebase** excels at getting a prototype live over a weekend; **Supabase** is built for what happens six months later as production queries and data needs grow.

**Key Takeaway:** Stop comparing feature checkboxes—pick Firebase for rapid weekend prototypes and Supabase when you want relational SQL and long-term data ownership.

---

<a id="q-539" name="q-539"></a>
### Question 539: REAL LIFE EXAMPLE — ⚔️ CAN YOU ANSWER THIS?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1256042473389170/)* · [⬆ Top](#top)

🧠 REAL LIFE EXAMPLE
Imagine a book 📚
Without index:
👉 you read whole book to find a topic
With index:
👉 jump directly to page
So yeah... index = faster search
But here’s where reality ruins your expectations 👇

⚠️ WHEN INDEXING BACKFIRES
❌ 1️⃣ Slower Writes (Biggest Trap)
Every insert/update:
👉 DB also updates index
More indexes = more work
👉 writes become slow
❌ 2️⃣ Extra Storage
Indexes are separate data structures
👉 more disk usage
👉 more memory
❌ 3️⃣ Low Selectivity = Useless Index
If many rows have same value:
👉 DB ignores index
Example:
gender = 'male'
👉 full scan faster than index
❌ 4️⃣ Small Tables Don’t Need Index
Table is tiny:
👉 full scan is already fast
Index adds overhead instead
❌ 5️⃣ Wrong Index = No Benefit
Index on wrong column:
👉 not used
Example:
Filtering by email
Index on name
Congrats... useless 😌
❌ 6️⃣ Too Many Indexes = Chaos
DB has to:
👉 choose best index
👉 maintain all indexes
👉 overall performance drops

🚀 WHEN INDEXING IS GOLD
• large datasets
• frequent reads
• high-selectivity columns (unique values)

🎯 INTERVIEW FLEX
Indexes improve read performance by reducing scan time, but they introduce write overhead, storage cost, and may be ignored by the optimizer if not selective.

🔥 FINAL TRUTH
Index ≠ free performance boost
It’s a trade-off.

⚔️ CAN YOU ANSWER THIS? 🏆
Why does a database sometimes ignore an index even when it exists?

---

<a id="q-540" name="q-540"></a>
### Question 540: Database Indexing In Simple — What is a database index?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/26806766345687521/)* · [⬆ Top](#top)

Database Indexing In Simple

[Audio Transcript]
Interview question. What is a database index? An index is a separate structure that helps the database find rows fast without reading the whole table. Think of the index at the back of a book. You jump straight to the page instead of reading every page. Without an index, finding one email in 10 million users means a full table scan every single row is checked. Most databases use a B tree. It keeps keys sorted in a short wide tree. From the root, you go down to your full levels and land on the row. That is milliseconds instead of seconds. A composite index covers more than one column, like user ID and created at column order matters. If the index holds every column, the query needs, the database never touches the table. That is a covering index. The trade off, every insert and update must also update each index. So writes get slower and indexes use disk and memory. So index the columns you filter, join and sort on. Not every column. Real example, one index on an order's table can take a query from four seconds to five milliseconds. Run explain to check it is used. So the answer is an index is a sorted B tree on chosen columns that makes reads fast at the cost of slower writes and more storage. Save this for your next interview.

---

<a id="q-541" name="q-541"></a>
### Question 541: Question asked during interviews what is n+1 query problem?

> *Source: [Hey Danish](https://www.facebook.com/reel/2099718574750377/)* · [⬆ Top](#top)

[Audio Transcript]
one of the most beautiful question arcs during interview is what is n plus one query problem. So let's understand this in next 60 seconds. Let's assume in your database you have two table one is student table and another table is a course in which student are enrolled. Now you are given a task to fetch all this student along with their course. So to solve this problem, you can run one query which can fetch all this student from the database and along with that you will fetch for every student, you will fetch their course. So if we have three student, you end up executing three queries. So if we see the total queries, we are executing one queries over here and three queries over here. So we are executing four queries and you can see number of student we have is three. So that's why it is called n plus one queries problem. So you can see over here as the number of user in our database is increasing, the number of queries are also increasing. That's the problematic things. So if you have 1000 user in your database, you can end up executing 1000 plus one queries and that's very problematic. So database has to process too many requests and application has to wait for that result which make our API response too slower. To solve this problem, we have two ways. First is we can optimize our existing queries in which we can use join, in which we will just execute one queries and in just one queries, we will able to fetch all this student along with their courses and second is something called batch loading in which we will execute two queries. The first queries will be for the fetching all students. First, in second queries, we will fetch courses of all the student, right? So here you are end up executing two queries which is better than n plus one queries. So follow for more.

---

<a id="q-542" name="q-542"></a>
### Question 542: One of the most important questions asked during interviews is what is ODM and ORM?

> *Source: [Hey Danish](https://www.facebook.com/reel/2246796626102554/)* · [⬆ Top](#top)

[Audio Transcript]
in an interview interviewer can ask you what is ODM and ORM. So let's understand this in next 60 seconds. Let's suppose you are building an application for delivery application something similar to Jammato. So you have the information about the user and their order and their address stored in the database. Now you want to fetch this information using your backend code but here is the problem your your backend code and the database understand two different language and have you ever imagined how how the backend code talks to database without using raw database query that's where ORM and ODM comes into the picture and this problem has been solved by ODM and ORM. ODM and ORM allow backend to talk to database without writing raw database queries. Now as you know we have the relational database in which we have the postgres SQL and MySQL in which in relational the data is being stored in rows and columns and that's where we for the relational database we use ORM which stands for object relationship mapping. Now we have the non-relational database in which data is stored in the queue values pair which is called just on you can see like and for non-relational database we use something called ODM object document mapping. So follow

---

<a id="q-543" name="q-543"></a>
### Question 543: What Should You Check Before Adding a Database Read Replica?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1549090670131841/)* · [⬆ Top](#top)

Adding a read replica can be expensive and premature if the root bottleneck is connection management or uncached reads. Check these steps first:

1. **Check Connection Pooling:** Your database might not be overloaded—your connections might be. Every serverless function opens a brand-new connection, quickly exhausting a database that only supports a small pool (e.g., 50 connections) when hundreds compete. A connection pooler sits between your app and database, delivering the same throughput with fewer connections and no new database infrastructure.
2. **Cache Repeated Queries:** If a dashboard loads the same data for every user, that query does not need to hit the database every time. Caching stores the result so subsequent requests skip the database entirely, eliminating load rather than just reducing it.
3. **Know When Read Replicas Actually Help:** Replicas solve high write volume competing with read traffic, or geographic latency when data needs to sit closer to users. Putting a replica on top of poor connection handling and no caching creates a second database with the exact same problem.

**Key Takeaway:** Fix the foundation—connection pooling and caching—before scaling out with read replicas.

---

<a id="q-544" name="q-544"></a>
### Question 544: When Should You Migrate Your Database vs. Optimize in Place?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1371732991548466/)* · [⬆ Top](#top)

Timing a database migration requires balancing two competing costs:

- **Cost of Staying Too Long:** Once connection limits max out, pricing tiers jump, or needed features are locked behind expensive plans, teams add connection poolers, optimize queries, and cache aggressively. Every workaround adds ongoing engineering-hour overhead—eventually costing more than the migration itself.
- **Cost of Moving Too Early:** Migration involves schema changes, data transfers, updating connection strings across services, reconfiguring ORMs, and testing every query against a new engine. Migrating before hitting a genuine scaling limit wastes weeks solving a problem you do not yet have.

**Three-Question Decision Framework:**
1. **Can your current platform handle 10x your current load with optimizations alone?** If yes, stay and optimize.
2. **Is a required capability architecturally impossible on your current platform?** If yes, migrate—no optimization can fix a missing architectural capability.
3. **Does the cost of ongoing workarounds exceed the cost of migrating?** Compare engineering hours spent on workarounds (hours × rate) against estimated migration cost.

**Key Takeaway:**
Most platforms scale further than expected, so stay until the math justifies moving—then execute the migration decisively with clear milestones, rollback points, and verification checklists, because a slow migration is the most expensive kind.

---

<a id="q-545" name="q-545"></a>
### Question 545: Why do companies archive old data instead of keeping everything in one table?

> *Source: [Cake Port](https://www.facebook.com/reel/1018696440654187/)* · [⬆ Top](#top)

Day 88 / 365 – Backend Interview Series🚀
Q: Why do companies archive old data instead of keeping everything in one table?

What Actually Happens?
As data grows, one table can reach millions or even billions of rows.

Even with indexes, large tables can make:
❌ Queries slower
❌ Indexes larger
❌ Backups take longer
❌ Maintenance more expensive
.
-----
Why Archive Old Data?
1️⃣ Improve Query Performance
Most users access recent data.

Keeping only active records in the main table makes queries much faster.
.
2️⃣ Reduce Database Size
Smaller tables mean:
✔ Smaller indexes
✔ Faster backups
✔ Quicker maintenance
.
3️⃣ Lower Infrastructure Cost
Old data is rarely accessed.

Moving it to archive storage reduces storage and database costs.
.
4️⃣ Meet Business & Compliance Needs
Companies may need to keep historical data for audits, legal requirements, or reporting.

Archiving keeps the data without slowing down day-to-day operations.
.
-----
Production Rule:
Keep active data in the main table.

Move rarely accessed historical data to archive tables or cheaper storage.
.
-----
Interview One-Liner:
Companies archive old data to improve query performance, reduce database size, lower infrastructure costs, and still retain historical data for compliance and reporting.
.
🔁 Follow backendMorphism for Day 89 / 365

---

<a id="q-546" name="q-546"></a>
### Question 546: even when no code changes were made?

> *Source: [DarpanSharma](https://www.facebook.com/reel/810570178782898/)* · [⬆ Top](#top)

🔥 INTERVIEWER
“Why does database performance degrade over time...
even when no code changes were made?”

🧠 BEGINNER EXPLANATION
Imagine a library shelf.
Over time people keep inserting and removing books.
Eventually the shelf becomes messy:
Books squeezed in random spots, gaps everywhere.
Finding a book now takes longer.
Databases face the same problem with data pages and indexes.

⚙️ TECHNICAL BREAKDOWN
Even without code changes, databases constantly experience:
Index fragmentation
Frequent inserts and deletes cause index pages to become scattered across disk.
The database must read more pages to find the same data.
Table bloat
Deleted or updated rows often leave behind unused space inside pages.
Tables become larger than the actual data they hold.
More storage → more disk reads.
Outdated statistics
Query optimizers rely on statistics about data distribution.
As the dataset grows, those stats become inaccurate.
The optimizer may choose poor execution plans.

🚀 PRACTICAL / SYSTEM DESIGN INSIGHT
Production systems prevent this with routine maintenance:
• index rebuilding or reorganization
• vacuum / compaction processes
• statistics updates
Large systems treat databases like living systems that require continuous maintenance.
Ignoring that eventually leads to slow queries and growing latency.

🎯 INTERVIEW FLEX
Database performance degradation over time is commonly caused by index fragmentation, table bloat, and outdated optimizer statistics affecting query execution plans.

🔥 FINAL TRUTH
Your code didn’t get slower.
Your data layout did.

---

<a id="q-547" name="q-547"></a>
### Question 547: Why do databases sometimes ignore an index?

> *Source: [Cake Port](https://www.facebook.com/reel/1005890745385632/)* · [⬆ Top](#top)

Day 100 / 365 – Backend Interview Series🚀
Q: Why do databases sometimes ignore an index?

What Actually Happens?
Having an index doesn't guarantee the database will use it.

The query optimizer always chooses the execution plan with the lowest estimated cost. .

Why Does This Happen?
1️⃣ Too Many Rows Match:
If a query returns a large percentage of the table, scanning the entire table can be faster than using an index.
.
2️⃣ Outdated Statistics:
The optimizer relies on table statistics. If they're stale, it may choose a less efficient execution plan.
.
3️⃣ Low-Selectivity Columns:
Indexes on columns with very few unique values (like status = 'ACTIVE') often provide little benefit.
.
4️⃣ Functions on Indexed Columns:
Using functions like UPPER(name) or YEAR(order_date) can prevent the database from using the index unless a matching functional index exists.

----

Production Rule:
An index improves performance only when it helps the optimizer find a cheaper execution plan.

---

Interview One-Liner:
Databases may ignore an index when a full table scan is estimated to be faster based on factors like data distribution, stale statistics, low selectivity, or query expressions.

🔁 Follow backendMorphism for Day 101 / 365

---

<a id="q-548" name="q-548"></a>
### Question 548: Why do databases use B-Trees instead of Binary Trees for indexes?

> *Source: [Cake Port](https://www.facebook.com/reel/1050793581237683/)* · [⬆ Top](#top)

Day 84 / 365 – Backend Interview Series🚀
Q: Why do databases use B-Trees instead of Binary Trees for indexes?
.
What Actually Happens?
Both Binary Trees and B-Trees help in searching data.

But databases care about something more important: Disk I/O
.
-----
A Binary Tree stores fewer values per node.
So finding data requires traversing many nodes.
More nodes = More disk reads = Slower queries.
.
Example:
Binary Tree
→ Root
→ Left
→ Left
→ Right
→ Data Found
Many levels to traverse.
.
-----
A B-Tree stores many values in a single node.
This makes the tree much shorter.

Fewer levels
→ Fewer disk reads
→ Faster searches ✅
.
-----
Why Databases Prefer B-Trees?
1️⃣ Fewer Disk Reads
B-Trees keep tree height small, reducing I/O operations.
.
2️⃣ Faster Range Queries
Queries like: WHERE id BETWEEN 1000 AND 2000

work efficiently with B-Tree indexes.
.
3️⃣ Better for Large Datasets
Millions of records can be searched with very few node traversals.
.
-----
Production Rule:
Database performance is often limited by disk access, not CPU.
B-Trees are optimized to minimize disk reads.
.
-----
Interview One-Liner:
Databases use B-Trees for indexes because they keep the tree shallow, reducing disk I/O and making searches much faster than Binary Trees.
.
🔁 Follow backendMorphism for Day 85 / 365

---

<a id="q-549" name="q-549"></a>
### Question 549: Why do databases use Write-Ahead Logging WAL before writing data?

> *Source: [Cake Port](https://www.facebook.com/reel/1945792866139828/)* · [⬆ Top](#top)

Day 99 / 365 – Backend Interview Series🚀
Q: Why do databases use Write-Ahead Logging (WAL) before writing data?

What Actually Happens?
Imagine transferring ₹1,000 between two bank accounts.

The database updates one account...

💥 Suddenly, the server crashes.

Without recovery, your data could become inconsistent.

How Does WAL Prevent This?
1️⃣ Write the Change to the Log First:

Before updating the actual data page, the database records the change in the Write-Ahead Log (WAL).
.
2️⃣ Update the Data:
Once the log is safely stored, the database updates the actual data pages.
.
3️⃣ Recover After a Crash:
If the server crashes before the data pages are written, the database replays the WAL during recovery.

Committed changes are restored automatically.
.
4️⃣ Maintain Data Consistency:
WAL ensures committed transactions are not lost and incomplete transactions don't corrupt the database.

---

Production Rule:
Never write data pages before recording the change in the transaction log.

Recovery always starts from the WAL.

---

Interview One-Liner:
Write-Ahead Logging (WAL) records every change before updating the actual data pages, allowing the database to recover committed transactions safely after a crash.

🔁 Follow backendMorphism for Day 100 / 365

---

<a id="q-550" name="q-550"></a>
### Question 550: to OFFSET Pagination aaj bhi exist kyun karti hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1736505090731071/)* · [⬆ Top](#top)

🤯 "Agar Cursor Pagination itni acchi hai... to OFFSET Pagination aaj bhi exist kyun karti hai?" Ye Backend Interview ka ek common question hai, lekin sirf "Cursor fast hai" bolna enough nahi hota. Production me decision sirf performance dekh ke nahi, use case dekh ke liya jata hai. Agar user ko Page Numbers chahiye, jaise Admin Dashboard ya Reports me, to OFFSET Pagination best choice hai. Lekin agar Instagram Feed, LinkedIn, Chat ya Notifications jaisi infinite scrolling use case ho, to Cursor Pagination better choice hai. Aur jab data continuously change ho raha ho, Cursor Pagination duplicate aur missing records avoid karne me help karta hai. Production me best technology nahi hoti... best use case hota hai. 🚀

💬 Comments me batao: Tumhari company me zyada kya use hota hai — OFFSET ya CURSOR?

Keywords: Cursor Pagination, Offset Pagination, Cursor vs Offset, Backend Interview, System Design, API Design, SQL Pagination, Database Optimization, Infinite Scroll, Admin Dashboard, REST API, Backend Development, Software Engineer, Production Systems, Tech Interview.

---

<a id="q-551" name="q-551"></a>
### Question 551: Have you ever wondered why a table can have only ONE Clustered Index but multiple Non-Clustered Indexes?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1566068794995374/)* · [⬆ Top](#top)

In this video, we'll understand this concept using simple diagrams and real examples.

📚 What you'll learn:
What is a Clustered Index?
Why is only ONE Clustered Index allowed?
What is a Non-Clustered Index?
Why can we create multiple Non-Clustered Indexes?
Clustered vs Non-Clustered Index explained visually
SQL Interview Questions & Answers

This is an important topic for Backend Engineers, Software Engineers, and anyone preparing for SQL interviews, System Design interviews, or learning Database Internals.

Daily Backend Concepts
SQL & Database
System Design
Microservices
Redis
Kafka
API Design
Interview Preparation

---

<a id="q-552" name="q-552"></a>
### Question 552: Why is COUNT column slower than COUNT ?

> *Source: [DarpanSharma](https://www.facebook.com/reel/920714213675213/)* · [⬆ Top](#top)

```
Both are counting rows.
So why does one take longer?
Database isn’t dumb.
It’s just doing extra work.

🧠 BEGINNER EXPLANATION (Real Life Analogy)
Imagine a classroom.
You ask:
👉 “How many students are in class?”
Teacher just counts heads. Easy.
Now you ask:
👉 “How many students are wearing glasses?”
Teacher must check each face carefully.
COUNT(*) = Count everyone
COUNT(column) = Check each row first
That checking takes time.

⚙️ TECHNICAL EXPLANATION
COUNT(*) • Counts all rows
• Does NOT check column values
• Can use metadata or optimized execution plan
• Often faster, especially with indexes
COUNT(column) • Counts only NON-NULL values
• Must check each row
• Needs to inspect column data
• More CPU + I/O work
So yes, small difference in syntax.
Big difference in execution.
📦 WHAT DATABASE ACTUALLY DOES
When you run:
SELECT COUNT(*) FROM users;
DB may: • Use index-only scan
• Skip full row fetch
• Optimize internally
But with:
SELECT COUNT(email) FROM users;
DB must: • Read each row
• Check if email IS NOT NULL
• Then increment counter
Extra condition = extra cost.

🚀 WHEN BOTH ARE SAME SPEED
If: • Column is NOT NULL
• Indexed properly
• Query planner optimizes
Then difference may be negligible.
But conceptually, COUNT(*) is simpler work.

🎯 INTERVIEW FLEX LINE
COUNT(*) counts rows directly, while COUNT(column) must evaluate non-null values for that column, which may require additional row inspection and increase execution cost.

🔥 FINAL TRUT
COUNT(*) = Count rows
COUNT(column) = Check + Count
Databases are fast.
But they’re still literal.
Small syntax change.
Different execution path.

📤 Share with someone who thinks they’re the same
Now this is the kind of detail that separates beginners from backend engineers.
```

---

<a id="q-553" name="q-553"></a>
### Question 553: why do real-world systems duplicate data?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1986091969452238/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If redundancy is bad in DBMS... why do real-world systems duplicate data?”

🧠 BEGINNER EXPLANATION
Imagine a school record system.
🔹 Normalized version:
Student table
Course table
Marks table
Everything linked by IDs.
Clean. No repetition.
But to show one student’s full report,
you must combine multiple tables.
Now imagine:
You store student name + course name + marks together in one place.
Data repeats.
But fetching report becomes fast.
That’s denormalization.

⚙️ TECHNICAL BREAKDOWN
🔹 Normalization
• Eliminates redundancy
• Reduces data inconsistency
• Uses joins to retrieve data
• Maintains data integrity
Best for:
• Transaction-heavy systems
• Frequent updates
🔹 Denormalization
• Intentionally duplicates data
• Reduces join operations
• Improves read performance
• Increases storage usage
Best for:
• Read-heavy systems
• Analytics
• High-scale applications

🚀 SYSTEM LEVEL INSIGHT
Trade-off:
Normalization → Write efficiency + Consistency
Denormalization → Read performance + Speed
Large-scale systems often:
• Normalize for writes
• Denormalize for read replicas
• Use materialized views
Because joins become expensive at scale.
No free lunch.
You either pay during write
or during read.

🎯 INTERVIEW FLEX
Normalization minimizes redundancy to preserve data integrity and reduce anomalies, while denormalization strategically duplicates data to optimize read performance and reduce join complexity.
It’s a read-write trade-off decision.

🔥 FINAL TRUTH
Clean data is safe.
Duplicated data is fast.
Scale forces compromises.
Share with someone who thinks redundancy is always bad.

---

<a id="q-554" name="q-554"></a>
### Question 554: So why does performance drop after adding too many indexes?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1437602401391059/)* · [⬆ Top](#top)

Index makes SELECT fast.
Because nothing in engineering is free.

🧠 BEGINNER EXPLANATION (Real-Life Example)
Imagine a book 📖
You add an index page so you can find topics quickly.
Great for reading.
But now imagine:
Every time you add a new paragraph,
You must also update the index page.
More indexes = More updating work.
Database works the same way.

⚙️ WHAT AN INDEX ACTUALLY IS
An index is a separate data structure (usually B-Tree) that:
• Stores column values
• Points to row locations
• Helps database skip full table scans
Faster reads. Yes.
But...

📦 WHAT HAPPENS ON WRITE
When you:
• INSERT
• UPDATE
• DELETE
Database must:
1️⃣ Modify table data
2️⃣ Update every related index
3️⃣ Rebalance B-Tree if needed
More indexes = More extra work per write.
That means:
• Slower inserts
• Slower updates
• Higher disk I/O
• More memory usage

🧠 THE REAL TRADE-OFF
Indexes optimize reads.
But heavy write systems (like logging, analytics, chat apps)
May suffer if you index everything.
Read-heavy system → More indexes help
Write-heavy system → Fewer, smarter indexes
Engineering = balance.

⚠️ WHEN INDEX HURTS
• High insert traffic
• Frequent column updates
• Many composite indexes
• Low-selectivity columns
Not every column deserves an index.

🎯 INTERVIEW FLEX LINE
Indexes improve read performance by reducing scan cost, but they increase write latency because each data modification requires maintaining additional index structures.

🔥 FINAL TRUTH
Indexes make reads faster.
But writes pay the price.
Optimization is not about adding more.
It’s about adding wisely.

📤 Share with someone who adds indexes blindly

---

<a id="q-555" name="q-555"></a>
### Question 555: Why do companies use Read Replicas instead of one powerful database?

> *Source: [Cake Port](https://www.facebook.com/reel/27463874666575758/)* · [⬆ Top](#top)

Day 91 / 365 – Backend Interview Series🚀
Q: Why do companies use Read Replicas instead of one powerful database?

What Actually Happens?
Imagine an e-commerce application.

Thousands of users are:
✔ Browsing products
✔ Searching items
✔ Viewing orders

Most of these operations are READ operations.

If all reads and writes go to the same database, it can become a bottleneck.
.
-----
Why Use Read Replicas?
1️⃣ Distribute Read Traffic
The Primary Database handles all writes.

Read Replicas handle read requests.

This reduces load on the Primary Database.
.
2️⃣ Improve Performance
Multiple replicas can serve read requests in parallel.

More users can be served without slowing down the application.
.
3️⃣ Increase Availability
If one Read Replica goes down, traffic can be redirected to another replica while the Primary Database continues handling writes.
.
4️⃣ Scale Without Upgrading One Server
Instead of buying one bigger and more expensive database server, companies add more Read Replicas as traffic grows.
.
-----
Production Rule:
Use the Primary Database for writes and Read Replicas for read-heavy workloads.

This improves scalability and reduces database load.
.
-----
Interview One-Liner:
Companies use Read Replicas to distribute read traffic, improve performance, increase availability, and scale databases without relying on a single powerful server.
.
🔁 Follow backendMorphism for Day 92 / 365

---

<a id="q-556" name="q-556"></a>
### Question 556: Zero-Downtime Database Schema Migration Practices

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1780963386394170/)* · [⬆ Top](#top)

**The Problem / Risk:**
When modifying a live production database (adding a field, renaming a column, or restructuring table relationships), AI-generated migrations often default to dropping and recreating columns. Against live traffic, this causes customer queries hitting that column to fail or return corrupted results, taking the application offline.

**Solution / Hardening Steps:**
1. **Use Additive, Zero-Downtime Migrations:** Always add before removing. Create the new column, copy the existing data over, switch the application to use the new column, and drop the old column only after verifying everything works.
2. **Write the Rollback Script First:** Author the exact rollback script alongside the migration plan before running anything. If a migration breaks mid-execution, you must be able to reverse it immediately; if it cannot be clearly reversed, it is not ready to run.
3. **Test Against a Current Staging Mirror:** Run the migration first on a staging environment that mirrors your live database's current data shapes—not an outdated snapshot from weeks ago.

**Key Takeaway:** Safe schema evolution requires expand-then-contract steps, a verified rollback script, and staging validation against live-like data shapes before touching production.

---

---

<a id="q-557" name="q-557"></a>
### Question 557: I just built a multiplayer fishing game where the entire back end is Postgres and I mean the entire back......

> *Source: [Arjaythedev](https://www.facebook.com/reel/4498892250360261/)* · [⬆ Top](#top)

**Full Question:** I just built a multiplayer fishing game where the entire back end is Postgres and I mean the entire back... — How does it work and what are the key takeaways?

- I just built a multiplayer fishing game where the entire back end is Postgres and I mean the entire back end when you open the game even the web page comes out of a database table.
- It's called Fishgres and Here's how it works. First I wrote a Postgres extension that starts a small web server written in Rust inside Postgres.
- The server reads that game's HTML and JavaScript out of a table and sends that to your browser. I even keep the HTTPS certificate in a table. Now let's say you cast your line.
- Your browser sends that action over a web socket which is a connection that saves open while you play. The Rust worker then passes that cast to a SQL function which saves the time that your fish is supposed to bite.
- Every 50 milliseconds Postgres basically checks which fish are due to bite. When yours is ready it adds a row to an events table that basically says tell this player they've got to bite.
- The Rust worker sees that row and sends the message back over the same connection. That's what makes the barber move on your screen.
- I low-tested this with 6,000 concurrent simulated players and the median response time was still around 50 milliseconds. If you want to play and see if you can break my server comment fish and I'll send you the link.

---

<a id="q-558" name="q-558"></a>
### Question 558: If your workload is mostly right and your queries are predictable — How does it work and what are the key t...

> *Source: [Arjaythedev](https://www.facebook.com/reel/1444602934477933/)* · [⬆ Top](#top)

**Full Question:** If your workload is mostly right and your queries are predictable — How does it work and what are the key takeaways?

- If you only care about speed and your main access pattern is to get items by a single key, use a key value database. If your data is literally a file like an image, PDF or video, use object storage.
- If your query is fine things that are similar to this, use a vector database. If the relationships between items are the entire product like a social network, use a graph database.
- And for almost anything else, just default to a relational database. And if you want to read more about these, comment DB.

---

<a id="q-559" name="q-559"></a>
### Question 559: I challenge Rust developers to build an API that could support as many users as possible on a $12 server — ...

> *Source: [Arjaythedev](https://www.facebook.com/reel/1099896749329085/)* · [⬆ Top](#top)

**Full Question:** I challenge Rust developers to build an API that could support as many users as possible on a $12 server — How does it work and what are the key takeaways?

- Here's how they did it, and the results were pretty insane. For context, I started off with a pretty basic Rust app using AXAM, which is a popular web framework.
- The application uses SQLite for the database sits behind EngineX and has no crazy tuning. This implementation supported about 14,000 concurrent users.
- The challenge was that developers had to build an app with the exact same functionality, and they weren't allowed to use specific shortcuts like caching responses.
- But beyond that, they could optimize pretty much everything, and the Rust developers went crazy.
- The challenge ended up supporting the most users did not use EngineX, it didn't use a web framework, an asynchronous runtime, or an ORM. Instead, they wrote their own HTTP server on top of something called the IOU ring.
- If you're not familiar, IOU ring is a relatively new Linux interface for asynchronous IOU.
- Instead of making separate system calls for every single read and write, your application can submit operations through shared ring buffers, which process them more efficiently. But this wasn't the only optimization.
- They also used multi-shot except to receive which let it handle multiple incoming network connections.
- Network connection records down to 64 bytes and reused buffers, so handling requests required almost no new memory allocation.
- They grouped SQLite reads in a transaction, batched writes together, and even compiled SQL ite from source to get a few more optimizations in. This let them support 64,000 concurrent users for 5 minutes.
- That's more than 4.5 times my original implementation, with a P99 latency of just over 200 ms, and only 52% CPU utilization.
- I thought that CPU utilization was low, so I looked into it and found out that the implementation wasn't even the bottleneck, the virtual machine was.
- The new virtual user for the test kept a connection open, and Linux's connection tracking table capped out at about 65,000 entries, so when I pushed it to 65,000, the kernel started dropping packets.
- Not because Russ couldn't handle more requests, but because Linux was capping on many connections we could have. Meaning, this implementation could probably handle a lot more users.
- If you want to check out the code, comment Russ, and I'll send over to GitHub.

---

<a id="q-560" name="q-560"></a>
### Question 560: Most people learning data analysis jump straight to tutorials and never build anything real — How does it w...

> *Source: [Arjaythedev](https://www.facebook.com/reel/2163396154603741/)* · [⬆ Top](#top)

**Full Question:** Most people learning data analysis jump straight to tutorials and never build anything real — How does it work and what are the key takeaways?

- These 5 free sites fix that, and every analyst should bookmark them:
- DataXForge: Upload a messy dataset and inspect, clean, and transform it with its built-in data tools. Great for practicing the cleanup work that takes up most of a real analyst’s day.
- Mockaroo: Generates realistic fake data in seconds. Export it as CSV, JSON, or SQL, so you can build portfolio projects without hunting for a dataset.
- Data Viz Project: Browse hundreds of chart types beyond the usual bar and line. Next time you’re stuck on how to show your data, start here.
- Google Dataset Search: Find public datasets on almost any topic. Perfect for practice, case studies, and portfolio projects that stand out.
- SQL Murder Mystery: Solve a fictional murder case using SQL. You practice queries, joins, and filters without it ever feeling like homework.
- Use these together and you can clean data, build projects, pick the right chart, and sharpen your SQL, all for free.
- data analyst tools, free tools for data analysts, how to become a data analyst, data analytics for beginners, data analyst portfolio projects, free datasets for practice, how to clean messy data, learn sql for free, sql practice for beginners, sql joins practice, data visualization ideas, fake data generator, best websites for data analysts, data analyst roadmap, learn data analysis, sql projects for beginners
- I just made my app load 10 times faster. Here's all the changes I made to do it. By the way, this video is made for humans, but send it to your coding agent and it'll speed up your app too.
- For context, when you opened my app, I used to make about 20 sequential network requests that all had to be completed before you would get to the home screen.
- First, we make a request to the server to check if you were logged in. Even if you'd close the app two seconds ago, we would make that request again.
- Then we check if you had an active subscription, load today's question, your XP, your place on the leaderboard and a bunch of other stuff.
- The worst part was that we wouldn't show you anything until all of this was completed. Sometimes you'd even hit a second or third loading screen.
- It wasn't immediately obvious to us that this was a problem because most of our testing was done in our house where we have very fast internet, so all these requests still completed pretty quickly.
- But recently, I tried to test the app on a plane with terrible internet and it was immediately obvious how big of a problem this was. So here's how we fixed it. First, we started trusting what was already on your phone.
- If you were signed in the last time you used the app, we assumed that you're still signed in. Instead of waiting for the server to confirm this, we immediately loaded your account in the background.
- If the server tells us your session is no longer valid, then we sign you out. Second, we started caching the home screen aggressively.
- Every time you use the app, we save a small snapshot of your home screen on your device. This includes things like today's question, your streak, the amount of XP you have, and other information about you.
- The next time you open the app, we can immediately show that saved data from your device instead of making a single request. And because we're only storing a tiny bit of data, we just use iOS user defaults.
- We don't even need a database for this. Third, we made our network request parallel and asynchronous. Instead of waiting for one request to finish before starting the next, we just kick them all off at once.
- Of course, there are some trade-offs here. For example, if your subscription expires, you still might see the home screen for a couple of seconds before being logged out.
- Your stats also might be slightly outdated when you open the app. But the best result is on a slow connection. We went from a 35 second load time down to three. Let me know if you noticed next time you open the app.

---

<a id="q-561" name="q-561"></a>
### Question 561: So if SQLite is that much faster, how come most people still use Postgres in production?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1125907963226658/)* · [⬆ Top](#top)

- follow karo yrr, 500k bus hone hi wale hai🙂🙂
- Michael Jackson podcast, Michael Jackson alive, bakchod podcast
- sarcasm podcast, podcast clip, most Viral podcast, Fake Podcast, podcast fake , podcast reel , fake podcast expose, Abhishek kar podcast, instagrammeme viral bakch*d podcast part-15
- Disclaimer: This video is made for entertainment purposes only and has no connection to real events, people, or situations. It is purely fictional and should not be taken as reality. Viewer discretion is advised.
- #podcast #funny #fakepodcast podcast #viralvideo #podcaster #bakchodi fake podcast
- iOS Postgres so slow compared to SQLite will get into the theory, but first I wanted to actually test it. I built a small Go API on our $12 server, one version with SQLite and one with Postgres.
- I loaded the exact same data into both setups, and I load tests of the application with a standard mix of traffic, 92% reads 8% rights.
- Under this test, Postgres maxed out at about 590 requests per second while SQLite handled over 1200. So why is that?
- Postgres runs as its own database server, completely separate from your application, and it actually creates a separate backend process for every single connection.
- For my Go app needs data, it sends a request over an existing connection to the Postgres process. Process executes the query and sends a result back.
- Even though my database and application are actually running on the same exact machine, all that back and forth introduces a lot of overhead.
- And on a server with just one CPU, these are both competing for the same resources.
- In the actual test, when my server was maxed out, Postgres was using about 60% of the CPU, while my Go application was using about a quarter. SQLite works completely differently.
- Instead of running as a separate database server, SQLite runs as a library inside your application. So when my Go app needs data, it executes the queries directly using the SQLite library which can read and write data.
- Well, if you're running a single server application, you probably could just use SQLite and it would work pretty well. But Postgres has some major advantages for larger systems, the first of which is concurrency.
- Postgres can handle multiple write transactions at the same time while SQLite can only handle one under a standard setup. When I switch to a write heavy mix, SQLite actually performed much worse than Postgres.
- Second is scaling. Multiple application servers can connect to one Postgres server, making it a lot easier for horizontal scalable applications, which are very common.
- Postgres also has built-in replication, which you can combine with some other pre-existing tools to have things like automatic failover.
- You'll also get granular user permissions and a lot of extensions for things like vector search or geospatial data.
- If you found this interesting and want to learn more about the types of trade-offs that software engineers consider every day when building large scale systems, you'll love my app dev max.
- You get daily system design questions, lessons on the basics, gamifications, and leagues where you can compete with people to become better at system design. You can check it out on the app store or Google Play.

---

<a id="q-562" name="q-562"></a>
### Question 562: Is BUN actually faster than Node?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2289696445156993/)* · [⬆ Top](#top)

- I rented a virtual machine with a one-core CPU and two gigs of RAM to find out. We're testing the exact same API on both. The only difference is whether the application ran using BUN or Node.
- To test, I simulated real users and kept adding more and more until the server couldn't keep up.
- The first, they performed almost identically with Node actually performing slightly better at 3,500 users and BUN and only 3,000.
- The main reason for this is because when you use Express with BUN, you're going through BUN's compatibility layer for Node. So we're not taking advantage of BUN's super fast HTTP API.
- But I switched to a lighter framework called Hono. This is a pretty minimal web framework with a lot less overhead than Express. On this test, Node handled 3,500 users where BUN jumped up to 4,000.
- Now to keep things totally fair, I decided to remove the framework entirely. Now we're just using raw HTTP Postgres and EngineX. Node handled 4,000 users and BUN handled 4,500. Not a huge difference at this level.
- At this point, a ton of my CPU was going to running Postgres instead of testing the languages, so I swapped out Postgres for SQLite. Both runtimes got massively faster.
- Node jumped all the way up to 12,000 simulated users and BUN supported 17,000. So BUN's supporting about 40% more users on the same hardware. I wanted to push this even further.
- Request was still running through EngineX, which was slowing us down a tiny bit, so I removed that too. Now it's just HTTP, SQLite, and our JavaScript runtime. This Node hit 18,000 users.
- But BUN hit 26,000, processing over 2,400 requests per second. Even in that load, 95% of BUN's requests came back in under 40 milliseconds. Keep in mind, this was a simple API running on a one-core machine.
- But under this load, BUN was significantly faster than Node given the right condition.

---

<a id="q-563" name="q-563"></a>
### Question 563: What is System Design Cheat Sheet, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1475502901080516/)* · [⬆ Top](#top)

- Something I wish I knew when I started learning system design is that most systems follow the same exact patterns. If you want to scale reads, you can reach for caching, read replicas, or database indexing.
- If you want to scale writes, you can reach for batching, charting, or asynchronous writes. If you need real-time data, think WebSockets, server-cent events, or long polling.
- For long-running processes, you have message queues, worker pools, and workflow engines. For failures and reliability, you want retries with back-off, idempotency, circuit breakers, and self-healing.
- And if you need to separate reads and writes, you can apply a CQRS pattern. If you want to learn this stuff in practice every single day, you can do it on my app dev max.

---

<a id="q-564" name="q-564"></a>
### Question 564: Master SQL. Crack Any Interview. — What is it for?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1768526411193481/)* · [⬆ Top](#top)

- If you’re serious about becoming a Data Analyst, SQL is non-negotiable.
- Follow this 30-day SQL Data Analyst playlist — learning everything step-by-step and sharing it with you.
- #SQL #DataAnalyst #SQLInterview #DataAnalytics #DataAnalystJourney LearnSQL TechCareer DataAnalyticsCareer
- new HTTP method dropped. Why? What is it for? It's called Query, and it's for when you want to send a larger, complex API request to a server to get data. Instead, you just do that with a post request.
- Yeah, that's what a lot of people do right now, but it doesn't really make sense because a post request isn't always read only.
- When you see a query request, you immediately know it's guaranteed to be read only, item potent, and it should be cacheable. Okay, so it's basically a get request. Get requests just put all the parameters in the URL.
- For longer or complex queries, this gets really annoying. URLs have practical length limits, and this becomes impossible to read at some point. Okay, so it's a get request with the request body.
- Yeah, pretty much, but I think we'll still see people using post and get as this is brand new and isn't widely adopted across the industry yet.

---

<a id="q-565" name="q-565"></a>
### Question 565: How do databases get information so quickly?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2264484811045640/)* · [⬆ Top](#top)

- What makes databases so fast?
- Many many things but one of them is B-trees.
- Most databases can sort and search data extremely quickly using something called a B-tree. You mean a binary search tree? Oh, a B-tree is different.
- It's still a tree structure, but each node can hold multiple sorted values and point to many different children, not just two. Okay, and why is that actually better?
- Because a B-tree lets us have multiple values per node, it ends up being a lot shorter than a binary search tree. So we don't have to make nearly as many traversals to actually find the values we're looking for.
- But for something like a range query, wouldn't we still have to go up and down a couple times to get all the information? Database is solved for that by using a slight optimization called the B-plus tree.
- The actual values are always stored in the leaf nodes and we have pointers between each node.
- So if we wanted to do something like at every number between five and 100, well, we started five and all we have to do is continue following these pointers through the B-tree through this data, which is already in sorted order until we got to 100.

---

<a id="q-566" name="q-566"></a>
### Question 566: Okay, and how would you store all that information?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1550392516797739/)* · [⬆ Top](#top)

- For today's software engineering interview, design a marketplace like Airbnb. I'm going to boil this down to a simple app where users can create accounts, create listings, book listings, and browse listings.
- We're going to be running a simple Node.js API server on the backend, which can support all of those functions.
- I'll store information about the listing, like total occupancy, location, and amenities inside an RDS table and we'll store things like photos and videos about the listing in S3. How do users search through listings?
- I don't think we need full text search here as people usually want to go to a location and then just filter on different properties.
- So I'm just going to make sure that our database has indexing on properties that people want to filter on. Things like the price per night, the number of bedrooms, and the amenities.
- I'll add a geospatial index on location so users can easily search for properties in a specific area. How does that work? One way to do it is by chunking up the world into smaller and smaller segments.
- For example, if we just store the latitude and longitude and you had to search the distance to every property in Airbnb, this would be very expensive.
- Now, with geospatial indexing, we can know that a property is within this segment and within this segment, we can know that it is within this sub-segment of that segment, which lets us instantly cross off huge parts of the map and lets you quickly search one area.
- How do you learn all this stuff? I practice system design every single day on the daily dev. Link in the description.

---

<a id="q-567" name="q-567"></a>
### Question 567: For example, how long is the database query taking?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1504362934702340/)* · [⬆ Top](#top)

- For today's software engineering interview, explain how you debug a slow API request. If our API was slow, I would probably just add more servers on the back end to handle requests.
- I would look at how long it's taking our server and match with everything else. Do we have indices in place? And how long are third party API requests taking?
- I would set up comprehensive logging and per request tracing to find out exactly what the problem is.
- Then I would do things like adding database indices, adding caching between the server and the database, and moving slower things out of the request path so users don't have to wait for those longer running jobs.
- How do you get so good at system design? I just practice every single day on the daily dev.
- You get a new system design question every single day, plus lessons which walk you through the basics and progress tracking to see as you get better over time. Comment dev for the link.

---

<a id="q-568" name="q-568"></a>
### Question 568: Okay, and what happens when we add another node?

> *Source: [Arjaythedev](https://www.facebook.com/reel/970205259195612/)* · [⬆ Top](#top)

- For today's software engineering interview, explain how you'd scale a database. I would split the data in our database across multiple machines using a technique called sharding.
- Each one of these machines will hold some of the data in our database and we can just pick that by hashing their user ID and assigning accordingly.
- If we need to scale even more, we can just rehash by the new number of machines.
- All right, this will work, but increasing or decreasing nodes is hugely expensive with this method as we're gonna have to move a bunch of data around when everything gets rehashed.
- I would first look at our access patterns to assign a shard key. User ID is not always the best one. Then I would assign data to different shards using something called consistent hashing.
- We start by hashing the shard key, but instead of that being it, now we take that value and put it on a circle like this, then we assign that data to the next node moving in a clockwise direction.
- Then if we wanna add a remove a node, not all users are affected. It's a much cheaper operation to scale up or down.
- Okay, this seems close, but I'm not sure that data is going to be distributed evenly across every single node.
- I would also use sharding plus consistent hashing to scale out our databases, but I would add something called virtual nodes on my circle here.
- Instead of just representing each database with one line, we'll have one line plus multiple other lines, which are virtual representations of it.
- This will give us a much more even distribution across our circle, and it makes it a lot easier to distribute traffic if one of our nodes goes down for some reason.

---

<a id="q-569" name="q-569"></a>
### Question 569: Are you sure storing the files themselves in a relational database like Postgres is the best approach?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1287286780224857/)* · [⬆ Top](#top)

- File Upload Service System Design.
- Yes I designed a Google service on AWS. Could do the same thing with the Google equivalent.
- If you want to learn how to design production grade systems, check out The Daily Dev on the App Store.
- For today's software engineering interview, design a file upload service like Google Drive. Okay, that's easy. I would just use a server and a database.
- A user passes a file plus their user ID to my database so I can validate them. Then we extract some metadata about their file and store it all in our database to retrieve easily later. All right, that's a good point.
- How about this? We store information about the file in Postgres so we can easily query through things like how many files does one user have in one of the names of those files, but we store the files themselves in S3.
- This is much better for storing larger objects like files. So the entire file is going to be passing through your APIs and servers on every request. Can you think of a more efficient way to do that? That's a good point.
- Instead of having files pass through our server, we'll use S3 directly. When they want to upload something, we'll first generate a pre-signed upload URL in S3.
- Then we'll give that URL back to the user and they upload the file directly to that URL so their file never actually goes through our servers. Okay, that looks pretty good. How about for downloads?
- Downloads will work almost the same exact way. When they want to get a file, we'll first look in the Postgres table, check the metadata. Then we'll get the file ID for where that file is stored in S3.
- We'll generate a pre-signed URL, then we'll return that URL to the user and they download it directly from S3. So the files will never pass through our server.

---

<a id="q-570" name="q-570"></a>
### Question 570: Okay, and how do they get to that long URL using the short URL?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1147273561799606/)* · [⬆ Top](#top)

- For today's software engineering interview, please design a URL shortener, like tiny URL. Okay, let's start with the API design.
- For the create endpoint, they're just going to pass in the long URL that they want to shorten, and we'll return a response code to a one created with the shortened URL that we've generated.
- For our get endpoint, it's pretty simple. They'll just pass in the short URL, and we'll return a 301 response code with the long URL that they originally gave us. A 301 response code is a permanent redirection.
- The browser will know to cache this, so the next time a user tries to visit the short URL, it will immediately go to the long URL without making this request to our server, saving us a lot of requests.
- And what database are you going to be using? Each entry in our database is super small, just the short URL and the long URL.
- We don't need to do any analytics or joins, and we care a lot about having low latency, so I think we can use a no-sickle database like DynamoDB. You go a little deeper into how the database will be set up.
- Our most common access pattern is get some long URL given some short URL, so our partition key is going to be the short URL.
- The short URL will be up to eight characters in length, and it will be randomly generated base 62 string. This gives us 218 trillion options, give or take. And what if traffic was not evenly distributed across URLs?
- We can roughly use the 80-20 rule to say that 20% of our URLs are going to be getting 80% of the traffic, so we can introduce a cache here following a least recently used policy to cache some of our most popular URLs.

---

<a id="q-571" name="q-571"></a>
### Question 571: How does your database recover from failures?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2418146508693348/)* · [⬆ Top](#top)

- Database backups usually evolve in 3 stages:
- 1. Periodic backups
- Taking a full copy of the database on a schedule, like once a day or once a week. Simple, but you can lose everything that changed after the last backup.
- 2. Differential backups
- Backing up only the data that changed since the last full backup. This saves time and storage while giving you more frequent recovery points.
- Write-ahead logging records changes before they are applied to the database. With point-in-time recovery, you can restore a base backup, replay the logs, and recover to a specific moment before something went wrong.
- I would just dump the entire contents of our database to object storage once per week and duplicate it to a second region in case this region goes down.
- If it fails at any point during the week, well, we can just restore it to that week's backup. I would back up the database once a day, but I would also take a differential backup every hour.
- Only storing the difference between what's in our current backup and now, then if we have to recover it, we don't have to keep making backups, which takes a lot of storage, and we can just combine the base backup plus the difference to construct the database.
- I'm going to give us minute by minute point in time recovery using something called right ahead logging.
- When a right request comes in from our server, instead of immediately writing to the database, we'll first write to a log where we store exactly what's going to be changed in the database in the transaction.
- Once that's complete, we'll write to the database and, of course, we'll also be taking periodic base backups.
- That way, we can use the base backup and replay the transactions that are in our log to restore to any point in time.

---

<a id="q-572" name="q-572"></a>
### Question 572: What would you do to mitigate this problem?

> *Source: [Arjaythedev](https://www.facebook.com/reel/937687045478176/)* · [⬆ Top](#top)

- I spent years as a Senior Data Engineer at Microsoft.
- If I had to learn Databricks again, I’d do it in one strict order.
- Most people dive into Spark or Delta tables first.
- Then Unity Catalog, Jobs and CI/CD arrive and nothing makes sense together.
- This is the Databricks Data Engineer Associate roadmap
- exactly as I’d follow it today 👇
- Week 1: Python + SQL
- → The foundation for everything that follows
- Week 2: Spark + PySpark
- → DataFrames, joins, shuffle tuning, and how to read the Spark UI
- Week 3: Delta Lake + Medallion
- → Bronze, silver and gold tables, plus gold objects like materialized views
- Week 4: Ingestion
- → Auto Loader, COPY INTO, and Lakeflow Connect
- Week 5: Unity Catalog
- → GRANT, REVOKE, DENY, row filters, column masks, and ABAC
- Week 6: Pipelines + Jobs
- → Declarative Pipelines, retries, branching, and triggers
- Week 7: Ship it
- → Bundles, CI/CD, debugging a failed run, then mock exams
- Seven weeks, four areas: compute, storage, governance and software engineering.
- Stick to the order, build while you learn, and practise with the mock exams.
- That’s the path to becoming a Databricks Certified Data Engineer Associate.
- For today's system design interview, please explain the celebrity problem. Let's say I run a social media app like Instagram.
- The average user probably has a couple hundred followers and they get maybe a hundred likes per post. To that end, my system is designed to support this average use case.
- I'm using a no-sequel database where we're partitioned by a user ID and this pretty much evenly distributes my traffic. Now here's the celebrity problem. Let's say a celebrity like Taylor Swift wants to join my app.
- As soon as she joins all these users want to follow her, they want to see her post in real time and they want to like her post. Well, my database is built for relatively even traffic.
- So suddenly this partition is now serving 95% of the traffic on my app, which quickly degrades the performance for these users. Makes sense.
- This problem can manifest in a lot of places but today I'll focus on the database. The first thing we could do to improve performance is introduce caching.
- What we need to do is reduce the load on the database here so this partition isn't getting hit so hard.
- So we introduce a cache before the database so our horizontally scalable stateless servers will hit the cache instead of the database.
- Okay, that helps with reads but what about the case where a bunch of users want to like a post at the same time?
- Each partition in a no-sequel database like DynamoDB can usually handle a certain amount of reads and writes.
- So we can break up Taylor Swift's content into various posts or we can even break up her posts into multiple partitions so that each partition can serve a given amount of reads and writes which will increase the total amount of writes we can serve at any given time.
- But this does mean we have to handle more complex business logic within our servers to understand where data actually is.

---

<a id="q-573" name="q-573"></a>
### Question 573: Want to master Microsoft Office and essential productivity tools without spending money on expensive courses?

> *Source: [Arjaythedev](https://www.facebook.com/reel/916197244220706/)* · [⬆ Top](#top)

- Want to master Microsoft Office and essential productivity tools without spending money on expensive courses? Here’s your chance! 💻
- I’ve curated videos that will help you learn these 6 important Microsoft tools from scratch:
- 1. MS Excel – Data management, formulas, functions and spreadsheets.
- 2. MS PowerPoint – Professional presentations and slide designing.
- 3. MS Word – Document creation and formatting.
- 4. MS Power BI – Data analysis, visualization and interactive dashboards.
- 5. MS Access – Database management and organization.
- 6. MS OneNote – Digital note-taking and productivity.
- Whether you’re a student, working professional, job seeker or someone looking to upgrade your skills, these tools can make a real difference in your career.
- 📤 Share it with someone who wants to upgrade their skills for free!
- #MicrosoftOffice #MSOffice #MicrosoftExcel #MSExcel #PowerPoint PowerBI MSAccess OneNote MicrosoftWord FreeCourses LearnForFree ComputerSkills DigitalSkills CareerGrowth ProductivityTools ExcelForBeginners

---

<a id="q-574" name="q-574"></a>
### Question 574: How will you deal with your database?

> *Source: [Arjaythedev](https://www.facebook.com/reel/917160300803410/)* · [⬆ Top](#top)

- First of all, you have to do data. I will take some time in this area to see how to do it. Moreover, I will not be able to do it without knowing it.
- Data queries tell us, but it is easy to write a query that gets data, but it is very enough. If there is a query in the query, it is bound. We have access pattern of data based on the database.
- I will write the data in the database if I am able to do it in the next month. If you consider the code of my Index or even if you have a table, you should definitely try to use it.
- If you set the database in an index, it is bound to be a query. Data based servers are in a hash relative of a heap. If you do this in the next month, it is bound to be caching and done. It is a fudge search post-crisp.
- If we do this in a fudge, the ELAST EC-20 will have some technical issues. Let's follow the system design process.

---

<a id="q-575" name="q-575"></a>
### Question 575: Okay, but what if I want the users to get all the data at once?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1282704703678153/)* · [⬆ Top](#top)

- System Design Interview: Handle large API responses.
- Send me questions you’ve gotten on interviews and I will do my best to get through them.
- In this case, pagination, compression, streaming (not covered), and async + S3 are good options.
- For today's software engineering interview, explain how you'd handle an API that needs to return large amounts of data at once. First thing I do is implement pagination so we don't have to send all the data back at once.
- You explain exactly how it works. Pagination is just breaking up the data into multiple chunks and only giving chunks back to the client one at a time as they request them. Google search does this.
- When you search something, it can't possibly return all the results on the internet, so it only returns one page. If you click the second page, it gets the second page of results.
- The second thing we could try is compressing the data. This is like when a file is too large to send over email and you make a zip file instead, then send that over. We're doing the same thing, but within our server.
- Makes sense. One of the compressed file is too big. We could use the third-party service to deal with it.
- When somebody makes a request for the data, we'll fetch the data from our database, then send it over to some service like S3, which is made for sharing large files.
- Once we're done processing, we can send them a URL where they can directly download the file from S3 instead of us having to manage it.

---

<a id="q-576" name="q-576"></a>
### Question 576: System design patterns you need to know — How does it work and what are the key takeaways?

> *Source: [Arjaythedev](https://www.facebook.com/reel/707926272172267/)* · [⬆ Top](#top)

- Scale reads → caching, read replicas, indexing
- Scale writes → sharding, batching, async writes
- Real-time data → WebSockets, SSE, long polling
- Long-running work → queues, workers, workflows
- Reliability → retries, idempotency, circuit breakers
- Separate reads & writes → CQRS
- Once you know these patterns, you’ll see them everywhere.
- Something I wish I knew when I started learning system design is that most systems follow the same exact patterns.
- For example, if you want to scale reads, you can usually reach for caching, read replicas, or database indexing. If you want to scale writes, you can reach for sharding, batching, or asynchronous writes.
- If you need real-time data, web sockets, server-cent events, and long polling. For long running processes, message queues, worker pools, and workflow engines.
- For failures and reliability, make sure you have retries with back-off, idempotency, self-healing, and circuit breakers. If you need to separate reads and writes, you can reach for CQRS.
- If you go back and watch my videos, you'll see these patterns pop up over and over again. Follow so you don't miss them next time.

---

<a id="q-577" name="q-577"></a>
### Question 577: You want to run this every time somebody uploads a post?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1772963323369256/)* · [⬆ Top](#top)

- System Design: Duplicate Post Preventer
- This is a classic and how a lot of real world systems solve this problem.
- For today's software engineering interview, design a system to flag duplicate posts on Instagram. Okay, we'll start with something pretty simple.
- Whenever a user makes a post, we'll compute the hash of that post using MD5 and store it in a key value database.
- Then whenever another post is made, we'll first check if the hash of that post already exists within our key value database.
- This is a quick operation and if it already exists, it's highly highly likely that image is an exact duplicate, so we can flag this post as a duplicate unblocked from going to the app.
- Okay, this will work well for exact duplicates, but what if somebody makes a small change like adding their own watermark to a post and re-uploading it. Instead of hashing, we can use a vector database.
- Whenever a post comes in, we'll generate a vector embedding for it and sort in our vector database. All other posts will be run through the same thing and we can look for similar posts.
- Vector databases will help us catch things like slight differences, either a watermark or brightness change. This should be caught. Generating embedding is expensive. That's true. It is a lot more expensive.
- How about this? We'll allow every post to go straight to the app, but once it starts getting some traction, let's just say 5,000 views, then we can run it through the embedding model asynchronously.
- Check the vector database for duplicates and take it down if it seems like a duplicate post of something else that already exists.

---

<a id="q-578" name="q-578"></a>
### Question 578: How do I improve AI systems over time?

> *Source: [Arjaythedev](https://www.facebook.com/reel/836104679003911/)* · [⬆ Top](#top)

- How AI Systems improve over time
- Graphics are from Lenny’s newsletter.
- Disclaimer: this is not an ad, but it is the company I work for. I found this lecture very useful, so I’m sharing it here. Be on the looking for a system design lecture from me soon!
- Let's first look at how normal applications improve over time. We use a process called CI-CD, or continuous integration and continuous deployment.
- You code up new features, build them, test them, and then we deploy them to our users. And we continue this process as our project improves over the years. Okay, and why would this be any different for an AI application?
- Here's the difference. In history of software, 99% of applications have been deterministic. The same menus, buttons, and options appear on every website. And we can test how a user interacts with those components.
- Now that we have AI, websites are now non-deterministic. People can interact with our large language model in natural language.
- And the large language model can do whatever it needs to do to access our web server's databases or external APIs as needed. Okay, so then what replaces CI-CD?
- For a large language model based system, we do something called continuous calibration. The beginning is the same. We create the application, but then instead of running unit tests, we define eVals.
- And what exactly are eVals? eVals is similar to a unit test, but it deals with ambiguity and it works for large language model based applications.
- For example, we could measure how often a user query is correctly routed to the correct sub agent to handle that query. All right, and then what? Next, we deploy.
- And once everything is live, we run the eVals on real customer traffic to measure how well the system is performing with different types of queries.
- Once we've analyzed the behavior and spotted patterns, we come back to the drawing board where we can iterate on our system, create new eVals and deploy again. Is there any way I can get a longer explanation on this?
- You can watch the full lecture on this directly from the people who invented the system completely free. Comment, Maven, and I'll send the link.

---

<a id="q-579" name="q-579"></a>
### Question 579: Okay, but what if there's a retry from the client due to a network issue or them refreshing the page manually?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1145087163957879/)* · [⬆ Top](#top)

- Prevent Duplicate Payments: Idempotency
- This is a classic question, and one I made a video on a while back. Addressing some of the common comments here with a stand alone video.
- (APIs system design idempotency computer science software engineering what is idempotency)
- For today's software engineering interview, explain how you'd prevent duplicate payments on a checkout screen.
- Simple, when somebody clicks the checkout button, we'll just disable that button on the front end so they can't click it again. This way, there can be no duplicate payments. Okay, we can do something on the server side.
- When a checkout session is initiated, we'll generate an idempotency key. Then we'll pass that along with every payment request all the way to Stripe.
- This way, it'll be able to use this key to detect if a payment has already been completed or not. Okay, what if we wanted to do this ourselves? We'll store the key and the status in our database.
- When a new request comes in with an idempotency key, we can check first if it's in our database. If it is in the database and the request is processing, failed or completed, we'll just return that value.
- If it's not completed, we'll make a write to our database and then pass that forward to our payments processor, Stripe. Great, now can you walk me through how this all works in the system? Here's the full workflow.
- I use our presses the checkout button. It makes a payment call with the idempotency key to our server. Then we write to an asset compliant database like Postgres that we've started the checkout process.
- After that, we can make a request to Stripe with the idempotency key to initiate the payment.
- Once it's complete, Stripe will notify our server via webbook and we can rewrite the status of the payment as complete to our database.

---

<a id="q-580" name="q-580"></a>
### Question 580: So, what should you do when your RSUs actually vests?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1572952217201665/)* · [⬆ Top](#top)

- Big Tech Comp Explained
- This is a standard offer, the parts of it, and how to handle stock. It’s worth mentioning that your stock typically increases over time which helps your comp as you get more years. Not financial advice.
- When you get your first offer from a big tech company, it'll probably look something like this. There are three major categories. Your base salary, your sign on bonus, and your stocks, or your restricted stock units.
- Now, here's the catch. You don't get all that stock right away, and most companies have something called a vesting schedule that determines how you get it. At Amazon, for example, it's 5, 15, 40, 40.
- Meaning in your first year, you'll only get 5% of that stock that was granted to you in your offer. Early on, most of your pay is cash.
- Salary and sign on bonus, but as you get more senior, more and more of your pay becomes stock. For principal engineers and directors, the majority of your pay will actually be coming from stock. Here's the rule of thumb.
- If that company stock was instead given to you as cash, would you take it and buy stock in your company at that exact moment? If the answer's no, then you should sell all of your RSUs every time you get them.
- RSUs are already taxed as income, so holding onto them doesn't give you any additional tax benefits. You can sell, buy an index fund, like the SMP 500 and diversify your portfolio.
- And your future competition is so closely tied to the performance of your company. Anyways, if you want that exposure to your company, well, you already have it through the rest of your comp.

---

[⬅ Prev: Page 5](01-system-design-distributed-architecture-p5.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 7 ➡](02-databases-sql-nosql-query-optimization-p2.md)
