<a id="top"></a>
# 3. Caching, Redis & High-Performance Storage (Part 1 of 2)

[⬅ Prev: Page 9](02-databases-sql-nosql-query-optimization-p4.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 11 ➡](03-caching-redis-high-performance-storage-p2.md)

- **Page:** 10 of 33 | **Questions:** `Q880–Q979` (100 Q&As)
- **Topic Parts:** **Part 1 (`Q880–979`)** · [Part 2 (`Q980–1004`)](03-caching-redis-high-performance-storage-p2.md)

<details>
<summary><strong>📑 Questions on This Page (Q880–Q979)</strong> — click to expand jump links</summary>

880. [Question 880: Layer 10: Three Caching Layers to Reduce Latency and API Bills](#q-880)
881. [Question 881: How would you design the backend to handle this efficiently while ensuring users don’t see stale or incorre...](#q-881)
882. [Question 882: Your application is fast because of caching. But when a popular cache entry expires, hundreds of requests s...](#q-882)
883. [Question 883: Caching Strategy as a Consistency and Staleness Decision](#q-883)
884. [Question 884: Caching Tradeoffs: Stale Data, Invalidation Strategies, and Cache Stampedes](#q-884)
885. [Question 885: Agar beginner ho, toh ye 3 mistakes avoid karna — Redis use kar rahe ho?](#q-885)
886. [Question 886: Imagine debugging a production crash that happens every single night at the exact same time. — The real issue?](#q-886)
887. [Question 887: How Do You Design an Effective Database Caching Strategy?](#q-887)
888. [Question 888: How would you design the system to handle this “hot key” problem?](#q-888)
889. [Question 889: 💬 Aapke system mein cache avalanche handle karne ke liye kya use hota hai — TTL Jitter, cache warming, ya k...](#q-889)
890. [Question 890: Your website isn’t slow. — 🎯 WHEN SHOULD YOU USE CDN?](#q-890)
891. [Question 891: What is Caching and how does its mechanism work?](#q-891)
892. [Question 892: Securing Caching Layers After the Redis-to-Valkey Fork](#q-892)
893. [Question 893: As an Engineering Leader, how would you prevent this cascading failure?](#q-893)
894. [Question 894: Preventing Cross-Tenant Data Leaks in Caching and Shared Layers](#q-894)
895. [Question 895: You have a 2GB RAM server but need to process a 5GB CSV file. How would you design it?](#q-895)
896. [Question 896: Imagine karo koi attacker baar-baar aisi product ID hit kare jo database mein exist hi nahi karti. — phir b...](#q-896)
897. [Question 897: Redis Caching Pitfalls: Invalidation, Stampedes, and Multi-Layer Coherence](#q-897)
898. [Question 898: Redis primarily data ko memory mein store karta hai. — toh data ka kya hoga?](#q-898)
899. [Question 899: Redis mein data store karna easy hai, but usko expire kab karna chahiye?](#q-899)
900. [Question 900: so why are users still seeing OLD results?](#q-900)
901. [Question 901: A single server crashed... — So what went wrong?](#q-901)
902. [Question 902: Why Binary Files Belong in Object Storage and a CDN, Not Your Database](#q-902)
903. [Question 903: Would you use Redis as your PRIMARY database?](#q-903)
904. [Question 904: Modification Done 😉 — Why does everyone use it?](#q-904)
905. [Question 905: Now if that information found in the red is, it will immediately send that information to the user without ...](#q-905)
906. [Question 906: Many candidates say: — What exactly are you caching?](#q-906)
907. [Question 907: INTERVIEWER: — Where would you add caching?](#q-907)
908. [Question 908: Why is Redis so fast even though it's single-threaded?](#q-908)
909. [Question 909: Why does everybody say cache and validation is the hardest problem in computer science?](#q-909)
910. [Question 910: Are you worried about exposing your API keys or handling errors?](#q-910)
911. [Question 911: For today's software engineering interview, explain how you'd prevent cache stampeds — How does it work and...](#q-911)
912. [Question 912: Okay, do we have any kind of caching in place currently?](#q-912)
913. [Question 913: Can you talk about some of the trade-offs of using Redis?](#q-913)
914. [Question 914: Does caching happen on the client side or the server side?](#q-914)
915. [Question 915: They wanna make sure that your design aligns with customer requirements and their future vision for the pro...](#q-915)
916. [Question 916: Does this design work for their use case?](#q-916)
917. [Question 917: Can you walk me through how a checkout session might work with this design?](#q-917)
918. [Question 918: System Design: How does Dynamic / Surge Pricing work in ride-sharing systems?](#q-918)
919. [Question 919: System Design: How do you design a real-time Trending Hashtags service?](#q-919)
920. [Question 920: invalid IDs → cache bypass → SQL load — How does it work and what are the key takeaways?](#q-920)
921. [Question 921: Two users update the same record how do you resolve conflicts?](#q-921)
922. [Question 922: What is Least Recently Used LRU , and how does it work?](#q-922)
923. [Question 923: What is In my project, and how does it work?](#q-923)
924. [Question 924: How do you monitor and Detect the Spike?](#q-924)
925. [Question 925: What is Cache stores data temporarily, and how does it work?](#q-925)
926. [Question 926: What is Day 10/31-365, and how does it work?](#q-926)
927. [Question 927: What Can Block Redis?](#q-927)
928. [Question 928: Why We Use Caching?](#q-928)
929. [Question 929: What is Frontend Optimization, and how does it work?](#q-929)
930. [Question 930: What is Lock Seat Redis/DB , and how does it work?](#q-930)
931. [Question 931: It checks whether you can troubleshoot partial production issues — How does it work and what are the key ta...](#q-931)
932. [Question 932: 1 Global CDN Open Connect — Traffic spikes?](#q-932)
933. [Question 933: When an API feels slow, most people jump straight into tweaking code?](#q-933)
934. [Question 934: Millions of people join the IPL match at the same second, and the app doesn't crash — How does it work and ...](#q-934)
935. [Question 935: You type one letter and Google suggests searches in milliseconds — How does it work and what are the key ta...](#q-935)
936. [Question 936: Verdict: expected. It's eventual consistency. A bug is only if it stays visible for long. — Bug or expected?](#q-936)
937. [Question 937: Billions of posts, feed loads in milliseconds — How does it work and what are the key takeaways?](#q-937)
938. [Question 938: LinkedIn alerts you within seconds of a profile view — How does it work and what are the key takeaways?](#q-938)
939. [Question 939: Nothing stored at all?](#q-939)
940. [Question 940: Both numbers are right. They're right at different moments — How does it work and what are the key takeaways?](#q-940)
941. [Question 941: Redis crashes. The real damage comes next — How does it work and what are the key takeaways?](#q-941)
942. [Question 942: So why does it crash in production?](#q-942)
943. [Question 943: Real reasons: — So why is it so fast?](#q-943)
944. [Question 944: Cache expires. 1 lakh users hit at the same second — How does it work and what are the key takeaways?](#q-944)
945. [Question 945: User A sees User B's private data. Code has ZERO bugs — How does it work and what are the key takeaways?](#q-945)
946. [Question 946: You log in → session saved on Server A — How does it work and what are the key takeaways?](#q-946)
947. [Question 947: Add more servers" is the default answer to scaling — but it can backfire — How does it work and what are th...](#q-947)
948. [Question 948: Does More RAM Always Improve App Performance?](#q-948)
949. [Question 949: Bonus: Is it FULLY single-threaded today?](#q-949)
950. [Question 950: 50 million people press PLAY — Recommendations down?](#q-950)
951. [Question 951: Ever wondered how BookMyShow stops multiple people from booking the same seat?](#q-951)
952. [Question 952: What is Billions of posts 📱, and how does it work?](#q-952)
953. [Question 953: Zomato partner moving on map — where is partner?](#q-953)
954. [Question 954: Handling 1 Million RPS isn’t about code — it’s about smart architecture. — Example: Flash sale traffic?](#q-954)
955. [Question 955: MVP in System Design Interviews — Read This Before Your Next Interview 📌 — 💡 What is MVP in System Design?](#q-955)
956. [Question 956: Design YouTube — say this first?](#q-956)
957. [Question 957: Cache is fast. But it can't replace DB. — WHY CACHE CAN'T REPLACE DB?](#q-957)
958. [Question 958: YouTube server = thousands of miles away 🌍 — Big match tomorrow?](#q-958)
959. [Question 959: Interviewer asks: — How do you not crash?](#q-959)
960. [Question 960: The Shocking Truth — Why not delete instantly?](#q-960)
961. [Question 961: How do you make sure it doesn't crash?](#q-961)
962. [Question 962: 10 lakh people. 1 seat. 10AM ⚔️ — at exact same millisecond?](#q-962)
963. [Question 963: What is Order Dockerfile instructions strategically, and how does it work?](#q-963)
964. [Question 964: How do you use an API Gateway or Aggregator Service?](#q-964)
965. [Question 965: What is Parallelize Microservice Calls, and how does it work?](#q-965)
966. [Question 966: Optimising a Python Web App for High Load — What Actually Matters?](#q-966)
967. [Question 967: 2 of understanding system design interview by LXU In last video we were on chapter 1, scale from 0 to milli...](#q-967)
968. [Question 968: Part 4 mein dekhenge: 3 GB ka video unreliable network par reliably upload kaise hota hai?](#q-968)
969. [Question 969: Why do CDN bills spike unexpectedly cache misses / origin egress and how do you fix them?](#q-969)
970. [Question 970: Cache Penetration, Cash Breakdown, Cash Evalanche 3 Terms, which are in each system design interview and 3 ...](#q-970)
971. [Question 971: Database updated, but cache still serving stale data?](#q-971)
972. [Question 972: Toh kya Redis 1 crore timers chala raha hai?](#q-972)
973. [Question 973: Would you like to see more real-world backend engineering concepts explained like this?](#q-973)
974. [Question 974: Is the latency coming from the network, the backend, the database, or all three?](#q-974)
975. [Question 975: Because fast doesn't mean safe. Cache is built for speed, not for keeping your data — How does it work and ...](#q-975)
976. [Question 976: How many concurrent users are we expecting?](#q-976)
977. [Question 977: Here’s how Redis receives your command, stores your data, and returns it from memory. — What happens betwee...](#q-977)
978. [Question 978: But what happens if the server crashes or the lock expires while processing?](#q-978)
979. [Question 979: Find the bug — Did you catch it?](#q-979)

</details>

---

<a id="q-880" name="q-880"></a>
### Question 880: Layer 10: Three Caching Layers to Reduce Latency and API Bills

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/920428044381455/)* · [⬆ Top](#top)

**The Problem / Risk:**
Hitting the database on every page load for unchanged data (such as product listings, user profiles, or config data) wastes compute, slows down the app, and inflates infrastructure and API bills.

**Solution / Hardening Steps:**
Implement caching across three layers:
1. **Browser Caching:** Instruct browsers to cache static assets (CSS, JavaScript, images) that do not change between deploys instead of re-downloading them on every visit.
2. **CDN Caching:** Platforms like Vercel and Cloudflare include a CDN, but API responses are not cached by default. Caching API responses for even 60 seconds can cut database calls by 95% during traffic spikes.
3. **Application Caching:** Cache results of expensive queries and AI API calls. For example, if 20 users ask the same question, call OpenAI once and serve the cached response to the next 19 users.

**Key Takeaway:**
Effective caching stops you from paying for the same query or AI call twice and can be the difference between a $10/month and a $1,000/month bill.

---

<a id="q-881" name="q-881"></a>
### Question 881: How would you design the backend to handle this efficiently while ensuring users don’t see stale or incorre...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1072641299018894/)* · [⬆ Top](#top)

**Full Question:** How would you design the backend to handle this efficiently while ensuring users don’t see stale or incorrect balances?

🔥 Scenario-Based Backend Interview Question

Interviewer:
Your product has 1 million users, and every user can see their account balance. During a traffic spike, the same balance is requested thousands of times per second, causing heavy database load.

How would you design the backend to handle this efficiently while ensuring users don’t see stale or incorrect balances?

💡 Answer: Cache + Cache Invalidation

Use a distributed cache such as Redis for frequently requested data.

**Flow:** `Client → Account Service → Redis Cache`

↓ Cache Miss

**Flow:** `Database → Update Redis`

When the balance changes:

Payment → Update DB → Invalidate/Update Cache

For financial data, I’d carefully define the consistency requirement before caching; the cache should never become the authoritative source for the balance.

🎯 Interview Tip

The important question isn’t simply “Should I use Redis?”

Ask:

How fresh does the data need to be, and what happens when the cache and database disagree?

👉 Key concept:
Cache-aside + TTL + Explicit Invalidation + Defined Consistency

---

<a id="q-882" name="q-882"></a>
### Question 882: Your application is fast because of caching. But when a popular cache entry expires, hundreds of requests s...

> *Source: [Cake Port](https://www.facebook.com/reel/1107429198398645/)* · [⬆ Top](#top)

**Full Question:** Your application is fast because of caching. But when a popular cache entry expires, hundreds of requests suddenly hit the database at the same time. What just happened?

Day 138 / 365 – Backend Interview Series🚀
Q: Your application is fast because of caching. But when a popular cache entry expires, hundreds of requests suddenly hit the database at the same time. What just happened?
.
What Actually Happens?
This is called a Cache Stampede (or Thundering Herd).
.
Normally: Request → Cache HIT → Response
.
But when a popular key expires: Many requests → Cache MISS → DB → DB load spikes
.
If enough requests arrive together, the database can become the new bottleneck.
.
How Would You Prevent It?
1️⃣ Request Coalescing / Single-Flight
↳ Let one request fetch the missing data while others wait for the same result.
.
2️⃣ Add TTL Jitter
↳ Avoid having many related cache entries expire at exactly the same time.
.
3️⃣ Use a Lock Carefully
↳ Allow only one request to rebuild a popular cache entry.
.
4️⃣ Stale-While-Revalidate
↳ Serve slightly stale data while refreshing the cache in the background.
.
5️⃣ Monitor Cache Misses
↳ Track cache hit ratio, DB load and latency to detect the problem early.
.
---
Production Rule:
A cache protects your database only while requests are hitting the cache. A popular key expiring at the wrong time can suddenly send traffic straight to the DB.
.
---
Interview One-Liner:
“This is a cache stampede. I'd use request coalescing, TTL jitter, controlled locking, or stale-while-revalidate to prevent simultaneous cache misses from overwhelming the database.”
.
🔁 Follow backendMorphism for Day 139 / 365

---

<a id="q-883" name="q-883"></a>
### Question 883: Caching Strategy as a Consistency and Staleness Decision

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1503165758220184/)* · [⬆ Top](#top)

Adding Redis ad hoc without an explicit caching strategy turns a quick performance shortcut into delayed production failures—such as wrong pricing, stale permissions, and surging support tickets months later.

- **Core principle:** Caching is not merely a performance feature; it is a business and architectural decision defining **how stale ("wrong") your data is allowed to be** across different parts of the system.

---

<a id="q-884" name="q-884"></a>
### Question 884: Caching Tradeoffs: Stale Data, Invalidation Strategies, and Cache Stampedes

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1367605128637879/)* · [⬆ Top](#top)

**The Problem / Risk:**
Adding a cache to fix a slow page introduces consistency tradeoffs and new failure modes: users can receive yesterday's data after updates, and expiring popular keys can overwhelm your database.

**Key Challenges & Solutions:**
1. **Manage stale data explicitly:** Caching is a consistency decision, not just a performance feature. When a user updates their profile (name, photo, or permissions), cached responses for 30 seconds or 30 minutes serve stale data. Decide what can be stale and for how long.
2. **Use the right invalidation strategy:**
   - **Time-based expiration (TTL):** Simple lifetime expiry that refreshes when expired; best suited for static content.
   - **Event-based invalidation:** Precisely clears the cache immediately when data changes; best suited for user data. Most applications require both rather than treating all cached data identically.
3. **Prevent cache stampedes:** When a popular key expires and 1,000 requests arrive simultaneously, unprotected caches hit the database with all 1,000 queries at once. Ensure one request refreshes the cache while the other 999 wait.

**Key Takeaway:**
Caching trades consistency for speed—bound staleness intentionally, pair TTL with event-based invalidation, and protect against cache stampedes.

---

<a id="q-885" name="q-885"></a>
### Question 885: Agar beginner ho, toh ye 3 mistakes avoid karna — Redis use kar rahe ho?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1109822528361487/)* · [⬆ Top](#top)

Redis use kar rahe ho? 🚨
Agar beginner ho, toh ye 3 mistakes avoid karna 👇

❌ Har jagah Redis use karna
❌ TTL lagana bhool jaana
❌ Redis down hone par failure handling na hona

Redis fast hai, but **fast ≠ reliable by default.**

Production mein Redis use karte time caching strategy, TTL aur failure handling properly design karna important hai.

---

<a id="q-886" name="q-886"></a>
### Question 886: Imagine debugging a production crash that happens every single night at the exact same time. — The real issue?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2021229928832170/)* · [⬆ Top](#top)

Imagine debugging a production crash that happens every single night at the exact same time.

CPU normal.
Database normal.
Logs clean.

The real issue?
A tiny memory leak inside a cron job silently consuming RAM until production went down 💀

Real backend engineering is not just writing code — it’s debugging systems under pressure.

---

<a id="q-887" name="q-887"></a>
### Question 887: How Do You Design an Effective Database Caching Strategy?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1327646692819755/)* · [⬆ Top](#top)

When a database answers thousands of identical queries per day that rarely change (e.g., 3,500 identical dashboard queries per hour for data that updates at most once an hour), follow a structured caching approach:

1. **Identify repeat offenders:** Find the queries that execute most frequently and change the least—these are your highest-value caching candidates.
2. **Cache at the right layer:** Avoid caching everything in one place with the same lifetime:
   - **Application memory:** Fastest access, but isolated to a single server.
   - **Shared cache (e.g., Redis):** Shared across every server, adding a network hop.
   - **CDN:** Caches at the edge, though invalidation becomes more complex.
3. **Measure after caching:** Track your **cache hit rate** and **database query count**. If database load has not dropped, the cache is not working as expected.

**Key Takeaway:**
Caching is a system rather than a single setting—target high-frequency, low-churn queries, choose the appropriate layer, and verify impact with hit-rate and query-count metrics.

---

<a id="q-888" name="q-888"></a>
### Question 888: How would you design the system to handle this “hot key” problem?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2570510703719401/)* · [⬆ Top](#top)

🔥 Scenario-Based Backend Interview Question

Interviewer:
Your e-commerce application has a Product Catalog service that receives thousands of requests per second. Suddenly, a popular product goes viral and one product ID receives 80% of all traffic.

Your Redis cache is enabled, but that single key becomes extremely hot and starts creating a bottleneck.

How would you design the system to handle this “hot key” problem?

💡 Answer

I would combine cache replication + load distribution + controlled database fallback.

**Flow:** `Product Requests → Load Balancer → ┌───────────┼───────────┐`

↓ ↓ ↓
Cache-1  Cache-2  Cache-3

**Flow:** `└───────────┼───────────┘ → Product DB`

For an extremely popular product, replicate the cached value across multiple cache nodes/keys so all requests don’t hit one Redis key or shard.

Also use:

1️⃣ Cache-Aside — Serve the product from cache whenever possible.

2️⃣ Request Coalescing — Prevent thousands of simultaneous cache misses from triggering thousands of DB queries.

3️⃣ TTL + Jitter — Avoid many cache entries expiring at exactly the same time.

4️⃣ CDN — For highly cacheable, mostly static product data, serve it from the edge.

🎯 Interview Tip

Don’t immediately say “increase Redis capacity.”

First identify whether the bottleneck is one hot key, cache misses, network bandwidth, or the database.

👉 Key concept:
Hot Key → Replicate → Distribute → Protect the Database

---

<a id="q-889" name="q-889"></a>
### Question 889: 💬 Aapke system mein cache avalanche handle karne ke liye kya use hota hai — TTL Jitter, cache warming, ya k...

> *Source: [Backend with Sushil](https://www.facebook.com/reel/29287509850857740/)* · [⬆ Top](#top)

**Full Question:** 💬 **Aapke system mein cache avalanche handle karne ke liye kya use hota hai — TTL Jitter, cache warming, ya kuch aur?

😱 **10 LAKH REDIS KEYS EK SAATH EXPIRE HO GAYI... AB KYA HOGA?**

Imagine karo — Redis mein millions of keys hain, aur suddenly sabka TTL same time pe expire ho gaya. 💥

Cache miss → requests directly DB pe → **massive traffic** → queries slow → timeouts → 💀 DB DOWN!

Is situation ko bolte hain **CACHE AVALANCHE**.

🔥 **Solution? TTL Jitter**

Sab keys ko same expiry mat do. Expiry time mein thoda randomness add karo, taaki requests ek saath database pe na giren.

Simple rule:

**Cache ek saath expire hua, toh DB ko sambhalna mushkil ho jayega!**

💬 **Aapke system mein cache avalanche handle karne ke liye kya use hota hai — TTL Jitter, cache warming, ya kuch aur?**

Follow **@BackendWithSushil** for practical backend & system design concepts. 🚀

---

<a id="q-890" name="q-890"></a>
### Question 890: Your website isn’t slow. — 🎯 WHEN SHOULD YOU USE CDN?

> *Source: [DarpanSharma](https://www.facebook.com/reel/25798862673120465/)* · [⬆ Top](#top)

🔥 Your website isn’t slow.
Your content is just traveling TOO FAR.
Let’s decode CDN in the simplest way 👇

🌍 WHAT IS CDN (CONTENT DELIVERY NETWORK)
A CDN stores copies of your website files on servers around the world. So users download data from the nearest server, not your main one.
Less distance = less delay = faster load.

🍕 REAL LIFE EXAMPLE (Pizza Logic)
Imagine one pizza shop serving the whole world.
Delivery will be painfully slow.
Now open pizza hubs in every country.
People get pizza from the closest hub.
That’s exactly how CDN works.

⚡ HOW CDN ACTUALLY SPEEDS UP YOUR SITE

📦 GLOBAL FILE STORAGE
Images, videos, CSS, JS are saved on multiple servers worldwide.
Your main server doesn’t carry all the load alone.

🚀 FASTER LOADING
Users connect to the closest CDN server automatically.
No manual routing. No extra logic.

🛡️ LESS SERVER PRESSURE
CDN handles most static traffic.
Your backend stays relaxed and stable.

🌐 BETTER GLOBAL EXPERIENCE
USA, India, Europe users all get similar speed.
No “works fast only in one country” problem.

🎯 WHEN SHOULD YOU USE CDN?
Use CDN if your app has:
• Global users
• Images / videos
• Heavy frontend assets
• Traffic spikes
(So basically... almost every modern website 😎)

🧠 INTERVIEW LINE YOU CAN FLEX
CDN improves performance by serving cached content from edge servers close to users, reducing latency and server load.
Boom. Interviewer impressed.

🔥 FINAL TRUTH
Fast websites aren’t faster servers.
They’re smarter networks.
---------------------------------------------------------------
Drop the Topic in comments you're struggling in.. we'll clear it in 30s for forever 🤫 Try it 🙌🏻
---------------------------------------------------------------
📤 Share with someone hosting everything on one server
⚡ Speed is architecture, not luck.

---

<a id="q-891" name="q-891"></a>
### Question 891: What is Caching and how does its mechanism work?

> *Source: [Cake Port](https://www.facebook.com/reel/1260319598847933/)* · [⬆ Top](#top)

Day 6 / 365 – Backend Interview Series 🚀

Q: What is Caching and how does its mechanism work?

👉 Caching is a technique used to store frequently accessed data in fast storage (memory) to reduce response time and database load.

✅ Why we use caching
• Faster response (low latency)
• Reduce database load
• Handle high traffic
• Improve scalability
• Better user experience

✅ Where cache can be stored
• Application memory (Heap)
• Distributed cache (Redis, Memcached)
• Browser cache
• CDN (for static content)

✅ How caching works (mechanism)
1️⃣ Client sends request
2️⃣ Application checks cache first
3️⃣ If data found → Cache Hit → return response
4️⃣ If not found → Cache Miss → fetch from DB
5️⃣ Store result in cache
6️⃣ Return response to client

🔁 Flow:
Client → App → Cache → (if miss) → DB → Cache → Client

💡 Important:
Caching is a concept/design pattern.
Tools like Redis or Memcached are technologies used to implement it.

---

<a id="q-892" name="q-892"></a>
### Question 892: Securing Caching Layers After the Redis-to-Valkey Fork

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1633485161750180/)* · [⬆ Top](#top)

**The Problem / Risk:**
When a critical dependency like Redis changes its license and the open-source community forks it (into Valkey under the Linux Foundation), security patches and community review shift to the fork. Hard-coding a specific Redis client library throughout the codebase makes switching providers costly, and unpinned versions in infrastructure configs can pull unintended defaults during deployment, causing outages or leaving known vulnerabilities unpatched.

**Solution / Hardening Steps:**
1. **Evaluate community-maintained forks:** Assess Valkey as your caching layer and migrate if your infrastructure benefits from active open-source security contributions.
2. **Wrap the cache client in an adapter:** Abstract caching and session storage behind an interface using the adapter pattern so switching providers is a configuration change rather than a full codebase rewrite.
3. **Pin infrastructure dependencies:** Lock every infrastructure dependency (such as Redis/Valkey) to a specific version in your configuration and review updates on a deliberate schedule.

**Key Takeaway:**
Your application's security posture moves with the maintainers of your dependencies—abstract client connections and pin versions so you can adapt safely.

---

<a id="q-893" name="q-893"></a>
### Question 893: As an Engineering Leader, how would you prevent this cascading failure?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2440569250031340/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:

Your application serves millions of users. During a traffic spike, your Redis cache becomes unavailable, and thousands of requests suddenly hit the database, causing a production outage.

As an Engineering Leader, how would you prevent this cascading failure?

💡 Answer: Cache Failure Resilience

1️⃣ Use a Circuit Breaker — Prevent repeated calls to an unhealthy cache.

2️⃣ Protect the Database — Apply rate limiting and connection-pool limits to control fallback traffic.

3️⃣ Use Local Caching — Serve suitable, frequently accessed data from in-memory caches when possible.

4️⃣ Recover Gradually — Restore Redis and gradually shift traffic back to avoid another traffic surge.

**Flow:** `Client Requests → Local Cache → Redis Cache`

↓ Cache Failure

**Flow:** `Rate Limit + DB Protection → Database`

🎯 Leadership Insight

A strong engineering leader doesn’t assume the cache will always be available.

The goal is to design graceful degradation so one infrastructure failure doesn’t bring down the entire platform.

👉 Key concept: Failure Isolation + Load Shedding + Database Protection + Gradual Recovery

---

<a id="q-894" name="q-894"></a>
### Question 894: Preventing Cross-Tenant Data Leaks in Caching and Shared Layers

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1483387233833383/)* · [⬆ Top](#top)

**The Problem / Risk:**
Even with strict row-level security (RLS) configured on your database, a caching layer sitting in front of the database can cause severe cross-tenant data leaks. If a query result (such as a revenue dashboard, invoices, or customer list) is cached after Tenant A's security rules run without scoping the cache key to the tenant, Tenant B's request hits the cache and receives Tenant A's data directly without ever hitting the database.

**Solution / Hardening Steps:**
1. **Scope every cache key to the tenant ID:** Include the tenant context in the key for every cached database query, cached page fragment, and cached API response—no exceptions.
2. **Audit all shared infrastructure layers:** Verify tenant isolation across every shared component, including search indexes, background job queues, file storage paths, and logging pipelines. If a shared layer does not know which tenant it is serving, it should not serve data.
3. **Write an automated cross-tenant access test:** Log in as Customer A and load a page, log out, log in as Customer B, and load the same page; assert that zero data from Customer A appears.

**Key Takeaway:**
Database security is bypassed if your cache or any shared layer is not explicitly scoped to the tenant ID.

---

<a id="q-895" name="q-895"></a>
### Question 895: You have a 2GB RAM server but need to process a 5GB CSV file. How would you design it?

> *Source: [Cake Port](https://www.facebook.com/reel/2807924366248195/)* · [⬆ Top](#top)

Day 112 / 365 – Backend Interview Series🚀
Q: You have a 2GB RAM server but need to process a 5GB CSV file. How would you design it?
.
What Actually Happens?
You can't safely load the entire 5GB file into memory.
.
If you do:
❌ Memory usage spikes
❌ Garbage Collection increases
❌ Application may throw OutOfMemoryError
.
How Would You Process It?
1️⃣ Stream the File
Read the CSV progressively instead of loading the entire file into RAM.
.
Only a small portion stays in memory at a time.
.
2️⃣ Process in Batches
Process records in chunks—for example, 1,000 or 10,000 rows at a time.
.
After processing a batch, release its memory before reading the next one.
.
3️⃣ Batch Database Writes
Don't execute one database transaction for every row.
.
Group records into batches and perform bulk inserts/updates where appropriate. .
.
4️⃣ Use Backpressure
If processing or database writes are slower than file reading, slow down the reader instead of continuously accumulating data in memory.
.
5️⃣ Handle Failures Safely
Track processing progress or use checkpoints so a failure doesn't require restarting the entire 5GB file.
.
---
Important:
Streaming doesn't mean the 5GB file must fit in RAM.
.
The file can remain on disk/object storage while the application processes only a small portion at a time.
.
---
Production Rule:
Don't make available RAM your file-size limit.
.
For large files, use streaming + bounded batches + controlled database writes.
.
---
Interview One-Liner:
Process a 5GB CSV on a 2GB server using streaming, bounded batches, backpressure, and batch database operations instead of loading the entire file into memory. .
.
🔁 Follow backendMorphism for Day 113 / 365

---

<a id="q-896" name="q-896"></a>
### Question 896: Imagine karo koi attacker baar-baar aisi product ID hit kare jo database mein exist hi nahi karti. — phir b...

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2527032697781502/)* · [⬆ Top](#top)

**Full Question:** Imagine karo koi attacker baar-baar aisi product ID hit kare jo database mein exist hi nahi karti. — phir bhi DB DOWN ho sakta hai?

😱 **Redis laga hai... phir bhi DB DOWN ho sakta hai?!**

Imagine karo koi attacker baar-baar aisi product ID hit kare jo database mein exist hi nahi karti.

**Redis → MISS ❌**
**DB → HIT 💥**
**Data → NOT FOUND ❌**

Ab same invalid request 10,000 baar aaye...
toh Redis har baar MISS karega aur database ko 10,000 queries handle karni pad sakti hain. 🔥

This is **CACHE PENETRATION**.

The fix? 👇
✅ Cache `NOT_FOUND` with a short TTL
✅ Use **Bloom Filter** at scale
✅ Protect your DB from invalid traffic

**Cache sirf data serve karne ke liye nahi hota — it can also protect your database. 🛡️**

---

<a id="q-897" name="q-897"></a>
### Question 897: Redis Caching Pitfalls: Invalidation, Stampedes, and Multi-Layer Coherence

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2632537537162340/)* · [⬆ Top](#top)

**The Problem / Risk:**
Adding Redis makes reads faster, but it introduces multiple sources of truth and failure modes when cached data diverges from the database or expires under heavy traffic.

**Core Challenges & Mitigations:**
1. **Cache Invalidation:** If a user updates their profile, the database updates immediately while a TTL-based cache can serve stale data for 30 minutes. Time-based expiration is a guess; build **event-driven invalidation** instead.
2. **Cache Stampede:** When a cached entry expires and 1,000 requests arrive simultaneously, all of them slam the database at once—the cache you built to protect the database ends up attacking it. Mitigate stampedes with **locking**, **request coalescing**, and **stale-while-revalidate**.
3. **Multi-Layer Coherence:** Apps often cache across three layers with three lifetimes: CDN at the edge, Redis in the middle, and application memory on the server. When a price changes or inventory hits zero, different layers can disagree on the true state.

**Key Takeaway:** Caching is easy to add and hard to get right—treat invalidation, stampede protection, and multi-layer coherence as core architecture concerns.

---

<a id="q-898" name="q-898"></a>
### Question 898: Redis primarily data ko memory mein store karta hai. — toh data ka kya hoga?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1152384107576425/)* · [⬆ Top](#top)

Redis restart ho gaya... toh data ka kya hoga? 😱

Redis primarily data ko memory mein store karta hai.
But memory volatile hai — so persistence becomes important.

Redis mein do popular persistence mechanisms hain:

🔹 RDB → Snapshot
Redis periodically current dataset ka snapshot disk par save karta hai.

🔹 AOF → Write Operations
Redis ke write operations ko log kiya jaata hai, jisse restart ke baad data reconstruct kiya ja sakta hai.

Simple way mein:

RDB = Snapshot 📸
AOF = Write Operations 📝

---

<a id="q-899" name="q-899"></a>
### Question 899: Redis mein data store karna easy hai, but usko expire kab karna chahiye?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2166269824263616/)* · [⬆ Top](#top)

Imagine karo, ek OTP 5 minutes baad invalid ho jaata hai. Toh usko manually delete kyun karna?

Redis TTL (Time To Live) se tum keys ki expiry set kar sakte ho. ⏳

---

<a id="q-900" name="q-900"></a>
### Question 900: so why are users still seeing OLD results?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1022747010264871/)* · [⬆ Top](#top)

🔥 INTERVIEWER
Your database has latest data...
so why are users still seeing OLD results?

Cache Invalidation🔥

🧠 BEGINNER EXPLANATION

Imagine a restaurant menu

Kitchen updated the dish price.

But waiter is still using yesterday’s printed menu.

Customer sees old price.

Database = kitchen
Cache = waiter’s fast copy

That’s exactly the problem.

⚙️ TECHNICAL BREAKDOWN

Cache exists to make systems fast ⚡

Instead of hitting database every time:

• Data is temporarily stored in memory
• Future requests use cached version

👉 Faster response
👉 Lower DB load

But here’s the issue:

When database updates...
cache may STILL contain old data

This is called:

👉 Stale Cache Problem

Example:

1. User profile cached
2. User changes username
3. Database updated ✅
4. Cache NOT updated ❌
5. Users still see old username 💀

🚀 HOW REAL SYSTEMS FIX THIS

1. 🔄 Cache Invalidation

Delete old cache after DB update

Next request fetches fresh data

2. ⏳ TTL (Time To Live)

Cache automatically expires after few seconds/minutes

3. ✍️ Write-through Cache

Update DB + cache together

4. 📩 Event-based Updates

DB update triggers cache refresh event

Used in large distributed systems

🚀 REAL PRODUCTION INSIGHT

This problem exists everywhere:

• Instagram feeds
• Product prices
• Payment status
• User profiles

Fast systems are easy.

Fast + correct systems?
That’s the hard part

🎯 INTERVIEW FLEX

“Caching improves read performance but introduces consistency challenges.”

“Cache invalidation is critical to prevent stale reads.”

🔥 FINAL TRUTH

Caching doesn’t just create speed.

It creates synchronization problems too.

⚔️ Can you answer this?🏆

Why do companies sometimes intentionally allow slightl

---

<a id="q-901" name="q-901"></a>
### Question 901: A single server crashed... — So what went wrong?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1354687829894900/)* · [⬆ Top](#top)

A single server crashed...

And suddenly thousands of users were logged out.

Database was healthy.
Application was healthy.

So what went wrong?

In this short video, I explain how Sticky Sessions work, why storing sessions in server memory is risky, and how Redis helps build highly available systems.

If you're preparing for Backend Engineer, System Design, or Software Architecture interviews, this is a concept you must know.

👇 Interview Question:
How would you design a highly available session management system?

---

<a id="q-902" name="q-902"></a>
### Question 902: Why Binary Files Belong in Object Storage and a CDN, Not Your Database

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1737109010648117/)* · [⬆ Top](#top)

**The Problem / Risk:**
Storing user-uploaded images, PDFs, or videos in database columns forces the database to act as both a structured data store and a file server—rapidly inflating costs (e.g., turning a $200/month database into an $800/month database).

**Recommended Architecture:**
1. **Move Files to Object Storage:** Store images, PDFs, and videos in dedicated object storage (e.g., S3 or Cloudflare) designed for binary files, leaving databases to store structured rows.
2. **Serve Files via a CDN:** Serve assets like profile pictures from the CDN edge node closest to the user rather than your origin server, reducing bandwidth costs and cutting delivery latency from seconds to milliseconds.
3. **Store File URLs, Not Blobs:** Replace heavy BLOB columns (e.g., holding 10 MB files) in your database schema with a string column containing the URL pointing to the file.

**Key Takeaway:** Separate file storage from structured data—keep binaries in object storage behind a CDN and store only file URLs in your database.

---

<a id="q-903" name="q-903"></a>
### Question 903: Would you use Redis as your PRIMARY database?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1532752971919193/)* · [⬆ Top](#top)

Redis is fast because it keeps data in memory ⚡

👉 No slow disk lookups

👉 Optimized for ultra-low latency

👉 Perfect for caching & real-time systems

💡 Speed in distributed systems is often about reducing I/O

🔥

👉 “Would you use Redis as your PRIMARY database? 👇”

---

<a id="q-904" name="q-904"></a>
### Question 904: Modification Done 😉 — Why does everyone use it?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1803032264176536/)* · [⬆ Top](#top)

Modification Done 😉

[Audio Transcript]
Interview question, what is Cloudflare and why does almost every company use it? Cloudflare is a giant network that sits between your users and your server. Every request goes through it first. It has data centers in over 300 cities. So a user in Mumbai talks to a server in Mumbai, not in America. Job 1, CDN, it catches your images, scripts and pages close to the user. So they load in milliseconds. Your own server gets far fewer requests and you bandwidth build drops. Job 2, DDoS protection. When a botnet sends millions of fake requests, Cloudflare absorbs them. And your real server address stays hidden so attackers cannot hit it directly. Job 3, security. Free SSL, a web application firewall and bot protection that blocks attacks like SQL injection. Job 4, DNS. It is one of the fastest DNS providers so your domain resolves quickly. Why does everyone use it? There is a free plan and the setup is just changing your name servers. That is why about one in five websites now runs behind Cloudflare. The trade off, it becomes a single point of failure. In November 2025, one Cloudflare outage took down XNChat GBT. So the answer is Cloudflare is a reverse proxy at the edge. That makes your site faster, safer and cheaper to run. Save this for your next interview.

---

<a id="q-905" name="q-905"></a>
### Question 905: Now if that information found in the red is, it will immediately send that information to the user without ...

> *Source: [Hey Danish](https://www.facebook.com/reel/2081206719425922/)* · [⬆ Top](#top)

**Full Question:** Now if that information found in the red is, it will immediately send that information to the user without doing any kind of queries to the database, right?

WTF is redis??

[Audio Transcript]
What they focus red is let's understand in next 60 seconds. So let's take our example. Suppose you build any kind of application user are coming to your application. Suppose a user comes and asks, please give me my profile information. So what will happen? The request goes to the server and server retrieve the relevant information from the database and send it to the user. Now again, the same user comes and you're asking for the same data here. Access previously. So again, the server has to make database queries and retrieve the relevant information and give to the user. Now, let's assume thousands of user are making same requests. So again and again, what you're doing, you're making a database call. And that's where the database become a bottleneck. And the response is start getting slow. For solving this problem, we introduce red is. So red is an in-memory database. What happens is that. Suppose the user wants to provide the profile information. So this request through API gateway goes to the red is. Now if that information found in the red is, it will immediately send that information to the user without doing any kind of queries to the database, right? If it is not find in the red is, this is what we call cache miss. And that request goes to the database and retrieve the relevant information store in the red is and send back to the user. Now if the user comes and again making the request for the same data, the red is already have that data stored. So they will retrieve. They will send that data directly to the user without making any database call. So this is what red is. This is exactly what problem red is solving. So follow for more.

---

<a id="q-906" name="q-906"></a>
### Question 906: Many candidates say: — What exactly are you caching?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/973518895512177/)* · [⬆ Top](#top)

Many candidates say:

"Let's use a CDN."

Sounds smart.

But interviewers often ask:

What exactly are you caching?

A CDN works great for images, videos, CSS, and JavaScript.

It does NOT...

---

<a id="q-907" name="q-907"></a>
### Question 907: INTERVIEWER: — Where would you add caching?

> *Source: [DarpanSharma](https://www.facebook.com/reel/865119723166382/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“Your homepage loads in 5 seconds.
Where would you add caching?”

🧠 BEGINNER EXPLANATION
Imagine a restaurant where food takes 20 minutes.
Where do you optimize?
• Kitchen?
• Waiter?
• Pre-cooked food?
• Or store popular dishes ready?
Caching is similar.
You must identify:
Where is the delay coming from?

⚙️ TECHNICAL BREAKDOWN
Before adding cache, ask:
• Is it static content?
• Is DB query slow?
• Is external API slow?
• Is computation heavy?
Possible caching layers:
🔹 CDN Cache
For images, CSS, JS, static HTML
🔹 Reverse Proxy Cache (Nginx, Varnish)
Cache full page responses
🔹 Application Cache (Redis/Memcached)
Cache DB query results
🔹 Database Cache / Index Optimization
Fix slow queries
🔹 Client-side Cache
Browser caching
The real answer isn’t “add Redis.”
The real answer is:
Find the bottleneck first.

🚀 SYSTEM LEVEL INSIGHT
Caching blindly can:
• Create stale data issues
• Increase memory pressure
• Cause cache stampede
Smart engineers:
Measure → Identify bottleneck → Cache closest to user.
Best performance gain often comes from:
CDN + reverse proxy
before touching database.
Caching is a strategy.
Not a default solution.

🎯 INTERVIEW FLEX
Effective caching strategy requires identifying latency bottlenecks and applying cache at the appropriate layer (CDN, reverse proxy, application, or database) while balancing consistency, invalidation complexity, and performance trade-offs.

🔥 FINAL TRUTH
Don’t ask “where can I cache?”
Ask “where is time being wasted?”
Optimization without diagnosis is guesswork.

Share with someone who says “just add Redis.”

---

<a id="q-908" name="q-908"></a>
### Question 908: Why is Redis so fast even though it's single-threaded?

> *Source: [Cake Port](https://www.facebook.com/reel/2308073993369776/)* · [⬆ Top](#top)

```
Day 148 / 365 – Backend Interview Series🚀
Q: Why is Redis so fast even though it's single-threaded?
.
What Actually Happens?
Redis executes commands on one thread, and that is a strength, not a limit.
.
Its speed comes from avoiding the things that slow most systems down: disk reads, lock contention, and context switching.
.
---
Why It's Fast:
1️⃣ Data Lives in Memory
↳ RAM access takes nanoseconds. Disk takes milliseconds.
.
2️⃣ No Locks, No Context Switching
↳ One thread means no lock contention, no race conditions, and no thread-switching overhead.
.
3️⃣ I/O Multiplexing (epoll)
↳ One thread watches thousands of connections and handles only the ready ones, so it never waits on a slow client.
.
4️⃣ Efficient Data Structures
↳ Hash tables, skip lists, and compact encodings are built for fast access.
.
5️⃣ Simple Protocol + Pipelining
↳ Lightweight parsing, and many commands can be sent in one round trip.
.
---
The Catch:
One slow command blocks everyone behind it.
❌ KEYS *, huge SMEMBERS, big Lua scripts
✅ SCAN, smaller batches, and break up large keys
.
---
How Does It Scale?
Use replicas for reads and Redis Cluster to shard data across nodes. Newer versions can use extra threads for network I/O, but command execution stays single-threaded.
.
---
Production Rule:
Single-threaded isn't slow. Blocking is slow.
.
---
Interview One-Liner:
"Redis is fast because it's in-memory, avoids locking and context switching with a single-threaded event loop and I/O multiplexing, and uses efficient data structures. The risk is slow commands blocking the loop."
.
🔁 Follow backendMorphism for Day 149 / 365
.
Tomorrow: Why is Kafka so fast even though it writes everything to disk? 👀
```

---

---

<a id="q-909" name="q-909"></a>
### Question 909: Why does everybody say cache and validation is the hardest problem in computer science?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1552500562971460/)* · [⬆ Top](#top)

- Well, at first, caching feels really easy. You just take frequently access data from your database, put it somewhere faster and boom, your users get faster access to data. Okay, that seems really simple.
- It is simple until the data changes, which is inevitable. Then you have to consider how you're going to update your cache.
- You could do something simple, like just caching every item for five minutes or if you want to speed up rights, you could write to the cache first and the database later.
- You could even write to the cache and the database at the same time or just write directly to the database and skip the cache. All of these decisions have implications for your entire system.
- All right, that's just four options and I already learned those in school. Maybe, but that's only the easiest case, caching between your server and your database. In reality, you could cache in a ton of different places.
- You could cache in the browser. You could cache in the CDN. You could cache in your server memory itself. Somebody else could be caching without you even knowing about it.
- Okay, but what would be caching without my knowing of it? Browser's a good example. Your entire service lives here, but the browser will cache things like static assets, images, your favicon, anything like that.
- So even if you change it here, it might not be reflected for your users here. And sure, we can do things like add cache control headers to control for this, but it's a lot of extra work.
- I guess, but why not just always check the database every time we check the cache to make sure information is fresh? I would literally defeat the entire purpose of this.

---

<a id="q-910" name="q-910"></a>
### Question 910: Are you worried about exposing your API keys or handling errors?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1695867308219888/)* · [⬆ Top](#top)

- For today's software engineering interview, we'd like you to design something like the weather app.
- All right, I'm just going to build a beautiful front end and then we're going to directly connect with the National Weather Service API straight through the front end.
- So you're going to integrate directly with a third-party API from the front end. Okay, you bring up a good point.
- We'll bring up a simple lightweight back end API hosted on Node and Express and scalable on ECS Fargate that we can use to proxy requests to our third-party API.
- This way we can do things like gracefully catch failures and hide our API keys. Think about how many users use the weather app every day.
- Do you really want to make a request to a third-party API for every single time someone looks at the weather?
- Okay, in order to reduce the number of requests we're making to our third-party API, we can introduce a cache here using Redis.
- When somebody makes a request to get weather data, we first check our cache, and if it's not there, we can load it in from the weather service.
- Weather doesn't change that often, so we should be fine if we just set a 10 to 15 minute TTO on this data in Redis. How do you get so good at system design? I just practice every single day on the daily dev.
- You get a new system design question every single day plus lessons which walk you through the basics and progress tracking to see as you get better over time. Comment, dev, for the link.

---

<a id="q-911" name="q-911"></a>
### Question 911: For today's software engineering interview, explain how you'd prevent cache stampeds — How does it work and...

> *Source: [Arjaythedev](https://www.facebook.com/reel/1661912718472490/)* · [⬆ Top](#top)

**Full Question:** For today's software engineering interview, explain how you'd prevent cache stampeds — How does it work and what are the key takeaways?

- I would use cache locking. Make sure that one request goes through to rebuild the cache and make all the other users wait until this is complete, then they can hit the cache with the refresh data.
- Not bad, but if that rebuild request takes too long or fails and needs to be retried, then all of those other users might risk a time out on their request.
- I would have the background worker constantly computing the hotkeys and making sure that they never expire, so we never deal with this problem in the first place.
- Okay, I think this will mostly work for known access patterns, but if we hit a sudden burst of traffic and it's not ready for it, I think it'll break. I would use request coalition.
- Requests that are exactly the same are de-duplicated and only one request is actually sent through to the backend. Then we take the result of this request and return it to all of the users.

---

<a id="q-912" name="q-912"></a>
### Question 912: Okay, do we have any kind of caching in place currently?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1440380114060083/)* · [⬆ Top](#top)

- Slow Write Requests?
- Write-through vs write behind caching is a classic trade off. Yes there’s a middle ground, feel free to point it out if you know it!
- Right requests are taking way too long right now. Yeah, we have caching in place, but doesn't this only matter for reads? Normally, yes, but I'm going to show you a neat trick.
- Explain to me how our caching currently works. It's pretty simple.
- When the server gets a request, it writes to both the cache and the database, then it waits for both to respond to make sure that everything is in sync before responding to the user.
- Nice, that's called a right through cache. What we can do is instead use a right behind cache. We only write to the cache once it responds we respond to the user. This is much faster than a full database right.
- Then we transfer the information from the cache to the database at a later time. So we're not blocking the user input on that operation.
- Okay, that makes sense, but what if that job fails or the cache goes down before we're able to write to the database? This design is all about trade-offs.
- Here, we've traded off the possibility of data loss for lower latency.

---

<a id="q-913" name="q-913"></a>
### Question 913: Can you talk about some of the trade-offs of using Redis?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2050746712131787/)* · [⬆ Top](#top)

- For today's software engineering interview, we'd like you to explain Redis and how it differs from other databases.
- Like a lot of other databases, Redis is a key value database, but what really sets it apart is that it stores its information in memory instead of on the disk.
- Traditional databases like Postgres or MySQL take much longer because they have to write all that memory to a hard disk when they want to store data.
- Redis can provide microsecond level latency because RAM is so much faster. That makes sense.
- The biggest downside is that RAM is much more expensive and limited than disk storage so we cannot store nearly as much information as we would in another type of database.
- Secondly, if the server crashes or gets restarted for any reason, we're going to lose the exact point in time data we have in Redis.
- There are methods to back it up, but they're probably gonna drop a couple of recent rights. All that to say, we're trading away storage amount and durability for extremely low latency. Got it, thanks.
- Can you walk me through a real world the application where you might use Redis? Let's imagine we want to build a game that maintains a real-time leaderboard.
- On the front end, we're just using React, which is connected directly to our backend server with the web socket. Now for all our real-time data, like the leaderboard, we can store that in Redis.
- This information is constantly going to be changing as the game goes on, but we want to quickly reflect those updates to the users. Now, I've also combined Redis here with Postgres.
- This is a relatively common strategy where we use something like Postgres for more persistent data, and we use Redis for real-time data that's more ephemeral.

---

<a id="q-914" name="q-914"></a>
### Question 914: Does caching happen on the client side or the server side?

> *Source: [Arjaythedev](https://www.facebook.com/reel/805736325579071/)* · [⬆ Top](#top)

- Where to cache?
- Both. For web apps, it's common to cache data in the client, a CDN, and in your application. So how does browser caching work?
- Your browser actually does a lot of caching for you, things like static image assets or CS and JavaScript that doesn't change very often, come from the application once and your browser caches them.
- That's why when you visit a website a second time, it usually loads a lot faster. Okay, how about a CDN? For data that changes more frequently or is shared across tons of users, we can cache things using a CDN.
- This is what services like YouTube and Netflix used to get videos out to everybody super fast. And we can cache within the application. Yep, within the application, we can cache between the server and the database.
- Here, we can cache frequently access data or the results to entire queries that get run often.

---

<a id="q-915" name="q-915"></a>
### Question 915: They wanna make sure that your design aligns with customer requirements and their future vision for the pro...

> *Source: [Arjaythedev](https://www.facebook.com/reel/3470154059792622/)* · [⬆ Top](#top)

**Full Question:** They wanna make sure that your design aligns with customer requirements and their future vision for the product, they're gonna ask you questions like, how does this design impact existing users and what metrics do we have to measure user success or adoption?

- The 4 horseman of a design review
- For large scale design reviews where you want to bring a new service to the company, delivering robust software is important, but you also have to consider what other people in the room are thinking.
- Sometimes you can split this into multiple docs / meetings, but I like to include a little something for everyone, then focus the doc on what matters most for that review.
- There are four different people that you need to impress to survive a design review and big tech. Number one, the product manager. Number two, the manager.
- They only care about resourcing and how this project is going to affect whatever team they're managing.
- They're gonna ask you questions like, how many engineers do we need to build this and is this gonna increase the operational load for my team? Number three, the TPM.
- They wanna make sure that you have all your milestones and deadlines in place. They also wanna coordinate any cross team dependencies that you might have.
- They'll probably ask you, what are our three most important goals for this project and how do we measure success toward those goals? And finally, the engineer.
- The suit doesn't care about roadmaps or staffing and he's there to make sure your design is actually good.
- He's gonna ask you questions like, how come you're already using a cache before we have many users and why are you using DynamoDB instead of Postgres?

---

<a id="q-916" name="q-916"></a>
### Question 916: Does this design work for their use case?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1640168886904834/)* · [⬆ Top](#top)

- System Design: Spotify
- This is pretty close to the real evolution how how Spotify handled music streaming. The P2P network was very effective, especially in a time where most music was illegally pirated over P2P networks otherwise.
- Explain how you design a music streaming platform like Spotify. Okay, to distribute songs to our users, I suggest a hybrid architecture where we leverage both a pure-to-peer network, a client server model, and caching.
- Here's how it's gonna work. When a user wants to listen to a song, they'll first check the pure-to-peer network to see if somebody else has that song.
- If nobody has it or knows where to find it, we'll pull it from the main servers.
- Every time a client listens to a song from the main server, we'll try to cache it on their device if they still have space, then other people can just get it from the pure-to-peer network.
- This will be cheap because we'll have a lot less traffic going to our main server and it'll be low latency because we have users all over the globe. A lot of our customers are on mobile phones. That's a good point.
- Users probably won't want their phones in a pure-to-peer network because uploading songs uses a lot of data and it quickly drains a lot of battery.
- Instead, why don't we move to a more traditional client server model, but introduce edge caching or CDNs to distribute content? When a user wants to get a song, we'll check the nearest edge cache.
- And if it has a song, great, we'll pull it from the one closest to the user. If not, the edge cache can pull the song from the server, so all other users can quickly grab it from that cache.

---

<a id="q-917" name="q-917"></a>
### Question 917: Can you walk me through how a checkout session might work with this design?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1743194016566163/)* · [⬆ Top](#top)

- POV: stateful API design.
- Both of these are actually OK, just depends what you prefer, and scaling requirements. I much prefer stateless.
- All right guys, here's the back end of the checkout section for the food ordering app. It's a pretty simple design. Yeah, here's how it works.
- When the front end makes a request, we just start a session and put that session ID into Redis. Then when they do things like add to the cart or want to check out, we just access that same session in Redis.
- It's a super fast lookup because it's cached locally. I think this will work, but this is a very stateful design.
- We're depending on the state of the server and the elastic cache on our end in order to make requests behave the same way. How about something a little more stateless?
- As you can see, we've swapped out EC2 for Lambda for totally stateless compute. And there is no more Redis. Instead, we're storing all of our information in DynamoDB including the carts.
- I'm a little confused as to how this is different. Can you break down the flow? So like any stateless design, there is no session ID stored here, but we are using JSON web tokens to keep track of access.
- So the client saves that token. Every call from our front end or our client needs to pass that JSON web token with requests. So API Gateway knows the user info.
- We're gonna be using that user info to actually get the cart information in DynamoDB. Okay, so now our database is handling state instead of Redis.
- Exactly, and any Lambda instance can access that database which makes debugging and horizontal scaling way easier.

---

<a id="q-918" name="q-918"></a>
### Question 918: System Design: How does Dynamic / Surge Pricing work in ride-sharing systems?

> *Source: [BlackCask](https://www.facebook.com/reel/2613057869194369/)* · [⬆ Top](#top)

- Example: If 100 passengers request rides but only 20 drivers are available in a particular area, the system detects high demand and applies a surge multiplier.
- When more drivers become available or demand drops, the multiplier gradually decreases.
- 1. Monitor demand and supply: Track real-time ride requests and available drivers in each area.
- 2. Divide into geographical zones: Use Geohash to calculate demand and driver availability zone-wise.
- 3. Calculate surge multiplier
- : Increase fares when ride demand exceeds available drivers.
- 4. Use Redis caching: Store current surge rates for fast pricing calculations.
- 5. Update periodically: Recalculate surge pricing every 30–60 seconds based on changing demand.
- 6. Control price fluctuations: Set minimum and maximum surge limits to avoid sudden price changes.
- 7. Show upfront pricing: Display the final estimated fare and surge multiplier before ride confirmation.
- 8. Scale independently: Process surge calculations separately for each geographical zone.

---

<a id="q-919" name="q-919"></a>
### Question 919: System Design: How do you design a real-time Trending Hashtags service?

> *Source: [BlackCask](https://www.facebook.com/reel/1007425545187765/)* · [⬆ Top](#top)

- KEY INTERVIEW POINT
- A hashtag with 1 million posts accumulated over a year isn’t necessarily trending.
- A hashtag growing from 100 to 10,000 posts in just 5 minutes might be trending.
- Focus on real-time growth, unique users, relevance and spam detection.
- Requirements
- Users can create posts with hashtags.
- Identify trending hashtags in real time.
- Show trends by country, region and category.
- Update trending lists frequently.
- Filter spam and fake engagement.
- Data Ingestion
- Capture every new post as an event.
- Publish events to Apache Kafka.
- Process millions of events asynchronously.
- Avoid blocking the post creation process.
- Real-Time Processing
- Use Apache Flink or Spark Streaming.
- Extract hashtags from incoming events.
- Count hashtag occurrences.
- Calculate trends over rolling time windows (e.g. 5 and 15 minutes).
- Trend Calculation
- Don’t rank hashtags only by total post count.
- Growth rate of hashtag usage.
- Number of unique users.
- Recent engagement.
- Time-based popularity.
- Spam and bot activity.
- Database & Caching
- Store historical trend data in a scalable database.
- Use Redis to cache trending hashtags.
- Maintain separate trending lists by region and category.
- Refresh cached results periodically.
- Partition Kafka events by hashtag or region.
- Process events using multiple workers.
- Use distributed aggregation.
- Maintain top-K trending hashtags instead of sorting every hashtag repeatedly.
- Spam Prevention
- Detect suspicious posting patterns.
- Identify bot-driven activity.
- Limit repeated or artificial engagement.
- Apply moderation rules.
- Reliability & Monitoring
- Track processing delays.
- Monitor event loss and duplicate events.
- Handle consumer failures and retries.
- Recover from processing failures using stored event data.

---

<a id="q-920" name="q-920"></a>
### Question 920: invalid IDs → cache bypass → SQL load — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1288202140149609/)* · [⬆ Top](#top)

- invalid IDs → cache bypass → SQL load
- ⚠️ Why it happens
- Your Redis cache is designed to serve frequently requested IDs quickly.
- If a hacker deliberately requests non‐existent IDs, Redis won’t have them cached, so the query falls back to your SQL database.
- This forces expensive DB lookups
- How to stop it:
- 1. Negative caching (cache misses):
- Store “ID not found” results in Redis for a short TTL (e.g., 1–5 minutes).
- This way, repeated requests for the same invalid ID don’t hammer SQL.
- 2. Input validation / whitelisting
- Validate IDs before querying.
- 3. Rate limiting & throttling
- Detect repeated invalid requests from the same client/IP.
- Apply throttling or block them to prevent brute force enumeration.
- 4. Monitoring & anomaly detection
- Track cache hit/miss ratios. A sudden spike in misses is a red flag.
- Alert when invalid ID requests exceed a threshold.
- 5. Generic error responses
- Don’t reveal whether an ID exists or not in detail. Just return a generic “Invalid request” to avoid helping enumeration.
- 6. Pre‐population / Bloom filters
- Use a Bloom filter or similar lightweight structure in memory to quickly check if an ID exists before hitting SQL.
- This prevents unnecessary DB queries for obviously invalid IDs.

---

<a id="q-921" name="q-921"></a>
### Question 921: Two users update the same record how do you resolve conflicts?

> *Source: [BlackCask](https://www.facebook.com/reel/1335543711807106/)* · [⬆ Top](#top)

- No interview ends without touching at least some of these topics.
- 1. Concurrency Control
- Optimistic vs pessimistic locking.
- How do isolation levels affect throughput?
- 2. Idempotency
- How do you guarantee retries don’t trigger duplicate actions?
- Role of unique request identifiers.
- Why idempotency is critical in financial transactions.
- 3. Load Balancing
- Round robin vs least connections vs weighted distribution.
- How do you detect and remove unhealthy servers?
- Handling sudden traffic surges gracefully.
- 4. Rate Limiting
- How do you stop one client from flooding your API?
- Sliding window vs leaky bucket approaches.
- Enforcing limits across distributed systems.
- 5. Caching Strategy
- What data should be cached, and what should never be cached?
- Eviction policies: LRU, LFU, FIFO.
- Keeping cache consistent with the source of truth.
- 6. Database Scaling
- When vertical scaling hits its limits.
- Sharding strategies and their trade-offs.
- Read replicas for scaling reads.
- 7. High Availability
- Designing for zero downtime.
- Failover strategies when the primary DB crashes.
- Eliminating single points of failure.
- 8. Distributed Failures
- Circuit breakers and retry backoff.
- Preventing cascading failures in microservices.
- Monitoring and graceful recovery.

---

<a id="q-922" name="q-922"></a>
### Question 922: What is Least Recently Used LRU , and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1501620021612387/)* · [⬆ Top](#top)

- Least Recently Used (LRU)
- Data that hasn’t been accessed for the longest time is removed first.
- Scenario: In a web browser, if the cache is full, the pages you haven’t visited in weeks are cleared before the ones you just opened.
- First In First Out (FIFO)• The oldest cached item (first stored) is removed first, regardless of usage frequency.
- Scenario: In a queue-based caching system, the earliest cached product image on an e-commerce site is discarded when new ones need space.
- Least Frequently Used (LFU)• Data accessed the least number of times is removed first.
- Scenario: In a music streaming app, songs you rarely play are evicted from cache before your most-played tracks.
- Cost-based Eviction• Items that are cheapest to recompute or reload are removed first.
- Scenario: In a database system, cached results of simple queries are discarded before complex, expensive queries.
- Priority-based Eviction• Data with lower priority (less critical to performance) is removed first.
- Scenario: In an online game, cosmetic assets (like skins) may be evicted before core gameplay assets like maps or character models.
- Netflix answer :
- Remove thumbnails first (easy to reload), then watch history (important but not urgent), and keep streaming metadata (critical for smooth playback).
- Simple priority: Thumbnails → Watch history → Keep streaming metadata.

---

<a id="q-923" name="q-923"></a>
### Question 923: What is In my project, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/936914029203398/)* · [⬆ Top](#top)

- In my project, I used Redis primarily for caching and performance optimization in high-traffic APIs.
- For example, in an insurance/product API, frequently accessed data (like product details or user session data) was causing repeated database hits and latency.
- To solve this, I implemented Redis as a cache layer between the application and the database.
- ⚙️ Implementation Approach
- Cache-Aside Pattern (Lazy Loading)
- First check Redis → if data exists (cache hit), return it
- If not (cache miss), fetch from DB → store in Redis → return response
- 🧑‍💻 Methods / Operations Used
- Using Spring Data Redis:
- opsForValue().get(key) → Fetch cached data
- opsForValue().set(key, value, timeout) → Store data with TTL
- delete(key) → Invalidate cache
- when data updates
- ⏱️ TTL (Time To Live)
- Set expiry (e.g., 5–10 mins) to avoid stale data
- Helps maintain data freshness + performance balance
- 🔄 Cache Invalidation
- On DB update → explicitly remove/update Redis key
- Ensures consistency between cache and database
- 📊 Benefits Achieved
- ✔ Reduced DB calls significantly
- ✔ Improved API response time (milliseconds level)
- ✔ Handled high concurrent traffic efficiently
- Bonus (Advanced Usage)
- Used Redis for rate limiting (API throttling)
- Implemented distributed locking (via SETNX) for critical operations
- I used Redis as a cache layer with cache-aside pattern, TTL, and proper invalidation to improve performance and handle high concurrency.

---

<a id="q-924" name="q-924"></a>
### Question 924: How do you monitor and Detect the Spike?

> *Source: [BlackCask](https://www.facebook.com/reel/1309058467946306/)* · [⬆ Top](#top)

- 1. Monitor and Detect the Spike:
- Use monitoring tools like New Relic, Prometheus, Grafana.
- Check request rate, CPU, memory, thread pool usage and slow APIs.
- 2. Identify Root Cause:
- Check logs and metrics to understand the reason.
- Possible causes:
- Genuine high user traffic
- Bot or malicious traffic
- Retry storm from another service
- Slow database queries
- 3. Apply Rate Limiting
- Use API Gateway or Nginx to limit requests.
- Example: allow 1000 requests per second per client.
- Prevents system overload.
- 4. Use Circuit Breaker
- Implement using Resilience4j.
- If downstream service fails repeatedly, stop calls temporarily and return fallback response.
- 5. Scale the Service (Horizontal Scaling)
- Add more instances of the microservice.
- Use Kubernetes Auto Scaling / Cloud Auto Scaling.
- Load balancer distributes traffic across instances.
- 6. Use Caching
- Cache frequently accessed data using Redis or Hazelcast.
- Reduces load on database and improves response time.
- 7. Optimize Database
- Check slow queries and missing indexes.
- Use indexes, connection pooling, and read replicas.
- 8. Use Asynchronous Processing:
- Move heavy operations to Kafka / RabbitMQ queues.
- Example: notifications, emails, report generation.
- 9. Prevent Retry Storms:
- Implement retry with exponential backoff to avoid repeated requests from other services.
- 10. Long Term Improvements:
- Improve caching strategy
- Optimize APIs and database queries
- Implement auto scaling and traffic throttling

---

<a id="q-925" name="q-925"></a>
### Question 925: What is Cache stores data temporarily, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1966506117592505/)* · [⬆ Top](#top)

- Cache stores data temporarily:
- Cache usually stores data in RAM (memory), which is volatile. If the cache server crashes or restarts, the data can be lost. A database stores data permanently on disk, so the data remains safe.
- Database is the source of truth:
- The database is the main system where original and accurate data is stored. Cache only keeps a copy of frequently used data to improve performance.
- Cache size is limited and expensive:
- Cache uses RAM, which is costly and limited. Databases store data on disk, which is cheaper and can handle very large amounts of data.
- Data consistency and reliability:
- Databases provide strong guarantees like ACID properties (Atomicity, Consistency, Isolation, Durability) to ensure data correctness. Cache may sometimes contain stale or outdated data.
- Cache is mainly used for performance optimization:
- Cache helps reduce database load by storing frequently accessed data so the system can respond faster.
- Cache works together with database:
- Typical system flow:
- Application → Cache → Database
- If data exists in cache → return quickly
- If not → fetch from database and store it in cache for future requests.
- Think of it like a restaurant kitchen.
- Database = main fridge/storage where all ingredients are stored safely.
- Cache = small counter fridge where frequently used ingredients are kept.
- Chef first checks the counter fridge (cache) because it is faster.
- If the ingredient is not there, they go to the main fridge (database) and bring it.
- So cache improves speed, but the database is needed for permanent storage.
- Real-world example
- Large systems like Amazon or Netflix use caching tools like:
- These store frequently accessed data like:
- product details
- homepage recommendations
- user session data
- But the actual data is still stored in the database.
- strong interview answer
- Cache improves performance by storing frequently used data in memory, but the database is still required for permanent, reliable, and consistent data storage.

---

<a id="q-926" name="q-926"></a>
### Question 926: What is Day 10/31-365, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1878254446201034/)* · [⬆ Top](#top)

- Day 10/31-365.
- Browser Cache
- Store static files in the user’s browser so they don’t download every time.
- Tech:- Cache-Control, ETa
- Deliver static files from servers close to the user.
- AWS CloudFront
- Benefit: Faster loading globally.
- API Response Cache (Frontend)
- If the UI calls the same API many times, store the response in the frontend.
- LocalStorage
- SessionStorage
- React Query / Redux cache
- Example: user profile, product list.
- Backend Cache
- Store frequently requested data so backend doesn’t query the database every time.
- Spring Boot @Cacheable
- Database Query Cache
- Cache heavy database queries.
- Example: reports, analytics data.
- Tech: Redis / DB query cache.
- Simple summary for caption
- Caching should be added at multiple layers:
- to reduce load time and improve performance.

---

<a id="q-927" name="q-927"></a>
### Question 927: What Can Block Redis?

> *Source: [BlackCask](https://www.facebook.com/reel/1265975035743474/)* · [⬆ Top](#top)

- Redis handles multiple requests using an event-driven architecture with non-blocking I/O. Even though execution is single-threaded, in-memory O(1) operations make it extremely fast and scalable.
- Single Thread for Command Execution
- Redis executes one command at a time using a single main thread. No locks, no synchronization.
- Layman Example:
- One super-fast cashier billing customers one by one.
- Since each billing takes 1–2 seconds, the queue moves very fast.
- Event Loop (Non-Blocking I/O)
- Redis uses an event loop (epoll/kqueue) to listen to thousands of client connections without creating threads per request.
- A receptionist takes tokens from 100 people and calls them one by one instead of creating 100 receptionists.
- In-Memory Operations (Very Fast)
- All data is stored in RAM. Most commands are O(1) complexity.
- Searching a contact in your phone (instant) vs searching in a huge paper diary (slow).
- No Context Switching Overhead
- Since it’s single-threaded for execution, there’s no thread switching or lock contention.
- One chef cooking continuously vs 5 chefs fighting over the same stove.
- Multi-Threaded I/O (Redis 6+)
- Network read/write can be handled by multiple threads, but execution remains single-threaded.
- Waiters take orders in parallel, but only one chef cooks them.
- What Can Block Redis?
- Heavy commands (like large scans or big Lua scripts) block the main thread.
- If the cashier starts counting entire day’s cash in between customers, everyone waits.

---

<a id="q-928" name="q-928"></a>
### Question 928: Why We Use Caching?

> *Source: [BlackCask](https://www.facebook.com/reel/1916651419210316/)* · [⬆ Top](#top)

- Caching is a design pattern / concept.
- Redis is just a technology used to implement it.
- Interviewer expects you to understand concept, not just a tool.
- Caching is storing frequently accessed data in fast storage (memory).
- It reduces database calls and improves performance.
- Cache is temporary storage.
- One-line answer:
- Caching is a technique to store frequently used data in memory to reduce response time and database load.
- Why We Use Caching?
- Reduce latency (faster response)
- Reduce database load
- Improve scalability
- Handle high traffic
- Improve user experience
- Where Cache is Stored?
- Application memory (Heap)
- Distributed cache (Redis, Memcached)
- Browser cache
- CDN (for static content)
- How Caching Works (Mechanism)
- Step-by-step flow:
- Client sends request
- Application checks cache first
- If data found → return from cache (Cache Hit)
- If not found → fetch from DB (Cache Miss)
- Store result in cache
- Return response to client
- 🔁 Diagram Flow
- Client → App → Cache → (If miss) → DB → Cache → Client
- Real Project Example ( Banks) :
- We used Redis as distributed cache to store frequently accessed user profile and configuration data. TTL was set to 10 minutes. It reduced DB load by 40% and improved response time.

---

<a id="q-929" name="q-929"></a>
### Question 929: What is Frontend Optimization, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/930937099594289/)* · [⬆ Top](#top)

- Frontend Optimization
- Minify & bundle JS/CSS files
- Use code splitting and lazy loading
- Optimize images (WebP, compression, responsive images)
- Reduce DOM size & avoid heavy re-renders
- Use browser caching & HTTP cache headers
- Backend Optimization
- Optimize business logic and remove unnecessary processing
- Use async / non-blocking APIs
- Avoid synchronous calls in request flow
- Paginate large responses instead of sending bulk data
- Database Optimization
- Add proper indexes on frequently queried columns
- Avoid SELECT *, fetch only required fields
- Use query optimization & execution plan analysis
- Use connection pooling
- Archive old or unused data
- Caching Strategy
- Use in-memory cache (Redis / Memcached)
- Cache frequent reads & static responses
- Use browser & server-side caching
- Implement cache invalidation properly
- Network Optimization
- Reduce number of API calls
- Compress responses using Gzip / Brotli
- Use HTTP/2 or HTTP/3
- Keep payload size minimal (DTO optimization)
- Scalability & Infrastructure
- Use load balancer for horizontal scaling
- Auto-scale backend services
- Use CDN for static assets
- Separate read & write workloads if needed
- Asynchronous Processing
- Move heavy tasks to background jobs
- Use message queues (Kafka / SQS / RabbitMQ)
- Avoid blocking user requests
- Monitoring & Profiling
- Use APM tools (New Relic, Datadog)
- Identify slow APIs & bottlenecks
- Monitor CPU, memory, GC, DB latency
- Continuously improve based on metrics
- Security & Performance Balance
- Avoid excessive logging in production
- Rate-limit APIs
- Validate inputs efficiently
- “Measure first, optimize next performance tuning is data-driven, not guesswork.”

---

<a id="q-930" name="q-930"></a>
### Question 930: What is Lock Seat Redis/DB , and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/877858891889884/)* · [⬆ Top](#top)

- Lock Seat (Redis/DB)
- Success → BOOKED
- Failure/Timeout → UNLOCK
- When you select a seat, BookMyShow instantly locks it for you. That seat becomes temporarily unavailable for everyone else.
- ⏳ The lock lasts 2–5 minutes (payment window). If payment is successful → seat is BOOKED ✅ If payment fails or time expires → seat is released 🔓
- Behind the scenes: • Seats are locked using Redis / in-memory cache • Final booking happens using atomic DB transactions • Only one request can win - others fail automatically • Prevents race conditions & double booking
- So even if 100 people click the same seat at the same time, 👉 only ONE booking succeeds.
- That’s how real-world systems guarantee consistency at scale. 🚀

---

<a id="q-931" name="q-931"></a>
### Question 931: It checks whether you can troubleshoot partial production issues — How does it work and what are the key ta...

> *Source: [BlackCask](https://www.facebook.com/reel/1273804634576000/)* · [⬆ Top](#top)

**Full Question:** It checks whether you can troubleshoot partial production issues — How does it work and what are the key takeaways?

- When only a portion of users is impacted, this is how you debug:
- 1. Start with recent activity Check the latest deployments, config updates, feature flags, or experiments. Most partial failures are introduced by recent changes or staged rollouts.
- 2. Identify the shared pattern Look for what affected users have in common—region, app version, device, account type, or enabled features.
- 3. Compare failing vs successful flows Review logs, request headers, payloads, and execution paths side by side. Differences here often point directly to the issue.
- 4. Inspect data paths and caching Users may be routed to different shards, replicas, or cache nodes. A single unhealthy node can impact only a slice of traffic.
- 5. Verify external systems CDNs, authentication services, or third-party APIs can fail under specific regions or conditions.
- Bottom line: Partial outages are harder than full outages. Finding patterns is faster and safer than guessing.

---

<a id="q-932" name="q-932"></a>
### Question 932: 1 Global CDN Open Connect — Traffic spikes?

> *Source: [BlackCask](https://www.facebook.com/reel/1805634416819136/)* · [⬆ Top](#top)

- Netflix has its own CDN servers inside ISP networks. Your stream comes from the nearest server, not a single central backend.
- Fast, smooth, no buffering.
- 2 Microservices Everywhere
- Login, search, recommendations, playback, billing all run as separate services.
- If one service has an issue, the rest of the platform keeps running.
- 3 Auto-Scaling on AWS
- Traffic spikes? Netflix’s servers scale automatically in seconds using EC2 auto-scaling.
- No lag, even with insane loads.
- 4 Smart Caching
- Hit shows like Stranger Things are pre-cached close to users. Your device gets the content instantly.
- 5 Chaos Engineering
- Netflix tests its system by breaking its own servers with “Chaos Monkey.”
- Everything is battle-tested before real users even log in.
- 6 Adaptive Bitrate Streaming (ABR)
- Video quality adjusts based on your network speed. Weak connection? Netflix drops the bitrate instead of buffering.
- That’s why Netflix never lags, never crashes, and streams flawlessly even when millions are watching worldwide.

---

<a id="q-933" name="q-933"></a>
### Question 933: When an API feels slow, most people jump straight into tweaking code?

> *Source: [BlackCask](https://www.facebook.com/reel/878275837915471/)* · [⬆ Top](#top)

- That’s usually the least effective place to start.
- What actually makes APIs fast is how the system is designed 👇
- Start by measuring Use logs, metrics, or tracing to understand where time is being spent
- Clean up database access Add the right indexes, avoid repeated queries, and don’t send unnecessary data
- Cache what’s used often Keeping hot data in memory (like Redis) avoids hitting the database every time
- Cut down network delays Make calls in parallel and simplify service-to-service communication
- Move non-critical work off the request path Emails, logs, and notifications shouldn’t slow down the main response
- Scale with intent Load balancers, auto-scaling, and CDNs (for static assets) handle growth cleanly
- Performance is an architectural decision, not a code-level trick.
- code java backend

---

<a id="q-934" name="q-934"></a>
### Question 934: Millions of people join the IPL match at the same second, and the app doesn't crash — How does it work and ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1470539568341522/)* · [⬆ Top](#top)

**Full Question:** Millions of people join the IPL match at the same second, and the app doesn't crash — How does it work and what are the key takeaways?

- Millions of people join the IPL match at the same second, and the app doesn't crash. Here's how 👇
- Live video means the SAME chunks for everyone. A CDN caches them at the edge, so the origin sees a tiny fraction of requests. Multiple CDNs add redundancy.
- Pre-scale, don't wait. Autoscaling is too slow for a sudden spike, so capacity is added BEFORE the match based on expected traffic.
- Cache everything possible: homepage, API responses, user data (short TTLs).
- Protect the core: rate limiting, load shedding, and switching off non-critical features (like recommendations) at peak.
- Client retries use exponential backoff + jitter, so a failure doesn't turn into a thundering herd.
- Load test at peak scale before every big match.

---

<a id="q-935" name="q-935"></a>
### Question 935: You type one letter and Google suggests searches in milliseconds — How does it work and what are the key ta...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1604742044311424/)* · [⬆ Top](#top)

**Full Question:** You type one letter and Google suggests searches in milliseconds — How does it work and what are the key takeaways?

- You type one letter and Google suggests searches in milliseconds. It never scans billions of queries. Here's how 👇
- Trie (prefix tree): each letter moves one step down the tree. Finding every query that starts with "ho" is a quick walk, not a scan.
- Top-K precomputed: every node already stores its top 5-10 suggestions, so the answer is simply read. No sorting at request time.
- Built offline: query logs are aggregated (counts + recency) by a data pipeline, and the trie is rebuilt and shipped to servers regularly.
- Served from memory, with hot prefixes cached (Redis / CDN).
- Client tricks: debounce typing, cancel old requests, cache results locally.
- Shard by prefix, then layer on personalisation and trending.

---

<a id="q-936" name="q-936"></a>
### Question 936: Verdict: expected. It's eventual consistency. A bug is only if it stays visible for long. — Bug or expected?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1641994723975053/)* · [⬆ Top](#top)

- Delete a post: gone for you, still visible to friends for a while. Bug or expected? 👇
- Your view is instant: read-your-writes. The app hides the post and updates your own cache right away.
- Soft delete first: the DB marks the post deleted (tombstone). Fast, safe, reversible.
- Async cleanup: an event goes to a queue (Kafka) and workers remove it from feed caches, search and replicas.
- Read-time check: the feed service filters deleted post IDs when it loads posts. This is the real safety net.
- Media sits on a CDN, so purge + TTL. Replicas also lag a little.
- Hard delete later, for compliance.

---

<a id="q-937" name="q-937"></a>
### Question 937: Billions of posts, feed loads in milliseconds — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1111612114903087/)* · [⬆ Top](#top)

- Billions of posts, feed loads in milliseconds. It never scans them. Here's how 👇
- Precompute, don't compute on read. Feeds are built before you open the app.
- Fan-out on write: when someone posts, the post ID is pushed into each follower's feed list in Redis. Opening the app = one fast read.
- Celebrities problem: millions of followers makes fan-out too heavy. Use fan-out on read for them and merge at request time (hybrid).
- Store only post IDs in the feed cache, then fetch post details from a cache in batch.
- Candidate retrieval + ML ranking: pick a few hundred candidates, rank them, return the top.
- Cursor-based pagination, CDN for images/videos, sharded DB underneath.

---

<a id="q-938" name="q-938"></a>
### Question 938: LinkedIn alerts you within seconds of a profile view — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1639678497565129/)* · [⬆ Top](#top)

- LinkedIn alerts you within seconds of a profile view, yet 10 clicks from the same person gives you just 1 notification. Here's how 👇
- Don't block the request. The profile view publishes an event to Kafka and returns instantly.
- Dedupe with Redis. Key = viewerId:profileId, using SET NX with a TTL (say 24 hrs). Key exists? Drop the event. New key? Move ahead.
- A notification service consumes the event, saves the view in the DB and builds the alert.
- Push in real time with WebSocket/SSE instead of polling. User offline? Fall back to a push notification.
- Bonus: rate limit per profile and batch alerts ("5 people viewed your profile") during spikes.
- Redis is the hero here: in-memory, atomic and TTL built in.

---

<a id="q-939" name="q-939"></a>
### Question 939: Nothing stored at all?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1683777613260366/)* · [⬆ Top](#top)

- Your code doesn't delete an OTP after 5 minutes. The store does it for you. 🔥
- Where: Redis (fast, in memory). Key = otp:{user}, value = a hash of the OTP, never plain text.
- Expiry: SET with EX 300 and Redis expires the key by itself. An expired key is never returned, even before it is physically removed.
- Single use: delete it after a successful check.
- Limit attempts: lock after about 5 wrong tries. A 6-digit OTP has only 1 million combinations.
- Rate-limit sending, so nobody floods your users or burns your SMS budget.
- Nothing stored at all? TOTP apps compute the code from a secret and the current time window.
- Interview answer: store a hash with a TTL, use once, limit tries.

---

<a id="q-940" name="q-940"></a>
### Question 940: Both numbers are right. They're right at different moments — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1439744534783835/)* · [⬆ Top](#top)

- At scale, a like counter is not one number in one place. It is eventually consistent:
- Replica lag: user A reads a replica a few seconds behind, user B reads a fresher one.
- Caches: each cache node holds its own copy, refreshed at different times.
- Batched writes: likes are queued and added in batches, so the display trails reality.
- Sharded counters: a viral post is split across many counters and summed, so there is no single hot row.
- If likes stop, everyone ends up seeing the same number.
- Why accept it? An always-identical count needs locks and slow reads. Not worth it for likes. Worth it for a bank balance.
- Interview answer: eventual consistency, chosen on purpose.

---

<a id="q-941" name="q-941"></a>
### Question 941: Redis crashes. The real damage comes next — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2416252109192421/)* · [⬆ Top](#top)

- Protect the database in layers:
- Avoid the outage: Redis replicas with automatic failover (Sentinel or Cluster), so one node dying isn't a full outage.
- Single-flight: one request per key goes to the DB, the others wait for it.
- Local cache: a small in-process cache (Caffeine) for hot keys.
- Protect the DB: connection pool limits, timeouts, rate limit and circuit breaker. Reject or degrade non-critical requests instead of melting the DB.
- Recover slowly: warm the cache gradually and add TTL jitter so keys don't all expire together.
- Interview answer: protect the database first, then bring the cache back slowly.

---

<a id="q-942" name="q-942"></a>
### Question 942: So why does it crash in production?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1736435740775527/)* · [⬆ Top](#top)

- Your LRU cache is O(1) and passes every test. So why does it crash in production? 🔥
- Big-O only tells you about speed on one thread. Production breaks it in 4 ways:
- Thread safety: get() moves a node to the head, so even a read mutates the list. Concurrent calls corrupt pointers.
- Lock contention: one global lock fixes safety but serializes everything. Use sharded/striped locks, or buffer reads like Caffeine.
- Memory: capacity by entry count, not bytes. Big values = OOM. Bound by weight and add TTL.
- Cache stampede: a hot key gets evicted, thousands of requests hit the DB at once. Use request coalescing (single-flight).
- Interview answer: correct first, then scalable, then resilient.

---

<a id="q-943" name="q-943"></a>
### Question 943: Real reasons: — So why is it so fast?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1607973837476613/)* · [⬆ Top](#top)

- Redis runs commands on ONE thread. So why is it so fast? 🤔
- Real reasons:
- Data lives in RAM: no disk wait
- Efficient data structures: commands are tiny
- Event loop (epoll): one thread serves thousands of connections
- No locks, no context switches. Every command is atomic
- The network, not the CPU, is usually the bottleneck
- Redis 6+ can use I/O threads for network read/write (off by default). Commands still run on one thread
- One slow command (KEYS *, huge SMEMBERS, heavy Lua) blocks EVERY client
- One core for commands → scale with sharding
- "Faster" depends on the workload
- 🎯 Say this: "Redis is fast because it's in-memory, uses an event loop and avoids locking. Only command execution is single-threaded."

---

<a id="q-944" name="q-944"></a>
### Question 944: Cache expires. 1 lakh users hit at the same second — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2686244138501973/)* · [⬆ Top](#top)

- Cache expires. 1 lakh users hit at the same second. What happens? 🤔
- 💥 This is a cache stampede. All requests miss the cache and hit the DB together. DB slows down, queries time out, retries pile on, outage.
- Request coalescing: only ONE request rebuilds the cache (lock / single-flight), the rest wait
- TTL jitter: add random seconds so hot keys don't expire together
- Serve stale while revalidating: return old data, refresh in the background
- Early refresh: renew hot keys before they expire
- 🎯 Interview tip: never say "just increase the TTL". It only delays the stampede.

---

<a id="q-945" name="q-945"></a>
### Question 945: User A sees User B's private data. Code has ZERO bugs — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1618663409696161/)* · [⬆ Top](#top)

- User A sees User B's private data. Code has ZERO bugs. Only happens under heavy traffic. How? ⚡
- The answer isn't in your business logic — it's in SHARED STATE and CACHING.
- Two classic real-world causes:
- Thread-Unsafe Shared/Static State
- If user-specific data (like "current logged-in user") is accidentally stored in a shared object — a static field, a singleton, a class-level variable instead of a per-request/thread-local one — multiple threads can overwrite each other's data.
- Under LOW traffic: requests rarely overlap in time → the bug never shows up.
- Under HEAVY traffic: many threads run concurrently → Thread A writes User A's data to the shared field, but before Thread A finishes reading it back to send the response, Thread B (User B's request) overwrites that same shared field.
- Thread A's response now contains User B's data.
- CDN / Reverse Proxy Caching Without User in the Cache Key
- If a personalized API response gets cached (by a CDN, reverse proxy, or even browser) using a cache key that does NOT include the user's identity (e.g., just the URL path), the cache can't tell User A's response apart from User B's.
- Under LOW traffic: most requests are cache MISSES → each user gets a fresh, correct response.
- Under HEAVY traffic: requests arrive close together → far more cache HITS → User A's request accidentally gets served User B's cached response.
- Why "no bug in the code" fits perfectly:
- Neither of these is a logic error in your application code — one is a concurrency/thread-safety issue, the other is an infrastructure/caching misconfiguration.
- Both are invisible in code review and only manifest as request volume (and therefore concurrency/cache-hit rate) increases.
- → Never store per-request user data in shared/static/singleton state — use thread-local storage or pass it explicitly through the request
- → Always include the user/session identity in the cache key for any personalized response, or mark personalized responses as non-cacheable
- 📸 instagram.com/codenexuswithashish

---

<a id="q-946" name="q-946"></a>
### Question 946: You log in → session saved on Server A — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4744104639158176/)* · [⬆ Top](#top)

- You log in → session saved on Server A. Next click → Round Robin sends you to Server B → you're logged out randomly ⚡
- The problem: Round Robin has zero awareness of WHERE a user's session lives
- Best approach: Centralized Session Store (e.g., Redis) — no server "owns" your session anymore
- How it works:
- Instead of storing session data in a server's local memory, store it in a SHARED, centralized store (like Redis) that every server can read from and write to.
- User logs in → session is created and saved in Redis, NOT in Server A's memory
- Load Balancer sends the next request to Server B (Round Robin, no special routing needed)
- Server B looks up the session in Redis → finds it instantly → user stays logged in
- Any server can now serve any request, because NONE of them are the single source of truth for session data
- Alternative (weaker) fix — Sticky Sessions:
- The Load Balancer uses a cookie or the client's IP to ALWAYS route the same user to the same server. This works, but:
- → Breaks if that one server goes down (session is lost entirely)
- → Can cause uneven load — one server can get "stuck" handling way more users than others
- Why centralized store wins:
- No single point of failure for sessions, true load balancing stays intact, and servers become fully interchangeable ("stateless") — a core principle of horizontally scalable systems.
- 📸 instagram.com/codenexuswithashish
- But I can see as long as the memory fog has slipped away Into one moment at a time Cause it was never my And I can see it's twisted and bad sheets

---

<a id="q-947" name="q-947"></a>
### Question 947: Add more servers" is the default answer to scaling — but it can backfire — How does it work and what are th...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2030262377852992/)* · [⬆ Top](#top)

**Full Question:** Add more servers" is the default answer to scaling — but it can backfire — How does it work and what are the key takeaways?

- The trap: Thundering Herd / Cache Stampede
- Your cache entry expires. At that EXACT moment, 10,000 requests hit your servers simultaneously.
- Since the cache is empty, ALL 10,000 requests bypass it and hit your database at once.
- Now here's the twist:
- Adding MORE servers doesn't fix this — it makes it worse.
- More servers = more parallel requests = MORE simultaneous DB hits when the herd stampedes.
- Your database (the real bottleneck) now gets crushed even faster.
- The fix isn't more servers. It's:
- → Request coalescing (only 1 request refetches, others wait)
- → Locks/mutex on cache refresh
- → Staggered TTLs (avoid mass expiry at the same instant)
- → Serve stale-while-revalidate
- Interview takeaway: scaling isn't always "add more compute." Sometimes the bottleneck is coordination, not capacity.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-948" name="q-948"></a>
### Question 948: Does More RAM Always Improve App Performance?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1567310224888533/)* · [⬆ Top](#top)

- It feels obvious — more memory should mean a faster app. But in reality, RAM is just ONE piece of the performance puzzle, and adding more of it can sometimes do nothing at all.
- 🔴 The Common Assumption
- "My app is slow → just add more RAM → problem solved."
- True in some cases — but far from universal.
- When More RAM Actually Helps
- Your app was hitting memory limits and swapping to disk (paging) — extra RAM removes that bottleneck ✅
- You're caching large datasets in memory (like Redis) — more RAM = more cache = fewer slow disk/DB reads ✅
- Running many parallel processes/threads that were memory-starved ✅
- When More RAM Does NOTHING
- CPU-Bound Bottleneck
- If your app is slow because of heavy computation (not memory), extra RAM won't speed up the CPU. You need faster/more cores, not more memory.
- I/O-Bound Bottleneck
- If the app is waiting on network calls, disk reads, or database queries, RAM sitting idle doesn't fix slow I/O — the bottleneck is elsewhere entirely.
- Poorly Written Code / Bad Algorithms
- An O(n2) algorithm is still O(n2) no matter how much RAM you throw at it. More memory can't fix bad time complexity.
- Single-Threaded Processing
- If your app can't utilize multiple cores/threads, extra RAM sits unused while the single thread remains the bottleneck.
- Database Not Optimized
- Missing indexes, bad queries, or lock contention on the DB side — no amount of app-server RAM fixes that.
- The Real Lesson
- Performance tuning starts with PROFILING — figure out WHERE the bottleneck actually is (CPU, memory, disk I/O, network, or algorithm) before throwing resources at it.
- Adding RAM without knowing the bottleneck is a guess, not a fix 🎯
- Why This Matters in Interviews
- Tests whether you understand system behavior holistically, not just "scale up = better."
- Senior engineers diagnose before they provision 🎯
- Then comment 'RAM' and we'll send you a complete performance-tuning checklist 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-949" name="q-949"></a>
### Question 949: Bonus: Is it FULLY single-threaded today?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1138098368786973/)* · [⬆ Top](#top)

- Redis is known for handling massive traffic with very high reliability. Most people assume this level of performance needs multiple threads working in parallel. The truth surprises most engineers.
- 🔴 The Common Guess
- "It must be multi-threaded — that's the only way to handle that much load."
- Reasonable assumption — but wrong for Redis's core design.
- The Truth — Redis Core is Single-Threaded
- Command execution in Redis runs on a SINGLE thread. And that's intentional, not a limitation.
- Why Single-Threaded is FASTER here
- Everything is In-Memory
- No disk I/O wait — data lives in RAM, memory access is already extremely fast.
- No Locking or Context-Switching Overhead
- Multi-threaded systems need locks/mutexes to avoid race conditions — this costs CPU cycles.
- Single thread = zero locking, zero context-switch cost, zero race conditions ✅
- Simple, Predictable Operations
- Most commands (GET, SET, HGET) are O(1) or O(log n) — a single thread executing these back-to-back easily outpaces threads fighting over locks.
- Event-Driven Architecture (I/O Multiplexing)
- Redis uses an event loop with I/O multiplexing (epoll/kqueue) — handles thousands of client connections concurrently without needing multiple threads.
- Not entirely — Redis 6+ added multi-threaded I/O for reading/writing network data.
- But command execution stays single-threaded — this preserves atomicity (no two commands can interfere mid-execution) and keeps the design simple.
- Then comment 'REDIS' and we'll send you a complete internals breakdown 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-950" name="q-950"></a>
### Question 950: 50 million people press PLAY — Recommendations down?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1938383223771435/)* · [⬆ Top](#top)

- Netflix doesn't crash 😲
- Open Connect CDN
- Netflix built its OWN CDN 🌍
- Called Open Connect
- Physical servers placed
- INSIDE ISP offices 👇
- Jio, Airtel, BSNL, ACT 🇮🇳
- Your video stored locally ✅
- You press PLAY 👇
- Video comes from YOUR
- city's ISP server ⚡
- Never travels from USA 🇺🇸
- Latency = near zero 🎯
- 95% of Netflix traffic
- served from Open Connect ✅
- Netflix origin servers
- almost never touched 🎯
- Microservices Architecture
- Netflix = 1000+ microservices 🌍
- Each service independent ✅
- Playback still works ✅
- Your watchlist still works ✅
- No single point of failure 🎯
- Adaptive Bitrate Streaming
- 100M users = 100M connections 🌍
- Each connection different speed
- Video stored in 👇
- 4K, 1080p, 720p, 480p, 360p
- Each split into 4 second chunks 🧩
- Your player checks speed
- after every chunk 📊
- Speed good → next chunk 4K ✅
- Speed drops → next chunk 480p ✅
- No buffering. No pause 🎯
- Auto Scaling
- Traffic spikes Friday 8PM? 📈
- AWS auto spins new servers
- Kubernetes detects load
- Adds 1000 new pods ✅
- Traffic drops → pods removed 💰
- Chaos Engineering 🐒
- Netflix runs Chaos Monkey
- tool in production 😈
- Randomly kills servers
- every single day ✅
- Forces engineers to build
- systems that survive failures ✅
- If it can handle random crashes
- it can handle anything 💪
- Pre-warming Content
- New season drops Friday? 📅
- Netflix pushes that content
- to ALL Open Connect servers
- days before release ✅
- Friday 8PM → content already
- at your ISP server ✅
- Zero cache miss on launch 🎯
- Open Connect CDN · ABR ·
- HLS · DASH · Microservices ·
- Auto Scaling · Kubernetes ·
- Pre-warming · ISP Caching ·
- AWS · Circuit Breaker · Redis
- Netflix never crashes 🎬
- Because it's built to
- survive crashes 💪
- That's Chaos Engineering 🐒
- indiandeveloper codinginterview
- softwareengineering backendengineering
- distributedsystems lowlevelsystem

---

<a id="q-951" name="q-951"></a>
### Question 951: Ever wondered how BookMyShow stops multiple people from booking the same seat?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1579390140363456/)* · [⬆ Top](#top)

- It's not magic. It's system design. Here's the real logic behind it 👇
- 🔹 1️⃣ You select a seat — what happens?
- The moment you tap a seat, your request hits the Seat Availability Service. It doesn't check the database directly — too slow. It checks Redis cache for real-time availability. Millions of users. Instant response ⚡
- ⚠️ 2️⃣ Seat locking — the most critical step
- The second you select a seat, it gets temporarily locked for 5–10 minutes.
- AVAILABLE → LOCKED 🔒
- Other users cannot see or select it ❌
- This prevents double booking before you even reach payment.
- 🔹 3️⃣ How is the lock enforced?
- A distributed lock — Redis, Zookeeper, or DB row lock. Only ONE user can hold the lock at a time. Even if 10,000 people click the same seat in the same millisecond — only one gets it. Race condition solved 🔥
- 🔹 4️⃣ Payment — two outcomes
- Payment success → Seat CONFIRMED, Booking ID generated, Notification sent 🎉
- Payment failed / timeout → Lock expires, Seat back to AVAILABLE ✅
- 🔹 5️⃣ Why Redis cache is non-negotiable
- Millions of reads per minute during a big release. DB alone would crash. Redis handles all reads at lightning speed. DB is only touched for the final booking confirmation 💡
- 🔹 6️⃣ The full picture
- API Gateway → Seat Service → Booking Service → Payment Service → Database → Notification 🔔
- BookMyShow doesn't just sell tickets.
- It masters concurrency, locking, and scalability at scale 🚀
- This is the answer that separates senior devs from the rest 🎯
- 📸 instagram.com/codenexuswithashish
- 📩 Collab → codenexuswithashish@gmail.com

---

<a id="q-952" name="q-952"></a>
### Question 952: What is Billions of posts 📱, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1355283366234269/)* · [⬆ Top](#top)

- Feed loads in milliseconds ⚡
- 🔴 Naive Approach Fails
- Scan all posts when you open ❌
- Score and rank in real time ❌
- 2 billion users × billions posts
- Real Solution
- Pre-Computed Feed
- Heavy work done BEFORE
- you open the app 👇
- Step 1️⃣ Candidate Selection
- Not all billions of posts ❌
- Only 500–1000 candidates 👇
- Accounts you follow ✅
- Accounts you interact with ✅
- Trending in your network ✅
- Step 2️⃣ ML Ranking
- Each candidate scored by 👇
- Your past likes + saves ✅
- Relationship with poster ✅
- Post recency + popularity ✅
- Step 3️⃣ Store in Redis
- Ranked list stored in Redis ⚡
- Key: user:123:feed
- Done BEFORE you open app ✅
- Step 4️⃣ You Open App
- Redis serves pre-ranked list ⚡
- Milliseconds. No ML needed.
- No DB scan. Ever. 🎯
- Fan-out on Write
- Someone posts 📸
- Kafka pushes their post
- to all followers feeds
- in Redis instantly ⚡
- Pre-computed Feed · Redis ·
- Candidate Selection · ML Ranking ·
- Fan-out on Write · Kafka ·
- CDN · Sharding · Signals
- Feed pre-built while
- you were away 🧠
- Never scanned live ✅
- 📸 instagram.com/codenexuswithashish
- distributedsystems interviewprep
- faang sde2 backendengineering
- techreels indiandeveloper
- codinginterview softwareengineering

---

<a id="q-953" name="q-953"></a>
### Question 953: Zomato partner moving on map — where is partner?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1007659715353939/)* · [⬆ Top](#top)

- in real time 📍
- You never refreshed page 🤯
- Your app does NOT ask server
- "where is partner?" every second ❌
- That would crash everything 💀
- Instead → WebSocket 🔌
- One permanent open connection
- Server PUSHES location to you
- every 3 seconds automatically ⚡
- No refresh. No asking. Ever ✅
- Partner GPS → Kafka → Redis
- → WebSocket → Your Map 📍
- DB cannot handle crore
- location updates per second 💀
- Redis → in memory → 1ms ⚡
- Absorbs crore updates instantly
- Nothing lost. DB stays calm ✅
- Partner glides not jumps? 🤔
- Dead Reckoning algorithm
- predicts position between
- GPS pings using speed
- and direction 🚴 ✅
- 💬 Comment 'PDF' below 👇
- 📸 instagram.com/codenexuswithashish
- distributedsystems interviewprep
- faang sde2 backendengineering
- techreels indiandeveloper

---

<a id="q-954" name="q-954"></a>
### Question 954: Handling 1 Million RPS isn’t about code — it’s about smart architecture. — Example: Flash sale traffic?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2137188617206545/)* · [⬆ Top](#top)

- Traffic Distribution (Load Balancers)
- ➡️ Spreads incoming requests across many servers so nothing overloads.
- Example: 1M requests split across 200 servers = ~5K requests per server.
- Scale Out, Not Up (Horizontal Scaling)
- ➡️ Add more machines instead of making one server bigger.
- Example: Flash sale traffic? Instantly launch 50 new API instances.
- Fast Reads with Cache
- ➡️ Use Redis/Memcached to avoid hitting the database every time.
- Example: Cached user data = millions of DB calls saved daily.
- Edge Delivery with CDN
- ➡️ Static content loads from servers closest to the user.
- Example: Users in Delhi fetch images from a Delhi CDN node.
- Background Work with Queues
- ➡️ Heavy tasks run asynchronously so APIs respond instantly.
- Example: Payment succeeds now, email receipt sent in background.
- Split the Database (Sharding)
- ➡️ Divide data across multiple databases to handle scale.
- Example: Usernames A–M on one shard, N–Z on another.
- Rate Limiting
- ➡️ Prevent abuse and traffic spikes from taking the system down.
- Example: Limit clients to 100 requests/sec to block bots from killing the API.
- Lightweights Payloads
- ➡️ Smaller payloads = faster responses + less bandwidth.
- Example: Send only required fields instead of massive JSON blobs.
- [API Design] [System Architecture] [API Scaling] [1 Million RPS] [Distributed Systems] [Load Balancing] [Database Sharding] [High Availability]

---

<a id="q-955" name="q-955"></a>
### Question 955: MVP in System Design Interviews — Read This Before Your Next Interview 📌 — 💡 What is MVP in System Design?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1677333050156479/)* · [⬆ Top](#top)

- Most candidates fail before scaling even comes up. They try to design everything at once. That's the mistake ❌
- MVP = Minimal Viable Product
- Smallest working version that solves the core problem.
- Skip the fancy stuff. Make it work first.
- 🤯 What Most Candidates Do
- Jump straight to Redis caching, Kafka queues, sharding, CDN, analytics pipelines —
- Without even defining the core data flow.
- Interviewer sees chaos, not architecture.
- MVP Mindset — What You Should Do
- 🔗 URL Shortener MVP
- → Accept long URL → generate unique short code → store in DB → redirect on hit.
- That's your base system. One table. One API. It works.
- Scale later: Add Redis cache for hot URLs, then horizontal sharding by hash.
- 📸 Instagram MVP
- → Upload photo → store in S3 → return photo URL → display in feed.
- No CDN, no feed ranking, no recommendations.
- Scale later: Add CDN in front of S3, then async feed generation via Kafka.
- 💬 WhatsApp MVP
- → Send message → store in DB → deliver to receiver.
- No read receipts, no media, no encryption layer.
- Scale later: Add message queues, WebSocket connections, end-to-end encryption.
- 🎯 Why MVP Wins Interviews
- ✔️ Shows structured thinking — you know what matters first
- ✔️ Avoids overengineering — every component has a reason
- ✔️ Leaves room to scale — interviewer sees your thought process evolve
- ✔️ Strong foundation — sharding means nothing without a working data model first
- Real Insight
- Caching a broken system just makes it fail faster.
- Design something that works → identify bottlenecks → then scale each layer.
- Golden Rule: MVP → Bottleneck → Scale
- Not the other way around.

---

<a id="q-956" name="q-956"></a>
### Question 956: Design YouTube — say this first?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/988052410645777/)* · [⬆ Top](#top)

- Netflix crashed on Christmas 2012 🔴
- Millions of users. Zero streaming. 😭
- 1 server handling everything 💀
- That day changed the internet forever.
- The system they built? CDN 👇
- Content Delivery Network = globally
- distributed servers storing copies of
- your content closer to your users.
- Zomato doesn't cook in 1 kitchen
- for all of India 🍕
- CDN = cloud kitchens for your data.
- HOW IT WORKS
- You open YouTube
- DNS routes you to nearest
- CDN Edge Server (Delhi/Mumbai)
- DNS only routes — stores nothing ⚠️
- Edge Server checks cache:
- Served instantly. 5–20ms.
- S3/Origin never contacted.
- Edge fetches from S3 (backend origin)
- Caches it. Next user gets it instantly.
- TTL decides how long cache lives.
- Videos/images → days TTL
- Live scores → seconds TTL
- WITHOUT vs WITH CDN
- Delhi user hits server in USA
- Latency 200–400ms
- 1 server. Single point of failure 💀
- Delhi user hits edge in Delhi
- Latency 5–20ms
- 100s of servers. No single failure.
- S3/origin protected at backend.
- 🎬 Netflix → Built Open Connect CDN
- Servers placed inside Jio/Airtel offices.
- 95% traffic never hits public internet.
- 🏏 Hotstar IPL 2023 → 5.9cr concurrent
- Akamai + CloudFront + pre-warmed
- Indian edge nodes before match 🏆
- 🛒 Flipkart Big Billion Day →
- CDN absorbs 90% traffic spike.
- Only checkout hits origin server.
- AWS ARCHITECTURE
- User → CloudFront (CDN)
- ↓ cache miss only
- S3 (origin/backend)
- EC2/Lambda (logic only)
- INTERVIEW QS 🎯
- Q: Design YouTube — say this first?
- A: CDN for delivery + S3 for storage
- Q: CDN vs Load Balancer?
- A: CDN → geographic content distribution
- LB → request distribution, same location
- Q: Cache invalidation?
- A: TTL expiry + versioned URLs (v2.css)
- 💬 Comment 'CDN' →I will dm you CDN PDF 📩

---

<a id="q-957" name="q-957"></a>
### Question 957: Cache is fast. But it can't replace DB. — WHY CACHE CAN'T REPLACE DB?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2028771384402688/)* · [⬆ Top](#top)

- Here's exactly why 👇
- Server restarts → cache wiped
- Bank balance gone 💸
- Orders gone 🛒 App dead ☠️
- 1GB RAM = 10x costlier than disk
- Storing crores of users in RAM?
- Impossible. Costs crores daily.
- No Relationships 🔗
- Cache = flat key-value only
- DB handles Orders→Users→Products
- Complex JOINs → only DB ✅
- HOW BIG TECH USES BOTH
- User Request
- ICANN + DNS (routing only 🌍)
- CDN (images/videos/static content)
- Load Balancer (Round Robin/IP Hash)
- Application Server
- Redis Cache ← check here first ⚡
- ↓ cache miss only
- Primary DB (Master) → all WRITES ✍️
- ↓ replicates to
- Secondary DB (Slave) → all READS 👁️
- S3 (files/videos/images 💾)
- Netflix, Instagram, Hotstar,
- Flipkart → all run this exact flow 🌍
- KEY CONCEPTS
- Cloudflare, Akamai, AWS CloudFront
- Static content from nearest edge server
- Cache HIT → 5ms ⚡ DB never touched
- 🔹 Load Balancer
- Round Robin, Least Connections, IP Hash
- Distributes traffic across servers
- No single server overloaded 💀
- Cache HIT → instant ⚡
- Cache MISS → fetch DB → store Redis
- Hit Ratio target → 90%+ ✅
- Eviction policies → LRU / LFU / TTL
- 🔹 Master Slave / Primary Secondary
- Primary → writes only ✍️
- Secondary → reads + failover 👁️
- Primary fails → Secondary promoted ✅
- Replication → eventual consistency
- 🔹 Sharding + Partitioning
- Data too big for 1 DB? Shard it.
- User 1–1M → Shard 1
- User 1M–2M → Shard 2
- Each shard → own Primary + Secondary
- Hash based sharding → no hot spots ✅
- Videos/images → never in DB ❌
- Upload → S3 (origin/backend)
- CDN sits in front of S3 ✅
- User always hits CDN not S3 directly
- 🔹 Cache Problems to Know
- ⚠️ Cache Stampede →
- TTL expires → lakhs hit DB together 💀
- Fix → request coalescing
- ⚠️ Cache Invalidation →
- DB updated → cache has stale data 😬
- Fix → update cache on every DB write
- New server → empty cache → DB dies 💀
- Fix → pre-warm cache before launch
- 💬 Comment 'CACHE' below 👇

---

<a id="q-958" name="q-958"></a>
### Question 958: YouTube server = thousands of miles away 🌍 — Big match tomorrow?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1696121854964333/)* · [⬆ Top](#top)

- Video loads in 0.2 seconds ⚡
- Here's the complete system 👇
- REQUEST JOURNEY
- DNS → ICANN managed 🌍
- Returns nearest CDN IP
- NOT origin server
- CDN Edge Server
- HIT → 20ms instant ⚡
- MISS → fetch S3 → cache → serve
- Load Balancer
- Round Robin + Geographic routing
- 90%+ requests never reach here ✅
- CDN — THE REAL HERO
- Cloudflare → 300+ PoPs 🌍
- Akamai → 4000+ PoPs 🌍
- YouTube → Google private CDN
- Servers inside Jio/Airtel 🇮🇳
- Video never leaves India ✅
- KEY CONCEPTS
- Resolves youtube.com →
- nearest CDN edge IP
- Never hits USA server ✅
- 🔹 Cache HIT vs MISS
- MISS → S3 → cache → next HIT
- Target → 90%+ hit ratio ✅
- 🔹 S3 Object Storage
- All videos in S3 💾
- Infinite scale. Cheap 💰
- CDN in front always ✅
- Crores of requests/sec
- No single point of failure 💀
- 🔹 Adaptive Bitrate Streaming
- 1080p → 480p → 360p auto ⚡
- HLS / DASH protocols
- Never buffers. Quality adjusts ✅
- Popular videos pre-loaded ⚡
- Zero origin contact on HIT ✅
- 🔹 Sharding + Replication
- Metadata sharded globally 🌍
- Primary → writes ✍️
- Secondary → reads 👁️
- Eventual consistency →
- view count delay = this ✅
- 🔹 Microservices
- YouTube = 100s of services
- Video service, Search service
- Recommendation service
- Auth service, Analytics service
- Each scales independently ✅
- Each has own DB + cache 💾
- 🔹 CDN Pre-warming
- Edge servers pre-loaded tonight
- Zero cache miss on launch ✅
- 🔹 Anycast Routing
- Same IP → 100s of servers 🌍
- Network auto routes to nearest
- This is how CDN finds
- closest PoP instantly ⚡
- 💬 Comment 'CDN' below 👇
- Free PDF on DM 📩
- 1 system design concept daily 🧠
- FAANG builds this every day 🎯

---

<a id="q-959" name="q-959"></a>
### Question 959: Interviewer asks: — How do you not crash?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1336006908475217/)* · [⬆ Top](#top)

- "You are engineer at Cricbuzz.
- 10 crore users refresh every second.
- Here's the answer 👇
- 🔴 Real Problem
- Not just high traffic.
- Traffic spike in 1 second flat 💥
- Every fan refreshes
- at EXACT same moment.
- Score = same for everyone ✅
- CDN caches it on edge
- servers globally 🌍
- Delhi → Delhi edge ⚡
- Mumbai → Mumbai edge ⚡
- 10 crore refresh → 9 crore
- served by CDN alone ✅
- Origin server never touched.
- 🧠 Like scoreboard outside stadium —
- nobody runs inside to ask umpire 😂
- Fix 2 — Redis Cache
- Ball bowled → score
- updated in Redis instantly 🏏
- Every request → Redis answers ⚡
- DB never asked directly ✅
- Redis = microseconds
- DB = milliseconds
- At crore scale →
- that gap = alive vs crash 💀
- Fix 3 — Load Balancer
- 1 crore still incoming 📱
- 1 server = dead 💀
- Load Balancer →
- splits across 1000s of servers
- Round Robin + Geographic routing
- 1 server dies? Skipped instantly ✅
- 🚉 Like 1000 ticket counters
- instead of 1 line 😤
- Fix 4 — Auto Scaling
- Normal day → 100 servers 🟢
- Last over → traffic explodes 📈
- Kubernetes spins 5000 servers
- in 60 seconds ⚡
- Match ends → scale down 💰
- Pay only for what you use ✅
- 🌧️ 1000 umbrella shops open
- when it rains. Close after ☀️
- Fix 5 — Kafka Message Queue
- Score updates every ball 🏏
- Millions writing to DB? 💀
- All updates → Kafka first 📥
- Processed in order. Calmly.
- DB never overloaded ✅
- 🎟️ Token system —
- DB processes peacefully 😌
- Fix 6 — Pre Warming
- Cricbuzz knows Final date 📅
- Night before match 👇
- → Auto scaling ON already
- → CDN pre-loaded ⚡
- → Redis pre-warmed
- → DB replicas increased
- → Primary + Secondary ready
- Match starts →
- system already at full capacity ✅
- Zero cold start 💀
- 🧠 Concepts used:
- CDN · Redis · Load Balancer ·
- Auto Scaling · Kubernetes · Kafka ·
- Message Queue · Pre Warming ·
- Primary Secondary DB · Sharding ·
- Rate Limiting · Horizontal Scaling ·
- Eventual Consistency · Circuit Breaker ·
- Edge Servers · Geographic Routing
- This is what Cricbuzz,
- Hotstar, Star Sports use 🏏
- Comment PDF , i will share the PDF in DM.

---

<a id="q-960" name="q-960"></a>
### Question 960: The Shocking Truth — Why not delete instantly?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/928587926862891/)* · [⬆ Top](#top)

- Instagram does NOT delete
- your story the moment it expires 😲
- It just becomes invisible. 👻
- Real file sits on S3 servers
- for hours after expiry.
- Deletion happens quietly
- in background. Much later.
- This is intentional engineering.
- Here's the full system 👇
- Step 1 — Story is Posted
- You upload story 📸
- File stored in S3 (videos/images) 💾
- Metadata stored in DB 📊
- → UserID, StoryID, timestamp,
- expiry_time = now + 24 hours ⏳
- CDN caches story for fast delivery ⚡
- Step 2 — TTL Does the Magic
- (Time To Live)
- Every story has TTL = 24 hours ⏳
- This is set in Redis and DB
- at the moment of posting.
- TTL expires → story instantly
- hidden from everyone's feed ✅
- No one can see it. No one can
- access the link. Feels deleted. 👻
- But file still exists on S3 💾
- Instagram just stopped
- showing it to anyone. 🔇
- Step 3 — CDN Cache Purged
- Story was cached on
- CDN edge servers globally 🌍
- After TTL expires →
- CDN cache invalidated instantly
- Old URL returns 404 error 🔗❌
- Nobody can access story link
- even if they saved it earlier ✅
- Step 4 — Moved to Archive
- Story moved to your
- private archive folder 📁
- Only YOU can see it ✅
- Others have zero access.
- Instagram stores it here
- in case you want it back 🔄
- This is eventual consistency 👇
- Your friends see it gone instantly ✅
- Archive sync happens
- slightly after. Not same second.
- Step 5 — Background Deletion
- (Batch Job + Cron Job)
- Actual S3 file not deleted yet 💾
- A scheduled cron job runs
- every few hours 🔄
- Scans all expired stories
- Deletes S3 files in bulk 🗑️
- Updates DB records permanently
- Deleting 50 crore stories
- at exact same second = 💀
- Batch deletion = smooth,
- cheap, zero server spike ✅
- 🧠 Concepts used:
- S3 Object Storage · CDN Cache Purge ·
- Cache Invalidation · Cron Job ·
- Batch Processing · Soft Delete ·
- Hard Delete · Eventual Consistency ·
- Distributed Systems · DB Metadata ·
- Background Workers · Archival System
- Instagram story "disappears"
- in milliseconds via TTL ⚡
- Actual deletion = hours later
- via background batch job 🗑️
- Now you know the real answer 🎯
- system design interview 📌

---

<a id="q-961" name="q-961"></a>
### Question 961: How do you make sure it doesn't crash?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1676381530371405/)* · [⬆ Top](#top)

- 🎙 Interviewer asks:
- "You are the engineer at IRCTC.
- 10 lakh users hit your system
- at exactly 10:00:00 AM tomorrow.
- Here's the answer 👇
- 🔴 The Real Problem
- Not a weak server. Not bad code.
- 10 lakh people pressing "Book Now"
- at the SAME second 💥
- Like a single rope bridge
- with 10 lakh people
- trying to cross together. 🌉
- Fix 1 — Virtual Waiting Room
- (Message Queue · Kafka · SQS)
- → Stop users hitting DB directly
- → Every request enters queue first
- → System processes them in order
- → DB stays calm. No crash ✅
- 🎟️ Like a movie ticket counter —
- give everyone a token number.
- No stampede. No crash.
- Fix 2 — Stop Asking DB Every Time
- → Train routes, seat map → static data
- → Cache in Redis once 📦
- → 10 lakh users ask same question?
- → Redis answers all 10 lakh ⚡
- → DB gets 100 requests not 10 lakh ✅
- 🧠 Like a teacher writing answer
- on blackboard once —
- not answering every student alone.
- Fix 3 — Open More Doors
- (Load Balancer · Round Robin)
- → 1 server = 1000 users max
- → 10 lakh users = need 1000 servers
- → Load balancer splits traffic evenly
- → 1 server crashes? Skipped instantly ✅
- 🚉 Like 50 ticket windows
- at a busy railway station
- instead of 1 line for everyone.
- Fix 4 — Nobody Gets Same Seat
- (Distributed Lock · Redis Lock)
- → User selects berth 45 Upper B3?
- → Locked for 7 mins ⏳
- → Payment success → permanent ✅
- → Payment failed → lock released 🔄
- → Zero double booking guaranteed
- 🔐 Like a fitting room token —
- yours for 7 minutes only.
- 🧠 Concepts used:
- Redis Cache · Distributed Lock ·
- Auto Scaling · Kubernetes ·
- Horizontal Scaling · Microservices ·
- Circuit Breaker · Rate Limiting ·
- Sharding · CDN · Primary Secondary DB
- This is the blueprint IRCTC needs.
- This is what Amazon already uses.
- system design interview. 🎯
- Drop a 🚂 if this helped you!

---

<a id="q-962" name="q-962"></a>
### Question 962: 10 lakh people. 1 seat. 10AM ⚔️ — at exact same millisecond?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1317818936513802/)* · [⬆ Top](#top)

- Server crashing 💀
- Yet nobody EVER gets
- same seat twice 😲
- Here's the system 👇
- 🔴 The Real Problem
- User A clicks Seat 32 B2 🎫
- User B clicks same seat
- Both see it available ✅
- Both expect same berth 💀
- 2 people. 1 seat. Train nightmare 🚂
- Fix — Distributed Lock 🔐
- You click a seat 👆
- Redis locks it instantly ⚡
- SET seat:32:B2 = UserA TTL=300s
- Redis → already locked 🔐
- User B → seat unavailable
- User B picks another seat ✅
- → DB updated permanently
- → Lock deleted
- → PNR generated 🎫
- User A fails payment 💀
- → TTL expires after 5 mins
- → Lock auto released 🔄
- → Seat reappears for everyone ✅
- What if 2 users click
- Redis SETNX command 🔐
- "Set if Not Exists"
- Only 1 write succeeds
- even at same millisecond ✅
- Second write rejected instantly ❌
- Like 1 key for 1 lock 🗝️
- 1000 people try simultaneously
- Only 1 turns it ✅
- Why Redis not DB?
- DB cannot handle 10 lakh
- seat checks per second 💀
- Redis → in memory → 1ms ⚡
- Lock acquired → 1ms
- Lock checked → 1ms
- DB only updated on
- confirmed payment ✅
- 🧠 Concepts used:
- Distributed Lock · Pessimistic Locking ·
- Redis SETNX · Atomic Operations ·
- TTL · Race Condition ·
- Concurrency Control · ACID ·
- Optimistic Locking · Load Balancer ·
- Message Queue · Microservices ·
- Seat Inventory Service
- IRCTC may crash sometimes 😅
- But NEVER gives 2 people
- That's genius engineering 🧠
- 💬 Comment 'PDF' below 👇
- I'll DM you complete system
- design architecture for this 📩
- For 1:1 guidance & system
- design notes 👇

---

<a id="q-963" name="q-963"></a>
### Question 963: What is Order Dockerfile instructions strategically, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1798676251293857/)* · [⬆ Top](#top)

- Place frequently changing instructions, such as copying application source code, toward the end of the Dockerfile.
- Put stable steps like installing system packages and dependencies earlier so those layers can be reused across builds.
- Use BuildKit and Buildx
- Enable Docker BuildKit/Buildx because they provide more efficient caching and support advanced cache backends. They also allow CI systems to export and import build caches between pipeline runs.
- Persist the build cache between CI runs
- Configure a remote cache using options such as registry-based caching (cache-to / cache-from) or your CI provider's cache storage. This prevents every pipeline run from starting with an empty cache.
- Optimize dependency installation
- Copy dependency files such as package-lock.json, requirements.txt, or pom.xml before copying the rest of the source code. This allows the dependency-installation layer to remain cached when only application code changes.
- Use multi-stage builds
- Separate the build environment from the final runtime image. This keeps the production image smaller and ensures that changes to build tooling do not unnecessarily affect the runtime layers.
- Keep the Docker build context small
- Use a .dockerignore file to exclude unnecessary files such as .git, node_modules, test artifacts, logs, and local build outputs. A smaller context improves build performance and reduces unnecessary cache invalidation.

---

<a id="q-964" name="q-964"></a>
### Question 964: How do you use an API Gateway or Aggregator Service?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1933891950603450/)* · [⬆ Top](#top)

- Instead of the client calling three different microservices separately, create an Aggregator Service (or use API Gateway aggregation) that fetches data from all services and returns a single consolidated response.
- This reduces network round trips and simplifies client communication.
- Execute Calls in Parallel
- Rather than calling Service A → Service B → Service C sequentially, make asynchronous parallel calls using techniques like CompletableFuture, Reactive Programming (WebFlux), or async APIs.
- This significantly reduces overall response time.
- Implement Caching
- Store frequently accessed customer data in a cache such as Redis or local application cache.
- If the data doesn't change often, requests can be served directly from the cache, reducing unnecessary service-to-service communication.
- Use CQRS or Materialized Views
- For read-heavy scenarios, maintain a pre-computed customer view by consuming events from multiple services.
- The service can then read all required customer information from a single optimized datastore instead of calling multiple microservices at runtime.
- Apply Bulk/Composite APIs
- Design APIs that return all required customer-related information in one request rather than making multiple smaller API calls. This reduces network overhead and improves efficiency.
- Leverage Event-Driven Architecture
- Use platforms like Apache Kafka to synchronize customer data across services.
- Services can maintain local copies of required data through events, eliminating the need for frequent synchronous network calls and improving system resilience.

---

<a id="q-965" name="q-965"></a>
### Question 965: What is Parallelize Microservice Calls, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1294682489493154/)* · [⬆ Top](#top)

- Instead of calling 5 services sequentially, trigger them asynchronously in parallel using async APIs, thread pools, or reactive programming.
- This reduces total latency because the response time becomes dependent on the slowest service rather than the sum of all services.
- Introduce API Gateway & Aggregator Layer
- Use an API Gateway or Backend-for-Frontend (BFF) service to aggregate responses efficiently.
- The gateway can combine results, handle retries, caching, authentication, and reduce unnecessary network hops between services.
- Implement Caching
- Cache frequently requested data using tools like Redis or Memcached.
- If some downstream responses do not change often, serving cached data can drastically reduce response time and lower load on microservices.
- Use Asynchronous Messaging for Non-Critical Tasks
- Not every operation must happen during the request lifecycle.
- Move logging, notifications, analytics, and report generation to message queues like Kafka or RabbitMQ so the main API responds faster.
- Optimize Database & Network Calls
- Many performance issues come from slow DB queries or excessive inter-service communication.
- Use query optimization, indexing, connection pooling, gRPC, and data compression to reduce latency and improve throughput.
- Add Resilience Patterns
- Use Circuit Breaker, Timeout, and Bulkhead patterns with tools like Hystrix or Resilience4j.
- This prevents one slow microservice from affecting the entire request flow and improves overall system stability and responsiveness.

---

<a id="q-966" name="q-966"></a>
### Question 966: Optimising a Python Web App for High Load — What Actually Matters?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1848697073147465/)* · [⬆ Top](#top)

- High traffic doesn’t automatically mean you need more servers. First, measure where the application is actually slowing down.
- Profile the code, inspect database queries and external API calls, monitor CPU and memory, then optimise the real bottlenecks.
- From caching and async I/O to worker tuning, load balancing and horizontal scaling, each improvement should be driven by evidence.
- Finally, load-test the application and compare the results to verify that your changes actually improved performance.

---

<a id="q-967" name="q-967"></a>
### Question 967: 2 of understanding system design interview by LXU In last video we were on chapter 1, scale from 0 to milli...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1165555382668770/)* · [⬆ Top](#top)

**Full Question:** 2 of understanding system design interview by LXU In last video we were on chapter 1, scale from 0 to millions of users And we made our basic architecture User, load balancer, multiple servers and database A problem is that users are increasing So we can scale this architecture First of all, it is a very important concept Caching, caching temporary in memory storage Where frequently access data is stored So next time when we need data, we don't need to hit the database Caches directly get the data This data becomes load and response time becomes fast But we need to use cache as simple We need to decide how much data cache will remain Caches need to be done And if data is updated in database But the old data is being studied in cache So we will maintain this consistency We will understand all these details in the next question Now we will talk about another interesting concept CDN That is, content delivery network Imagine your main server is in the US And the user is in Delhi If every image, logo and static file will serve in the US Then we will have to cover the network distance So we can cache the static content on geographically distributed locations This is actually a CDN In simple language, CDN is kept on closed locations of the static content's cache copies And the user can serve content from nearby locations This images, logos and other static content are very low But with CDN, we also have to take some important decisions What to cache, how long to cache and what to cost And in a CDN, content is not available So what will be the fallback?

- Scaling from 0 to Millions of Users sounds simple... until your database starts becoming the bottleneck.
- In Part 1.2 of our Understanding System Design Interview series, we continue Chapter 1 and introduce two important scaling concepts:
- → Caching — reduce database load and improve response time
- → CDN — serve static content from locations closer to users
- But adding these layers creates new problems around cache expiry, stale data, consistency, cache misses, CDN fallback, and cost.
- And this is exactly what makes System Design interesting — it’s not about memorizing an architecture, it’s about understanding the problems behind every component.
- Next, we’ll keep scaling this architecture further.
- This is part 1.2 of understanding system design interview by LXU In last video we were on chapter 1, scale from 0 to millions of users And we made our basic architecture User, load balancer, multiple servers and database A problem is that users are increasing So we can scale this architecture First of all, it is a very important concept Caching, caching temporary in memory storage Where frequently access data is stored So next time when we need data, we don't need to hit the database Caches directly get the data This data becomes load and response time becomes fast But we need to use cache as simple We need to decide how much data cache will remain Caches need to be done And if data is updated in database But the old data is being studied in cache So we will maintain this consistency We will understand all these details in the next question Now we will talk about another interesting concept CDN That is, content delivery network Imagine your main server is in the US And the user is in Delhi If every image, logo and static file will serve in the US Then we will have to cover the network distance So we can cache the static content on geographically distributed locations This is actually a CDN In simple language, CDN is kept on closed locations of the static content's cache copies And the user can serve content from nearby locations This images, logos and other static content are very low But with CDN, we also have to take some important decisions What to cache, how long to cache and what to cost And in a CDN, content is not available So what will be the fallback?
- Now in our architecture, one more thing is added User, load balancer, multiple server, database And the servers and database are in the middle of cache For static content, CDN But this is not the final architecture To scale millions of users We have solved a lot of problems In the next video, we will scale the architecture So if you want to understand the system design Follow us for more such content Because we will talk about this entire book by chapter Concept by concept Practically breakdown is going to happen

---

<a id="q-968" name="q-968"></a>
### Question 968: Part 4 mein dekhenge: 3 GB ka video unreliable network par reliably upload kaise hota hai?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1140151635273610/)* · [⬆ Top](#top)

- YouTube ko design karte waqt seedha boxes draw karna start mat karo.
- Pehle user journeys samjho:
- Creator upload karega.
- Viewer video watch karega.
- Naye videos discover karega.
- In journeys se hi upload, processing, streaming, search, recommendations aur engagement jaise components naturally nikalte hain.
- Aur sabse important architectural decision:
- Video bytes application servers se nahi guzarte.
- Upload → directly Object Storage
- Watch → CDN Edge
- Small JSON requests → API Gateway → Backend
- Isse application servers lightweight aur easily scalable rehte hain.
- Is part mein APIs, pagination tokens, idempotent likes, batched playback events aur high-level architecture cover kiya.
- Comment “PART 4” if you want the next part.
- Take out the numbers in the last part. Now we design. But here people do the wrong thing. See the boxes. Do not draw the boxes. Think of the user journey. There are four journeys. The creator uploads videos.
- Viewer plays the game. Viewer new videos discover. And the viewer likes to subscribe to the comments. Every journey has its own components. Upload, Processing, Streaming, Metadata, Engagement, Search, Recommendations.
- Note that there is no database yet. Now API. For upload, first call post uploads. But here is a quiz. This API doesn't take the bytes of the video. It gives back pre-signed URLs. One way is a valid ticket.
- The client sends the object storage to the tracks in the tracks. All the tracks are reached. So a complete call. For watch, get video by ID. It comes back title, counts and a signed manifest URL.
- Then the streaming starts. In search and home feed. Page number, not page token. New results will come. PageNation is fast and stable. Like API, you can tap twice. But also count once.
- And in playback events, send in batch. Not every second. Now high level architecture. From three. Client, CDN and back end services. And the entire design is the most important line.
- The small JSON traffic goes from API gateway to back end. From CDN edge to CDN, the video uploads on CDN object storage. The bytes of the video never go away from our application servers.
- That's why those servers go away easily and easily. Part 4. Write in comments. In the next part, we will dive deep into how the video uploads on 3GB. Follow, do not miss the series.

---

<a id="q-969" name="q-969"></a>
### Question 969: Why do CDN bills spike unexpectedly cache misses / origin egress and how do you fix them?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1065837773152004/)* · [⬆ Top](#top)

- My friend ke company meig dhin suddenly CDN ke build 4 lag badya And interesting bhaat ye thi ki his ka reason ko trafik spike didos attack ya production bug nehta Reason tha, only one user Actually company ne apne app meig na feature launch kia tha App open hote hi user ko ek pop up show hote tha Jisme ek promotional video otomatili play hote thi Video in house video player se play hore thi And video content akamai CDN se serve hore tha Now implementation meig trotisi problem thi Video infinitely loop hore thi Means video khatam hote hi dbara play hore tha start hore tha And if user app open hore ke kahi hore busy hore To video continuously play hore thi rati thi Now samas te hai ki ishi kost kia se bady Jabbi video player ko video data chaiye hote hai Bho CDN se STDP request karta hai Video delivery meig generally do approaches use hote hai Progressive streaming meig generally STDP range request ke thru videos ke specific bite ranges fage karsakta hai Or hlsia dash chai se adaptive streaming protokols me video smaller segments me deliver hote hai Upja video loop hore player ko dbara media data ki zavot par sakti hai Or agar previously downloaded data kas se reused nahi hua To CDN se repeated data transfer hore ne lega Iska result mo data transfer potentially moore CDN request Or ultimately higher infrastructure cost Up a core important factor hai video ka bit rate For example agar app this 60 p ke bha ja tainati p video serve kkar hai ho To generally uska bit rate or file size higher ho ga Matlab same video ko same number of times play karne par Territi p me significantly moore data transfer hosakta hai So CDN cost sirif kittne bar video play hui uska dependne karta Bal ki har play me kittna data transfer hua hai Bho bhi equally potent hai Or ishi problem ko optimise karne ke liye adaptive bit rate streaming use karsakta hai To is problem ko prevent karne ke liye Kuch ingering save guards implement karna chaiye Playbreak control Infinite looping ke bha ja maximum playback count define karo Life cycle management app background me jata hi video pause karo Playback permanently stop hone par player release karo Resolution optimisation apropriate bit rate and resolution serve karo HLS dash ke thru adaptive bit rate streaming implement karsakta hai Uske bha ja tha hai monitoring CDN bandwidth request count per user connaption Or per session data transfer per alerts laga And that's the interesting part of software engineering Kavika ii production me problem kisi komplex algoritam liya data me square ii ki vaya se niyoti ek simpalsa video loop bhi aap ko laghoga Infrastructure bill de sakta hai So next time auto play video implement karo to playback ke saat uske Infrastructure cost bhi zarur consider karna

---

<a id="q-970" name="q-970"></a>
### Question 970: Cache Penetration, Cash Breakdown, Cash Evalanche 3 Terms, which are in each system design interview and 3 ...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1121382353994967/)* · [⬆ Top](#top)

**Full Question:** Cache Penetration, Cash Breakdown, Cash Evalanche 3 Terms, which are in each system design interview and 3 Terms, which are common in one thing Its database can crash because of this First, what is this?

- Cache Penetration, Cache Breakdown & Cache Avalanche — 3 common System Design interview concepts that can bring your database down.
- Learn how Bloom Filters, Negative Caching, Mutex Locks, TTL Jitter and Circuit Breakers help prevent caching failures and protect your database.
- Cash Penetration, which does not exist in the data In its request, in the Redis, hit the Cedar database every time Cash Breakdown, a Hot Key Expired and in the second 1000 requests, it is broken on a 100% D.V.
- Cash Evalanche, 1 Key, no, many keys, 1 7 Expired or Redis sit down, in the full traffic database Now how to design?
- For penetration, first, in API validation, the wrong ID is the same reject Then Bloom filter, which tells us that this data is definitely not there and not found, also cash This is called negative cash Breakdown is for mutex lock Just take one request from db and refill the cash and wait for the rest Refresh the Super Hot Key Expired In Ttl, add random jitter in the launch so that all keys don't expire Keep the Redis in cluster, with high availability and db's rate limiting and circuit breaker Now some pro tips Tip 1, negative cash Ttl is always shorter 30 seconds Because today the user does not exist It can sign up after 5 minutes If not found 1 hour cash, then the real user will also get 1 hour of not found and the random ID will also increase from memory 99% hit rate can also be missed in 1% lack of requests Tip 3, retry is always with back off Otherwise the struggling db will hit itself Bloom filter is full of math and logic hash function, bit, error size, false positive rate We have explained in the dedicated video It will be available on our YouTube channel Follow and tell us in the comment What to do next?

---

<a id="q-971" name="q-971"></a>
### Question 971: Database updated, but cache still serving stale data?

> *Source: [DietCokeCode](https://www.facebook.com/reel/877793182013132/)* · [⬆ Top](#top)

- Learn how Cache Race Conditions happen and why Delete, Don’t Update is a common cache invalidation strategy.
- Mahalur interview. He has asked a simple question. Data base update. KASH is updated. Maxium developers. TURAN. SIR. Simple. Cache. TOT. SIT. DANGERA. GOS. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR. GOR.
- GOR. GOR. GOR. GOR. GOR. RAKER. GOR. RAKER. G GOR. GOR. GOR. Cash MiscNA course , Debt회 Commitney

---

<a id="q-972" name="q-972"></a>
### Question 972: Toh kya Redis 1 crore timers chala raha hai?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2055648648469313/)* · [⬆ Top](#top)

- 1 crore Redis keys aur har key pe TTL...
- Redis expiry ko timers ki tarah nahi, timestamps ki tarah track karta hai. Aur expired keys clean karne ke liye use karta hai:
- Lazy Expiration — key access hui, tab expiry check
- Active Expiration — background mein random keys sample karke cleanup
- Lekin agar expired keys delete hone ke baad bhi Redis ki memory full ho toh?
- Wahan aata hai ek aur important concept: Eviction.
- Part 2 mein dekhenge Redis decide kaise karta hai ki memory full hone par kis key ko nikaalna hai.
- Comment “PART 2” if you want the next one.
- There is a crore case in your Redis and TTR is set on every key. So, what is Redis doing in a crore timer? There is a different tick tick for every key. If it were like that, all the Redis CPUs would go to the timer.
- And your actual request is standing in line. So, what is Redis doing? There is a question in the interview and more people are stuck here. Yes sir. Redis does not set the timer.
- It is just that every key has a different time and place to note. That when and when it is time to die there. There is nothing going on. Now the question is, when is the delete? For this, Redis uses it in two ways.
- First is the lazy exploration. Redis says that when he will ask for this key, I will see. Manlo Product 100's TTR was 60 seconds away. 60 seconds away, but Redis did nothing.
- Now you did get Product 100, Redis checked time and time. The time is over. Yes. So, you will get the same delete and you will get the nil. That means, the safai is the key when someone is stuck in that key.
- But there is a problem. Manlo 50 lakh keys have expired. And he never excesses. He will remain in memory. He died on the ground. So, the second way is Active Expiration.
- In Redis background, there is a random sample of TTR. Not all 1 crore keys are just a small sample. Manlo 20 keys have been picked and they have expired for 15 minutes. Redis understands that the key is very safe.
- Continue the safai. And if only 20 is expired for 1 minute. The key is less. Stop. Save the CPU. And this safai is time-bounded. Redis doesn't suffice for too long. So that your normal commands don't stop.
- So, 1 crore is not timers. Lazy plus active. This is the expiration. But now it's late-wish. The safai has expired and memory is still full. So, what will Redis do? That same question rejects you. Part 2.

---

<a id="q-973" name="q-973"></a>
### Question 973: Would you like to see more real-world backend engineering concepts explained like this?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1071753832158072/)* · [⬆ Top](#top)

- Most people think Redis is the solution to database performance.
- And it is... until your cache expires at the exact same time.
- A tiny mistake in your TTL configuration can create millions of cache misses in a single second, overwhelming your database and taking production down.
- This problem is called Cache Stampede, and the fix is surprisingly simple: TTL Jitter.
- Sometimes preventing a production outage is as simple as adding a few seconds of randomness.
- Imagine, your app at 10,000,000 users performants improve, you set up a redis APS fast over the database load is also less, everything is going well But one day, exactly 12 a.m. your production is down Why?
- Because you have taken a small mistake Every cache in redis is a TTL i.e.
- time to live T-TL is over, cache is automatically expired Now, believe it, you have set all the cache details same for 12 hours So, as soon as those 12 hours are completed all the cache will be expired and the request that was taking a redis will start hitting the database If the users are in 1000 then it might be something But if it is 10 million users then one second can load the database so much that they cannot handle This problem is called cache stampede So, what is the solution of this?
- TTL Jitter The simple idea is every cache's TTL is the same 12 hours plus 20 seconds Minus 15 seconds So, let's add random variation Now, all the cache will not expire Once something is expired and the load will come in one second with time, it will be distributed In production systems, small and small tricks prevent a lot of outage and that is why only redis is not enough It is important to do the right way

---

<a id="q-974" name="q-974"></a>
### Question 974: Is the latency coming from the network, the backend, the database, or all three?

> *Source: [Latentism](https://www.facebook.com/reel/1072433879199571/)* · [⬆ Top](#top)

- The backend isn't necessarily slow — distance is. 🌍
- If users in one region get the response much faster than users thousands of kilometers away, the request may be spending too much time traveling between the user and your infrastructure.
- CDN → serve static content from locations closer to users
- Edge locations → move computation closer to the user
- Multi-region deployment → run your backend in multiple regions
- GeoDNS / Global Load Balancer → route users to the nearest healthy region
- Caching → avoid repeatedly fetching the same data from the origin
- Database replicas → serve regional reads closer to users
- The key question is:
- Before changing the code, measure where those 600 ms are actually being spent.
- #SystemDesign #DistributedSystems #CDN #CloudComputing #BackendEngineering SoftwareEngineering AWS Scalability SystemDesignInterview EngineerBeatsAI

---

<a id="q-975" name="q-975"></a>
### Question 975: Because fast doesn't mean safe. Cache is built for speed, not for keeping your data — How does it work and ...

> *Source: [Latentism](https://www.facebook.com/reel/1998198288231079/)* · [⬆ Top](#top)

**Full Question:** Because fast doesn't mean safe. Cache is built for speed, not for keeping your data — How does it work and what are the key takeaways?

- Here's why you can't store everything in cache:
- Lives in memory, so reads are very fast
- Memory costs far more than disk
- Data can be lost on a crash or restart unless persistence is set up
- Old entries get evicted when space runs out
- Built for durability, so committed data survives failures
- Supports transactions, queries, and joins
- Stores far more data at a lower cost
- Stays the source of truth
- Other problems with "everything in cache"
- Keeping cache and database in sync is hard
- Stale data can show users wrong results
- Complex queries are limited or slow
- That's the difference:
- Cache makes frequently used data fast.
- Database keeps all your data safe and correct.
- That's why most systems use both: the cache for speed, the database for truth.
- Follow Latentism - AI & Backend Engineeringfor more tech insights.

---

<a id="q-976" name="q-976"></a>
### Question 976: How many concurrent users are we expecting?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2324317928331469/)* · [⬆ Top](#top)

- Design live cricket score system
- live cricket score system, cricket system design, system design interview, Kafka, Redis, Redis Pub Sub, WebSockets, real time system design, polling vs WebSockets, backend development
- For today's system design interview, pushing design a life-fickered process. As in 5 parode users, watching the world of finance.
- Pulling every second will generate 5 parode requests per second, so we will use FEPs of it to publish updates in GLD. What happens when Virat Kohli heads a 6?
- First, the scoring service receives an update and it publishes the event to Kafka. Then Kafka processes the event and updates the latest scoring radius, then redis publishes the latest go-through redis pub and sub.
- Where redis pub sub? Those we will have thousands of web sockets server, not redis pub sub publishes message to this web sockets server which pushes the event to connected users. So why do we need Kafka then?
- Of course those event durably, so if something fails, we can we play them. But redis pub sub, it's a first broadcaster, so it does not stores the event. So where are you running all this? I follow YMON 3 talks.

---

<a id="q-977" name="q-977"></a>
### Question 977: Here’s how Redis receives your command, stores your data, and returns it from memory. — What happens betwee...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2332315867535210/)* · [⬆ Top](#top)

**Full Question:** Here’s how Redis receives your command, stores your data, and returns it from memory. — What happens between them?

- One SET. One GET. What happens between them?
- Redis, Redis internals, how Redis works, Redis SET, Redis GET, Redis explained, Redis tutorial, in-memory database, key-value store, Redis event loop, hash table

---

<a id="q-978" name="q-978"></a>
### Question 978: But what happens if the server crashes or the lock expires while processing?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2146292742667360/)* · [⬆ Top](#top)

- The problem? A classic check-then-act race condition.
- The fix: Use Redis SET NX to atomically claim the job.
- How would you handle this in production? 👇
- Redis, Race Condition, Distributed Systems, Backend Development, Java, Redis SET NX, Distributed Lock, Concurrency, System Design, Coding Interview

---

<a id="q-979" name="q-979"></a>
### Question 979: Find the bug — Did you catch it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1605130907651258/)* · [⬆ Top](#top)

- Find the bug 👀
- The lock expires after 5 seconds. If processOrder() takes longer than that, another server can acquire the same lock.
- When the first server finishes, it blindly runs redis.del(lockKey). But the lock may now belong to another server.
- So Server A can accidentally delete Server B’s lock allowing another server to enter the critical section.
- The fix: give every lock a unique token and only delete it if the token still belongs to you. The check-and-delete must be atomic.
- Java bug, Redis distributed lock, distributed systems, Redis lock, backend engineering, system design, race condition, concurrency, Java concurrency, distributed locking, Redis TTL, software engineering, backend development, coding interview, programming bugs, atomic operations, Redis Java, system design interview

---

[⬅ Prev: Page 9](02-databases-sql-nosql-query-optimization-p4.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 11 ➡](03-caching-redis-high-performance-storage-p2.md)
