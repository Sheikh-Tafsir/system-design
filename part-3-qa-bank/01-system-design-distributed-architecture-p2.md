<a id="top"></a>
# 1. System Design & Distributed Architecture (Part 2 of 5)

[⬅ Prev: Page 1](01-system-design-distributed-architecture-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 3 ➡](01-system-design-distributed-architecture-p3.md)

- **Page:** 2 of 33 | **Questions:** `Q101–Q200` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q1–100`)](01-system-design-distributed-architecture-p1.md) · **Part 2 (`Q101–200`)** · [Part 3 (`Q201–300`)](01-system-design-distributed-architecture-p3.md) · [Part 4 (`Q301–400`)](01-system-design-distributed-architecture-p4.md) · [Part 5 (`Q401–480`)](01-system-design-distributed-architecture-p5.md)

<details>
<summary><strong>📑 Questions on This Page (Q101–Q200)</strong> — click to expand jump links</summary>

101. [Question 101: How would you prevent a slow external API from affecting your entire payment platform?](#q-101)
102. [Question 102: How would you prevent one slow microservice from bringing down your entire application?](#q-102)
103. [Question 103: INTERVIEWER: — How does the system stop them?](#q-103)
104. [Question 104: 🎯 Interview Challenge: If one downstream microservice becomes unavailable, how would you prevent cascading ...](#q-104)
105. [Question 105: How do you prevent data loss during concurrent real-time document editing?](#q-105)
106. [Question 106: why would sticky sessions still cause problems?](#q-106)
107. [Question 107: During a traffic surge, would you prioritize rate limiting or throttling to maintain high availability?](#q-107)
108. [Question 108: 🤖 AI INTERVIEW CHALLENGE — How would you recover safely?](#q-108)
109. [Question 109: How do you eliminate international latency with a multi-region architecture?](#q-109)
110. [Question 110: If we have multiple Load Balancers, how does the user know which one to connect to?](#q-110)
111. [Question 111: Your API grew from 1K to 1M requests/sec. What changes architecturally?](#q-111)
112. [Question 112: How would you manage service discovery when hundreds of microservice instances are dynamically scaling?](#q-112)
113. [Question 113: As an Engineering Leader, how would you design data sharing without creating tight coupling between services?](#q-113)
114. [Question 114: Would simplicity beat microservices at this scale today?](#q-114)
115. [Question 115: What happens when TWO databases think they are PRIMARY?](#q-115)
116. [Question 116: As an Engineering Leader, how would you address this without slowing down the teams with excessive governance?](#q-116)
117. [Question 117: Like who is logged in, or what is in your card?](#q-117)
118. [Question 118: The leader must copy it to the replicas, the real question is, when does it say done?](#q-118)
119. [Question 119: Three Quick Fixes to Survive Your First 100 Concurrent Users](#q-119)
120. [Question 120: When two microservices communicate, the choice depends on latency, coupling, reliability, and scale. — Need...](#q-120)
121. [Question 121: Tired of learning System Design as a collection of random concepts?](#q-121)
122. [Question 122: What’s the system design behind Hotstar that prevented it from crashing?](#q-122)
123. [Question 123: System Design interview mein requirements aur capacity estimation ke baad, next step kya hona chahiye?](#q-123)
124. [Question 124: Most developers are taught how to write code. — ❓ What fails first?](#q-124)
125. [Question 125: The 13-Layer Production Tech Stack Checklist](#q-125)
126. [Question 126: Three-Layer Rate Limiting Architecture for Production APIs](#q-126)
127. [Question 127: Users 1,000 se 1 lakh ho jaayein, toh tumhara backend handle kar paayega?](#q-127)
128. [Question 128: What happens if you add just ONE new database server?](#q-128)
129. [Question 129: What is Backpressure in systems?](#q-129)
130. [Question 130: What is Bulkhead Pattern in Microservices?](#q-130)
131. [Question 131: What is Circuit Breaker Pattern?](#q-131)
132. [Question 132: What is CQRS Command Query Responsibility Segregation and why do high-scale applications use it?](#q-132)
133. [Question 133: what is micro services architecture micro services means you build one product as many small services each ...](#q-133)
134. [Question 134: N Tier Architecture — What is N tier architecture?](#q-134)
135. [Question 135: If an interviewer asks you, what is Resilience 4J?](#q-135)
136. [Question 136: What is Saga Pattern in Microservices?](#q-136)
137. [Question 137: What is service oriented architecture or SOA?](#q-137)
138. [Question 138: Throughput in System Design What is RPS?](#q-138)
139. [Question 139: If you send a WhatsApp message in a group with 100 members... is it 1 DB write or 100 DB writes? 🤔](#q-139)
140. [Question 140: Should every failed request be retried?](#q-140)
141. [Question 141: When Should You Unbundle Supabase Into Separate Services?](#q-141)
142. [Question 142: Where should you implement Rate Limiting?](#q-142)
143. [Question 143: Eventual Consistency is one of the most misunderstood concepts in system design. — Where would you use it?](#q-143)
144. [Question 144: Why do AI-generated apps fail under concurrent user load?](#q-144)
145. [Question 145: So why do companies still prefer horizontal scaling?](#q-145)
146. [Question 146: 🎯 Interview Question — What went wrong?](#q-146)
147. [Question 147: Layer 2: Why Your Frontend Should Never Talk Directly to the Database](#q-147)
148. [Question 148: Maine aaj ek candidate se pucha — agar DNS traffic distribute kar sakta hai, toh Load Balancer ki zarurat k...](#q-148)
149. [Question 149: Why don't companies expose Spring Boot applications directly to the internet?](#q-149)
150. [Question 150: Why does OTP sometimes arrive AFTER expiry? 💀](#q-150)
151. [Question 151: Ever clicked Pay button and it keeps loading forever?](#q-151)
152. [Question 152: Sounds backward? It’s actually smart strategy. Let’s decode it — but startups begin with Monolith?](#q-152)
153. [Question 153: Why is statelessness important when running multiple Spring Boot replicas behind a load balancer?](#q-153)
154. [Question 154: The API Wall: Why Apps Freeze Under Concurrent API Calls](#q-154)
155. [Question 155: Why do companies use Retry with Exponential Backoff instead of retrying immediately?](#q-155)
156. [Question 156: You upload ONE video to YouTube. Why does YouTube store multiple copies?](#q-156)
157. [Question 157: What is If you picked a great job, and how does it work?](#q-157)
158. [Question 158: The Advent of System Design is FREE and coming SOON — How does it work and what are the key takeaways?](#q-158)
159. [Question 159: Here's my 45-minute system design studying routine — How does it work and what are the key takeaways?](#q-159)
160. [Question 160: Internships Website that every student should know — How does it work and what are the key takeaways?](#q-160)
161. [Question 161: What is Devmaxx Leagues out now, and how does it work?](#q-161)
162. [Question 162: What to practice to land a Software Engineering job?](#q-162)
163. [Question 163: These free tech certifications can help you learn in-demand skills — How does it work and what are the key ...](#q-163)
164. [Question 164: What are the most common system design interview questions?](#q-164)
165. [Question 165: What system design concepts are the most important to you?](#q-165)
166. [Question 166: What if the user wants to compress eight files?](#q-166)
167. [Question 167: How do you write like a senior engineer?](#q-167)
168. [Question 168: System design has four levels, starting with a single stack guy — How does it work and what are the key tak...](#q-168)
169. [Question 169: What is Big Tech SWE Interview Process, and how does it work?](#q-169)
170. [Question 170: Okay, but I can't configure the ISP's router, right?](#q-170)
171. [Question 171: Always prioritize restoring service. — So how do you actually do this?](#q-171)
172. [Question 172: Why do software engineers still use VIM in 2025?](#q-172)
173. [Question 173: My first year of college is a CS major — How does it work and what are the key takeaways?](#q-173)
174. [Question 174: Okay, but hypothetically, how would somebody get all the machines to perform this attack?](#q-174)
175. [Question 175: Okay, how about for chats that are reported by a human or don't exactly meet the denial list criteria?](#q-175)
176. [Question 176: Go wish @jobless.sean luck with his job search — Have you guys seen this trend?](#q-176)
177. [Question 177: Why do people switch to microservices?](#q-177)
178. [Question 178: Okay, what does a current architecture look like?](#q-178)
179. [Question 179: Why do people contribute to Open Source Software?](#q-179)
180. [Question 180: Why can't you just let people web scrape your website?](#q-180)
181. [Question 181: What is I left Amazon, and how does it work?](#q-181)
182. [Question 182: Now, how do you find out who has what files or join one of these peer-to-peer networks?](#q-182)
183. [Question 183: How do you host your application?](#q-183)
184. [Question 184: Okay, and how about eventual consistency?](#q-184)
185. [Question 185: Okay, what happens when a user uploads a video?](#q-185)
186. [Question 186: Number three is specific question asking, oh, how do I do X?](#q-186)
187. [Question 187: How should I approach a system design interview?](#q-187)
188. [Question 188: How the heck are we going to build and develop these five different services?](#q-188)
189. [Question 189: How does the system find everyone a driver in seconds?](#q-189)
190. [Question 190: What is You’re not bad at coding, and how does it work?](#q-190)
191. [Question 191: System Design: What are Architectural Trade-offs and why do they matter?](#q-191)
192. [Question 192: Most developers don’t struggle with System Design because it’s too difficult — How does it work and what ar...](#q-192)
193. [Question 193: Its a real time scenario and real time system design question of a bank — How does it work and what are the...](#q-193)
194. [Question 194: Uber : Stateless Design - New OTP + ride id check - prevent replay attack — How does it work and what are t...](#q-194)
195. [Question 195: Day26/30-365 like follow and save for more such content — How does it work and what are the key takeaways?](#q-195)
196. [Question 196: Yes, those concepts do come, but not in distributed system — How does it work and what are the key takeaways?](#q-196)
197. [Question 197: When one microservice fails in a transaction flow — How does it work and what are the key takeaways?](#q-197)
198. [Question 198: What is System Design interviews, and how does it work?](#q-198)
199. [Question 199: In our project we follow a Microservice Architecture where the application is split into small independent ...](#q-199)
200. [Question 200: Dynamic Pricing / Yield Management – Airlines and ride-hailing apps use algorithms to adjust prices in real...](#q-200)

</details>

---

<a id="q-101" name="q-101"></a>
### Question 101: How would you prevent a slow external API from affecting your entire payment platform?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2108822899834593/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you prevent a slow external API from affecting your entire payment platform?

🎯 Scenario: Your Java microservices application integrates with an external payment gateway. Suddenly, the gateway’s response time increases from 300 ms to 8 seconds. Your application threads remain occupied, requests time out, and customers start retrying payments.

💡 How would you handle this?

1️⃣ Set Strict Timeouts: Configure connection and response timeouts based on your latency requirements.

2️⃣ Apply Circuit Breakers: Temporarily stop calls when failure thresholds are exceeded, allowing the dependency to recover.

3️⃣ Control Concurrency: Limit simultaneous gateway requests so slow responses cannot exhaust application resources.

4️⃣ Protect Payment Integrity: Use idempotency keys and verify transaction status before retrying uncertain payment outcomes.

5️⃣ Design Safe Recovery: Monitor gateway health and gradually restore traffic when the service recovers.

🏗️ Architecture Flow:

**Flow:** `Payment API → Timeout & Circuit Breaker → Payment Gateway → Safe Failure & Status Verification`

🎯 Engineering Leader Insight: A timeout does not mean a payment failed. The gateway may have processed it even if your application never received the response. Design for uncertain outcomes, not just visible errors.

💬 YOUR TURN — WHAT WOULD YOU DO?

The gateway times out, but you don’t know whether the customer was charged. What’s your next step?

A) Immediately retry the payment
B) Mark the payment as failed
C) Check the payment status using the same idempotency key or reconciliation process
D) Ask the customer to pay again

---

<a id="q-102" name="q-102"></a>
### Question 102: How would you prevent one slow microservice from bringing down your entire application?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1337656128318212/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you prevent one slow microservice from bringing down your entire application?

🎯 Scenario: Your Java-based banking platform has five microservices. Suddenly, the Customer Profile service becomes slow. Payment, Account, and Transaction services depend on it, and request timeouts begin spreading across the system.

💡 How would you solve this production problem?

1️⃣ Set Timeouts: Define strict connection and response timeouts for every service-to-service call.

2️⃣ Circuit Breaker: Temporarily stop calls to an unhealthy service instead of repeatedly waiting for failures.

3️⃣ Bulkhead Isolation: Separate thread pools or concurrency limits so one failing dependency cannot consume all resources.

4️⃣ Graceful Degradation: Return cached or partial data when business rules permit. Never compromise critical payment validations.

5️⃣ Monitor Dependencies: Use distributed tracing, latency metrics, and alerts to identify failing services early.

🏗️ Architecture Flow:

Request → Payment Service → Circuit Breaker → Customer Profile Service

If the dependency fails, isolate the failure and protect the remaining services.

🎯 Engineering Leader Insight: Microservices do not automatically create resilience. Resilience comes from controlling dependencies and limiting failure propagation.

💬 YOUR TURN — WHAT WOULD YOU CHOOSE?

The Customer Profile service is timing out. What is the best first protection against cascading failure?

A) Increase every service’s timeout
B) Add retries without limits
C) Apply timeouts, circuit breakers, and concurrency limits
D) Restart all microservices

---

<a id="q-103" name="q-103"></a>
### Question 103: INTERVIEWER: — How does the system stop them?

> *Source: [DarpanSharma](https://www.facebook.com/reel/26871207572481346/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“One user starts hitting your API thousands of times per second.
How does the system stop them?”

🧠 BEGINNER EXPLANATION
Think of a nightclub.
The bouncer doesn’t let one person rush the door endlessly.
Each person is allowed only a certain number of entries within a time window.
If someone keeps trying?
They get blocked.
APIs do the same thing with rate limiting.

⚙️ TECHNICAL BREAKDOWN
Rate limiting restricts how many requests a client can make in a given time.
Common strategies:
🔹 Fixed Window
Example:
100 requests per minute.
Simple but can cause burst issues.
🔹 Sliding Window
Tracks requests over a moving time window.
More accurate control.
🔹 Token Bucket
Clients receive tokens over time.
Each request consumes a token.
If tokens run out → request rejected.
This allows controlled bursts.
🔹 Leaky Bucket
Requests enter a queue and are processed at a fixed rate.
Prevents sudden spikes.

🚀 SYSTEM LEVEL INSIGHT
Rate limiting is implemented at:
• API gateways
• load balancers
• reverse proxies
• application layer
Often stored in Redis for fast request counting.
Used to protect systems from:
• abuse
• bot traffic
• accidental overload

🎯 INTERVIEW FLEX
Rate limiting protects services by controlling request frequency per client using algorithms like token bucket or sliding window, ensuring fair usage and preventing resource exhaustion.

🔥 FINAL TRUTH
Without rate limiting, one aggressive client can take down your entire system.
Sometimes the safest request...
is the one you reject.

---

<a id="q-104" name="q-104"></a>
### Question 104: 🎯 Interview Challenge: If one downstream microservice becomes unavailable, how would you prevent cascading ...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1140890428325513/)* · [⬆ Top](#top)

**Full Question:** 🎯 Interview Challenge: If one downstream microservice becomes unavailable, how would you prevent cascading failures across the entire system?

🚀 12 Microservices Best Practices Every Backend Engineer Should Know!

Building microservices is easy. Building them to be scalable, resilient, maintainable, and production-ready is the real challenge.

Here are 12 essential practices every software engineer and engineering leader should understand:

1️⃣ Database per Service – Maintain independent data ownership and avoid tight coupling.

2️⃣ Bounded Context – Define clear domain boundaries and responsibilities.

3️⃣ CI/CD Pipeline – Automate build, testing, and deployment.

4️⃣ Circuit Breaker – Prevent cascading failures when downstream services become unavailable.

5️⃣ API Gateway – Centralize routing, authentication, rate limiting, and request management.

6️⃣ Observability – Use logs, metrics, and distributed tracing to understand system behavior.

7️⃣ Event-Driven Architecture – Enable asynchronous communication and loose coupling.

8️⃣ Saga Pattern – Manage distributed transactions through coordinated steps and compensating actions.

9️⃣ Containerization – Package services consistently for deployment across environments.

🔟 Stateless Services – Keep application instances stateless to support horizontal scaling.

1️⃣1️⃣ Contract Testing – Validate API compatibility between service consumers and providers.

1️⃣2️⃣ Service Discovery – Enable services to dynamically locate other services.

💡 Engineering Leader's Takeaway: Microservices are not just about splitting a monolith into smaller services. They are about designing independent, resilient systems with clear ownership and operational maturity.

🎯 Interview Challenge: If one downstream microservice becomes unavailable, how would you prevent cascading failures across the entire system?

Share your approach in the comments!

---

<a id="q-105" name="q-105"></a>
### Question 105: How do you prevent data loss during concurrent real-time document editing?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/884377027246277/)* · [⬆ Top](#top)

When two users edit and save the same document concurrently without conflict handling, the second save silently overwrites the first user's changes. Choose your conflict-resolution pattern based on the data type:

1. **Last Write Wins (LWW) for Low-Collaboration Data:** Attach a timestamp to each mutation and let the latest timestamp take priority. This is simple and works for settings pages and user profiles, but silently destroys data on shared dynamic documents.
2. **Operational Transforms (OT) or CRDTs for Collaborative Editing:** Use Conflict-Free Replicated Data Types (**CRDTs**) to merge concurrent edits mathematically without a central server. Libraries like **Yjs** provide collaborative text editing, shared arrays, and maps that plug into **Supabase Realtime** or a WebSocket server so users see changes instantaneously.
3. **Event Sourcing for Structured Business Logic:** Instead of overwriting current state, store every change as an immutable event (e.g., `User A changed field X to Y at timestamp T`, `User B changed field X to Z at timestamp T+1`) and replay events in order so conflicts remain visible, resolvable, and auditable.

**Key Takeaway:** Use Last Write Wins for simple state, CRDTs (like Yjs) for real-time collaborative editing, and Event Sourcing for auditable business data.

---

<a id="q-106" name="q-106"></a>
### Question 106: why would sticky sessions still cause problems?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1500775281385750/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If we add more servers behind a load balancer... why would sticky sessions still cause problems?”

🧠 BEGINNER EXPLANATION
Imagine 3 counters in a bank.
Normally:
Customers go to any available counter.
That’s good distribution.
Now imagine:
Once you go to Counter 1,
you must go to Counter 1 forever.
Even if Counter 2 and 3 are free.
That’s a sticky session.
Traffic is not evenly balanced anymore.

⚙️ TECHNICAL BREAKDOWN
🔹 Sticky Sessions
• Load balancer binds user to one server
• Session data stored in server memory
• All future requests go to same server
Problem:
• Uneven traffic distribution
• Harder failover
• If server crashes → session lost
• New servers don’t reduce load properly
Scaling becomes limited by busiest node.
🔹 Stateless APIs
• No session stored on server
• Each request contains full authentication info (like JWT)
• Any server can handle any request
Benefits:
• True horizontal scaling
• Easy failover
• Better load distribution
Load balancer can route freely.

🚀 SYSTEM LEVEL INSIGHT
Sticky sessions create hidden coupling:
User ↔ Specific server
Horizontal scaling works best when:
Request ↔ Any server
That’s why modern systems:
• Store sessions in Redis
• Use stateless JWT
• Avoid in-memory session storage
Scaling fails when state lives in the wrong place.

🎯 INTERVIEW FLEX
Sticky sessions bind client traffic to specific servers, limiting load distribution and reducing horizontal scalability.
Stateless APIs decouple session state from server instances, enabling true scale-out architectures.

🔥 FINAL TRUTH
Sticky sessions scale users.
Stateless systems scale servers.
Share with someone building backend systems.

---

<a id="q-107" name="q-107"></a>
### Question 107: During a traffic surge, would you prioritize rate limiting or throttling to maintain high availability?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1254632636581917/)* · [⬆ Top](#top)

Answer (System Design Perspective):
I would prioritize server-side throttling, while also enforcing client-side rate limiting.

Why throttling first?
Because the server owns availability. Throttling allows the system to:
Protect critical resources (CPU, memory, DB connections)
Degrade gracefully instead of failing hard
Apply priority rules (premium users, critical APIs)
Maintain SLOs during unpredictable spikes

Why rate limiting still matters?
Client-side quotas:
Prevent abuse and noisy neighbors
Reduce unnecessary load early
Improve cost efficiency

System design rule:
Rate limiting is preventive control.
Throttling is last-line defense.
Best architectures use both, but if I must choose one to protect uptime under surge — server-side throttling wins.

EngineeringManager

---

<a id="q-108" name="q-108"></a>
### Question 108: 🤖 AI INTERVIEW CHALLENGE — How would you recover safely?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2178277543107943/)* · [⬆ Top](#top)

🤖 AI INTERVIEW CHALLENGE

🚨 PRODUCTION SCENARIO

Your AI Agent coordinates an order across three services.

✅ Payment completed
✅ Inventory reserved
❌ Shipping service failed

The customer has been charged, but the order cannot proceed.

How would you recover safely?

✅ ANSWER:

1️⃣ Track the workflow state. Maintain a clear record of each completed step and the overall order status.

2️⃣ Use the Saga pattern. Coordinate the distributed workflow through explicit steps and defined recovery actions.

3️⃣ Apply compensating transactions. If the order cannot continue, release reserved inventory and initiate a refund when business rules require it.

4️⃣ Make retries idempotent. Repeated requests must not create duplicate payments, refunds, or inventory reservations.

5️⃣ Handle uncertain outcomes. If a service times out, check its authoritative transaction status before retrying or compensating. Reconcile incomplete workflows and alert on stuck orders.

🎯 INTERVIEW TIP:

A distributed transaction cannot always be rolled back with one database rollback. Use workflow state, idempotency, and compensating actions to recover safely.

💬 INTERVIEW CHALLENGE:

The payment API times out. You don’t know whether the customer was charged.

What should happen FIRST?

A) Immediately charge the customer again
B) Check the payment status using the original transaction or idempotency key
C) Mark the order as failed and forget the payment

---

<a id="q-109" name="q-109"></a>
### Question 109: How do you eliminate international latency with a multi-region architecture?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2767946723585036/)* · [⬆ Top](#top)

If an app runs on a single server in Virginia, distant users (e.g., in Singapore) can experience 3–5 second page loads due to geographic round-trip latency. Fix this without managing multi-server infrastructure:

1. **Serve Frontend Assets from the Edge:** Deploy your frontend to **Vercel** or **Cloudflare Pages**, which automatically distribute HTML, CSS, and JavaScript across 200+ global edge locations so static assets load from the nearest node.
2. **Add Regional Database Read Replicas:** Keep your primary database in one region (e.g., the US) and deploy **Supabase** read replicas in regions such as Frankfurt, Singapore, and Sydney. Because roughly 80% of database operations are reads, regional replicas eliminate most database latency for international users.
3. **Route API Traffic Geo-Aware at the Edge:** Use **Cloudflare Workers** or **Vercel Edge Middleware** (around 10 lines of code) to detect the user's region from the incoming request, routing read requests to the nearest replica and write requests to the primary database.

**Key Takeaway:** Combining edge-hosted frontends, regional read replicas, and geo-aware edge middleware delivers multi-region responsiveness without multi-primary server complexity.

---

<a id="q-110" name="q-110"></a>
### Question 110: If we have multiple Load Balancers, how does the user know which one to connect to?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1747535499874160/)* · [⬆ Top](#top)

Can DNS replace a Load Balancer? 🤔

In the previous episode, we learned how to make Load Balancers highly available using Active-Active and Active-Passive architectures.

But now a new question arises:

👉 If we have multiple Load Balancers, how does the user know which one to connect to?
👉 What happens if one Load Balancer goes down?
👉 If DNS can distribute traffic, why do we need a Load Balancer?

In this episode of the System Design Series, we explore DNS Routing and understand its core differences from a Load Balancer.

What You'll Learn:

✅ What is DNS Routing?
✅ DNS Round Robin
✅ DNS Weighted Routing
✅ DNS Health Checks and TTL
✅ DNS Caching and Failover Challenges
✅ Why DNS can't perform Least Connections routing
✅ DNS vs Load Balancer: Core Differences
✅ How Load Balancers handle backend traffic
✅ HTTP-level routing and backend server selection

We'll use real-world examples and a problem-first approach to understand how DNS and Load Balancers work together in scalable backend architectures.

🎯 The goal: Build strong System Design fundamentals, one problem at a time.

---

<a id="q-111" name="q-111"></a>
### Question 111: Your API grew from 1K to 1M requests/sec. What changes architecturally?

> *Source: [Cake Port](https://www.facebook.com/reel/1390884896520756/)* · [⬆ Top](#top)

Day 111 / 365 – Backend Interview Series🚀
Q: Your API grew from 1K to 1M requests/sec.
.
What changes architecturally?
What Actually Happens?
Going from 1K → 1M requests/sec isn't just about adding more servers.
.
At this scale, individual components can become bottlenecks:
❌ Application servers get overloaded
❌ Database becomes a bottleneck
❌ Network traffic increases massively
❌ Cache and connection limits become critical
❌ A single failure can affect millions of requests
.
How Would You Scale It?
1️⃣ Load Balancing + Horizontal Scaling
Put load balancers/API gateways in front and run multiple stateless application instances.
.
2️⃣ Add Caching
Use CDN and distributed caches like Redis to serve frequently requested data without hitting the application/database every time.
.
3️⃣ Protect the Database
Use:
Read replicas for read-heavy workloads
Proper indexing
Connection pooling
.
Partitioning/sharding when a single database can't handle the required scale
.
4️⃣ Move Heavy Work Asynchronously
Use Kafka/message queues for tasks that don't need an immediate response.
.
5️⃣ Rate Limiting & Backpressure
Protect downstream services from traffic spikes and prevent one client from consuming all capacity.
.
6️⃣ Remove Single Points of Failure
Replicate critical services across instances, zones, or regions where required.
.
7️⃣ Observability + Auto Scaling
Monitor RPS, latency, errors, CPU, memory, queue depth and database load and scale based on actual bottlenecks.
.
---
⚠️ Important Interview Point
1M RPS doesn't automatically mean you need microservices, sharding, or multiple regions.
.
First identify the bottleneck, then scale that component.
.
---
Production Rule:
Scale horizontally, cache aggressively, protect the database, process heavy work asynchronously, and eliminate bottlenecks one by one.
.
---
Interview One-Liner:
At 1M RPS, move from a single-service mindset to horizontally scalable, cached, asynchronous and highly available architecture.
.
🔁 Follow backendMorphism for Day 112/365

---

<a id="q-112" name="q-112"></a>
### Question 112: How would you manage service discovery when hundreds of microservice instances are dynamically scaling?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1126987313541266/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED MICROSERVICES INTERVIEW CHALLENGE

Question: How would you manage service discovery when hundreds of microservice instances are dynamically scaling?

🎯 Scenario: Your Java-based microservices platform runs on Kubernetes. During peak traffic, instances are continuously created and terminated. Some services still send requests to terminated instances, causing connection failures and increased latency.

💡 How would you solve this?

1️⃣ Service Discovery: Use Kubernetes Services or a service registry to discover healthy service instances dynamically.

2️⃣ Health Checks: Configure readiness and liveness probes to identify unhealthy instances.

3️⃣ Load Balancing: Distribute requests across available healthy instances.

4️⃣ Graceful Shutdown: Allow instances to finish in-flight requests before termination.

5️⃣ Resilience: Configure timeouts, connection management, and controlled retries for temporary failures.

🏗️ Architecture Flow:

API Gateway → Service Discovery → Load Balancer → Healthy Service Instances

🎯 Engineering Leader Insight: Dynamic scaling is useful only when service discovery, health management, and graceful lifecycle handling work together.

💬 YOUR TURN — ARCHITECTURE CHALLENGE!

Kubernetes terminates a service instance, but another service continues sending requests to it. What would you investigate first?

A) Increase the number of service instances
B) Check readiness probes and endpoint registration
C) Increase database connection pools
D) Restart the API Gateway

Bonus: Would you use client-side or server-side load balancing for this architecture? Why?

---

<a id="q-113" name="q-113"></a>
### Question 113: As an Engineering Leader, how would you design data sharing without creating tight coupling between services?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/921599037481557/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:

Your company operates a critical banking platform. A new feature requires customer data to be shared across multiple microservices, but each service maintains its own database. Teams are proposing direct database access to avoid duplicating data.

As an Engineering Leader, how would you design data sharing without creating tight coupling between services?

💡 Answer: Service-Owned Data + API/Event-Based Integration

I would avoid allowing multiple services to directly access another service’s database. Each service should own its data and expose a well-defined contract.

1️⃣ Define data ownership

Each service owns its database schema, business rules, and updates.

2️⃣ Use APIs for real-time queries

When a consumer needs the latest data immediately, use a secured API with appropriate timeouts and caching.

3️⃣ Use events for asynchronous sharing

Publish domain events when data changes. Consumer services can maintain their own read models for faster queries.

**Flow:** `Customer Service → Customer DB → CustomerUpdated Event → Kafka`

↙       ↘
Order      Analytics
Service     Service
↓           ↓
Local DB    Read Model

4️⃣ Handle consistency explicitly

Use reliable event publishing, idempotent consumers, schema compatibility, and reconciliation where required.

🎯 Leadership Insight

A strong engineering leader doesn’t eliminate data duplication at any cost.

The goal is to avoid shared-database coupling while managing consistency, ownership, and data governance deliberately.

👉 Key concept: Data Ownership + API Contracts + Domain Events + Eventual Consistency

---

<a id="q-114" name="q-114"></a>
### Question 114: Would simplicity beat microservices at this scale today?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1678477029946322/)* · [⬆ Top](#top)

WhatsApp scaled to 500M users with just 50 engineers 😳

👉 Erlang handled massive concurrency

👉 Simple architecture reduced complexity

👉 Reliability was prioritized over features

💡 Great systems reduce operational overhead

🔥

👉 “Would simplicity beat microservices at this scale today? 👇”

Book slot from BIo.

---

<a id="q-115" name="q-115"></a>
### Question 115: What happens when TWO databases think they are PRIMARY?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2699523250489651/)* · [⬆ Top](#top)

There's a System Design term for this — SPLIT-BRAIN!

And it's one of those interview questions where many candidates go blank.

💡 Let's understand it through Database Replication:

Imagine we have 3 database nodes:
- DB-1 is PRIMARY
- DB-2 and DB-3 are SECONDARY

Now, a network partition occurs.

The old PRIMARY continues accepting writes, while the other two databases elect a new PRIMARY.

Now both PRIMARY nodes can independently accept writes!

⚠️ This can lead to conflicting updates and inconsistent data.

🚀 How do we prevent Split-Brain?

✅ Quorum — Require majority agreement.
✅ Leader Election — Establish a valid leader.
✅ Fencing — Prevent an old leader from performing unsafe writes.

🎯 System Design Interview Tip:
Don't just define Split-Brain. Explain its cause, impact, and prevention.

---

<a id="q-116" name="q-116"></a>
### Question 116: As an Engineering Leader, how would you address this without slowing down the teams with excessive governance?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1631040785397194/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture

Interviewer:
Your company has multiple teams building APIs independently. Over time, you discover that three different teams have created three different authentication mechanisms, several APIs use inconsistent error formats, and teams are repeatedly solving the same infrastructure problems.

As an Engineering Leader, how would you address this without slowing down the teams with excessive governance?

💡 Answer

I would establish lightweight engineering standards with strong platform enablement rather than creating a centralized approval process for every technical decision.

1️⃣ Define a few non-negotiable standards

For example:

- Authentication and authorization
- API security
- Logging and observability
- Error-response standards
- API versioning
- Data protection
- Production readiness

2️⃣ Build a platform, not just a policy

Provide reusable components such as:

**Flow:** `Engineering Platform → ┌─────┼─────┐`

↓ ↓ ↓
Auth  Observability  API Standards
↓ ↓ ↓
Teams adopt through reusable libraries / templates

The goal is to make the right approach the easiest approach.

3️⃣ Use Architecture Decision Records

For significant architectural decisions, document:

- Context
- Options considered
- Decision
- Trade-offs
- Consequences

This prevents teams from repeatedly revisiting the same decisions.

4️⃣ Create guardrails, not bottlenecks

Automate standards through CI/CD checks, security scanning, templates, and platform tooling wherever possible.

🎯 Leadership-Level Insight

The goal of engineering governance isn’t to control every technical decision.

It’s to create enough standards, platforms, and guardrails that teams can make good decisions independently and consistently.

👉 Key concept:
Standards + Platform Enablement + Guardrails + Team Autonomy

---

<a id="q-117" name="q-117"></a>
### Question 117: Like who is logged in, or what is in your card?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1203060172377125/)* · [⬆ Top](#top)

Stateless & Statefull Architecture

[Audio Transcript]
Interview question, what is the difference between stateless and stateful architecture? State is the data server remembers between requests. Like who is logged in, or what is in your card? In a stateful server, that data lives in the server's own memory. Your session sits on server 1, so every request from you must go back to the same server. Load balancers do this with sticky sessions. Server 1 crashes, your session is gone, and you are logged out. Scaling is hard too, because new servers start empty. In a stateless server, nothing is kept in memory. FD request carries what it needs, like a token. Shared state moves out, to a database, or to redis for sessions. Now any server can handle any request. The load balancer can send you anywhere. Server dies. The next request just goes to another one. Add 10 servers during a sale, and they work instantly. The trade-off, each request now fetches its state from redis or the database. That adds a little latency, and that store has to scale too. Something stay stateful by nature. Like databases, web socket chat servers, and multiplayer game servers. So the answer is, keep your app server stateless, and push state into a shared store. Stateless games horizontally. Stateful needs to key routing and careful failover. Save this for your next interview.

---

<a id="q-118" name="q-118"></a>
### Question 118: The leader must copy it to the replicas, the real question is, when does it say done?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/4574478439442889/)* · [⬆ Top](#top)

Strong and eventually consistency

[Audio Transcript]
If an interviewer asks you strong consistency or eventual consistency, and you say, strong is always better, they will know you just memorized it, your data lives on a leader, and two copies called replicas, every right goes to the leader first. The leader must copy it to the replicas, the real question is, when does it say done? With strong consistency, the leader waits for every replica, and only then says done. Every red returns the latest value, but writes are slower, and if a replica is down, writes, wait. With eventual consistency, the leader says done right away, and copies in the background. Leads are fast, but for a moment, a replica can still return the old value, a few milliseconds later, every copy catches up, that is why it is called eventual, here is the main point. Strong gives you correct data, but it costs speed, eventual consistency gives you speed, but data can be stale for a moment. Band balances, payments, and ticket booking needs strong consistency, likes, view counts, and your feet are fine with eventual consistency, see you in the next one.

---

<a id="q-119" name="q-119"></a>
### Question 119: Three Quick Fixes to Survive Your First 100 Concurrent Users

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1351328520177197/)* · [⬆ Top](#top)

**The Problem / Risk:**
When 50 concurrent users sign up or hit an app at once, opening a new database connection per request exhausts connection limits, backing up API queues and causing blank screens.

**Solution / Hardening Steps:**
1. **Enable Database Connection Pooling:** Reuse existing connections instead of opening one per request (e.g., 50 requests sharing 10 connections). Use built-in pooling on platforms like Supabase, or deploy **PgBouncer** if self-hosting.
2. **Add a Caching Layer:** Cache data that does not change every second using Redis, Upstash, or an in-memory cache—cutting API latency from roughly 800 ms down to 50 ms and reducing database load by 80%.
3. **Load Test Before Launching:** Use free tools like **k6** or **Artillery** (around 30 minutes to set up) to simulate 100 concurrent users and uncover bottlenecks before real users hit them.

**Key Takeaway:**
Fixing bottlenecks uncovered in load testing is quiet and cheap; discovering them in production costs customers.

---

<a id="q-120" name="q-120"></a>
### Question 120: When two microservices communicate, the choice depends on latency, coupling, reliability, and scale. — Need...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1168324695071217/)* · [⬆ Top](#top)

**Full Question:** When two microservices communicate, the choice depends on latency, coupling, reliability, and scale. — Need instant response?

When two microservices communicate, the choice depends on latency, coupling, reliability, and scale.
1️⃣ Synchronous (Request–Response)
REST (HTTP/JSON) – Simple, widely used, easy to debug
gRPC – High performance, strongly typed, ideal for internal service-to-service calls
✅ Use when you need immediate response and simple flows
2️⃣ Asynchronous (Event-Driven)
Message Queues (Kafka, RabbitMQ, SQS)
Pub/Sub events
✅ Use when you want loose coupling, resilience, and high scalability
3️⃣ Hybrid (Best Practice in Real Systems)
REST/gRPC for read & query paths
Events for state changes and side effects
How to choose?
Need instant response? ➝ REST / gRPC
Need fault tolerance & scale? ➝ Async events
High traffic + reliability? ➝ Event-driven + retries
Rule of thumb:
👉 Synchronous for commands & queries, asynchronous for events.

---

<a id="q-121" name="q-121"></a>
### Question 121: Tired of learning System Design as a collection of random concepts?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1018860564567360/)* · [⬆ Top](#top)

🚀 System Design — from 0 → 1M Users

Tired of learning System Design as a collection of random concepts?

In this cohort, we'll go from fundamentals to real-world scalable systems and HLD interviews.

🔹 25 Live Sessions
🔹 75 Minutes / Session
🔹 12 Weeks
🔹 Weekend Only
🔹 Starts 3 October
🔹 ₹15,000

If you're serious about System Design, this is for you.

---

<a id="q-122" name="q-122"></a>
### Question 122: What’s the system design behind Hotstar that prevented it from crashing?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1627748125342106/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“30 crore people watched IND vs NZ at the same time.
What’s the system design behind Hotstar that prevented it from crashing?”

🧠 BEGINNER EXPLANATION
If 30 crore people asked one server for the video...
The server would die instantly.
So streaming platforms do something smarter.
They copy the video across thousands of servers worldwide so users don’t watch from one place.
Everyone watches from the nearest server instead.

⚙️ TECHNICAL BREAKDOWN
Hotstar-like platforms use multiple layers.

1️⃣ CDN (Content Delivery Network)
The video is replicated across thousands of CDN servers globally.
So instead of:

User → Hotstar server
It becomes:
User → nearest CDN server
This spreads the traffic across the internet.

2️⃣ Video Chunk Streaming
Live video is broken into tiny segments.
Example:

chunk_1.ts
chunk_2.ts
chunk_3.ts
Your player continuously downloads small chunks instead of one massive stream.
This allows millions of users to stream simultaneously.

3️⃣ Adaptive Bitrate
The player automatically switches quality:
1080p → 720p → 480p
during congestion.
Lower bitrate = less server pressure.

4️⃣ Massive Horizontal Scaling
Instead of one powerful server:
Platforms run thousands of streaming nodes behind load balancers.
Traffic gets distributed automatically.

🚀 SYSTEM LEVEL INSIGHT
Most people think streaming works like:

Hotstar server → millions of users
Reality is closer to:
Hotstar origin → CDN network → millions of users
The internet itself becomes the delivery system.

🎯 INTERVIEW FLEX
Large streaming platforms scale using distributed CDNs, segmented video streaming, and adaptive bitrate algorithms to handle massive concurrent traffic.

🔥 FINAL TRUTH
30 crore users weren’t watching from Hotstar.
They were watching from thousands of servers across the world.

That’s the real system design trick.

---

<a id="q-123" name="q-123"></a>
### Question 123: System Design interview mein requirements aur capacity estimation ke baad, next step kya hona chahiye?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1690712519143400/)* · [⬆ Top](#top)

🚨 Don’t start with the database schema!

System Design interview mein requirements aur capacity estimation ke baad, next step kya hona chahiye?

Follow this flow 👇

1️⃣ Requirements — System ko exactly kya karna hai?
2️⃣ Access Patterns — Data ko kaise read/write karenge?
3️⃣ APIs — Clients system ke saath kaise interact karenge?
4️⃣ Data Model — Access patterns ke basis par data kaise store hoga?

💡 Database schema se start mat karo. Start with how your system will actually be used.

---

<a id="q-124" name="q-124"></a>
### Question 124: Most developers are taught how to write code. — ❓ What fails first?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2473855379746409/)* · [⬆ Top](#top)

Most developers are taught how to write code.

Very few are taught how to think about failure.

One CTO told me early in my career:

👉 “Systems don’t become great because everything works.

They become great because they survive when things break.”

That completely changed my approach to: ✔ System Design
✔ Scalability
✔ Reliability
✔ Backend Architecture
✔ Engineering Leadership

Today, whenever I design a system, I ask:
❓ What fails first?
❓ How will recovery happen?
❓ What becomes the bottleneck at scale?

That mindset shift changed everything. 🚀
What’s one engineering lesson that
changed your career?

---

<a id="q-125" name="q-125"></a>
### Question 125: The 13-Layer Production Tech Stack Checklist

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1043590564857812/)* · [⬆ Top](#top)

**The Problem / Risk:**
Most prototypes only include a frontend, a database, and occasionally authentication—leaving over 10 critical infrastructure layers missing between a demo and a production-ready product.

**The 13 Production Layers:**
1. **Frontend Foundations**
2. **APIs and Backend Logic**
3. **Database and Storage**
4. **Auth and Permissions**
5. **Hosting and Deployment**
6. **Cloud and Compute**
7. **CI/CD and Version Control**
8. **Security and Row-Level Security (RLS)**
9. **Rate Limiting**
10. **Caching and CDN**
11. **Load Balancing and Scaling**
12. **Error Tracking and Logs**
13. **Availability and Recovery**

**Key Takeaway:** Closing the gap between a working demo and production software requires systematically implementing all 13 infrastructure layers—not just UI, auth, and storage.

---

<a id="q-126" name="q-126"></a>
### Question 126: Three-Layer Rate Limiting Architecture for Production APIs

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1012762624459917/)* · [⬆ Top](#top)

**Architectural Overview:**
Production rate limiting is not just an abuse-prevention check on an endpoint—it combines three distinct layers that protect system stability, user experience, and SaaS revenue:

1. **Layer 1 — Hard Limits (System Protection):** Enforce a fixed number of requests per time window and return HTTP `429` once exceeded. This acts as a safety net against abuse, though rigid walls can frustrate legitimate power users.
2. **Layer 2 — Adaptive Limits (Experience Protection):** Dynamically adjust limits based on real-time server health—staying generous when healthy and tightening under load—using standard algorithms like **token bucket** and **sliding window**.
3. **Layer 3 — Tiered Limits (Business Architecture):** Tie rate limits directly to pricing tiers (e.g., 100 calls/day for free, 500 calls/day for builders, high/enterprise quotas). The free tier should be generous enough to prove value while restrictive enough to drive upgrades.
- **Pre-limiter bot filtering:** Block automated bots before they even reach your rate limiter.

**Key Takeaway:**
Combine hard limits, adaptive load-aware throttling, and tiered quotas so rate limiting protects infrastructure, user experience, and business monetization simultaneously.

---

<a id="q-127" name="q-127"></a>
### Question 127: Users 1,000 se 1 lakh ho jaayein, toh tumhara backend handle kar paayega?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1118221024293460/)* · [⬆ Top](#top)

Yahin kaam aati hai **Scalability!** 🔥

System Design mein scalability achieve karne ke 2 common approaches hain:

🔹 **Vertical Scaling:** Existing server ko upgrade karo — more RAM, more CPU.

🔹 **Horizontal Scaling:** More servers add karo aur traffic ko unke beech distribute karo.

💡 Real-world systems mein sirf servers add karna enough nahi hota. Database aur baaki dependencies ko bhi scale karna padta hai!

📌 Is reel ko save kar lo aur apni backend team ke saath share karo.

Follow **@backendwithsushil** for more simple Backend & System Design concepts!

---

<a id="q-128" name="q-128"></a>
### Question 128: What happens if you add just ONE new database server?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1621291450005459/)* · [⬆ Top](#top)

Most developers think new data simply starts going to the new database.

Wrong.

With traditional hashing, adding a single database can force millions of existing records to move to different servers. This leads to huge data migration, cache invalidation, increased network traffic, and sometimes even downtime.

In this video, you'll learn:

✅ Why traditional hashing fails when scaling databases
✅ Why adding one server causes massive data movement
✅ Real-world production problems faced by backend engineers
✅ The foundation you need before understanding Consistent Hashing

This is Part 1 of the Consistent Hashing series.

In Part 2, we'll build the Hash Ring and see how Consistent Hashing solves this problem with minimal data movement.

Whether you're preparing for System Design interviews, working as a Backend Engineer, or building distributed systems, this is one of the most important concepts to understand.

💬 Let me know in the comments:

---

<a id="q-129" name="q-129"></a>
### Question 129: What is Backpressure in systems?

> *Source: [Cake Port](https://www.facebook.com/reel/951746634002416/)* · [⬆ Top](#top)

Day 20 / 365–Backend Interview🚀
Q: What is Backpressure in systems?
👉Problem: Producer sends data faster than consumer can process
💀Result: Queue grows → memory full → OOM error → service down
---
❌Without Backpressure
•  Requests keep coming🔁
•  Queue grows endlessly📈
•  Memory fills up 💀
•  System crashes under load
---
✅What is Backpressure?
👉Backpressure is a flow control mechanism
👉Consumer signals the producer:
"Slow down — I can't keep up"
✔Protects system from overload
✔Keeps processing stable
✔Prevents memory overflow
---
🔁How it works
👉When consumer is overwhelmed:
• Signal producer to slow down⏳
• Queue requests up to a limit📦
• Drop excess traffic if queue full🚫
• Resume normal flow when stable✅
---
🛠️Backpressure Strategies
1️⃣Rate Limiting
→ Cap how many requests enter per second
2️⃣Buffering
→ Queue requests temporarily, process at own pace
3️⃣Load Shedding
→ Drop low-priority requests when overloaded
.
👉Real systems combine all three depending on load
💻Real Example
👉Kafka-based Order System
• Producer sends 1000 messages/sec
• Consumer handles only 200/sec
.
❌Without backpressure:
→ Queue explodes → OOM → service down 💀
.
✅With backpressure:
→ Consumer signals producer to slow down
→ Stable processing maintained ✔
☕Java / Spring Insight
👉Spring WebFlux + Project Reactor
has native backpressure support
👉Uses Reactive Streams spec:
Consumer requests only what it can handle
flux.onBackpressureBuffer(100) //buffer up to 100
flux.onBackpressureDrop() //drop if overwhelmed
👉This is what interviewers expect for Java reactive roles
---
⚠️Senior Insight
👉Backpressure is not just about dropping traffic
👉It propagates upstream-
consumer tells producer to slow down
so the whole pipeline stays healthy
👉Without this signal→producer keeps pushing blindly💀
---
🎯Key Point
👉Don't accept more than you can handle
→ Signal upstream → control the flow → stay stable
---
💡Think like this
👉Highway with a bottleneck🚗
Too many cars enter → entire road jams
👉Backpressure = traffic signal at the entry🚦
Controls flow before jam happens
---
🚀Follow backendmorphism for Day 21 / 365

---

<a id="q-130" name="q-130"></a>
### Question 130: What is Bulkhead Pattern in Microservices?

> *Source: [Cake Port](https://www.facebook.com/reel/2389942961522859/)* · [⬆ Top](#top)

Day 16 / 365 – Backend Interview 🚀
.
Q: What is Bulkhead Pattern in Microservices?
👉 Many developers design systems where
all services share the same resources ❌
.
💀 One failure → entire system affected
.
✅ What is Bulkhead Pattern?
Bulkhead Pattern means:
👉 Isolating resources (threads, connections, pools) for each service
so that failure in one doesn’t impact others.
🚢 Why the name “Bulkhead”?
In ships, compartments (bulkheads) are created
👉 If one compartment gets damaged, others remain safe
👉 Same idea in microservices
.
⚡ Why we use it
Without Bulkhead ❌
• Shared resources
• One service overload → affects all
• System-wide failure 💀
.
With Bulkhead ✅
• Isolated resources
• Failure stays limited
• System remains stable
.
.
💻 Real Example
👉 Suppose:
• Payment Service
• Order Service
❌ Without Bulkhead:
Payment service consumes all threads →
Order service also becomes slow
.
✅ With Bulkhead:
Separate thread pools for each service →
Payment failure doesn’t affect Order service
.
🔧 Where it is applied
• Thread pools
• Connection pools
• Service-level isolation
.
.
🎯 Key Point
👉 Don’t share everything → isolate resources
.
💡 Think like this:
👉 One room catches fire 🔥
→ you don’t want the whole building to burn
.
.
🔁 Share with your developer friends

---

<a id="q-131" name="q-131"></a>
### Question 131: What is Circuit Breaker Pattern?

> *Source: [Cake Port](https://www.facebook.com/reel/2124588775031523/)* · [⬆ Top](#top)

Day 13 / 365 – Backend Interview 🚀
.
Q: What is Circuit Breaker Pattern?
👉 Many developers think:
“If service fails... just keep retrying” ❌
.
💀 That’s how systems crash.

✅ What is Circuit Breaker Pattern?
Circuit Breaker is a design pattern that stops calling a failing service after repeated failures.
.
👉 Instead of retrying again and again,
it “breaks the circuit” temporarily to protect the system.
.
⚡ Why we need it?
.
Without Circuit Breaker:
Continuous retries ❌
System becomes slow ❌
Threads/resources get blocked ❌
Entire system can crash 💀
.
With Circuit Breaker:
Fail fast ✅
System stays stable ✅
Better user experience ✅
.
🔁 How it works (3 states)
.
1️⃣ Closed (Normal)
Requests go normally
If failures increase → move to Open
.
2️⃣ Open (Stop calls)
No calls to failing service
Immediate fallback response
After some time → try again
.
3️⃣ Half-Open (Test mode)
Few requests allowed
If success → back to Closed
If fail → Open again
.
💻 Real Example
👉 Suppose your app calls a Payment Service
.
❌ Without Circuit Breaker:
Payment service is down → app keeps retrying →
threads blocked → whole system slows down
.
✅ With Circuit Breaker:
After few failures → stop calling payment service
→ return fallback like:
“Payment service temporarily unavailable”
👉 System stays alive instead of crashing
.
🔥 Tools used
Resilience4j
Hystrix (old but popular)
.
🎯 Key Point
Circuit Breaker is like an electric fuse
👉 When overload happens → it cuts the connection to protect the system
.
📌 Don’t blindly retry → protect your system smartly
.
🔁 Share with your developer friends

---

<a id="q-132" name="q-132"></a>
### Question 132: What is CQRS Command Query Responsibility Segregation and why do high-scale applications use it?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2117800559162230/)* · [⬆ Top](#top)

In this video, we understand CQRS in the simplest way possible using a real-world example. You'll learn why separating Read and Write operations can improve scalability, performance, and system design.

In this video:

What is CQRS?
Why separate Read and Write?
Command vs Query
Benefits of CQRS
CQRS vs Traditional Architecture

This is Episode 26 of the Backend System Design Series.

Next Episode:
Event Sourcing Explained

CQRS, Command Query Responsibility Segregation, System Design, Backend Engineering, Microservices, Distributed Systems, High Level Design, HLD, Software Architecture, Read Write Separation, API Design, Scalability, Database Design, Node.js, Java, Spring Boot, NestJS.

---

<a id="q-133" name="q-133"></a>
### Question 133: what is micro services architecture micro services means you build one product as many small services each ...

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1651023940149146/)* · [⬆ Top](#top)

**Full Question:** what is micro services architecture micro services means you build one product as many small services each one does one business job Think o?

Microservices Architecture In Simple

[Audio Transcript]
Interview question what is micro services architecture micro services means you build one product as many small services each one does one business job Think of a food delivery app users restaurants orders payments and delivery tracking are separate services each service has its own code It's own database and its own team. They talk over API calls or events each one deploy is on its own The payments team can ship 10 times a day without touching orders and it scales on its own on a busy night You run 20 copies of order tracking, but only two of users failure stays small if reviews go down People can still pay orders teams can even pick different tech payments in Java and tracking and go the trade off It is a distributed system now network calls can fail or be slow So you must retry the men's egg timeouts. It is split so you lose simple joins and transactions across services You need patterns like saga and you need serious tooling containers Kubernetes tracing and monitoring for every service small teams often start with the monolith So the answer is micro services play the product into small independent services each deployed and scaled on its own at the cost of Distributed system complexity save this for your next interview

---

<a id="q-134" name="q-134"></a>
### Question 134: N Tier Architecture — What is N tier architecture?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/3093340937674277/)* · [⬆ Top](#top)

N Tier Architecture

[Audio Transcript]
Interview question. What is N tier architecture? N tier means you split an application into layers called tiers and each tier has one job. The classic one is 3 tier. Presentation, logic and data. The presentation tier is what the user sees. The react app in the browser or the mobile app. The logic tier is your application server. It checks the rules like is this coupon valid and does the work. The data tier is the database. It only stores and returns data. Each tier talks only to the one next to it. The browser never touches the database directly. Tears usually run on separate machines, so each one scales on its own. Add app servers for traffic or a bigger database for data. It is also more secure. The database sits in a private network and only the app tier can reach it. Need more? Add tiers like a cash tier or an API gateway. That is why it is called N tier. The trade off, every extra tier is one more network hub. That adds latency and more servers to run. So the answer is N tier splits an app into presentation, logic and data tiers on separate machines. So each layer scales and stays secure on its own. Save this for your next interview.

---

<a id="q-135" name="q-135"></a>
### Question 135: If an interviewer asks you, what is Resilience 4J?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/2578795459263765/)* · [⬆ Top](#top)

4J. 🐭

[Audio Transcript]
If an interviewer asks you, what is Resilience 4J? And you say it is a library for $4, they will know you just memorized it, picture this. Your order service calls the payment service and payment gets slow, threads pile up waiting, and soon your order service goes down too. That is a cascading failure. Resilience 4J stops this, with a few simple patterns, circuit breaker. After too many failures, the circuit opens and calls fail immediately, instead of waiting. After a cool down, it goes half open, tries a few calls, and chooses again if payment is held. If a call fails, try it again, with a small back off for short glitches, rate limiter, allow only so many calls per second, bulkhead, give each dependency its own third pool, so once slow service cannot eat them all, time limiter, never wait forever, cut the call after a set time. Here is the main point, it does not fix the slow service, it protects your service from it. In spring boot, it is just an annotation, circuit breaker, with a fallback method. See you in the next one.

---

<a id="q-136" name="q-136"></a>
### Question 136: What is Saga Pattern in Microservices?

> *Source: [Cake Port](https://www.facebook.com/reel/1472741094406644/)* · [⬆ Top](#top)

Day 18 / 365 – Backend Interview🚀

Q: What is Saga Pattern in Microservices?
👉 Goal:
All services succeed together OR fail together ✅

💀 Problem:
In microservices, each service has its own DB → no single transaction

❌ Why normal transactions fail?
• Multiple services + multiple DBs
• 2PC is slow & not scalable
• Locks resources → system slowdown 💀

✅ What is Saga Pattern?
👉 Break one big transaction into small local transactions
✔ Each service does its work
✔ If failure → undo previous steps (compensation)

💻 Example
Order flow:
1️⃣ Order created
2️⃣ Payment done
3️⃣ Inventory fails ❌

👉 Saga triggers:
• Refund 💸
• Cancel order ❌

✔ System becomes consistent again

⚙️ Types of Saga:
👉 Choreography
• Event-based (Kafka)
• Scalable but hard to debug
.
👉 Orchestration
• Central controller
• Easy to manage
• ❌ SPOF (important)

⚠️ Senior Point
👉 Compensation must be Idempotent
Refund retries → should NOT refund twice 💀

🎯 Key Insight
👉 Saga = Eventual Consistency
System may be temporarily inconsistent
→ fixed using compensation (not rollback)

💡 Think
Flight fails ✈️ → hotel cancelled 🏨
👉 That’s Saga

💾 Save for interviews

---

<a id="q-137" name="q-137"></a>
### Question 137: What is service oriented architecture or SOA?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1648793476901869/)* · [⬆ Top](#top)

SOA In Simple

[Audio Transcript]
Interview question. What is service oriented architecture or SOA? SOA builds a system from reusable services that the whole company shares. It became popular in big enterprises in the 2000s. Think of a bank, one customer service, one payment service and one account service used by the website, the mobile app and the brand software. The services usually talk through an enterprise service bus or ESB. The bus rolls messages, translates formats like XML and applies rules so apps do not call each other directly. Contracts are formal, often soap app services with a WSDL file describing every operation. The goal is reuse, build the customer service once and every channel uses it. So how is it different from microservices, SOA services are bigger and shared across the company. Microservices are small and owned by one team. SOA often shares databases and a central bus. Microservices each own their data and keep the network simple. Smart services dump pipes. The trade off, the bus becomes a bottleneck and a single point of failure and changes their need many teams to agree. But it is great for connecting those systems. A bank's mainframe can sit behind a service and new apps never touch it directly. So the answer is, SOA builds an enterprise from shared reusable services connected through a central bus. Microservices look the idea and made services smaller and independent. Save this for your next interview.

---

<a id="q-138" name="q-138"></a>
### Question 138: Throughput in System Design What is RPS?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1417572130019304/)* · [⬆ Top](#top)

Ek second mein tumhara server kitni requests process karta hai? 🤔

Isko kehte hain **Throughput!**

💡 Example: Agar server ek second mein 500 requests successfully process karta hai, toh throughput hua **500 RPS (Requests Per Second)**.

System Design aur Backend Engineering mein throughput samajhna kyun zaroori hai? Yeh concept har backend engineer ko pata hona chahiye! 🔥

📌 Reel ko save karo aur apne developer friends ke saath share karo!

---

<a id="q-139" name="q-139"></a>
### Question 139: If you send a WhatsApp message in a group with 100 members... is it 1 DB write or 100 DB writes? 🤔

> *Source: [Cake Port](https://www.facebook.com/reel/2001114444091321/)* · [⬆ Top](#top)

Day 42 / 365 – Backend Interview🚀
Q: If you send a WhatsApp message in a group with 100 members...
is it 1 DB write or 100 DB writes? 🤔
.
👉 Most developers say:
“Just 1 write — same message for everyone.”
.
💀 Real systems are never that simple.
.
✅ Beginner-Friendly Analogy
Think of wedding invitations 💌
✔ You write ONE invitation
✔ But courier delivers 100 copies to 100 different houses
✔ Each house has separate delivery status
.
Messaging systems work the same way.
.
🔁 What Actually Happens Internally
.
1️⃣ Message stored once 📨

messages
message_id | sender | group_id | content
1001 | Kartik. | G1 | Hello team

✔ This is 1 DB write
.
2️⃣ Separate delivery records created ⚡

message_delivery
message_id | user_id | status
1001 | U1 | delivered
1001 | U2 | delivered
1001 | U3 | delivered

.
👉 If group has 100 users → ~100 delivery rows/events created
.
👉 Why separate records?
✔ Delivery tracking
✔ Read receipts
✔ Retry handling
✔ Online/offline users
✔ Notification status
.
👉 So practical answer is:
✔ 1 write for message content
✔ + ~100 writes for delivery tracking
.
⚡ At Scale
WhatsApp/Telegram usually use:
✔ Kafka / RabbitMQ
✔ Fan-out architecture
✔ Async workers
✔ WebSocket for real-time delivery
.
👉 Message → Queue → Workers → Delivered to all users
👉 Fast, scalable and fault tolerant ✅
.
🎯 Final Interview Answer
“When a message is sent to a group, the actual message is usually stored once, but the system creates separate delivery records/events for each recipient. So for a 100-member group, it’s typically 1 message write + around 100 delivery writes.”

---

<a id="q-140" name="q-140"></a>
### Question 140: Should every failed request be retried?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1535279431656224/)* · [⬆ Top](#top)

🚨 Microservices Interview #17
Most engineers say YES.
❌ That's not correct.
Retry only for transient failures, such as: • Temporary network issues •...

---

<a id="q-141" name="q-141"></a>
### Question 141: When Should You Unbundle Supabase Into Separate Services?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1440965098028500/)* · [⬆ Top](#top)

All-in-one platforms like Supabase help teams reach production quickly, but specific scaling and architectural signals indicate when to separate auth, database, and storage into independent layers.

1. **Your Auth Requirements Outgrow Built-In Capabilities:** While Supabase Auth handles standard flows well, complex access control—such as SSO, custom claims, and multi-tenant permission logic—is better served by a dedicated identity layer like Auth0, Clerk, or WorkOS.
2. **Your Workload Requires a Different Database Engine:** Supabase uses PostgreSQL, which is great for general workloads, but time-series, graph, or edge-first applications may fight that architecture. Match the engine to the workload—such as Neon for serverless PostgreSQL that scales to zero, Turso for SQLite at the edge, or PlanetScale for MySQL with zero-downtime migrations.
3. **Layers Bottleneck Each Other Under Load:** When storage, serverless functions, and the database need to scale independently, bundled infrastructure becomes a ceiling. Separate those components and connect them over APIs so each can scale on its own.

**Key Takeaway:** Use Supabase to ship fast, and unbundle individual layers into specialized services when auth complexity, engine fit, or independent scaling bottlenecks require it.

---

<a id="q-142" name="q-142"></a>
### Question 142: Where should you implement Rate Limiting?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2286002148893898/)* · [⬆ Top](#top)

In this episode of the System Design series, we answer one of the most common Backend and System Design interview questions:

**Where should you implement Rate Limiting?**

- API Gateway?
- Backend Application?
- Or both?

In this video, you'll learn:
✅ Why API Gateway is the first line of defense
✅ When API Gateway Rate Limiting is enough
✅ When Backend Rate Limiting makes more sense
✅ How business rules affect Rate Limiting
✅ Why most production systems use both API Gateway and Backend together

Whether you're a Backend Engineer, Software Engineer, or preparing for System Design Interviews, this is a must-know production concept.

Topics Covered:
• API Gateway
• Backend Rate Limiting
• System Design
• Backend Engineering
• Production Architecture
• API Design
• REST APIs
• Microservices
• Redis
• Rate Limiting

🎥 System Design Series:
EP19 – What is Rate Limiting?
EP20 – Token Bucket Algorithm
EP21 – Sliding Window Algorithm
EP22 – API Gateway vs Backend Rate Limiting

---

<a id="q-143" name="q-143"></a>
### Question 143: Eventual Consistency is one of the most misunderstood concepts in system design. — Where would you use it?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4671882756466268/)* · [⬆ Top](#top)

Eventual Consistency is one of the most misunderstood concepts in system design.
Many candidates use it everywhere because it sounds advanced.
But interviewers want to know:
👉 Where would you use it?...

---

<a id="q-144" name="q-144"></a>
### Question 144: Why do AI-generated apps fail under concurrent user load?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/931578309703371/)* · [⬆ Top](#top)

Apps that run smoothly for 5 to 15 users often lock up databases, back up API queues, and return blank screens once 50 users sign up concurrently (or traffic surges to thousands of users). This happens because AI-generated prototypes are commonly structured for single-user execution:

- **Sequential database queries:** Queries execute one after another rather than concurrently or efficiently.
- **Blocking API calls:** Every outbound API request waits for the previous one to complete.
- **No connection pooling:** Database connections are not pooled for concurrent requests.
- **No caching layer:** Repeated reads hit the backend and database every time.

**Key Takeaway:**
Single-user execution patterns collapse under concurrent load; scalability requires non-blocking patterns, connection pooling, and caching before traffic spikes.

---

<a id="q-145" name="q-145"></a>
### Question 145: So why do companies still prefer horizontal scaling?

> *Source: [DarpanSharma](https://www.facebook.com/reel/939575838607661/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“Upgrading a server is easier than managing many servers.
So why do companies still prefer horizontal scaling?”

🧠 BEGINNER EXPLANATION
Imagine a restaurant.
Vertical scaling = making one kitchen bigger.
Horizontal scaling = opening more branches.
A bigger kitchen helps...
but there’s a physical limit.
More branches let you serve more cities.

⚙️ TECHNICAL BREAKDOWN
🔹 Vertical Scaling (Scale Up)
Increase resources of one machine:
• CPU
• RAM
• Storage
Advantages:
• simple architecture
• no distributed complexity
Limits:
• hardware ceiling
• expensive upgrades
• single point of failure
🔹 Horizontal Scaling (Scale Out)
Add more machines to distribute workload.
Requires:
• load balancers
• stateless services
• distributed data systems
Advantages:
• near unlimited scalability
• better fault tolerance
• traffic distribution
Trade-off:
More architectural complexity.

🚀 SYSTEM LEVEL INSIGHT
Vertical scaling works well for:
• databases initially
• small systems
Horizontal scaling is essential for:
• large web platforms
• microservices
• global applications
Because eventually:
one machine cannot handle the internet.

🎯 INTERVIEW FLEX
Vertical scaling improves capacity by increasing resources on a single node, while horizontal scaling distributes load across multiple nodes, enabling fault tolerance and theoretically unlimited scalability.

🔥 FINAL TRUTH
Vertical scaling buys time.
Horizontal scaling buys scale.
Share with someone who thinks scaling is just adding RAM.

---

<a id="q-146" name="q-146"></a>
### Question 146: 🎯 Interview Question — What went wrong?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1650654473056920/)* · [⬆ Top](#top)

🎯 Interview Question

Your page loads instantly with 100 users, but becomes painfully slow in production with 12 seconds. What went wrong?

The issue usually isn’t the code—it’s the scale.

A 100-user test doesn’t reveal production bottlenecks. At thousands of concurrent users, the real problems appear:

- Database connection pool gets exhausted
- N+1 queries increase DB load
- Cache misses trigger expensive queries
- Thread pools become saturated
- External APIs add latency

How I’d debug it:

- Check APM traces to find the slowest endpoint.
- Measure DB queries and connection usage.
- Analyze thread pool and CPU utilization.
- Review cache hit ratio and external API latency.
- Run load tests to reproduce production traffic.

Interview takeaway: Always optimize after identifying the bottleneck—not by guessing.

---

<a id="q-147" name="q-147"></a>
### Question 147: Layer 2: Why Your Frontend Should Never Talk Directly to the Database

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1892824384727265/)* · [⬆ Top](#top)

**The Problem / Risk:**
Allowing the frontend to query the database directly (e.g., AI-generated frontends calling Supabase directly) works for demos but creates severe security and integrity holes in production:
- **Exposed Logic & Secrets:** Secrets and application logic sit in the browser where anyone can inspect or tamper with them.
- **No Input Validation or Business Rules:** Malformed data gets stored directly, and the backend blindly trusts manipulated client-side code.
- **No Rate Limiting:** A user can fire 1,000 requests per second and the app processes all of them.

**Solution / Hardening Steps:**
- Place a dedicated backend layer between the client and the database to act as a gatekeeper ("bouncer") responsible for:
  - Request authentication
  - Rate limiting
  - Input and data validation
  - Server-side business logic enforcement

**Key Takeaway:**
A proper backend layer is mandatory for production security—never trust client-side code or let browsers talk directly to your database without server-side enforcement.

---

<a id="q-148" name="q-148"></a>
### Question 148: Maine aaj ek candidate se pucha — agar DNS traffic distribute kar sakta hai, toh Load Balancer ki zarurat k...

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1508368124431420/)* · [⬆ Top](#top)

**Full Question:** Maine aaj ek candidate se pucha — agar DNS traffic distribute kar sakta hai, toh Load Balancer ki zarurat kya hai?

🔥 DNS CAN REPLACE LOAD BALANCER? 🤔

Maine aaj ek candidate se pucha — agar DNS traffic distribute kar sakta hai, toh Load Balancer ki zarurat kya hai?

Bahut log is question mein confuse ho jaate hain! 👀

DNS aur Load Balancer ka actual difference samjho: ✅ Real-time server load ✅ Health checks ✅ Least Connections ✅ URL-based routing

🎯 Complete explanation with real-world diagrams YouTube pe available hai!

---

<a id="q-149" name="q-149"></a>
### Question 149: Why don't companies expose Spring Boot applications directly to the internet?

> *Source: [Cake Port](https://www.facebook.com/reel/2102301187017349/)* · [⬆ Top](#top)

Day 97 / 365 – Backend Interview Series🚀
Q: Why don't companies expose Spring Boot applications directly to the internet?

What Actually Happens?
A Spring Boot application can serve requests directly.

But exposing it to the internet creates security, scalability, and reliability risks.

----

What Do Companies Use Instead?
1️⃣ Reverse Proxy / Load Balancer
Tools like Nginx, HAProxy, or cloud load balancers sit in front of the application.

They route requests to healthy application instances.
.
2️⃣ SSL Termination
HTTPS certificates are managed at the reverse proxy.

The application focuses only on business logic.
.
3️⃣ Security
The proxy can block malicious requests, enforce rate limits, and hide internal application details.
.
4️⃣ Load Balancing
Traffic is distributed across multiple Spring Boot instances.

This improves performance and availability.
.
5️⃣ Centralized Routing
A single entry point can route requests to different backend services.

Example:
"/users" → User Service
"/orders" → Order Service
"/payments" → Payment Service

-----

Production Rule:
Backend applications should not be directly exposed to the internet.

Place a Reverse Proxy, Load Balancer, or API Gateway in front of them.

-----

Interview One-Liner:
Companies place a Reverse Proxy or Load Balancer in front of Spring Boot applications to improve security, handle SSL termination, distribute traffic, and provide a single entry point for incoming requests.

🔁 Follow backendMorphism for Day 98 / 365

---

<a id="q-150" name="q-150"></a>
### Question 150: Why does OTP sometimes arrive AFTER expiry? 💀

> *Source: [Cake Port](https://www.facebook.com/reel/965049269746016/)* · [⬆ Top](#top)

Day 63 / 365 – Backend Interview Series🚀
Q: Why does OTP sometimes arrive AFTER expiry? 💀
.
👉 Most developers think:
"SMS provider is slow" 🤔
.
💀 Partly true... but real systems are more complicated.
----
What Actually Happens
OTP generated on server
→ Stored in Redis with TTL
→ Sent to SMS gateway
→ Telecom network delivers
→ Phone receives SMS
.
redisTemplate.opsForValue()
.set("otp:" + phone, otp, 2, TimeUnit.MINUTES);
.
💀 Problem?
Every step above can introduce delay.
----
Why Delay Happens
• SMS gateway queue overloaded
• Telecom network congestion
• Festival/sale traffic spikes
• Poor signal area
• Phone battery optimization
• Clock mismatch between systems 🔥
.
Example:
OTP created → 10:00:00
Expires → 10:02:00
SMS arrives → 10:02:15 💀
.
👉 User gets OTP AFTER expiry.
.
Why not increase expiry then?
Because OTP = security.
Long expiry = higher fraud risk.
.
So systems balance:
✔ Security
✔ Delivery time
✔ User experience
----
Production Fixes:
• Resend OTP option
• WhatsApp/voice call fallback
• Retry failed delivery
• Small grace period buffer
• Rate limit resend requests
----
Senior Insight:
👉 OTP expires on server time
👉 SMS delivery happens on network time
👉 Both are never perfectly synchronized 💀
----
Interview One-Liner:
OTP expires on server time, not delivery time. Network delays can cause users to receive an already expired OTP.
----
💡 Think like this 📩
Courier promised in 2 mins.
Traffic happened → arrived in 2:15 💀
Package already expired on sender’s clock.

---

<a id="q-151" name="q-151"></a>
### Question 151: Ever clicked Pay button and it keeps loading forever?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1232773352170441/)* · [⬆ Top](#top)

Something similar can happen inside backend systems.

One service calls another service...

And keeps waiting...

Waiting...

Waiting... ⏳

This small mistake can slowly break your system 💥

Without Timeout:

❌ Threads stay busy
❌ Connections remain blocked
❌ Resources keep getting consumed

In distributed systems and microservices, every request needs a limit.

This is where Timeout Pattern helps ⏱️

Set a maximum waiting time.

Example:

Payment Service gets 3 seconds.

Response received? ✅
Continue.

No response? ❌
Fail fast and release resources.

But timeout doesn't mean the journey ends.

After timeout, systems can:

🔁 Retry the request
⚡ Trigger Circuit Breaker
🛡️ Use fallback response

Production systems are not designed to wait forever.

Remember:

⏱️ Timeout decides → How long to wait

🔁 Retry decides → When to try again

⚡ Circuit Breaker decides → When to stop

Together they make systems reliable 🚀

Topics covered:
System Design, Timeout Pattern, Microservices Architecture, Distributed Systems, Backend Engineering, System Reliability, Fault Tolerance, Resilient Systems, API Timeout, Retry Pattern, Circuit Breaker Pattern, High Level Design, Scalable Systems, Software Architecture, HLD Interview Preparation

---

<a id="q-152" name="q-152"></a>
### Question 152: Sounds backward? It’s actually smart strategy. Let’s decode it — but startups begin with Monolith?

> *Source: [DarpanSharma](https://www.facebook.com/reel/2418174978713214/)* · [⬆ Top](#top)

☄️ Netflix runs on Microservices... but startups begin with Monolith?!
Sounds backward? It’s actually smart strategy. Let’s decode it 👇🔥

🏗️ MONOLITH = ONE BIG APP
Startups usually build everything in one single application.
It’s faster to develop, easier to test, and simpler to launch early versions.

⚡ SPEED MATTERS FOR STARTUPS
When you’re validating ideas, you want results quickly.
Monolith helps teams ship features fast without managing complex infrastructure.

🧩 MICROSERVICES = MANY SMALL APPS
Netflix breaks its system into smaller independent services.
Each service handles one job like payments, streaming, recommendations, or user profiles.

📈 SCALE DEMANDS SPLITTING
When millions of users hit the platform, one big app becomes risky.
Microservices allow Netflix to scale only the parts that need more power.

🔄 INDEPENDENT UPDATES
Netflix teams can update one service without breaking others.
This keeps releases faster and reduces system-wide failures.

⚠️ BUT MICROSERVICES ARE HARD
They need strong monitoring, networking, and DevOps setup.
That’s why startups avoid them early and switch only when scale demands it.

🔥 Short Answer:
Startups choose Monolith for speed.
Netflix uses Microservices for massive scale and reliability.
😎 Build simple first. Scale smart later. That’s the real engineering move.

🧠 Share with your startup founder friend
#SystemDesign #Microservices #foryou #instagram #fyp ScalableSystems SoftwareArchitecture

---

<a id="q-153" name="q-153"></a>
### Question 153: Why is statelessness important when running multiple Spring Boot replicas behind a load balancer?

> *Source: [Cake Port](https://www.facebook.com/reel/1579039527001872/)* · [⬆ Top](#top)

Day 109 / 365 – Backend Interview Series🚀
Q: Why is statelessness important when running multiple Spring Boot replicas behind a load balancer?
.
What Actually Happens?
Imagine you have 3 Spring Boot replicas:
User → Load Balancer → Instance A / B / C
.
A user's first request reaches Instance A.
.
The next request may reach Instance B.
.
If user/session state is stored only in Instance A's memory:
❌ Instance B doesn't know the state
❌ Users may lose sessions
❌ Scaling becomes difficult
❌ Instance failure can cause data loss
.
Why Keep Services Stateless?
1️⃣ Any Instance Can Handle Any Request:
Every replica can process a request without depending on another instance's local memory.
.
2️⃣ Easy Horizontal Scaling:
Add or remove replicas without worrying about which instance holds the user's state.
.
3️⃣ Better Fault Tolerance:
If Instance A goes down, another replica can handle the next request.
.
4️⃣ Externalize Shared State:
If state is required, keep it in a shared system such as Redis or a database, rather than local application memory.
.
5️⃣ Works Better with Load Balancers:
Requests can be distributed freely across replicas without relying on sticky sessions.
.
Important:
Stateless doesn't mean “the application has no state.”

It means request-specific state isn't dependent on a particular application instance.
.
---
Production Rule:
Keep application instances stateless and externalize shared state when horizontal scaling is required.
.
---
Interview One-Liner:
Stateless Spring Boot replicas allow any instance behind a load balancer to handle any request, making the application easier to scale, recover, and deploy reliably.
.
🔁 Follow backendMorphism for Day 110 / 365

---

<a id="q-154" name="q-154"></a>
### Question 154: The API Wall: Why Apps Freeze Under Concurrent API Calls

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1026559436561969/)* · [⬆ Top](#top)

**The Problem / Risk:**
An application may respond instantly for 1 or 10 API calls in a demo, then freeze when 100 API calls arrive concurrently. Common causes include:
- **Synchronous call chaining:** Chaining API calls sequentially and waiting on every response.
- **Missing resilience controls:** No retry logic, no rate limiting, and no queuing.

**Solution / Hardening Steps:**
The fix is architectural rather than making more API calls:
1. **Batch processing:** Group operations instead of sending individual synchronous requests.
2. **Caching:** Cache results to avoid redundant API calls.
3. **Async queues:** Offload work to asynchronous queues instead of blocking on responses.

**Key Takeaway:**
If an app is fast for a single user in a demo but slow for concurrent users in production, it has already hit the API wall.

---

<a id="q-155" name="q-155"></a>
### Question 155: Why do companies use Retry with Exponential Backoff instead of retrying immediately?

> *Source: [Cake Port](https://www.facebook.com/reel/2542355489527427/)* · [⬆ Top](#top)

Day 108 / 365 – Backend Interview Series🚀
Q: Why do companies use Retry with Exponential Backoff instead of retrying immediately?
.
What Actually Happens?
A request to another service fails due to a temporary issue.
.
If thousands of clients retry immediately...
❌ The failing service gets overwhelmed.
❌ Recovery takes even longer.
❌ The system can enter a retry storm.
.
Why Use Exponential Backoff?
1️⃣ Give the Service Time to Recover
.
Instead of retrying instantly, wait before each retry.
.
Example: 1s → 2s → 4s → 8s
.
2️⃣ Reduce Retry Storms
Spreading retries over time prevents thousands of clients from hitting the service simultaneously.
.
3️⃣ Improve Success Rate
Many failures are temporary. Waiting briefly increases the chance that the next retry succeeds.
.
4️⃣ Add Jitter
Introduce a small random delay so clients don't all retry at the exact same moment.
.
---
Production Rule:
Never retry immediately. Use exponential backoff with jitter and set a maximum retry limit to protect downstream services.
.
---
Interview One-Liner:
Exponential backoff spaces out retries by increasing the delay after each failure, reducing system load, preventing retry storms, and improving the chances of successful recovery.
.
🔁 Follow backendMorphism for Day 109 / 365

---

<a id="q-156" name="q-156"></a>
### Question 156: You upload ONE video to YouTube. Why does YouTube store multiple copies?

> *Source: [Cake Port](https://www.facebook.com/reel/960370973381185/)* · [⬆ Top](#top)

```
Day 45 / 365 – Backend Interview🚀
Q: You upload ONE video to YouTube. Why does YouTube store multiple copies?
.
👉 Most developers think:
“Reduce quality dynamically while streaming” 🤔
.
👉 Real systems pre-process videos BEFORE users watch them
------
🔁 What Actually Happens
1️⃣ Video uploaded → processing pipeline triggered ⚙️
.
2️⃣ Transcoding
👉 One video converted into multiple qualities:
✔ 144p
✔ 360p
✔ 720p
✔ 1080p
✔ 4K
.
👉 YES — separate versions are stored ✅
👉 Pre-processed once → streamed instantly to millions
.
3️⃣ Video Chunking 📦
👉 Each quality split into small 2–10 sec chunks
✔ Smooth playback
✔ Faster seeking
✔ Less buffering
.
4️⃣ Adaptive Streaming ⚡
👉 Slow internet → lower quality chunks
👉 Fast internet → HD chunks
✔ Auto-switches dynamically
✔ Uses HLS / DASH protocols
.
5️⃣ CDN Distribution 🌍
👉 Video chunks cached closer to users globally
✔ Lower latency
✔ Faster streaming
✔ Reduced server load
.
6️⃣ Async Processing 📬
Upload → Queue → Workers handle:
✔ Transcoding
✔ Thumbnails
✔ Subtitles
✔ Copyright checks
------
⚠️ Senior Insight
👉 YouTube handles 500+ hours of uploads every minute 💀
👉 Everything is automated at massive scale
------
🎯 Key Point
Upload → Transcode → Chunk → CDN → Adaptive Streaming ✅
```

---

---

<a id="q-157" name="q-157"></a>
### Question 157: What is If you picked a great job, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1436084552010986/)* · [⬆ Top](#top)

- If you picked a great job, if you missed it, that's the exact type of mistake that can cost you an offer.
- You've probably already tried prepping by reading this book and watching two hour YouTube videos on system design, but unfortunately, you can't build real architectural instincts with just passive learning like that.
- You have to put your brain to work making real decisions like you just did. That's why I build DevMax, the dual-lingo for system design.
- Every day, you get real world system design questions sent to your phone that you have to actually use your brain to solve. If you get it wrong, no worries.
- We'll bring it back a week later and a month later to make sure that you actually learned and understood the concept. You can literally do this in five minutes every morning while you're having your coffee.
- Don't wait forever, crude or to email you to try to cram distributed systems in a weekend. It doesn't work.

---

<a id="q-158" name="q-158"></a>
### Question 158: The Advent of System Design is FREE and coming SOON — How does it work and what are the key takeaways?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1897115421657280/)* · [⬆ Top](#top)

- I'm hosting the Advent of System Design. For every single day in December, I've written questions about the most important concepts in System Design.
- Both the ones that are going to help you out on the job and the ones that you're going to see in an interview.
- You're going to get math problems like the type of the back of the envelope estimates everyone's supposed to know how to do in an interview.
- You're going to get multiple choice questions around the types of trade-offs you need to make and the concepts you need to know.
- And you're going to get interactive simulations that test your ability to debug something on call or make appropriate trade-offs under a type budget.
- It should only take you about five minutes a day and as you go, you get stars which you can use to unlock ornaments on your Christmas tree.
- If you're going to actually do this, send this real to a friend who's going to do it with you so you can hold each other accountable. So many people working on things alone get lazy and give up halfway through.
- It's 100% free and you can check it out at devmax.dev-forge-advent or comment-advent for the link.

---

<a id="q-159" name="q-159"></a>
### Question 159: Here's my 45-minute system design studying routine — How does it work and what are the key takeaways?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1814075826488559/)* · [⬆ Top](#top)

- I start off by reading a little bit of designing data and sensitive applications. This book is intense, so 20 minutes is all I can do. Then I practice with some hands-on questions in DevMax.
- It's a lot of the similar content from the book, but I actually get to practice answering real questions and competing against other developers.
- Then I read some case studies on hello interview with some of the most common system design questions you'll actually see.

---

<a id="q-160" name="q-160"></a>
### Question 160: Internships Website that every student should know — How does it work and what are the key takeaways?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1765676417891862/)* · [⬆ Top](#top)

- AIAutomation
- ProductivityTools
- FutureOfWork
- StudentProductivity
- TechEducation
- These are the constants that every single software engineer should know. Trust me, these are boring, but they're going to save your life in a system design interview.
- First, there are 86,400 seconds in a day, which you can round to roughly 100,000 seconds in an interview. This lets you quickly estimate traffic. 1 million requests per day is about 10 requests per second.
- 10 million is about 100. 100 million is about 1000. And a billion is about 10,000. Next, latency. Accessing RAM takes about 100 nanoseconds. Accessing an SSD takes about 100 microseconds.
- And sending a packet from California to the Netherlands and back takes about 150 milliseconds. Finally, availability. 3 nines allows about 9 hours of downtime per year. 4 nines is just under an hour.
- And 5 nines is only about 5 minutes. Remember these numbers, and a lot of back-of-the- envelope math gets way easier. If you want to test yourself on this stuff, you can do it in my app, DevMax.

---

<a id="q-161" name="q-161"></a>
### Question 161: What is Devmaxx Leagues out now, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1715523673020988/)* · [⬆ Top](#top)

- LMK any other feature requests yall have here or inside the discord! Always trying to make things better for everyone.
- The reason why most people never master system design is because they don't practice consistently. That's why today I'm launching DevMaxLeagues.
- Every week you'll be matched up against other DevMax users to compete or in the most XP.
- You're an XP by practicing system design, completing the daily question, maintaining your streak, completing lessons, and solving questions you've missed in the past.
- If you finish near the top of your league, you'll climb the ranks and get faced against better and better opponents.
- DevMax now has thousands of people practicing system design, so I wanted to build something to keep people accountable and make sure you're actually practicing every day. I'll see you on the later board.

---

<a id="q-162" name="q-162"></a>
### Question 162: What to practice to land a Software Engineering job?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2727058541011789/)* · [⬆ Top](#top)

- If you're applying to jobs but getting no responses, work on adding more projects to your resume. If your resume is good but you're failing the technical screen, focus on the lead code.
- If you're passing the technical but can't communicate about actual software products or a system design interviews, then practice system design on the daily dev.

---

<a id="q-163" name="q-163"></a>
### Question 163: These free tech certifications can help you learn in-demand skills — How does it work and what are the key ...

> *Source: [Arjaythedev](https://www.facebook.com/reel/1715798956231368/)* · [⬆ Top](#top)

**Full Question:** These free tech certifications can help you learn in-demand skills — How does it work and what are the key takeaways?

- These free tech certifications can help you learn in-demand skills, validate your knowledge, and add relevant credentials to your resume.
- Don’t collect certificates just for the sake of it. Choose certifications related to the role you want, complete the coursework, and build projects alongside them.
- [free tech certifications, free certifications, tech certifications, student certifications, resume building, IT certifications, coding certifications, career development, tech skills, free courses]
- This app is the best thing I've found to learn system design.
- You get new questions every single day, automatic review for questions that you've missed in the past, lessons with quizzes at the end to take you through the fundamentals, GitHub style progress tracking, and you get to level up through the software engineering ranks as you get better.

---

<a id="q-164" name="q-164"></a>
### Question 164: What are the most common system design interview questions?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1015320787841380/)* · [⬆ Top](#top)

- 3. Design a chat app like WhatsApp. Tests if you can dig through product requirements, understand NoSQL databases like DynamoDB, use websockets at scale, etc. Most major companies ask this question.
- 2. Design a social media app like Instagram. Tests if you understand fan out, image and video processing, CDNs, The Celebrity problem, etc.
- 1. Design a URL Shortener. For some reason everyone loves asking this question. It’s fairly straightforward once you know it, and tests core skills like unique identifier generation, basic RESTfulAPI design, etc.
- If you want to practice system design every day, download The Daily Dev on the App Store.
- In third place we have designed a chat app, Meta, Google, Amazon, and pretty much every major company asks this question.
- It tests if you can probe through complex product requirements like how do users receive messages when they've been offline for a month, specific technologies like web sockets and server sent events, and of course clean database and API design.
- Okay, I know that one. What's next? Next we have design a social media app like Instagram X or YouTube. This one tests if you know how to design applications for truly massive scale.
- It also proves you know specifics about things like image and video processing, CDNs, and serving content effectively to users. Okay, so what's the most popular one?
- Number one, we have design a URL shortener like tiny URL. This is like the two sum of system design questions for some reason.
- It's an easy enough question to understand and it tests if you know how to do things like design clean APIs, understand trade-offs between different ways to store your data, and if you understand how to generate unique identifiers properly, how should I study for these?
- I would start by reading designing data intensive applications. This is one of the most goaded books ever for learning system design. And I would download the daily dev. It's like dual-lingo for system design.
- You get daily system design questions, lessons to take you through the basics and progress tracking as you get better over time. Comment, dev, for the link.

---

<a id="q-165" name="q-165"></a>
### Question 165: What system design concepts are the most important to you?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2137237577065241/)* · [⬆ Top](#top)

- System design concept tier list
- Ranked on how useful I think it is to know about / be able to implement these concepts.
- Graph QL, D tier, it can be useful, but people always integrate it before they need it and it usually ends up overcomplicating your app or service.
- Micro services, C tier, there's a time and a place for these, but most people don't need them. It just adds complexity and you don't have the scale necessary for them to actually help you.
- Real-time architecture, B tier, you probably don't need things to happen in real time, usually better off with an async process.
- Search, also B tier, highly specialized tool, it's great when you actually need it, but most of the time people reach for search before it's necessary.
- Serverless, also B tier, I can save you a lot of time and money, but at enterprise scale, it usually costs more than it's worth to build your own solution, and if you're trying to learn what people actually use in enterprise, then a lot of the time you should start by doing what they do, building things yourself.
- Object storage, A tier, you pretty much always need this. Image and static files, object storage is the place for them. Qs, also A tier helps with async processes, distributing load, great addition to most systems.
- Load balancers, A tier, on any large scale system or in any interview, you're pretty much going to have to use horizontal scaling and in that case, you need to understand how load balancers work.
- Rest A PIs, S tier, 99% of applications should be using restful A PIs. CDNs, also S tier, remarkably easy to set up, huge win for performance and very cheap. Databases, that even a question?
- Yeah, I don't know if I agree, dude. That's fine, go make your own.

---

<a id="q-166" name="q-166"></a>
### Question 166: What if the user wants to compress eight files?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1502151110871478/)* · [⬆ Top](#top)

- For today's software engineering interview, we'd like you to explain multi-threading. Okay, let's say a user wants to do something like compress multiple different files.
- With a sequential program and one singular thread, the CPU has to compress one file at a time. If each compression takes 10 seconds, this total operation will take upwards of 40 seconds.
- Now, assuming we have a four-core CPU, the CPU can execute four threads at the exact same time. So now we can be compressing all these files at once and our job will only take around 10 seconds, much faster.
- We just use eight threads? Okay, when we have more threads available than CPU cores, the CPU does something called context switching to execute these threads.
- The way this works is your core will basically work on one process and then switch over to the other one and keep doing this back and forth.
- So it's not actually executing the job at the exact same time, but you get the illusion that it is because it's switching between them so quickly.
- Now, as you can imagine, the act of switching between different threads actually takes time.
- So if we only have a four-core CPU, going to eight threads will slow down our process instead of just using four threads, finishing up the four jobs in parallel and then finishing up the next four jobs in parallel.
- So would you ever use more threads than cores?
- Let's say if we want to do some web scraping on multiple websites, the slow part about this is waiting for the network to respond to our request, not making the request themselves.
- With one thread, we can send a request to each website, wait for it to respond and then send a request to the next website. This total operation would take about four seconds for all of these websites.
- So we're just gonna use four threads here again and wait for the first four to complete.
- So with four cores, we can only be working on four things actively at the same time, but with something like a web scraping, we don't actually need the CPU to do very much work.
- It can just start all eight of these jobs with eight different threads and then it doesn't matter if the CPU is switching between the threads because it's not actually doing anything.
- We're just waiting for these network requests to get back to us. This means that for high-oh bound tasks, going with more threads than cores is actually very common and great strategy to speed things up.

---

<a id="q-167" name="q-167"></a>
### Question 167: How do you write like a senior engineer?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2144067546331954/)* · [⬆ Top](#top)

- Here's three tips to make you write better than 99% of engineers. Number one, keep it short.
- I don't care if you spent a day researching or a month presenting information clearly and concisely is the mark of a great engineer.
- Present your key findings or conclusions, but leave details to the appendix section of your document.
- If somebody wants to learn more, they can look there, but the average person probably doesn't and shouldn't have to read through that much garbage. Number two, consider your audience.
- If you're presenting something to software engineers, network engineers or managers, your document should look different. For an audience of software engineers, you should focus on what technical trade-offs you made.
- For an audience of managers, you should focus more on business goals and outcomes. Number three, use simple language. At the end of the day, you want reading your document to be as painless and clear as possible.
- So use language that everybody can easily understand and read. If you want more system design advice for Big Tech,

---

<a id="q-168" name="q-168"></a>
### Question 168: System design has four levels, starting with a single stack guy — How does it work and what are the key tak...

> *Source: [Arjaythedev](https://www.facebook.com/reel/2614665022264098/)* · [⬆ Top](#top)

**Full Question:** System design has four levels, starting with a single stack guy — How does it work and what are the key takeaways?

- This person knows one framework, one database, and they use one machine. They apply that to everything, whether it's a crowd app or a full scale system. This gets you pretty far, especially with small scale apps.
- At level two, you learn the three-tier architecture, presentation layer, application layer, data layer, clear separation of concerns between different parts of your app.
- You always use restful APIs, and you have one server for your back-end and your database. At level three, you learn about scale, horizontal scaling, load balancing, and standard cap theorem trade-offs come in here.
- You can take that same three-tier architecture, deploy it across multiple machines, and scale up and down as needed. Level four, distributed systems architect.
- This is where we master things like queues and asynchronous systems, vent-driven architecture, state and coordination, partial failures, global deployments, multi-region failover, all come in at this stage.
- You should even be able to migrate from one database to another. If you're looking to level up in system design,

---

<a id="q-169" name="q-169"></a>
### Question 169: What is Big Tech SWE Interview Process, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/710391188504575/)* · [⬆ Top](#top)

- Total 6-8 rounds, hours of work, all for an offer that may not come.
- This is exactly what to expect when you interview for a big tech software engineering job in 2026. First, a phone call from HR.
- To me, this is pretty much a check if you're a real person and you actually wrote the resume that you applied with. Expect to be asked one or two simple behavioral questions and possibly easy technical questions.
- Next, a virtual technical round. This is a 45 to 60 minute standard data structures algorithms interview. Usually two lead code-style questions, either two mediums or a medium and a hard.
- This goes well, you'll be invited to an onsite, though these are actually usually virtual now.
- This consists of four to six interviews over a course of a day with a mix of data structures and algorithms, system design and behavioral questions. You clear that, you can make it to the team match stage.
- Been seeing more and more companies do this recently, but it's basically a way for hiring managers and teams to ask you specific questions to see if they want you on their team.
- This can take anywhere from a few days to a few months if you're unlucky. Startups and smaller companies have been changing their process. So comment down below if you want me to cover those as well.

---

<a id="q-170" name="q-170"></a>
### Question 170: Okay, but I can't configure the ISP's router, right?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1495773385033183/)* · [⬆ Top](#top)

- Port Forwarding
- This is one of the basics of networking that all software engineers & CS majors should at least be aware of.
- And you give me a simple example. So let's say I'm running a Minecraft server on my laptop and I want to be able to play with my friends.
- All I would do is host that server on my local laptop on port 3000, then tell my router that anybody that connects to my public IP at port 8080 should be forwarded to 3000 in my local network.
- Basically, your home has one public IP address, which is your router and the devices within your network like your laptop or your phone have private IP addresses or addresses that can't be directly accessed from the internet.
- But now to conserve IPs, a lot of internet service providers use something called carrier grade NAT.
- Basically, meaning even your home router doesn't have a public IP address, it's netted behind an internet service provider's router which might have hundreds of other home networks behind it. Exactly.
- In case you can't port forward because you don't have access to configure rules on this router. So then how do I get around that? Well, that's where you can use tunneling.

---

<a id="q-171" name="q-171"></a>
### Question 171: Always prioritize restoring service. — So how do you actually do this?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1334708497926829/)* · [⬆ Top](#top)

- Learned this lesson the hard way, but the company always prioritizes availability.
- I deployed code that broke prod multiple times while I was working on Amazon and one of the most important lessons I learned is that when your code breaks, your job is not to fix the bug. It's to restore service.
- Most of the time, your first course of action should always be to look at whatever recent changes went out and roll them back, or if you don't stick an unusual traffic pattern, cut off whoever's causing that unusual traffic pattern.
- You should not stare at the most recent change and figure out exactly what about that change broke your code base. You know what was working before, roll back now, investigate after the fact.
- Now, as soon as the issue is resolved, you should dive deeply into what happened, review the entire incident timeline, why your automated test didn't catch this failure, and what you could do next time to make sure a change like this never makes it to prod.
- But all that comes after restoring service to customers.

---

<a id="q-172" name="q-172"></a>
### Question 172: Why do software engineers still use VIM in 2025?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1089358199775273/)* · [⬆ Top](#top)

- Vim in the big 25 🥀
- I’m not a vim power user, but I 100% use it every day for small changes, and so does everyone else (sorry emacs & nano).
- First reason is, it's fast and convenient. I can open up VIM, make a couple one line changes and save all in a couple seconds. I don't need to open up a full IDE to deal with that.
- Okay, but I can open VS code in one line too and it's pretty quick to make changes. The second reason is that VIM is everywhere.
- If you log onto somebody's server and you wanna make a quick change, you're working on locally, working on a container, or if you're even writing a commit message and get, you know it's going to be VIM and it's going to work exactly how you expect.
- Okay, but my IDE is so extensible, I use so many plugins every day. Well, VIM is also extremely customizable and scriptible and people have been setting up their environment there for over 30 years.
- So if you're a developer who's been using VIM your entire life and someone tries to convince you to switch to VS code, think about how long it would take for you to get all those integrations set up and get everything working the same way you have it and know it in VIM.

---

<a id="q-173" name="q-173"></a>
### Question 173: My first year of college is a CS major — How does it work and what are the key takeaways?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1532995217709132/)* · [⬆ Top](#top)

- I've probably applied to 150 or 200 internships. I really wanted a job that year and it was just not happening through cold applies. So, you know, I'm from Sunnyvale. We do a little napotism there.
- I reached out to my entire network. My friends, my friends, parents, everybody looking for somebody that could hire me. And eventually one of my friends, dad's friends knew somebody that could hire me.
- And it was for this internship that was fully remote and unpaid. And I had no idea what I was going to be doing.
- Anyways, I get in and on the first day I have a meeting with a CTO and this is a small company, like five people. He says, okay, your first task is to wipe whatever current laptop you're using and install Arch Linux.
- And yeah, check back to me in about a week. And I'm like, a week to install one thing. I mean, I am unpaid, so I guess I'll take my time. But yeah, as soon as I go to do it, like, there's no internet.
- And I can't figure out how to even get the thing going that lets you connect to internet. There's no user interface. There's nothing. And this was my only computer at the time. So now I have bricks, my only computer.
- I had no idea what to do now. I work on a Mac.

---

<a id="q-174" name="q-174"></a>
### Question 174: Okay, but hypothetically, how would somebody get all the machines to perform this attack?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1777822189543534/)* · [⬆ Top](#top)

- DDOS Explained (NOT how to do one)
- How does a DDoS attack work? Not sure why you're asking, but before we cover a DDoS or distributed denial of service attack, let's first cover a regular denial of service attack.
- To accomplish this, a single user usually uses their own computer or a proxy to make a bunch of requests to a given server or service they want to take down.
- Okay, but that sounds pretty easy to prevent from the server side. Exactly, you can block that with simple rate limiting or an IP band and whatever machine the user is using to accomplish the attack.
- That's why the distributed denial of service attack was created.
- Instead of using one machine to make all these requests, you use hundreds or even millions to all send requests to a server at once, so it seems like a real traffic.
- Well, they could rent out 100,000 virtual machines and do it that way, but if you're okay with committing a DDoS attack, you're probably also okay with creating malware and installing it on users' computers.
- So that's what you do. You create malware and get real users of the application you're trying to DDoS to install it.
- Then when it's time to perform the attack, you orchestrate requests from all these users with the malware installed at once.
- So this underlying service, this all looks like semi-legitimate traffic because it's coming from legitimate users of the product. Okay, and what can the service owner do to protect against this?
- There is no easy solution for this, which is why this actually does semi-frequently take down large companies, but some of the common strategies are anomaly detection on requests using a CDN and extremely robust auto-scaling for events like this.

---

<a id="q-175" name="q-175"></a>
### Question 175: Okay, how about for chats that are reported by a human or don't exactly meet the denial list criteria?

> *Source: [Arjaythedev](https://www.facebook.com/reel/815462401211867/)* · [⬆ Top](#top)

- System Design: Club Penguin Chat Moderation
- Simple system which you could plug into any game. Hopefully y’all played as much club penguin as I did 😂
- For today's software engineering interview, we'd like you to design a chat moderation system for an app like Club Penguin. Okay, that sounds simple.
- We'll just add a simple denial list of words that can't be used on the client side and we'll also make sure that the client prevents users from sending more than five messages per second.
- You'd trust the client to handle all that validation. We'll keep the rules on the client side so users get fast feedback whenever they break the rules but we'll maintain the authoritative rules on the server side.
- Whenever a chat message is sent, we'll do things like normalize the casing, trim out any spacing, convert, delete, speak to normal words, and then run the denial list and look for any band words in their chat.
- Then we'll distribute that out to all the other clients playing the game. Chats that don't meet any rules in our denial list but are reported by a human will go into a pipeline for further processing.
- We'll have a text classifier, which will take the chat and give it a score based on how likely it is to violate our rules. If it comes up with something greater than 0.92, we'll immediately ban the user and that chat.
- If it's borderline between 0.55 and 0.92, we'll flag it for human review and if it's less than that, we'll allow it to go out.

---

<a id="q-176" name="q-176"></a>
### Question 176: Go wish @jobless.sean luck with his job search — Have you guys seen this trend?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1852262692066549/)* · [⬆ Top](#top)

- In all seriousness he probably got the role and they just wanted to push him to see how far he could go. System design is becoming more and more common for interns, as coding becomes easier and easier to crack with AI.

---

<a id="q-177" name="q-177"></a>
### Question 177: Why do people switch to microservices?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1882765905686398/)* · [⬆ Top](#top)

- In the beginning, most people can and still do just use one monolith for everything. This contains all your application logic and maybe connects to one database.
- As your application grows, you'll hire more and more developers to work on different features. Now, as the nature of having a large application, the better it gets, the longer deployments are going to take.
- So if you want to make a full deployment every time one developer commits a code change, well, some developers are going to be waiting days or even weeks for their changes to go out because builds are going to be running all the time.
- A common strategy to mitigate this is batching together all your changes and deploying them at once to a prod environment. The problem with this is though now we could have 200 changes waiting to be deployed to prod.
- And if one of them happens to break something, we have to roll all those back. And now all these developers can't make any progress because one guy had a bad change. Yeah, that sounds like a huge pain.
- So what did they do? Enter microservices. Developers realize that they could break their service into multiple different services and then developers could independently work on their own products.
- If one developer deploys a bad change to his own service, well, that's fine, he can roll that change back. And none of these guys are going to be affected by it. That sounds awesome.
- Are there any downsides to this approach? Yeah, there are tons, but here's one example. And a model with all application logic is directly integrated. So it's just a matter of passing data between your single server.
- With microservices now when you want to pass data or interact with another service, you have to make a request over the network and networks inevitably fail.
- So this introduces a boatload of failure cases that you now have to handle.

---

<a id="q-178" name="q-178"></a>
### Question 178: Okay, what does a current architecture look like?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1816361125630003/)* · [⬆ Top](#top)

- Slither IO system design
- This is an example of using sticky connections to horizontally scale an application.
- I built this multiplayer web game, but now we're getting way too many players, and it's not scaling. It's pretty simple. My game is just running on one virtual machine, which all the players can connect to.
- The virtual machine can run multiple games, and everything is done in memory, because it's not a very complex game, and this makes it super fast. Okay, just get a bigger virtual machine.
- Yeah, that's what I did at first, but my virtual machine can't get any bigger, and it's costing me a ton of money, and I can't keep scaling up this way for more players.
- All right, then why don't you move to horizontal scaling? Get more virtual machines. I mean, I can't do this, right?
- I need my players to be connected to the same server the entire time, and my load balancer is going to distribute traffic evenly.
- You can configure your load balancer with sticky connections, to make sure clients always get associated with the same server.
- Okay, I guess we could do something like keeping track of the IPs of the player when they connect and assign them to a server.
- Then we can use the load balancer, which will be configured for sticky connections, to send them to the same server every time until the game ends. This seems better, but are you sure you want to use IPs?
- What if you have a bunch of kids in a high school classroom that are all in the school Wi-Fi with the same IP? Good point. Instead of using IPs, we'll give each user a cookie when they want to play our game.
- That way we know what their unique identifier is on a per-player basis instead of something like an IP, which could be shared by multiple devices in a network.

---

<a id="q-179" name="q-179"></a>
### Question 179: Why do people contribute to Open Source Software?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1310657744050618/)* · [⬆ Top](#top)

- It's not like you get paid because they're generous people that want better, free software for everyone. Okay fine, there are actually a couple benefits. Number one, experience.
- As a beginner, it's pretty difficult to get experience working on a real large scale code basis and get feedback from engineers who are familiar with those code bases.
- Contributing to open source gives you both of these things at once. Number two, credibility. Your GitHub profile is basically a public repo.
- If you have a bunch of commits to a bunch of well-known projects and people can see quality code, this is basically a built-in resume for you all on GitHub. Number three, career credibility.
- If you're a committed on large scale projects that companies actually use, it's not uncommon for enterprises to hire you just because you're a committed to that repository and you're familiar with that project.
- They want to bring you in and have you build a similar thing in-house or optimize how they use that service within their company. So, it's about the money.

---

<a id="q-180" name="q-180"></a>
### Question 180: Why can't you just let people web scrape your website?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1671809336830270/)* · [⬆ Top](#top)

- Why companies stop bots
- These are some of the reasons folks don’t want bots on their sites. It costs money, damages the UX for other folks, and doesn’t usually provide much benefit.
- My website is built for humans, not robots. I want to give away information for free, but it needs to be worth my time. To that end, I can keep the content free by running ads on my website.
- When humans look at my ads, I get paid. But when robots look at them, I get nothing. Okay, but it doesn't actually cost you anything. I'm just pulling pages like a normal visitor.
- A lot of bots don't act like humans at all. They can act way faster, make a ton of requests, and this can affect the experience from my existing customers.
- Why do you think it's so hard to buy tickets for a popular concert as soon as it opens up? Okay, but what if I'm actually helping you?
- Like a chat GBT tool where I read your website, get some information from it, and then give that back to the user, but I also provide a link to your website, driving traffic to you.
- In reality, most of those people are just going to read the summary and never actually visit my site. You're getting all the benefit and I'm getting nothing.
- Still, don't you think having more data shared for free on the internet is good for everybody? The data on my website is proprietary. I own it. I invested time and money to collect this data.
- And if you want me to get more high quality data that you can use in the future, well, I need to make the money back on that study so I can perform another one. Fine, can you just give me an API and I'll pay for credits?
- Yeah, sure, that sounds like a win-win.

---

<a id="q-181" name="q-181"></a>
### Question 181: What is I left Amazon, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1267740107875195/)* · [⬆ Top](#top)

- I left Amazon.
- Let me know if you guys have had similar experiences, or different ones. I won’t rule out going back to big tech, but I don’t see it happening in the next 10 years.
- I just left my job at Amazon as a software engineer after two and a half years and it's a very bittersweet feeling.
- I first started Amazon as an intern and I was fortunate enough to return to the same team I was on as a full-time engineer and I had an amazing manager on awesome team and I immediately started learning so much.
- One thing about Big Tech that I think is really underappreciated is how much scale you get to deal with starting from day one.
- I was quite literally working on applications that were serving hundreds of millions of requests starting in my first few weeks at the company and if I made a bad change, those systems could go down.
- I was also able to receive amazing mentorship from people that were much smarter than me, had more life experience than me and were just amazing engineers and people in general.
- All that to say, yeah, there's no other way I would have wanted to start my career than at a Big Tech company like Amazon. Let's talk a little bit about why I left. Number one, the domain.
- The team I work in was designed to do something called network automation. This is basically where we manage the infrastructure for the networks at the various fulfillment centers that Amazon has.
- Well, this was a really cool job and I do think there is amazing job security in networking if that's something you're looking into.
- For me, it wasn't something that I was extremely passionate about so I didn't want to pigeon all my career down this path of becoming an expert in networking. Now the second reason is that I stopped learning new things.
- If you work in software engineering, you know how dangerous this is. The industry moves extremely fast with new technologies, AI and stuff coming out all the time.
- Pretty much every application I was working on relied on the same 5 or 6 AWS services and the same languages so I wasn't really getting new experience or intaking new information that I could make myself a better developer with.
- And finally, big companies just don't or can't move very quickly. Look at the recent talent acquisitions that Meta has been making or the acquisitions of any big company for any startup.
- There's a reason why they have to acquire companies to bring all this innovation in instead of building all this stuff in-house.
- If I stayed in Amazon, I saw a promotion in the next three to four years but I don't want to wait three to four years to get promoted.
- I feel like I'm at a high velocity time in my life where I could get better leverage either working on my own thing or working on a company where things are moving a little bit faster.
- Anyways, no regrets about working on Amazon but it's time for me to go a different direction.

---

<a id="q-182" name="q-182"></a>
### Question 182: Now, how do you find out who has what files or join one of these peer-to-peer networks?

> *Source: [Arjaythedev](https://www.facebook.com/reel/613197381618568/)* · [⬆ Top](#top)

- What is Torrenting?
- DISCLAIMER: Torrenting is a protocol which is a completely legal way to transfer files. I do not support the transfer of files without the consent of the owner of the file using torrenting or any other protocol.
- For today's software engineering interview, please explain torrenting. Unlike a traditional client server setup where you, the client, downloads a complete file from some server, torrenting uses a peer-to-peer network.
- The file you want to download is first split into many different pieces. Peers that are participating in the network might have some pieces of this file or they might have the complete file.
- People that have the complete file are known as seeders and they can help you get some of that file and you also have peers or leachers who are currently downloading a file.
- When you want to download a file, you're not just downloading the entire file.
- Once you're downloading pieces of the file from people all across the network, but you're also uploading pieces of the file that you have to other people that are trying to download this file.
- This way, a decentralized network of people can efficiently distribute files to each other without the need for a centralized server.
- Okay, so everybody participating in the peer-to-peer network is both downloading and uploading different parts of the file at the same time until everybody has the complete file.
- A fairly common way of doing this is called a distributed hash table. Each node that's participating in this torrent network stores some information about what nodes have what torrents.
- In this simple example, let's say I want to download all of one piece.
- My client would reach out to peer one, peer one doesn't have one piece, but it knows that peer three does, so I can go to peer three which can grant me access to the swarm where I can download and upload the file as usual.

---

<a id="q-183" name="q-183"></a>
### Question 183: How do you host your application?

> *Source: [Arjaythedev](https://www.facebook.com/reel/4271530769744821/)* · [⬆ Top](#top)

- Oh, everything just runs on here. I also have a virtual machine that I sometimes use. I have a cluster of virtual machines behind a load balancer and as we get more users, we can scale to as many as we need.
- Our service is deployed globally to multiple regions across the world to get the highest possible availability and the lowest possible latency.
- Whenever a user makes a request, it first goes to Route 53 to pick whichever region we'll have the lowest possible latency and then that region serves their request.

---

<a id="q-184" name="q-184"></a>
### Question 184: Okay, and how about eventual consistency?

> *Source: [Arjaythedev](https://www.facebook.com/reel/732485363100220/)* · [⬆ Top](#top)

- Strong vs Eventual Consistency
- This is a simple explanation how how consistency works in large scale databases. Some caveats to what I say in the video:
- 1. You could configure Postgres and dynamo with either strong or eventual consistency as needed, but they are usually set up as I have explained here.
- 2. You don’t always need to update all replicas, ie if 3/5 are complete you might have a quorum needed to return success, which helps handle the case of a node being down. I can explain systems like this more in a future video.
- For today's software engineering interview, we'd like you to explain strong versus eventual consistency. Large scale databases used in highly available distributed systems often follow this model.
- We'll have one primary database node and multiple replicas which store the same data but help us increase availability. Strongly consistent databases like Postgres work like this.
- When a user sends an update, we first update the primary node and then before we return anything to the user, we update all replicas. Once that's complete, we can return a success to the user.
- Any re-request to any of these replicas after that point will return the updated data as specified by the user who made the update. Eventually consistent databases like DynamoDB work like this.
- When a user sends an update request, all we have to do is write to one database and then we can immediately return a success to the user.
- eventual consistency guarantees that all replicas will eventually converge on the same value. So once that write is successfully returned, we can asynchronously update all of these to have the correct data.
- In that time though, a user might make a re-request and get stale data. Okay, why would anybody ever choose eventual consistency? The two biggest advantages we get here are increased availability and reduced latency.
- If we have to wait for all replicas to return a successful update code before we respond, we have to wait for the slowest replica update.
- In this simple example, it takes only 20 milliseconds to write to the primary node, but 70 milliseconds to write to the other nodes.
- Additionally, if a node fails to respond, we would have to return a failed write and this update would not be able to go through.
- If we're using a model where we support eventual consistency, we can accept that this just failed and once it's restarted or we do something to fix the state of this node, we can synchronize it with the other databases offline.
- So we have increased availability.

---

<a id="q-185" name="q-185"></a>
### Question 185: Okay, what happens when a user uploads a video?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1470490490634657/)* · [⬆ Top](#top)

- System Design: Low Latency
- This is a classic example of using global distributed servers to reduce latency. This is usually done with a CDN. On AWS this would be route 53 + cloudfront.
- For today's software engineering interview, we'd like you to explain how you'd keep a latency low for an app with global users like YouTube.
- Okay, instead of having just one server which holds all our videos, well, deploy servers into all the major regions of the world.
- When a user makes an account, depending on what region they sign up in, we'll tie their account to the nearest server. So when they want to watch a video, they'll always be getting that video from the closest server.
- When a video gets uploaded, it'll first be uploaded to the server tied to that user's account, and then we'll replicate it to all the other servers in the world so other people can view it from their local server.
- What happens if a user travels outside the region where their account was created?
- Okay, yeah, if somebody traveled from North America to Australia, it would still try to use the North American server so they would get pretty high latency on every single request. Can you think of a way to fix that?
- Instead of tying a specific server to a user's account, we can instead pull video from whatever server has the lowest latency to them on any given request.
- For example, if a user is currently in Australia, it doesn't matter if they are born in North America or where their account was created, we can look at the latencies of all the various servers and pick whichever one has the lowest latency.
- In this case, it'd probably be the Australian server. Are there any other advantages? This also gives us higher availability.
- If the Australian server goes down, DNS can instead route over requests to the Antarctic server instead of just failing.

---

<a id="q-186" name="q-186"></a>
### Question 186: Number three is specific question asking, oh, how do I do X?

> *Source: [Arjaythedev](https://www.facebook.com/reel/4182424852038803/)* · [⬆ Top](#top)

- 3 things to do the FIRST week of your internship to make sure you get a return offer. If you do all 3, even if your internship project is mediocre, you still have a decent shot at getting an offer.
- I used all 3 and got a full time Amazon offer the week after I completed my internship. I have another video similar to this, but I really think these are HUGELY important, so I am making another one just to clarify.
- I will be getting my first intern in just over a month, so will probably be posting a good amount of internship tips.
- These are three things you have to do the first week of your internship to make sure you get a return offer. Number one, start a document.
- Now in this document, I want you to write down every single resource you used while you were onboarding and relevant points of contact.
- Let's say you asked a question, you didn't know exactly where to go to but you're a co-worker point and you in the direction of a wiki or a team, write that down, say that there was no documentation for something you wanted to do but you figured it out, create documentation for it, write that down and put it in your dock.
- At the end of your internship, you're going to give this doc back to your team as an onboarding guide for the next intern.
- They'll really appreciate this and it's going to save them a lot of time and paying onboarding the next intern. Now thing number two is going to be set up meetings with all your co-workers and relevant customers.
- In this meeting, I want you to set the first 10 minutes aside for just chat about personal life. Oh, what do you do for fun? How's your weekend? Do you have a wife? Whatever.
- The second 10 minutes is going to be kind of general scope. What do they do at work?
- Now you want to find out what they're doing, what projects they're on, what things they have expertise in so when you have questions, you can go to them for that. What plugins do you like? What ID do you use?
- All those specific questions. Now the last thing you're going to do and this is going to be the most important, is just to be a nice person and be a pleasure to work with.
- Now at the end of the day, your co-workers are going to be the people who are saying, yes, I want to sky back on my team or no, I don't.
- By being a nice person and interacting with all your co-workers, they're going to be more likely to say, yeah, we want them back on the team. They're going to be an offer.

---

<a id="q-187" name="q-187"></a>
### Question 187: How should I approach a system design interview?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1248821707254215/)* · [⬆ Top](#top)

- System Design Interview Blueprint
- This is the best blueprint I have found for system design interviews. Let me know if you guys do anything differently.
- First thing you always want to do is gather the requirements. Imagine the interview or ask you to design YouTube. Nobody could possibly design YouTube in a 45 minute interview.
- So narrow it down to what they're actually asking for.
- That could be something like just designing the part of YouTube that renders videos or just designing the back end where creators can upload videos and view their analytics.
- Okay, what about things like latency and transaction per second requirements? Those are called non-functional requirements and they're equally important.
- Imagine you're designing an app to only serve five requests per day. It's gonna look completely different from an app design to serve one billion requests per day.
- Okay, so after I get through requirements, what do I do next? Next, I like to go into the API design which is how other services will interact with your system.
- You can start at a high level and say what type of protocol you're going to be using, but some interviewers like to get really deep and define endpoints. Make sure you handle security concerns and edge cases here.
- Cover things like rate limiting, authentication and pagination for larger data sets. Okay, once I've designed the API is then one. After that, you can go into a high level design.
- This is where you can briefly cover what technologies you're going to be using throughout the entire app. Well, part of that high level design, you think is the most important.
- Interviewers almost always dig into your data layer. They want to know what database you're using, why you're using it, what are your indexes, how are your tables set up, are using sharding, is their caching involved.
- You need to be prepared to justify all of those decisions. There's so much to consider. How do you know where to start with a database?
- If you've done a good job gathering non-functional requirements and you combine it with a cap theorem, you can usually get a good idea of where to start. But just remember, in a system design, there is no correct answer.
- So as long as you can justify what you've built, you should be good to go.

---

<a id="q-188" name="q-188"></a>
### Question 188: How the heck are we going to build and develop these five different services?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1482834236497051/)* · [⬆ Top](#top)

- microservices or monolith?
- LMK what you guys would do for the food ordering app. IMO it comes down to number of developers you have available, deadlines, scalability, and what people have done before.
- All right, bro, here's the full architecture for the food ordering app. Minds telling me why I'm looking at five different APIs for one app.
- Yeah, I've actually broken everything up into five different microservices, which each handle different parts of the app. We barely have time to work on our current stuff.
- Well, because each service can be owned by a different set of developers, now nobody's going to be blocked on somebody else developing a feature.
- I mean, I guess that's not something of a big team of developers, but how are we going to test stuff? Am I supposed to mock five different APIs calls for every single test that I write?
- Well, yeah, we're going to have to mock things, so that means our tests can individually test a single component of the service.
- With this design, we're also introducing network latency and the possibility for requests to drop between any of these services. If we just had a single model, it would be instant.
- Okay, yes, we could be introducing some network issues and latency throughout the entire thing, but the advantages of single failures not taking down our entire app far outshine that.
- I mean, that is kind of nice, but it's not enough for me. Are there any other major advantages?
- And now instead of having to scale up everything, when we get a bunch of orders in, we can just scale up the order service and we don't have to scale up everything else at the same time. Yeah, I don't know.
- These microservices are cool and all, but I still think we could get this done with a good old fashioned monolith.

---

<a id="q-189" name="q-189"></a>
### Question 189: How does the system find everyone a driver in seconds?

> *Source: [BlackCask](https://www.facebook.com/reel/2643919692721706/)* · [⬆ Top](#top)

- 5,000 people leave a concert and open Uber at the same time. 🏟️🚗 How does the system find everyone a driver in seconds?
- The simplified system-design version:
- Real-time location tracking: driver apps keep sending GPS updates
- Geo-spatial indexing (e.g. Geohash or an H3-style grid): search nearby cells, not the whole city
- ETA ≠ distance: the closest driver isn’t always the fastest (traffic + road network + route)
- Driver matching: rank candidates, send an OFFER (not a booking yet), retry the next driver on decline
- Concurrency control: atomic assignment so one driver is never confirmed for two rides
- Event-driven updates: push notifications / WebSockets keep both apps in sync
- Scalability: distributed services, queues, load balancing, idempotent retries, monitoring
- One cab booking. A whole distributed system.
- Simplified ride-hailing design for learning, not Uber’s actual internal architecture.

---

<a id="q-190" name="q-190"></a>
### Question 190: What is You’re not bad at coding, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1903799420615467/)* · [⬆ Top](#top)

- You’re not bad at coding. You just need to train your brain to think logically. 🧠
- Coding is not about memorising syntax. It’s about understanding problems and breaking them into smaller steps.
- Start with these 3 logic-building videos and improve your problem-solving skills.

---

<a id="q-191" name="q-191"></a>
### Question 191: System Design: What are Architectural Trade-offs and why do they matter?

> *Source: [BlackCask](https://www.facebook.com/reel/2257085265072888/)* · [⬆ Top](#top)

- In simple words, improving one aspect of a system may affect another aspect.
- For example, improving performance might increase infrastructure costs.
- Interviewers are not just checking whether you know Redis, Kafka, SQL, NoSQL, or microservices.
- They want to understand why you chose a particular technology, what alternatives you considered, and what compromises you made.
- Key Trade-offs:
- 1. Performance vs Cost: More servers improve performance but increase infrastructure costs.
- 2. Consistency vs Availability: Latest accurate data vs continuous system availability.
- 3. Scalability vs Complexity: Microservices improve independent scaling but increase maintenance complexity.
- 4. Caching vs Data Accuracy: Caching improves response time but may return outdated data.
- 5. Vertical vs Horizontal Scaling: Bigger server vs adding more servers.
- 6. Synchronous vs Asynchronous: Immediate processing vs background processing.
- 7. SQL vs NoSQL: Structured relational data vs flexible data models.
- Remember this definition:
- “There is no perfect system design that optimizes everything.
- Trade-off analysis helps us choose the most suitable solution by balancing performance, scalability, availability, consistency, complexity, and cost based on business requirements.”
- You're so, you're so precious when you smile Tidin' from the back and drive you wild So I lose myself

---

<a id="q-192" name="q-192"></a>
### Question 192: Most developers don’t struggle with System Design because it’s too difficult — How does it work and what ar...

> *Source: [BlackCask](https://www.facebook.com/reel/1576541513776535/)* · [⬆ Top](#top)

**Full Question:** Most developers don’t struggle with System Design because it’s too difficult — How does it work and what are the key takeaways?

- They struggle because they start with the advanced stuff before understanding the basics.
- Before diving into distributed systems, Kafka, or microservices, build a strong foundation in these 10 concepts:
- Client-Server Architecture — Understand how clients fromtend communicate with backend servers.
- HTTP & APIs — Learn requests, responses, status codes, and how REST APIs work.
- Databases — Know when to choose SQL over NoSQL and why.
- Caching — Understand how caching reduces latency and database load.
- Load Balancers — Learn how incoming traffic is distributed across multiple servers.
- Scalability — Understand vertical vs. horizontal scaling and when each makes sense.
- Monolith vs. Microservices — Learn when splitting an application into smaller services actually makes sense.
- Message Queues — Understand asynchronous processing and event-driven communication.
- CAP Theorem & Consistency — Explore the trade-offs distributed systems make when dealing with network partitions.
- 🔟 Architectural Trade-offs — Learn to evaluate performance, availability, cost, complexity, and scalability instead of blindly copying popular architectures.
- Once you understand these building blocks, designing systems like URL shorteners, chat applications, and video-streaming platforms becomes much easier.
- The secret to System Design isn’t memorizing diagrams. It’s understanding why each component exists and what problem it solves.
- Build your fundamentals first. The advanced concepts will make much more sense.

---

<a id="q-193" name="q-193"></a>
### Question 193: Its a real time scenario and real time system design question of a bank — How does it work and what are the...

> *Source: [BlackCask](https://www.facebook.com/reel/25616909657985218/)* · [⬆ Top](#top)

**Full Question:** Its a real time scenario and real time system design question of a bank — How does it work and what are the key takeaways?

- Its a real time scenario and real time system design question of a bank.
- Step 1: Initiation
- User triggers transfer → backend via REST API
- Bank validates & creates transaction
- Tech: REST APIs, Microservices, ACID
- Step 2: Deduction
- Amount debited in bank ledger (DB entry)
- Not actual transfer yet
- Tech: Double-entry system, DB transaction
- Step 3: Payment Message
- Bank creates ISO/MT103 message via SWIFT
- Tech: Financial messaging (ISO 20022), Encryption
- Step 4: Processing
- Goes into queue, processed async
- Tech: Kafka/MQ, Async processing
- Step 5: Compliance
- AML / fraud checks, may pause
- Tech: Rule engines, ML models
- Step 6: Routing
- Passes through intermediary banks
- Tech: Distributed systems, routing logic
- Step 7: Settlement
- Actual money moves via nostro/vostro
- Tech: RTGS / batch settlement
- Step 8: Receiver Processing
- Validates details
- Tech: Message parsing, validation
- Step 9: Credit
- Receiver account credited
- Tech: DB update, event notification
- Compliance checks
- Intermediary routing
- Settlement timing

---

<a id="q-194" name="q-194"></a>
### Question 194: Uber : Stateless Design - New OTP + ride id check - prevent replay attack — How does it work and what are t...

> *Source: [BlackCask](https://www.facebook.com/reel/2059475211266333/)* · [⬆ Top](#top)

**Full Question:** Uber : Stateless Design -> New OTP + ride id check - prevent replay attack — How does it work and what are the key takeaways?

- Uber : Stateless Design -> New OTP + ride id check - prevent replay attack
- Rapido : chekcs Driver id + session id + ride id + otp
- Uber creates a new OTP for every ride
- That OTP is linked only to that specific trip
- Once the ride is done or expired → OTP is useless
- Think of it like a one-time ticket per ride
- Why? → Strong security, no reuse possible - Stateless design
- 🛵 Rapido (Simple Explanation)
- Rapido shows you the same OTP again and again
- But it is checked along with your ride and account
- So even if OTP looks same, it only works for your current ride
- Think of it like a fixed PIN + ride context
- Why? → Faster, simpler, less system load
- Uber otp - new movie ticket
- Rapido otp : Atm pin

---

<a id="q-195" name="q-195"></a>
### Question 195: Day26/30-365 like follow and save for more such content — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/985986750520435/)* · [⬆ Top](#top)

- YouTube does not store one giant file per resolution. Instead, it uses a process called transcoding and adaptive bitrate streaming:
- Original Upload: When a creator uploads a video, YouTube stores the original file.
- Transcoding: YouTube’s servers convert that file into multiple versions at different resolutions and bitrates (144p, 240p, 360p, 480p, 720p, 1080p, etc.).
- Segmented Storage: Each version is broken into small chunks (a few seconds long). These chunks are stored separately.
- Adaptive Streaming (DASH/HLS): When you watch a video, YouTube doesn’t send the whole file. Instead, it streams these small chunks.
- Your player requests the next chunk at the resolution that best matches your internet speed and device capability.
- DASH - Dynamic Adaptive Streaming over HTTP
- HLS - HTTP Live Streaming
- Efficiency: This way, YouTube doesn’t duplicate the entire video for each resolution it stores optimized, segmented versions. That makes streaming smooth and reduces buffering.

---

<a id="q-196" name="q-196"></a>
### Question 196: Yes, those concepts do come, but not in distributed system — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1983614592363644/)* · [⬆ Top](#top)

- They are usually asked in core Java / multithreading interviews for shared memory systms.
- ⚡ Easy Analogy
- Single computer (threads + locks): Like roommates sharing one fridge - you use a lock so only one person opens it at a time.
- Distributed system (multiple computers): Like multiple houses sharing a virtual fridge. You need rules (locks, leader election, consensus) so people in different houses don’t mess up the food order.
- 1. Distributed Locks
- Think of it like a “key” that only one machine can hold at a time.
- Tools: ZooKeeper, etcd, Redis Redlock.
- Use case: Prevent two servers from updating the same record at the same time.
- 2. Leader Election
- One node is chosen as the “boss” to coordinate tasks.
- Protocols: Raft, Paxos.
- Use case: In a cluster, only the leader decides who writes to the database.
- 3. Transactions with Concurrency Control
- Similar to database transactions but across multiple machines.
- Techniques: Two-Phase Commit (2PC), Three-Phase Commit (3PC).
- Use case: Ensures either all nodes update successfully or none do (avoids partial updates).
- 4. Versioning & Conflict Resolution
- Instead of locking, let multiple updates happen and resolve conflicts later.
- Techniques: Vector clocks, CRDTs (Conflict-free Replicated Data Types).
- Use case: Collaborative apps like Google Docs where edits merge automatically.
- 5. Consensus Protocols
- All nodes agree on the “truth” before acting.
- Use case: Blockchain or distributed databases ensuring everyone agrees on the same state.
- Use locks if you need strict control.
- Use leader election if one node should coordinate.
- Use transactions if consistency is critical.
- Use versioning/CRDTs if you want flexibility and availability.

---

<a id="q-197" name="q-197"></a>
### Question 197: When one microservice fails in a transaction flow — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1630404201601220/)* · [⬆ Top](#top)

- When one microservice fails in a transaction flow, the system behavior depends on how your distributed transaction is designed.
- In microservices, you typically don’t have a single ACID transaction across services, so failure handling is explicitly designed.
- Here’s what happens in real systems:
- Without proper design (bad scenario)
- If services are tightly coupled without a distributed strategy:
- One service completes (e.g., payment deducted)
- Next service fails (e.g., order not created)
- System becomes inconsistent (money deducted but order missing)
- This is called a distributed data inconsistency problem
- With proper design (real-world approach)
- Most systems use patterns like the Saga Pattern
- 🔁 What happens in Saga-based flow:
- A transaction is split into multiple steps, each with a local transaction.
- If one microservice fails:
- ✔️ Step-by-step behavior:
- Previous services remain committed (no rollback like SQL DB)
- Failure is detected
- A compensating transaction is triggered
- Example (E-commerce order flow)
- Order Service → creates order ✅
- Payment Service → deducts money ✅
- Inventory Service → fails ❌ (out of stock)
- Now system triggers compensation:
- Payment Service → refund money 💰
- Order Service → cancel order
- Failure handling mechanisms used
- Retry transient failures (network glitches, timeouts)
- 🚨 Circuit Breaker
- Stops calling a failing service temporarily
- Prevents waiting forever for a slow service
- 📩 Event-driven rollback
- Services publish events like PAYMENT_FAILED, ORDER_CANCELLED
- Key takeaway
- In microservice, when one service fails, the system does not roll back globally.

---

<a id="q-198" name="q-198"></a>
### Question 198: What is System Design interviews, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1882459352462599/)* · [⬆ Top](#top)

- Usually asked in:
- System Design interviews
- Backend Developer interviews
- Java / Microservices interviews
- Experience level 3 to 8 years
- Beginner Friendly Answer
- Real-world analogy
- Think of sending wedding invitations.
- You write one invitation message
- But you send 100 copies to 100 different people
- So even though the message content is one, the delivery happens separately for each person.
- Messaging apps work in a similar way.
- Technical explanation
- When a message is sent to a group:
- 1. The message is first stored once in a message table.
- 2. Then the system creates separate delivery entries for each member.
- So if there are 100 members, the system will create 100 delivery records.
- What actually happens internally
- Example tables:
- Message Table
- message_id | sender | group_id
- 1001 | Kartik | G1 | Hello team
- This is 1 DB write.
- Message Delivery Table
- message_id user_id status
- 1001 U1 delivered
- 1001 U2 delivered
- 1001 U3 delivered
- If the group has 100 users → 100 rows created.
- So here we have 100 DB writes.
- Final Interview Answer
- So if a group has 100 members, the system performs 1 write for the message and around 100 writes for message delivery tracking.
- This helps track read status, delivery status, and notifications for each user separately.
- In large systems like WhatsApp or Telegram, message distribution is usually handled using:
- Message Queues (Kafka / RabbitMQ)
- Fan-out architecture
- Async workers
- This ensures the message is distributed to all group members efficiently at scale.

---

<a id="q-199" name="q-199"></a>
### Question 199: In our project we follow a Microservice Architecture where the application is split into small independent ...

> *Source: [BlackCask](https://www.facebook.com/reel/938868795539280/)* · [⬆ Top](#top)

**Full Question:** In our project we follow a Microservice Architecture where the application is split into small independent services — How does it work and what are the key takeaways?

- In our project we follow a Microservice Architecture where the application is split into small independent services.
- Service-based architecture:
- Each module is a separate microservice.
- Example: Customer Service, Policy Service, Payment Service, Notification Service.
- API Communication:
- Services communicate using REST APIs over HTTP.
- We mainly use JSON request/response.
- All client requests first go through an API Gateway.
- It handles authentication, routing, and security.
- Independent Deployment
- Each microservice can be deployed independently without affecting others.
- Database per Service:
- Each service maintains its own database to avoid tight coupling.
- Service Discovery:
- Services register themselves so other services can locate them dynamically.
- Message Queue for Async Communication
- For background tasks we use event-based communication (Kafka)
- Containerized Deployment:
- Services are packaged using Docker containers and deployed in Kubernetes or cloud environments.

---

<a id="q-200" name="q-200"></a>
### Question 200: Dynamic Pricing / Yield Management – Airlines and ride-hailing apps use algorithms to adjust prices in real...

> *Source: [BlackCask](https://www.facebook.com/reel/2385969328548830/)* · [⬆ Top](#top)

**Full Question:** Dynamic Pricing / Yield Management – Airlines and ride-hailing apps use algorithms to adjust prices in real-time based o — How does it work and what are the key takeaways?

- Dynamic Pricing / Yield Management – Airlines and ride-hailing apps use algorithms to adjust prices in real-time based on demand, supply, and booking patterns.
- Cookies / Personalized Pricing – Repeated searches can be tracked via cookies or user accounts, which may influence how fares are displayed, creating the perception of higher prices.
- Limited Inventory – Finite seats or cab availability means as more people search or book, higher fare tiers are triggered, raising prices.
- Algorithmic Supply-Demand Adjustments – Prices are recalculated continuously using factors like base price + demand factor + inventory factor + time-to-departure factor.
- Mitigation / User Tips – Using incognito mode or comparing across platforms can reduce perceived price hikes.

---

[⬅ Prev: Page 1](01-system-design-distributed-architecture-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 3 ➡](01-system-design-distributed-architecture-p3.md)
