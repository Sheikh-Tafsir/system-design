<a id="top"></a>
# 5. APIs, Web Protocols & Computer Networking (Part 1 of 2)

[⬅ Prev: Page 13](04-messaging-kafka-event-driven-systems-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 15 ➡](05-apis-web-protocols-computer-networking-p2.md)

- **Page:** 14 of 33 | **Questions:** `Q1137–Q1236` (100 Q&As)
- **Topic Parts:** **Part 1 (`Q1137–1236`)** · [Part 2 (`Q1237–1264`)](05-apis-web-protocols-computer-networking-p2.md)

<details>
<summary><strong>📑 Questions on This Page (Q1137–Q1236)</strong> — click to expand jump links</summary>

1137. [Question 1137: You only added one new field to your API response. Why does the mobile app crash?](#q-1137)
1138. [Question 1138: If an API works in Postman but fails in the browser, how would you troubleshoot it?](#q-1138)
1139. [Question 1139: 💬 Which one would you choose for a new microservice—JSON or XML?](#q-1139)
1140. [Question 1140: Do you immediately blame Spring Boot?](#q-1140)
1141. [Question 1141: How do you configure mobile universal links to bypass the browser?](#q-1141)
1142. [Question 1142: Email Deliverability Setup for Transactional Receipts](#q-1142)
1143. [Question 1143: WHAT MOST PEOPLE DO — What happens under the hood?](#q-1143)
1144. [Question 1144: Your API latency suddenly jumps from 100ms to 5 seconds, but CPU and memory look normal. What would you check?](#q-1144)
1145. [Question 1145: Your DB query takes only 20ms and CPU usage is low. Then why is API response taking 5 seconds?](#q-1145)
1146. [Question 1146: Your API suddenly starts returning 500 in production. How do you debug it?](#q-1146)
1147. [Question 1147: GET, POST, PUT, PATCH, DELETE — what’s the actual difference?](#q-1147)
1148. [Question 1148: If both distribute traffic, why do we need BOTH a Load Balancer and an API Gateway?](#q-1148)
1149. [Question 1149: INTERVIEWER: — what exactly is a socket then?](#q-1149)
1150. [Question 1150: Why does your device have TWO IP addresses?](#q-1150)
1151. [Question 1151: Why do we have BOTH PUT and PATCH in REST APIs?](#q-1151)
1152. [Question 1152: As an Engineering Leader, how would you allow the API to evolve without disrupting existing consumers?](#q-1152)
1153. [Question 1153: Fixing Insecure CORS Configurations: Wildcards, Credentials, and Origin Reflection](#q-1153)
1154. [Question 1154: The real question is, who is it hiding?](#q-1154)
1155. [Question 1155: BEGINNER EXPLANATION — Sounds faster, right?](#q-1155)
1156. [Question 1156: You think GraphQL is always better than REST?](#q-1156)
1157. [Question 1157: Handling External API Rate Limits in Production](#q-1157)
1158. [Question 1158: How often do you do this while building apps?](#q-1158)
1159. [Question 1159: Interq question, what if an API takes 30 seconds to respond?](#q-1159)
1160. [Question 1160: Hardening API Contracts with HMAC Signing, Versioning, and Sunset Policies](#q-1160)
1161. [Question 1161: INTERVIEWER: — What’s causing the delay?](#q-1161)
1162. [Question 1162: How do you scale WebSockets when the number of users keeps increasing?](#q-1162)
1163. [Question 1163: How does a VPN “change” your IP address without touching your router?](#q-1163)
1164. [Question 1164: How does API Gateway work internally?](#q-1164)
1165. [Question 1165: Then THIS finally made APIs click in my brain — still confused?](#q-1165)
1166. [Question 1166: So we don't have to check it again and again, right?](#q-1166)
1167. [Question 1167: How does Instagram update feed without refresh?](#q-1167)
1168. [Question 1168: How would you debug a slow API in production?](#q-1168)
1169. [Question 1169: Webhooks Explained: Flow & Production Best Practices](#q-1169)
1170. [Question 1170: Ever wondered how WebSockets actually work behind the scenes?](#q-1170)
1171. [Question 1171: Cache-Control: no-cache vs. no-store Explained](#q-1171)
1172. [Question 1172: HTTP vs HTTPS — Why Do We Need HTTPS?](#q-1172)
1173. [Question 1173: How do you add SaaS billing using Stripe Checkout and Billing Portal?](#q-1173)
1174. [Question 1174: Simple examples se samjho: — Is PATCH idempotent?](#q-1174)
1175. [Question 1175: What happens when thousands of requests hit your backend server?](#q-1175)
1176. [Question 1176: How would you design the system to prevent this?](#q-1176)
1177. [Question 1177: Securing Webhooks with Idempotency Keys and a 24-Hour Replay Window](#q-1177)
1178. [Question 1178: Preventing Breaking API Changes with Contracts, Versioning, and Changelogs](#q-1178)
1179. [Question 1179: Sabko lagta hai HTTP methods easy hain... — Backend strong banana hai?](#q-1179)
1180. [Question 1180: Microservices ke beech communication ke liye REST ya gRPC?](#q-1180)
1181. [Question 1181: Post-Checkout Payment Engineering: Webhooks and Idempotency](#q-1181)
1182. [Question 1182: Server-Sent Events SSE Explained: Flow, Reconnects & vs. WebSockets](#q-1182)
1183. [Question 1183: Should startups use API Gateway from Day 1?](#q-1183)
1184. [Question 1184: REALITY CHECK — is it hitting server?](#q-1184)
1185. [Question 1185: GET, POST, PUT, DELETE... but HTTP just got a new method — Would you use QUERY in your APIs?](#q-1185)
1186. [Question 1186: The question arises, how backend communicate the result to the front end?](#q-1186)
1187. [Question 1187: What happens when you call an API?](#q-1187)
1188. [Question 1188: What happens when you hit an API endpoint?](#q-1188)
1189. [Question 1189: GRPC In Simple — What is GRPC and how does it work?](#q-1189)
1190. [Question 1190: What is Idempotency in APIs and why is it important?](#q-1190)
1191. [Question 1191: Comment “pdf” for details interviews preparation guide — But what is REST?](#q-1191)
1192. [Question 1192: The C10K 10,000 Connections Problem is the challenge of building servers that can handle 10,000+ concurrent...](#q-1192)
1193. [Question 1193: When Should You Introduce API v2 and How Do You Migrate Safely?](#q-1193)
1194. [Question 1194: Most developers know REST APIs are stateless, but very few can explain WHY — Why REST APIs Are Stateless?](#q-1194)
1195. [Question 1195: Then why does YouTube buffer like it’s 2008?](#q-1195)
1196. [Question 1196: Don't you think that might be pretty slow?](#q-1196)
1197. [Question 1197: Do you use session cookies for your application?](#q-1197)
1198. [Question 1198: What's the difference between a URL and a domain name?](#q-1198)
1199. [Question 1199: Looks interesting, but can you explain exactly what GraphQL is doing for us here?](#q-1199)
1200. [Question 1200: Can you explain what's actually happening in the DNS server there?](#q-1200)
1201. [Question 1201: What is HTTP Response Codes, and how does it work?](#q-1201)
1202. [Question 1202: What protocols should I use to send data for my new multiplayer online racing game?](#q-1202)
1203. [Question 1203: Okay, so what happens when I actually open a WebSocket connection?](#q-1203)
1204. [Question 1204: Can you explain the major drawbacks to this design?](#q-1204)
1205. [Question 1205: API Security: How do you protect backend services from DDoS and rate limiting?](#q-1205)
1206. [Question 1206: System Design: Difference between WebSockets and Webhooks and when to use each?](#q-1206)
1207. [Question 1207: Payment APIs: How do you implement Idempotency to prevent duplicate charges?](#q-1207)
1208. [Question 1208: Here interviewer want to see if you can think end-to-end — How does it work and what are the key takeaways?](#q-1208)
1209. [Question 1209: Most people assume the app keeps calling the server again and again. — App → Any new price?](#q-1209)
1210. [Question 1210: What is Checks Available Servers Healthy Only , and how does it work?](#q-1210)
1211. [Question 1211: No, WhatsApp does NOT send a request for every key press. That would be crazy expensive and slow. — 🚫 Why n...](#q-1211)
1212. [Question 1212: Sets a hard limit on how many requests a user or client can make in a given time window — How does it work ...](#q-1212)
1213. [Question 1213: What is the difference between TCP and UDP, and why do video calling apps like Zoom, Google Meet and WhatsA...](#q-1213)
1214. [Question 1214: 10 people type in the same Google Doc at once, and nobody's edits get overwritten — How does it work and wh...](#q-1214)
1215. [Question 1215: gRPC is faster, yet most APIs are still REST — How does it work and what are the key takeaways?](#q-1215)
1216. [Question 1216: Non-critical work?](#q-1216)
1217. [Question 1217: Wi-Fi to mobile data mid-call. IP changes — How does it work and what are the key takeaways?](#q-1217)
1218. [Question 1218: What's the difference between RPC and gRPC?](#q-1218)
1219. [Question 1219: Design an API that survives an ENTIRE region going down." Most people stop at "add more servers" — that's n...](#q-1219)
1220. [Question 1220: 50 microservices ⚙️ — Frontend calls which one?](#q-1220)
1221. [Question 1221: Who Controls the Internet's Domain Names?](#q-1221)
1222. [Question 1222: Interviewer asks: — Where is the rider?](#q-1222)
1223. [Question 1223: What is They Are Fundamentally, and how does it work?](#q-1223)
1224. [Question 1224: How do you set Timeouts?](#q-1224)
1225. [Question 1225: How do you use the Rate Limiting Concept?](#q-1225)
1226. [Question 1226: Ever wondered what happens when an API request is sent multiple times?](#q-1226)
1227. [Question 1227: REST API vs GraphQL: Simple or Flexible?](#q-1227)
1228. [Question 1228: What is Rate Limiting per Client, and how does it work?](#q-1228)
1229. [Question 1229: How do you use a Unique Event ID?](#q-1229)
1230. [Question 1230: Migrating from REST-based Communication to gRPC Between Microservices — How does it work and what are the k...](#q-1230)
1231. [Question 1231: How would you implement distributed rate limiting across multiple API Gateway instances?](#q-1231)
1232. [Question 1232: Idempotency isn't about preventing retries—it's about making retries safe — How does it work and what are t...](#q-1232)
1233. [Question 1233: What is One routes. One balances, and how does it work?](#q-1233)
1234. [Question 1234: What is Stabilize the system immediately, and how does it work?](#q-1234)
1235. [Question 1235: What is 1 Retry only on transient failures, and how does it work?](#q-1235)
1236. [Question 1236: What is API protocols are not one-size-fits-all, and how does it work?](#q-1236)

</details>

---

<a id="q-1137" name="q-1137"></a>
### Question 1137: You only added one new field to your API response. Why does the mobile app crash?

> *Source: [Cake Port](https://www.facebook.com/reel/2601352107038030/)* · [⬆ Top](#top)

Day 155 / 365 – Backend Interview Series🚀
Q: You only added one new field to your API response. Why does the mobile app crash?
.
---
What Actually Happens?
Adding a field alone rarely crashes an app. But old app versions are still running, and they don't know your new data.
.
If any client reads the response strictly, a "harmless" change can break it.
.
---
Common Causes:
1️⃣ Strict Parsing
↳ The client rejects unknown fields (for example, Jackson with FAIL_ON_UNKNOWN_PROPERTIES, or strict schema validation).
.
2️⃣ New Enum Value
↳ The old app gets "PENDING_REVIEW" and doesn't know it, so it crashes.
.
3️⃣ Null or Missing Field
↳ The app treats the field as non-null, and the server sends null for some users.
.
4️⃣ Type Mismatch
↳ A field is a number for some users and a string for others.
.
5️⃣ Old App Versions
↳ Many users don't update for months, and the API serves them all.
.
6️⃣ It Wasn't Only an Addition
↳ A field was renamed, removed or changed along the way.
.
---
How to Fix It:
✅ Make changes additive: add fields, don't rename or remove them
✅ Clients ignore unknown fields and handle unknown enum values with a default
✅ Version breaking changes (/v2 or a version header)
✅ Add contract tests in CI (for example, Pact)
✅ Test against the oldest app version you still support
✅ Roll out gradually (canary), and watch crash rates
✅ Deprecate old fields slowly, never overnight
.
---
Production Rule:
An API change is only safe if every client version still in use can handle it.
.
---
Interview One-Liner:
"Adding a field can still break old clients through strict parsing, unknown enums or null handling. I'd keep changes backward compatible, version breaking ones, and run contract tests against supported app versions."
.
🔁 Follow backendMorphism for Day 156 / 365

---

<a id="q-1138" name="q-1138"></a>
### Question 1138: If an API works in Postman but fails in the browser, how would you troubleshoot it?

> *Source: [Cake Port](https://www.facebook.com/reel/1755257389192593/)* · [⬆ Top](#top)

Day 1 / 365 – Backend Interview Series 🚀

Q: If an API works in Postman but fails in the browser, how would you troubleshoot it?

✅ Possible Reasons:
1️⃣ CORS Issue (Most common)
Browsers block cross-origin requests, but Postman doesn’t.

2️⃣ Preflight Request (OPTIONS)
Browser sends an OPTIONS request first. If the backend doesn’t handle it, the request fails.

3️⃣ Missing Headers
Headers like Authorization or Content-Type might not be sent properly from the frontend.

4️⃣ Authentication Issue
Token or cookies may not be attached in the browser request.

5️⃣ HTTP vs HTTPS (Mixed Content)
Browsers block HTTP APIs when the frontend is running on HTTPS.

6️⃣ CSRF Protection
Backend may require a CSRF token for browser requests.

7️⃣ Cookie / SameSite Policy
Browsers enforce cookie security rules that Postman ignores.

8️⃣ Wrong API URL / Environment
Frontend might be pointing to a different environment.

🔎 How to Debug:
Open Browser DevTools → Network tab → compare request with Postman → identify differences → fix backend or frontend config.

---

<a id="q-1139" name="q-1139"></a>
### Question 1139: 💬 Which one would you choose for a new microservice—JSON or XML?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1095401516252011/)* · [⬆ Top](#top)

Because XML offers capabilities that JSON doesn't fully replace in enterprise environments.
✅ Schema validation (XSD) ensures strict data validation.
✅ Namespaces prevent naming conflicts across systems.
✅ Rich metadata with attributes and mixed content.
✅ Strong support for SOAP-based web services used in banking, insurance, and government systems.
✅ Mature tooling for document transformation (XSLT), digital signatures, and security.
Interview Tip:
Use JSON for modern REST APIs because it's lightweight and fast.
Use XML when you need strict validation, complex document structures, or compatibility with legacy enterprise systems.
💬 Which one would you choose for a new microservice—JSON or XML?

---

<a id="q-1140" name="q-1140"></a>
### Question 1140: Do you immediately blame Spring Boot?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1514584297061357/)* · [⬆ Top](#top)

🚨 Spring Boot Interview Question

Your API suddenly becomes slow...

Do you immediately blame Spring Boot? 🤔

Most developers do.

But the real culprit is usually:

✅ Slow Database Queries ✅ External API Calls ✅ Large Data Fetching ✅ Missing Cache ✅ Blocking Operations

Remember:

Slow API ≠ Slow Spring Boot 🚀

---

<a id="q-1141" name="q-1141"></a>
### Question 1141: How do you configure mobile universal links to bypass the browser?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1017689654248016/)* · [⬆ Top](#top)

Without universal link configuration files on your domain, shared links open in the mobile browser, hit a login wall, and cause users to drop off.

1. **Configure Apple Universal Links (iOS):** Host an `apple-app-site-association` JSON file at your domain root (`yourdomain.com`) specifying which URL paths should open directly in your iOS app without redirects. Apple verifies this file when the user installs the app.
2. **Configure Android App Links:** Host a Digital Asset Links JSON file (`assetlinks.json`) on your domain specifying which URLs open your Android app, and add the corresponding intent filters to your Android manifest. In **Expo** / **React Native**, the `expo-linking` package manages this configuration across both platforms using the same URLs.
3. **Handle the Web Fallback:** If a user does not have the app installed, route the link to your website displaying the content alongside a smart app-install banner. **Expo Router** supports this behavior with a single configuration so one URL works for both installed and non-installed users.

**Key Takeaway:** Pair domain-hosted AASA and Digital Asset Links files with a web fallback and smart install banner so every shared link either opens in-app or converts mobile web visitors.

---

<a id="q-1142" name="q-1142"></a>
### Question 1142: Email Deliverability Setup for Transactional Receipts

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1058668569957015/)* · [⬆ Top](#top)

**The Problem / Risk:**
When payment confirmation emails fail to reach customer inboxes (missing from primary inbox, promotions, and spam), customers see a bank charge with no receipt and assume fraud, leading to support escalations, cancellations, and chargebacks. Even when mail server logs report "delivered," that only confirms the receiving mail server accepted the message—not that it landed in a human inbox.

**Solution / Hardening Steps:**
1. **Configure SPF and DKIM records:** Set up SPF and DKIM authentication protocols on your sending domain so providers like Gmail and Outlook can verify your application is authorized to send email, rather than treating receipts like phishing attempts (which test inboxes in development often ignore).
2. **Isolate transactional and marketing domains:** Use a dedicated sending domain for transactional emails (receipts, password resets) separate from marketing newsletters. Spam complaints against marketing campaigns damage domain reputation and cause transactional emails to bounce.
3. **Monitor actual inbox placement:** Implement delivery monitoring that tracks **inbox placement rate** and **spam complaint rate**, rather than relying solely on mail server "delivered" status logs.

**Key Takeaway:**
Working emails in a development test inbox do not prove production deliverability; authentication (`SPF`/`DKIM`), domain separation, and inbox placement monitoring are required to protect payment trust.

---

<a id="q-1143" name="q-1143"></a>
### Question 1143: WHAT MOST PEOPLE DO — What happens under the hood?

> *Source: [DarpanSharma](https://www.facebook.com/reel/915358144733826/)* · [⬆ Top](#top)

❌ WHAT MOST PEOPLE DO
They “know” everything:
React ✔️
Node ✔️
SQL ✔️
Until interviewer asks:
👉 “Why?”
👉 “What happens under the hood?”
Then silence.

🧠 THE 10 CONCEPTS THA ACTUALLY MATTE

1️⃣ HTTP Request Flow
Browser → DNS → Server → Response

2️⃣ Stateless vs Stateful
How does server remember users?

3️⃣ REST API Design
Why endpoints are structured the way they are

4️⃣ Authentication vs Authorization
JWT vs session basics

5️⃣ Database Indexing
Why queries become fast or slow

6️⃣ Caching Basics
Why systems don’t hit DB every time

7️⃣ Rate Limiting
How APIs prevent abuse

8️⃣ Async vs Sync Flow
Why some tasks run in background

9️⃣ Error Handling
Retries, failures, edge cases

🔟 Scaling Basics
Vertical vs horizontal scaling

🚀 WHAT INTERVIERS ACTUALLY CHECK
Not definitions.
They check:
• can you explain simply
• do you understand trade-offs
• can you think like an engineer

🎯 REALITY
You don’t need 100 topics.
You need:
👉 clarity in fundamentals

🔥 FINAL TRUTH
If you can’t explain basics clearly...
advanced topics won’t save you.

---

<a id="q-1144" name="q-1144"></a>
### Question 1144: Your API latency suddenly jumps from 100ms to 5 seconds, but CPU and memory look normal. What would you check?

> *Source: [Cake Port](https://www.facebook.com/reel/1546344476626273/)* · [⬆ Top](#top)

Day 117 / 365 – Backend Interview Series🚀
Q: Your API latency suddenly jumps from 100ms to 5 seconds, but CPU and memory look normal. What would you check?
.
What Actually Happens?
High CPU or memory isn't the only reason an API becomes slow.
.
If latency suddenly increases while resource usage looks normal, the bottleneck may be I/O, dependencies, connection pools, or networking.
.
What Would You Check?
1️⃣ Database
Check slow queries, locks, connection-pool exhaustion, and database latency.
.
2️⃣ Downstream Services
Check whether another microservice, payment gateway, or external API is responding slowly.
.
3️⃣ Connection Pools
Check HTTP/database connection pools for exhaustion or threads waiting for available connections.
.
4️⃣ Network
Check DNS latency, network errors, packet loss, load balancer, and connection timeouts.
.
5️⃣ Thread Pool / Thread Dumps
CPU can be normal while threads are blocked waiting for I/O, locks, or connections.
.
6️⃣ Logs + Distributed Tracing
Trace a slow request end-to-end to identify exactly where the extra seconds are being spent.
.
7️⃣ Recent Changes
Check recent deployments, configuration changes, database changes, traffic patterns, or infrastructure changes.
.
---
Important Interview Point:
Low CPU + Low memory ≠ healthy application.
.
An application can be slow while its resources are mostly idle because threads may be waiting rather than computing. .
.
---
Production Rule:
Don't guess from CPU and memory alone.
.
Follow the request path:
Client → Load Balancer → API → DB/Services → Network
.
Use metrics, logs, and distributed traces to find the actual bottleneck.
.
---
Interview One-Liner:
When API latency increases but CPU and memory are normal, investigate database latency, downstream services, connection/thread pools, networking, locks, and distributed traces to locate the bottleneck.
.
🔁 Follow backendMorphism for Day 118 / 365

---

<a id="q-1145" name="q-1145"></a>
### Question 1145: Your DB query takes only 20ms and CPU usage is low. Then why is API response taking 5 seconds?

> *Source: [Cake Port](https://www.facebook.com/reel/1964877124143451/)* · [⬆ Top](#top)

Day 81 / 365 – Backend Interview Series🚀
.
Q: Your DB query takes only 20ms and CPU usage is low. Then why is API response taking 5 seconds?
.
Fast DB ≠ Fast API
Slow API doesn’t always mean DB or CPU problem.
.
What to Check First?
.
1️⃣ External API Calls
Your service may be waiting for another service.
.
Example: Order API → Payment Service → Notification Service
.
One slow dependency = whole API slow.
.
2️⃣ Thread Pool Exhaustion
CPU looks normal, but requests are waiting in queue because all threads are busy.
.
3️⃣ Connection Pool Issues
DB query is fast, but app is waiting for DB connection from pool.
.
4️⃣ Network Latency / DNS Issue
Sometimes delay is not code — it’s network or service discovery.
.
5️⃣ Blocking Calls
One synchronous call can block request for seconds.
Example: file upload, external API, Kafka sync call.
.
6️⃣Queue Backlog
Requests may wait in queue before processing starts.
Traffic spike = higher latency.
.
One slow dependency can delay entire response.
.
-----
Production Rule:
Always measure end-to-end latency.
Fast DB + Low CPU does NOT mean fast API.
.
-----
Interview One-Liner:
If DB and CPU are healthy but API is slow, check downstream services, thread pool, connection pool, network latency, and blocking calls.
.
🔁 Follow backendMorphism for Day 82 / 365

---

<a id="q-1146" name="q-1146"></a>
### Question 1146: Your API suddenly starts returning 500 in production. How do you debug it?

> *Source: [Cake Port](https://www.facebook.com/reel/1403758555131874/)* · [⬆ Top](#top)

Day 72 / 365 – Backend Interview Series🚀
Q: Your API suddenly starts returning 500 in production. How do you debug it?
.
What Actually Happens:
.
500 = Internal Server Error
Something broke inside backend.
But randomly changing code in production = biggest mistake.
.
1️⃣ Check Application Logs First
Look for:
• NullPointerException
• DB connection error
• Timeout exception
• Memory/GC issue
• Recent deployment errors
.
Most answers are already in logs.
.
2️⃣ Check Recent Changes
Ask:
→ Did new deployment happen?
→ Config changed?
→ Feature flag enabled?
→ Environment variable missing?
.
Many 500s start after deployment.
.
3️⃣ Check Dependencies
Your API may be fine.
Dependency may be failing:
• Database down/slow
• Redis unavailable
• Kafka issue
• Third-party API failure
.
One dependency failure can return 500.
.
4️⃣ Check Infrastructure Health
Look at:
• CPU spike
• Memory usage
• Disk full
• Thread pool exhaustion
• Pod/server restarts
.
Sometimes app is healthy, infra is not.
.
5️⃣ Reproduce the Exact Request
Check:
• Request payload
• Headers
• Auth token
• User-specific issue
• Edge-case input
.
Only some requests may fail.
.
-----
Production Rule:
Logs → Recent Changes → Dependencies → Infra → Reproduce
.
-----
Interview One-Liner:
To debug 500 errors in production, first check logs, recent deployments, dependencies, infra health, and reproduce failing requests before rollback.

---

<a id="q-1147" name="q-1147"></a>
### Question 1147: GET, POST, PUT, PATCH, DELETE — what’s the actual difference?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1374556254328224/)* · [⬆ Top](#top)

Maan lo hamare paas ek User hai, aur humein uske saath different operations perform karne hain.

🔹 GET → Read data
🔹 POST → Create a resource
🔹 PUT → Replace/update the resource
🔹 PATCH → Update only what changed
🔹 DELETE → Remove the resource

Simple lag raha hai? 👀

But interviews mein yahin se follow-up questions aate hain:

👉 PUT vs PATCH — what’s the real difference?
👉 What exactly is Idempotency?

Ye concepts backend development, REST APIs aur system design interviews ke liye kaafi important hain.

🔥 EP89 → PUT vs PATCH + Idempotency

🏷️ Tags

---

<a id="q-1148" name="q-1148"></a>
### Question 1148: If both distribute traffic, why do we need BOTH a Load Balancer and an API Gateway?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1605071301087129/)* · [⬆ Top](#top)

They may look similar, but they solve different problems.

🔹 Load Balancer
Its primary job is to distribute incoming traffic across multiple servers/instances so no single server gets overloaded.

Example:
1000 requests → Load Balancer → Server 1 / Server 2 / Server 3

It focuses mainly on traffic distribution, availability, health checks and scalability.

🔹 API Gateway
It sits at the entry point of your APIs and handles API-level responsibilities such as authentication, authorization, rate limiting, request routing, logging, monitoring and sometimes request transformation.

Example:
Client → API Gateway → /users → User Service
→ /orders → Order Service

🚀 So why use both?

Because they work at different layers.

Load Balancer = “Where should this traffic go?”
API Gateway = “Is this request allowed, and which API/service should handle it?”

In a microservices architecture, you may use:

Client → API Gateway → Load Balancer → Multiple Service Instances

Knowing the difference between API Gateway vs Load Balancer is a common topic for backend developer, Java, Spring Boot, microservices and system design interviews.

{API Gateway vs Load Balancer, Load Balancer, API Gateway, Microservices, System Design, Backend Development, REST API, Java Backend, Spring Boot, Software Engineer Interview, System Design Interview, Distributed Systems}

---

<a id="q-1149" name="q-1149"></a>
### Question 1149: INTERVIEWER: — what exactly is a socket then?

> *Source: [DarpanSharma](https://www.facebook.com/reel/774867612357745/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If a port already identifies an application... what exactly is a socket then?”

🧠 BEGINNER EXPLANATION
Imagine an apartment building.
The building address = IP address.
Each flat number = Port number.
Now imagine two people talking between flats.
That connection between:
Flat A (IP + Port)
and
Flat B (IP + Port)
That full connection is the socket.
Port = location inside building.
Socket = the actual communication channel.

⚙️ TECHNICAL BREAKDOWN
🔹 Port Number
• Logical communication endpoint
• Identifies a service on a machine
• Example:
80 → HTTP
443 → HTTPS
IP tells which machine.
Port tells which application.
🔹 Socket
A socket is:
IP Address + Port + Protocol
For TCP communication:
A connection is uniquely identified by:
Source IP
Source Port
Destination IP
Destination Port
That full 4-tuple = one socket connection.
This is why:
Multiple users can connect to same server port (like 443)
without conflict.
Each gets a unique socket.

🚀 SYSTEM LEVEL INSIGHT
Port is just a number.
Socket is an OS-level abstraction that:
• Represents an endpoint
• Manages buffers
• Handles send/receive
• Maintains connection state
When you open a browser tab:
It creates a socket.
Not just “connects to a port.”
That’s why networking works at scale.

🎯 INTERVIEW FLEX
A port identifies a specific service on a host, while a socket represents a network communication endpoint defined by IP address, port, and protocol.
In TCP, each connection is uniquely identified by a 4-tuple of source and destination IPs and ports.

🔥 FINAL TRUTH
Port tells where.
Socket enables communication.
They’re related.
But not the same.

Share with someone who thought port = socket.

---

<a id="q-1150" name="q-1150"></a>
### Question 1150: Why does your device have TWO IP addresses?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1440878434489810/)* · [⬆ Top](#top)

(Public vs Private IP)
Your laptop shows:
192.168.0.12
But “What’s my IP” shows:
103.45.xx.xx
Which one is real?
Both.
Let’s decode.

🧠 BEGINNER EXPLANATION
Imagine an apartment building 🏢
• Building has ONE main address
• Each flat has its own number
Public IP = Building address
Private IP = Flat number
Inside building, people use flat numbers.
Outside world only sees building address.
That’s how your network works.
🌍 PRIVATE IP (Inside Your Network)
Your router assigns private IPs like:
• 192.168.x.x
• 10.x.x.x
• 172.16.x.x
These are used only inside your home/office network.
Devices talk to each other using private IPs.
Not visible on the internet.

🌐 PUBLIC IP (Internet Facing)
Your ISP gives your router ONE public IP.
When your device requests a website:
Device → Router → Internet
Router replaces private IP with public IP.
This process is called:
🔁 NAT (Network Address Translation)
Websites only see your public IP.

⚙️ WHY THIS SYSTEM EXISTS
Because:
IPv4 addresses are limited (~4.3 billion).
If every device had a public IP,
We’d run out instantly.
So routers reuse private IP ranges inside homes.
One public IP can serve 10–50 devices.

🔐 TECHNICAL FLOW
1️⃣ Your device sends request (private IP)
2️⃣ Router changes source IP to public IP
3️⃣ Website responds to public IP
4️⃣ Router maps response back to correct private IP
Router keeps a translation table.
That’s how responses reach the right device.

🎯 INTERVIEW FLEX LINE
Private IP addresses are used within local networks, while NAT translates them into a single public IP address for internet communication, conserving global IPv4 space.

🔥 FINAL TRUTH
You don’t have two identities.
You have:
🏠 Internal identity (Private IP)
🌍 External identity (Public IP)
Router acts like receptionist managing all traffic.
Invisible. But critical.

📤 Share with someone who thinks IP is just “a number”
Now you know why your IP looks different inside and outside.

---

<a id="q-1151" name="q-1151"></a>
### Question 1151: Why do we have BOTH PUT and PATCH in REST APIs?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1532833104854245/)* · [⬆ Top](#top)

Imagine HR already has your resume.

You only changed your city from Mumbai to Pune.

Would you send the entire resume again?

Or just tell them what changed?

That's exactly the difference between PUT and PATCH.

✅ PUT → Replace the resource

✅ PATCH → Modify only the changed part

Fun Fact 👉

The word PATCH comes from the idea of applying a small patch or fix to something that already exists.

Just like patching a hole in your jeans 👖

You don't replace the entire jeans.

You only fix the damaged part.

And that's exactly what PATCH does in REST APIs.

If you're updating only one field, which one would you choose?

PUT or PATCH?

---

<a id="q-1152" name="q-1152"></a>
### Question 1152: As an Engineering Leader, how would you allow the API to evolve without disrupting existing consumers?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/39654088407522715/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your organization has a critical API used by multiple products. One team wants to make a breaking change to the API, but five other teams already depend on the existing contract.

As an Engineering Leader, how would you allow the API to evolve without disrupting existing consumers?

💡 Answer

I would avoid making a breaking change immediately. The goal is to create backward-compatible evolution.

1️⃣ Understand consumer dependencies

Identify all consumers, their usage, and their migration timelines.

2️⃣ Introduce a compatible contract

Prefer additive changes such as new fields or optional parameters rather than changing the meaning of existing fields.

**Flow:** `Existing Consumers → API v1 ───────────→ Continue Working`

**Flow:** `New Consumers → API v2 ───────────→ New Contract`

3️⃣ Define a migration strategy

Give consumers a clear migration window, provide documentation, testing environments, and a deprecation timeline.

4️⃣ Automate contract validation

Use API/consumer contract testing in CI/CD so incompatible changes are detected before production.

🎯 Leadership Insight

A strong engineering leader doesn’t simply say:

“Create API v2.”

The real challenge is managing compatibility, consumer migration, ownership, and long-term API governance.

👉 Key concept:
Backward Compatibility → Contract Testing → Versioning → Controlled Deprecation

---

<a id="q-1153" name="q-1153"></a>
### Question 1153: Fixing Insecure CORS Configurations: Wildcards, Credentials, and Origin Reflection

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1741377447130726/)* · [⬆ Top](#top)

**The Problem / Risk:**
Misconfigured CORS headers allow arbitrary third-party websites to make authenticated cross-origin requests using a user's browser cookies and read sensitive API responses. Common dangerous patterns include setting `Access-Control-Allow-Origin: *`, pairing a wildcard origin with `Access-Control-Allow-Credentials: true`, or blindly reflecting the incoming `Origin` header without validation (which behaves like a wildcard while evading naive wildcard checks).

**Hardening Steps:**
1. **Use an Explicit Allowlist:** Replace `Access-Control-Allow-Origin: *` with an explicit allowlist of your own trusted domains.
2. **Protect Credentialed Requests:** Never combine a wildcard origin with `Access-Control-Allow-Credentials: true`; only enable credentials when the request's `Origin` header matches your allowlist.
3. **Validate Before Reflecting `Origin`:** Always check the `Origin` header against a hardcoded allowlist before echoing it back in `Access-Control-Allow-Origin`.

**Key Takeaway:** Enforce a strict, hardcoded origin allowlist—especially when `Access-Control-Allow-Credentials` is enabled—so untrusted sites cannot read authenticated API responses.

---

<a id="q-1154" name="q-1154"></a>
### Question 1154: The real question is, who is it hiding?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/2534909840253424/)* · [⬆ Top](#top)

Forward & Reverse Proxy

[Audio Transcript]
If an interviewer asks you the difference between a forward proxy and a reverse proxy, and you say, once sits in front of the client, once sits in front of the server, they will know you just memorized it. A proxy is just a middleman. The real question is, who is it hiding? A forward proxy sits with the clients. Your office laptop goes to the internet through it. The website only sees the proxy's address, not yours. So it hides the client. Companies use it to block sites, cache pages, and log traffic. A VPN works the same way, a reverse proxy sits with the servers. To score 100 like engine X or cloud flare, it decides which server handles each request. So it hides the servers. And it does a lot more. Load balancing, SSR termination, caching, rate limiting, and blocking attacks. Here is the main point. Same middleman, different side, forward protects the client, reverse protects the server. When you open Netflix, you hit a reverse proxy, not the real servers. When your college Wi-Fi blocks YouTube, that is a forward proxy. See you in the next one.

---

<a id="q-1155" name="q-1155"></a>
### Question 1155: BEGINNER EXPLANATION — Sounds faster, right?

> *Source: [DarpanSharma](https://www.facebook.com/reel/978133251338992/)* · [⬆ Top](#top)

🧠 BEGINNER EXPLANATION
GraphQL lets you ask only what you need.
Sounds faster, right?
But behind the scenes...
Instead of 1 clean fetch,
it might trigger multiple small fetches.
Less data...
but more work.

⚙️ TECHNICAL BREAKDOWN
GraphQL resolves data using resolvers.
Each field can trigger:
👉 Separate DB/API call
Problem:
👉 N+1 Query Problem
Example:
• Fetch 10 users
• For each user → fetch posts
= 1 + 10 queries 😬
Other reasons:
• No caching by default (unlike REST)
• Complex query parsing
• Deep nested queries
• Poor resolver design

🚀 REAL PRODUCTION INSIGHT
GraphQL is powerful... but easy to misuse.
Companies like Facebook (who created GraphQL) handle this using:
👉 DataLoader (batching queries)
👉 Query depth limiting
👉 Caching layers
Because:
Flexibility without control = performance issues.

🎯 INTERVIEW FLEX
“GraphQL can suffer from N+1 queries due to resolver-level fetching.”
“REST benefits from HTTP caching, GraphQL needs explicit caching.”

🔥 FINAL TRUTH
GraphQL reduces data transfer...
not computation cost.

⚔️ CAN YOU ANSWER THIS?🏆
How would you fix N+1 query problem in GraphQL?

---

<a id="q-1156" name="q-1156"></a>
### Question 1156: You think GraphQL is always better than REST?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1021717944012958/)* · [⬆ Top](#top)

Let me know your thoughts in comments 🤔
You think GraphQL is always better than REST? Not exactly.

🧠 BEGINNER EXPLANATION

Imagine you're ordering food. 🍕

With REST, you order fixed combo meals. Sometimes you get extra items you don't need, and sometimes you need to place multiple orders.

With GraphQL, you create your own combo. You ask for exactly what you want—nothing more, nothing less.

That's why GraphQL reduces unnecessary data transfer.

---

⚙️ TECHNICAL BREAKDOWN

🔹 REST

• Multiple endpoints ("/users", "/posts", "/comments")
• Simple architecture
• Easy caching
• Easy to debug
• Can cause over-fetching or under-fetching

---

🔹 GraphQL

• Single endpoint
• Client requests only required fields
• Reduces unnecessary API calls
• Great for complex UIs and mobile apps

But...

The server now has to resolve every requested field, combine data from multiple sources, handle nested queries, authorization, and optimize performance.

That's why fewer network calls ≠ less complexity.

The complexity simply shifts from the client to the server.

---

🚀 WHEN TO USE WHAT?

✅ Choose REST when:

• APIs are simple
• Caching is important
• Teams want straightforward architecture

✅ Choose GraphQL when:

• Frontend needs flexible data
• Multiple resources are fetched together
• Mobile apps need to minimize network usage

---

🎯 INTERVIEW FLEX

REST optimizes simplicity.

GraphQL optimizes flexibility.

Neither is universally better—the right choice depends on your application's requirements.

---

🔥 FINAL TRUTH

GraphQL doesn't replace REST.

It solves a different problem.

The best engineers don't ask "Which is better?"

They ask "Which one fits this use case?"

---

⚔️ CAN YOU ANSWER THIS? 🏆

---

<a id="q-1157" name="q-1157"></a>
### Question 1157: Handling External API Rate Limits in Production

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1440021497604554/)* · [⬆ Top](#top)

**The Problem / Risk:**
- An integration with external APIs (such as OpenAI, Stripe, or Twilio) can work smoothly at low development volume (e.g., 10 requests/minute) and break on launch day when real traffic spikes (e.g., 500 requests/minute).
- Exceeding provider thresholds triggers HTTP `429` (`Too Many Requests`) errors that crash the application, or rapidly burns through a free tier or total API budget (e.g., in six hours), resulting in unexpected overcharges.
- AI-generated code often assumes every external request will succeed and omits retry, queuing, and caching logic.

**Solution / Hardening Steps:**
1. **Implement exponential backoff:** When a request hits a rate limit (`429`), wait before retrying, then wait longer on each subsequent failure.
2. **Queue non-urgent requests:** Place non-urgent operations into a request queue to smooth traffic instead of sending sudden spikes.
3. **Cache API responses:** Store and reuse responses where appropriate so the application does not repeatedly call the API for data it already has.
4. **Stress-test external dependencies:** Load-test external API integrations before launch rather than discovering rate limits in production.

**Key Takeaway:**
- Production readiness requires defensive rate-limit handling—backoff, request queuing, response caching, and dependency stress testing—before user traffic arrives.

---

<a id="q-1158" name="q-1158"></a>
### Question 1158: How often do you do this while building apps?

> *Source: [Roadside Coder](https://www.facebook.com/reel/916775827982016/)* · [⬆ Top](#top)

[Audio Transcript]
I have this my pantry page right here and to add to pantry I just have to click on this add to pantry button and we can scan our pantry items and AI will do the job and we'll add them to our pantry right. So there are basically three API calls going on over here one for fetching all of these items one for updating any of the item and one if you want to delete any item right. So let's check out the code so right here you can see for storing the items I've taken on state right here for loading as well and for error as well right same for delete same for update so so many states now let's look at the fetching logic so I am fetching my items right here so see I'm just doing set loading items to true set items error to null first and then I'm setting them to false and manually adding them right here same I'm doing for delete as well and same I'm doing for edit as well right so our logic is being repeated so many times what if we could write this logic only once and we could use it again and again in different places so that is what I've done right here I've created this use fetch hook and I have created three states right here data loading and error I have get this function over here which is setting the loading to true and error to null and then we are fetching it right here and then in the end returning data loading and error so let's look at the updated code now now all we have to do is we have to import this use fetch hook and provide it with the server action and it will provide it with loading data and function right same for delete item same for update item and this will even provide us with the error as well right so it has made our life so much easier and if you want to learn more such good practices I've recently uploaded this air SP platform tutorial where we'll build this whole app in react JS so count below recipe and I will send you the link to this complete tutorial.

---

<a id="q-1159" name="q-1159"></a>
### Question 1159: Interq question, what if an API takes 30 seconds to respond?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/3653430584831002/)* · [⬆ Top](#top)

Interview Question #1

[Audio Transcript]
Interq question, what if an API takes 30 seconds to respond? Most people say just increase the timeout, that is the wrong answer. For 30 seconds, the user stays at his spinner and your server holds a thread and a connection the whole time. Think of a dry cleaner. You do not wait at the counter, you get a ticket and come back later. So the API accepts the request and replies at once with two or two accepted and a job ID. The slow work goes into a queue and a background worker picks it up. The plan keeps pulling the job status or the server calls a web hook when it is done. For live screens, you can push progress over web sockets or servers and events and always set timeouts on calls to other services so a single slow service cannot freeze everything. The plate of more moving paths, you need job storage, retreats and status tracking, real example. Video uploads and report exports work exactly like this. So the answer is never plug the user, return a job, ID fast, do the work in the background and notify when it is done. Save this for your next interview.

---

<a id="q-1160" name="q-1160"></a>
### Question 1160: Hardening API Contracts with HMAC Signing, Versioning, and Sunset Policies

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/908011369035276/)* · [⬆ Top](#top)

**The Problem / Risk:**
APIs without request verification, versioning, or retirement policies leave mutating endpoints open to forged or tampered payloads and turn routine schema updates into breaking production incidents for consumers.

**Solution / Hardening Steps:**
1. **Sign Every Mutating Request:** Require an HMAC hash signature of the request body (signed with a shared secret) on all `POST`, `PUT`, `PATCH`, and `DELETE` endpoints, and enforce middleware that rejects unsigned or tampered requests before processing.
2. **Implement API Versioning from Day One:** Use path-based versioning (e.g., `/v1` vs. `/v2`) and a version negotiation strategy so existing integrations stay stable while breaking schema changes roll out on consumers' schedules.
3. **Enforce Deprecation with `Sunset` Headers:** Return a `Sunset` header with the scheduled retirement date on deprecated endpoints, monitor remaining traffic to those routes, and remove an endpoint only after tracked usage drops to zero.

**Key Takeaway:**
Treat your API as an enforceable contract using HMAC request verification, explicit versioning, and monitored `Sunset` deprecation headers.

---

<a id="q-1161" name="q-1161"></a>
### Question 1161: INTERVIEWER: — What’s causing the delay?

> *Source: [DarpanSharma](https://www.facebook.com/reel/908260768624541/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“Your API responds in 80ms in the US but 800ms in Asia.
Same backend. What’s causing the delay?”

🧠 BEGINNER EXPLANATION
Imagine ordering food from a restaurant.
If the restaurant is next door, your food arrives quickly.
But if the same food is delivered from another country, it obviously takes longer.
Your API works the same way.
Even though the code is identical, the physical distance between user and server matters.

⚙️ TECHNICAL BREAKDOWN
When a user sends a request:

User → Internet → Server → Response
For US users:

Short network distance
≈ lower latency
For Asian users:

Longer network path
more routers
higher latency
Even at the speed of light, data traveling across continents can easily add hundreds of milliseconds.

🚀 SYSTEM LEVEL INSIGHT
Large platforms fix this using geo-distributed infrastructure:
• CDNs to serve content from nearby servers
• multi-region deployments
• edge servers close to users
• regional load balancing
Instead of one server handling the world, requests are served from the nearest region.

🎯 INTERVIEW FLEX
Global latency differences are primarily caused by network distance. Systems solve this with geographically distributed servers, CDNs, and multi-region deployments.

🔥 FINAL TRUTH
Your backend code may be identical.
But the speed of physics isn’t.
Distance on the internet still matters.

---

<a id="q-1162" name="q-1162"></a>
### Question 1162: How do you scale WebSockets when the number of users keeps increasing?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2128064194410731/)* · [⬆ Top](#top)

A single WebSocket server has limited CPU, memory, and network capacity. As users increase, we can add multiple WebSocket servers using horizontal scaling.

But this creates a new problem. 👀

Imagine:

User A → WebSocket Server 1
User B → WebSocket Server 2

If User A wants to send a message to User B:

👉 How does Server 1 know where User B is connected?
👉 How does Server 1 communicate with Server 2?
👉 How do multiple WebSocket servers share messages?

This is the real challenge of scaling WebSockets.

In the next episode, we'll see how Redis Pub/Sub can help solve this server-to-server communication problem.

🔥 EP94 — Scaling WebSockets

📚 Topics Covered
WebSocket scaling
Horizontal scaling
Multiple WebSocket servers
WebSocket architecture
Real-time communication
Server-to-server communication
Distributed systems
Scalable backend architecture
Redis Pub/Sub teaser

---

<a id="q-1163" name="q-1163"></a>
### Question 1163: How does a VPN “change” your IP address without touching your router?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1106427671597539/)* · [⬆ Top](#top)

Your ISP gave you an IP.
So how does one app suddenly make you look like you’re in Germany?
Let’s break the illusion.
🧠 BEGINNER EXPLANATION
Without VPN:
You → ISP → Internet → Website
Website sees:
👉 Your real public IP
Now with VPN:
You → Encrypted Tunnel → VPN Server → Internet → Website
Website now sees:
👉 VPN server’s IP
Not yours.
VPN doesn’t change your IP.
It changes who is talking to the internet.

🌍 REAL-LIFE ANALOGY
Imagine sending a letter.
Without VPN:
You send directly from your home address.
With VPN:
You send it to a friend in Germany.
Your friend mails it from Germany.
Receiver sees Germany address.
That’s exactly what happens.

⚙️ TECHNICAL EXPLANATION
When VPN is ON:
1️⃣ Your device creates an encrypted tunnel to VPN server
2️⃣ All your traffic goes inside this tunnel
3️⃣ VPN server forwards traffic to websites
4️⃣ Responses return to VPN
5️⃣ VPN sends them back to you
From internet’s perspective:
Request originates from VPN server IP.
Not your ISP IP.

🔐 WHY THIS WORKS
Because websites only see:
• Source IP of incoming request
• Not your physical location
VPN acts as a proxy layer.
But encrypted.

⚠️ IMPORTANT TRUTH
VPN:
✅ Hides your IP from websites
✅ Encrypts traffic from ISP
But:
❌ Doesn’t make you anonymous to VPN provider
❌ Doesn’t hide you from logged-in accounts
VPN shifts trust from ISP → VPN company.

🎯 INTERVIEW FLEX LINE
A VPN creates an encrypted tunnel between the client and a remote server, routing traffic through that server so external systems see the VPN’s public IP instead of the user’s original IP.

🔥 FINAL TRUTH
VPN doesn’t “change” your IP.
It changes the path your traffic takes.
You’re not invisible.
You’re rerouted.

---

<a id="q-1164" name="q-1164"></a>
### Question 1164: How does API Gateway work internally?

> *Source: [Cake Port](https://www.facebook.com/reel/1230501168970719/)* · [⬆ Top](#top)

Day 54 / 365 – Backend Interview🚀
Q: How does API Gateway work internally?
.
👉Most developers thinks:
“Frontend directly calls all microservices”🤔
.
💀 Then frontend must handle:
✔ Service discovery
✔ Authentication
✔ Rate limiting
✔ Retries
✔ Load balancing
✔ 20 different APIs 💀
.
👉Real systems use an API Gateway as a single entry point ✅
----
🔁 What Actually Happens
Frontend/App
→ API Gateway
→ Auth Service
→ Payment Service
→ Order Service
→ Notification Service
.
👉Client talks to ONE gateway
👉Gateway handles everything behind the scenes 🔥
.
----
⚡ What API Gateway Actually Does
1️⃣ Request Routing 📦
👉Routes request to correct microservice
.
/api/orders → order-service
/api/payments → payment-service
.
2️⃣ Authentication 🔐
👉Validate JWT/API tokens centrally
👉Services don’t repeat auth logic
.
3️⃣ Rate Limiting 🚦
👉Prevent abuse/spam
✔ Example: 100 requests/minute
.
4️⃣ Load Balancing ⚖️
👉Distributes traffic across service instances
✔ Prevents overload
.
5️⃣ Request Aggregation 🔄
👉Gateway can combine responses from multiple services into ONE response
.
6️⃣ Retry + Circuit Breaker 🔥
👉Failed service?
✔ Retry temporary failures
✔ Stop flooding unhealthy services
.
----
📍 Internal Kubernetes Flow
.
Client
→ Ingress/API Gateway
→ Kubernetes Service
→ Pod
.
👉Gateway usually integrates with:
✔Service discovery
✔DNS
✔Load balancers
✔Observability systems
.
----
⚠️ Production Challenge
.
👉API Gateway becomes CRITICAL infrastructure 💀
👉If gateway fails → entire system inaccessible
.
✅ Real systems use:
✔Multiple gateway replicas
✔Auto-scaling
✔Health checks
✔Distributed deployments
.
----
🔥 Popular API Gateways
✔Kong
✔NGINX
✔Spring Cloud Gateway
✔AWS API Gateway
✔Envoy
.
----
⚠️ Senior Insight
👉API Gateway is NOT just routing
👉It centralizes cross-cutting concerns 🔥
.
✔Security
✔Monitoring
✔Logging
✔Rate limiting
✔Traffic control
.
👉Without gateway → duplicated logic everywhere 💀
.
----
🎯 Key Point
Client→API Gateway→Microservices
.
👉Gat

---

<a id="q-1165" name="q-1165"></a>
### Question 1165: Then THIS finally made APIs click in my brain — still confused?

> *Source: [DarpanSharma](https://www.facebook.com/reel/2247886089362032/)* · [⬆ Top](#top)

😵‍💫 Watched 10 API videos... still confused? Same.
Then THIS finally made APIs click in my brain 👇👇

🚪 API = A DOOR BETWEEN APPS
Your app doesn’t directly talk to databases or servers.
It knocks on a door (API), asks politely, and waits for a reply.

📨 REQUEST → PROCESS → RESPONSE
You send data (request).
Server does the work.
Server sends back result (response).
That’s the full API life cycle. Simple.

🧠 APIS ARE CONTRACTS, NOT CODE
API doesn’t care how backend is written.
It only cares about format: what you send and what you get back.

⚡ WHY APIS EXIST
So mobile apps, websites, payment gateways, and servers
can talk without breaking each other.

🎯 THE REAL MISTAKE
People try to memorize API types first.
Instead, understand the flow first.
REST, GraphQL, WebSockets = just different communication styles.

🔥 Once you get this mental model...
Every API tutorial suddenly feels easy.

🧠 Share with someone stuck on “What is API?”

⚡ You might not see this again. Save it.

---

<a id="q-1166" name="q-1166"></a>
### Question 1166: So we don't have to check it again and again, right?

> *Source: [Roadside Coder](https://www.facebook.com/reel/2488441338233364/)* · [⬆ Top](#top)

Most developers use Express middleware...

But very few actually understand what happens before their route gets called 👀

Authentication, logging, validation, error handling—middleware powers almost every real-world Express application.

Once you understand this concept, Node.js suddenly makes a lot more sense.

[Audio Transcript]
Whenever we make a request inside of our URL, it goes through that particular middleware before providing us with response. And it looks something like this. So app.use and we can perform a particular action in between. Let me show you how. So right here, right after this, actually, I'm going to say app.use express dot json. Now this will allow me to return the middleware that only parses json and only looks at the request where the content type matches the json type. So we don't have to check it again and again, right? And let's get another middleware app.use and take all back right here with request response and something new called next, so that we can allow it to go to the next step. I'll simply console log request dot method right here and request or URL. And I'm going to call this next over here right moves forward. OK, let's try to refresh this and let's go back to our terminal. And you will see, instead of our terminal, we have the request dot method to be get and request or URL to be slash applications.

---

<a id="q-1167" name="q-1167"></a>
### Question 1167: How does Instagram update feed without refresh?

> *Source: [Cake Port](https://www.facebook.com/reel/1622329675684475/)* · [⬆ Top](#top)

Day 25 / 365 – Backend Interview 🚀

Q: How does Instagram update feed without refresh?
👉 You’re scrolling...
👉 New posts appear instantly

🤯 No refresh... still updates
.
.
❌ What most people think
👉 App hits server every second ❌

💀 That would:
• Overload servers
• Drain battery
• Waste bandwidth

👉 That’s Polling (naive approach)
.
.
✅ How it actually works
👉 Instagram uses a combination of techniques:

📄 1️⃣ Cursor-Based Pagination
👉 Feed loads in chunks
• Client → “give posts after ID: 9823”
• Server → returns next set

✔ No duplicate data
✔ Works even if new posts are added
❌ Offset pagination breaks → cursor fixes it
.

📡 2️⃣ Real-Time Updates
👉 Instead of constant requests:
• WebSocket → instant 2-way updates
• SSE (Server-Sent Events) → server pushes updates

✔ Used for notifications, feed updates
.

⚡ 3️⃣ Pre-computed Feed (Real Secret)
👉 Feed is NOT generated on request

👉 When someone posts:
• Their post is pushed to followers’ feed
• Feed is already stored (Redis/DB)

👉 App just reads it

✔ Ultra-fast loading
✔ Scales to millions of users
👉 This is called Fan-out on Write
.

🧠 4️⃣ Smart Caching
👉 Feed data is cached
• Only new posts (delta) fetched
• Old data reused

✔ Fewer API calls
✔ Faster UI
.

⚙️ 5️⃣ Event-Driven System
👉 Behind the scenes:
• Kafka handles events
• Services update feed asynchronously

✔ Decoupled + scalable
.
.
⚠️ Senior Insight
👉 Real system = combination of:
• Cursor pagination
• SSE / WebSocket
• Fan-out (write/read)
• Redis caching
• Kafka events

👉 Hybrid approach:
• Normal users → Fan-out on Write
• Celebrities → Fan-out on Read
👉 This is how Instagram scales 🔥
.
.
🎯 Key Point
👉 Don’t reload everything
→ Pre-compute → push only new data → cache aggressively
.
.
💡 Think like this
👉 Newspaper delivery 🗞️
❌ Check shop every minute
✅ Newspaper already delivered
👉 Feed is pre-built for you

🔁 Share with your developer friends
🚀 Follow backendmorphism for Day 26 / 365

---

<a id="q-1168" name="q-1168"></a>
### Question 1168: How would you debug a slow API in production?

> *Source: [Cake Port](https://www.facebook.com/reel/26309156412036684/)* · [⬆ Top](#top)

Day 21 / 365 – Backend Interview 🚀
Q: How would you debug a slow API in production?
👉 Many developers do this:
“Just restart the server” ❌
💀 That’s not debugging — that’s hiding the problem
(Same issue again at 2AM on-call...)

---
✅ Step 1: Check Metrics First (Never guess)
👉 Open monitoring tools before touching anything
• Response time ⏱️
• Throughput 📊
• Error rate ❌
• Latency spikes 📈

☕ Tools:
Actuator + Micrometer → Prometheus → Grafana
Or: New Relic / Datadog
👉 Ask:
Always slow OR only under load?

---
✅ Step 2: Isolate the Bottleneck
👉 Break API into layers:
• DB query slow? 🐢
• External API delay? 🌐
• Heavy computation? ⚙️
• Cache miss (Redis not used)?

👉 Use tracing:
Zipkin / Sleuth → find exact delay point

---
✅ Step 3: Database Analysis (Most common)
• Slow queries → check execution plan
• Missing indexes → full table scan 💀
• N+1 queries → multiple DB hits

👉 Fix: optimize queries + add indexes

---
✅ Step 4: Check Caching Layer
👉 Is cache working?
• Redis hit or miss?
• Every request going to DB?

✔ Cold cache after restart → DB spike
👉 Add caching for frequently used data

---
✅ Step 5: External Dependencies
👉 Check third-party calls:
• Payment APIs
• External services

✔ One slow dependency = whole API slow
👉 Add:
• Timeouts
• Circuit Breaker (Day 13 🔁)

---
✅ Step 6: Infrastructure Check
• High CPU / Memory 💀
• Thread pool exhausted
• DB connection pool full
• JVM GC pauses

👉 Scale horizontally if needed

---
✅ Step 7: Fix + Verify Under Load
👉 Apply fix:
• Add caching ⚡
• Optimize queries
• Async processing
• Scaling

⚠️ Always test under real load (concurrent users)

---
⚠️ Senior Insight
👉 Don’t guess → measure first
👉 Debugging flow:
Observe → Identify → Fix → Verify under load
👉 Fix that works for 10 users
may fail again at 10,000 💀

---
🎯 Key Point
👉 Never fix symptoms → fix root cause

---
💡 Think like this
👉 Doctor doesn’t give medicine blindly 🏥
→ Diagnose → find cause → treat
👉 Same with debugging

---
🔁 Share with your developer friends
🚀 Follow backendmorphism for Day 22 / 365

---

<a id="q-1169" name="q-1169"></a>
### Question 1169: Webhooks Explained: Flow & Production Best Practices

> *Source: [The SeniorDev Diaries](https://www.facebook.com/reel/1147769740986837/)* · [⬆ Top](#top)

- **Reverse API Concept:** An HTTP callback where the provider calls your URL as soon as an event occurs (e.g., a payment succeeding on Stripe), replacing wasteful polling ("Done yet?").
- **4-Step Workflow:** (1) Give the provider your URL -> (2) An event happens -> (3) Provider sends a `POST` request with a JSON event payload -> (4) Your server responds `200 OK`.
- **Reply Fast, Process in Background:** Never run heavy work inside the request handler—save the event to a queue, return `200 OK` immediately (slow replies look like failures), and process asynchronously.
- **Verify Signatures:** Anyone can `POST` to your URL, so verify authenticity by recomputing the payload signature with the shared secret and rejecting mismatches.
- **Handle Retries Idempotently:** Providers retry failed deliveries with backoff (sometimes for days), so expect duplicates—store the event ID and skip repeats.

---

<a id="q-1170" name="q-1170"></a>
### Question 1170: Ever wondered how WebSockets actually work behind the scenes?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1597577681822738/)* · [⬆ Top](#top)

In this episode, we break down the WebSocket connection step by step:

🔹 How a WebSocket connection starts with HTTP
🔹 What an HTTP Upgrade request is
🔹 What 101 Switching Protocols means
🔹 How the connection becomes persistent
🔹 How client and server communicate in both directions
🔹 Why WebSockets are used for real-time communication

WebSockets are commonly used in chat applications, live notifications, online gaming, real-time updates, collaborative applications, and other real-time systems.

This is an important concept for System Design interviews, Backend Engineering, Distributed Systems, and Software Architecture.

💡 Key takeaway:
HTTP → Upgrade Request → 101 Switching Protocols → Persistent WebSocket Connection

🚀 Next episode: How do we scale WebSockets for thousands or millions of connections?

Keywords: WebSockets, WebSocket connection, WebSocket explained, how WebSockets work, HTTP Upgrade, 101 Switching Protocols, WebSocket handshake, persistent connection, real-time communication, real-time applications, WebSocket architecture, backend engineering, system design, system design interview, distributed systems, software architecture, scalable systems, backend development.

---

<a id="q-1171" name="q-1171"></a>
### Question 1171: Cache-Control: no-cache vs. no-store Explained

> *Source: [The SeniorDev Diaries](https://www.facebook.com/reel/1927084858700542/)* · [⬆ Top](#top)

- **What `Cache-Control: no-cache` Actually Does:** It *does* store the file in disk cache, but requires the browser to validate it with the server (e.g., via `ETag`) before using it—if unchanged, the server returns `304 Not Modified` and it loads instantly from disk.
- **What `Cache-Control: no-store` Does:** Leaves zero trace in disk or memory cache, forcing the browser to re-download the full payload from scratch on every request.
- **Rule of Thumb:** Use `no-cache` for HTML and app manifests so users get fresh updates without wasting bandwidth, and reserve `no-store` for sensitive data like banking pages.

---

<a id="q-1172" name="q-1172"></a>
### Question 1172: HTTP vs HTTPS — Why Do We Need HTTPS?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1455269169372636/)* · [⬆ Top](#top)

Jab tum kisi website pe login karte ho, username aur password server ko bhejte ho...

But what if that data travels as plain text? 😨

That’s where HTTPS comes in.

HTTP mein data encrypted nahi hota.
HTTPS mein TLS browser aur server ke beech data ko encrypt karta hai. 🔒

HTTP → Unencrypted ❌
HTTPS → Encrypted 🔐

And remember:

HTTPS = HTTP + TLS

But the real question is...
TLS actually kaam kaise karta hai? 👀

👉 Next: TLS Handshake — EP86

---

<a id="q-1173" name="q-1173"></a>
### Question 1173: How do you add SaaS billing using Stripe Checkout and Billing Portal?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/802956196234616/)* · [⬆ Top](#top)

Instead of spending months building custom billing infrastructure, you can monetize immediately with three Stripe steps:

1. **Pick One Pricing Model to Start:** Decide whether to charge a flat monthly fee, per API call, or by total user usage. **Stripe** supports all three, and you can adjust your pricing model later once payments are live.
2. **Use Hosted Stripe Checkout:** Avoid building custom payment forms and taking on PCI compliance burden. **Stripe Checkout** provides a hosted payment flow supporting credit cards, Apple Pay, Google Pay, and receipts—redirect the user to a Stripe link, unlock access upon payment, and ship without custom card-handling code.
3. **Use Stripe's Hosted Billing Portal:** Handle all post-sale subscription management (updating credit cards, switching plans, canceling subscriptions, and downloading invoices) via a single hosted **Billing Portal** link with zero custom billing UI code.

**Key Takeaway:** Combine a clear initial pricing decision with hosted Stripe Checkout and Billing Portal to ship compliant SaaS billing without writing custom payment or subscription-management systems.

---

<a id="q-1174" name="q-1174"></a>
### Question 1174: Simple examples se samjho: — Is PATCH idempotent?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1466714035292082/)* · [⬆ Top](#top)

“Is PATCH idempotent?” — Interviewer ne candidate se poocha, aur yahin par bahut saare developers confuse ho jaate hain. 👀

Simple examples se samjho:

✅ PATCH → name = Sushil → Idempotent
❌ PATCH → balance + ₹100 → Not Idempotent

So the real answer is:

PATCH can be idempotent — it depends on the operation.

A small concept, but a very common API Design & Backend interview question.

---

<a id="q-1175" name="q-1175"></a>
### Question 1175: What happens when thousands of requests hit your backend server?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1048392674893368/)* · [⬆ Top](#top)

Your network has a limit on how much data it can transfer per second. That's where **Bandwidth** comes in!

💡 In this reel, you'll learn:
✅ What bandwidth means
✅ How to measure it in Mbps and Gbps
✅ What 1 Gbps bandwidth actually means

---

<a id="q-1176" name="q-1176"></a>
### Question 1176: How would you design the system to prevent this?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1116248050823004/)* · [⬆ Top](#top)

🤖 AI INTERVIEW CHALLENGE

🚨 PRODUCTION SCENARIO

Your AI Agent can initiate payments.

A customer asks:

“Pay my electricity bill.”

The Agent calls:

make_payment()

The API times out.

The Agent assumes the payment failed and retries.

But the first payment actually succeeded.

💥 Customer is charged TWICE.

How would you design the system to prevent this?

✅ ANSWER:

1️⃣ Use idempotency keys

Generate a unique key for the payment request.

If the same request is retried, the payment service returns the existing result instead of creating another payment.

2️⃣ Never assume timeout = failure

A timeout means:

“Unknown outcome.”

The payment may already have succeeded.

3️⃣ Check payment status before retrying

Query the payment service using the transaction/idempotency key.

4️⃣ Make the backend responsible for payment safety

Don’t depend on the LLM or Agent to prevent duplicates.

5️⃣ Use controlled retry policies

Retries should be limited and designed specifically for the failure mode.

6️⃣ Maintain an audit trail

Track:

User request → Agent → Payment ID → API calls → Final status

🎯 INTERVIEW TIP:

For financial operations, remember:

Exactly-once business effect > exactly-once API call

Network failures can make retries unavoidable.

Your architecture must make retries safe.

💬 INTERVIEW CHALLENGE:

Payment API returns:

HTTP 504 Timeout

But you don’t know whether the payment succeeded.

Should the Agent immediately retry?

👇 YES or NO — and what should happen FIRST?

---

<a id="q-1177" name="q-1177"></a>
### Question 1177: Securing Webhooks with Idempotency Keys and a 24-Hour Replay Window

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1447442433949692/)* · [⬆ Top](#top)

**The Problem / Risk:**
Webhook providers such as Clerk, Resend, and GitHub automatically retry deliveries on network timeouts, slow responses, or infrastructure hiccups. Even when every webhook signature is valid, processing a retried event as new causes duplicate credit card charges, duplicate user provisioning, and duplicate emails.

**Solution / Hardening Steps:**
1. **Store the event ID before processing:** Check the incoming event ID against your database first. If it already exists, return a success response and do nothing. If it does not exist, store the ID *before* running handler logic so a mid-process crash prevents duplicate execution on retry.
2. **Enforce a 24-hour replay window:** Compare the event's creation timestamp against a 24-hour threshold and reject anything older. This prevents unbounded event-ID storage growth and blocks attackers from replaying captured webhooks months later with a valid signature.
3. **Return success for duplicate deliveries:** Always respond with a success status when a duplicate event arrives; returning an error causes the provider to keep retrying.

**Key Takeaway:**
Signature verification proves who sent the webhook; idempotency and replay checks prove you only acted on it once.

---

<a id="q-1178" name="q-1178"></a>
### Question 1178: Preventing Breaking API Changes with Contracts, Versioning, and Changelogs

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2083195185875176/)* · [⬆ Top](#top)

**The Problem / Risk:**
Renaming or altering an API field without a schema contract, versioning, or changelog breaks frontend clients and third-party integrations unexpectedly.

**Solution / Best Practices:**
1. **Define the API contract explicitly:** Document every endpoint's shape—what it accepts, what it returns, and what it rejects. Write the specification, share it, and enforce it so integrations do not depend on tribal knowledge.
2. **Version from day one:** Start explicitly at `v1` rather than shipping an unversioned or implied API. When a response shape changes, introduce a new version so existing `v1` clients continue working.
3. **Publish a changelog:** Announce changes before shipping them, including deprecation warnings, migration guides, and timelines so consumers can adapt safely.

**Key Takeaway:**
Treat your API as a product—explicit contracts, day-one versioning, and advance changelogs prevent breaking changes for downstream consumers.

---

<a id="q-1179" name="q-1179"></a>
### Question 1179: Sabko lagta hai HTTP methods easy hain... — Backend strong banana hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1214566467315306/)* · [⬆ Top](#top)

Sabko lagta hai HTTP methods easy hain...
par production mein sabse zyada bugs yahin se aate hain 💀

GET galat use kiya → data change ❌
POST retry kiya → duplicate users 😳

Backend strong banana hai?
Toh ye basics ignore mat karo 🚀

---

<a id="q-1180" name="q-1180"></a>
### Question 1180: Microservices ke beech communication ke liye REST ya gRPC?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2409156072948934/)* · [⬆ Top](#top)

EP 97 — REST vs gRPC

Microservices ke beech communication ke liye REST ya gRPC? 🤔

Interview mein sirf “gRPC faster hai” bolna enough nahi hai.

gRPC generally internal microservices ke liye strong choice hai because of:
⚡ HTTP/2 + Protobuf
🔒 Strongly typed contracts
🔄 Streaming support

But REST bhi wrong choice nahi hai — simple systems aur existing REST infrastructure mein it can work perfectly fine.

The real System Design answer?
👉 Understand the trade-offs, not just the technology.

Aap interviewer hote, toh candidate ke answer mein kya add karte?

Keywords: REST vs gRPC, gRPC, REST API, Microservices, System Design, Backend Engineering, Distributed Systems, Software Architecture, System Design Interview

---

<a id="q-1181" name="q-1181"></a>
### Question 1181: Post-Checkout Payment Engineering: Webhooks and Idempotency

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/995612113477088/)* · [⬆ Top](#top)

**The Problem / Risk:**
A payment gateway like Stripe handles checkout, PCI compliance, tokenization, and encryption—but your system is responsible for everything after the charge. Trusting unverified webhooks, processing duplicate deliveries, or failing to trigger downstream business updates leads to fraud, double charges, and broken accounts.

**Hardening & Workflow Steps:**
1. **Trust the Verified Event, Not the Click:** Payment confirmation arrives via webhooks. Always verify the webhook source and validate its cryptographic signature before acting.
2. **Enforce Idempotency:** Network hiccups, timeouts, and retries cause webhooks to fire more than once. Enforce idempotency as a strict policy so one event triggers one action every time—preventing double charges or duplicate fulfillment.
3. **Drive the Full Business Workflow:** A cleared charge should trigger the entire downstream chain: mark the invoice paid, activate the subscription, grant tenant access, send the receipt, and update your CRM.

**Key Takeaway:** Never trust frontend clicks as payment proof—cryptographically verify webhooks, process them idempotently, and execute the full post-payment business workflow.

---

<a id="q-1182" name="q-1182"></a>
### Question 1182: Server-Sent Events SSE Explained: Flow, Reconnects & vs. WebSockets

> *Source: [The SeniorDev Diaries](https://www.facebook.com/reel/1161592546218394/)* · [⬆ Top](#top)

- **What SSE Is:** A one-way server-to-browser push stream over plain HTTP—the browser sends one `GET` request via `EventSource` (`Content-Type: text/event-stream`), and the server keeps the connection open to push events immediately instead of wasteful polling.
- **Event Format:** The server sends `id`, `event`, and `data` fields separated by a blank line, which the app handles as `message` or named events.
- **Built-In Reconnect & Replay:** If the connection drops, the browser automatically reconnects and sends the `Last-Event-ID` it saw so the server can replay missed events.
- **Real-World Example:** LLM token streaming (such as ChatGPT), where each answer chunk arrives as a separate event in an `event-stream` response.
- **SSE vs. WebSockets vs. Long Polling:** Use **SSE** for one-way streams (notifications, live dashboards, progress bars, LLM streaming); use **WebSockets** for two-way communication (chat, games, live editing); **long polling** is the older fallback.

---

<a id="q-1183" name="q-1183"></a>
### Question 1183: Should startups use API Gateway from Day 1?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1533056415039480/)* · [⬆ Top](#top)

Without an API Gateway, microservices become messy fast 👇

👉 One entry point for all clients

👉 Handles auth, routing & rate limits

👉 Simplifies frontend communication

💡 Great architecture reduces complexity for clients

👉 “Should startups use API Gateway from Day 1? 👇”

🔥

---

<a id="q-1184" name="q-1184"></a>
### Question 1184: REALITY CHECK — is it hitting server?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1549002369909503/)* · [⬆ Top](#top)

🧠 REALITY CHECK
Most devs think:
👉 “I used GET, POST... so it’s REST”
Congrats. That’s not REST. That’s just HTTP 😭

⚙️ WHAT ACTUALLY MAKES AN API RESTful
There are 6 constraints.
Miss even one... it’s not truly REST.
1️⃣ Client–Server Separation
Frontend & backend are independent
👉 UI doesn’t care how server works
👉 server doesn’t care about UI
2️⃣ Stateless
Each request is independent
👉 server doesn’t remember past requests
Example:
Every request must include:
• auth token
• required data
3️⃣ Cacheable
Responses should be cacheable
👉 improves performance
👉 reduces load
4️⃣ Uniform Interface (MOST IMPORTANT)
This is where people fail.
👉 consistent endpoints
👉 proper use of HTTP methods
Example:
• GET → fetch
• POST → create
• PUT/PATCH → update
• DELETE → remove
Not:
👉 /getUsers, /deleteUserNow 💀
5️⃣ Layered System
Client doesn’t know:
👉 is it hitting server?
👉 proxy?
👉 cache layer?
System stays scalable
6️⃣ Code on Demand (Optional)
Server can send executable code
👉 rarely used

⚠️ COMMON MYTH
Using JSON + HTTP ≠ REST
That’s just an API... not RESTful.

🎯 INTERVIEW FLEX
A RESTful API follows architectural constraints like statelessness, uniform interface, and client-server separation, not just HTTP methods.

🔥 FINAL TRUTH
Most APIs you see...
👉 are NOT truly RESTful
They’re just “REST-ish” 😌

⚔️ CAN YOU ANSWER THIS? 🏆
Which REST constraint breaks first when you implement authentication using sessions, and why?

---

<a id="q-1185" name="q-1185"></a>
### Question 1185: GET, POST, PUT, DELETE... but HTTP just got a new method — Would you use QUERY in your APIs?

> *Source: [Code with Mayank](https://www.facebook.com/reel/1138433569182821/)* · [⬆ Top](#top)

GET, POST, PUT, DELETE... but HTTP just got a new method 👀

Meet HTTP QUERY — designed for complex or large queries that don’t fit nicely into a URL.

Unlike POST, QUERY is defined as safe + idempotent, while still allowing the query itself to be sent in the request body.

So yes... HTTP just got an interesting new addition. 🚀

Would you use QUERY in your APIs?

SEO Description

HTTP QUERY method explained 🚀

A new HTTP method designed for sending complex or large queries in the request body instead of putting everything into the URL.

In this reel, I explain HTTP QUERY vs GET vs POST, why QUERY is safe and idempotent, and where it could be useful in modern API design.

Perfect for backend developers, Java developers, software engineers, REST API developers, and developers preparing for technical interviews.

---

<a id="q-1186" name="q-1186"></a>
### Question 1186: The question arises, how backend communicate the result to the front end?

> *Source: [Hey Danish](https://www.facebook.com/reel/1443753150503116/)* · [⬆ Top](#top)

HTTP status Code most frequently asked questions during interviews | Let’s Master this

[Audio Transcript]
One of the most beautiful question of exploring interview is what is a STTP status code. Let's understand this in next 60 seconds. For example, let's assume you have the front end which is in React and you have the back end which is in Node. Now, your front end send a request to your backend. I want to access this profile. And your backend has fulfilled that request and send your response to it. The question arises, how backend communicate the result to the front end? But how the backend would communicate that result to the front end? That's where a STTP status code comes into the picture. It's a 3 digit number. For example, if we have started with one and it goes like access, the 3 digit number, it goes like x and x, 3 digit number, then it seems to be like it's informational. For example, 100's continue. Then we have the starting bit 2. So, whatever number start with 2, it may be like okay or created or no content. Then we have a start with 3. It is something we use for the read direction. If you want to be a placement ready and we are top tier engineer follower mode.

---

<a id="q-1187" name="q-1187"></a>
### Question 1187: What happens when you call an API?

> *Source: [Cake Port](https://www.facebook.com/reel/1262369686037090/)* · [⬆ Top](#top)

Day 28 / 365 – Backend Interview 🚀
Q: What happens when you call an API?
👉 Most developers say:
“Client sends request → server responds” 🤔
.
💀 You just skipped DNS, TCP, TLS, Gateway, DB...
.
👉 That’s 8+ steps missed in one line
.
🔁 Complete Flow
1️⃣ URL Parsing
👉 Browser extracts: • Protocol (HTTPS)
• Domain
• Path + query params
•
2️⃣ DNS Resolution
👉 Domain → IP address
• Browser cache
• OS cache
• DNS server
✔ Without DNS → no request possible
.
3️⃣ TCP Connection (3-way handshake)
SYN → SYN-ACK → ACK
✔ Reliable connection established
.
4️⃣ TLS Handshake (HTTPS) 🔒
👉 Secure channel setup
• Certificates verified
• Keys exchanged
✔ Data encrypted
.
5️⃣ HTTP Request Sent
👉 Browser sends:
• Method (GET/POST)
• Headers (Auth, Content-Type)
• Body (if any)
•
6️⃣ API Gateway
👉 First stop in microservices
✔ Auth validation
✔ Rate limiting
✔ Routing
✔ Logging
👉 (Day 14 🔁)
.
7️⃣ Load Balancer
👉 Distributes request
✔ Prevents overload
✔ Routes to healthy server
👉 (Day 3 🔁)
.
8️⃣ Backend Processing
👉 Server handles:
• Validation
• Business logic
• Cache check (Redis ⚡)
👉 Cache hit → fast response
👉 Cache miss → DB call
.
9️⃣ Database (Connection Pool)
👉 Uses pooled connections (HikariCP)
✔ No new connection each time
✔ Faster + efficient
⚠️ Pool exhausted → latency spike
👉 (Day 10 🔁)
.
🔟 Response Returns
👉 Server sends response
• Status (200, 404...)
• JSON data
👉 Travels back: Backend → LB → Gateway → Browser
.
⚠️ Senior Insight
👉 Every step adds latency
👉 When API is slow → check:
• DNS delay
• TLS handshake
• DB queries (N+1 🔁 Day 23)
• Connection pool
• External calls
• .
👉 Use tracing tools: Zipkin / Jaeger
👉 (Day 22 🔁)
.
.
🎯 Key Point
👉 It’s NOT just request-response
👉 It’s: DNS → TCP → TLS → Gateway → Backend → DB → Response
.
💡 Think like this
👉 Ordering food 🍔
• Find restaurant = DNS
• Call = TCP
• Secure payment = TLS
• Manager routes = Gateway
• Chef assigned = Load Balancer
• Cooking = Backend
• Ingredients = DB
• Delivery = Response
•
👉 Every step adds time = API latency

---

<a id="q-1188" name="q-1188"></a>
### Question 1188: What happens when you hit an API endpoint?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4218590918353615/)* · [⬆ Top](#top)

Concept you must know.👇

🔹 Backend Fundamentals
What happens when you hit an API endpoint?
How does request lifecycle work in Spring Boot / Node?
What is idempotency? Why is it critical in APIs?
How do you design a rate limiter?
What is pagination and how do you implement it efficiently?

🔹 Database (DB)
SQL vs NoSQL — when to use what?
What are indexes? How do they improve performance?
What is normalization vs denormalization?
How do you handle DB connections at scale?
What causes deadlocks and how do you resolve them?

🔹 Caching
Why do we need caching?
Cache aside vs write through vs write back?
What happens when cache expires suddenly?
How do you prevent cache stampede?
Redis vs Memcached — key differences?

🔹 System Design Basics
How would you design a URL shortener?
How do you scale a system from 1K → 1M users?
What is load balancing? Types?
What is eventual consistency?
How do microservices communicate?

🔹 API & Security
How do you secure APIs?
JWT vs OAuth — when to use what?
What is API Gateway and why is it needed?
How do you prevent DDoS attacks?
What is CORS and why does it matter?

🔹 Concurrency & Core Concepts
What is multithreading vs async?
How does Java handle concurrency?
What are race conditions?
What is thread pool and why use it?
How do you design a system to handle high concurrency?

🔹 Real-world Scenarios (Must Crack)
Cache expired → DB crashed. What happened?
Sudden traffic spike — how will your system behave?
One service is slow — impact on entire system?
How do you make system fault-tolerant?
How do you monitor production systems?

💡 Pro Tip:
Interviewers don’t test syntax. They test how you think under scale, failure, and trade-offs.

You’re not ready for a Backend interview if you can’t answer these 👇
Master these concepts = Crack any system design round 💯

---

<a id="q-1189" name="q-1189"></a>
### Question 1189: GRPC In Simple — What is GRPC and how does it work?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1398507385381045/)* · [⬆ Top](#top)

GRPC In Simple

[Audio Transcript]
Interview question. What is GRPC and how does it work? GRPC lets one service call a function on another server, just like calling a local function. RPC means remote procedure call. Google build it and made it open source in 2015. Step 1. You write a contract in a proto file with the methods and the message types. Step 2. The compiler generates the client stub and the server code in almost any language. Step 3. The client calls the stub like get user with an id. It looks like a normal function call. The stub packs the request into protocol buffers. Small binary data, not big text like JSON. It travels over HDDP too, so many calls share one connection at the same time. The server unpacks it, runs the real function and sends the response back the same way. It also supports streaming. The client, the server or both can keep sending messages. The trade-off browsers cannot call it directly and binary messages are harder to debug. Real example, Netflix uses GRPC for calls between its internal microservices. So, the answer is, GRPC is fast typed RPC with protocol buffers over HDDP too. Use it inside your system and rest for public APIs. Save this for your next interview.

---

<a id="q-1190" name="q-1190"></a>
### Question 1190: What is Idempotency in APIs and why is it important?

> *Source: [Cake Port](https://www.facebook.com/reel/1967200990670604/)* · [⬆ Top](#top)

🚀 Day 17 / 365 – Backend Interview

Q: What is Idempotency in APIs and why is it important?
👉 Many developers think:

If the same request comes again → process it again ❌
💀 This leads to duplicate payments or duplicate data

✅ What is Idempotency?

👉 Idempotency means:
No matter how many times the same request is sent → the side effect happens only once

✔ No duplicate charges
✔ No repeated processing
✔ Safe retries

💻 Real Example (Clear Understanding)

👉 User wants to pay ₹200
1️⃣ User clicks Pay
2️⃣ Due to network issue → request is sent twice

❌ Without Idempotency

Backend processes both requests:
• First request → ₹200 charged
• Second request → ₹200 charged again
👉 Total = ₹400 charged 💀

OR

👉 ₹200 charged once but 2 order records created

👉 Both are serious issues:

• Financial loss 💸
• Data inconsistency 📦

✅ With Idempotency

Backend detects duplicate request:
• First request → processed and response stored
• Second request → same stored response returned (no reprocessing)

👉 Final result = Only one payment (₹200) ✔

🔁 How it works (Important for interviews)

👉 Using Idempotency Key
• Client generates a unique key (UUID)
• Sends it in header → Idempotency-Key: <uuid>
• Server stores response (DB/Redis)
• Same key again → return stored response

👉 No duplicate execution

🌐 HTTP Methods & Idempotency (Interview Must-Know)

👉 Some methods are idempotent by default:
• GET → only reads data ✅
• PUT → updates same resource repeatedly (same result) ✅
• DELETE → deleting again doesn’t change outcome ✅
• Example:
Delete an order → first time success
Delete again → may return error, but outcome i  is same (order already deleted)

👉 POST is NOT idempotent ❌

• Every request creates new data
• That’s why we use Idempotency Keys in POST APIs (like payments)

🎯 Key Insight (Senior Level)
👉 Idempotency is about same outcome, not always same response

💡 Think like this
👉  Click “Pay” 5 times due to slow internet
→ You should be charged only once

🔁 Share with your developer friends

---

<a id="q-1191" name="q-1191"></a>
### Question 1191: Comment “pdf” for details interviews preparation guide — But what is REST?

> *Source: [Hey Danish](https://www.facebook.com/reel/2630274114063904/)* · [⬆ Top](#top)

[Audio Transcript]
One of the most beautiful questions asked during interview is what is our REST API. Let's understand this in next 60 seconds. We have the front end and we have the backend. These two are different applications. So whenever front end owns talk to backend and owns something, we want some mechanism through which front end can request something from backend and backend send a response to the front end. That's where API comes into the picture. API stands for application programming interface, which let one application to communicate with the other application. But what is REST? So REST stands for a representational state transfer. It's an architectural style of creating an API. So in order to understand REST, you need to understand three things. First is resource. In REST, everything is treated as a resource. And if you want to accept that resource, you can use URL uniform resource locator. For example, slas users, slas products, slas, order REST API used standard HTTP methods to perform operation on a resource. For example, we have get request. You want to get some data. You can use get request. You want to post some data. You can use post request and so on. Then third and most important is statelessness. Statelessness means every request is an independent. In simple word, the server does not remember the previous request or maintain the client session state between the request. So every request must contain all the necessary information required required by the server to process it. So if you want to top your engineer and crack a job, follow for more.

---

<a id="q-1192" name="q-1192"></a>
### Question 1192: The C10K 10,000 Connections Problem is the challenge of building servers that can handle 10,000+ concurrent...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/980792154873539/)* · [⬆ Top](#top)

**Full Question:** The C10K (10,000 Connections) Problem is the challenge of building servers that can handle 10,000+ concurrent client connections efficiently. — What is the C10K Problem?

What is the C10K Problem?
The C10K (10,000 Connections) Problem is the challenge of building servers that can handle 10,000+ concurrent client connections efficiently.

Old approach: ❌ 1 Connection = 1 Thread
Modern approach:
✅ Event Loop + Non-Blocking I/O
✅ epoll
✅ Netty
✅ Nginx
✅ Java NIO

This is one of the most common concepts behind scalable backend systems, high-performance APIs, and modern web servers.
If you're preparing for Backend, Java, SRE, DevOps, or System Design interviews, you must understand C10K.

---

<a id="q-1193" name="q-1193"></a>
### Question 1193: When Should You Introduce API v2 and How Do You Migrate Safely?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1506716497879429/)* · [⬆ Top](#top)

Continuously bolting new endpoints and workarounds onto `v1` creates inconsistent behavior that documentation cannot keep up with and breaks unsuspecting integrations. Manage the transition to `v2` systematically:

1. **Trigger `v2` on breaking changes, not feature count:** Audit your current API and flag every change blocked by backward compatibility—such as renaming fields, changing response structures, fixing authentication flows, or removing broken endpoints. When you cannot fix the API without breaking existing clients, that defines your `v2` scope.
2. **Run `v2` as a parallel path, not a rewrite:** Do not shut down `v1` on `v2` launch day. Build a version-routing layer behind the same domain with version-specific routing, shared authentication, and independent endpoint logic so existing clients stay on `v1` while new clients onboard to `v2`.
3. **Enforce a sunset policy with `Sunset` headers:** Set and communicate a clear `v1` retirement date and migration window, and emit `Sunset` headers on every `v1` response containing the deprecation date and migration guide URL so `v1` does not become permanent technical debt.

**Key Takeaway:**
Move to `v2` when backward compatibility blocks necessary fixes, serve both versions side by side, and use `Sunset` headers to drive client migration.

---

<a id="q-1194" name="q-1194"></a>
### Question 1194: Most developers know REST APIs are stateless, but very few can explain WHY — Why REST APIs Are Stateless?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1346776877369771/)* · [⬆ Top](#top)

Day 45 of Most Important Spring Boot Questions 🚀
🤔 Why REST APIs Are Stateless?

Most developers know REST APIs are stateless, but very few can explain WHY

In this reel, you'll learn:
✅ What stateless means
✅ Why every request is independent
✅ How it improves scalability ✅ Why REST became the standard for modern APIs

---

<a id="q-1195" name="q-1195"></a>
### Question 1195: Then why does YouTube buffer like it’s 2008?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1453050489599687/)* · [⬆ Top](#top)

```
If signal bars are full...
Shouldn’t speed be fast?🤔
Then why does YouTube buffer like it’s 2008?
Let’s decode.

🧠 BEGINNER EXPLANATION
Signal bars show:
📶 How strong your connection is to the router.
They do NOT show:
🌐 How fast the internet is beyond that router.
Think like this:
You have a perfect road from your house to the highway.
But the highway is jammed.
Strong road ≠ Fast traffic

⚙️ TECHNICAL BREAKDOWN
There are two main things:
📦 Bandwidth = How much data can move per second
⏱ Latency = How long it takes data to travel
Full WiFi bars = Strong local connection.
But slow internet can happen because:
• ISP congestion
• High latency to server
• Packet loss
• Router overload
• Too many devices using same bandwidth
• DNS resolution delay
Signal strength ≠ Internet performance.
🚀 REAL EXAMPLE
You open Instagram.
Phone → Router (fast)
Router → ISP → Multiple network hops → Instagram server (maybe slow)
If any part in between is congested...
You feel lag.
Even though your phone shows full signal.
🧠 WHY SPEED TEST SOMETIMES LOOKS FINE
Speed tests measure bandwidth.
But apps like gaming & video calls care more about:
• Latency
• Jitter
• Packet stability
So speed looks good.
Experience feels bad.

🎯 INTERVIEW FLEX LINE
WiFi signal strength indicates the quality of the local wireless connection, while overall internet performance depends on bandwidth, latency, congestion, and network path efficiency beyond the router.

🔥 FINAL TRUTH
Full bars mean:
“Your phone can talk to the router.”
They do NOT mean:
“The router can talk to the internet efficiently.”
Different layers. Different problems.

📤 Share with someone who keeps blaming WiFi bars
Now next time someone says “Signal full hai, net slow kyu hai?”
You’ll smile.
```

---

---

<a id="q-1196" name="q-1196"></a>
### Question 1196: Don't you think that might be pretty slow?

> *Source: [Arjaythedev](https://www.facebook.com/reel/924217557339421/)* · [⬆ Top](#top)

- System Design: Typing Bubble
- Pretty interesting problem. How would you solve it?
- For today's software engineering interview, design the typing bubble for a chat app like iMessages.
- Easy, when somebody starts typing, I'll make an API request to my server, which will display the typing bubble on the end user's device. Then when they stop typing, I'll send another request to get rid of the bubble.
- We're gonna make an API call for every single request. Okay, that's a good point. Instead, I'll use web sockets. And why is web sockets better here?
- A web socket will open a persistent bi-directional connection between the client and the server.
- So I don't need to do an entire HTTP request every single time I want to send information to the server and to the end user's device. And what type of information are you gonna be sending through the web socket?
- When the user goes to chat with somebody, it'll open a web socket connection.
- Then when they start typing, we'll send some event like typing start, which is immediately forwarded through web socket connections to the end user's device. Okay, and what happens when the user stops typing?
- We won't do anything if they stop typing. We just won't send another typing start event. And then we'll just have the bubble auto expire after about three seconds of no typing start events.
- This will greatly reduce the number of events we have to send and it'll handle for things like this person going offline.

---

<a id="q-1197" name="q-1197"></a>
### Question 1197: Do you use session cookies for your application?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1558077392532860/)* · [⬆ Top](#top)

- Let's make sure your website's secure. I do use cookies, but I make sure that I always have same site set to lacks which helps reduce cross site request forgery. Okay, sounds good. Where do you handle access control?
- We have access control implemented and none of it happens in the client side. We enforce permissions on every single request within our API gateway. Good. Do you classify your data?
- We classify data into four levels, restricted, confidential, internal, and public.
- And depending on the classification, we have different standards for how long we keep that data around, how we store that data, the encryption, and all that stuff. Makes sense.
- Do you have any anti-automation controls in place? We have rate limiting configured at the API level, which prevents attackers from extracting our data and mass.
- Okay, and does your website accept any kind of file uploads? We do handle file uploads, but we always scan all files from malware before executing them or doing anything with them at all.

---

<a id="q-1198" name="q-1198"></a>
### Question 1198: What's the difference between a URL and a domain name?

> *Source: [Arjaythedev](https://www.facebook.com/reel/25761510956765744/)* · [⬆ Top](#top)

- Domain Name vs URL
- Tons of people (myself included) get really confused about this. Lmk if this makes sense or makes it more confusing.
- Okay, let's start with a domain name. This is what you actually own, and it's just the root identity of your online presence. This is not a website or anything, it's just a name. Okay, that doesn't sound very useful.
- Well, it's useful because you can use that name to point to other things. For example, a website, an API, or an email server.
- Now, instead of someone having to memorize the IP of your website, they can just memorize your domain name. And where does all that information actually live?
- When you buy a domain name, you usually get access to a DNS zone. In practice, this is basically a text file where you can configure different things about your domain. Okay, but then where is that DNS zone?
- How does the internet find it? This information is kept in a name server, usually something like Cloudflare or Route 53.
- When somebody wants to get information about your domain, essentially the content of this text file, they need to go to this name server first, which has that content. Okay, then what is a URL?
- A URL is everything something needs to get to a specific page or resource on your site. It includes the protocol, the fully qualified domain name, and the path to get a specific resource.

---

<a id="q-1199" name="q-1199"></a>
### Question 1199: Looks interesting, but can you explain exactly what GraphQL is doing for us here?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2273351416462329/)* · [⬆ Top](#top)

- The Life of a Backend Dev.
- Easy from the outside, chaos on the inside 💀😂
- (backend developer, For you, explore ,developer life, viral reel)
- All right bro, I just wrapped up with this system design for the calorie tracking app. It's actually super simple.
- We have all these different APIs in the back end with different technologies, whatever you want, and then we seamlessly integrate with the front end using GraphQL. It's beautiful.
- GraphQL is making life on the front end a lot easier. There's only one endpoint and we just pass in exactly what we want to get back and those are the only attributes returned to us.
- I mean that sounds nice, but what if the front end starts doing something like asking for data from every service for every single call?
- Well, if the front end asks for data from every service, we'll just give them data from every service. What's the big deal?
- In theory, that sounds nice, but it could end up with a lot of unnecessary data, bad access patterns, and our different services on the back end have different scaling requirements that can't all serve the same amount of transactions per second, which is going to bottleneck us at the weakest service.
- Okay, so you think we should just directly integrate the front end with all these different rest APIs? You know how much more work that is to maintain all these different relationships?
- I mean, it's not like GraphQL just makes out work away, right? You just left it to find all your resolvers within GraphQL itself and then link those to the APIs. If those change, you just left update GraphQL.
- Wait, so you're saying I still have to do all the work of maintaining these independent relationships, but it's just done in a different place? Okay, that is kind of annoying.
- I'm not saying GraphQL doesn't have its place, but for this use case we want to individually control monitor and scale each one of our back end services. I prefer the direct API integration.

---

<a id="q-1200" name="q-1200"></a>
### Question 1200: Can you explain what's actually happening in the DNS server there?

> *Source: [Arjaythedev](https://www.facebook.com/reel/815496298086157/)* · [⬆ Top](#top)

- Domain Name System (DNS) explained.
- For today's software engineering interview, we'd like you to explain how DNS works. But simply, the DNS is really just a giant key value store.
- You give it some URL and it will just return the IP where you can actually access that website. Okay, your browser doesn't actually interact with the DNS server directly.
- It interacts with something called the DNS resolver or a recursive resolver. It makes a request here which will first go to the root DNS server. Okay, and what does that root server do?
- The job of the root server is just forward your request to the correct top level domain server that has the website you're looking for. This is things like.com.net or.gov.
- Now, the top level domain server still doesn't know the IP you need to go to, but it does know which authoritative server has that IP based on this URL here.
- So it forwards your request to the authoritative server, the authoritative server gets the IP and the IP is passed all the way back to that DNS resolver which gives it to the browser.
- And does this happen every single time I visit a website? Nope, all your browser actually needs that IP to get to the website.
- So browsers usually cache this kind of information and if you're coming back to the same website all the time this is only happening on the first time you do it.

---

<a id="q-1201" name="q-1201"></a>
### Question 1201: What is HTTP Response Codes, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/734909982652197/)* · [⬆ Top](#top)

- These are the basics of response codes. You are going to interact with these on the day to day.
- For today's software engineering interview, we'd like you to explain the standard HTTP response codes. Response codes are grouped into five major categories from one to 500. We'll go bottom to top.
- The 100s are informational response codes. This includes things like continue and switching protocols. For switching protocols, you might see it for something like an upgrade request from an HTTP to a web socket.
- The 200 response codes indicate success, and they should ideally be the most common in any application.
- A 200 is a standard response code for a successful API request and a 202 is a standard response code for an ASync API. 300 level response codes are for redirection.
- 301 and 302 indicate you should go to another URL, and 304 indicates to the client that the information has cashed is good. So I can just use whatever cashed information without having to refetch that data.
- 400 level response codes indicate a client error. 400 is a standard bad request. Maybe your JSON was invalid or you're missing a required parameter. 404, which we've all seen, means the resource wasn't found.
- And 429 means you're giving it too many requests in the server's problemly throttling you. 500 level response codes are server side errors. If you've ever been on call, you hate to see these.
- A standard 500 is a generic server broke response. This basically means you had an on-hand on the exception within your service code. The only other one I really have ever seen is 503 service unavailable.
- This basically means that you've taken your service out of service.

---

<a id="q-1202" name="q-1202"></a>
### Question 1202: What protocols should I use to send data for my new multiplayer online racing game?

> *Source: [Arjaythedev](https://www.facebook.com/reel/935503165408844/)* · [⬆ Top](#top)

- TCP or UDP: Racing Game
- These are the types of questions you can ask to determine what protocol is best for your use case. As a general rule of thumb, if you need extremely low latency and don’t mind losing some data, use UDP; else TCP.
- Okay, first off, what do you care about more? Data integrity and ordered packet delivery or super low latency? We want the lowest latency possible.
- Is data transmission done on a one-to-one basis or do we have some other model like one-to-many?
- Each client just has to send the user inputs to the server, but the server has to send updated locations all the time to all the clients.
- Okay, do you have something prepared if the client or server does drop a couple packets? The server can't respond, that clients can handle player movement and predict how the server would respond.
- If the client allows the player to do something that would not be allowed by the server or if the server calculates a different authoritative state, once the user gets connection back with the server, the user will snap back to wherever the server thinks they should be.
- This appears as a rubber banding effect in a lot of video games. I think you should use UDP.
- While we're giving up some data integrity and we're not guaranteed order delivery, the lower latency seems like the top priority for you.
- It's also much better when we have to do things like send data from one server to a bunch of clients at once, which is going to be critical for maintaining the game state.

---

<a id="q-1203" name="q-1203"></a>
### Question 1203: Okay, so what happens when I actually open a WebSocket connection?

> *Source: [Arjaythedev](https://www.facebook.com/reel/741643468476286/)* · [⬆ Top](#top)

- Websockets Explained
- Websockets are pretty cool, and I’ve been using them a lot in my designs recently, so it seemed like a good time to cover them
- TLDR: websockets give you bidirectional communication between a client and a server in real time over TCP
- How do WebSockets work? WebSockets are a protocol that allows for bidirectional communication between a client and a server in real time. They're common for things like chat applications.
- The connection begins with the famous TCP-3 way handshake.
- It starts off with the client making a synchronized request to the server, the server acknowledging that request for the SIN act, and finally the client acknowledging that acknowledgement.
- Okay, so then where do I send my data?
- When either the client or the server wants to send data over the network, well, they can just send it and the other one will send back an acknowledgement acknowledgement acknowledging that they receive the data.
- So does the server have to send an acknowledgement after every bite of data? It's not every bite, that would be crazy.
- The server and the client agree on how often an acknowledgement should be sent from either one of them after some data is sent.
- If it's something like every 10 bytes, well, after every 10 bytes, it'll look for an acknowledgement. What if it never gets an acknowledgement for some data?
- If there is no acknowledgement, it'll re-send the data that was never acknowledged. This makes it extremely reliable as you know your packets are always going to be delivered. Makes sense, how is the connection closed?
- Either the client or the server can terminate the connection at any time.
- They'll send over a finish request, which is acknowledged, and as you can imagine, the other one sends the ref finish request, which is also acknowledged.

---

<a id="q-1204" name="q-1204"></a>
### Question 1204: Can you explain the major drawbacks to this design?

> *Source: [Arjaythedev](https://www.facebook.com/reel/30675179672126360/)* · [⬆ Top](#top)

- System Design Interview: gRPC
- I’m curious what folks think about gRPC. Personally I find that REST works fine 99% of the time, and the performance gains from gRPC aren’t usually worth the increased difficult to debug and whatnot.
- I do see some usecases for it, so if you have more experience using it on the job, please share your thoughts / opinions
- For today's interview, let's start simple. You're gonna be building the back end for a company called Dog Walker that connects dog owners to dog walkers.
- We only have a little bit of traffic and one developer right now, so keep it simple.
- Okay, given the constraints of the small dev team and low traffic, I suggest we just use a simple EC2 monolith and we're gonna be using Java plus Spring Boot.
- This will make it really easy for us to quickly build the application and also maintain and scale it as we get more users. That looks good. I'm glad you didn't over-engineer the MVP.
- Now let's go to the current scale of the company. Millions of transactions per second and users from across the globe. Would you change your design?
- Okay, given the increased scale, hopefully now we have increased dev team so we can move from a monolith to a microservice architecture. Looks like a big change. What happened to our EC2?
- Our services are gonna be hosted on ECS Fargate for easier management and they're gonna communicate with each other using GRPC. Why are we using GRPC over rest?
- For internal service to service communication, rest adds a lot more overhead than something like GRPC. This lets us leverage HTTP2 and send binary payloads over the network instead of bulky JSON payloads.
- We also get to leverage auto-generated client and server code. Okay, that makes sense. Yep, of course it's drawbacks.
- The number one in my mind is that now the communication between the microservices is not human readable because we're not sending full JSON payloads. This can make debugging a little bit trickier.
- One other drawback is that pretty much all developers know how to use rest and they know how to debug APIs like that like the back of their hand.
- With something like GRPC, a lot of developers don't know what it is or how it works. So it might have a harder time getting these services built out and scaled, compared to something like a restful API.
- Thanks, this looks good. The one thing you miss is that now our services are strongly coupled instead of loosely coupled, which can be a pretty major disadvantage. Thanks for coming in today.

---

<a id="q-1205" name="q-1205"></a>
### Question 1205: API Security: How do you protect backend services from DDoS and rate limiting?

> *Source: [BlackCask](https://www.facebook.com/reel/1642453177414527/)* · [⬆ Top](#top)

- Answer: Concept of Rate limiting
- 1. Rate Limiting: Limit how many API requests a user can send within a specific time.
- 2. WAF: Use a Web Application Firewall to filter malicious traffic.
- 3. IP Blocking: Block or restrict IP addresses sending suspicious requests.
- 4. DDoS Protection: Use services like Cloudflare or AWS Shield to absorb large volumes of attack traffic.
- 5. Load Balancing: Distribute incoming requests across multiple servers.
- 6. Monitoring & Alerts: Detect unusual traffic spikes and respond quickly.
- Real-time example: If an IP sends 10,000 requests in a minute, rate limiting and security rules can restrict the traffic before it overwhelms your application.
- Remember: Rate limiting controls excessive requests, while DDoS protection helps defend against large-scale attacks.

---

<a id="q-1206" name="q-1206"></a>
### Question 1206: System Design: Difference between WebSockets and Webhooks and when to use each?

> *Source: [BlackCask](https://www.facebook.com/reel/1426737336273277/)* · [⬆ Top](#top)

- WebSockets vs Webhooks 🚀
- Both help systems communicate, but they work differently.
- 🔹 WebSockets: Maintain a persistent, two-way connection between the client and server. Both can send messages at any time.
- Example: A food delivery app instantly updates your screen when the delivery partner picks up your order.
- 🔹 Webhooks: Send an HTTP request to a predefined URL when a specific event occurs. They are generally server-to-server notifications.
- Example: When an order is delivered, the delivery system sends a webhook to the payment or loyalty system to trigger the next action.
- WebSockets = Continuous, two-way communication.
- Webhooks = Event-triggered HTTP notifications.
- WebSockets are ideal for live updates. Webhooks are ideal for notifying other systems about events.

---

<a id="q-1207" name="q-1207"></a>
### Question 1207: Payment APIs: How do you implement Idempotency to prevent duplicate charges?

> *Source: [BlackCask](https://www.facebook.com/reel/1008635902253727/)* · [⬆ Top](#top)

- 1. Client sends a unique Idempotency-Key with every payment request.
- 2. Payment API checks the key in Redis/Database.
- 3. If the key already exists → return the previously stored response and don’t process the payment again.
- 4. If the key doesn’t exist → atomically claim/store the key and start payment processing.
- 5. Use a unique DB constraint or atomic Redis operation to handle concurrent requests and prevent duplicate processing.
- 6. Process the payment through the Payment Gateway and generate a transaction ID.
- 7. Store the Idempotency-Key + Transaction ID + final response/status.
- 8. If the client retries because of a timeout, the API finds the key and returns the existing payment result instead of charging again.
- 9. If the same key is reused with different payment details, reject it as an idempotency conflict.
- Same Idempotency-Key = same payment operation = one financial transaction, even if the request is retried or sent concurrently.

---

<a id="q-1208" name="q-1208"></a>
### Question 1208: Here interviewer want to see if you can think end-to-end — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/2181947389291537/)* · [⬆ Top](#top)

- Here interviewer want to see if you can think end-to-end, identify root causes and handle real production failures in a structured way.
- Common Failure Points in Distributed Systems
- 1. DNS / Networking → DNS resolution errors, network partitions, latency spikes.
- 2. Load Balancer → misconfigured health checks, single point of failure, overload under traffic spikes.
- 3. API Gateway → rate‐limit misconfigs, auth/token failures, gateway bottleneck, bad routing rules.
- 4. Internal Service Calls → service discovery issues, timeout/retry storms, serialization errors, missing circuit breakers.
- 5. Third‐Party APIs → provider downtime, exceeded rate limits, schema/contract changes.
- 6. Concurrency / State → race conditions, deadlocks, stale caches, out‐of‐order events.
- 7. Data Layer → replication lag, sharding imbalance, transaction failures, leader election stuck.
- 8. Security / Config → expired TLS certs, secrets mismanagement, config drift across environments.
- 9. Operations → bad deployments, autoscaling misconfigs, monitoring blind spots, logging overload.
- Its layer by layer debugging or analysis real time its mainly cascading failures.

---

<a id="q-1209" name="q-1209"></a>
### Question 1209: Most people assume the app keeps calling the server again and again. — App → Any new price?

> *Source: [BlackCask](https://www.facebook.com/reel/861508406900667/)* · [⬆ Top](#top)

- Day 9/31-365
- But that would be slow and inefficient.
- With normal HTTP APIs, the flow is:
- Client requests data → Server responds → Connection closes.
- If used for live prices, the app would constantly ask:
- Server → No change
- Server → Still same
- This approach is called polling, and it wastes time and network resources.
- So trading platforms use WebSockets instead.
- A WebSocket creates a single persistent connection between the app and the server.
- Once connected:
- The connection stays open
- Server can push updates instantly
- Client can send messages anytime
- Communication is bi-directional.
- Real Example
- You open a trading app and see:
- Tesla Stock = $100
- A trade happens in the market.
- Instead of your app request the price again, the broker server pushes the update immediately:
- $100 → $100.12 → $99.97
- Your app receives the event through the WebSocket stream and the UI updates instantly.
- Tech Insight:-
- WebSocket connections:
- Start with an HTTP handshake
- Upgrade to WebSocket protocol (ws / wss)
- Maintain a persistent, low-latency connection
- Perfect for real-time systems like trading platforms

---

<a id="q-1210" name="q-1210"></a>
### Question 1210: What is Checks Available Servers Healthy Only , and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1286477990082494/)* · [⬆ Top](#top)

- Checks Available Servers (Healthy Only)
- First, it performs health checks (HTTP/TCP/ping).
- Removes unhealthy servers from rotation.
- Uses Load Balancing Algorithm (v.imp)
- Common algorithms:
- Round Robin → Sends requests sequentially (Server1 → Server2 → Server3 → repeat).
- Weighted Round Robin → More traffic to powerful servers.
- Least Connections → Sends to server with fewest active connections.
- Least Response Time → Sends to fastest responding server.
- IP Hash → Same client IP goes to same server (session stickiness).
- Considers Server Load Metrics
- Memory usage
- Active connections
- Network bandwidth
- (Some advanced load balancers monitor real-time metrics.)
- Session Persistence (Sticky Sessions)
- If enabled, user’s requests go to the same backend.
- Used when session data is stored locally.
- Geographic Routing (If Global LB)
- Routes based on user location (nearest data center).
- Layer-Based Decision
- Layer 4 (Transport) → Uses IP + Port.
- Layer 7 (Application) → Can route based on:
- URL path (/api → Server A)

---

<a id="q-1211" name="q-1211"></a>
### Question 1211: No, WhatsApp does NOT send a request for every key press. That would be crazy expensive and slow. — 🚫 Why n...

> *Source: [BlackCask](https://www.facebook.com/reel/1572344287312912/)* · [⬆ Top](#top)

**Full Question:** No, WhatsApp does NOT send a request for every key press. That would be crazy expensive and slow. — 🚫 Why not per key press?

- 🔧 What actually happens
- 1. Typing is detected locally
- The app listens for keyboard input events.
- It doesn’t care what you type, only that you started typing.
- 2. Debounced event (key point)
- WhatsApp uses debouncing / throttling.
- After the first key press, it sends one small signal to the
- user X is typing in chat Y
- It will not send events for every character.
- 3. Server pushes typing status
- WhatsApp uses persistent connections (WebSocket / long-lived TCP).
- Server instantly pushes:
- to the other user.
- 4. Stop typing logic
- If no key is pressed for ~3–
- Client sends “typing”: false
- Or server auto-expires the typing status.
- 5. Privacy & efficiency
- Message content is never sent while typing.
- Only a boolean state is shared (typing / not typing).
- End-to-end encryption is untouched.
- ⚡ Why it feels instant:
- Persistent connection (no HTTP request each time)
- Tiny payload (few bytes)
- Event-based push, not polling
- Battery drain 📉
- Network spam 📶
- Server overload 🔥
- Completely unnecessary

---

<a id="q-1212" name="q-1212"></a>
### Question 1212: Sets a hard limit on how many requests a user or client can make in a given time window — How does it work ...

> *Source: [BlackCask](https://www.facebook.com/reel/875141795427414/)* · [⬆ Top](#top)

**Full Question:** Sets a hard limit on how many requests a user or client can make in a given time window — How does it work and what are the key takeaways?

- Rate limiting
- Sets a hard limit on how many requests a user or client can make in a given time window.
- Once the limit is crossed, requests are blocked or rejected (usually with 429 Too Many Requests).
- 100 requests per minute the 101st request is denied ❌
- Controls the speed of requests instead of blocking them.
- Requests are slowed down, queued, or delayed when traffic is high.
- Requests are processed at 10 per second, even if the user sends more ⏳

---

<a id="q-1213" name="q-1213"></a>
### Question 1213: What is the difference between TCP and UDP, and why do video calling apps like Zoom, Google Meet and WhatsA...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1150932584194643/)* · [⬆ Top](#top)

**Full Question:** What is the difference between TCP and UDP, and why do video calling apps like Zoom, Google Meet and WhatsApp calls usually prefer UDP for sending live audio and video?

- Interviewer: What is the difference between TCP and UDP, and why do video calling apps like Zoom, Google Meet and WhatsApp calls usually prefer UDP for sending live audio and video?
- TCP: handshake, acknowledgements, resends lost packets, keeps order. Reliable but slower.
- UDP: no handshake, no resend, no ordering. Fast and light.
- Live calls need NOW, not perfect. A packet that arrives 2 seconds late is useless.
- With TCP, one lost packet blocks everything behind it. The call freezes, then jumps ahead.
- With UDP, the app skips it. A tiny glitch, but still live.
- Apps add their own fixes (error correction, adaptive bitrate) and fall back to TCP if a firewall blocks UDP.

---

<a id="q-1214" name="q-1214"></a>
### Question 1214: 10 people type in the same Google Doc at once, and nobody's edits get overwritten — How does it work and wh...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1179186128312086/)* · [⬆ Top](#top)

**Full Question:** 10 people type in the same Google Doc at once, and nobody's edits get overwritten — How does it work and what are the key takeaways?

- 10 people type in the same Google Doc at once, and nobody's edits get overwritten. How? 👇
- Send operations, not the whole document. "Insert 'A' at position 5" is tiny and fast.
- Your edit shows instantly on your screen (optimistic), then goes to the server over a WebSocket.
- The conflict: I insert at position 5 while you delete at position 2. Now my position is wrong.
- Operational Transformation (OT): the server transforms each operation against the concurrent ones, so positions are adjusted and everyone ends with the SAME document.
- The server gives every operation an order (revision number), stores it in a log and broadcasts it.
- Alternative: CRDTs (Yjs, Automerge) need no central ordering.

---

<a id="q-1215" name="q-1215"></a>
### Question 1215: gRPC is faster, yet most APIs are still REST — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1566033835233242/)* · [⬆ Top](#top)

- gRPC is faster, yet most APIs are still REST. That's not a mistake 👇
- Speed is rarely the bottleneck. DB calls and network hops cost far more than JSON parsing.
- Browsers: REST works natively. gRPC needs gRPC-Web + a proxy.
- Debugging: JSON is human-readable (curl, Postman). Protobuf is binary.
- Caching: HTTP caching, ETags and CDNs fit REST GET. gRPC uses POST.
- Ecosystem: partners, tools, API gateways and docs (OpenAPI) all speak REST.
- Simplicity: no .proto files or code generation to manage.
- Where gRPC wins: internal microservices, streaming, low latency and strict typed contracts.
- Real-world answer: REST outside, gRPC inside.

---

<a id="q-1216" name="q-1216"></a>
### Question 1216: Non-critical work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1460479839351119/)* · [⬆ Top](#top)

- API-2 crashes mid-call. API-1 must not hang or crash with it. Production playbook 👇
- Timeouts: never wait forever. Set connect + read timeouts to free threads fast.
- Smart retries: exponential backoff + jitter, only for idempotent calls (use idempotency keys for payments).
- Circuit breaker: after N failures, stop calling API-2, then probe it later. Fail fast, no retry storm.
- Fallback: serve cached/default data instead of an error.
- Bulkhead: separate thread pools per dependency.
- Non-critical work? Push to a queue, process later.
- Multiple instances, health checks and alerts.
- Java: Resilience4j covers most of this.

---

<a id="q-1217" name="q-1217"></a>
### Question 1217: Wi-Fi to mobile data mid-call. IP changes — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/953598607818492/)* · [⬆ Top](#top)

- Wi-Fi to mobile data mid-call. IP changes. Call survives. How? 🤔
- 💥 Why it should break: TCP ties a connection to IP + port. New IP = old connection is dead.
- How calls survive (general approach):
- Media runs over UDP, so there is no fixed connection to break
- Call identity lives at app level (session ID), not in the IP
- App detects the network change and re-negotiates the path (ICE restart style)
- Relay servers keep the call reachable while the new path is found
- Jitter buffer + packet loss concealment hide the short gap
- 🎯 Interview tip: don't say "it keeps the same connection". It gets a NEW network path, but the same call.

---

<a id="q-1218" name="q-1218"></a>
### Question 1218: What's the difference between RPC and gRPC?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1446934527324828/)* · [⬆ Top](#top)

- "What's the difference between RPC and gRPC?" Most people say "gRPC is faster RPC." That's not quite it ⚡
- RPC = a CONCEPT (Remote Procedure Call)
- Call a function that lives on another machine, as if it were a normal local function call. The network details are hidden from the developer.
- gRPC = a specific FRAMEWORK that implements RPC (created by Google)
- Same idea, but with concrete, modern technical choices built in.
- Key differences:
- Concept vs Implementation
- RPC is the general pattern. Many implementations exist: XML-RPC, JSON-RPC, Java RMI, Sun RPC. gRPC is one of them.
- Traditional RPC implementations often use text formats (XML, JSON). gRPC uses Protocol Buffers: a compact BINARY format, smaller on the wire and faster to encode/decode.
- Transport protocol
- Many older RPC systems run over HTTP/1.1 or raw TCP. gRPC runs on HTTP/2, which allows multiple calls over ONE connection (multiplexing) and lower latency.
- Basic RPC is usually request → response. gRPC natively supports server streaming, client streaming, and bidirectional streaming.
- Code generation
- You define your service once in a .proto file, and gRPC auto-generates client and server code in many languages (Java, Go, Python, C++...).
- Example .proto definition:
- service UserService {
- rpc GetUser (UserRequest) returns (UserResponse);
- From this one file, both the client stub and server skeleton are generated, in any supported language.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1219" name="q-1219"></a>
### Question 1219: Design an API that survives an ENTIRE region going down." Most people stop at "add more servers" — that's n...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1446457830794488/)* · [⬆ Top](#top)

**Full Question:** Design an API that survives an ENTIRE region going down." Most people stop at "add more servers" — that's not enough ⚡

- Interviewer: "Design an API that survives an ENTIRE region going down." Most people stop at "add more servers" — that's not enough ⚡
- The problem: Multi-server ≠ Multi-region. If everything lives in one region, one region's outage takes down the whole API.
- Best approach: Multi-Region Active-Active Architecture + DNS-based Failover
- How it works:
- Deploy identical infrastructure in 2+ regions
- Run your full stack (servers, load balancer, database replica) in at least two geographically separate regions — e.g., Mumbai AND Singapore.
- Global DNS with health checks (e.g., AWS Route 53, Cloudflare)
- DNS routes users to the nearest/healthy region. It continuously health-checks each region — if Mumbai goes down, DNS automatically stops sending traffic there and routes everyone to Singapore instead.
- Data replication across regions
- Your database must be replicated across regions (not just backed up) so the surviving region has up-to-date data to serve requests immediately, without waiting for a manual recovery process.
- Active-Active vs Active-Passive
- → Active-Active: both regions serve live traffic simultaneously — zero downtime, but harder to keep data consistent
- → Active-Passive: one region is on standby, only takes over during failover — simpler, but slightly slower recovery (failover time)
- Key principle: true high availability isn't about adding more servers — it's about eliminating every SINGLE region, zone, or component that everything else depends on.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1220" name="q-1220"></a>
### Question 1220: 50 microservices ⚙️ — Frontend calls which one?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/3128690387340588/)* · [⬆ Top](#top)

- Answer → none directly ❌
- Here's the full system 👇
- Frontend never knows about
- individual microservices ❌
- It only knows ONE URL 👇
- api.yourapp.com ✅
- API Gateway sits between
- frontend and all services 🌐
- Routes every request to
- correct microservice ✅
- How Routing Works
- GET /users → User Service ✅
- GET /orders → Order Service ✅
- GET /payments → Payment Service ✅
- GET /products → Product Service ✅
- 50 services → 50 route rules
- Frontend knows nothing 🔒
- What Gateway Does
- Routing → correct service 🗺️
- Authentication → JWT check 🔐
- Rate Limiting → block abuse 🚦
- Load Balancing → distribute ⚖️
- SSL Termination → security 🛡️
- Request Aggregation →
- need user + orders?
- Gateway calls both ✅
- One request. Two services 🎯
- Service Discovery
- Services start and stop
- dynamically in Kubernetes ⚙️
- Service Registry tracks them 👇
- Eureka · Consul · K8s DNS
- Every service registers
- IP + port on startup ✅
- Gateway queries registry
- to find healthy instance 🎯
- API Gateway · Routing · JWT ·
- Rate Limiting · Load Balancing ·
- Eureka · Consul · Kubernetes ·
- Request Aggregation · Kong ·
- NGINX · Circuit Breaker · Zuul
- Frontend knows 1 URL ✅
- Gateway knows 50 services ✅
- Clean separation 🧹
- That's API Gateway 🚪
- 💬 Comment 'PDF' below 👇
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1221" name="q-1221"></a>
### Question 1221: Who Controls the Internet's Domain Names?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2889363608067378/)* · [⬆ Top](#top)

- Every website you visit, every API you call, every domain you buy — all of it runs under one governing body most engineers never think about. Here's what's actually happening 👇
- 🧠 The Answer: ICANN
- Internet Corporation for Assigned Names and Numbers
- The silent authority behind every domain on the internet.
- What ICANN Actually Does
- → Manages the global DNS root zone — the top of the entire domain hierarchy.
- → Allocates IP address ranges to Regional Internet Registries (ARIN, APNIC, RIPE).
- → Oversees TLDs — .com, .org, .in, .io — and approves new ones.
- → Ensures no two domains are identical globally — zero conflicts at internet scale.
- ⚙️ How It Works in Practice
- ICANN → Registries → Registrars → You
- → Registry manages the TLD database (Verisign owns .com)
- → Registrar is where you buy (GoDaddy, Namecheap, Cloudflare)
- → You lease the domain — ICANN governs the rules underneath
- You don't own myapp.com — you lease the right to use it under ICANN's governance. Miss renewal → domain is gone.
- 🧠 Why It Matters in System Design
- DNS Root Dependency → Every DNS resolution chain starts at ICANN-managed root nameservers. No ICANN — no internet routing.
- TTL & Propagation → When you update DNS records, changes propagate globally across ICANN-coordinated nameservers. Can take up to 48hrs — plan deployments accordingly.
- Global Uniqueness = No Collision → At massive scale, duplicate domains would break routing entirely. ICANN's registry prevents this at the infrastructure level.
- Real Insight
- Most engineers think DNS starts at their registrar.
- It actually starts at ICANN's root zone — 13 root nameserver clusters distributed globally, handling trillions of DNS queries daily.

---

<a id="q-1222" name="q-1222"></a>
### Question 1222: Interviewer asks: — Where is the rider?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1318912443074335/)* · [⬆ Top](#top)

- "Design real time location tracking.
- Rider location updates every second
- on user's screen. How?"
- Here's the answer 👇
- 🔴 Naive Solution — Why it fails
- App asks server every second
- 1 crore rides happening right now 🌍
- 1 crore requests per second 💀
- 📞 Like calling your friend
- every second asking
- "have you left yet?" 😂
- Real Solution — WebSocket 🔌
- You ask → Server answers → Line cuts
- New question → New connection
- Expensive. Slow. Crashes under load ❌
- Phone connects to server ONCE 🔌
- Line stays open permanently ✅
- Server PUSHES location to you
- No asking. No refreshing. No crash.
- 📺 Like live TV —
- tune in once.
- News keeps coming. ✅
- Full System Flow
- Driver Phone
- GPS → lat/lng every 4 seconds 📍
- WebSocket → Kafka Queue 📥
- Millions of updates absorbed.
- Nothing lost. ✅
- Location Service
- Consumes Kafka → updates Redis ⚡
- Redis stores → RiderID: {lat, lng}
- Latest location always in memory
- Server pushes to YOUR phone
- via your open WebSocket 🔌
- Map renders new position instantly
- Smooth. Real time. No refresh ✅
- Why Redis not DB?
- DB hit every 4 seconds
- for 1 crore riders = 💀
- Redis → in memory → microsecond reads
- Only latest location stored ⚡
- DB used only for trip history ✅
- Load Balancer + Sticky Sessions
- Normal LB → routes to any server
- Breaks WebSocket connection 💀
- Fix → Sticky Sessions
- Same user always routed
- to same server ✅
- WebSocket stays alive. Always. 🔌
- 🏠 Like always going to
- same post office branch —
- they already know your file.
- Smooth Movement Secret
- (Dead Reckoning)
- GPS ping every 4 seconds
- But rider moves continuously 🛵
- Map predicts position
- between GPS pings using
- speed + direction algorithm
- Rider glides. Not jumps. ✅
- 🧠 Concepts used:
- WebSocket · HTTP vs WebSocket ·
- Kafka · Redis Cache · GPS Tracking ·
- Connection Registry · Real Time Systems
- This is what Rapido, Uber,
- Ola all use under the hood.
- Now you know 🎯
- system design interview 📌

---

<a id="q-1223" name="q-1223"></a>
### Question 1223: What is They Are Fundamentally, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1999199478138085/)* · [⬆ Top](#top)

- Different Systems
- WhatsApp = real time messenger 💬
- Built for instant back and forth
- Both people online together
- Gmail = async communication 📧
- Built for one way delivery
- Receiver reads whenever they want
- Hours. Days. Weeks later.
- Same problem = completely
- different architecture ✅
- WhatsApp — How Blue
- WhatsApp uses WebSocket 🔌
- Permanent open connection
- between your phone and server
- You open WhatsApp 📱
- Connection established instantly
- Server knows you are online ✅
- Friend sends message 👇
- → Server receives it
- → Delivers to your device
- → Grey double tick (delivered) ✅
- → You open the chat
- → Your app sends READ receipt
- back to server via WebSocket
- → Server notifies sender instantly ⚡
- → Grey ticks → Blue ticks 💙
- Entire flow = milliseconds
- WebSocket = always listening ✅
- Gmail — Why No Blue Ticks
- Email uses SMTP protocol 📧
- Store and forward system
- Server delivers email → done
- Connection closed immediately ❌
- Gmail server has NO idea
- if you opened the email
- No persistent connection
- No WebSocket
- No way to know 😲
- Only way to track email open 👇
- Embed a tiny invisible image
- in the email (tracking pixel) 🔍
- When you open email →
- image loads → server knows ✅
- But this is a PRIVACY violation 😰
- Gmail blocks tracking pixels
- by default for free users
- Your inbox. Your privacy. 🛡️
- Why WhatsApp Can Track
- But Email Cannot
- You installed the app ✅
- You agreed to terms ✅
- Real time connection = tracking
- is part of the product ✅
- Universal protocol (SMTP)
- Anyone can send you email
- You never consented to
- sender tracking your behaviour ❌
- Privacy = fundamental right here 🛡️
- Gmail reserves read receipts
- only for Google Workspace
- professional accounts
- Free Gmail = no read receipts
- By design. Not accident ✅
- 🧠 Concepts used:
- WebSocket · SMTP Protocol ·
- HTTP vs WebSocket · Read Receipts ·
- Tracking Pixel · Persistent Connection ·
- Async vs Sync Communication ·
- Push Notification · Event Driven ·
- Privacy by Design · End to End ·
- Message Queue · Delivery Receipt ·
- Real Time Systems · Protocol Design
- Comment "PDF" i will dm you complete system design.

---

<a id="q-1224" name="q-1224"></a>
### Question 1224: How do you set Timeouts?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1388414713444610/)* · [⬆ Top](#top)

- Set Timeouts
- Every service-to-service call should have a strict timeout. If D doesn't respond within, say, 2 seconds, C should stop waiting instead of holding the request indefinitely.
- This prevents threads and connections from getting exhausted.
- Use Circuit Breaker
- Implement a Circuit Breaker between C and D. If D starts failing or responding slowly, the circuit opens and C temporarily stops calling D. After some time, it allows a few test requests to check whether D has recovered.
- Add Retries Carefully
- For temporary failures, we can retry the request, but retries should be limited—usually with exponential backoff and jitter. Otherwise, if D is already overloaded, thousands of retries can make the situation even worse.
- Use Bulkheads
- Isolate resources used for different downstream services. For example, calls to D should have a separate thread/concurrency pool.
- If D becomes slow, it shouldn't consume all the resources of C and block calls to other healthy services.
- Provide Fallbacks
- If D is unavailable, C shouldn't always fail the entire request. Depending on the business requirement, we can return cached/stale data, a default response, or a graceful "temporarily unavailable" response.
- Control Traffic & Monitor
- Use rate limiting, load shedding, and monitoring to prevent an overloaded D from receiving more traffic.
- At the same time, monitor latency, error rate, timeouts, and circuit-breaker state so the problem can be detected quickly.

---

<a id="q-1225" name="q-1225"></a>
### Question 1225: How do you use the Rate Limiting Concept?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1482331120502543/)* · [⬆ Top](#top)

- Rate limiting controls how many times a client can invoke a specific method within a given time window.
- For example, if the limit is 100 requests per minute per client, the system should allow the first 100 requests and reject additional requests until the limit resets.
- Identify Each Client
- Identify clients using an API key, authenticated user ID, or client ID. Maintain a separate request counter for each client so that one client's requests do not affect another client's limit.
- Choose a Rate Limiting Algorithm
- Select an algorithm based on the requirements:
- Fixed Window: Counts requests within a fixed one-minute interval.
- Sliding Window: Tracks requests over the previous 60 seconds for more accurate limiting.
- Token Bucket: Allows controlled bursts while maintaining an average request rate.
- For a strict limit of N invocations in any rolling 60-second period, a sliding-window algorithm is a good choice.
- Use Redis for Distributed Rate Limiting
- In a distributed application with multiple instances, use Redis to maintain request counters or timestamps.
- Redis provides fast access to shared state, ensuring that all application instances enforce the same rate limit instead of maintaining separate local counters.
- Enforce the Limit Before Executing the Method
- Before executing the method, check the client's request count. If the client is within the limit, record the request and execute the method. Otherwise, reject the request with HTTP 429 — Too Many Requests.
- Include a Retry-After header when appropriate to indicate when the client can retry.
- Make the Implementation Thread-Safe and Configurable
- Use atomic Redis operations or Lua scripts to ensure that checking the limit and recording a request happen atomically. This prevents concurrent requests from exceeding the limit.
- Keep the limit configurable so that different clients or methods can have different thresholds.

---

<a id="q-1226" name="q-1226"></a>
### Question 1226: Ever wondered what happens when an API request is sent multiple times?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2372546930147198/)* · [⬆ Top](#top)

- Same Request. Same Result. No Extra Effect.
- Ever wondered what happens when an API request is sent multiple times? That’s where Idempotency comes in.
- In distributed systems, retries can cause duplicate orders, payments, or transactions. An Idempotency Key ensures repeated requests return the same response without processing the operation again.
- Key takeaway:
- Same Idempotency Key → Same Operation → Same Response
- A must-know concept for System Design, Microservices & Backend interviews.

---

<a id="q-1227" name="q-1227"></a>
### Question 1227: REST API vs GraphQL: Simple or Flexible?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1853703375994827/)* · [⬆ Top](#top)

- REST is simple and standardized. GraphQL is flexible and lets clients request exactly what they need.
- Which one would you choose for your project?
- #RESTAPI #GraphQL #Java #SpringBoot #Microservices SystemDesign CodeWithSushant

---

<a id="q-1228" name="q-1228"></a>
### Question 1228: What is Rate Limiting per Client, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4435126946699288/)* · [⬆ Top](#top)

- Identify clients using an API key, OAuth client ID, or JWT claim and apply limits individually. For example, a client may be allowed 100 requests/second instead of having one global limit for everyone.
- Token Bucket / Leaky Bucket Algorithm
- Use algorithms such as Token Bucket to control request rates. Tokens are generated at a fixed rate, and each request consumes a token. This allows controlled bursts while preventing sustained excessive traffic.
- API Gateway Throttling
- Implement throttling at the API Gateway before requests reach microservices. When a client exceeds its limit, return HTTP 429 – Too Many Requests with a Retry-After header where appropriate.
- Distributed Rate Limiting with Redis
- For multiple gateway instances, maintain rate-limit counters in a distributed store such as Redis. This ensures that limits are enforced consistently across all instances rather than independently on each server.
- Priority & Fairness Controls
- Different customers can have different quotas based on their subscription tier or business priority.
- For example, premium customers might receive higher limits, while a noisy client is throttled without affecting other customers.
- Monitoring + Dynamic Traffic Control
- Monitor request rate, 429 responses, latency, CPU, and queue depth using tools such as Prometheus/Grafana.
- If traffic spikes, use backpressure, circuit breakers, queues, or temporary throttling to prevent cascading failures.

---

<a id="q-1229" name="q-1229"></a>
### Question 1229: How do you use a Unique Event ID?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1373195388197790/)* · [⬆ Top](#top)

- Generate a unique eventId for every order event and include it in the Kafka message. The Payment Service can use this ID to identify whether the event has already been processed.
- Maintain a Processed-Events Table
- Create a database table such as processed_events with a unique constraint on eventId. Before processing the payment, check whether the event already exists. If it exists, skip the message.
- Make Payment Processing Idempotent
- Use a unique orderId or paymentId as an idempotency key. Even if the same request reaches the Payment Service multiple times, the service should produce the same final result without charging the customer twice.
- Use a Database Transaction
- Process the payment and record the event in the same database transaction. This ensures that either both operations succeed or both roll back, preventing inconsistent states.
- Handle Kafka Offset Carefully
- Commit the Kafka offset only after successful processing. If processing fails, Kafka can redeliver the message. Since the consumer is idempotent, redelivery won't result in a duplicate payment.
- Use Kafka Producer Idempotence Where Applicable
- Enable Kafka producer idempotence using enable.idempotence=true to prevent producer retries from creating duplicate records.
- However, this doesn't replace consumer-side idempotency, so the Payment Service should still handle duplicates.

---

<a id="q-1230" name="q-1230"></a>
### Question 1230: Migrating from REST-based Communication to gRPC Between Microservices — How does it work and what are the k...

> *Source: [Codewithsushant](https://www.facebook.com/reel/2259057678183953/)* · [⬆ Top](#top)

**Full Question:** Migrating from REST-based Communication to gRPC Between Microservices — How does it work and what are the key takeaways?

- Identify Suitable Services for Migration
- Start by identifying internal microservices that have high-frequency communication or require low latency.
- Since gRPC is optimized for service-to-service communication, migrating these services first provides the greatest performance benefits while minimizing risk.
- Define Contracts Using Protocol Buffers (Protobuf)
- Replace REST endpoints with .proto files that define service methods and request/response messages.
- Protobuf acts as a contract between services, ensuring strong typing, better versioning, and automatic code generation for multiple programming languages.
- Adopt a Gradual Migration Strategy
- Avoid migrating all services at once. Introduce gRPC incrementally by allowing REST and gRPC to coexist during the transition.
- This phased approach reduces downtime, enables backward compatibility, and allows teams to validate functionality before fully switching.
- Implement gRPC Clients and Server-Side Support
- Generate client and server code from the Protobuf definitions and integrate them into the respective microservices.
- Configure secure communication using TLS and implement authentication, authorization, and error handling to maintain reliability and security.
- Update Service Discovery, Monitoring, and Observability
- Ensure that service discovery mechanisms, load balancing, logging, tracing, and monitoring tools support gRPC traffic.
- Integrating observability solutions helps monitor performance, detect failures, and troubleshoot distributed service interactions effectively.
- Test Performance and Roll Out Incrementally
- Perform comprehensive functional, integration, and performance testing to compare gRPC with the existing REST implementation.
- Once validated, gradually shift production traffic to gRPC, monitor system health, and retire REST endpoints only after confirming a stable migration.

---

<a id="q-1231" name="q-1231"></a>
### Question 1231: How would you implement distributed rate limiting across multiple API Gateway instances?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1526117665379590/)* · [⬆ Top](#top)

- Answer (Interview Ready):
- Use a Centralized Store (Redis)
- Instead of maintaining rate limits in each API Gateway's local memory, I would use a centralized data store like Redis.
- Every gateway instance reads and updates the same request counter, ensuring the rate limit is enforced consistently across all instances.
- Since Redis is in-memory, it provides extremely fast read/write operations, making it ideal for high-traffic systems.
- Implement a Sliding Window or Token Bucket Algorithm
- I would use the Sliding Window Counter or Token Bucket algorithm to control incoming requests.
- These algorithms provide accurate rate limiting while allowing short traffic bursts without overwhelming the system.
- For example, each user can make 100 requests per minute, and any request beyond that is rejected.
- Ensure Atomic Updates
- Since multiple API Gateway instances may update the same counter simultaneously, I would use Redis atomic commands (INCR, EXPIRE) or Lua scripts.
- This prevents race conditions and guarantees that request counts remain accurate even under heavy concurrent traffic.
- Apply Rate Limits Per Client
- I would identify clients using API Key, User ID, OAuth Token, or IP Address.
- Different rate limits can be configured for different user tiers.
- Free Users: 100 requests/minute
- Premium Users: 1000 requests/minute
- This ensures fair resource utilization while supporting business requirements.
- Return Proper HTTP Response
- When the limit is exceeded, the gateway should immediately return HTTP 429 (Too Many Requests).
- It should also include useful response headers such as:
- X-RateLimit-Limit
- X-RateLimit-Remaining
- These headers help clients know when they can safely retry their requests.

---

<a id="q-1232" name="q-1232"></a>
### Question 1232: Idempotency isn't about preventing retries—it's about making retries safe — How does it work and what are t...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1329092556062209/)* · [⬆ Top](#top)

**Full Question:** Idempotency isn't about preventing retries—it's about making retries safe — How does it work and what are the key takeaways?

- Send the same request multiple times, get the same result every time. No duplicate orders, no double payments, no unexpected side effects. That's how reliable APIs are built.

---

<a id="q-1233" name="q-1233"></a>
### Question 1233: What is One routes. One balances, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1921901408507411/)* · [⬆ Top](#top)

- API Gateway + Load Balancer = Scalable systems done right. 🚀

---

<a id="q-1234" name="q-1234"></a>
### Question 1234: What is Stabilize the system immediately, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/945043788146156/)* · [⬆ Top](#top)

- First priority is to stop the failure from spreading. I would isolate the failing service by using timeouts, circuit breakers, or temporarily disabling dependent calls.
- This prevents other services from waiting indefinitely or failing in a chain reaction.
- Apply circuit breakers and fail fast
- Implement a circuit breaker pattern so that once a service is detected as unhealthy, calls to it are automatically blocked for a period of time. Instead of repeated retries, the system fails fast and conserves resources.
- Introduce graceful degradation
- Not every feature needs to go down with the service. I would design fallback mechanisms such as cached data, default responses, or limited functionality so users still get a partial but usable experience.
- Use bulkheads (isolation)
- Separate critical components into isolated pools (threads, connections, or containers). This ensures that failure in one part does not exhaust all resources and impact the entire system.
- Control retries with backoff
- Uncontrolled retries can amplify failure. I would implement exponential backoff and jitter so retries are spaced out and do not overload the failing service further.
- Rate limiting and load shedding
- If the system is under heavy load, I would limit incoming traffic and drop non-essential requests. This protects core functionality and keeps the system responsive.
- Health checks and auto-recovery
- Continuous monitoring and health checks help detect failures quickly. Automated recovery strategies (like restarting instances or scaling healthy nodes) reduce downtime.

---

<a id="q-1235" name="q-1235"></a>
### Question 1235: What is 1 Retry only on transient failures, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1324360222880396/)* · [⬆ Top](#top)

- Retry requests only for temporary issues like timeouts, network errors, or server (5xx) failures. Avoid retrying client errors (4xx) since they won’t succeed on retry.
- 2 Use exponential backoff
- Increase the delay between retries (e.g., 100ms → 200ms → 400ms). This reduces load on the failing service and allows recovery time.
- 3 Add jitter (random delay)
- Include a small random delay with each retry to prevent multiple services retrying simultaneously and causing traffic spikes.
- 4 Limit the number of retries
- Define a maximum retry count (usually 3–5 attempts) to avoid infinite loops and excessive resource consumption.
- 5 Ensure idempotency
- Make sure repeated requests do not create duplicate side effects (e.g., duplicate transactions or records).
- 6 Combine with circuit breaker
- Stop retries when a service is consistently failing by using a circuit breaker, which improves overall system stability.

---

<a id="q-1236" name="q-1236"></a>
### Question 1236: What is API protocols are not one-size-fits-all, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1592426455607888/)* · [⬆ Top](#top)

- Use REST for simple HTTP APIs, gRPC for high-performance internal services, GraphQL when clients need specific data, SOAP for legacy XML systems, WebSockets for real-time two-way communication, and MQTT for lightweight messaging.

---

[⬅ Prev: Page 13](04-messaging-kafka-event-driven-systems-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 15 ➡](05-apis-web-protocols-computer-networking-p2.md)
