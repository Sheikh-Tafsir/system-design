<a id="top"></a>
# 1. System Design & Distributed Architecture (Part 1 of 5)

[⬅ Prev: ⚙️ Part 2 Security](../part-2-backend/05-cyber-and-application-security.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 2 ➡](01-system-design-distributed-architecture-p2.md)

- **Page:** 1 of 33 | **Questions:** `Q1–Q100` (100 Q&As)
- **Topic Parts:** **Part 1 (`Q1–100`)** · [Part 2 (`Q101–200`)](01-system-design-distributed-architecture-p2.md) · [Part 3 (`Q201–300`)](01-system-design-distributed-architecture-p3.md) · [Part 4 (`Q301–400`)](01-system-design-distributed-architecture-p4.md) · [Part 5 (`Q401–480`)](01-system-design-distributed-architecture-p5.md)

<details>
<summary><strong>📑 Questions on This Page (Q1–Q100)</strong> — click to expand jump links</summary>

1. [Question 1: ACID vs Eventual Consistency — Which one should you choose?](#q-1)
2. [Question 2: As an Engineering Leader, would you approve a complete rewrite?](#q-2)
3. [Question 3: Architecture of a HIPAA/PIPEDA-Compliant Multi-Tenant Healthcare System](#q-3)
4. [Question 4: If an interviewer asks you, what do availability, scalability and consistency mean?](#q-4)
5. [Question 5: Want to become a better Backend Engineer?](#q-5)
6. [Question 6: Avoiding the Scaling Cliff: Indexing, Caching, Queues, Load Tests](#q-6)
7. [Question 7: What is CAP Theorem?](#q-7)
8. [Question 8: As an Engineering Leader, how would you make the architecture decision?](#q-8)
9. [Question 9: Ab batao — production system mein L4 choose karoge ya L7?](#q-9)
10. [Question 10: 2PC or Saga—which one would you choose?](#q-10)
11. [Question 11: Which pricing model fits a SaaS product, and how do you architect usage tracking?](#q-11)
12. [Question 12: How to manage distributed transactions in microservices?](#q-12)
13. [Question 13: A production server's clock suddenly becomes 5 minutes ahead. What problems could this cause in a distribut...](#q-13)
14. [Question 14: Why do Microservices projects fail?](#q-14)
15. [Question 15: Two users. One document. Same millisecond. 🌍 — whose edit actually wins?](#q-15)
16. [Question 16: WHAT MOST PEOPLE DO — Why does this exist?](#q-16)
17. [Question 17: 10 SYSTEM DESIGN CONCEPTS — ⚔️ CAN YOU ANSWER THIS?](#q-17)
18. [Question 18: Should all microservices share one database?](#q-18)
19. [Question 19: As an Engineering Leader, what would you do?](#q-19)
20. [Question 20: How do you decouple an app from third-party API failures?](#q-20)
21. [Question 21: How would you design a global API rate-limiting system for millions of users?](#q-21)
22. [Question 22: How would you design a notification system capable of sending 10 million notifications per day?](#q-22)
23. [Question 23: How would you design the upload system so large files don’t overload your backend?](#q-23)
24. [Question 24: How would you design a real-time collaborative application like Google Docs, where multiple users edit the ...](#q-24)
25. [Question 25: Design a real-time leaderboard system like Dream11, BGMI, or LeetCode for 1 crore players.](#q-25)
26. [Question 26: How would you design a distributed job scheduler that executes millions of scheduled tasks reliably?](#q-26)
27. [Question 27: ❓ How would you design a system that allows users to upload a 20 GB video without restarting the upload whe...](#q-27)
28. [Question 28: How would you design a URL shortening service like Bitly that handles millions of requests per day?](#q-28)
29. [Question 29: How would you design a tamper-resistant audit trail for a banking application?](#q-29)
30. [Question 30: Designing Account Deletion Pipelines and GDPR Compliance](#q-30)
31. [Question 31: Interviewers want to know: 👉 Can your system survive partial outages?](#q-31)
32. [Question 32: How would you design a data pipeline that processes billions of records without overwhelming downstream sys...](#q-32)
33. [Question 33: How would you design a system that supports millions of users searching billions of records with low latency?](#q-33)
34. [Question 34: Your API works for 1000 users but crashes at 1,00,000 users. What first check?](#q-34)
35. [Question 35: ​In System Design, a crash at 10x scale almost always points to a downstream bottleneck the load balancer c...](#q-35)
36. [Question 36: 99.9 aur 99.99 mein kitna farak hai?](#q-36)
37. [Question 37: Payment Gateway vs Payment Processor — What’s the Difference?](#q-37)
38. [Question 38: Which algorithm would you use: Token Bucket or Sliding Window?](#q-38)
39. [Question 39: How would you handle distributed transactions across multiple microservices without using a traditional dat...](#q-39)
40. [Question 40: Engineering Data Privacy and Account Deletion Beyond a Single Database Row](#q-40)
41. [Question 41: Can you apply it in real scenarios?](#q-41)
42. [Question 42: As an Engineering Leader, how would you decide whether this architecture is justified?](#q-42)
43. [Question 43: HOW CAN BOTH MICROSERVICES BE RIGHT?](#q-43)
44. [Question 44: What happens when your database goes down, but your application is still receiving thousands of requests pe...](#q-44)
45. [Question 45: How do you prevent your application from failing?](#q-45)
46. [Question 46: Coldplay concert. 1 ticket left. 50,000 users click BOOK at the same second. How does system handle it?](#q-46)
47. [Question 47: Can your backend handle more requests than your database can process?](#q-47)
48. [Question 48: During a flash sale, thousands of users try to pay at the same time. — What Actually Happens?](#q-48)
49. [Question 49: When servers are overloaded, why doesn’t WhatsApp just crash instead of slowing down message delivery?](#q-49)
50. [Question 50: What happens when your application suddenly starts getting more users and more traffic?](#q-50)
51. [Question 51: Hardening an AI-Built Internal Tool into a Multi-Tenant SaaS](#q-51)
52. [Question 52: How does Amazon know your delivery date before the order is shipped?](#q-52)
53. [Question 53: So the interviewer will ask you, how can your iPhone be found when it is lost, switched off the network and...](#q-53)
54. [Question 54: How does Gmail Undo Send actually work?](#q-54)
55. [Question 55: The answer isn’t traffic cameras... it’s YOU. 👀📍 — Did you know this?](#q-55)
56. [Question 56: How does Google Maps navigate even without internet? 🤔](#q-56)
57. [Question 57: but how does Instagram actually know to hide their content from you everywhere?](#q-57)
58. [Question 58: Ever wondered how Instagram handles millions of users at the same time?](#q-58)
59. [Question 59: How does a Load Balancer know that a backend server is unhealthy?](#q-59)
60. [Question 60: how do you deliver it to 50 companies without rebuilding it every time?](#q-60)
61. [Question 61: EP84 — How Does Netflix Route Global Traffic?](#q-61)
62. [Question 62: How does one server handle thousands of users at the same time?](#q-62)
63. [Question 63: Your service request failed — Now what should the system do?](#q-63)
64. [Question 64: What happens when a transaction flows across multiple microservices?](#q-64)
65. [Question 65: Which Rate Limiting Algorithm do you prefer for APIs?](#q-65)
66. [Question 66: How does Spotify keep music playing without internet?](#q-66)
67. [Question 67: Do you start drawing Load Balancer, Redis, Kafka and Database immediately?](#q-67)
68. [Question 68: How do you handle concurrency in a distributed system?](#q-68)
69. [Question 69: How would you handle partial failure in distributed systems?](#q-69)
70. [Question 70: Traffic spikes 10x suddenly. How do you handle it?](#q-70)
71. [Question 71: How do you make APIs fault tolerant?](#q-71)
72. [Question 72: But how does it actually track millions of requests?](#q-72)
73. [Question 73: How have other people saved this number?](#q-73)
74. [Question 74: Why does an Uber driver standing right next to you not get your booking?](#q-74)
75. [Question 75: You book an Uber/Ola, but thousands of drivers are nearby. How does the system decide which driver gets you...](#q-75)
76. [Question 76: What happens when you make a UPI payment?](#q-76)
77. [Question 77: When a WhatsApp message arrives, how does the system deliver both the push notification and the actual mess...](#q-77)
78. [Question 78: 📩 Ever wondered how WhatsApp delivers a message the moment someone comes online?](#q-78)
79. [Question 79: You send a WhatsApp message while your phone has no internet. Where does the message go, and how is it deli...](#q-79)
80. [Question 80: How does YouTube resume video from the exact same timestamp across devices?](#q-80)
81. [Question 81: So the interview will ask you, how does Zumato let you claim in order that someone else just cancelled?](#q-81)
82. [Question 82: 💬 Interview Follow-up: Which component would become the bottleneck as traffic grows to 1 billion users?](#q-82)
83. [Question 83: how do distributed systems decide which node becomes the leader?](#q-83)
84. [Question 84: Which architectural level would you evaluate first, and why?](#q-84)
85. [Question 85: Why does your neighbor shouts six before you even see it on your screen?](#q-85)
86. [Question 86: What happens if your Load Balancer itself goes down?](#q-86)
87. [Question 87: Load Balancer aur Reverse Proxy same hain?](#q-87)
88. [Question 88: Layer 11: Load Balancing and Scaling Bottlenecks at 100 Users](#q-88)
89. [Question 89: What would you do as an Engineering Leader?](#q-89)
90. [Question 90: Microservices adopt kiye... — ya microservices?](#q-90)
91. [Question 91: As an Engineering Leader, how would you approach the migration?](#q-91)
92. [Question 92: How to Migrate Off a SaaS Stack Using Parallel V1/V2 Execution](#q-92)
93. [Question 93: 1️⃣ Rate Limiting First Line of Defense — Attack vector DDoS?](#q-93)
94. [Question 94: Monolith vs. Microservices Architecture](#q-94)
95. [Question 95: WHAT MOST PEOPLE THINK — ⚔️ CAN YOU ANSWER THIS?](#q-95)
96. [Question 96: Multi-Tenant Isolation: Custom Schema Extensions, Compute, and Migrations](#q-96)
97. [Question 97: As an Engineering Leader, how would you design the architecture to prevent one service failure from becomin...](#q-97)
98. [Question 98: As an Engineering Leader, how would you prevent overselling while maintaining high throughput?](#q-98)
99. [Question 99: How would you prevent one customer from consuming all resources in a multi-tenant SaaS platform?](#q-99)
100. [Question 100: How would you prevent this race condition?](#q-100)

</details>

---

<a id="q-1" name="q-1"></a>
### Question 1: ACID vs Eventual Consistency — Which one should you choose?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1541721704417361/)* · [⬆ Top](#top)

🚨 Microservices Interview #21

👉 ACID vs Eventual Consistency — Which one should you choose?

Many engineers assume ACID transactions should work across all microservices.

❌ In reality, distributed ACID transactions don’t scale well and create tight coupling between services.

Modern microservices rely on Eventual Consistency using patterns like Saga and asynchronous events. Each service owns its own data, making the system more scalable, resilient, and easier to evolve.

💡 Great architects know when to prioritize consistency and when to prioritize scalability.

---

<a id="q-2" name="q-2"></a>
### Question 2: As an Engineering Leader, would you approve a complete rewrite?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1630708838408827/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your company has a critical backend platform used by millions of users. The system works today, but traffic is growing 5× every year. The team wants to redesign the entire platform now because they are worried about future scalability.

As an Engineering Leader, would you approve a complete rewrite? Why or why not?

💡 Answer

I wouldn’t approve a rewrite based only on projected growth. I’d first identify where scalability will actually become a constraint.

I would analyze:

- Current traffic and growth patterns
- Latency and throughput bottlenecks
- Database capacity
- Service dependencies
- Operational limits
- Cost of scaling the existing architecture
- Business timeline and migration risk

Then I’d create a target architecture and migrate incrementally.

**Flow:** `Current Platform → Measure Bottlenecks → Identify Scalability Risks → Target Architecture → Incremental Migration → Measure Again`

For example, if the database is the bottleneck, I may introduce caching, read replicas, partitioning, or data-model changes rather than rewriting the entire application.

🎯 Leadership Insight

A strong engineering leader doesn’t optimize for the architecture that might be needed five years from now.

The goal is to build an architecture that can evolve safely as the business and traffic grow.

👉 Key concept:
Measure → Identify Bottlenecks → Evolve Incrementally → Avoid Unnecessary Rewrites

---

<a id="q-3" name="q-3"></a>
### Question 3: Architecture of a HIPAA/PIPEDA-Compliant Multi-Tenant Healthcare System

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2293098297761410/)* · [⬆ Top](#top)

**Architecture & Compliance Overview:**
A production hospital management system built using AI-directed engineering demonstrates the core technical and compliance controls required for handling real patient data:

- **Database-Level Multi-Tenant Isolation:** Built on **PostgreSQL** using **Row-Level Security (RLS)** so every tenant's data is isolated directly at the database layer rather than relying solely on application-level checks.
- **Role-Based Access Control (5 Permission Levels):** Segmented access across **super admin**, **organization admin**, **staff**, **medical team**, and **patient portal** roles.
- **Authentication & Integrations:** Enforces **two-factor authentication (2FA)** via SMS and authenticator apps, integrates ePrescriptions through **Surescripts**, and uses **Better Stack** for real-time error tracking.
- **Compliant Hosting:** Hosted on **Liquid Web** with **HIPAA** and **PIPEDA** compliance and a signed **Business Associate Agreement (BAA)**.

**Key Takeaway:** Production healthcare applications require database-enforced tenant isolation (PostgreSQL RLS), granular RBAC, 2FA, real-time error monitoring, and compliant infrastructure backed by a signed BAA.

---

<a id="q-4" name="q-4"></a>
### Question 4: If an interviewer asks you, what do availability, scalability and consistency mean?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/40487040510887168/)* · [⬆ Top](#top)

3 IMP Concepts Of Systems Designe

[Audio Transcript]
If an interviewer asks you, what do availability, scalability and consistency mean? And you say, the system should be fast and reliable. They will know you just memorized it. Availability means your system answers every request even when a server dies. You run copies of your service behind a load balancer. If one server crashes, the others keep serving. It is measured in 9.99% means under an hour of downtime in a year. Scalability means handling more load by adding resources. Scale up with a bigger machine or scale out by adding more machines. Consistency means every user sees the same. Latest data, no matter which server they hit. Update your profile photo and your friend should not see the old one from another server. Here is the main point. Adding servers gives you scale and availability, but keeping every copy in sync gets harder. When the network breaks, you pick. Stay available with stale data or stay consistent and reject some requests. Payments pick consistency so should feed speak availability. See you in the next one.

---

<a id="q-5" name="q-5"></a>
### Question 5: Want to become a better Backend Engineer?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1738479417222739/)* · [⬆ Top](#top)

Start with these free resources.

1. Advanced Backend + AI Full Course
Learn Docker, Redis, AWS, Microservices and AI integration.

2. Complete Backend Engineer Mind Map
Understand the complete backend ecosystem and how different technologies fit together.

3. API Design and Architecture
Learn REST, GraphQL, gRPC, SOAP and WebSockets.

4. Backend from First Principles
Understand HTTP, routing, middleware, authentication, caching and databases.

---

<a id="q-6" name="q-6"></a>
### Question 6: Avoiding the Scaling Cliff: Indexing, Caching, Queues, Load Tests

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1743327746652929/)* · [⬆ Top](#top)

**The Problem / Risk:**
AI-generated code is often optimized to work in small tests rather than at scale—running fine for 10 users, slowing at 100, and crashing at 1,000:
- **Slow unindexed queries:** A database query taking 50 ms on 100 rows can degrade to 30 seconds on 100,000 rows.
- **Page-load API overload:** Firing API calls on every page load triggers a death spiral at 1,000 users.

**Solution / Hardening Steps:**
1. **Proper indexing and targeted queries:** Add database indexes and write targeted queries rather than selecting everything so query latency stays bounded as data grows.
2. **Caching strategy:** Compute expensive results once, cache them, and serve them fast instead of recomputing them repeatedly.
3. **Async background processing:** Queue heavy tasks (such as sending emails or generating reports) for background execution instead of making users wait synchronously.
4. **Pre-launch load testing:** Simulate real traffic before launch to find scaling bottlenecks before users do.

**Key Takeaway:**
Production readiness requires database indexing, caching, asynchronous queues, and load testing—not just functional happy-path code.

---

<a id="q-7" name="q-7"></a>
### Question 7: What is CAP Theorem?

> *Source: [Cake Port](https://www.facebook.com/reel/4178106992502387/)* · [⬆ Top](#top)

Day 38 / 365 – Backend Interview🚀
Q: What is CAP Theorem?
.
👉Most developers say:
"Any system can be consistent, available AND partition tolerant" 🤔
.
👉Here's the real trade-off
-----
🔁 What is CAP Theorem?
👉In a distributed system you can only guarantee 2 out of 3:
.
C→Consistency
Every node returns the SAME latest data
.
A→Availability
System always responds — no downtime
.
P→Partition Tolerance
System keeps working even if network between nodes fails
-----
⚠️ The Hard Reality
👉Network failures WILL happen in any distributed system
👉So Partition Tolerance (P) is non-negotiable
.
👉This means you must choose between:
✔ CP (Consistency + Partition Tolerance)
✔ AP (Availability + Partition Tolerance)
.
🔥 All 3 Combinations
.
🟦 CP System (Consistency + Partition Tolerance)
→Always returns correct data
→May reject requests during network partition
→Correctness over availability
.
✔ Real systems: HBase, ZooKeeper, MongoDB (default config)
✔ Use case: Banking 💳 — wrong balance = never acceptable
.
🟩 AP System (Availability + Partition Tolerance)
→Always responds — never rejects
→May return slightly stale data during partition
→Availability over correctness
.
✔ Real systems: Cassandra, DynamoDB, CouchDB
✔ Use case: Social media feeds 📱 — stale likes = acceptable
.
🟨 CA System (Consistency + Availability)
→Consistent AND always available
→BUT cannot handle network partition
→Only possible in single-node systems
.
✔ Real systems: PostgreSQL, MySQL (single node)
❌ Not realistic for distributed systems
-----
🎯 Key Point
👉P is mandatory → choose CP or AP
👉CP = correct data, possible downtime
👉AP = always up, possible stale data
👉No right answer — depends on your system's requirement
-----
💡 Think like this 🌉
👉Two bank branches connected by a bridge
❌ Bridge breaks (network partition)
.
👉CP choice:
→Stop all transactions until bridge fixed
→No wrong balance ✅
.
👉AP choice:
→Both branches keep working independently
→Balances may differ temporarily ⚠️
.
👉Banking = always CP
👉Your Instagram feed = AP is fine ✅
-----

---

<a id="q-8" name="q-8"></a>
### Question 8: As an Engineering Leader, how would you make the architecture decision?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1609754060828281/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your company is launching a new product, and two engineering teams propose completely different architectures. Both solutions can meet the functional requirements, but one is simpler and faster to deliver, while the other is more scalable but significantly more complex.

As an Engineering Leader, how would you make the architecture decision?

💡 Answer

I would avoid choosing based on personal preference or which team has the stronger opinion. I’d make the decision using business requirements, engineering constraints, and measurable trade-offs.

1️⃣ Clarify the requirements

Identify:

- Expected traffic and growth
- Availability requirements
- Latency targets
- Data consistency needs
- Security/compliance requirements
- Team expertise
- Delivery timeline

2️⃣ Compare the trade-offs

**Flow:** `Requirements → Architecture Options → Cost | Complexity | Scalability | Reliability → Decision → Measure & Revisit`

3️⃣ Avoid premature scalability

If the expected workload doesn’t justify distributed complexity, start with the simpler architecture and design clear boundaries that allow future evolution.

4️⃣ Document the decision

Create an Architecture Decision Record (ADR) covering the context, alternatives, decision, trade-offs, and consequences.

🎯 Leadership-Level Insight

A strong engineering leader doesn’t ask:

“Which architecture is technically superior?”

Instead:

“Which architecture provides the required business outcome with an acceptable level of complexity, cost, and risk?”

👉 Key concept:
Architecture Decision = Requirements + Trade-offs + Risk + Business Context

---

<a id="q-9" name="q-9"></a>
### Question 9: Ab batao — production system mein L4 choose karoge ya L7?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1079026831764189/)* · [⬆ Top](#top)

Aaj bhi bahut saare engineers L4 aur L7 Load Balancer mein confuse ho jaate hain. 🤔

But interview mein iska answer simple hai — bas samjho ki dono OSI ki kaunsi layer pe kaam karte hain.

🔵 L4 → Transport Layer
• IP + Port
• TCP / UDP
• Connection-level routing

🟢 L7 → Application Layer
• HTTP / HTTPS
• URL, Headers, Cookies, Host
• Application-aware routing

Real-world example:

/users → User Service
/orders → Order Service

🎯 Interview takeaway:

L4 → IP/Port-based routing
L7 → Application-aware routing

Ab batao — production system mein L4 choose karoge ya L7? 👇

Episode 79 | System Design Interview Series

---

<a id="q-10" name="q-10"></a>
### Question 10: 2PC or Saga—which one would you choose?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1183023020654953/)* · [⬆ Top](#top)

One of the toughest Microservices interview questions:
2PC (Two-Phase Commit) provides strong consistency but introduces blocking, coordination overhead, and...

---

<a id="q-11" name="q-11"></a>
### Question 11: Which pricing model fits a SaaS product, and how do you architect usage tracking?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2244119946325827/)* · [⬆ Top](#top)

Choosing a SaaS pricing structure requires aligning your billing metric with customer value and building usage tracking directly into your data architecture from day one.

1. **Correlate the Pricing Metric to Customer Value:** Pick a metric that scales with customer success to keep churn low:
   - **Time saved:** Charge **per user** (more users equals more time saved).
   - **Data processed:** Charge **per unit processed** (more data equals more value).
   - **Output generated:** Charge **per generation** (more output equals higher ROI).

2. **Abstract Complexity with a Credit System:** Instead of changing your pricing tiers when underlying costs shift, sell a monthly credit allowance (e.g., 1,000 credits/month) and assign credit weights per action:
   - API call: `1 credit`
   - Document export: `5 credits`
   - AI generation: `10 credits`
   - Report credit consumption via an API using **Stripe Billing's** native metered usage reporting so Stripe handles invoicing automatically.

3. **Build an Event-Stream Usage Table:** Record every billable action as a dedicated event (`User X performed action Y at timestamp Z`) in a single dedicated database table. Both your billing system and analytics system should read from this table as a single source of truth—do not try to reconstruct billing data from application logs later.

**Key Takeaway:** Align your pricing metric with customer ROI, decouple action costs using credits with Stripe metered billing, and persist billable events in a dedicated table from day one.

---

<a id="q-12" name="q-12"></a>
### Question 12: How to manage distributed transactions in microservices?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/883294788152534/)* · [⬆ Top](#top)

Choreography vs Orchestration Saga 🤔

Both approaches solve the same problem:

How to manage distributed transactions in microservices?

But they work differently.

📩 Choreography Saga:

No central controller.

Services publish events and other services react.

Example:

**Flow:** `Order Created Event → Payment Service → Inventory Service`

Best for:
✔ Simple workflows
✔ Event-driven architecture
✔ Loosely coupled services

🧠 Orchestration Saga:

A central orchestrator controls the workflow.

It decides:
What happens next?
What happens if something fails?

Best for:
✔ Complex business workflows
✔ Better visibility
✔ Easier debugging

Remember:

System Design is not about finding the perfect solution.

It's about understanding tradeoffs 🚀

In this System Design episode, we cover:

• Saga Pattern
• Choreography vs Orchestration
• Distributed Transactions
• Microservices Communication
• Event Driven Architecture
• Backend System Design

Topics:
System Design, Microservices Architecture, Saga Pattern, Distributed Systems, Backend Engineering, Software Architecture, High Level Design, HLD Interview Preparation

---

<a id="q-13" name="q-13"></a>
### Question 13: A production server's clock suddenly becomes 5 minutes ahead. What problems could this cause in a distribut...

> *Source: [Cake Port](https://www.facebook.com/reel/1590110089247320/)* · [⬆ Top](#top)

**Full Question:** A production server's clock suddenly becomes 5 minutes ahead. What problems could this cause in a distributed system?

Day 123 / 365 – Backend Interview Series🚀
Q: A production server's clock suddenly becomes 5 minutes ahead. What problems could this cause in a distributed system?
.
What Actually Happens?
In a distributed system, different servers depend on timestamps to make decisions. If one server's clock jumps 5 minutes ahead, time-based logic can start behaving incorrectly.
.
❌ Timestamps can appear out of order.
❌ Authentication tokens may be rejected or accepted incorrectly.
❌ Scheduled jobs can run at the wrong time.
❌ Cache expiry and TTL-based logic can behave unexpectedly.
❌ Logs from different servers can become difficult to correlate.
.
What Problems Could It Cause?
1️⃣ JWT / Authentication Issues
↳ Tokens use timestamps such as iat, nbf, and exp. Clock skew can make a valid token appear expired or not-yet-valid.
.
2️⃣ Distributed Locks
↳ Time-based lock expiration can become unreliable if services use unsynchronized clocks.
.
3️⃣ Scheduled Jobs
↳ Cron jobs or application schedulers may execute early, late, or unexpectedly.
.
4️⃣ Cache & TTL
↳ Time-sensitive expiration logic can produce unexpected results when clocks disagree.
.
5️⃣ Logs & Tracing
↳ Events from different servers can appear in the wrong order, making production debugging much harder.
.
6️⃣ Database / Event Ordering
↳ If application logic relies on application timestamps to determine which event happened first, clock differences can produce incorrect ordering.
.
----
How Would You Prevent It?
1️⃣ Synchronize clocks using NTP/chrony.
.
2️⃣ Monitor clock drift and alert when it exceeds an acceptable threshold.
.
3️⃣ Don't rely on local wall-clock time for critical distributed coordination.
↳ Prefer database ordering, monotonic clocks, or coordination mechanisms designed for distributed systems where appropriate.
.
4️⃣ Allow reasonable clock skew in authentication systems instead of assuming every machine has perfectly identical time.
.
---
Production Rule:
In distributed systems, time is a dependency — clock drift can become a production bug.
.
---
Interview One-Liner:
A clock that's 5 minutes ahead can break token validation, schedu

---

<a id="q-14" name="q-14"></a>
### Question 14: Why do Microservices projects fail?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1599206334961966/)* · [⬆ Top](#top)

One of the most practical Microservices interview questions:
It's rarely because of Java or Spring Boot.
The common reasons are:
• Poor service boundaries • Too...

---

<a id="q-15" name="q-15"></a>
### Question 15: Two users. One document. Same millisecond. 🌍 — whose edit actually wins?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1446487470654468/)* · [⬆ Top](#top)

Two users. One document. Same millisecond. 🌍⚡

So... whose edit actually wins?

It’s usually not decided by who is physically closer to the server or simply by whose clock says “first.”

Collaborative editors use systems for concurrency control and conflict resolution. When two edits arrive at nearly the same time, the backend assigns an order to operations/events and applies rules to determine how the changes should be merged.

Modern collaborative systems may use techniques like Operational Transformation (OT) or Conflict-free Replicated Data Types (CRDTs) to keep multiple users’ documents synchronized—even when they’re thousands of miles apart.

So the real question isn’t:
“Who clicked first?” 👀

It’s:
“How does a distributed system decide the order of simultaneous changes?”

SEO keywords: distributed systems, concurrency control, conflict resolution, collaborative editing, real-time collaboration, CRDT, Operational Transformation, distributed databases, backend engineering, system design, software engineering, Google Docs architecture

---

<a id="q-16" name="q-16"></a>
### Question 16: WHAT MOST PEOPLE DO — Why does this exist?

> *Source: [DarpanSharma](https://www.facebook.com/reel/4526881347548979/)* · [⬆ Top](#top)

❌ WHAT MOST PEOPLE DO
They memorize terms.
But when asked:
“Why does this exist?”
“When would you use it?”
They freeze.

🧠 YOU SHOULD BE ABLE TO EXPLAIN
• Stateless vs Stateful
• REST API design
• Caching basics
• Cache invalidation
• Rate limiting
• Load balancing
• Horizontal vs Vertical scaling
• Database indexing
• SQL vs NoSQL
• Transactions (ACID)
• Sharding vs Replication
• Read vs Write heavy systems
• Message queues
• Async processing
• API latency causes
• N+1 query problem
• Connection pooling
• Pagination strategies
• Authentication vs Authorization
• JWT vs Session

{ If you're not following me, you'll miss simplest explanation of all these concepts & whole backend series }🚀

🚀 WHY THIS MATTERS
Backend interviews are not about definitions.
They’re about:
• thinking clearly
• explaining simply
• understanding trade-offs
If you can explain these well, you’re already ahead of most candidates.

🔥 FINAL TRUTH
You don’t need to know everything.
But if you can’t explain the basics clearly...
you’re not ready yet.

---

<a id="q-17" name="q-17"></a>
### Question 17: 10 SYSTEM DESIGN CONCEPTS — ⚔️ CAN YOU ANSWER THIS?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1660165981974107/)* · [⬆ Top](#top)

🚀 10 SYSTEM DESIGN CONCEPTS
🔥 1️⃣ Load Balancing Strategies
Not just round robin
👉 least connections, consistent hashing

⚙️ 2️⃣ Horizontal vs Vertical Scaling
When scaling up fails... and scaling out works

🧠 3️⃣ Caching Layers
CDN vs app cache vs DB cache
👉 where each actually fits

🚀 4️⃣ Database Indexing Strategy
Indexes help... until they don’t

🔐 5️⃣ Rate Limiting
Protect system from abuse
👉 token bucket, sliding window

⚡ 6️⃣ Asynchronous Processing
Queues, background jobs
👉 why sync kills performance

🧩 7️⃣ Pagination (Offset vs Cursor)
Offset breaks at scale
👉 cursor is safer

🔥 8️⃣ Data Partitioning (Sharding)
Split data without breaking queries

🧠 9️⃣ Consistency vs Availability (CAP)
You always compromise something

⚙️ 🔟 Idempotency
Why retries can break your system

🎯 IMPORTANT
I’ll be breaking down each of these concepts in upcoming posts
with real-world examples — so stay connected 🔥

🔥 FINAL TRUTH
System design is not about drawing boxes.
It’s about:
👉 knowing why each box exists

⚔️ CAN YOU ANSWER THIS? 🏆
You’re designing a system for millions of users...
what would you optimize first — latency, scalability, or consistency... and why?

---

<a id="q-18" name="q-18"></a>
### Question 18: Should all microservices share one database?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1013661084364732/)* · [⬆ Top](#top)

One of the most frequently asked Microservices interview questions:
The recommended approach is Database per Service.
Each microservice owns its own...

---

<a id="q-19" name="q-19"></a>
### Question 19: As an Engineering Leader, what would you do?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/961137970405586/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your engineering organization has grown from 2 teams to 8 teams, and now multiple teams are building services that depend on each other. Releases are becoming slower, teams frequently block each other, and engineers are debating whether every problem should be solved with a new microservice.

As an Engineering Leader, what would you do?

💡 Answer

I would not start by introducing more technology. I’d first identify the organizational and architectural bottlenecks.

1️⃣ Define clear service ownership

Each service should have a clearly accountable team responsible for its API, reliability, deployment, and operational health.

2️⃣ Establish architecture principles

Define when to use:

- Microservices
- Modular monoliths
- Synchronous APIs
- Asynchronous events
- Shared platforms

Avoid creating microservices simply because they are technically possible.

3️⃣ Reduce team coupling

Use well-defined APIs, event contracts, backward compatibility, and independent deployment boundaries.

**Flow:** `Teams → Clear Ownership → Stable Contracts → Independent Delivery → Scalable Architecture`

4️⃣ Measure engineering outcomes

Track lead time, deployment frequency, change failure rate, MTTR, availability, and dependency bottlenecks rather than measuring teams by lines of code or number of services created.

🎯 Leadership-Level Insight

A strong engineering leader should think beyond:

“How do I design this service?”

and ask:

“How do I design the architecture, ownership model, and engineering processes so 8 teams can deliver independently at scale?”

👉 Key concept:
Architecture scalability = Technology + Team Topology + Ownership + Engineering Governance

---

<a id="q-20" name="q-20"></a>
### Question 20: How do you decouple an app from third-party API failures?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1722520405767028/)* · [⬆ Top](#top)

Relying directly on external APIs leaves an application vulnerable to breaking changes, rate limits, or discontinued free tiers. You can protect your architecture with three practices:

1. **Abstract your API calls:** Never scatter direct third-party calls (such as OpenAI requests) throughout your application code. Wrap each integration in a single function and file as one source of truth so breaking API changes only require updating one place instead of dozens.
2. **Build a graceful fallback:** Plan for upstream downtime by returning a cached response, queuing requests for retry, or displaying a clear fallback message (e.g., "back in 60 seconds") rather than crashing to a blank screen.
3. **Own your data layer:** Treat third-party APIs as rentals and your database as ownership. Persist a copy of all critical business and customer data in a database you control so a third-party shutdown does not wipe out your data.

**Key Takeaway:**
Centralize external integrations, degrade gracefully during outages, and keep authoritative copies of critical data in your own database.

---

<a id="q-21" name="q-21"></a>
### Question 21: How would you design a global API rate-limiting system for millions of users?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1716943439761701/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a global API rate-limiting system for millions of users?

🎯 Scenario: Your Java-based API platform serves customers across multiple regions. A few users generate thousands of requests per second, affecting API availability for everyone else.

💡 How would you solve this?

1️⃣ Rate-Limiting Strategy: Choose Token Bucket or Sliding Window based on traffic patterns and business requirements.

2️⃣ Distributed Counters: Use Redis or another shared coordination mechanism to maintain limits across application instances.

3️⃣ User-Level Limits: Apply different quotas based on API keys, tenants, subscription plans, or endpoint sensitivity.

4️⃣ Distributed Architecture: Consider regional rate limiting with carefully defined global quotas to reduce latency.

5️⃣ Graceful Handling: Return HTTP 429 with a Retry-After header when limits are exceeded.

🏗️ Architecture Flow:

Client → API Gateway → Rate Limiter → Backend Services

🎯 Leadership Insight: Rate limiting is not just about blocking traffic. It protects platform stability while ensuring fair access for legitimate users.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Your API runs on 10 instances. Each instance independently allows 100 requests per minute per user.

What is the user’s potential total limit?

A) 100 requests
B) 500 requests
C) 1,000 requests
D) 10,000 requests

---

<a id="q-22" name="q-22"></a>
### Question 22: How would you design a notification system capable of sending 10 million notifications per day?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1312536297618082/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a notification system capable of sending 10 million notifications per day?

🎯 Scenario: Your banking application sends transaction alerts, OTPs, payment reminders, and promotional notifications. During peak hours, millions of requests arrive simultaneously. Some notifications are delayed, duplicated, or lost.

💡 How would you design it?

1️⃣ Asynchronous Processing: Use Kafka or RabbitMQ to decouple notification requests from delivery.

2️⃣ Priority Queues: Process OTPs and critical transaction alerts ahead of promotional messages.

3️⃣ Retry Mechanism: Retry temporary failures with exponential backoff and route permanently failing messages to a Dead Letter Queue.

4️⃣ Idempotency: Prevent duplicate notifications using unique event identifiers.

5️⃣ Horizontal Scaling: Scale notification workers based on queue lag and processing capacity.

🏗️ Architecture:

Notification API → Message Broker → Priority Queues → Workers → SMS / Email / Push

🎯 Leadership Insight: A notification system is not just about sending messages. It must guarantee controlled delivery, prioritization, scalability, and observability.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Your notification queue has 1 million pending messages. Suddenly, an OTP request arrives. What would you do?

A) Process messages strictly FIFO
B) Create priority-based processing
C) Increase all worker threads
D) Drop promotional notifications randomly

---

<a id="q-23" name="q-23"></a>
### Question 23: How would you design the upload system so large files don’t overload your backend?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1763917771399410/)* · [⬆ Top](#top)

🔥 Scenario-Based Backend Interview Question

Interviewer:
Your application allows users to upload profile images. Suddenly, one user uploads a 500 MB file, causing high memory usage and slowing down your API servers.

How would you design the upload system so large files don’t overload your backend?

💡 Answer: Direct-to-Object-Storage Upload

Don’t send the entire file through your application server.

Instead, generate a pre-signed URL and let the client upload directly to object storage such as S3.

**Flow:** `Client → Backend → Generate Pre-Signed URL → Client → Object Storage → Upload Complete → Backend stores file metadata`

✅ Why this works

- Backend doesn’t handle the file bytes.
- Large uploads don’t consume application-server memory.
- Object storage handles scalable file transfer.
- You can enforce file-size and content-type limits.
- Uploads can support resumable/multipart uploads for very large files.

🎯 Interview Tip

Avoid saying “increase the server memory.”

The better architectural answer is:

👉 Move large binary data away from application servers and let specialized storage handle it.

Key concept:
Pre-signed URL → Direct Upload → Object Storage → Metadata

---

<a id="q-24" name="q-24"></a>
### Question 24: How would you design a real-time collaborative application like Google Docs, where multiple users edit the ...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1104782945664537/)* · [⬆ Top](#top)

**Full Question:** How would you design a real-time collaborative application like Google Docs, where multiple users edit the same document simultaneously?

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a real-time collaborative application like Google Docs, where multiple users edit the same document simultaneously?

🎯 Scenario: Your Java-based platform allows thousands of users to collaborate on shared documents. Two users update the same paragraph at the same time. How would you prevent lost updates and maintain consistency?

💡 How would you solve this?

1️⃣ Real-Time Communication: Use WebSockets to push document changes instantly.

2️⃣ Conflict Resolution: Apply Operational Transformation (OT) or Conflict-Free Replicated Data Types (CRDTs) to merge concurrent edits.

3️⃣ Version Management: Maintain document versions and change history.

4️⃣ Persistence: Save updates asynchronously while ensuring changes are not lost.

5️⃣ Scalability: Distribute active document sessions across servers and use a shared event or messaging layer.

🏗️ Architecture Flow:

Client → WebSocket Server → Conflict Resolution Engine → Event Stream → Document Storage

🎯 Leadership Insight: Real-time collaboration is not just about broadcasting updates. It requires concurrency control, conflict resolution, and a consistent user experience.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Two users edit the same sentence simultaneously. Which approach would you choose?

A) Last write wins
B) Database row locking
C) Operational Transformation (OT) or CRDT
D) Reject the second user’s update

Bonus question: Would you choose OT or CRDT for a globally distributed collaborative editor? Why?

---

<a id="q-25" name="q-25"></a>
### Question 25: Design a real-time leaderboard system like Dream11, BGMI, or LeetCode for 1 crore players.

> *Source: [Cake Port](https://www.facebook.com/reel/2282508538819666/)* · [⬆ Top](#top)

Day 56 / 365 – Backend Interview Series🚀
Q: Design a real-time leaderboard system like Dream11, BGMI, or LeetCode for 1 crore players.
.
👉 Most developers say:
"Store scores in DB → ORDER BY score DESC" 🤔
.
💀 1 crore rows.
Sorting every second.
Database dead instantly🙂
.
----
🔁 Real Problem
👉 Leaderboard needs:
✔ Real-time score updates
✔ Instant rank lookup
✔ Millions of concurrent players ⚡
.
❌ SQL sorting every second = too slow
👉 O(n log n) sorting on 1 crore rows 💀
.
----
⚡ Real Solution = Redis Sorted Set (ZSET) 🔥
.
👉 Redis automatically keeps scores sorted
👉 Perfect for leaderboards ✅
.
Example:
ZADD leaderboard 1500 user1
ZADD leaderboard 1200 user2
ZADD leaderboard 900 user3
.
👉 Get top 10 players instantly: ZREVRANGE leaderboard 0 9
.
👉 Get player's rank: ZREVRANK leaderboard user1
.
✔ No manual sorting needed
✔ Fast score update → O(log n)
✔ Fast rank lookup → O(log n) ⚡
.
----
📦 Real Architecture
Score Update
→ Kafka Queue
→ Score Service
→ Redis ZSET (ranking)
→ DB (history/persistence)
→ API response ⚡
.
👉 Redis = speed layer
👉 DB = source of truth
.
----
⚠️ Senior Problem: Same Score Tie 🔥
👉 Two players score 1500.
Who ranks higher? 🤔
.
✅ Usually:
✔ Earlier achiever wins
✔ Timestamp used as tie-breaker
.
----
⚠️ Production Challenges
👉 1 crore users = memory pressure 💀
.
✅ Real systems do:
✔ Top players cached in Redis
✔ Sharding by region/game
✔ Async score processing via Kafka
.
----
🎯 Key Point
❌ SQL ORDER BY every second = dead system
✅ Redis ZSET = real-time leaderboard ⚡
.
----
💡 Think like this 🏆
👉 School topper board
✔ Marks added
✔ Board auto-sorts instantly
✔ Topper visible immediately ✅
.
👉 Redis leaderboard works exactly the same way

---

<a id="q-26" name="q-26"></a>
### Question 26: How would you design a distributed job scheduler that executes millions of scheduled tasks reliably?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/970967522294904/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a distributed job scheduler that executes millions of scheduled tasks reliably?

🎯 Scenario: Your Java platform runs millions of scheduled jobs across multiple microservice instances. During deployment, two instances execute the same job, while some other jobs are missed entirely.

💡 How would you solve this?

1️⃣ Centralized Job Store: Maintain job metadata, execution status, and next execution time in a shared database.

2️⃣ Distributed Locking: Ensure only one worker claims a particular job execution at a time.

3️⃣ Reliable Job Execution: Use job states such as PENDING, RUNNING, COMPLETED, and FAILED.

4️⃣ Retry & Recovery: Retry transient failures and recover jobs abandoned by crashed workers.

5️⃣ Idempotency: Ensure repeated execution does not create duplicate business effects.

🏗️ Architecture Flow:

Scheduler → Job Store → Worker Pool → Job Execution → Status Update

🎯 Leadership Insight: Distributed scheduling is not just about triggering jobs. It requires coordination, fault tolerance, observability, and safe recovery.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Two scheduler instances pick up the same job at exactly the same time. Which mechanism would you use?

A) Java synchronized keyword
B) Distributed lock with atomic job claiming
C) Increase the scheduler thread pool
D) Add a longer cron interval

Bonus: What happens if a worker acquires the lock, starts execution, and crashes before releasing it?

---

<a id="q-27" name="q-27"></a>
### Question 27: ❓ How would you design a system that allows users to upload a 20 GB video without restarting the upload whe...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1115852894097642/)* · [⬆ Top](#top)

**Full Question:** ❓ How would you design a system that allows users to upload a 20 GB video without restarting the upload when the network fails at 99%?

🚀 INTERVIEW QUESTION #66

❓ How would you design a system that allows users to upload a 20 GB video without restarting the upload when the network fails at 99%?

💡 ANSWER:

The key is Resumable & Chunked Uploads.

Instead of uploading the entire 20 GB file as one request:

1️⃣ Split the video into chunks
The client divides the file into smaller chunks, for example 5–100 MB each.

2️⃣ Create an Upload Session
The server generates a unique uploadId and tracks the upload progress.

3️⃣ Upload chunks independently
Each chunk is uploaded separately and associated with the uploadId and chunk number.

4️⃣ Persist upload state
The server maintains metadata such as:

uploadId → uploaded chunks → next expected chunk

5️⃣ Network failure? Resume!
If the connection fails at 99%, the client queries the server for the successfully uploaded chunks and sends only the missing chunk(s).

6️⃣ Use Object Storage
Chunks can be stored using multipart/resumable upload capabilities of object storage such as S3.

7️⃣ Finalize the upload
Once all chunks arrive, the backend validates them and completes the multipart upload.

🔥 The important interview point:

Never make a 20 GB upload a single atomic HTTP request.

Use:

Chunking + Upload Session + Persistent State + Retry + Idempotency + Multipart/Object Storage

This makes large file uploads fault-tolerant, resumable and scalable.

💬 Interviewer follow-up:
“How would you handle duplicate chunks and concurrent uploads?”

That’s where idempotency keys, chunk checksums and upload-state validation come into play.

---

<a id="q-28" name="q-28"></a>
### Question 28: How would you design a URL shortening service like Bitly that handles millions of requests per day?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4533433426944669/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a URL shortening service like Bitly that handles millions of requests per day?

🎯 Scenario: Your platform generates short URLs for millions of users. A single popular link suddenly receives 100,000 requests per second. How would you maintain low latency and high availability?

💡 How would you design it?

1️⃣ Unique ID Generation: Generate unique identifiers using distributed ID generation or sequence-based approaches.

2️⃣ Database Design: Store the mapping between short codes and original URLs with appropriate indexing.

3️⃣ Caching: Use Redis to cache frequently accessed URL mappings.

4️⃣ Load Distribution: Distribute traffic across multiple application instances using a load balancer.

5️⃣ Analytics: Process click events asynchronously through Kafka instead of slowing down redirects.

🏗️ Architecture Flow:

Create URL → Generate Short Code → Database

User Click → Cache → Redirect to Original URL

🎯 Leadership Insight: A good architecture separates the critical user journey (redirection) from non-critical workloads (analytics).

💬 YOUR TURN — INTERVIEW CHALLENGE!

One shortened URL suddenly receives 100,000 requests per second. Redis becomes overloaded. What would you do?

A) Increase database connections
B) Use CDN caching and request coalescing where appropriate
C) Generate a new short URL for every request
D) Disable analytics permanently

---

<a id="q-29" name="q-29"></a>
### Question 29: How would you design a tamper-resistant audit trail for a banking application?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1107212681952587/)* · [⬆ Top](#top)

🔥 System Design Interview Challenge

Question: How would you design a tamper-resistant audit trail for a banking application?

🎯 Scenario: Your Java banking platform processes millions of transactions. Auditors need to know who performed each action, when it happened, and what changed—but administrators can currently modify audit records.

💡 Key design strategies:

1️⃣ Capture actor, timestamp, action, and transaction ID.

2️⃣ Use a Transactional Outbox to reliably publish audit events.

3️⃣ Restrict modification and deletion of audit records.

4️⃣ Use append-only or immutable storage with tamper-evident integrity checks.

5️⃣ Monitor suspicious access and enforce retention policies.

🏗️ Architecture: Business Transaction → Transactional Outbox → Audit Pipeline → Protected Storage

🎯 Leadership Insight: Audit logging is a security and compliance control—not just application logging.

💬 YOUR TURN!

Your database transaction succeeds, but the application crashes before publishing the audit event. What’s the best solution?

A) Application logs
B) Direct Kafka publishing after commit
C) Transactional Outbox
D) A scheduled recovery job

💾 Save and share with a fellow engineer!

---

<a id="q-30" name="q-30"></a>
### Question 30: Designing Account Deletion Pipelines and GDPR Compliance

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1452261193324871/)* · [⬆ Top](#top)

**The Problem / Risk:**
Applications frequently ship with login flows but no account deletion architecture. Treating deletion as a simple UI button leaves orphaned relational records behind and creates legal compliance exposure.

**Solution / Implementation Steps:**
1. **Map the Database Cascade:** Identify every table relationship tied to a user—orders, messages, uploads, payment history, session data, and support tickets—and explicitly define what happens to each record upon deletion before the first deletion request arrives.
2. **Use Soft Deletes With a Retention Window:** Deactivate the user immediately so they are removed from the live application, while retaining their data for a 30-day compliance review window. After 30 days, run an automated hard delete with no manual cleanup required.
3. **Automate the GDPR Response:** For European user deletion requests (which carry a 72-hour compliance window), build on-demand generation of a complete data report covering everything held on the user, followed by confirmed complete removal within the 72-hour window.

**Key Takeaway:**
Account deletion is a multi-step data lifecycle and compliance process—not a single button—and must be architected across all database relationships from day one.

---

<a id="q-31" name="q-31"></a>
### Question 31: Interviewers want to know: 👉 Can your system survive partial outages?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1375226874446521/)* · [⬆ Top](#top)

Many candidates explain: ✅ Load balancers

✅ Caching

✅ Microservices

✅ Auto-scaling

But ignore: ❌ Failure handling
❌ Retries
❌ Timeouts
❌ Circuit breakers
❌ Disaster recovery

In real systems, failures are NORMAL.

Interviewers want to know: 👉 Can your system survive partial outages?

💡 Strong architecture is not about avoiding failure.

It’s about recovering gracefully.

🔥

---

<a id="q-32" name="q-32"></a>
### Question 32: How would you design a data pipeline that processes billions of records without overwhelming downstream sys...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1616181616234082/)* · [⬆ Top](#top)

**Full Question:** How would you design a data pipeline that processes billions of records without overwhelming downstream systems?

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a data pipeline that processes billions of records without overwhelming downstream systems?

🎯 Scenario: Your banking platform receives millions of transaction events daily from multiple sources. These events must be validated, transformed, enriched, and stored for reporting. During peak hours, processing falls behind and downstream databases become overloaded.

💡 How would you solve this?

1️⃣ Event Ingestion: Use Kafka to ingest events and decouple producers from consumers.

2️⃣ Stream Processing: Use Kafka Streams, Flink, or Spark Structured Streaming for validation and transformation.

3️⃣ Backpressure: Control consumer throughput based on downstream capacity.

4️⃣ Batch Optimization: Group database writes into efficient batches instead of processing every record individually.

5️⃣ Monitoring: Track consumer lag, processing latency, throughput, and failed records.

🏗️ Architecture Flow:

Data Sources → Kafka → Stream Processing → Batch Writes → Data Storage

🎯 Leadership Insight: A scalable data pipeline must balance throughput, data correctness, recovery, and downstream capacity.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Kafka is receiving 50,000 events per second, but your database can process only 10,000 events per second. What would you do?

A) Increase Kafka partitions without checking consumers
B) Increase database connections indefinitely
C) Buffer events and control processing based on database capacity
D) Drop excess events

Bonus: How would you prevent duplicate records when a consumer restarts?

---

<a id="q-33" name="q-33"></a>
### Question 33: How would you design a system that supports millions of users searching billions of records with low latency?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2721623581635974/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a system that supports millions of users searching billions of records with low latency?

🎯 Scenario: Your banking surveillance platform stores billions of transaction and communication records. Users expect search results within seconds, but database queries are becoming increasingly slow as data grows.

💡 How would you solve this?

1️⃣ Search Engine: Use Elasticsearch or OpenSearch for distributed, full-text search.

2️⃣ Data Ingestion: Use Kafka and CDC pipelines to synchronize database changes with the search index.

3️⃣ Index Optimization: Design appropriate mappings, analyzers, shards, and replicas.

4️⃣ Query Optimization: Apply filters, pagination, caching, and query limits to improve response time.

5️⃣ Data Consistency: Monitor indexing delays and provide a strategy to handle eventual consistency.

🏗️ Architecture Flow:

Database → CDC → Kafka → Search Index → Search API → Users

🎯 Engineering Leader Insight: A search engine should be designed around access patterns, data volume, query complexity, and freshness requirements—not just infrastructure capacity.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Your search platform stores 5 billion records. Users complain that search takes 8 seconds. What would you investigate FIRST?

A) Increase database connections
B) Analyze slow queries, indexing, and shard distribution
C) Add more application servers
D) Increase Kafka partitions

Bonus: Would you choose Elasticsearch or PostgreSQL for this use case? Why?

---

<a id="q-34" name="q-34"></a>
### Question 34: Your API works for 1000 users but crashes at 1,00,000 users. What first check?

> *Source: [Cake Port](https://www.facebook.com/reel/1354946340069603/)* · [⬆ Top](#top)

Day 79 / 365 – Backend Interview Series🚀
Q: Your API works for 1000 users but crashes at 1,00,000 users. What first check?
.
What Actually Happens:
.
Don’t blame code immediately.
First find the bottleneck.
.
1️⃣ CPU & Memory Usage
CPU suddenly 90–100%?
Memory full?
Too much traffic can exhaust resources.
.
2️⃣ Database Performance
Check:
• Slow queries
• Missing indexes
• DB connection pool exhausted
.
Often DB becomes bottleneck first.
.
3️⃣ Thread Pool Exhaustion
Too many requests
→ Threads busy
→ New requests wait
→ API starts timing out
.
4️⃣ External Dependencies
Check if:
• Redis slow
• Kafka lagging
• Third-party API slow
.
One slow dependency can slow whole system.
.
5️⃣ Application Logs
Look for:
• Timeout errors
• OutOfMemoryError
• Rate limit issues
• Connection failures
.
-----
Production Rule:
When traffic increases:
Infra → DB → Threads → Dependencies → Logs
.
-----
Interview One-Liner:
If API crashes at 10,000 users, first identify bottleneck by checking CPU, memory, DB, thread pool, dependencies, and logs.

---

<a id="q-35" name="q-35"></a>
### Question 35: ​In System Design, a crash at 10x scale almost always points to a downstream bottleneck the load balancer c...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1033641668945483/)* · [⬆ Top](#top)

**Full Question:** ​In System Design, a crash at 10x scale almost always points to a downstream bottleneck the load balancer can't fix. — 5K fine, 50K crash?

🤯 5K fine, 50K crash? The Load Balancer isn't the problem, it's the messenger!
​In System Design, a crash at 10x scale almost always points to a downstream bottleneck the load balancer can't fix.
​Common Culprits:
​The Database: Un-sharded, maxed out on connections/read limits. (The most common reason).
​Stateful Sessions: Sticky sessions overloading one server while others sit idle.
​Application Servers: Non-optimized code or I/O limits maxing out threads/memory.
​#SystemDesign

---

<a id="q-36" name="q-36"></a>
### Question 36: 99.9 aur 99.99 mein kitna farak hai?

> *Source: [Cloud Career Accelerate](https://www.facebook.com/reel/1043701558778701/)* · [⬆ Top](#top)

Interviewer: 99.9 aur 99.99 mein kitna farak hai?

Cloud Interview 001: percent mat bolo, minutes bolo.

- 30 din ka mahina = 43,200 minutes
- 99.9% = mahine mein lagbhag 43 minute down. 99.99% = lagbhag 4 minute 20 second
- 4 minute mein insaan uthta bhi nahi, isliye automatic failover
- Har extra nine ki keemat pichhle se kai guna (Google SRE book)
- Error budget: downtime jo kharch karne ke liye hai
- Trap: 3 dependencies, har ek 99.9 = total lagbhag 99.7
- Best part: interviewer se poochho, users ko kitne nines chahiye

---

<a id="q-37" name="q-37"></a>
### Question 37: Payment Gateway vs Payment Processor — What’s the Difference?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2053085751987780/)* · [⬆ Top](#top)

A Payment Gateway securely captures and transmits payment information from the merchant to the payment ecosystem, while a Payment Processor handles transaction processing, message routing, and communication between payment participants.

💡 Simple way to remember:

- 🔐 Gateway = Secure acceptance & transmission
- ⚙️ Processor = Transaction processing & routing
- 🔄 Together, they enable a successful payment flow.

This is a common Payments System Design & Interview topic—understanding the difference can help you answer architecture questions with much more clarity.

---

<a id="q-38" name="q-38"></a>
### Question 38: Which algorithm would you use: Token Bucket or Sliding Window?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4375706326075265/)* · [⬆ Top](#top)

Rate limiting becomes tricky in distributed systems 👇

👉 Multiple servers = inconsistent counters

👉 Shared storage like Redis solves it

👉 Essential for API protection & scalability

💡 Distributed systems fail in subtle ways

🔥

👉 “Which algorithm would you use: Token Bucket or Sliding Window? 👇”

Book slot , details in BIO.

---

<a id="q-39" name="q-39"></a>
### Question 39: How would you handle distributed transactions across multiple microservices without using a traditional dat...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/29693136323710647/)* · [⬆ Top](#top)

**Full Question:** How would you handle distributed transactions across multiple microservices without using a traditional database transaction?

🔥 SCENARIO-BASED MICROSERVICES INTERVIEW CHALLENGE

Question: How would you handle distributed transactions across multiple microservices without using a traditional database transaction?

🎯 Scenario: Your banking application processes a fund transfer involving three services: Account, Payment, and Notification. The payment succeeds, but the account update fails. How would you maintain business consistency?

💡 How would you solve this?

1️⃣ Saga Pattern: Break the business transaction into smaller local transactions across services.

2️⃣ Event-Driven Communication: Use Kafka or RabbitMQ to communicate successful transaction events.

3️⃣ Compensating Transactions: If a step fails, execute corrective actions to reverse previously completed business operations.

4️⃣ Idempotency: Ensure retries and duplicate events do not create duplicate transactions.

5️⃣ Monitoring & Recovery: Track Saga execution states and provide recovery mechanisms for failed workflows.

🏗️ Architecture Flow:

Account → Payment → Notification
↓ Failure
Compensating Transaction → Recovery

🎯 Engineering Leader Insight: Distributed systems cannot rely on a single ACID transaction across independent services. Design workflows for consistency, failure recovery, and business correctness.

💬 YOUR TURN — ARCHITECTURE CHALLENGE!

Payment succeeds, but the next service fails. What would you choose?

A) Roll back everything using one database transaction
B) Use the Saga Pattern with compensating actions
C) Ignore the failure and continue
D) Restart all microservices

Bonus: Would you choose Choreography or Orchestration for a workflow involving 10 microservices? Why?

---

<a id="q-40" name="q-40"></a>
### Question 40: Engineering Data Privacy and Account Deletion Beyond a Single Database Row

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1911616866191357/)* · [⬆ Top](#top)

**The Problem / Risk:**
Deleting a user's primary database row leaves personal data behind across secondary tables, backups, third-party analytics tools, and logs. Likewise, claiming not to sell data while forwarding user data to third-party analytics providers creates compliance exposure.

**Solution / Engineering Controls:**
1. **Audit all personal data collected:** Inventory every piece of user data your application touches and where it flows—including IP addresses in logs, device fingerprints in analytics, and location data from API calls.
2. **Provide real informed consent:** A generic cookie banner with an "Accept" button is not informed consent. Explain in plain language what data is collected and where it goes before sending it anywhere.
3. **Build a complete deletion pipeline:** Treat account deletion as an architectural workflow rather than a single row delete. Map every table, backup, analytics service, and log stream containing user data and build deletion pipelines proactively.

**Key Takeaway:**
Privacy is an engineering system, not just a legal page—map every personal data flow and implement end-to-end deletion across all stores and third-party services.

---

<a id="q-41" name="q-41"></a>
### Question 41: Can you apply it in real scenarios?

> *Source: [DarpanSharma](https://www.facebook.com/reel/824932270680966/)* · [⬆ Top](#top)

🧠 BEGINNER EXPLANATION
Knowing system design ≠ recognizing buzzwords
Real test is:
👉 Can you explain it simply?
👉 Can you apply it in real scenarios?

⚙️ TECHNICAL BREAKDOWN
Here are 20 must-know concepts:

1. ⚡ Caching
What, where, and why

2. 🔄 Cache Invalidation
Hardest problem for a reason

3. ⚖️ Load Balancing
How traffic is distributed

4. 📈 Horizontal vs Vertical Scaling
When to use what

5. 🧠 CAP Theorem
Consistency vs Availability vs Partition

6. 🔁 Consistency Models
Strong vs Eventual

7. 📩 Message Queues
Async processing

8. 🔗 API Gateway
Single entry point

9. 🧩 Microservices vs Monolith
Trade-offs

10. 🗄️ Database Indexing
How fast lookups work

11. 📊 Sharding
Splitting data across DBs

12. 🔁 Replication
Data copies for availability

13. 🚫 Rate Limiting
Protecting systems

14. 🧯 Circuit Breaker
Handling failures

15. 📦 CDN
Content delivery

16. 🧵 Concurrency
Multiple operations

17. 🐢 Latency vs Throughput
Performance trade-offs

18. 📜 Logging & Monitoring
Observability basics

19. 🔐 Authentication vs Authorization
Security fundamentals

20. 🧪 Idempotency
Safe retries

🚀 REAL PRODUCTION INSIGHT
Interviewers don’t expect perfection
They expect:
• Clear thinking
• Trade-offs
• Real-world understanding
👉 Even partial answers done right > memorized definitions

🎯 INTERVIEW FLEX
“I focus on trade-offs and system constraints rather than just definitions.”
“I connect concepts to real-world scaling problems.”

🔥 FINAL TRUTH
System design isn’t about knowing everything.
It’s about knowing how things break.

---

<a id="q-42" name="q-42"></a>
### Question 42: As an Engineering Leader, how would you decide whether this architecture is justified?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1750243896266118/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your organization is building a new critical platform. The engineering team wants to use microservices, Kafka, Kubernetes, Redis, and multiple databases from day one. The product currently has low traffic and a small engineering team.

As an Engineering Leader, how would you decide whether this architecture is justified?

💡 Answer

I would start with the business and non-functional requirements, not the technology stack.

I’d evaluate:

- Expected traffic and growth
- Availability and latency requirements
- Data consistency requirements
- Team size and operational maturity
- Security/compliance needs
- Deployment frequency
- Cost and operational complexity

Then I’d choose the simplest architecture that satisfies those requirements, while keeping clear boundaries for future evolution.

**Flow:** `Business Requirements → Non-Functional Requirements → Architecture Options → Complexity vs. Benefit → Right-Sized Architecture`

For example, a modular monolith + PostgreSQL may initially be more appropriate than introducing 20 microservices and Kafka if the business doesn’t need that complexity.

🎯 Leadership Insight

A strong engineering leader doesn’t ask:

“What technologies can we use?”

They ask:

“What problems are we solving, and what is the simplest architecture that solves them reliably?”

👉 Key concept:
Requirements First → Architecture Second → Technology Last

---

<a id="q-43" name="q-43"></a>
### Question 43: HOW CAN BOTH MICROSERVICES BE RIGHT?

> *Source: [Code with Mayank](https://www.facebook.com/reel/2322684728497373/)* · [⬆ Top](#top)

🟢 Order Service: Payment Successful ✅
🟡 Tracking Service: Payment Pending ⏳

Both APIs return HTTP 200. So, who’s lying? 👀

🔥 The answer: EVENTUAL CONSISTENCY

Here’s why this happens 👇

1️⃣ Eventual Consistency: Services update their local data at different times.

2️⃣ Delayed Events: Message queues, network delays, or consumer backlogs can delay updates.

3️⃣ Out-of-Order Events: An older PaymentPending event might overwrite PaymentSuccessful if events aren’t handled correctly.

🛠️ How do we prevent this?

✅ Idempotent event consumers
✅ Event IDs and version numbers
✅ Safe state transitions
✅ Retries and dead-letter queues
✅ Transactional Outbox Pattern

⚠️ Remember: HTTP 200 doesn’t mean every service has the latest data!

🎯 INTERVIEW QUESTION: How would you prevent an older payment event from overwriting a successful payment?

Follow Mayank | Developer & Creator ⚡ for Java, Spring Boot & System Design.

---

<a id="q-44" name="q-44"></a>
### Question 44: What happens when your database goes down, but your application is still receiving thousands of requests pe...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/992276243894415/)* · [⬆ Top](#top)

**Full Question:** What happens when your database goes down, but your application is still receiving thousands of requests per second?

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: What happens when your database goes down, but your application is still receiving thousands of requests per second?

🎯 Scenario: Your Java microservices platform handles thousands of banking transactions. Suddenly, PostgreSQL becomes unavailable. Requests start failing, retries increase, and application threads get exhausted.

💡 How would you handle this production crisis?

1️⃣ Fail Fast: Configure connection and query timeouts to prevent requests from hanging indefinitely.

2️⃣ Control Retries: Use exponential backoff with jitter and retry only transient failures. Avoid retry storms.

3️⃣ Protect Services: Apply circuit breakers and bulkheads to prevent database failures from exhausting application resources.

4️⃣ Handle Transactions Safely: Return clear errors or queue eligible operations for later processing. Never acknowledge a transaction as successful before it is durably recorded.

5️⃣ Recover Carefully: Restore database connectivity, monitor connection pools, and gradually resume traffic while checking data consistency.

🏗️ Architecture Flow:

**Flow:** `API → Timeout & Circuit Breaker → Database → Controlled Failure / Safe Recovery`

🎯 Engineering Leader Insight: Resilience is not about keeping every request alive. It is about protecting the system, preserving data integrity, and recovering safely.

The database is down. What should your service do first?

A) Retry every failed request immediately
B) Increase the connection pool
C) Fail fast and prevent resource exhaustion
D) Queue every request without limits

---

<a id="q-45" name="q-45"></a>
### Question 45: How do you prevent your application from failing?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1352412503283330/)* · [⬆ Top](#top)

🚀 AI + Java Interview Challenge

❓Your Java application depends on an external LLM API. The AI provider suddenly becomes unavailable. How do you prevent your application from failing?

✅ Answer:

1️⃣ Set timeouts

- Never let an AI call hang indefinitely.

2️⃣ Add retries

- Retry temporary failures using exponential backoff.

3️⃣ Use Circuit Breaker

- After repeated failures, stop calling the provider temporarily.

4️⃣ Add a fallback

- Switch to another model/provider or return a graceful response.

5️⃣ Monitor everything

- Track latency, errors, token usage, and provider availability.

🎯 Interview Tip

In a Java/Spring Boot application, a common production pattern is:

LLM API → Timeout → Retry → Circuit Breaker → Fallback

Tools like Resilience4j can help implement these resilience patterns.

💬 Interview Challenge:

If the LLM API takes 30 seconds to respond, what should you implement first?

A) More threads
B) Timeout
C) Bigger server

---

<a id="q-46" name="q-46"></a>
### Question 46: Coldplay concert. 1 ticket left. 50,000 users click BOOK at the same second. How does system handle it?

> *Source: [Cake Port](https://www.facebook.com/reel/2056292148657117/)* · [⬆ Top](#top)

Day 57 / 365 – Backend Interview Series🚀
Q: Coldplay concert. 1 ticket left. 50,000 users click BOOK at the same second. How does system handle it?
.
👉 Most developers say:
"Check availability first... then book" 🤔
.
💀 Both users checked.
💀 Both saw available.
💀 Both booked.
Same seat sold twice 🙂
.
----
🔁 What Actually Goes Wrong
User A checks → seat available ✅
User B checks → seat available ✅
Both click BOOK simultaneously 💀
.
👉 Result?
✔ Overselling
✔ Refund chaos
✔ Angry users
✔ Production disaster
.
👉 This is called a Race Condition 🔥
.
---
⚡ Real Production Solution
.
1️⃣ Queue Traffic First (Kafka)
.
50,000 requests
→ Queue
→ Process in controlled order
.
✔ Prevent DB overload
✔ Smooth traffic handling
✔ No request loss
.
---
2️⃣ Temporary Seat Hold (Redis) 🔒
.
👉 First user clicks BOOK
→ Seat locked temporarily (5 mins)
.
Example: seat:coldplay:A12
.
✔ First user → proceed to payment
✔ Others → “Seat temporarily held”
✔ Payment fails → auto release via TTL ✅
.
----
3️⃣ DB Conflict Protection
👉 Even if two requests reach DB:
Only ONE booking succeeds ✅
Second booking fails automatically 💀
.
Usually done using:
✔ Optimistic Locking (fast)
✔ Pessimistic Locking (strict)
.
----
💳 Payment Problem (Senior Level)
👉 Payment success but booking fails? 🤔
.
✅ Real flow:
Reserve seat → Payment → Confirm booking
.
Payment failed?
👉 Seat auto-released
.
✔ No money loss
✔ No double booking
.
----
⚠️ Senior Insight
👉 Real systems NEVER rely on one solution.
They combine:
.
✔ Kafka → traffic spike handling
✔ Redis → temporary seat hold
✔ DB locking → conflict prevention
✔ Idempotency → safe retries
.
👉 This is how apps like BookMyShow / IRCTC survive traffic spikes 🔥
.
----
🎯 Key Point
Race Condition
→ Queue
→ Redis Hold
→ DB Lock
→ Payment Confirm ✅
.
----
💡 Think like this 🍕
👉 Last pizza slice. 50 people grab together.
.
❌ No rules = chaos
✅ Token system = only one gets it
.
👉 Redis lock = that token 🎟️

---

<a id="q-47" name="q-47"></a>
### Question 47: Can your backend handle more requests than your database can process?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1758075812115992/)* · [⬆ Top](#top)

Imagine your API server receives 10,000 requests per second, but your database can process only 2,000 requests per second. 😱

What happens next?

📈 Pending requests keep growing.
⏳ Response time increases.
💥 Memory pressure builds up, and your system may eventually crash.

This is where BACKPRESSURE comes in! 🔥

Backpressure helps us control incoming work when downstream services cannot keep up with the load.

💡 3 techniques to handle backend overload:

✅ Rate Limiting — Control incoming traffic.
✅ Bounded Queue — Limit pending work and reject excess requests when the queue is full.
✅ Concurrency Limits — Control how many requests are processed in parallel.

In systems that support feedback, the producer can also slow down when the consumer is overloaded.

Remember: accepting more requests doesn't mean your system can process them safely. A good system must handle overload without falling apart! 🚀

💬 Have you ever faced a database bottleneck in production? Share your experience in the comments!

---

<a id="q-48" name="q-48"></a>
### Question 48: During a flash sale, thousands of users try to pay at the same time. — What Actually Happens?

> *Source: [Cake Port](https://www.facebook.com/reel/1852498329489474/)* · [⬆ Top](#top)

Day 95 / 365 – Backend Interview Series 🚀

What Actually Happens?
During a flash sale, thousands of users try to pay at the same time.

If the system isn't designed for this:
❌ Requests timeout
❌ Duplicate payments
❌ Database overload
❌ Failed orders

How Would You Design It? .
1️⃣ Virtual Waiting Room (High Traffic)
For massive spikes, admit users in controlled batches instead of letting everyone hit the servers at once.
.
2️⃣ Load Balancer + Message Queue
Distribute requests across multiple servers.
Push payment requests to a queue so workers process them asynchronously.
.
3️⃣ Idempotency Keys
Each payment request has a unique key.
If the client retries, the same payment is returned instead of creating a duplicate charge.
.
4️⃣ Circuit Breaker
If the payment gateway becomes slow or unavailable, fail fast and retry later instead of overwhelming the entire system.
.
5️⃣ Scale the Database
Use connection pooling, optimize writes, and scale the database horizontally when traffic grows.
.
6️⃣ Async Payment Confirmation
Return "Payment Processing" immediately.
Update the final status through a payment webhook.
.
7️⃣ Auto-Scaling
Monitor CPU, memory, queue size, and response time.
Automatically add more application instances during traffic spikes.
.
----
Production Rule: .
Design for peak traffic before it happens—not after the system crashes.
.
----
Interview One-Liner: .
Design flash-sale payment systems using load balancing, message queues, idempotency, circuit breakers, scalable databases, asynchronous confirmation, and auto-scaling to handle massive traffic reliably.

🔁 Follow backendMorphism for Day 96

---

<a id="q-49" name="q-49"></a>
### Question 49: When servers are overloaded, why doesn’t WhatsApp just crash instead of slowing down message delivery?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1387635706496510/)* · [⬆ Top](#top)

🔥 INTERVIEWER:

🧠 BEGINNER EXPLANATION
Imagine a restaurant kitchen.
Orders are coming in too fast.
Two options:
1️⃣ Accept all orders → kitchen collapses.
2️⃣ Slow down new orders → kitchen survives.
Backpressure is option 2.
Instead of letting requests pile up infinitely,
the system pushes back.
It says:
“Wait. I’m full.”
Delaying is safer than crashing.

⚙️ TECHNICAL BREAKDOWN
In distributed systems:
• Producers generate data
• Consumers process data
If producers send faster than consumers can handle:
Queue fills up.
Memory increases.
System crashes.
Backpressure mechanisms:
• Slow down producers
• Drop excess requests
• Signal overload upstream
• Apply rate limits
Instead of infinite buffering,
the system controls flow.
Common in:
• Messaging systems
• Streaming platforms
• Reactive architectures

🚀 SYSTEM LEVEL INSIGHT
Why it matters:
Without backpressure:
• Retry storms happen
• Memory exhaustion
• Cascading failures
Modern systems are built to:
Fail gracefully.
Not explosively.
That’s why you sometimes see:
“Sending...” for a few seconds.
That delay is protection.

🎯 INTERVIEW FLEX
Backpressure is a flow-control mechanism where slower consumers signal producers to reduce or regulate data emission, preventing overload and system failure.
It maintains system stability under high load.

🔥 FINAL TRUTH
Smart systems slow down.
Fragile systems crash.
Backpressure chooses survival.

---

<a id="q-50" name="q-50"></a>
### Question 50: What happens when your application suddenly starts getting more users and more traffic?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/4217878768452196/)* · [⬆ Top](#top)

Scalability in System Design — Episode 01 🚀

What happens when your application suddenly starts getting more users and more traffic?

Your server starts struggling. CPU goes up, requests become slow, and eventually you start seeing timeouts and errors.

So... what do you do?

In this episode, we learn Scalability through a simple real-world college project example and gradually build our understanding of how systems handle increasing traffic.

Instead of starting with definitions, we'll first understand WHY scalability is needed, and then discover the solutions step by step.

📌 In this video:
What is Scalability?
Why does an application need to scale?
Users vs Requests vs Load
What happens when a server reaches its capacity?
Vertical Scaling (Scale Up)
Limitations of Vertical Scaling
Why a single server can become a problem
Horizontal Scaling (Scale Out)
Multiple application servers
Why we need a Load Balancer
How the database can become the next bottleneck
The fundamental scalability mindset:
More Load → Capacity Problem → Find Bottleneck → Scale → New Bottleneck

This is Episode 01 of my System Design series, where we'll build our understanding of system design concepts from the ground up using practical examples and real-world scenarios.

🎯 The goal isn't just to memorize definitions — it's to understand how to think about system design problems.

📚 System Design Series

Episode 01 — Scalability

More System Design concepts coming in the upcoming episodes, including load balancing, database scaling, caching, distributed systems and more.

👨‍💻 About Backend With Sushil

I share practical content around:

• Backend Engineering
• System Design
• JavaScript / Node.js
• Distributed Systems
• Software Engineering Interviews
• Real-world Architecture

---

<a id="q-51" name="q-51"></a>
### Question 51: Hardening an AI-Built Internal Tool into a Multi-Tenant SaaS

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1464693022335823/)* · [⬆ Top](#top)

**The Problem / Risk:** Selling an AI-built internal SaaS tool to external customers transfers every shortcut taken during initial development onto your first customer. Software built for a single internal user has far lower isolation and operational requirements than a multi-tenant system serving strangers.

**Solution / Hardening Steps:**
1. **Enforce and test tenant data isolation:** Separate customer data and prove with automated tests that every database query returns only the records of the customer who requested them—never exposing another tenant's data.
2. **Establish monitoring and 24/7 incident runbooks:** Define who handles production failures (such as a customer locked out at 2:00 AM) by setting up monitoring alerts and a written runbook so someone other than the original builder can resolve common failures.
3. **Pass an independent audit before launch:** Prepare the system for an independent security and production audit before signing your first paying customer, since you cannot reliably grade your own work.

**Key Takeaway:** A tool that works internally is only the starting point; turning it into sellable SaaS requires verified tenant isolation, operational alerting and runbooks, and an independent security audit.

---

<a id="q-52" name="q-52"></a>
### Question 52: How does Amazon know your delivery date before the order is shipped?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1465169222419809/)* · [⬆ Top](#top)

[Audio Transcript]
How does Amazon show your delivery date before you even order? Most people think that it's just a guess. It's actually a calculation. When you open a product, the site sends two things to the inventory system, the item and your pin code. It checks which warehouses have that item in stock, but stock alone is not enough. The system also needs to know how long the warehouse takes to pack the order and how long a carrier takes to reach your pin code. So the date is simply the order time plus packing time plus transit time. Order before the warehouse cut off and processing starts immediately. Order after it or change your pin code and the date moves. The date is the output of this formula. Follow for more set system design questions.

---

<a id="q-53" name="q-53"></a>
### Question 53: So the interviewer will ask you, how can your iPhone be found when it is lost, switched off the network and...

> *Source: [Roadside Coder](https://www.facebook.com/reel/1737613083995804/)* · [⬆ Top](#top)

**Full Question:** So the interviewer will ask you, how can your iPhone be found when it is lost, switched off the network and has no internet?

Can you answer this Frontend System Design Question?

[Audio Transcript]
So the interviewer will ask you, how can your iPhone be found when it is lost, switched off the network and has no internet? Here's the answer, your lost iPhone cannot call anyone, but it can still send out a tiny Bluetooth signal which any Apple device passing by picks up, that's Stranger's phone checks its own location, locks it with a key that only you have and sends it to Apple or its own internet connection. It happens silently and the stranger never sees anything. Then you open the app and your phone and locks with that message with your private key and shows you the location, Apple can't read it and neither can the phone that passed by and the signal keeps changing its identity so nobody can follow one device around. That is called CrowdSource Network, your lost iPhone borrows the internet of everyone around it. Call for more such system design questions.

---

<a id="q-54" name="q-54"></a>
### Question 54: How does Gmail Undo Send actually work?

> *Source: [Cake Port](https://www.facebook.com/reel/970295065384965/)* · [⬆ Top](#top)

Day 52 / 365 – Backend Interview🚀
Q: How does Gmail Undo Send actually work?
.
👉 Most developers say:
“Gmail recalls the email from recipient inbox” 🤔
.
💀 Gmail cannot control another mail server’s inbox
👉 Undo Send is actually a DELAYED QUEUE system
.
----
🔁 What Actually Happens
.
👉 When you click “Send”:
❌ Email is NOT sent immediately
✅ Gmail delays delivery for a few seconds
(5s / 10s / 30s)
.
👉 During this delay:
✔ Email stays in temporary queue/storage
✔ Undo button shown
✔ SMTP delivery not started yet
.
----
⏳ Two Possible Flows
.
1️⃣ User clicks Undo
✔ Email removed from queue
✔ Sending cancelled
✔ Mail never leaves Gmail servers ✅
.
2️⃣ Timer expires
✔ Email pushed to SMTP pipeline
✔ Delivered to recipient server
✔ Cannot be recalled 💀
.
----
📬 Internal Architecture
.
Send Click
→ Delay Queue
→ Timer Running
→ Undo Possible
→ SMTP Delivery after timeout
.
👉 Gmail uses Delayed Queue Pattern 🔥
.
----
⚡ Redis Delay Queue Idea
.
👉 Store email with future timestamp
✔ Timer checks ready emails
✔ Undo = simply delete from queue
.
👉 Redis ZSET works perfectly for this use case ✅
.
----
⚠️ Why Gmail Uses Delay Instead of Recall
.
👉 SMTP is decentralized
👉 Once another mail server accepts email:
✔ Gmail loses control
✔ Cannot force delete from Outlook/Yahoo inbox
.
👉 Real “unsend” across internet is basically impossible ❌
.
----
🔥 Same Pattern Used In
.
✔ Scheduled notifications
✔ Payment retry systems
✔ Order cancellation windows
✔ Reminder emails
✔ WhatsApp scheduled messages
.
----
⚠️ Senior Insight
👉 Gmail did NOT solve “unsend email”
👉 Gmail solved “delay email delivery” 💀
.
👉 Great engineering = reframing the problem correctly ✅
.
----
🎯 Key Point
✔ Undo Send ≠ recall email
✔ Gmail delays SMTP delivery temporarily
✔ Undo works only BEFORE actual delivery starts

---

<a id="q-55" name="q-55"></a>
### Question 55: The answer isn’t traffic cameras... it’s YOU. 👀📍 — Did you know this?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1603592334707644/)* · [⬆ Top](#top)

The answer isn’t traffic cameras... it’s YOU. 👀📍

Google Maps can estimate traffic using location data from smartphones.

When lots of phones are moving along the same road, Google can analyze:

- 📍 Location & movement data
- 🚗 How fast devices are moving
- 🛣️ How traffic is behaving on a particular road
- 📊 Historical traffic patterns

So if hundreds of phones that are normally moving at 40–50 km/h suddenly start moving at 5–10 km/h, Maps can infer that traffic is building up. 🚦

And yes — this can work even at 3 AM, because the system doesn’t need a camera or a police officer watching the road.

It combines real-time signals + historical data + other sources to estimate traffic and travel times.

🤯 Your phone can help Maps understand the road without you ever reporting the traffic.

Did you know this? 👇

Google Maps traffic, how Google Maps detects traffic, Google Maps algorithm, GPS location data, real time traffic, traffic prediction, Google Maps technology, GPS tracking, AI technology, machine learning, software engineering, tech explained

---

<a id="q-56" name="q-56"></a>
### Question 56: How does Google Maps navigate even without internet? 🤔

> *Source: [Cake Port](https://www.facebook.com/reel/1292850302975311/)* · [⬆ Top](#top)

Day 46 / 365 – Backend Interview🚀
Q: How does Google Maps navigate even without internet? 🤔
.
👉 Most developers think:
“GPS works without internet”
.
👉 GPS only gives location... NOT navigation
----
🔁 What Actually Happens
1️⃣ Offline Maps Download 📦
👉 Google Maps lets you download city/region data
✔ Roads
✔ Routes
✔ Landmarks
✔ Basic POIs
.
👉 Stored locally on your device
.
2️⃣ GPS Still Works 📍
👉 GPS uses satellites — no internet needed
✔ Gives real-time latitude/longitude
✔ Continuously tracks your movement
.
3️⃣ Route Calculation Offline 🧠
👉 Navigation engine runs on your phone
✔ Uses downloaded map graph
✔ Calculates shortest path (Dijkstra/A*)
✔ Gives turn-by-turn directions
.
4️⃣ No Live Data ⚠️
👉 What you DON’T get offline:
❌ Live traffic
❌ Road closures
❌ Dynamic rerouting based on congestion
.
👉 So routes may not be optimal
.
5️⃣ Smart Optimization 📱
✔ Maps are compressed (vector format)
✔ Only required region stored
✔ Works smoothly even on low storage
----
⚠️ Senior Insight
👉 Online maps = server-powered intelligence
👉 Offline maps = device-powered navigation
.
👉 Same app... two completely different architectures 🔥
----
🎯 Key Point
Download Map → GPS → Local Routing Engine → Navigation ✅
----
💡 Think like this 🗺️
👉 Like carrying a downloaded city map + compass
✔ You can still navigate
❌ But no live traffic updates

---

<a id="q-57" name="q-57"></a>
### Question 57: but how does Instagram actually know to hide their content from you everywhere?

> *Source: [Code with Mayank](https://www.facebook.com/reel/851853274584902/)* · [⬆ Top](#top)

You block someone on Instagram... but how does Instagram actually know to hide their content from you everywhere? 👀

The answer is account-level blocking + backend filtering.

When you block someone, Instagram records a block relationship between your account and theirs on its servers. So whenever Instagram is about to show you a post, profile, comment, message, story, or other content, it can check that relationship and filter the blocked account out.

It’s not that Instagram is constantly “watching” your screen. 😅
Your block is stored on the server, and Instagram’s systems use that information across different parts of the app.

And Instagram can also extend blocking to other accounts that person may have or create, depending on the blocking option and how Instagram detects those accounts.

Basically:

You tap “Block” → Instagram stores the relationship → its backend systems enforce that rule across the platform. 🤯

This is one of those simple features that hides a surprisingly complex backend system, database relationship, API, authentication and content-filtering logic.

Would you have guessed this? 👀👇

{Instagram block, how Instagram blocking works, Instagram algorithm, Instagram backend, how Instagram works, software engineering, backend development, database, API, coding, tech explained, programming, computer science, social media technology}

---

<a id="q-58" name="q-58"></a>
### Question 58: Ever wondered how Instagram handles millions of users at the same time?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1051997427773504/)* · [⬆ Top](#top)

The answer is Load Balancers + Distributed Servers.

Imagine you’re at a restaurant.

❌ One waiter serving 1,000 customers = Chaos.

✅ Ten waiters serving different tables = Fast service.

Instagram works in a similar way.

Instead of sending every user request to a single server, a Load Balancer acts like a traffic manager. It distributes incoming requests across hundreds or even thousands of servers.

For example:

📱 User 1 → Server A
📱 User 2 → Server B
📱 User 3 → Server C

If one server becomes overloaded or crashes, the Load Balancer automatically redirects new requests to healthy servers.

On top of that, Instagram uses Distributed Servers located in multiple data centers around the world. This reduces latency and ensures millions of users can upload photos, watch Reels, and send messages simultaneously without the app crashing.

That’s why even when millions of people open Instagram together, it usually continues working smoothly.

💡 This same architecture is also used by companies like Amazon, Netflix, Google, and Facebook.

{System Design, Load Balancer, Distributed Systems, Instagram Architecture, Backend Development, Software Engineering, System Design Interview, High Level Design, Scalability, Backend Engineer, AWS, Cloud Computing, Distributed Servers, Tech Interview, Software Developer, Java Developer, Coding Interview, Software Architecture}

---

<a id="q-59" name="q-59"></a>
### Question 59: How does a Load Balancer know that a backend server is unhealthy?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/4187127968246575/)* · [⬆ Top](#top)

In this episode of the System Design series, we understand Load Balancer Health Checks and how they help route traffic only to healthy servers.

We’ll cover:

• What is a Health Check?
• How does GET /health work?
• What does 200 OK mean?
• What happens when a server times out?
• Why one failed health check doesn't necessarily mean the server is down
• Failure Threshold
• Timeout and Interval
• How unhealthy servers are removed from the routing pool
• How recovered servers are added back

🔥 Interview Question:

“Does one failed health check mean the server is DOWN?”

Usually, no.

Temporary network issues can happen, so Load Balancers typically use health-check configurations such as timeout, interval, and failure thresholds before marking a server unhealthy.

💡 Key takeaway:

A Load Balancer doesn't just distribute traffic.

It continuously decides:

“Which servers are healthy enough to receive traffic?”

🟢 Healthy Server → Traffic
🔴 Unhealthy Server → No New Traffic

EP77 — Load Balancer Health Checks

---

<a id="q-60" name="q-60"></a>
### Question 60: how do you deliver it to 50 companies without rebuilding it every time?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1630152052158461/)* · [⬆ Top](#top)

🔥 INTERVIEWER:

"You built a SaaS product... how do you deliver it to 50 companies without rebuilding it every time?"

🧠 Simple analogy

Imagine you build one apartment building.
You don't build a new building for every family.
Every family gets its own flat, but they all share the same building.
SaaS works the same way.
One application.
Multiple companies.
Each company sees only its own data.

⚙️ How does it actually work?

This is called Multi-Tenancy.
Every company gets a unique Tenant ID.
When a user logs in:
User → Tenant ID → Only that company's data
The same codebase serves every company.
No separate app.
No rebuilding.

🚀 What changes for each company?

Only things like:
- Logo
- Company name
- Users & roles
- Data
- Settings

The application logic stays exactly the same.

🏢 How big companies do it

Products like Slack, Notion, Shopify, and Salesforce all use multi-tenancy.

Thousands of companies use the same platform while remaining completely isolated from each other.

🎯 Interview flex

Multi-tenancy allows one application to serve multiple customers by isolating each tenant's data while sharing the same codebase and infrastructure.

🔥 Final Truth

You're not building 50 apps.

You're building one product with 50 isolated worlds.

⚔️ Can you answer this? 🏆

If all companies use the same database, how does Company A never see Company B's data?

---

<a id="q-61" name="q-61"></a>
### Question 61: EP84 — How Does Netflix Route Global Traffic?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1038270522168410/)* · [⬆ Top](#top)

You’re in India.
Someone else is in the US.

Both open Netflix at the same time.

But... do their requests go to the same place? 👀

Not necessarily.

For a global application like Netflix, traffic can be routed across different regions and edge locations.

The basic idea:

User → netflix.com → DNS → Global Traffic Routing → Regional / Edge Infrastructure

The routing decision can consider things like:

🌍 Location
⚡ Latency
❤️ Infrastructure health
🔀 Routing policies

And if one region becomes unhealthy, traffic can be redirected to available infrastructure.

💡 System Design takeaway:
For multi-region systems, think beyond a Load Balancer.

DNS + Global Traffic Routing + Health Checks

EP84 of the System Design series.

---

<a id="q-62" name="q-62"></a>
### Question 62: How does one server handle thousands of users at the same time?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1025492533236669/)* · [⬆ Top](#top)

In System Design EP.01, let's understand one of the most important backend engineering concepts — Threads.

Threads help application servers handle multiple requests concurrently.

But remember 👇

More Threads ≠ Better Performance ❌

Too many threads can increase:
- Memory usage
- Context switching
- Performance issues

That's why production systems use Thread Pools to reuse limited threads efficiently.

Understanding Threads, Thread Pools, Concurrency, Scalability, and System Design fundamentals will help you become a better Backend Engineer.

- System Design
- Backend Engineering
- Software Architecture
- Real-world Backend Concepts

---

<a id="q-63" name="q-63"></a>
### Question 63: Your service request failed — Now what should the system do?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1694659608334663/)* · [⬆ Top](#top)

Your service request failed ❌

Now what should the system do? 🤔

Show error immediately?

Or try again?

This is where Retry Pattern helps 🔁

In distributed systems failures are normal:

❌ Network issues
❌ Temporary service failures
❌ Timeout errors

Retry Pattern automatically tries the failed operation again.

But there is a hidden problem 😳

Imagine:

1000 users fail at the same time...

And all of them start retrying continuously 🔁🔁🔁

Your already struggling service gets even more load 💥

That's why production systems don't do blind retries.

They use:

🚀 Exponential Backoff

Retry after:
1 sec
2 sec
4 sec

Giving the system time to recover.

Remember:

Retries handle temporary failures ✅

Wrong retries create bigger failures 💥

Next: Circuit Breaker Pattern ⚡

Topics covered:
System Design, Retry Pattern, Distributed Systems, Microservices Architecture, Exponential Backoff, System Reliability, Fault Tolerance, Backend Engineering, Software Architecture, High Level Design, Scalable Systems, HLD Interview Preparation, Resilient Systems

---

<a id="q-64" name="q-64"></a>
### Question 64: What happens when a transaction flows across multiple microservices?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1008882422082004/)* · [⬆ Top](#top)

In Saga Choreography, services communicate using events.

But when systems grow...

50+ microservices
100s of events

Tracking the complete workflow becomes difficult.

This is where Saga Orchestration Pattern helps.

In Orchestration Saga:

🧠 A central orchestrator controls the workflow

Example:

Order Service → Create Order ✅

Payment Service → Process Payment ✅

Inventory Service → Update Stock ❌

If something fails, the orchestrator decides the recovery:

↩️ Refund Payment
↩️ Cancel Order

In distributed systems, rollback is not simple.

You need proper failure handling and compensation logic.

In this System Design episode, we cover:

• Saga Orchestration Pattern
• Distributed Transactions
• Microservices Communication
• Compensating Transactions
• Workflow Management
• Choreography vs Orchestration basics

Topics:
System Design, Microservices Architecture, Saga Pattern, Saga Orchestration, Distributed Systems, Backend Engineering, Software Architecture, Event Driven Architecture, Kafka, High Level Design

---

<a id="q-65" name="q-65"></a>
### Question 65: Which Rate Limiting Algorithm do you prefer for APIs?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/26306654292343696/)* · [⬆ Top](#top)

🚀 Sliding Window Algorithm explained in simple Hinglish!

If you’re learning System Design, Backend Engineering, or preparing for System Design Interviews, you must understand how Sliding Window Rate Limiting works.

In this episode, you’ll learn:
✅ What is the Sliding Window Algorithm
✅ How Rate Limiting works
✅ How Redis stores request timestamps
✅ How APIs decide whether to allow or reject requests

This is one of the most important concepts for building scalable Backend Systems, REST APIs, and API Gateways.

💬 Question for you:
Which Rate Limiting Algorithm do you prefer for APIs?
🪣 Token Bucket or 🪟 Sliding Window?

Follow Sushil Kumar for daily Backend Engineering, System Design, Node.js, Redis, and Software Engineering content.

---

<a id="q-66" name="q-66"></a>
### Question 66: How does Spotify keep music playing without internet?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1650630783306023/)* · [⬆ Top](#top)

How does Spotify keep music playing without internet? A must-know concept for frontend and system design interviews!

[Audio Transcript]
So the interview will ask you, how does Spotify play music at 30,000 feet with no internet? Here's the answer, when you tap download, Spotify does not give you an MP3, it stores encrypted audio inside the app along with the playlist and the cover art all on your phone. On the flight, the app notices there's no network, so it stops asking the server and reads from the local vault instead, every play, every like, every skip goes into a small queue on your phone, you land, you reconnect and that queue sinks back to Spotify. And that's why it asks you to come online every 30 days to confirm your premium or the download stops. That's the offline first design, until the internet comes, your phone is the server. Follow for more such interview questions.

---

<a id="q-67" name="q-67"></a>
### Question 67: Do you start drawing Load Balancer, Redis, Kafka and Database immediately?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1154996303864679/)* · [⬆ Top](#top)

How do you approach a System Design interview when the interviewer says:

Design a URL Shortener.

Do you start drawing Load Balancer, Redis, Kafka and Database immediately?

Not really.

In this episode, I’ll show you a step-by-step framework that you can use to approach almost any System Design / HLD interview question.

We’ll cover:

• Functional vs Non-Functional Requirements
• How to clarify requirements
• Capacity Estimation
• API Design
• Data Modeling & Access Patterns
• High-Level Design
• Deep Dive into critical components
• Finding bottlenecks
• Scaling strategies
• Trade-offs
• Common System Design interview mistakes

And we'll use URL Shortener as a running example to understand how this framework works in a real interview.

The goal is not to memorize architectures.

The goal is to develop a structured System Design thinking process.

### ⏱️ Chapters

00:00 – Introduction
01:30 – System Design Interview Framework
02:30 – Start with Requirements
03:30 – Functional vs Non-Functional Requirements
07:45 – Capacity Estimation
10:00 – API Design
11:30 – Data Model & Access Patterns
13:00 – High-Level Design
15:30 – Deep Dive
17:30 – Finding Bottlenecks
19:00 – Trade-offs
20:30 – Common Interview Mistakes
21:30 – Complete Framework
22:30 – Connecting Previous Episodes
24:00 – What's Next?

If you're preparing for FAANG / product-based company System Design interviews, this framework can help you structure your answer instead of jumping directly into technologies.

Next Episode: We'll actually design the URL Shortener from scratch using this framework.

EP06 — Database Replication
https://youtu.be/H-UqWeOHlFs?si=P47Uyzj6nYKd8yRw

EP07 — Database Partitioning vs Sharding vs Replication
https://youtu.be/KtDsGx_Zq3g?si=FfZRgF6ZS79gYeHk

🚀 System Design Series Playlist

---

<a id="q-68" name="q-68"></a>
### Question 68: How do you handle concurrency in a distributed system?

> *Source: [Cake Port](https://www.facebook.com/reel/1641266240527277/)* · [⬆ Top](#top)

Day 37 / 365 – Backend Interview🚀
Q: How do you handle concurrency in a distributed system?
.
👉Most developers say:
"Use synchronized... add locks" 🤔
.
💀That works on ONE machine
👉Distributed system = multiple machines = no shared memory
👉synchronized keyword is useless here ❌
---
🔁 How Distributed Concurrency Actually Works
1️⃣ Distributed Locks 🔐
👉Only ONE service holds lock at a time
✔Tools: Redis Redlock, ZooKeeper, etcd
✔Prevents multiple servers updating same record
.
👉Redis Redlock = lock across multiple Redis nodes
👉Majority nodes must agree → lock granted
.
2️⃣ Leader Election 👑
👉One node becomes LEADER
👉Only leader performs critical writes
👉Others act as followers
.
✔Used in Kafka, DB clusters
✔Protocols: Raft, Paxos
✔Leader fails → new leader elected automatically
.
3️⃣ Distributed Transactions
👉Operation across multiple services → need consistency
✔2PC (Two-Phase Commit) → all commit OR all rollback
✔Saga Pattern → step-by-step + compensating rollback
.
4️⃣ Optimistic Concurrency (Versioning) ⚡
👉No locks — detect conflict after update
✔Each record has version
✔Update only if version matches
✔Mismatch → retry
✔High performance (no waiting)
.
5️⃣ Eventual Consistency + Conflict Resolution
👉Allow temporary inconsistency → fix later
.
✔Vector Clocks → track order of updates
✔CRDT (Conflict-free Replicated Data Types) → auto merge
✔Used in Google Docs, DynamoDB
.
6️⃣ Idempotency 🔥
👉Same request repeated → same result
✔Prevent duplicate payments/orders
✔Uses unique Transaction ID
✔Must for retry systems
---
⚠️ Senior Insight
👉No single solution works everywhere
✔Strong consistency → Distributed Locks + 2PC
✔High scalability → Optimistic + Eventual Consistency
✔Coordination → Leader Election
---
🎯 Key Point
👉Single system → synchronized + locks
👉Distributed system → coordination + protocols

---

<a id="q-69" name="q-69"></a>
### Question 69: How would you handle partial failure in distributed systems?

> *Source: [Cake Port](https://www.facebook.com/reel/1671766297302638/)* · [⬆ Top](#top)

Day 60 / 365 – Backend Interview Series🚀
Q: How would you handle partial failure in distributed systems?
.
👉 Most developers say:
"Just retry the failed service" 🤔
.
💀 What if payment succeeds...
but notification fails? Or inventory reserved...but order creation fails?
.
👉 Welcome to Partial Failure 💀
One service succeeds. Another fails.
System enters inconsistent state.
.
---
🔁 What is Partial Failure?
Example flow:
Order Service ✅
→ Payment Service ✅
→ Inventory Service ❌
→ Notification Service not triggered 💀
.
👉 Now what?
✔ Money deducted
❌ Order failed
❌ Inventory not reserved
💀 Angry customer incoming
.
---
⚡ Real Production Solutions
1️⃣ Retry Mechanism 🔁
👉 Temporary failure?
Retry automatically
.
Example:
✔ Network timeout
✔ Service temporary down
.
BUT...❌ Infinite retries = disaster 💀
.
✅ Use: Exponential Backoff
.
Retry after: 1 sec → 2 sec → 4 sec → 8 sec
---
2️⃣ Circuit Breaker ⚡
👉 Service failing repeatedly?
Stop calling it temporarily 💀
.
Instead of:Fail → Fail → Fail → Fail
.
Circuit opens 🚪
→ Return fallback response
→ Retry later
.
✔ Prevents cascading failures
✔ Saves system from meltdown
.
---
3️⃣ Saga Pattern
👉 Distributed transaction across services
Example:
Payment success ✅
Inventory failed ❌
.
👉 Automatically trigger compensation: Refund Payment
.
✔ No inconsistent state
✔ Eventually system becomes correct ✅
---
4️⃣ Message Queue (Kafka/RabbitMQ)
👉 Failed event?
Don't lose it 💀
.
Queue stores event → retry later
.
✔ Reliable processing
✔ Async recovery
✔ No request loss
.
---
⚠️ Senior Insight
.
👉 In distributed systems:
Failure is NORMAL
not an exception 💀
.
👉 Real engineering = designing for failure
NOT assuming everything works perfectly
.
Real systems combine:
✔ Retry
✔ Circuit Breaker
✔ Saga Pattern
✔ Queues
✔ Idempotency
.
---
🎯 Key Point
Partial Failure
→ Retry
→ Circuit Breaker
→ Compensation (Saga)
→ Recovery ✅

---

<a id="q-70" name="q-70"></a>
### Question 70: Traffic spikes 10x suddenly. How do you handle it?

> *Source: [Cake Port](https://www.facebook.com/reel/871927212528207/)* · [⬆ Top](#top)

Day 27 / 365 – Backend Interview 🚀
Q: Traffic spikes 10x suddenly. How do you handle it?
👉IPL ticket sale → 10x users hit your system
👉Bigger server?
💀 Crashes in seconds
👉That’s Vertical Scaling — and it fails for spikes
.
❌ Why Vertical Scaling Fails
• Limited CPU/RAM
• Single point of failure 💀
• Cannot scale instantly
• Requires restart/downtime
• Expensive (cost grows fast)
👉Bigger server only delays failure — doesn’t solve it
.
✅ How to Handle 10x Traffic (Real Approach)
1️⃣ Horizontal Scaling + Auto-scaling
👉Add more servers, not bigger ones
• Auto-scale on load (CPU > 70%)
• Scale-in when traffic drops
• Pre-warm before expected spikes
✔ No single point of failure
.
2️⃣ Load Balancing
👉Distribute traffic across servers
✔ Prevent overload
✔ Auto reroute on failure
👉(Day 3 🔁)
.
3️⃣ Caching (Reduce DB load)
👉Most traffic = repeated reads
✔ Redis serves data in ms
✔ DB saved for writes
👉(Day 6 + Day 24 🔁)
.
4️⃣ CDN (Offload static traffic)
👉Images, JS, CSS → CDN
✔ Reduces 40–60% server load
✔ Faster global delivery
.
5️⃣ Database Read Replicas
👉DB is biggest bottleneck
✔ Primary → writes
✔ Replicas → reads
✔ Distributes load efficiently
.
6️⃣ Rate Limiting
👉Control traffic per user/IP
✔ Prevent abuse
✔ Return 429 gracefully
👉(Day 11 🔁)
.
7️⃣ Async Processing (Queues)
👉 Move heavy work to background
✔ Kafka / MQ
✔ Faster API response
👉(Day 4 🔁)
.
8️⃣ Circuit Breaker + Backpressure
👉 Protect system under stress
✔ Fail fast
✔ Control incoming load
👉(Day 13 + Day 20 🔁)
.
⚠️ Senior Insight
👉Spike ≠ Growth
• Spike (IPL sale) → Auto-scale + pre-warm
• Growth (more users) → Redesign + sharding
.
👉Auto-scaling can’t fix bad architecture
.
👉Always:
• Load test before events
• Monitor system in real time
• Set alerts before failure
.
🎯 Key Point
👉Vertical = bigger box ❌
👉Horizontal = more boxes ✅
👉Combine: Scaling + Caching + CDN + Async = stable system
.
💡Think like this
👉Stadium ticket sale 🏟️
❌One counter → chaos 💀
✅Multiple counters + online booking
👉That’s scalable system design
.
🔁 Share with your developer friends
🚀 Follow backendmorphism for Day 28 / 365

---

<a id="q-71" name="q-71"></a>
### Question 71: How do you make APIs fault tolerant?

> *Source: [Cake Port](https://www.facebook.com/reel/3369548453220489/)* · [⬆ Top](#top)

Day 44 / 365 – Backend Interview🚀
Q: How do you make APIs fault tolerant?
👉 Most developers thinks:
“Just add try-catch and retries” 🤔
.
👉 Real systems assume failures WILL happen.
Goal is not preventing failure — goal is surviving failure gracefully ✅
----
🔁 Production-grade fault tolerance includes: .
✔ Timeout → never wait forever
✔ Retry with backoff → avoid retry storms
✔ Circuit Breaker → stop hitting failing service
✔ Fallback → return cached/default response
✔ Bulkhead → isolate thread pools
✔ Async queues (Kafka/RabbitMQ) → remove blocking dependencies
✔ Monitoring + alerts → detect failures early
-----
⚠️ Senior Insight
👉 One failing service should NOT crash the entire system
👉 Fault tolerance = isolation + recovery + graceful degradation
-----
🎯 Key Point
Timeout → Retry → Circuit Breaker → Fallback → Bulkhead → Async
= fault tolerant APIs 🚀
-----
💡 Think like this 🏥
A real hospital doesn’t stop when one room gets full.
It isolates departments, prioritizes emergencies, and uses backups.
Backend systems work the same way ✅

---

<a id="q-72" name="q-72"></a>
### Question 72: But how does it actually track millions of requests?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/27616361141334659/)* · [⬆ Top](#top)

Rate Limiter says:

100 requests per minute per user 🚦

But how does it actually track millions of requests? 🤔

This is where Token Bucket Algorithm comes in 🪣

Simple idea:

Every user gets a virtual bucket.

Bucket Capacity = 100 Tokens 🪙

1 Request = 1 Token

Request comes 🚀

Token available?
→ Consume token
→ Allow request ✅

No tokens left?
→ Block request ❌

But here is the interesting part 👇

The bucket refills with time ⏱️

So normal users continue smoothly and sudden traffic spikes are controlled.

In production systems:

The bucket state is usually stored in Redis.

Redis stores:
✅ Available tokens
✅ Last refill time

No need to store every request history.

That’s why Token Bucket Algorithm is efficient for large scale Rate Limiter System Design and Distributed Systems 🚀

Next Episode:
Leaky Bucket Algorithm 💧

---

<a id="q-73" name="q-73"></a>
### Question 73: How have other people saved this number?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1639432500459241/)* · [⬆ Top](#top)

You get a call from an unknown number.

And somehow...

Truecaller already knows the person's name. 🤯

Most people think:

"Truecaller must have access to SIM cards or telecom data."

Nope.

The truth is much simpler.

You gave it the data. 💀

When millions of users install Truecaller, many allow access to their contacts.

So people upload entries like:

📱 Rahul Electrician → +91XXXXXXXXXX
📱 Amit Office → +91XXXXXXXXXX
📱 Pizza Guy → +91XXXXXXXXXX

Now imagine hundreds of millions of people doing this.

You've accidentally built one of the world's largest phone directories.

So when a call comes in, Truecaller doesn't magically know who the caller is.

It simply asks:

"How have other people saved this number?"

Then it shows the most likely answer.

That's also why names can be hilariously wrong 😂

Sometimes you're not "Rahul Sharma."

You're:

💀 Loan Recovery
💀 Gym Rahul
💀 Spam Caller

The craziest part?

The lookup happens in milliseconds because it's basically:

📞 Phone Number → Database Search → Name

No magic.

Just crowdsourced data at internet scale 🌍

---

The internet doesn't know your name.

It knows what other people call you. 🤯

---

<a id="q-74" name="q-74"></a>
### Question 74: Why does an Uber driver standing right next to you not get your booking?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1677335440686941/)* · [⬆ Top](#top)

Can you answer this System Design Question?

[Audio Transcript]
Why does an Uber driver standing right next to you not get your booking? Most people think the app glitched, but in Uber's early days it did exactly what you'd expect. It matched you instantly with the closest available driver. It worked, but it made other riders wait a long time and closest on the map is not closest on the road. Traffic, overpasses and rivers can make a nearby driver slower to reach you than one farther away. So now Uber waits a few seconds after you request, it collects nearby riders and drivers into one batch and pairs them to reduce every once way time, not just yours. The driver you saw might have been a better match for someone else that is called batched matching. Follow for more such system design questions.

---

<a id="q-75" name="q-75"></a>
### Question 75: You book an Uber/Ola, but thousands of drivers are nearby. How does the system decide which driver gets you...

> *Source: [Cake Port](https://www.facebook.com/reel/1086127534116139/)* · [⬆ Top](#top)

**Full Question:** You book an Uber/Ola, but thousands of drivers are nearby. How does the system decide which driver gets your ride?

Day 130 / 365 – Backend Interview Series🚀
Q: You book an Uber/Ola, but thousands of drivers are nearby. How does the system decide which driver gets your ride?
.
What Actually Happens?
The system doesn't check thousands of drivers one by one. It first finds a small set of nearby eligible drivers, then ranks them.
.
❌ Nearest driver isn't always the best driver.
❌ Sending the request to every nearby driver would waste resources.
.
How Would You Design It?
1️⃣ Track Driver Location
↳ Drivers continuously send location updates to the backend.
.
2️⃣ Geospatial Search
↳ Use geospatial indexing to quickly find drivers within a suitable radius.
.
3️⃣ Filter Candidates
↳ Remove unavailable drivers and check vehicle type, status, and other ride requirements.
.
4️⃣ Rank Drivers
↳ Consider ETA, distance, traffic, driver availability, and other matching factors.
.
5️⃣ Send Ride Offer
↳ Offer the ride to the best candidate or a small group, with a short response timeout.
.
6️⃣ Retry Matching
↳ If nobody accepts, expand the search or select the next suitable candidate.
.
Where Does Redis Help?
↳ A fast in-memory/geospatial store can maintain frequently changing driver locations for quick nearby-driver searches.
.
---
Production Rule:
Find → Filter → Rank → Offer → Retry — don't scan every driver for every ride.
.
---
Interview One-Liner:
I'd use geospatial indexing to find nearby drivers, filter eligible candidates, rank them by ETA and other factors, and progressively retry if the offer isn't accepted.
.
🔁 Follow backendMorphism for Day 131 / 365

---

<a id="q-76" name="q-76"></a>
### Question 76: What happens when you make a UPI payment?

> *Source: [Cake Port](https://www.facebook.com/reel/2729809320717810/)* · [⬆ Top](#top)

Day 30 / 365 – Backend Interview🚀
Q: What happens when you make a UPI payment?
👉 You tap Pay → money reaches instantly 🤯
👉 But behind the scenes → multiple systems work in milliseconds
.
🔁 Complete Flow
.
1️⃣ Payment Initiated
👉 You enter amount + UPI PIN in app (GPay/PhonePe)
✔ App sends encrypted request
✔ Device binding verified (only your device allowed)
.
2️⃣ Your Bank Verifies 🔒
👉 Request goes to YOUR bank first
✔ Balance checked
✔ UPI PIN verified HERE
👉 NPCI never sees your PIN 🔐
.
3️⃣ NPCI Switch (Brain of UPI)
👉 NPCI connects all banks
✔ Finds receiver’s bank via UPI ID
✔ Routes: Sender Bank → NPCI → Receiver Bank
✔ Generates Transaction ID
.
4️⃣ Debit from Sender
👉 Amount deducted from your account
✔ Temporary hold placed
✔ Final after receiver confirms
.
5️⃣ Credit to Receiver
👉 Receiver’s bank credits amount
✔ Instant notification
.
6️⃣ Confirmation
👉 Response flows back:
Receiver Bank → NPCI → Sender Bank → App
✔ Both users notified ⚡
.
⚠️ What if App Crashes Mid-Transaction?
👉 Most asked interview follow-up
.
👉 Answer: Transaction ID handles everything
✔ Every payment has unique ID
✔ NPCI tracks status
✔ Debit done but credit failed → auto reversal
✔ Refund in T+1 (RBI rule)
.
👉 This is Idempotency
Same request retried → no double debit
(Day 17 🔁)
.
⚠️ Senior Insight
.
👉 UPI security layers:
• Device binding → only your phone
• UPI PIN → only your bank
• Encryption → safe data transfer
.
👉 NPCI does NOT hold money
👉 It only routes requests
👉 Banks hold actual money
.
👉 Works across apps:
GPay → HDFC → NPCI → SBI → Paytm ✅
.
🎯 Key Point
👉 Verify → Route → Debit → Credit → Confirm
👉 Failure → Transaction ID → Auto reversal
.
💡 Think like this 📦
👉 Courier system
• Your bank = sender office
• NPCI = central hub
• Receiver bank = delivery office
• Transaction ID = tracking number
.
👉 Lost parcel? → tracked → returned ✅

---

<a id="q-77" name="q-77"></a>
### Question 77: When a WhatsApp message arrives, how does the system deliver both the push notification and the actual mess...

> *Source: [Cake Port](https://www.facebook.com/reel/3032207503778301/)* · [⬆ Top](#top)

**Full Question:** When a WhatsApp message arrives, how does the system deliver both the push notification and the actual message to your phone almost simultaneously?

Day 133 / 365 – Backend Interview Series🚀
Q: When a WhatsApp message arrives, how does the system deliver both the push notification and the actual message to your phone almost simultaneously?
.
What Actually Happens?
The notification and message are not necessarily the same thing. The messaging system delivers the message through its communication channel, while push services can wake/alert the device.
.
❌ Push notification ≠ the actual message.
❌ The notification doesn't necessarily contain the full message data.
.
How Does It Work?
1️⃣ Sender → WhatsApp Server
↳ The sender's app sends the encrypted message to the messaging backend.
.
2️⃣ Message Routing
↳ The backend identifies the recipient and stores/routes the message for delivery.
.
3️⃣ Recipient Connection
↳ If the recipient has an active connection, the app can receive/sync the message directly over that connection.
.
4️⃣ Push Notification
↳ If the app is backgrounded or not maintaining an active connection, the backend can trigger FCM/APNs to notify or wake the device.
.
5️⃣ Message Sync
↳ The app then connects/synchronizes with the messaging service and receives the pending message.
.
6️⃣ Why Does It Feel Simultaneous?
↳ These paths operate in parallel or very close together, so the notification can appear almost exactly when the message becomes available in the app.
.
---
Production Rule:
Use push notifications for reachability/alerting, and a reliable messaging channel for actual message synchronization.
.
---
Interview One-Liner:
The backend routes the message to the recipient while push infrastructure alerts or wakes the device when needed. The app then synchronizes the pending message, making both appear almost simultaneous.
.
🔁 Follow backendMorphism for Day 134 / 365

---

<a id="q-78" name="q-78"></a>
### Question 78: 📩 Ever wondered how WhatsApp delivers a message the moment someone comes online?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1759761381760750/)* · [⬆ Top](#top)

You send a WhatsApp message to someone, but their phone is switched off or has no internet connection.

A few seconds later, they reconnect, and BOOM! Your message gets delivered.

But what’s happening behind the scenes? 🤔

The answer is Store-and-Forward Messaging Architecture.

Here’s how it works 👇

1️⃣ Message Sending

When you send a message, WhatsApp’s server receives it and assigns it a unique message identifier.

2️⃣ Temporary Message Storage

If the recipient is offline, the server temporarily stores the encrypted message until the recipient becomes available.

3️⃣ Recipient Reconnects

As soon as the recipient reconnects to the internet, their device establishes a connection with WhatsApp’s server.

4️⃣ Message Delivery

The server detects the active connection and forwards the pending message to the recipient’s device.

5️⃣ Delivery Acknowledgement (ACK)

Once the recipient’s device receives the message, it sends an acknowledgement to the server, updating the delivery status with double ticks.

💡 But here’s where things get interesting!

What if the message gets delivered successfully, but the acknowledgement gets lost due to a network failure?

The server might retry sending the message.

How do we prevent the same message from appearing twice?

That’s where Message IDs, Idempotency, Retry Mechanisms, and Duplicate Detection come into play!

This is one of the fundamental concepts behind building reliable distributed systems.

🚀 Follow Mayank | Developer & Creator ⚡ for more real-world technology explained with everyday examples.

━━━━━━━━━━━━━━

WhatsApp message delivery mechanism, how WhatsApp works internally, store and forward messaging, message queue architecture, distributed systems explained, system design interview questions, backend engineering, message acknowledgement ACK, idempotency, message retry mechanism, Java backend development, software engineering concepts.

---

<a id="q-79" name="q-79"></a>
### Question 79: You send a WhatsApp message while your phone has no internet. Where does the message go, and how is it deli...

> *Source: [Cake Port](https://www.facebook.com/reel/1624796265950061/)* · [⬆ Top](#top)

**Full Question:** You send a WhatsApp message while your phone has no internet. Where does the message go, and how is it delivered later?

Day 132 / 365 – Backend Interview Series🚀
Q: You send a WhatsApp message while your phone has no internet. Where does the message go, and how is it delivered later?
.
What Actually Happens?
If your phone has no internet, the message can't reach WhatsApp's servers immediately. The app keeps it in a local outgoing queue and retries when connectivity returns.
.
❌ No internet ≠ message immediately reaches the server.
❌ The app doesn't need to keep the message on-screen until it is sent.
.
How Does It Work?
1️⃣ Local Queue
↳ WhatsApp keeps the outgoing message on the device until it can send it.
.
2️⃣ Connection Restored
↳ When internet returns, the app sends the queued message to WhatsApp's servers.
.
3️⃣ Server Processing
↳ The server handles routing and delivery to the recipient's device.
.
4️⃣ Recipient Offline?
↳ The message can remain queued on WhatsApp's servers until the recipient's device becomes available.
.
5️⃣ Delivery Acknowledgement
↳ The recipient's device acknowledges receipt, allowing the sender's app to update the message status.
.
----
What Makes It Reliable?
↳ Persistent local state + retry mechanisms + server-side queuing + delivery acknowledgements help handle temporary connectivity failures.
.
---
Production Rule:
Don't assume network availability — queue, retry, acknowledge, and recover from temporary failures.
.
---

Interview One-Liner:
When offline, the app queues the message locally. Once connectivity returns, it sends the message to the server, which routes and queues it until the recipient can receive it.
.
🔁 Follow backendMorphism for Day 133 / 365

---

<a id="q-80" name="q-80"></a>
### Question 80: How does YouTube resume video from the exact same timestamp across devices?

> *Source: [Cake Port](https://www.facebook.com/reel/2769606776738549/)* · [⬆ Top](#top)

Day 43 / 365 – Backend Interview🚀
Q: How does YouTube resume video from the exact same timestamp across devices?
.
👉 Most of us think:
"Browser saves timestamp in localStorage" 🤔
.
💀 localStorage works only on ONE device
👉 Then how does YouTube sync across phone, laptop & TV?
---
🔁 What Actually Happens
1️⃣ Progress Tracking ⏱️
👉 While watching, YouTube tracks:
✔ Current timestamp
✔ Video ID
✔ User ID
✔ Watch duration
.
👉 Pause at 17:43 → progress captured instantly
.
2️⃣ Debouncing (Scale Optimization) ⚡
👉 YouTube does NOT save progress every second
💀 Millions of users × every second = DB overload
.
✅ Instead:
✔ Wait few seconds
✔ Batch progress updates
✔ Reduce API calls massively
.
3️⃣ Async Event Flow 📬
Progress Event → Kafka → Workers → Redis + DB
.
✔ Scalable
✔ Fault tolerant
✔ Handles millions of viewers simultaneously
.
4️⃣ Redis + Database Storage 🚀
✔ Redis → latest timestamp (fast reads)
✔ Database → long-term persistence
.
Example:
watch:U101:V55 → 17:43
.
👉 Redis gives near-instant resume across devices ✅
.
5️⃣ Cross-Device Resume 🔄
👉 Open same video on another device:
✔ Backend fetches latest timestamp
✔ Returns 17:43 instantly
✔ Video resumes automatically
.
👉 Works across:
✔ Mobile
✔ Laptop
✔ Smart TV
✔ Tablet
.
6️⃣ Offline Handling 📡
👉 Internet gone mid-video?
✔ Progress cached locally
✔ Sync happens automatically when internet returns
✔ Latest timestamp wins
---
🎯 Key Point
Watch → Debounce → Kafka → Redis/DB → Resume Anywhere

---

<a id="q-81" name="q-81"></a>
### Question 81: So the interview will ask you, how does Zumato let you claim in order that someone else just cancelled?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1409737247589876/)* · [⬆ Top](#top)

Can you answer this Frontend System Design Question?

[Audio Transcript]
So the interview will ask you, how does Zumato let you claim in order that someone else just cancelled? Most people think Zumato simply restarts the order but the food is already packed and the delivery partner has already left with it. So that food is sitting on a bike somewhere and someone has to get it fast. Zumato shows the cancelled order to the users within 3kms of the delivery partner but only for a few minutes so the food stays fresh. The person who cancelled cannot say it and neither can the people near them. But what if two people tap claim at the very same second? Claiming has to be one atomic step. Check that the order is still available and market has taken together. The first request wins and everyone else watches the offer disappear. Follow for more such system design questions.

---

<a id="q-82" name="q-82"></a>
### Question 82: 💬 Interview Follow-up: Which component would become the bottleneck as traffic grows to 1 billion users?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1743057853794561/)* · [⬆ Top](#top)

🚀 Answer

To serve 300M users with <100ms latency, use a two-stage recommendation architecture.

✅ Capture user events (clicks, views, purchases) using Kafka.

✅ Generate candidate items with a Vector Database based on user embeddings.

✅ Rank only the top candidates using an ML Ranking Model.

✅ Cache frequently accessed recommendations in Redis to reduce response time.

✅ Continuously retrain models offline while serving personalized recommendations online.

Key Interview Point:
Never rank millions of items in real time. Retrieve a small set of candidates first, then rank them. This is how large-scale recommendation systems achieve both speed and accuracy.

💬 Interview Follow-up: Which component would become the bottleneck as traffic grows to 1 billion users?

---

<a id="q-83" name="q-83"></a>
### Question 83: how do distributed systems decide which node becomes the leader?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1978248353049072/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If there’s no central authority... how do distributed systems decide which node becomes the leader?”

🧠 BEGINNER EXPLANATION
Imagine a group project with no teacher.
Someone has to coordinate.
But what if:
Two people claim leadership at the same time?
Chaos.
So the group agrees:
Whoever writes their name first on the board
becomes the leader.
If that person leaves,
someone else writes their name.
That’s leader election.

⚙️ TECHNICAL BREAKDOWN
In distributed systems:
• Many nodes are running
• Only one should perform critical tasks
• Others act as followers
How they decide:
1️⃣ All nodes try to acquire a shared lock
2️⃣ Only one succeeds
3️⃣ That node becomes leader
4️⃣ Others monitor it
If leader crashes:
• Lock expires
• New election happens
In Kubernetes:
Leader election often uses
etcd (distributed key-value store).
It guarantees:
Only one valid leader at a time.

🚀 SYSTEM LEVEL INSIGHT
Why leader election is critical:
• Task scheduling
• Distributed cron jobs
• Coordination tasks
• Avoiding duplicate work
Without it:
Two nodes may:
• Process same job
• Send duplicate notifications
• Corrupt shared state
Trade-off:
• Strong coordination
• Slight overhead
• Need failure detection
Distributed systems are about coordination under uncertainty.

🎯 INTERVIEW FLEX
Leader election ensures a single active coordinator in a distributed system using consensus or distributed locking mechanisms, preventing split-brain scenarios and duplicate execution of critical tasks.

🔥 FINAL TRUTH
Without leader election,
distributed systems become distributed chaos.

---

<a id="q-84" name="q-84"></a>
### Question 84: Which architectural level would you evaluate first, and why?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1630286492025936/)* · [⬆ Top](#top)

🏗️ The 4 Levels of Architectural Thinking

Great software architects don’t just think about code. They know when to zoom in and when to zoom out. 🚀

Here are the 4 levels every software engineer should understand:

1️⃣ Implementation — Will it work?
Focus on code quality, reliability, security, and scalability.

2️⃣ System — How does it all fit together?
Understand dependencies, failure paths, integrations, and the impact of change.

3️⃣ Organization — Can we make it work here?
Consider team capabilities, ownership, skills, and delivery realities.

4️⃣ Enterprise — Should we be doing this at all?
Align architecture with business strategy, investment, reuse, and long-term impact.

💡 Engineering leader takeaway:
The best architectural decision isn’t always the most technically elegant one. It’s the one that solves the right problem at the right level.

🎯 Interview challenge:
You’re designing a new microservices platform. Which architectural level would you evaluate first, and why?

---

<a id="q-85" name="q-85"></a>
### Question 85: Why does your neighbor shouts six before you even see it on your screen?

> *Source: [Roadside Coder](https://www.facebook.com/reel/1895106755196465/)* · [⬆ Top](#top)

Can you answer this Frontend System Design Question?

[Audio Transcript]
Why does your neighbor shouts six before you even see it on your screen? Most people blame it on slow internet, but even a faster connection won't fix it, because the delay is added before the video even reaches you. This question can come up in a front-end system design round for a live streaming app. So this is how you explain it. Live video is cut into small segments, usually two to ten seconds long and each one must be fully made before it can be sent. Then your player holds a few of them in a buffer, so one slow moment doesn't freeze the match. That puts a typical stream anywhere from 5 to 30 seconds behind the action, while cable or satellite is around 5 seconds. So streaming apps trade delay for smoothness. Low latency formats use much smaller pieces to bring it down to a few seconds. Follow for more such system design questions.

---

<a id="q-86" name="q-86"></a>
### Question 86: What happens if your Load Balancer itself goes down?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1597135838540559/)* · [⬆ Top](#top)

System Design — Episode 03 🚀

What happens if your Load Balancer itself goes down?

In this episode, we solve that problem by understanding High Availability for Load Balancers.

What you'll learn:
Single Point of Failure
Why we need multiple Load Balancers
Active-Passive architecture
Failover and heartbeat
Active-Active architecture
Pros & cons of both approaches
Active-Active vs Active-Passive
Real-world System Design considerations

This is a problem-first System Design series where we build the architecture step by step.

EP01 — Scalability ✅
EP02 — Load Balancer ✅
EP03 — Active-Active vs Active-Passive ← You are here
EP04 — DNS Routing

---

<a id="q-87" name="q-87"></a>
### Question 87: Load Balancer aur Reverse Proxy same hain?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1483779707133669/)* · [⬆ Top](#top)

System Design interviews mein ye difference samajhna important hai!

🔹 **Load Balancer:** Traffic ko multiple server instances mein distribute karta hai.

🔹 **Reverse Proxy:** Client ki requests receive karke appropriate backend tak forward karta hai.

🔥 Interesting fact: Nginx dono kaam kar sakta hai!

Yaad rakho — difference technology ka nahi, responsibility ka hai.

---

<a id="q-88" name="q-88"></a>
### Question 88: Layer 11: Load Balancing and Scaling Bottlenecks at 100 Users

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1009064198239359/)* · [⬆ Top](#top)

**The Problem / Risk:**
An application that runs smoothly for 10 users can slow down at 100 users and fail completely at 1,000 concurrent users when load balancing and scaling are missing. Common failure points include:
- **Database Connection Exhaustion:** Postgres has a default limit of roughly 100 connections. Without connection pooling, each user opens a new connection, exhausting the limit quickly and returning errors.
- **Serverless Cold-Start Stampedes:** On platforms like Vercel or Netlify, idle serverless functions spin down. When traffic spikes, they all spin up simultaneously, taking seconds instead of milliseconds and jamming requests.
- **External API Rate Limits:** Third-party services like OpenAI and Stripe enforce rate limits. If 100 users trigger AI calls simultaneously, partial failures occur unpredictably across users.

**Solution / Hardening Steps:**
1. **Enable Connection Pooling:** Configure pooling so database connections are shared efficiently across users rather than opening one per request.
2. **Queue Expensive Operations:** Offload heavy or rate-limited tasks (such as AI calls) into a queue so they do not all fire at once.
3. **Configure Auto-Scaling:** Enable auto-scaling if your hosting platform supports it.

**Key Takeaway:**
Scaling at this stage is not about handling a million users—it is about surviving 100 concurrent users without falling over.

---

<a id="q-89" name="q-89"></a>
### Question 89: What would you do as an Engineering Leader?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2866056773779868/)* · [⬆ Top](#top)

🔥 Scenario-Based Engineering Leadership Question

Your company has 10 engineering teams, and a critical feature requires changes across 5 teams. Every team has different priorities, and the feature keeps getting delayed because of dependencies.

What would you do as an Engineering Leader?

💡 Answer:
Don’t solve every dependency with more meetings.

First identify the real bottleneck — architecture, service boundaries, API contracts, shared databases, or team ownership.

Then establish clear ownership + stable API/event contracts + backward compatibility + independent deployment boundaries.

The goal is to let teams work independently while still delivering one cohesive product.

🎯 Leadership Insight:
Great engineering leaders don’t just manage dependencies — they design systems and teams to reduce unnecessary dependencies.

---

<a id="q-90" name="q-90"></a>
### Question 90: Microservices adopt kiye... — ya microservices?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2280679149127518/)* · [⬆ Top](#top)

Microservices adopt kiye...
Aur deployments slow hone lage.

Initially sab perfect lagta hai:
scalability, independent services, clean architecture...

But production reality different hoti hai.

Multiple services coordinate karo...
cross-service debugging karo...
aur kabhi kabhi pata bhi nahi chalta actual issue kis service mein hai.

Microservices powerful hain.
But operational complexity bhi quietly increase kar dete hain.

Kabhi kabhi simple architecture...
fast engineering teams create karta hai.

Honestly...
Monolith zyada painful tha...
ya microservices?

microservices architecture, backend engineering, distributed systems, monolith vs microservices, deployment issues, production debugging, scalable systems, software architecture, backend developer, engineering complexity, system design, distributed debugging, deployment failures, scalability problems, tech leadership

---

<a id="q-91" name="q-91"></a>
### Question 91: As an Engineering Leader, how would you approach the migration?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1492492095972978/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Question

Interviewer:
Your company is planning to migrate a critical monolithic banking application to microservices. Several engineers suggest breaking it into 30–40 services immediately.

As an Engineering Leader, how would you approach the migration?

💡 Answer

I would not start by splitting the monolith based on technical layers such as UserService, DatabaseService, or UtilityService.

I’d first identify business capabilities, domain boundaries, data ownership, and team ownership.

1️⃣ Understand the Current System

Identify:

- Critical business flows
- Module dependencies
- Database coupling
- High-change areas
- Performance bottlenecks
- Deployment pain points

2️⃣ Define Bounded Contexts

Group functionality around business capabilities, not just technical components.

**Flow:** `Monolith → Domain & Dependency Analysis → ┌──────────┼──────────┐`

↓ ↓ ↓
Payments  Orders  Customer
↓ ↓ ↓
Independent Services

3️⃣ Use the Strangler Pattern

Don’t rewrite everything at once.

Gradually extract one capability at a time while the monolith continues serving the remaining functionality.

4️⃣ Establish Data Ownership

Each extracted service should progressively own its data and business rules instead of creating multiple services that all directly access the same database.

🎯 Leadership-Level Insight

The goal isn’t:

“Convert the monolith into 40 microservices.”

The goal is:

“Create independent business capabilities that can evolve, deploy, and scale independently without unnecessary organizational and technical coupling.”

👉 Key concept:
Domain Boundaries → Team Ownership → Incremental Extraction → Independent Deployment

---

<a id="q-92" name="q-92"></a>
### Question 92: How to Migrate Off a SaaS Stack Using Parallel V1/V2 Execution

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2126441581328711/)* · [⬆ Top](#top)

Instead of a risky rip-and-replace cutover, use a parallel migration strategy that treats your existing SaaS tools (V1) as the source database while building the AI-native stack (V2) on top:

1. **Keep V1 Running:** Leave current platforms operational so nothing breaks during the transition.
2. **Ingest and Cleanse Data:** Build connectors to scrape operational data from V1 platforms and cleanse it upon ingestion.
3. **Train a Domain Model:** Fine-tune an open-weight model on your cleansed business history.
4. **Run in Parallel & Phase Out:** Operate V1 and V2 side by side, then retire V1 gradually once V2 reliably handles the workload.

**Key Takeaway:** Migrating to an AI-native stack is a gradual parallel progression rather than a single high-risk cutover.

---

<a id="q-93" name="q-93"></a>
### Question 93: 1️⃣ Rate Limiting First Line of Defense — Attack vector DDoS?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2406840176444323/)* · [⬆ Top](#top)

1️⃣ Rate Limiting (First Line of Defense)
Apply IP/user/token-based throttling using API Gateway or Nginx.
Limit requests per second per client.
2️⃣ Enable WAF / Bot Protection
Use Web Application Firewall rules to block malicious patterns, bad IP ranges, and bot signatures.
3️⃣ Circuit Breaker + Load Shedding
If traffic crosses threshold:
Reject low-priority requests (HTTP 429)
Protect core services from cascading failure
4️⃣ Auto Scaling
Scale horizontally (Kubernetes HPA / ASG) to absorb legitimate traffic spikes.
5️⃣ Authentication Enforcement
Reject unauthenticated requests early at gateway layer.
6️⃣ Monitoring + Alerting
Track:
RPS spike
Error rate
CPU/Memory saturation
Latency increase
7️⃣ Post-Incident Analysis
Identify:
Attack vector (DDoS? Bot spam?)
Vulnerable endpoint
Missing throttling rules
⚙️ Golden Rule:
Never let fake traffic reach your database layer.
Design for resilience, not reaction.

---

<a id="q-94" name="q-94"></a>
### Question 94: Monolith vs. Microservices Architecture

> *Source: [The SeniorDev Diaries](https://www.facebook.com/reel/1876207643373792/)* · [⬆ Top](#top)

- **Structure & Data Ownership:** A monolith bundles UI, business logic, and data access in one app sharing one database; microservices split the app into small services routed by an API Gateway where each service owns its data.
- **Deployment:** Changing one line in a monolith requires redeploying everything; in microservices, only the modified service is shipped.
- **Scaling:** Under heavy load (e.g., payments during a sale), a monolith scales copies of the entire app, while microservices scale only the payments service.
- **Fault Isolation:** A crash can bring down an entire monolith; with microservice isolation, an email service failure leaves checkout working.
- **Trade-offs & When to Use:** Microservices introduce network failures, more moving parts, and harder testing/debugging—so small teams should start with a monolith and split when growth demands it.

---

<a id="q-95" name="q-95"></a>
### Question 95: WHAT MOST PEOPLE THINK — ⚔️ CAN YOU ANSWER THIS?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1003791705530375/)* · [⬆ Top](#top)

❌ WHAT MOST PEOPLE THINK
“Create separate apps / code for each client”
That doesn’t scale.
👉 Maintenance nightmare
👉 Deployment chaos

🧠 WHAT ACTUALLY HAPPENS
You don’t change code.
👉 You change configuration

⚙️ HOW IT WORKS (SIMPLE)
Each company (tenant) has its own config:
• enabled features
• UI settings
• limits & permissions
• branding
Stored in:
👉 database / config service

🚀 REAL FLOW
User logs in → system identifies tenant → loads config → app behaves accordingly
Same code... different experience

🔥 EXAMPLE
Company A:
• dark theme
• payments enabled
Company B:
• light theme
• no payments
👉 same backend, different behavior

⚠️ WHERE IT GETS INTERESTING
This enables:
• feature flags
• A/B testing
• custom plans
• instant changes (no redeploy)

🎯 INTERVIEW FLEX
Config-based systems allow dynamic behavior by storing tenant-specific settings, enabling a single codebase to serve multiple clients with customized experiences.

🔥 FINAL TRUTH
Great systems don’t change code for users.
They change configuration.

⚔️ CAN YOU ANSWER THIS? 🏆
Where would you store tenant configs to ensure fast access and scalability?

---

<a id="q-96" name="q-96"></a>
### Question 96: Multi-Tenant Isolation: Custom Schema Extensions, Compute, and Migrations

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1385070490426483/)* · [⬆ Top](#top)

**The Problem / Risk:**
Adding a custom column to a shared database schema for a single tenant forces every other tenant's queries, migrations, backups, and restores to carry unused fields—degrading query performance across the platform (e.g., slowing other clients' queries by 40%) and compounding schema tech debt.

**Solution / Hardening Steps:**
1. **Use Per-Tenant Schema Extensions:** Store custom fields outside the core schema in a tenant-scoped metadata table or `JSONB` column, and join or read them at query time only for the requesting tenant.
2. **Isolate Heavy Tenant Compute:** Run expensive, tenant-specific workloads (such as reports scanning millions of rows) on tenant-scoped workers or queues so one tenant's compute spike does not degrade real-time performance for others.
3. **Separate Core and Tenant Migration Paths:** Keep core schema migrations backwards compatible while running extension-layer changes per tenant so one client's schema evolution never forces system-wide downtime or deployments.

**Key Takeaway:**
Support client-specific customization architecturally through extension layers, isolated compute queues, and decoupled migrations rather than polluting shared schemas.

---

<a id="q-97" name="q-97"></a>
### Question 97: As an Engineering Leader, how would you design the architecture to prevent one service failure from becomin...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1499821231906446/)* · [⬆ Top](#top)

**Full Question:** As an Engineering Leader, how would you design the architecture to prevent one service failure from becoming a cascading outage?

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your platform has 20 microservices, and one service goes down unexpectedly. Within minutes, several other services also start failing because they depend on it.

As an Engineering Leader, how would you design the architecture to prevent one service failure from becoming a cascading outage?

💡 Answer

I would focus on failure isolation and graceful degradation rather than assuming every service will always be available.

1️⃣ Define dependency boundaries

Identify critical synchronous dependencies and minimize unnecessary service-to-service calls.

2️⃣ Add resilience patterns

Use:

- Timeouts — never wait indefinitely
- Circuit breakers — stop calling unhealthy services
- Bulkheads — isolate resources between dependencies
- Retries with exponential backoff + jitter — only for transient failures
- Rate limiting — prevent overload

Service A
│
├── Timeout
├── Circuit Breaker

**Flow:** `├── Bulkhead → Service B ❌ → Fallback / Degraded Response`

3️⃣ Prefer asynchronous communication where appropriate

If Service A doesn’t need an immediate response from Service B, use Kafka/RabbitMQ/SQS-style messaging to reduce runtime coupling.

4️⃣ Build observability

Track dependency latency, error rates, saturation, distributed traces, and service-level indicators so teams can identify the failure path quickly.

🎯 Leadership-Level Insight

A strong engineering leader shouldn’t ask:

“How do we make every service highly available?”

The better question is:

“How do we ensure one component’s failure doesn’t become the entire platform’s failure?”

👉 Key concept:
Failure Isolation + Resilience + Graceful Degradation + Observability

---

<a id="q-98" name="q-98"></a>
### Question 98: As an Engineering Leader, how would you prevent overselling while maintaining high throughput?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/954281557736905/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:

Your e-commerce platform runs multiple microservices. During a flash sale, thousands of customers try to purchase the last 100 units of a product simultaneously. Some customers receive successful orders even though inventory has already been exhausted.

As an Engineering Leader, how would you prevent overselling while maintaining high throughput?

💡 Answer: Atomic Inventory Reservation

I would enforce inventory consistency at the database level rather than relying on application-side checks.

1️⃣ Use an atomic inventory update

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = ?
AND quantity > 0;

If the update affects zero rows, no inventory is available. The application must check the affected-row count before confirming the reservation.

2️⃣ Introduce inventory reservations

Temporarily reserve stock during checkout and release it if payment fails or the reservation expires.

3️⃣ Handle distributed failures

Use idempotency keys, reliable events, and a Saga workflow to coordinate inventory and payment operations.

**Flow:** `Customer Order → Atomic Stock Reservation → Payment Processing`

↙ ↘
Success  Failure
↓ ↓
Confirm  Release Stock
Reservation

4️⃣ Design for flash-sale traffic

Use queueing, rate limiting, and controlled concurrency to protect the inventory service and database.

🎯 Leadership Insight

A strong engineering leader doesn’t rely on faster servers to solve a consistency problem.

The goal is to protect business invariants first, then scale throughput without compromising correctness.

👉 Key concept: Atomic Updates + Reservations + Idempotency + Controlled Concurrency

---

<a id="q-99" name="q-99"></a>
### Question 99: How would you prevent one customer from consuming all resources in a multi-tenant SaaS platform?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1129681709643558/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you prevent one customer from consuming all resources in a multi-tenant SaaS platform?

🎯 Scenario: Your Java SaaS application serves 500 enterprise customers. Suddenly, one tenant generates 70% of all API requests, slowing down the platform for everyone else.

💡 How would you solve this?

1️⃣ Tenant-Level Rate Limiting: Set request limits based on each tenant’s plan and usage.

2️⃣ Resource Quotas: Control concurrent requests, thread usage, and background jobs per tenant.

3️⃣ Workload Isolation: Use separate queues or worker pools for critical workloads.

4️⃣ Fair Scheduling: Prevent one tenant’s backlog from starving other customers.

5️⃣ Monitor Usage: Track latency, throughput, and resource consumption per tenant.

🏗️ Architecture: API Gateway → Tenant Quotas → Fair Scheduler → Isolated Workers

🎯 Leadership Insight: A scalable multi-tenant system must provide not just high throughput, but also fair resource allocation.

💬 YOUR TURN — INTERVIEW CHALLENGE!

One tenant consumes 70% of your API capacity. What’s your best first step?

A) Scale every service immediately
B) Block the tenant permanently
C) Apply tenant-aware rate limits and resource quotas
D) Increase the database connection pool

---

<a id="q-100" name="q-100"></a>
### Question 100: How would you prevent this race condition?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/28081441058200078/)* · [⬆ Top](#top)

🤖 AI INTERVIEW CHALLENGE

🚨 PRODUCTION SCENARIO

Two AI Agent requests attempt to refund the same order simultaneously.

Both check the order status.

Both see: REFUND NOT PROCESSED

Both initiate a refund. 💥

How would you prevent this race condition?

✅ ANSWER:

1️⃣ Enforce atomic state transitions
Only one request should be able to claim the refund operation.

2️⃣ Use idempotency keys
Duplicate requests for the same business operation must not create duplicate refunds.

3️⃣ Add database constraints or locking
Use suitable transactions, optimistic locking, or unique constraints to prevent conflicting updates.

4️⃣ Verify the final payment status
Don’t assume a request succeeded just because it was accepted.

5️⃣ Keep safeguards in the backend
Never rely on the LLM to coordinate concurrent financial actions.

🎯 INTERVIEW TIP:

Check-then-act is unsafe when concurrent requests are possible.

Enforce the business invariant atomically in the backend.

💬 INTERVIEW CHALLENGE:

Two requests arrive with different request IDs but target the same order refund.

Are idempotency keys alone enough?

👇 YES or NO — and what else would you enforce?

---

[⬅ Prev: ⚙️ Part 2 Security](../part-2-backend/05-cyber-and-application-security.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 2 ➡](01-system-design-distributed-architecture-p2.md)
