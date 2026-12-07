<a id="top"></a>
# 1. System Design & Distributed Architecture (Part 3 of 5)

[⬅ Prev: Page 2](01-system-design-distributed-architecture-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 4 ➡](01-system-design-distributed-architecture-p4.md)

- **Page:** 3 of 33 | **Questions:** `Q201–Q300` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q1–100`)](01-system-design-distributed-architecture-p1.md) · [Part 2 (`Q101–200`)](01-system-design-distributed-architecture-p2.md) · **Part 3 (`Q201–300`)** · [Part 4 (`Q301–400`)](01-system-design-distributed-architecture-p4.md) · [Part 5 (`Q401–480`)](01-system-design-distributed-architecture-p5.md)

<details>
<summary><strong>📑 Questions on This Page (Q201–Q300)</strong> — click to expand jump links</summary>

201. [Question 201: Why doesn’t Instagram crash when you keep scrolling forever?](#q-201)
202. [Question 202: It can be only if you deploy a single load balancer — How does it work and what are the key takeaways?](#q-202)
203. [Question 203: Not coincidence — it’s backend systems and ad pipelines at work — How does it work and what are the key tak...](#q-203)
204. [Question 204: What are the key engineering takeaways from this video?](#q-204)
205. [Question 205: You have two ropes. Each burns for exactly 60 minutes, but unevenly. With only a lighter, how do you measur...](#q-205)
206. [Question 206: Why does “hello” == “hello” return true, but new String “hello” == “hello” return false?](#q-206)
207. [Question 207: Follow-up: "greater than or equal"?](#q-207)
208. [Question 208: Uber finds your driver in seconds and changes surge pricing in real time — How does it work and what are th...](#q-208)
209. [Question 209: WhatsApp can't read your messages, yet "Delete for Everyone" works — How does it work and what are the key ...](#q-209)
210. [Question 210: Internet slows down, YouTube drops 1080p to 360p, and the video keeps playing — How does it work and what a...](#q-210)
211. [Question 211: Count pairs A before G in ONE pass — How does it work and what are the key takeaways?](#q-211)
212. [Question 212: The real question is: how do you hand out codes with no collisions?](#q-212)
213. [Question 213: Max subarray sum in O n time, O 1 space — How does it work and what are the key takeaways?](#q-213)
214. [Question 214: Coin Change: fewest coins for an amount. Greedy looks right... until it isn't. — return dp amount amount ?](#q-214)
215. [Question 215: Print 1,2,3,4,5 in order, but your loop can run only n/2 times — How does it work and what are the key take...](#q-215)
216. [Question 216: Why is StringBuilder faster than String?](#q-216)
217. [Question 217: String: "abcabcbb" — find the LONGEST substring with NO repeating characters — How does it work and what ar...](#q-217)
218. [Question 218: How do you deploy a new API version. ZERO downtime?](#q-218)
219. [Question 219: So why do companies still buy massive, expensive single machines?](#q-219)
220. [Question 220: Checking odd/even using % 2 works — but bitwise AND is faster — How does it work and what are the key takea...](#q-220)
221. [Question 221: Check if a Number is a Power of 2 — in O 1 Time — How does it work and what are the key takeaways?](#q-221)
222. [Question 222: Does Adding More Servers Always Reduce Latency?](#q-222)
223. [Question 223: Microservices: Everyone Uses It by Default — But Should You?](#q-223)
224. [Question 224: Swap Two Numbers WITHOUT a Third Variable — How does it work and what are the key takeaways?](#q-224)
225. [Question 225: The Surgeon Riddle — did you get it?](#q-225)
226. [Question 226: What is Airplane mode ON ✈️, and how does it work?](#q-226)
227. [Question 227: DDoS Distributed Denial of Service is when attackers send millions of fake requests from many machines... —...](#q-227)
228. [Question 228: Count elements with at least 1 element greater than itself 🔢 — 3 → anything 3?](#q-228)
229. [Question 229: How Does the System Decide Which Server Gets Your Request?](#q-229)
230. [Question 230: Step 1: Think Like This Simple — does your system fail too?](#q-230)
231. [Question 231: Step 1: Think Like This Simple — now what happens?](#q-231)
232. [Question 232: You used consistent hashing... but system is STILL unbalanced — So what happens?](#q-232)
233. [Question 233: How many virtual nodes should one server have?](#q-233)
234. [Question 234: Where is consistent hashing actually used?](#q-234)
235. [Question 235: When should you use Sharding vs Consistent Hashing?](#q-235)
236. [Question 236: How does WhatsApp deliver messages instantly at scale?](#q-236)
237. [Question 237: Why doesn’t Netflix crash when millions of people watch at the same time?](#q-237)
238. [Question 238: How does Google Maps find the fastest route in seconds?](#q-238)
239. [Question 239: You shared a reel 📱 — WHAT IS EVENTUAL CONSISTENCY?](#q-239)
240. [Question 240: What is RAPIDO — STATIC OTP, and how does it work?](#q-240)
241. [Question 241: How do you identify Bottlenecks and Scaling Requirements?](#q-241)
242. [Question 242: How does Spotify handle millions of users streaming music simultaneously?](#q-242)
243. [Question 243: What is Load Balancer in System Design ⚖️, and how does it work?](#q-243)
244. [Question 244: What is the difference between Synchronous vs Asynchronous in Microservices, and when should you use each?](#q-244)
245. [Question 245: Ever wondered how a banking application handles millions of users, secure transactions, and real-time payme...](#q-245)
246. [Question 246: What is the difference between Synchronous vs Asynchronous — Know when to wait and when to work in parallel...](#q-246)
247. [Question 247: What is CQRS in a nutshell, and how does it work?](#q-247)
248. [Question 248: What is Global Exception Handling in Spring Boot, and how does it work?](#q-248)
249. [Question 249: API Gateway vs Load Balancer — What’s the difference?](#q-249)
250. [Question 250: Ever wondered how UPI actually works behind the scenes?](#q-250)
251. [Question 251: Top 10 Microservices Design Patterns every developer should know — How does it work and what are the key ta...](#q-251)
252. [Question 252: How does Netflix scale to millions of users?](#q-252)
253. [Question 253: Ever wondered how Spotify streams millions of songs seamlessly?](#q-253)
254. [Question 254: What is Zoom System Design, simplified, and how does it work?](#q-254)
255. [Question 255: What is Circuit Breaker, and how does it work?](#q-255)
256. [Question 256: Which consistency level do you use most often?](#q-256)
257. [Question 257: How do you use API calls for real-time and frequently changing data?](#q-257)
258. [Question 258: What is Billions of users. Millions of videos, and how does it work?](#q-258)
259. [Question 259: What do you prefer for your projects?](#q-259)
260. [Question 260: Which microservice component do you find most challenging?](#q-260)
261. [Question 261: Still confused between HLD and LLD?](#q-261)
262. [Question 262: Analyze the Monolith and Identify Business Domains — How does it work and what are the key takeaways?](#q-262)
263. [Question 263: Understanding CQRS Command Query Responsibility Segregation in under a minute — How does it work and what a...](#q-263)
264. [Question 264: How do you use the Saga Pattern – Break the distributed workflow into smaller transactions and define a...?](#q-264)
265. [Question 265: What is Centralized Data Collection, and how does it work?](#q-265)
266. [Question 266: Ensuring Eventual Consistency in a Distributed System — How does it work and what are the key takeaways?](#q-266)
267. [Question 267: What is Understand the Problem, and how does it work?](#q-267)
268. [Question 268: What is Mastering Saga Pattern in Microservices, and how does it work?](#q-268)
269. [Question 269: Stop mixing reads & writes like a beginner — How does it work and what are the key takeaways?](#q-269)
270. [Question 270: Stop storing data... Start storing HISTORY! — Want to know what happened?](#q-270)
271. [Question 271: Is your monthly report missing the last day?](#q-271)
272. [Question 272: Selecting only City with no aggregates?](#q-272)
273. [Question 273: Ever wondered what actually happens after you tap Buy Now?](#q-273)
274. [Question 274: What is Semi-joins and anti-joins made simple, and how does it work?](#q-274)
275. [Question 275: What is One-to-many joins can multiply rows, and how does it work?](#q-275)
276. [Question 276: Conditional running count is useful when you want to count only selected rows cumulatively — How does it wo...](#q-276)
277. [Question 277: Most people learn list comprehensions by memorizing the syntax — How does it work and what are the key take...](#q-277)
278. [Question 278: Basic data structures are easier when you connect them to real life — How does it work and what are the key...](#q-278)
279. [Question 279: COUNT DISTINCT is used when you want unique values only — How does it work and what are the key takeaways?](#q-279)
280. [Question 280: What is COUNT and COUNT column may look similar, and how does it work?](#q-280)
281. [Question 281: NOT IN and NOT EXISTS both help you find missing records — How does it work and what are the key takeaways?](#q-281)
282. [Question 282: UNION and UNION ALL both combine results from multiple SELECT queries — but they behave differently — How d...](#q-282)
283. [Question 283: CROSS JOIN creates every possible combination between two tables — How does it work and what are the key ta...](#q-283)
284. [Question 284: SELF JOIN is used when a table needs to connect back to itself — How does it work and what are the key take...](#q-284)
285. [Question 285: What is ROLLUP makes subtotals automatic, and how does it work?](#q-285)
286. [Question 286: LEAD helps you look forward in your data — How does it work and what are the key takeaways?](#q-286)
287. [Question 287: EXISTS is perfect when you only need to check whether related rows are present — How does it work and what ...](#q-287)
288. [Question 288: OUTER APPLY is the safer choice when you want to keep every row from the main table — How does it work and ...](#q-288)
289. [Question 289: Elasticsearch — How Search Really Works 🔍 — How does it work and what are the key takeaways?](#q-289)
290. [Question 290: Linux Boot Process — Explained Step by Step 🐧⚙️ — How does it work and what are the key takeaways?](#q-290)
291. [Question 291: Finding Missing Records with LEFT JOIN + IS NULL 🔍 — How does it work and what are the key takeaways?](#q-291)
292. [Question 292: What is the difference between LEFT JOIN Filtering Pitfall WHERE vs ON Clause , and when should you use each?](#q-292)
293. [Question 293: com/spreadsheets/d/1bG61 UUobKemSLPkiw-txc2wYvkObS9y/edit?](#q-293)
294. [Question 294: What is The IF Function, and how does it work?](#q-294)
295. [Question 295: But can I use cell references to get the same result?](#q-295)
296. [Question 296: What happens when your simple website starts getting more and more users?](#q-296)
297. [Question 297: Back-of-the-envelope estimation se pata chalta hai ki actual bottleneck kahan hai: — YouTube ko design karn...](#q-297)
298. [Question 298: Ab baat karte hain ek deceptively simple problem ki: 3 GB video upload kaise hoga?](#q-298)
299. [Question 299: Now a rider has booked the system and the driver has sent a ride request But the driver has not seen the no...](#q-299)
300. [Question 300: How do you handle 100,000+ concurrent users during flash-sale traffic spikes?](#q-300)

</details>

---

<a id="q-201" name="q-201"></a>
### Question 201: Why doesn’t Instagram crash when you keep scrolling forever?

> *Source: [BlackCask](https://www.facebook.com/reel/1670853054083890/)* · [⬆ Top](#top)

- Interviewer : Why doesn’t Instagram crash when you keep scrolling forever?
- Layman language -
- Instagram doesn’t load all posts at once.
- It loads small chunks, only when you scroll.
- Old posts are removed from memory, new ones are fetched.
- That’s why you can scroll forever without the app crashing.
- System Design concept
- Instagram uses pagination + lazy loading.
- 🔹 Loads posts in batches (e.g., 10–20 at a time) 🔹 Uses a cursor / last post ID, not page numbers 🔹 Fetches next data only when you reach the bottom 🔹 Old posts are discarded from memory 🔹 Images/videos come via CDN, not the main server
- Result: Low memory usage, no server explosion, smooth infinite scroll

---

<a id="q-202" name="q-202"></a>
### Question 202: It can be only if you deploy a single load balancer — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1629712611799802/)* · [⬆ Top](#top)

- It can be only if you deploy a single load balancer.
- In real production systems, this risk is removed by using multiple load balancers (active-active or active-passive), DNS-based failover, or cloud-managed load balancers that run across multiple availability zones.
- This way, even if one load balancer fails, traffic is automatically routed to a healthy one and the system continues to operate without downtime.

---

<a id="q-203" name="q-203"></a>
### Question 203: Not coincidence — it’s backend systems and ad pipelines at work — How does it work and what are the key tak...

> *Source: [BlackCask](https://www.facebook.com/reel/2007161756682611/)* · [⬆ Top](#top)

**Full Question:** Not coincidence — it’s backend systems and ad pipelines at work — How does it work and what are the key takeaways?

- 1 Collects Your Actions (Event Streaming)
- Cookies tracking - They drop cookies in your browser or app. Cookie Id, logged in user id, advertising id .
- Tracks searches, clicks, views, likes — even off-platform activity.
- Example: You search “Amaterdam flights” - event is collected instantly.
- Tech: Kafka / RabbitMQ to stream events in real time.
- 2 Stores User Profiles (Distributed Database)
- Builds and updates your interest profile at scale.
- Example: interest = travel, flights, Amsterdam.
- Tech: Distributed databases for fast reads & writes.
- 3 Predicts Interests (Machine Learning)
- Models predict what ads you’re likely to engage with.
- Example: Travel searches → hotel & flight ads.
- Tech: ML pipelines running continuously.
- 4 Chooses the Best Ad (Ad Ranking)
- Advertisers compete; most relevant ad wins instantly.
- Example: Hotel app beats airline based on relevance + bid.
- Tech: Real-time auctions, low-latency ad servers.
- 5 Learns From Your Behavior (Feedback Loop)
- Clicks, skips, time spent improve future predictions.
- Example: Skip flights → see hotel deals next time.
- Tech: Continuous model retraining.
- 6 Scales for Billions (System Design)
- Handles millions of users without slowing down.
- Example: Peak searches, ads still load instantly.
- Tech: Horizontal scaling, caching, load balancers.
- Summary : Its real time data streaming + identity graphs + ML + ad auctions

---

<a id="q-204" name="q-204"></a>
### Question 204: What are the key engineering takeaways from this video?

> *Source: [BlackCask](https://www.facebook.com/reel/1574666803729641/)* · [⬆ Top](#top)

- Hi all, I am a software engineer working in Singapore. I am in my mid-20s. I have started my long time dream of content creation. Finally, I started my journey from December 2020. I will spend 3% of my time on post.
- I will take a take, I will start my lifestyle and travel. I will try and move. I am not good in editing, so most of the content will be raw. Follow me and let's see where this content creation journey takes us.

---

<a id="q-205" name="q-205"></a>
### Question 205: You have two ropes. Each burns for exactly 60 minutes, but unevenly. With only a lighter, how do you measur...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1453608650247356/)* · [⬆ Top](#top)

**Full Question:** You have two ropes. Each burns for exactly 60 minutes, but unevenly. With only a lighter, how do you measure exactly 45 minutes?

- Interviewer: You have two ropes. Each burns for exactly 60 minutes, but unevenly. With only a lighter, how do you measure exactly 45 minutes?
- Key idea: a rope lit at BOTH ends burns out in exactly half the time, even if it burns unevenly.
- At time 0: light Rope A at both ends and Rope B at one end.
- Rope A burns out at 30 minutes.
- At that moment, light the other end of Rope B. It has 30 minutes left, now burning from both ends.
- Rope B finishes in 15 more minutes.
- 30 + 15 = 45 minutes ✅

---

<a id="q-206" name="q-206"></a>
### Question 206: Why does “hello” == “hello” return true, but new String “hello” == “hello” return false?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1931363454908723/)* · [⬆ Top](#top)

- Interviewer: Why does “hello” == “hello” return true, but new String(“hello”) == “hello” return false?
- Here’s the answer 👇
- String literals live in the String Pool. Both “hello” literals point to the same pooled object, so == returns true.
- new String(“hello”) forces a brand-new object on the heap, outside the pool. Different reference, so == returns false.
- == checks references (same object?). .equals() checks content (same characters?).
- Rule: always use .equals() to compare Strings.
- Bonus: intern() returns the pooled reference, so new String(“hello”).intern() == “hello” is true.

---

<a id="q-207" name="q-207"></a>
### Question 207: Follow-up: "greater than or equal"?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1106959591967553/)* · [⬆ Top](#top)

- Leaders in an Array: find every element greater than everything on its right. O(n2) → O(n) 👇
- Brute force: for each element, scan everything to its right. Nested loops = O(n2).
- Carry forward trick: start from the RIGHT.
- The last element is always a leader. Set max = last element.
- Move left. If arr[i] > max, it's a leader. Update max.
- Otherwise, skip it.
- Leaders come out in reverse order, so reverse the result at the end.
- Dry run on [16, 17, 4, 3, 5, 2]:
- Reverse → 17, 5, 2
- Time: O(n) | Extra space: O(1)
- Follow-up: "greater than or equal"? Change > to >=.

---

<a id="q-208" name="q-208"></a>
### Question 208: Uber finds your driver in seconds and changes surge pricing in real time — How does it work and what are th...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1590552649506905/)* · [⬆ Top](#top)

**Full Question:** Uber finds your driver in seconds and changes surge pricing in real time — How does it work and what are the key takeaways?

- Uber finds your driver in seconds and changes surge pricing in real time. How? 👇
- Drivers send GPS pings every few seconds. They are kept in memory, not in a slow database.
- The map is split into cells (geohash or H3 hexagons). Nearby drivers = your cell + its neighbours. No scanning every driver.
- Candidates are ranked by ETA on the road network, not straight-line distance.
- The offer goes to one driver at a time with a timeout. A state machine + lock stops one driver being given to two riders.
- Surge: per cell, compare demand (requests) vs supply (free drivers) over a short window, using a streaming pipeline (Kafka).
- The multiplier is smoothed over time and neighbouring cells, then cached.

---

<a id="q-209" name="q-209"></a>
### Question 209: WhatsApp can't read your messages, yet "Delete for Everyone" works — How does it work and what are the key ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2274263303306624/)* · [⬆ Top](#top)

**Full Question:** WhatsApp can't read your messages, yet "Delete for Everyone" works — How does it work and what are the key takeaways?

- WhatsApp can't read your messages, yet "Delete for Everyone" works. How? 👇
- The trick: delete is just another encrypted message.
- Every message has a unique ID.
- You tap Delete for Everyone. Your app sends a new encrypted "revoke" message that points to that message ID.
- The server forwards it like any other message. It can't read it, and it doesn't need to.
- The recipient's app decrypts it and replaces the original with "This message was deleted".
- Offline? The revoke waits in the queue and applies when they reconnect.
- The server only routes. The deletion happens on the device.
- Limits: time window, screenshots, forwards and backups can't be undone.

---

<a id="q-210" name="q-210"></a>
### Question 210: Internet slows down, YouTube drops 1080p to 360p, and the video keeps playing — How does it work and what a...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2381496149268082/)* · [⬆ Top](#top)

**Full Question:** Internet slows down, YouTube drops 1080p to 360p, and the video keeps playing — How does it work and what are the key takeaways?

- Internet slows down, YouTube drops 1080p to 360p, and the video keeps playing. It's called Adaptive Bitrate Streaming 👇
- The video is encoded into many qualities (240p to 4K). This is the "bitrate ladder".
- Each quality is cut into small chunks of a few seconds.
- A manifest file (DASH/HLS) lists every chunk and quality.
- The player downloads chunk by chunk over plain HTTP, from a nearby CDN server.
- It keeps measuring download speed and buffer level. Speed drops? The next chunk is requested in 360p.
- Chunks start at keyframes, so the switch is seamless.
- The player decides, not the server. Quality drops a little so the video never freezes.

---

<a id="q-211" name="q-211"></a>
### Question 211: Count pairs A before G in ONE pass — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2106731000214241/)* · [⬆ Top](#top)

- Count pairs (A before G) in ONE pass. Here's the trick 👇
- Brute force: for every 'A', scan the rest for 'G'. O(n2).
- Carry forward idea: every 'G' forms a pair with ALL the 'A's that came before it.
- Keep countA = 0, ans = 0
- See 'A' → countA++
- See 'G' → ans += countA
- Dry run on "ABCGAG":
- Time: O(n) | Space: O(1)
- Pro tip: use long for ans. The count can overflow int on large strings.

---

<a id="q-212" name="q-212"></a>
### Question 212: The real question is: how do you hand out codes with no collisions?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2187250918540431/)* · [⬆ Top](#top)

- 7 characters sounds tiny. It isn't. 🔥
- Base62 (a-z, A-Z, 0-9) gives 62^7 = about 3.5 trillion codes. Billions of links use only a small slice.
- Don't cut a hash of the URL. A shortened hash collides.
- Use a unique number per link and convert it to Base62.
- One global counter is a bottleneck. Give each app server a range (say 1 million IDs) and let it hand them out locally. No clashes, no DB check per link.
- Sequential codes are guessable. If that matters, scramble the ID reversibly.
- If 7 ever fills up, move to 8 characters. Old links keep working.
- Interview answer: counter + Base62 + ID ranges.

---

<a id="q-213" name="q-213"></a>
### Question 213: Max subarray sum in O n time, O 1 space — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1637894434530783/)* · [⬆ Top](#top)

- Max subarray sum in O(n) time, O(1) space. Two loops = O(n2): about 5 billion steps for n = 105 🤔
- Kadane's idea: at each element, either EXTEND the current subarray or START FRESH here.
- cur = max(x, cur + x)
- best = max(best, cur)
- [-2,1,-3,4,-1,2,1,-5,4] → 6 ✅ ([4,-1,2,1])
- int cur = nums[0], best = nums[0];
- for (int i = 1; i < n; i++) {
- cur = Math.max(nums[i], cur + nums[i]);
- best = Math.max(best, cur);
- 🎯 Catch: all negatives. [-3,-1,-2] → -1, not 0. Start with nums[0], never 0.
- If the sum so far is negative, it only hurts. Drop it.
- ⏱ Time O(n) | Space O(1)

---

<a id="q-214" name="q-214"></a>
### Question 214: Coin Change: fewest coins for an amount. Greedy looks right... until it isn't. — return dp amount amount ?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1747739809866034/)* · [⬆ Top](#top)

**Full Question:** Coin Change: fewest coins for an amount. Greedy looks right... until it isn't. — return dp[amount] > amount ?

- Greedy: coins [1,3,4], amount 6 → 4+1+1 = 3 coins. Best is 3+3 = 2.
- Plain recursion: try every coin at every step. Exponential, same subproblems again and again.
- DP idea: dp[a] = fewest coins for amount a
- dp[a] = min(dp[a - c] + 1) for each coin c <= a
- int[] dp = new int[amount + 1];
- Arrays.fill(dp, amount + 1);
- for (int a = 1; a <= amount; a++)
- for (int c : coins)
- if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
- return dp[amount] > amount ? -1 : dp[amount];
- 🎯 Catches: amount 0 → 0, impossible → -1
- ⏱ Time O(amount × coins) | Space O(amount)

---

<a id="q-215" name="q-215"></a>
### Question 215: Print 1,2,3,4,5 in order, but your loop can run only n/2 times — How does it work and what are the key take...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1096155436393097/)* · [⬆ Top](#top)

**Full Question:** Print [1,2,3,4,5] in order, but your loop can run only n/2 times — How does it work and what are the key takeaways?

- Print [1,2,3,4,5] in order, but your loop can run only n/2 times. How? 🤔
- Brute force: print arr[i] and arr[n-1-i] → 1 5 2 4. Wrong order, middle missed.
- Idea: do 2 prints per iteration.
- for (i = 0; i < n/2; i++) {
- print(arr[2*i]);
- print(arr[2*i+1]);
- if (n % 2 == 1) print(arr[n-1]);
- Dry run (n=5): 2 iterations → (1,2), (3,4), leftover → 5 ✅
- 🎯 Catch: odd length leaves one element after the loop. Handle it!
- ⏱ Time O(n) | Space O(1)

---

<a id="q-216" name="q-216"></a>
### Question 216: Why is StringBuilder faster than String?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1120012394012820/)* · [⬆ Top](#top)

- "Why is StringBuilder faster than String?" It's not just "mutable vs immutable" — here's what's ACTUALLY happening in memory ⚡
- String is immutable — every concatenation creates a BRAND NEW object
- String result = "";
- for (int i = 0; i < 5; i++) {
- result = result + i; // creates a NEW String object EVERY iteration
- What happens under the hood on each "+":
- → A new character array is allocated, sized to hold BOTH old + new content
- → The old content is COPIED into this new array
- → The new piece is appended
- → The OLD String object becomes garbage, waiting to be cleaned up by the GC
- For a loop running n times, this means n new objects, with copying work that grows larger each time — roughly O(n2) total characters copied across the whole loop.
- StringBuilder — ONE mutable internal buffer, resized only when needed
- StringBuilder sb = new StringBuilder();
- sb.append(i); // modifies the SAME internal buffer, no new object
- → Maintains one resizable character array internally
- → append() usually just writes into existing free space in that buffer
- → Only occasionally needs to grow the buffer (and copy), not on EVERY append
- → Total work across the whole loop: roughly O(n), not O(n2)
- So when do you use StringBuffer instead?
- StringBuffer is IDENTICAL to StringBuilder in almost every way — same methods, same internal buffer idea — with ONE difference: StringBuffer's methods are synchronized (thread-safe), StringBuilder's are not.
- Use StringBuilder (default choice): single-threaded code — the vast majority of string-building (loops, building a response, etc.) — faster, no synchronization overhead.
- Use StringBuffer (rare): multiple threads are genuinely appending to the SAME StringBuilder/Buffer instance concurrently, and you need thread-safety without managing locks yourself.
- Key principle: the immutable-vs-mutable distinction is the surface answer.
- The real cost is repeated allocation + copying for String, avoided by StringBuilder's single resizable buffer — and StringBuffer exists purely to add thread-safety on top of that same buffer strategy, at a performance cost most code doesn't need.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-217" name="q-217"></a>
### Question 217: String: "abcabcbb" — find the LONGEST substring with NO repeating characters — How does it work and what ar...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1433159275425604/)* · [⬆ Top](#top)

**Full Question:** String: "abcabcbb" — find the LONGEST substring with NO repeating characters — How does it work and what are the key takeaways?

- String: "abcabcbb" — find the LONGEST substring with NO repeating characters. Answer: 3 (from "abc") ⚡
- Best approach: Sliding Window + HashSet — O(n) time
- How it works:
- Maintain a WINDOW [left, right] that always contains only unique characters, and a HashSet tracking what's currently inside that window.
- For each character at position right:
- → If it's ALREADY in the HashSet, shrink the window from the LEFT (removing characters from the set) until the duplicate is gone
- → Add the current character to the HashSet
- → Update the max length seen so far = right - left + 1
- Example walkthrough — "abcabcbb":
- right=0 'a' → window "a", set{a}, max=1
- right=1 'b' → window "ab", set{a,b}, max=2
- right=2 'c' → window "abc", set{a,b,c}, max=3
- right=3 'a' → DUPLICATE! shrink from left: remove 'a' → window "bca", set{b,c,a}, max=3
- right=4 'b' → DUPLICATE! shrink from left: remove 'b' → window "cab", set{c,a,b}, max=3
- right=5 'c' → DUPLICATE! shrink from left: remove 'c' → window "abc", set{a,b,c}, max=3
- right=6 'b' → DUPLICATE! shrink from left: remove 'a', then 'b' → window "cb", set{c,b}, max=3
- right=7 'b' → DUPLICATE! shrink from left: remove 'c', then 'b' → window "b", set{b}, max=3
- Final answer: 3 ✅
- Why it works:
- The window only ever EXPANDS right or SHRINKS left — each character enters and leaves the window at most once across the whole scan. That's what keeps it O(n) instead of re-checking substrings from scratch.
- Time: O(n) | Space: O(min(n, charset size)) for the HashSet.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-218" name="q-218"></a>
### Question 218: How do you deploy a new API version. ZERO downtime?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1439026174778546/)* · [⬆ Top](#top)

- Deploy a new API version. ZERO downtime. How? ⚡
- Naive: Stop old version → deploy new code → start new version → gap in between = downtime
- Optimal: Rolling Deployment (or Blue-Green) — always keep at least one healthy version serving traffic
- How Rolling Deployment works:
- Assume you have 4 servers behind a Load Balancer, all running v1.
- Take ONE server out of the Load Balancer's rotation (it stops receiving new traffic, but finishes requests already in progress)
- Deploy v2 to that one server, then run a health check to confirm it's working correctly
- Add that server back into rotation — it now serves v2 traffic
- Repeat for the next server, one at a time, until ALL servers are running v2
- At every single moment, at least 3 out of 4 servers are healthy and serving traffic — zero downtime, because the Load Balancer always has somewhere to route requests.
- Alternative — Blue-Green Deployment:
- Instead of upgrading servers one by one, maintain TWO complete environments: "Blue" (current live version) and "Green" (new version, deployed fully but not yet receiving traffic).
- Once Green passes health checks, flip the Load Balancer/DNS to send ALL traffic to Green instantly. If something's wrong, flip back to Blue just as fast.
- Rolling vs Blue-Green:
- → Rolling: cheaper (no duplicate full environment), but a bug in the new version affects SOME users while it's rolling out
- → Blue-Green: instant full cutover and instant rollback, but requires double the infrastructure running simultaneously during the switch
- Key principle: zero downtime means NEVER having a moment where 100% of your capacity is unavailable — always keep enough healthy capacity serving traffic while the new version comes online somewhere else first.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-219" name="q-219"></a>
### Question 219: So why do companies still buy massive, expensive single machines?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1047601894993523/)* · [⬆ Top](#top)

- "Just add more servers — horizontal scaling is infinite!" So why do companies still buy massive, expensive single machines? ⚡
- Horizontal scaling isn't free. It trades one set of problems for another.
- Four real reasons teams still scale vertically:
- Some workloads can't be split across machines
- A single complex database transaction, an in-memory graph algorithm, or a computation where every step depends on the previous one often can't be cleanly divided across servers.
- Splitting it introduces network calls between steps that didn't exist before — often SLOWER than just running it on one powerful machine.
- Network latency vs RAM/CPU speed
- Talking to another server over a network takes MUCH longer than accessing data in local RAM (microseconds vs nanoseconds — often 100-1000x slower). Horizontal scaling adds this network hop between every distributed step.
- Vertical scaling keeps everything on one machine, avoiding that cost entirely.
- Data consistency gets dramatically harder
- On one machine, a transaction is simple — one system, one source of truth.
- Spread across many servers, you now need distributed consensus (2-phase commit, Paxos, Raft) just to keep data consistent — genuinely hard, slow, and complex compared to a single machine's built-in guarantees.
- Operational & coordination complexity
- More servers = more monitoring, more network configuration, more failure modes, more coordination logic (load balancers, service discovery, distributed locks).
- Sometimes a single bigger machine is simply CHEAPER to operate and reason about than a fleet of small ones, especially at moderate scale.
- Key principle: horizontal scaling wins for workloads that are naturally parallel and stateless (web servers, independent API requests).
- Vertical scaling wins for workloads that need tight coordination, low latency between steps, or strong consistency (certain databases, in-memory analytics, single large computations).
- Real answer: it's not "horizontal is always better" — it's "use the right scaling strategy for the workload's actual bottleneck."
- 📸 instagram.com/codenexuswithashish

---

<a id="q-220" name="q-220"></a>
### Question 220: Checking odd/even using % 2 works — but bitwise AND is faster — How does it work and what are the key takea...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1724853835475558/)* · [⬆ Top](#top)

**Full Question:** Checking odd/even using % 2 works — but bitwise AND is faster — How does it work and what are the key takeaways?

- Every number's LAST BIT tells you everything:
- → Last bit = 0 → EVEN
- → Last bit = 1 → ODD
- The trick: n & 1
- If n & 1 == 0 → EVEN
- If n & 1 == 1 → ODD
- Why it works:
- Binary of any even number always ends in 0.
- Binary of any odd number always ends in 1.
- AND-ing with 1 just checks that last bit — no division, no modulo.
- 6 = 110 → 110 & 001 = 000 → EVEN
- 7 = 111 → 111 & 001 = 001 → ODD
- Time: O(1) | Space: O(1)
- Bonus: this is exactly how compilers optimize % 2 under the hood.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-221" name="q-221"></a>
### Question 221: Check if a Number is a Power of 2 — in O 1 Time — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1094663833046558/)* · [⬆ Top](#top)

- Given a number n, determine if it's a power of 2 (1, 2, 4, 8, 16...) — without any loop, in constant time.
- 🔴 Common Approach — Loop (O(log n))
- Keep dividing the number by 2 until it becomes 1, checking for remainder at each step. If any division leaves a remainder, it's not a power of 2.
- Works, but time grows with the size of the number — not O(1) ❌
- Optimized — Bitwise AND Trick (O(1))
- Every power of 2 in binary has EXACTLY ONE bit set (e.g., 4 = 100, 8 = 1000, 16 = 10000).
- Subtracting 1 from a power of 2 flips that single bit to 0 and sets all bits after it to 1 (e.g., 8-1=7 → 0111).
- So: n AND (n-1) will always equal 0 for a power of 2 — because the single set bit in n has no overlap with the flipped bits in (n-1).
- Condition: n is a power of 2 if (n > 0) AND (n & (n-1) == 0)
- n = 8 → binary 1000
- n-1 = 7 → binary 0111
- n & (n-1) = 1000 & 0111 = 0000 → Power of 2 ✅
- n = 10 → binary 1010
- n-1 = 9 → binary 1001
- n & (n-1) = 1010 & 1001 = 1000 (not zero) → NOT a power of 2 ❌
- Why This is O(1)
- Just ONE subtraction + ONE bitwise AND — regardless of how large the number is ⚡
- No loops, no division needed ✅
- Space → O(1) — no extra memory used ✅
- n = 0 → NOT a power of 2 — must explicitly check n > 0, since 0 & (0-1) can behave unexpectedly ⚠️
- n = 1 → IS a power of 2 (2^0 = 1) — works correctly since 1 & 0 = 0 ✅
- Negative numbers → not valid powers of 2, should be excluded with the n > 0 check ✅
- ⚠️ This trick is a favorite in interviews specifically because most candidates default to loops without knowing this O(1) bit trick exists 🎯
- 💬 Comment 'CODE' below 👇
- We'll send you the complete code 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-222" name="q-222"></a>
### Question 222: Does Adding More Servers Always Reduce Latency?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4368217040108019/)* · [⬆ Top](#top)

- It feels intuitive — more servers should mean faster responses. But in distributed systems, adding servers can actually make things slower if done without understanding the underlying bottleneck.
- 🔴 The Common Assumption
- "App is slow → add more servers → problem solved."
- True for some bottlenecks — false for others.
- When More Servers DOES Help
- Bottleneck is CPU/compute-bound and requests are independent — more servers = more parallel processing ✅
- Traffic is horizontally distributable via a load balancer with no shared state ✅
- Stateless services — each server can handle any request independently ✅
- When More Servers Makes Things WORSE
- Shared Database Bottleneck
- If all servers hit the SAME database, adding more app servers just means more concurrent connections fighting for the same DB resources — latency goes UP, not down.
- Network Coordination Overhead
- Distributed systems often need consensus (e.g., leader election, distributed locks). More nodes = more communication rounds = more latency for coordination-heavy operations.
- Increased Network Hops
- More servers can mean requests pass through more layers (load balancer → service → cache → DB) — each hop adds latency, especially across data centers.
- Cache Inconsistency Across Nodes
- More servers with local caches means more cache misses and inconsistency — requests may need extra round-trips to sync state.
- Chatty Microservices
- If a single request fans out to call 10 different services across many servers, more infrastructure just means more network calls — not less.
- The Real Lesson
- Before scaling out, PROFILE the actual bottleneck — is it CPU, I/O, database, or network coordination?
- Adding servers blindly treats the symptom, not the cause 🎯
- Sometimes the fix is a better cache, an optimized query, or reducing service hops — not more machines.
- Why This Matters in Interviews
- Tests if you understand distributed systems trade-offs, not just "scale = better"
- Senior engineers diagnose the bottleneck BEFORE reaching for horizontal scaling 🎯
- Then comment 'SCALE' and we'll send you a complete system design bottleneck-diagnosis checklist 📩

---

<a id="q-223" name="q-223"></a>
### Question 223: Microservices: Everyone Uses It by Default — But Should You?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2588810378225909/)* · [⬆ Top](#top)

- The moment a new project starts, most teams jump to microservices assuming it's the "right" modern approach. But microservices introduce massive complexity that can backfire — especially early on.
- Here's when to actually use it, and when not to.
- 🔴 The Common Mistake
- "We're building something new → let's use microservices from day one."
- This decision is often made without evaluating team size, scale needs, or actual complexity of the problem.
- When You SHOULD Use Microservices
- Large, Complex Domain
- Multiple distinct business capabilities (payments, inventory, notifications) that genuinely need to evolve independently.
- Multiple Teams Working in Parallel
- Different teams own different services — avoids stepping on each other's code and deployment cycles.
- Independent Scaling Needs
- One part of the system (e.g., search) needs to scale massively while others don't — microservices let you scale that piece alone.
- Proven, Stable Domain Boundaries
- You already understand the system well enough to draw clean service boundaries — usually AFTER a monolith has matured.
- Need for Technology Diversity
- Different services genuinely benefit from different languages/databases suited to their specific workload.
- When You Should NOT Use Microservices
- Early-Stage Startup / MVP
- Requirements change constantly — splitting into services too early means constant, painful refactoring across service boundaries.
- Microservices need dedicated DevOps effort — CI/CD pipelines, service discovery, monitoring, distributed tracing — a small team gets buried in operational overhead instead of building features.
- Unclear Domain Boundaries
- If you don't yet know how to split the business logic cleanly, you'll create the wrong boundaries — leading to constant cross-service calls and tightly coupled "distributed monolith" anti-pattern.
- Low Traffic / No Real Scaling Need
- If a single well-structured monolith easily handles your load, microservices add complexity with zero real benefit.
- Debugging & Latency Concerns
- Every service boundary adds network calls — more latency, more failure points, harder debugging (a single request might touch 5 services).
- The Real Lesson
- This approach is often called "Monolith First" — even companies like Amazon and Shopify started this way.
- Why This Matters in Interviews
- Shows you understand trade-offs, not just trendy architecture patterns.
- Senior engineers ask "do we NEED this complexity?" before adding it 🎯
- Then comment 'MICRO' and we'll send you a complete monolith vs microservices decision framework 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-224" name="q-224"></a>
### Question 224: Swap Two Numbers WITHOUT a Third Variable — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1754313175892381/)* · [⬆ Top](#top)

- Given two variables a and b, swap their values without declaring any extra/temporary variable.
- 🔴 The Common Approach (Uses Extra Space)
- Works fine ✅ but uses an extra variable — the question specifically asks to avoid that.
- Approach 1 — Arithmetic (Addition/Subtraction)
- Encode both values into a using addition, then extract them back using subtraction.
- b = a - b (this gives original a)
- a = a - b (this gives original b)
- Walkthrough — a=5, b=10
- Step 1: a = 5 + 10 = 15
- Step 2: b = 15 - 10 = 5 (original a)
- Step 3: a = 15 - 5 = 10 (original b)
- Result: a=10, b=5 ✅ Swapped!
- ⚠️ Risk: can cause integer overflow for very large numbers 💀
- Approach 2 — XOR (Bitwise, No Overflow Risk)
- XOR has a special property: x ^ x = 0 and x ^ 0 = x — this lets us swap without overflow.
- Step 1: a = 0101 ^ 1010 = 1111 (15)
- Step 2: b = 1111 ^ 1010 = 0101 (5 → original a)
- Step 3: a = 1111 ^ 0101 = 1010 (10 → original b)
- Why XOR is Preferred
- No overflow risk (unlike addition/subtraction) ✅
- Works for integers, no data type limitations ✅
- Slightly faster at the hardware level (bitwise ops are cheap) ✅
- a and b point to the SAME memory location → XOR trick sets both to 0 ❌ — always check if (a != b) before applying XOR swap
- Works only for integer types — doesn't apply directly to floats/objects
- Why Interviewers Ask This
- Tests whether you know classic bit manipulation tricks
- Tests awareness of edge cases (same memory reference) — most candidates forget this one 🎯
- 💬 Comment 'CODE' below 👇
- We'll send you the complete code for both approaches 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-225" name="q-225"></a>
### Question 225: The Surgeon Riddle — did you get it?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1096002809551686/)* · [⬆ Top](#top)

- A boy is in a car crash with his father. The father dies. The boy needs emergency surgery. The surgeon says: 'I can't operate — he's my son.'
- The answer: the surgeon is his mother.
- Sounds simple once you hear it, right? But most people take a few seconds (or fail entirely) because of one thing — an unconscious assumption that 'surgeon' = male. This isn't a logic puzzle. It's a bias test.
- This riddle went viral in psychology studies to show how deeply schemas (mental shortcuts) shape our thinking — even when we consciously don't hold that bias.
- Same thing happens in coding — we assume the 'obvious' solution (like O(n2) brute force) before questioning if there's a smarter approach hiding in plain sight.

---

<a id="q-226" name="q-226"></a>
### Question 226: What is Airplane mode ON ✈️, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1038805145537634/)* · [⬆ Top](#top)

- Maps still tracking you 📍
- No internet. No towers.
- How? Here's the answer 👇
- 🔴 Common Misconception
- Internet = location ❌
- No internet = no location ❌
- GPS and internet are
- TWO separate technologies 🧠
- How GPS Works
- 30+ satellites orbit
- Earth at 20,200 km 🛸
- Your phone receives signals
- from minimum 4 satellites 📡
- Each signal has timestamp
- Phone calculates time difference
- between all 4 signals 👇
- Converts to exact position ✅
- Accuracy → 3–5 metres 🎯
- This is Trilateration 🧠
- Why Airplane Mode
- Doesn't Stop GPS
- GPS only RECEIVES signals 📡
- Never transmits anything ✅
- Airplane mode blocks
- transmitting radios only ❌
- GPS receiver stays ON ✅
- GPS vs A-GPS
- Talks directly to satellites
- Works in airplane mode ✅
- Cold start → 30–60 seconds
- Uses internet to speed up
- satellite lock → 1–3 seconds ✅
- Needs internet for this only
- Pure GPS works without ✅
- Why Maps Still Works
- GPS chip → your location ✅
- Works offline always
- Map tiles → visual map 🗺️
- Download offline in advance
- GPS dot moves on
- locally stored map 🎯
- GPS · A-GPS · Trilateration ·
- Dead Reckoning · Satellite Signal ·
- Offline Maps · Cold Start ·
- Accelerometer · Gyroscope
- GPS only receives 📡
- Never transmits ✅
- Airplane mode cannot stop it 🛸
- 💬 Comment 'PDF' below 👇
- 📸 instagram.com/codenexuswithashish
- distributedsystems intervie

---

<a id="q-227" name="q-227"></a>
### Question 227: DDoS Distributed Denial of Service is when attackers send millions of fake requests from many machines... —...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1295038362615011/)* · [⬆ Top](#top)

**Full Question:** DDoS (Distributed Denial of Service) is when attackers send millions of fake requests from many machines... — How does it work and what are the key takeaways?

- DDoS (Distributed Denial of Service) is when attackers send millions of fake requests from many machines to overwhelm your API, so real users can’t get served.
- Ways to protect the system👇
- Rate Limit Requests
- Limit how many calls each client can send, so bots can’t flood you.
- Example: Like allowing only 5 people per minute at an ATM so one person can’t block everyone.
- Block Bad Traffic at the Network Edge
- Drop malicious IPs before they reach your servers.
- Example: Like stopping unwanted visitors at the main gate instead of your front door.
- CDN Absorbs the Attack
- Use Cloudflare/Akamai etc to handle huge spikes globally.
- Example: Instead of one shop facing 1M customers, the load spreads across 1,000 branches.
- Web Application Firewall (WAF)
- Automatically blocks bots, SQL injection attempts, weird headers, etc.
- Example: Like a security guard rejecting anyone with fake IDs or suspicious behavior.
- Challenge Suspicious Traffic (CAPTCHA / JS Challenge)
- Force bots to prove they’re real.
- Example: Like asking someone for an OTP before letting them into your apartment.
- Autoscale Under Heavy Load
- Add more servers when traffic spikes to avoid total collapse.
- Example: Like opening extra billing counters when a crowd suddenly forms.
- (DDOS protection, API security, rate limiting, WAF, cloud architecture, scalable backend, high traffic systems, system design interview, backend engineering, distributed systems, load balancing, microservices security)

---

<a id="q-228" name="q-228"></a>
### Question 228: Count elements with at least 1 element greater than itself 🔢 — 3 → anything 3?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1279717837267926/)* · [⬆ Top](#top)

- Sounds tricky. It's actually elegant once you see it 👇
- Brute force — compare every pair
- For each element, go through the entire array and check if anyone is greater than it. If yes, count that element. Repeat for every element.
- Example → [3, 1, 2, 3]
- 3 → anything > 3? ❌ | 1 → anything > 1? ✅ | 2 → anything > 2? ✅ | 3 → ❌
- ⏱ Time: O(n2) | 💾 Space: O(1)
- Better approach — just find the max
- The only element that can NEVER be counted is the maximum value. Everything else has at least the max greater than it.
- So find the max. Count how many elements are strictly less than it. Done.
- Max = 3 | Elements < 3 → 1✅, 2✅
- ⏱ Time: O(n) | 💾 Space: O(1)
- From O(n2) to O(n) — just by changing how you think 🧠
- That's what interviewers look for 🎯
- 📸 instagram.com/codenexuswithashish
- 📩 Collab → codenexuswithashish@gmail.com

---

<a id="q-229" name="q-229"></a>
### Question 229: How Does the System Decide Which Server Gets Your Request?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2001207377434343/)* · [⬆ Top](#top)

- Million requests hitting your system every second. Someone has to decide which server handles what. Here's exactly how that decision is made 👇
- ⚙️ Load Balancing Algorithms — The Real Breakdown
- Request 1 → Server A, Request 2 → Server B, Request 3 → Server C, repeat. Simple, equal distribution. Zero intelligence.❗ Problem: Server A gets a 10ms request, Server B gets a 10 second request — both treated equally.
- Uneven load builds up fast.
- Weighted Round Robin
- Server A gets 60% traffic, Server B gets 40% — based on CPU/RAM capacity.
- Used when servers have different hardware specs. 👉 Netflix and AWS ELB use this for mixed instance fleets.
- Least Connections
- New request always goes to server with fewest active connections. Smarter than Round Robin — accounts for request processing time. 👉 Best for apps with variable request durations like video processing or file uploads.
- Hash the user's IP → always routes to the same server. Same user, same server, every time. 👉 Critical when session data is stored locally on the server — breaks without this.
- Least Response Time
- Routes to server with lowest active connections AND fastest response time combined. Most intelligent algorithm — used in high performance systems. 👉 HAProxy and Nginx Plus support this natively.
- 🧠 The Real Problem — Consistent Hashing IP Hashing works until a server goes down. Remove one server → all hash values shift → every user hits a different server → sessions break.
- Solution: Consistent Hashing — only redistributes traffic from the failed server, not everyone. Used inside Cassandra, DynamoDB, and every serious distributed system.
- Real Insight
- Round Robin is where you start.
- Consistent Hashing is where you end up at scale. 👉 Every senior system design interview expects you to know the difference.

---

<a id="q-230" name="q-230"></a>
### Question 230: Step 1: Think Like This Simple — does your system fail too?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2139917676576236/)* · [⬆ Top](#top)

- One server failed... does your system fail too? 🤯
- Imagine 3 cashiers in a shop 🏪
- One cashier suddenly leaves
- Do customers stop? ❌
- No → others handle them
- Same in systems
- If one server fails:
- Requests should go to other servers
- ⚙️ How system handles this?
- Health Checks
- System continuously checks servers
- If one is down → marked inactive
- Traffic automatically redirected
- Users don’t notice failure
- 🧠 What user sees?
- Ideally: NOTHING
- System continues smoothly
- 🎯 System Design Insight
- Good systems:
- Detect failure fast
- Stop sending traffic to failed server
- Recover automatically
- Real Insight
- Failure is NORMAL
- Want to go deeper into System Design?

---

<a id="q-231" name="q-231"></a>
### Question 231: Step 1: Think Like This Simple — now what happens?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2202415033946233/)* · [⬆ Top](#top)

- All servers are busy... now what happens? 🤯
- Imagine a restaurant 🍽️
- All tables are full
- New customers arrive 😳
- Do they go back?
- Option 1: Queue (Wait System)
- Customers wait in line
- When table is free → they get seat
- This is Queueing
- Option 2: System Protects Itself
- If too many customers come
- Restaurant stops taking new orders
- This is Backpressure
- 🌐 In real systems:
- When servers are full:
- Requests are queued
- Or rejected temporarily
- Queue → Handles traffic smoothly
- Backpressure → Prevents system crash
- 🧠 Real Insight:
- Good systems don’t try to handle EVERYTHING
- They control the load intelligently
- 🎯 Interview Insight:
- When discussing scaling:
- Always talk about
- Backpressure
- Want to go deeper into System Design?

---

<a id="q-232" name="q-232"></a>
### Question 232: You used consistent hashing... but system is STILL unbalanced — So what happens?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1503851221470110/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Very Simple)
- Imagine 3 delivery boys 🚴
- Orders are coming from different areas
- But areas are NOT equal
- One area = too many orders 😳
- Another area = very few orders 😴
- So what happens?
- One delivery boy is overloaded
- Others are sitting idle
- Same Problem in Systems
- In consistent hashing:
- Each server gets a position
- Data goes to nearest server
- But distribution is NOT always equal
- Some servers get too much data
- Some get very little
- 🤯 Why does this happen?
- 1 server = only 1 position
- If that position covers a large portion
- → that server gets more traffic
- ⚙️ Smart Solution (Game Changer 🚀)
- Virtual Nodes
- 1 server → 1 position ❌
- 1 server → MULTIPLE positions ✅
- 🧒 Think Again (Simple)
- Now each delivery boy handles
- multiple small areas
- Work gets divided evenly
- No one is overloaded
- What improves?
- ✔️ Better load distribution
- ✔️ System becomes stable
- ⚙️ Level Up (Important)
- Data is distributed across these nodes
- Load becomes more balanced
- 🧠 Real Insight
- Perfect distribution doesn’t happen automatically
- You have to design for it
- 🎯 Interview Insight
- When talking about consistent hashing:
- ALWAYS mention
- Uneven distribution problem
- Virtual nodes as solution
- Want to go deeper into System Design?

---

<a id="q-233" name="q-233"></a>
### Question 233: How many virtual nodes should one server have?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1377557947767592/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Simple)
- Imagine delivery boys again 🚴
- If each handles:
- Only 1 area → imbalance ❌
- Too many tiny areas → confusion 😵
- So what’s the right number?
- There is NO fixed number
- It depends on:
- Number of servers
- Data distribution
- Traffic pattern
- ⚙️ How systems decide?
- They aim for:
- Balanced load across all servers
- 🧠 Simple Rule of Thumb
- More virtual nodes → better balance
- But too many → overhead
- So we choose a sweet spot
- ⚙️ Real World Practice
- Typically: 100–200 virtual nodes per server
- But depends on system scale
- 🧠 Real Insight
- System design is NOT about exact numbers
- It’s about trade-offs
- 🎯 Interview Insight
- If asked this question:
- Don’t give fixed number
- Explain trade-off
- Mention typical range
- Want to go deeper into System Design?

---

<a id="q-234" name="q-234"></a>
### Question 234: Where is consistent hashing actually used?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1014170007811252/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Simple)
- You have multiple servers
- Data needs to be distributed
- But servers can be added/removed
- You DON’T want to move all data every time ❌
- That’s where consistent hashing is used
- ⚙️ 1. Caching Systems
- Redis cluster
- Data is spread across cache servers
- If one server is added/removed:
- Only small data moves
- ⚙️ 2. Databases (Sharding)
- Large data split across DB servers
- Without consistent hashing:
- Full reshuffling
- Minimal movement
- ⚙️ 3. Load Balancing
- Requests mapped to servers
- Same user → same server (sticky sessions)
- Balanced load
- 🧠 Real Insight
- Consistent hashing is used wherever:
- Distribution + Scaling + Stability needed
- 🎯 Interview Insight
- “Where is it used?”
- Database sharding
- Load balancing
- Want to go deeper into System Design?
- 💬 Comment for any question

---

<a id="q-235" name="q-235"></a>
### Question 235: When should you use Sharding vs Consistent Hashing?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/968488245948609/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Simple)
- You have multiple servers
- You need to store data
- Question is NOT “what they are”
- Question is “when to use which?”
- ⚙️ Use Sharding when:
- You know how to divide data clearly
- Users A–M → Server 1
- Users N–Z → Server 2
- ✔️ Good when data is structured
- ✔️ Easy to query
- Hard to rebalance
- Adding server = data movement
- ⚙️ Use Consistent Hashing when:
- Servers keep changing
- Cache systems
- Distributed storage
- ✔️ Minimal data movement
- ✔️ Handles scaling easily
- Stable data + predictable split → Sharding
- Dynamic system + scaling → Consistent Hashing
- 🧠 Real Insight
- Most real systems use BOTH
- Sharding for data partition
- Consistent hashing for distribution
- 🎯 Interview Insight
- “Depends on system requirements
- Sharding for structure,
- Consistent hashing for scalability”
- Want to go deeper into System Design?
- 💬 Comment for any question

---

<a id="q-236" name="q-236"></a>
### Question 236: How does WhatsApp deliver messages instantly at scale?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1621725342254615/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Simple)
- Imagine a post office 📮
- Millions of letters are coming
- One person can’t handle all ❌
- Real System (What actually happens)
- WhatsApp uses multiple layers:
- ⚙️ 1. Load Balancer
- Distributes incoming requests
- Prevents server overload
- ⚙️ 2. Message Queue (VERY IMPORTANT)
- Messages are pushed to a queue
- Kafka / RabbitMQ
- Helps handle millions of messages smoothly
- ⚠️ We’ll cover Queue systems in detail in next reels
- ⚙️ 3. Asynchronous Processing
- Messages are processed in background
- No waiting needed
- ⚙️ 4. Storage Layer
- Messages stored in distributed systems
- S3 (for media)
- Databases (for chat data)
- ⚠️ We’ll cover storage systems in future reels
- ⚙️ 5. Real-Time Delivery
- WebSockets / persistent connections
- Instant message push
- ⚙️ 6. Delivery Confirmation (✓ ✓)
- Acknowledgement system
- ⚠️ We’ll break this in next reel
- 🧠 Real Insight
- Fast systems are NOT simple
- They combine multiple systems together
- 🎯 Interview Insight
- For WhatsApp-like system, mention:
- Load Balancer
- Async Processing
- Storage (DB + S3)
- Real-time communication
- Want to go deeper into System Design?
- 💬 Comment for any question

---

<a id="q-237" name="q-237"></a>
### Question 237: Why doesn’t Netflix crash when millions of people watch at the same time?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1449843766911234/)* · [⬆ Top](#top)

- 🧒 Step 1: Think Like This (Simple)
- Imagine a movie theater 🎬
- 10 people → easy
- 10,000 people → chaos 😳
- If there’s only one screen, everything breaks
- Same Problem with Netflix
- Millions of users watching SAME video
- If everything comes from one server:
- Server overload
- High latency
- ⚙️ How Netflix Actually Solves This
- Netflix doesn’t rely on one system
- It uses multiple layers working together
- 🌐 1. CDN (Content Delivery Network)
- Netflix uses CDN (like its own Open Connect)
- What it does:
- Stores video copies on servers worldwide
- User gets video from nearest location
- You (India) → server in India
- US user → server in US
- Less distance = faster streaming
- ✔️ No buffering
- ⚙️ 2. Load Balancer
- Distributes traffic across multiple servers
- Like multiple counters in a bank
- Instead of: ❌ All users → one server
- Users → distributed across servers
- ⚙️ 3. Caching (VERY IMPORTANT)
- Popular videos are cached closer to users
- Trending shows
- IPL highlights
- Reduces repeated requests to main servers
- ⚙️ 4. Distributed Storage (S3-like systems)
- Videos stored in distributed object storage
- High durability
- Fault tolerance
- Even if one server fails → data safe
- ⚙️ 5. Adaptive Bitrate Streaming (ABR)
- Netflix adjusts video quality dynamically
- Slow internet → 480p
- Fast internet → 4K
- Prevents buffering
- ⚙️ 6. Smart Routing (DNS + Geo Routing)
- User routed to:
- Nearest server
- Least loaded server
- ⚙️ 7. Microservices Architecture
- Netflix is NOT one big system
- Playback service
- Recommendation service
- User service
- Each scales independently
- ⚙️ 8. Auto Scaling
- Servers increase automatically during peak
- New episode release
- IPL-like traffic spike
- ⚙️ 9. Observability + Monitoring
- Systems constantly monitored
- Failures detected early
- 🧠 Real Insight
- Netflix doesn’t scale by: Bigger server
- It scales by:
- Distributing everything

---

<a id="q-238" name="q-238"></a>
### Question 238: How does Google Maps find the fastest route in seconds?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4183164755279936/)* · [⬆ Top](#top)

- 🧒 Think Like This First
- You are in a city 🏙️
- You want to go from A → B
- traffic everywhere
- How do you choose the fastest route?
- If you do it manually
- Check every road
- Compare time
- ⚙️ What Google Maps Actually Does
- 🧠 1. Graph System (VERY IMPORTANT)
- Google Maps converts roads into a graph
- Locations → nodes
- Like a network
- ⚙️ 2. Shortest Path Algorithms
- Uses algorithms like:
- These algorithms:
- Quickly find best path
- 🚦 3. Real-Time Traffic Data
- Google collects live data from:
- User movement
- Detects traffic automatically
- ⚙️ 4. Dynamic Weights
- Each road has a “cost”
- Route is calculated based on TIME, not just distance
- ⚡ 5. Precomputation (Speed Trick)
- Google already calculates:
- common routes in advance
- So when you search:
- result is almost instant
- 🌐 6. Distributed Systems
- Requests handled by:
- multiple servers
- load balancing
- 🧠 Real Insight
- Google Maps doesn’t check all routes live
- smart algorithms
- real-time data
- precomputed paths
- 🎯 Interview Insight
- “How Google Maps finds routes?”
- Graph modeling
- Real-time traffic
- Dynamic weights
- Want to go deeper into System Design?
- 💬 Comment for any question

---

<a id="q-239" name="q-239"></a>
### Question 239: You shared a reel 📱 — WHAT IS EVENTUAL CONSISTENCY?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1035992025447502/)* · [⬆ Top](#top)

- 10 friends watched it ✅
- Views still showing 0 🤯
- Pure genius engineering 🧠
- This is Eventual Consistency 👇
- A system guarantees that if no new
- updates are made to a piece of data,
- eventually all nodes will return
- the same updated value.
- Key word → Eventually ⏳
- Not immediately. Not instantly.
- But guaranteed to be correct
- after some time.
- WHY NOT UPDATE INSTANTLY?
- Imagine 50 crore people
- watching reels right now 🌍
- If every single view updated
- the counter INSTANTLY 👇
- 50 crore DB writes per second 💀
- Every server locks that row
- Everything slows down
- Instagram crashes 💥
- Your phone can wait 30 seconds
- to see the correct view count ✅
- Instagram's database cannot handle
- 50 crore simultaneous writes ❌
- HOW IT ACTUALLY WORKS
- Step 1️⃣ — View Happens
- You watch a reel.
- View is NOT written to DB instantly.
- It goes to a buffer/queue first. 📥
- Step 2️⃣ — Views Collected
- Thousands of views pile up
- in the queue over 30–60 seconds.
- No DB write yet. ⏳
- Step 3️⃣ — Batch Update
- System writes ALL collected views
- to DB in ONE single operation.
- 1 write = 10,000 views updated ✅
- Instead of 10,000 separate writes 💀
- Step 4️⃣ — Counter Updates
- Your reel jumps from 0 → 847
- suddenly after a few minutes.
- Not a glitch. That's the batch hitting. 📈
- Step 5️⃣ — Sync Across Servers
- Instagram runs on 1000s of servers 🌍
- Each server had slightly different count.
- After batch → all servers sync up.
- Now everyone sees same number ✅
- STRONG vs EVENTUAL CONSISTENCY
- 🔴 Strong Consistency
- Every read sees the latest write.
- Instantly accurate everywhere.
- Cost → slow, expensive, hard to scale.
- Use case → Bank transactions 🏦
- (You CANNOT see wrong balance)
- Reads may be slightly outdated.
- Will become accurate over time.
- Cost → fast, cheap, scales infinitely.
- Use case → View counts, Like counts,
- Follower counts, Story views
- 💬 Comment 'CONSISTENCY' below 👇

---

<a id="q-240" name="q-240"></a>
### Question 240: What is RAPIDO — STATIC OTP, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/983710714487518/)* · [⬆ Top](#top)

- When you onboard on Rapido 👇
- 1 OTP generated → stored in DB
- Linked to your User ID (UUID) forever
- Same OTP fetched every ride ✅
- No new generation. No expiry. No SMS.
- Why? 3 genius reasons 👇
- Low battery. Patchy network.
- Captain already at corner.
- No time to check SMS 📵
- Static OTP = memorised = instant ⚡
- Dynamic OTP = SMS every ride
- 1 lakh rides/day = 1 lakh SMS/day
- At scale → crores spent on SMS 💀
- Static OTP = zero SMS cost ✅
- Simpler Architecture 🏗️
- No OTP generation per booking
- No TTL management
- No expiry logic
- No retry/timeout handling
- Less moving parts = fewer failures ✅
- UBER — DYNAMIC OTP
- Every ride booking triggers 👇
- New OTP generated → stored with Ride ID
- Linked to Trip Object not User ID
- OTP expires once ride starts 🔐
- Cannot be reused. Ever.
- Why? 3 strong reasons 👇
- Trip Level Security 🔐
- OTP binds Rider + Driver + Ride ID
- Replay attack impossible ✅
- Old OTP = already expired = useless
- Every OTP traceable to specific ride
- Dispute? Check OTP logs instantly
- Fraud detection at ride level ✅
- Scale Demands It 🌍
- Millions of rides daily
- Multiple cities, devices, drivers
- User based OTP = security nightmare
- Trip based OTP = clean isolation ✅
- SYSTEM DESIGN BEHIND BOTH
- Rapido Architecture 👇
- User books ride
- DB fetches static OTP from User Profile
- OTP shown to rider
- Driver enters → session validated
- Simple. Fast. Monolith friendly 🏗️
- Uber Architecture 👇
- OTP Service generates unique token
- Stored in Redis (TTL = ride duration) ⚡
- Linked to Trip ID in Trip Service
- Driver enters → validated against Redis
- OTP expires → Ride starts ✅
- Microservices. Distributed. Scalable 🌍
- KEY CONCEPTS
- 🔹 UUID / Unique Identifier
- 🔹 Microservices vs Monolith
- 🔹 Replay Attack
- 🔹 SMS Gateway Cost
- 🔹 Trade-off Thinking
- 💬 Comment 'OTP' below 👇

---

<a id="q-241" name="q-241"></a>
### Question 241: How do you identify Bottlenecks and Scaling Requirements?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1792646908682054/)* · [⬆ Top](#top)

- First, I would analyze which module is causing performance issues. For example, if the Order module handles heavy traffic while Notification has relatively low traffic, scaling the entire monolith would waste resources.
- If individual modules have different scaling requirements, that is a strong indication that microservices might be beneficial.
- Evaluate Module Independence
- I would check whether Order, Payment, Inventory, and Notification are loosely coupled or heavily dependent on each other.
- If each module has its own business logic and can operate independently with minimal interaction, it becomes easier to extract them into separate microservices.
- Check Deployment Flexibility
- In a monolith, even a small change in the Payment module may require deploying the entire application.
- If different modules need frequent releases, independent deployments, or different development timelines, microservices can provide greater flexibility and reduce deployment dependencies.
- Identify Database and Data Ownership
- I would evaluate whether modules share the same database tables or frequently access each other's data directly. If we move to microservices, each service should ideally own its data.
- For example, Order Service manages order data, Payment Service manages payment transactions, and Inventory Service manages stock.
- Consider Fault Isolation and Reliability
- If a failure in the Notification module affects the entire application, that's a concern.
- With microservices, we can isolate failures using mechanisms such as Circuit Breakers, retries, timeouts, and asynchronous communication through Kafka.
- This helps prevent failures in one service from impacting the entire system.
- Evaluate Operational Complexity and Business Value
- Microservices introduce additional complexity, such as service discovery, API Gateway, distributed tracing, monitoring, network communication, data consistency, and deployment management.
- I would split the monolith only if the benefits of independent scaling, deployment, ownership, and fault isolation outweigh these operational costs.
- Don't forget to follow

---

<a id="q-242" name="q-242"></a>
### Question 242: How does Spotify handle millions of users streaming music simultaneously?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1430256389177738/)* · [⬆ Top](#top)

- Ever wondered what happens behind the scenes when you press PLAY on Spotify? 🤔
- Let's break down the System Design of Spotify! 🚀
- In this series, we'll explore how Spotify handles millions of listeners, streams music seamlessly, and delivers personalized recommendations.
- What you'll learn:
- High-Level System Architecture
- Microservices Architecture
- API Gateway & Load Balancer
- Music Upload & Streaming
- CDN for Faster Audio Delivery
- Kafka for Event Processing
- Database Design & Caching
- Recommendation Engine
- Scalability & High Availability
- From clicking PLAY to streaming millions of songs worldwide — understand the engineering behind it!
- ❤️ Like | 💬 Comment | 🔖 Save | ↗️ Share
- #Spotify #SystemDesign #SystemDesignInterview #SoftwareArchitecture #HighLevelDesign LowLevelDesign Microservices JavaDeveloper BackendDevelopment Kafka Redis Scalability DistributedSystems TechLearning CodeWithSushant

---

<a id="q-243" name="q-243"></a>
### Question 243: What is Load Balancer in System Design ⚖️, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1423947436599556/)* · [⬆ Top](#top)

- Learn how load balancers distribute traffic, improve performance, ensure high availability, and handle millions of requests! 🔥
- Master load balancing algorithms, Layer 4 vs. Layer 7, health checks, AWS architecture, and real-world microservices.
- #SystemDesign #LoadBalancer #Microservices #Java #SpringBoot AWS CodeWithSushant

---

<a id="q-244" name="q-244"></a>
### Question 244: What is the difference between Synchronous vs Asynchronous in Microservices, and when should you use each?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1131311145949133/)* · [⬆ Top](#top)

- Understanding when to wait for a response and when to process tasks in the background is a key part of designing scalable microservices.
- 🔹 Synchronous: The client sends a request and waits for an immediate response. Best for login, fetching account balances, and payment confirmation.
- 🔹 Asynchronous: The client sends a request or publishes an event and continues without waiting. Best for notifications, background processing, and event-driven communication using Kafka or RabbitMQ.
- Key takeaway: Use synchronous communication when an immediate response is required, and asynchronous communication when you need loose coupling, better scalability, and reliable background processing.
- In real-world applications, the best architecture often combines both approaches based on business requirements.
- #Microservices #SystemDesign #Java #SpringBoot #ApacheKafka SoftwareArchitecture BackendDevelopment TechInterview CodingInterview CodeWithSushant

---

<a id="q-245" name="q-245"></a>
### Question 245: Ever wondered how a banking application handles millions of users, secure transactions, and real-time payme...

> *Source: [Codewithsushant](https://www.facebook.com/reel/28976080125356044/)* · [⬆ Top](#top)

**Full Question:** Ever wondered how a banking application handles millions of users, secure transactions, and real-time payments?

- SBI YONO App – System Design Explained
- In this system design breakdown, we explore how a banking application like SBI YONO works behind the scenes.
- What you'll learn:
- High-Level System Architecture
- Microservices and API Gateway
- Secure Login and JWT Authentication
- Fund Transfer Flow (UPI, IMPS, NEFT, RTGS)
- Kafka for Asynchronous Processing
- Redis Caching for Faster Responses
- Database Design and Transaction Processing
- Scalability, Fault Tolerance, and High Availability
- Tech Stack: Java, Spring Boot, Microservices, Apache Kafka, Redis, MySQL, API Gateway, JWT, Docker, and AWS.
- This breakdown is useful for Java developers, backend engineers, and anyone preparing for system design interviews.
- #SystemDesign #BankingApp #SBIYONO #JavaDeveloper #SpringBoot Microservices ApacheKafka Redis MySQL BackendDevelopment SoftwareArchitecture SystemDesignInterview JavaBackend CodeWithSushant TechWithSushant

---

<a id="q-246" name="q-246"></a>
### Question 246: What is the difference between Synchronous vs Asynchronous — Know when to wait and when to work in parallel...

> *Source: [Codewithsushant](https://www.facebook.com/reel/918178737817375/)* · [⬆ Top](#top)

**Full Question:** What is the difference between Synchronous vs Asynchronous — Know when to wait and when to work in parallel, and when should you use each?

- Choose Synchronous for quick, immediate responses.
- 🔄 Choose Asynchronous for long-running tasks and better scalability.
- Work smarter. Build faster. Scale better.

---

<a id="q-247" name="q-247"></a>
### Question 247: What is CQRS in a nutshell, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/996175446832321/)* · [⬆ Top](#top)

- Separate Read & Write operations to achieve better performance, scalability, and flexibility.
- Perfect concept for Microservices & System Design interviews!

---

<a id="q-248" name="q-248"></a>
### Question 248: What is Global Exception Handling in Spring Boot, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1131365099588594/)* · [⬆ Top](#top)

- If multiple services or controllers require the same exception-handling logic, I would implement centralized global exception handling using @RestControllerAdvice and @ExceptionHandler.
- This avoids duplicate code and ensures that all APIs return consistent error responses.
- Use @RestControllerAdvice
- I would create a global exception-handler class using @RestControllerAdvice. It intercepts exceptions thrown from controllers across the application and keeps the exception-handling logic in one place.
- Handle Specific Exceptions
- I would use @ExceptionHandler for different exception types, such as ResourceNotFoundException, business exceptions, and validation exceptions.
- This allows each exception to return the appropriate HTTP status and message.
- Create a Standard Error Response
- I would define a common ErrorResponse object containing fields like timestamp, status, errorCode, message, and optionally a traceId. This ensures all services return errors in a consistent format.
- Handle Validation Errors
- For request validation failures such as @Valid, I would handle exceptions like MethodArgumentNotValidException and return meaningful field-level validation messages to the client.
- Handle Unexpected Exceptions Safely
- I would also have a generic Exception.class handler as a fallback.
- The actual exception would be logged for debugging, while the client would receive a safe message without exposing stack traces or sensitive implementation details.
- Maintain Consistency Across Microservices
- In a microservices architecture, I would follow the same error-response structure across all services.
- I would also use proper HTTP status codes and correlation/trace IDs to make troubleshooting and distributed tracing easier.

---

<a id="q-249" name="q-249"></a>
### Question 249: API Gateway vs Load Balancer — What’s the difference?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1663096062096152/)* · [⬆ Top](#top)

- One handles routing & security, the other handles traffic distribution & scalability. 🔥

---

<a id="q-250" name="q-250"></a>
### Question 250: Ever wondered how UPI actually works behind the scenes?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1060044620228564/)* · [⬆ Top](#top)

- One App. Many Banks. One Seamless Payment .
- From scanning a QR to instant settlement—here’s the complete UPI flow, step by step!

---

<a id="q-251" name="q-251"></a>
### Question 251: Top 10 Microservices Design Patterns every developer should know — How does it work and what are the key ta...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1709447227015618/)* · [⬆ Top](#top)

**Full Question:** Top 10 Microservices Design Patterns every developer should know — How does it work and what are the key takeaways?

- From API Gateway & Service Discovery to Saga, CQRS, Event Sourcing & Strangler Fig — these patterns help build scalable, resilient & maintainable systems.

---

<a id="q-252" name="q-252"></a>
### Question 252: How does Netflix scale to millions of users?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4447526702184233/)* · [⬆ Top](#top)

- A quick breakdown of Netflix System Design — Microservices, Kafka, CDN, Storage & Recommendations. 🚀
- Save it for your next System Design interview!

---

<a id="q-253" name="q-253"></a>
### Question 253: Ever wondered how Spotify streams millions of songs seamlessly?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2102370603986924/)* · [⬆ Top](#top)

- 🎧 System Design: Spotify
- This design covers microservices, Kafka, CDN, caching, databases, recommendations, and scalability—all working together for a smooth streaming experience. 🚀

---

<a id="q-254" name="q-254"></a>
### Question 254: What is Zoom System Design, simplified, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1093192349720723/)* · [⬆ Top](#top)

- From requirements to scalable architecture—everything you need to design Zoom at scale. 🚀

---

<a id="q-255" name="q-255"></a>
### Question 255: What is Circuit Breaker, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4451815938388202/)* · [⬆ Top](#top)

- Circuit Breaker
- This prevents Customer Service from continuously calling an unhealthy service and gives Account Service time to recover.
- Configure a proper timeout for calls from Customer Service to Account Service.
- If Account Service is unavailable or takes too long to respond, Customer Service should stop waiting and handle the failure gracefully instead of keeping threads blocked.
- Fallback Mechanism
- Provide a fallback when Account Service is unavailable.
- Customer Service can return cached data, a default response, or a meaningful message such as “Account information is temporarily unavailable.” This prevents the downstream failure from directly impacting the customer.
- Retry with Exponential Backoff
- For temporary failures, retry the request a limited number of times with increasing delays, such as 100 ms, 500 ms, and 1 second.
- Retries should be controlled because excessive retries can overload an already unhealthy Account Service.
- Bulkhead Isolation
- Isolate the resources used for Account Service calls, such as using a separate thread pool or connection pool.
- If Account Service fails, it will consume only those dedicated resources instead of exhausting Customer Service's entire resource pool.
- Asynchronous Communication
- Customer Service can publish an event and continue processing, while Account Service processes it when it becomes available again.

---

<a id="q-256" name="q-256"></a>
### Question 256: Which consistency level do you use most often?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1012043751834425/)* · [⬆ Top](#top)

- Data consistency isn’t just about “same data everywhere.” 🧠💻
- It’s about choosing the right consistency level for your system.
- From Strong → Linearizable → Causal → Eventual → Bounded Eventual, each level comes with its own trade-offs between consistency, availability, latency & scalability.

---

<a id="q-257" name="q-257"></a>
### Question 257: How do you use API calls for real-time and frequently changing data?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2052282328710021/)* · [⬆ Top](#top)

- If the data changes often (e.g., account balance, inventory, or user status), making an API call ensures the service always receives the latest and most accurate information.
- This avoids inconsistencies caused by stale duplicated data.
- Duplicate only the data that is frequently accessed and changes rarely
- For data such as customer name, product title, or category, maintaining a local copy can improve performance and reduce dependency on another service.
- The duplicated data should be synchronized through events or messaging whenever updates occur.
- Avoid tight coupling between services
- Relying on synchronous API calls for every request can make one service dependent on another's availability and response time.
- Selective data duplication allows services to operate independently, increasing system resilience.
- Consider performance and scalability
- Repeated API calls increase network latency and put additional load on the owning service. Local copies of frequently used data reduce network traffic, improve response times, and help the system scale more efficiently.
- Maintain a single source of truth
- Even when data is duplicated, the owning service should remain the authoritative source. Other services should treat their local copies as read-only caches and update them through events or synchronization mechanisms.
- Choose a hybrid approach for the best balance
- In practice, most distributed systems use API calls for real-time data and event-driven data duplication for commonly used reference data.
- This approach provides a balance between data consistency, performance, scalability, and service independence.

---

<a id="q-258" name="q-258"></a>
### Question 258: What is Billions of users. Millions of videos, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1423377102982681/)* · [⬆ Top](#top)

- Billions of users. Millions of videos. One incredible architecture. 🚀
- This is how YouTube handles uploads, streaming, recommendations, and global scale.
- Save it. ❤️ Share it with a developer. 🔥
- #SystemDesign #YouTube #SoftwareEngineer #Backend #Coding Tech Developers Microservices Scalability LearnToCode

---

<a id="q-259" name="q-259"></a>
### Question 259: What do you prefer for your projects?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1396443042382262/)* · [⬆ Top](#top)

- Building scalable systems starts with choosing the right architecture 🚀
- Monolithic vs Microservices — simplicity vs flexibility.

---

<a id="q-260" name="q-260"></a>
### Question 260: Which microservice component do you find most challenging?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3283423508713132/)* · [⬆ Top](#top)

- Microservices Architecture explained in one blueprint!
- From API Gateway to Kubernetes, this is the foundation of building scalable, resilient, and maintainable applications. 💻
- Whether you're a beginner or an experienced developer, understanding this architecture is a game-changer.

---

<a id="q-261" name="q-261"></a>
### Question 261: Still confused between HLD and LLD?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2889190778115471/)* · [⬆ Top](#top)

- In just a few seconds: ✅ HLD = Big Picture 🏗️ ✅ LLD = Detailed Implementation ⚙️
- Remember: HLD → What & Why LLD → How

---

<a id="q-262" name="q-262"></a>
### Question 262: Analyze the Monolith and Identify Business Domains — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1298165335862625/)* · [⬆ Top](#top)

- Start by understanding the existing banking application and breaking it into business capabilities such as Customer Management, Accounts, Payments, Loans, Transactions, and Notifications.
- Use Domain-Driven Design (DDD) to identify clear service boundaries and reduce dependencies between modules.
- Extract Independent Services Gradually
- Instead of rewriting the entire application, extract one module at a time into a microservice. Begin with less critical services like Notifications or Reporting, then move to core banking services.
- This minimizes risk and allows continuous business operations during migration.
- Implement API Gateway and Service Communication
- Introduce an API Gateway as a single entry point for clients. Use REST APIs for synchronous communication and Kafka for asynchronous event-driven communication between services.
- This helps services remain loosely coupled and scalable.
- Separate Databases for Each Microservice
- Each microservice should own its database to ensure independence. Avoid sharing databases across services.
- Use patterns like Database per Service, Saga Pattern, and Event Sourcing to maintain data consistency across distributed transactions.
- Add Security, Monitoring, and Resilience
- Implement centralized authentication and authorization using OAuth2/JWT. Add distributed tracing, logging, and monitoring with tools like ELK, Prometheus, and Grafana.
- Use resilience patterns such as Circuit Breaker, Retry, and Bulkhead to improve fault tolerance.
- Deploy Incrementally Using the Strangler Fig Pattern
- Gradually route functionality from the monolith to newly created microservices while keeping both systems running together. Once a service is fully migrated and stable, retire the corresponding monolithic component.
- This reduces downtime and migration risk.

---

<a id="q-263" name="q-263"></a>
### Question 263: Understanding CQRS Command Query Responsibility Segregation in under a minute — How does it work and what a...

> *Source: [Codewithsushant](https://www.facebook.com/reel/997558939833721/)* · [⬆ Top](#top)

**Full Question:** Understanding CQRS (Command Query Responsibility Segregation) in under a minute — How does it work and what are the key takeaways?

- Separate your read and write operations, improve scalability, optimize performance, and build systems that grow effortlessly. 💡
- Better scalability
- Faster queries
- Cleaner architecture
- Independent optimization.

---

<a id="q-264" name="q-264"></a>
### Question 264: How do you use the Saga Pattern – Break the distributed workflow into smaller transactions and define a...?

> *Source: [Codewithsushant](https://www.facebook.com/reel/971595158992399/)* · [⬆ Top](#top)

- Use the Saga Pattern – Break the distributed workflow into smaller transactions and define a compensating action for each step to undo changes if a failure occurs.
- Design Idempotent Rollbacks – Ensure rollback operations can be executed multiple times without causing duplicate updates or data inconsistencies.
- Track Transaction State – Maintain the status of each step (Completed, Failed, Rolled Back) in a centralized store to determine which actions require compensation.
- Rollback in Reverse Order – Execute compensating actions in the reverse order of successful transactions to properly handle dependencies.
- Implement Retry Mechanisms – Retry transient failures before initiating a rollback, reducing unnecessary compensations caused by temporary issues.
- Monitor and Audit Operations – Log all transaction and rollback events, generate alerts for failures, and support manual recovery for complex scenarios.

---

<a id="q-265" name="q-265"></a>
### Question 265: What is Centralized Data Collection, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/980621671413805/)* · [⬆ Top](#top)

- The Aggregator Pattern collects data from multiple microservices and combines it into a single unified response. Instead of the client calling many services separately, one aggregator service handles all communication.
- Reduces Client Complexity
- Without an aggregator, the frontend or client must call multiple APIs and manage responses. The aggregator simplifies this by exposing a single endpoint to the client.
- User Service
- Order Service
- Payment Service
- The client only calls: /customer-dashboard
- Improves Performance
- The aggregator can call multiple microservices in parallel using asynchronous or reactive programming, reducing overall response time and improving system efficiency.
- Supports Better Scalability
- Each microservice remains independent and scalable while the aggregator handles orchestration logic. This keeps services loosely coupled and easier to maintain.
- Useful in API Gateway / BFF Architecture
- This pattern is commonly used in:
- API Gateway Pattern
- Backend for Frontend (BFF)
- GraphQL aggregation layers
- It helps tailor responses based on client requirements (web, mobile, etc.).
- Handles Fault Tolerance Gracefully
- The aggregator can implement:
- Retry mechanisms
- Circuit Breaker Pattern
- Fallback responses
- Timeout handling
- This improves reliability when one microservice fails or responds slowly.

---

<a id="q-266" name="q-266"></a>
### Question 266: Ensuring Eventual Consistency in a Distributed System — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1642765380277435/)* · [⬆ Top](#top)

- Use Event-Driven Architecture (EDA)
- Publish events whenever a state changes (e.g., OrderCreated, PaymentCompleted). Other services consume these events asynchronously to update their own data.
- Implement Reliable Messaging (Queue/Stream)
- Use tools like Kafka / Amazon SQS / RabbitMQ to ensure messages are not lost. Enable retries and dead-letter queues (DLQ) for failure handling.
- Idempotent Consumers
- Ensure that consuming the same event multiple times does not change the result.
- Example: Check if transaction ID already processed before updating DB.
- Use Saga Pattern (Distributed Transactions)
- Break large transactions into smaller steps.
- Choreography (event-based) or
- Orchestration (central controller)
- Each step has a compensating action if something fails.
- Retry Mechanism with Backoff
- Implement automatic retries with exponential backoff for temporary failures.
- Data Versioning / Timestamping
- Use version numbers or timestamps to resolve conflicts and ensure latest update wins.

---

<a id="q-267" name="q-267"></a>
### Question 267: What is Understand the Problem, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/26363361643327143/)* · [⬆ Top](#top)

- In microservices, each service has its own database.
- A single business operation (like order placement) may involve multiple services → Order, Payment, Inventory.
- We need data consistency without using traditional ACID transactions.
- Use Saga Pattern (Most Recommended)
- Instead of one global transaction, break it into multiple local transactions.
- Two Types of Saga:
- Choreography (Event-based)
- Services communicate via events (Kafka/RabbitMQ)
- Example flow:
- Order Service → creates order → emits event
- Payment Service → processes payment → emits event
- Inventory Service → updates stock
- Orchestration (Centralized control)
- One Saga Orchestrator controls flow
- Sends commands to services and handles responses.
- Implement Compensation Transactions
- If any step fails → rollback using compensating actions
- Payment failed → cancel order
- Inventory failed → refund payment
- This ensures eventual consistency.
- Ensure Idempotency
- Each service should handle duplicate requests safely
- (use unique transaction IDs)
- Double payment
- Duplicate orders
- Use Reliable Messaging System
- Use tools like:
- Asynchronous communication
- Retry mechanism
- Loose coupling
- Handle Failures & Retries
- Use retry policies (Exponential Backoff)
- Implement Dead Letter Queue (DLQ)
- Monitor failed transactions.

---

<a id="q-268" name="q-268"></a>
### Question 268: What is Mastering Saga Pattern in Microservices, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2232845964150580/)* · [⬆ Top](#top)

- When your system grows, transactions get complex...
- That’s where Saga Pattern saves the game 💡
- 🔹 Breaks big transactions into smaller steps
- 🔹 Handles failures with compensating actions
- 🔹 Keeps your system consistent & reliable
- Payment ✅ → Order ✅ → Shipping ❌
- Automatically triggers Refund 🔁
- Two powerful approaches:
- ⚡ Orchestration – One controller manages everything
- ⚡ Choreography – Services communicate independently
- Perfect for: Payments | Booking | E-commerce | Banking.
- If you're building microservices, this is a MUST-KNOW pattern!
- #Microservices #SagaPattern #SystemDesign #JavaDeveloper #BackendDevelopment SoftwareArchitecture TechReels CodingLife DevelopersIndia SpringBoot

---

<a id="q-269" name="q-269"></a>
### Question 269: Stop mixing reads & writes like a beginner — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1516609566732705/)* · [⬆ Top](#top)

- Scale your system like a pro using CQRS Pattern 💡
- ✔ Separate Read & Write
- ✔ Boost Performance ⚡
- ✔ Handle High Traffic Easily.
- Used in real-world systems like e-commerce & banking!
- #CQRS #SystemDesign #Microservices #JavaDeveloper #BackendDevelopment SoftwareArchitecture TechReels CodingLife Developers ScalableSystems

---

<a id="q-270" name="q-270"></a>
### Question 270: Stop storing data... Start storing HISTORY! — Want to know what happened?

> *Source: [Codewithsushant](https://www.facebook.com/reel/755825454127810/)* · [⬆ Top](#top)

- Event Sourcing isn’t just a pattern — it’s a mindset shift in system design 💡
- Instead of saving only the latest state, you store every change as an event.
- Want to know what happened? Replay the events.
- Need rollback? Just rewind time.
- Debugging issues? You’ve got the full story.
- Order Created → Payment Done → Shipped
- 💥 Current state = Rebuilt anytime from events.
- Why developers love it:
- ✔ Full audit trail
- ✔ Easy rollback
- ✔ Debug-friendly
- ✔ Perfect for microservices.
- ⚡ If your system needs traceability + scalability, this is a game-changer!

---

<a id="q-271" name="q-271"></a>
### Question 271: Is your monthly report missing the last day?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1628917048916628/)* · [⬆ Top](#top)

- WHERE OrderTime BETWEEN '2026-11-01' AND '2026-11-30'
- ⚠️ '2026-11-30' means midnight, so every order later that day is lost.
- ⚠️ Using '23:59:59' still misses anything at 23:59:59.45.
- WHERE OrderTime >= '2026-11-01'
- AND OrderTime < '2026-12-01'
- Every order on the last day counts, whatever the time.

---

<a id="q-272" name="q-272"></a>
### Question 272: Selecting only City with no aggregates?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2371256470311759/)* · [⬆ Top](#top)

- DISTINCT and GROUP BY can return the same list, but they do different jobs. Here's the difference in 30 seconds, live in SSMS.
- Removes duplicate rows from the result
- Applies to the whole SELECT list
- Doesn't create aggregation groups
- Returns one row per group
- Creates groups for optional per-group aggregation (COUNT, SUM, AVG...)
- Lets you filter groups with HAVING
- Selecting only City with no aggregates? Both return the same distinct City values.
- 📝 Queries from the video:
- SELECT DISTINCT City
- FROM dbo.Orders
- ORDER BY City;
- SELECT City, COUNT(*) AS Orders
- GROUP BY City
- 🧠 Logical order:
- FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY

---

<a id="q-273" name="q-273"></a>
### Question 273: Ever wondered what actually happens after you tap Buy Now?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/933788345834205/)* · [⬆ Top](#top)

- Behind that one click, multiple systems start working together — from the client and backend to order storage, payment processing, webhooks, and analytics.
- In this video, we break down the flow step by step and show how a modern purchase system coordinates everything behind the scenes.
- You’ll learn:
- How the checkout request reaches the backend
- How an order is created and tracked
- How payment processing can happen asynchronously
- How webhooks report payment results
- Why analytics should stay outside the payment critical path
- A simple click on the screen can trigger a surprisingly complex system underneath.

---

<a id="q-274" name="q-274"></a>
### Question 274: What is Semi-joins and anti-joins made simple, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1738279527220563/)* · [⬆ Top](#top)

- Use EXISTS when you need rows that have related records. Use NOT EXISTS when you need rows with no related records. A clean way to filter without pulling extra joined columns.

---

<a id="q-275" name="q-275"></a>
### Question 275: What is One-to-many joins can multiply rows, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1722341632310435/)* · [⬆ Top](#top)

- This post explains why a customer can appear more than once after an INNER JOIN, how repeated values affect results, and when aggregation can accidentally inflate totals.

---

<a id="q-276" name="q-276"></a>
### Question 276: Conditional running count is useful when you want to count only selected rows cumulatively — How does it wo...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/4475155189426225/)* · [⬆ Top](#top)

**Full Question:** Conditional running count is useful when you want to count only selected rows cumulatively — How does it work and what are the key takeaways?

- In this example, only Completed orders increase the running count.
- The key idea:
- Use CASE to decide whether each row should count as 1 or 0.
- Then wrap it inside SUM(...) OVER to build the running count row by row.
- Example pattern:
- SUM(CASE WHEN status = 'Completed' THEN 1 ELSE 0 END) OVER (...)
- Completed rows add 1
- Other statuses add 0
- The running count continues in date order
- Rows are not collapsed like a normal GROUP BY summary
- This is useful for tracking completed orders, resolved tickets, approved requests, successful payments, passed checks, or any status-based cumulative count.
- Small pattern. Very powerful for reporting.

---

<a id="q-277" name="q-277"></a>
### Question 277: Most people learn list comprehensions by memorizing the syntax — How does it work and what are the key take...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/883430520978688/)* · [⬆ Top](#top)

**Full Question:** Most people learn list comprehensions by memorizing the syntax — How does it work and what are the key takeaways?

- Most people learn list comprehensions by memorizing the syntax. That's backwards — the syntax only makes sense once you can see the pattern underneath it.
- Every list comprehension is really just two things: an expression (what you're building) and a loop (what you're looping over).
- Once you can spot those two parts in any regular loop, writing the comprehension is mechanical — not something to memorize.
- This breakdown walks through the 3-step conversion, a trick for reading comprehensions like a plain English sentence, and the one case where you should skip the comprehension and just write the loop.

---

<a id="q-278" name="q-278"></a>
### Question 278: Basic data structures are easier when you connect them to real life — How does it work and what are the key...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1379828157379467/)* · [⬆ Top](#top)

**Full Question:** Basic data structures are easier when you connect them to real life — How does it work and what are the key takeaways?

- A playlist, a checkout line, a contact book, and a family tree all store data in different ways.
- That is the main idea behind data structures:
- same data, different shape, different purpose.

---

<a id="q-279" name="q-279"></a>
### Question 279: COUNT DISTINCT is used when you want unique values only — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1029134969767818/)* · [⬆ Top](#top)

- It removes repeated values from the count and counts each value once.
- Total orders = 6
- Unique customers = 4
- Unique products = 4
- A simple rule to remember:
- COUNT(*) counts all rows
- COUNT(DISTINCT customer_id) counts each customer once
- COUNT(DISTINCT product) counts each product once
- Useful for finding unique customers, products, emails, categories, or IDs in your data.

---

<a id="q-280" name="q-280"></a>
### Question 280: What is COUNT and COUNT column may look similar, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1580794400416556/)* · [⬆ Top](#top)

- `COUNT(*)` counts every row in the table.
- `COUNT(phone)` counts only rows where `phone` is not `NULL`.
- That means you can also find missing values with:
- `COUNT(*) - COUNT(phone)`
- In this example:
- Total customers = 5
- Customers with phone = 3
- Customers without phone = 2
- A simple rule to remember:
- Use `COUNT(*)` for total rows
- Use `COUNT(column)` for non-empty values
- Use both together to spot missing data

---

<a id="q-281" name="q-281"></a>
### Question 281: NOT IN and NOT EXISTS both help you find missing records — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/939142505811857/)* · [⬆ Top](#top)

- But there is one big difference:
- NOT IN can behave unexpectedly when the subquery contains NULL.
- NOT EXISTS is usually the safer pattern.
- Use NOT EXISTS when you want to find rows from one table that do not have a matching row in another table.
- Customers table → all customers
- Orders table → customers with orders
- Result → customers who have not placed any orders
- A simple rule to remember:
- NOT IN checks against a list of values
- NOT EXISTS checks that no matching row exists
- When NULL is possible, prefer NOT EXISTS

---

<a id="q-282" name="q-282"></a>
### Question 282: UNION and UNION ALL both combine results from multiple SELECT queries — but they behave differently — How d...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1548090343408202/)* · [⬆ Top](#top)

**Full Question:** UNION and UNION ALL both combine results from multiple SELECT queries — but they behave differently — How does it work and what are the key takeaways?

- UNION removes duplicate rows.
- UNION ALL keeps every row, including duplicates.
- Use UNION when you need a clean unique list.
- Use UNION ALL when duplicates matter or when performance is more important.
- Small difference in syntax.
- Big difference in output.

---

<a id="q-283" name="q-283"></a>
### Question 283: CROSS JOIN creates every possible combination between two tables — How does it work and what are the key ta...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1313445850914063/)* · [⬆ Top](#top)

**Full Question:** CROSS JOIN creates every possible combination between two tables — How does it work and what are the key takeaways?

- In this example:
- 2 colours × 3 sizes = 6 result rows
- That means every colour is matched with every size.
- Use it when you need combinations like:
- Product colours
- Available sizes
- Store-product pairs
- Calendar dates with categories
- But use it carefully — large tables can create thousands or millions of rows very quickly.

---

<a id="q-284" name="q-284"></a>
### Question 284: SELF JOIN is used when a table needs to connect back to itself — How does it work and what are the key take...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1481852016497853/)* · [⬆ Top](#top)

**Full Question:** SELF JOIN is used when a table needs to connect back to itself — How does it work and what are the key takeaways?

- A common example: employees and managers stored in the same table.
- Here, the employees table is used twice:
- e = the employee row
- m = the manager row from the same table
- The LEFT JOIN keeps every employee, even if they do not have a manager.
- That’s why Oliver still appears with NULL as the manager name.

---

<a id="q-285" name="q-285"></a>
### Question 285: What is ROLLUP makes subtotals automatic, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/968053682889008/)* · [⬆ Top](#top)

- Instead of writing separate queries for product totals, category totals, and grand totals, ROLLUP creates the summary levels in one result.
- Think of it like this:
- → category subtotals
- And GROUPING() helps label those subtotal rows clearly, so your output is easier to read.

---

<a id="q-286" name="q-286"></a>
### Question 286: LEAD helps you look forward in your data — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1873897693287907/)* · [⬆ Top](#top)

- Instead of comparing a row with the previous one, LEAD reads the next row based on your ORDER BY.
- Finding the next sale amount
- Tracking changes between rows
- Comparing current vs upcoming values
- Spotting increases and drops in sequence
- Small function. Big difference in time-series analysis.

---

<a id="q-287" name="q-287"></a>
### Question 287: EXISTS is perfect when you only need to check whether related rows are present — How does it work and what ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/26954258317569760/)* · [⬆ Top](#top)

**Full Question:** EXISTS is perfect when you only need to check whether related rows are present — How does it work and what are the key takeaways?

- Here, we are finding customers who have placed at least one order.
- EXISTS does not need to return real data from the subquery.
- It only checks whether a matching row exists.
- EXISTS = keeps rows when a match is found
- SELECT 1 = enough because we only check existence
- NOT EXISTS = finds rows with no matching records
- A clean pattern for customer/order checks, missing data checks, and validation queries.

---

<a id="q-288" name="q-288"></a>
### Question 288: OUTER APPLY is the safer choice when you want to keep every row from the main table — How does it work and ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1915210022384454/)* · [⬆ Top](#top)

**Full Question:** OUTER APPLY is the safer choice when you want to keep every row from the main table — How does it work and what are the key takeaways?

- In this example, every customer stays in the result — even Charlotte, who has no orders.
- The key difference:
- CROSS APPLY = only keeps rows with a match
- OUTER APPLY = keeps outer rows even when no match exists
- TOP 1 = picks the best matching row
- ORDER BY = controls which row is selected
- Useful when you need “latest record per item” logic without losing unmatched rows.

---

<a id="q-289" name="q-289"></a>
### Question 289: Elasticsearch — How Search Really Works 🔍 — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/749838564831983/)* · [⬆ Top](#top)

- Elasticsearch turns raw data into lightning-fast search results by combining smart indexing with distributed architecture.
- Here’s the flow in simple terms:
- Data is ingested as JSON
- Text is analyzed & tokenized (e.g., “cat tree”)
- Tokens are stored in an inverted index
- Data is distributed across nodes for scalability
- Queries are parsed and interpreted
- Results are scored, ranked, and returned in milliseconds
- ⚡ Why it’s powerful
- Near real-time search
- Horizontal scalability
- Relevance-based ranking
- Built for logs, metrics, and full-text search
- Traditional databases store data.
- Elasticsearch organizes meaning for search.

---

<a id="q-290" name="q-290"></a>
### Question 290: Linux Boot Process — Explained Step by Step 🐧⚙️ — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/903963722009889/)* · [⬆ Top](#top)

- From pressing the power button to seeing the login screen, Linux follows a well-defined startup sequence.
- The system is powered on and control is handed to the firmware.
- Initial hardware checks (POST) are performed and bootable devices are detected.
- Choose Boot Device
- The firmware selects the configured disk or device to boot from.
- Boot Loader (GRUB)
- GRUB loads the Linux kernel and initial RAM filesystem, based on its configuration.
- Kernel Initialization
- The kernel initializes hardware, mounts the root filesystem, and prepares the system.
- systemd (PID 1)
- The first user-space process starts and takes control of service management.
- Targets & Startup Services
- systemd activates targets (like multi-user or graphical) and starts required services.
- Startup scripts complete, and users can log in.
- Clean, structured, and highly reliable — this is what makes Linux booting both powerful and predictable.

---

<a id="q-291" name="q-291"></a>
### Question 291: Finding Missing Records with LEFT JOIN + IS NULL 🔍 — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1811004159601442/)* · [⬆ Top](#top)

- When you need to find rows without a match, LEFT JOIN combined with IS NULL is the correct pattern.
- A common mistake is checking nullable columns without understanding how joins work.
- The safest approach is to check a non-nullable key from the right table.
- Why this matters • Prevents misleading results
- Makes intent clear
- Works reliably in analytics and reporting
- This pattern is widely used for: • Inactive customers
- Churn analysis
- Data quality checks
- RFM preparation
- LEFT JOIN + IS NULL = Find what’s missing

---

<a id="q-292" name="q-292"></a>
### Question 292: What is the difference between LEFT JOIN Filtering Pitfall WHERE vs ON Clause , and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1407553810918304/)* · [⬆ Top](#top)

- Using a LEFT JOIN but filtering the right table in the WHERE clause can silently change your result.
- WHERE is applied after the join
- NULL rows are removed
- LEFT JOIN behaves like an INNER JOIN
- The fix is simple:
- Move the condition to the ON clause so filtering happens during the join.
- Use WHERE to filter the left table.
- Use ON to filter the right table.
- This mistake often causes: • Missing inactive customers
- Incorrect reports
- Broken analytics and RFM models
- LEFT JOIN + WHERE on right table = INNER JOIN (most of the time)

---

<a id="q-293" name="q-293"></a>
### Question 293: com/spreadsheets/d/1bG61 UUobKemSLPkiw-txc2wYvkObS9y/edit?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=589037816843707)* · [⬆ Top](#top)

- How to Create a Search Bar in Excel
- Practice File : https://docs.google.com/spreadsheets/d/1bG61_UUobKemSLPkiw-txc2wYvkObS9y/edit?usp=drivesdk&ouid=115995760780718841338&rtpof=true&sd=true
- Let's say that you have some data in Excel. The goal is to create a search bar so that you can type in a search phrase, and then get back only those records that contain the search text in the description.
- If you want to learn how to build a search bar like this, stick with me because I will teach you everything that you need to know.
- So the first thing that you're going to need is your source data stored somewhere in your Excel workbook. After that, you'll want to specify a space where you can type in your search text.
- And finally, you need a space for the results. Now you need to make sure that the result space is large enough to hold all of the possible results that you might get back.
- In this case, the source data covers three columns. So you want to make sure that the result space is three columns across.
- If you want to return every field from the source data, you also want to be sure that there isn't anything below where your results will be.
- And that's because the number of rows that you get back will change depending on the search text. So it is usually best to leave everything blank below where your results will start.
- Okie dokie, once you have your spreadsheet set up like this, you're ready to create your formula that will power the search results. Now you want to enter the formula into the top left corner of the result space.
- So in this case, that is cell B5. So select cell B5 and enter the following formula equals filter function.
- And then you want to select the entire source data range because you want back every field, not just the description. After that, add a comma and for the second argument, enter the is number function.
- And inside of this function, enter the search function. Now for the first argument of the search function, select the cell that will contain the search text. In this case, that is cell C2.
- Then add a comma and for the second argument, select the one column range that you want to search through to find the search text. In this case, you will select G5 through G20, which contains all of the descriptions.
- And that's because you are searching for the search text within the descriptions of each record. After that, close parentheses three times to complete the formula and then hit enter.
- Now when you type in a search term, you get back only those records that contain the search text within the description. Now how does this work? Let me show you.
- The search function looks for the search text within each description and returns a number reflecting the position of that text. If the search function cannot find the text, it returns an error instead.
- This array of numbers and errors is then passed to the is number function. The is number function returns a true value for each number and a false value for anything else, including errors.
- And you can also see here that I included conditional formatting to highlight all of the records where the is number function returns true.
- Finally, the filter function references the entire data range and returns only those rows that match up with the true values returned by the is number function.
- And as a result, you end up with only those records that contain the search text within the description. And that is how you can create a practical and useful search bar in Excel.
- Now before I end this video, let me show you one more thing. And that is how to search for the search text in more than one column of your source data.
- For example, what if you want to search in both the description and the title columns? Here is what you would do.
- Just like before, select the top left cell of the result space and enter the formula just like before, equals filter function, select the source data, add a comma, then add the is number function, then the search function, select the search text in cell C2 and add a comma.
- Next, select the first column that you want to search in. So let's select the titles in F5 through F20. Then close parentheses twice to close off the is number in search functions.
- Now we also want to search through the description column as well. So add a plus sign and then enter the is number function and then the search function.
- Select the search text in cell C2, add a comma, and select the descriptions this time in G5 through G20. Finally, close parentheses three times to complete the formula and press enter.
- Your formula now searches through both the title and description columns for the search text and returns any records that match.
- So whenever you want to search through more than one column, just remember to add a plus sign and then repeat the is number in search function part of the formula.
- So now the next time that you need to create an in-house search bar within Excel, you know how to do it, and you will be able to impress all of your coworkers and colleagues.
- If you learned something new, give this video a like and consider subscribing.

---

<a id="q-294" name="q-294"></a>
### Question 294: What is The IF Function, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=1137500584036833)* · [⬆ Top](#top)

- 5. The IF Function
- Spreadsheet Download Link
- Welcome to this Excel tutorial for exercises 9 and 10, the if function. Okay, let's look at exercise 9. We want to use the if function to analyze if the students pass the exam. Let's take a look at the passing score.
- We see that the passing score is an 80. So if they get greater than or equal to 80, they will pass the course. If they get less than 80, they fail the course. That's how we're going to grade them.
- And we're going to put the pass and fail in the blue cells here for each of these five students. Before we do that, let's take a look at a function called the if function which can perform this in Excel.
- The if function is previewed here. We see that it follows this general format. Start with an equal sign like all functions. Then you type if and then you open the parentheses. It has three arguments.
- 1, 2, 3 and then you close the parentheses. Let's take a look at these three parts. First is the logical test. A logical test can take many forms. Here are some of them down here.
- We can check if a number is smaller than another number, greater than another number, equal to another number, smaller than or equal to another number, greater than or equal to another number, using these symbols.
- Here's a little example of each of these. 2 is less than 3. 8 is greater than 5. 5 equals 5. 4 is less than or equal to 6 and 6 is greater than or equal to 3.
- We're going to use one of these in the logical test part of the if function. The second argument, the value if true. This is where you can input what you want Excel to return if the logical test turns out to be true.
- If you want to use words here, you have to put the words inside quotations. If you want to use numbers, you don't have to use quotations. Finally, the third argument, value if false.
- This is what you would put if the logical test fails. If the logical test is not true, whatever you place here will be displayed in the cell. Again, if you want to use words, you have to use quotations.
- OK, now let's do this. Let's check if Robert passed the exam. We see clearly that Robert scored 73. He definitely did not pass. We should write failed here. But let's let Excel do this for us.
- So, equals if open parentheses, the logical test is whether this number is greater than this number.
- If we're going to let students that have the same as the score to pass past the class, we should also include greater than or equal to. This way, if someone scores 80, they will pass the course as well. But 79 will fail.
- OK, so that's the test, comma. If this is true, then we're going to pass the student. So, in quotations, we're going to write past, comma. This is the value if the logical test fails. Failed.
- Let's hit enter and see what happens. We expected Robert to fail because 73 is not greater than or equal to 80. So, the logical test was false. And so, the second part, the value if false was displayed.
- OK, let's try that again for Barbara. Equals if open parentheses, Barbara's test score, instead of typing 85, we reference the cell is greater than or equal to the passing test score.
- Now, that's exactly what we did for Robert. But here, I want to change something before I continue.
- I want to make cell C6 an absolute cell reference because I don't want to repeat this again for the remaining three students. The passing score doesn't change.
- But the student score will change when I auto fill this formula down. So, I want to make C6 an absolute cell reference and leave C10 a relative cell reference. So, let's do that here. I hit the F4 key on the keyboard.
- I get the dollar signs in front of the C and the 6. C6 is now an absolute cell reference. comma, value if true, is identical to what we did above. I want Excel to return the word past to me so I put it in quotations.
- And then, value of false, the third argument failed. Enter, Barbara passed. Not only that, but we don't have to repeat this for the rest of these students.
- We can simply drag this formula down and it should work properly. Let's just double check. James failed, Mary failed, Robert failed because all of their scores were less than 80. Barbara passed and Jennifer passed.
- Looks like it's working properly. Okay, great. So, that's the if function. It's important to play around with some of these different logical tests. Use the one that's appropriate for the situation. Okay, great.
- Let's move on to exercise 10. In exercise 10, the sales rep in company A gets a bonus if they sell more than or equal to $50,000 during a month. The bonus is $1,000.
- We're asked to calculate each person's bonus by using the if function. First off, we see the sales target. It's in a sale and we see the bonus. It's also in a sale. So, we're not going to type $50,000 and $1,000.
- We're going to always refer to these sales. Next, we see that we have five sales reps. Here are their sales results after the month. Now, we want to calculate whether they're going to get a bonus or not.
- And we're going to actually put the bonus amount. Some will get zero bonus. Some will get 1,000 bonus. So, let's do this with the if function. Okay.
- Equals if we want to see if Robert, his sales, which is in sales C25, is greater than or equal to the sales target.
- Now, I can already tell that I'm going to need to lock sales C21 and make it an absolute reference because I don't want to repeat this formula for the rest of these. Sales reps.
- So, I'm going to go ahead and lock this cell by hitting the F4 key on the keyboard. What I've done is made this cell stationary, absolute reference, and left to this cell a relative reference.
- So, when I drag this formula down, this cell reference will change, but this cell reference will not change. Okay, great. Now, going back to the if function, second argument, comma, value if true.
- Well, let's think about it. If cell C25 is greater than or equal to the sales target, cell C21, then the person, the sales rep, should get a bonus of this amount. Okay, great. Let's do that. I can type 1000 here.
- Or, since it's in a cell, I can click on the cell and use a cell reference for value if true.
- I also want to lock this cell reference because, again, I don't want this to change when I pull this formula down and use autofill. Next, value if false.
- Well, if C25 is not greater than or equal to C21, the sales target, then the person, the sales rep, should get zero bonus. So, we'll type zero, and then we'll close the parentheses.
- We've given the F function all three parts. Hit enter, and we see that Robert gets zero bonus.
- Now, since we took time, and we properly input the F function, and we properly used absolute cell references, I can drag this formula down using the bottom right hand corner, and by autofilling the rest of the sales people, I save a lot of time.
- I see that Barbara gets a bonus, Jennifer gets a bonus, and Mary gets a bonus. But James did not meet the sales target, and Robert did not meet the sales target, so they get no bonus. Okay, great.
- Now, before we finish, let's see what happens if we change the sales target. Let's say we make it more difficult for sales reps to get the bonus.
- So, let's say they have to sell $70,000 during a month to get the $1,000 bonus. Well, I can simply change that by updating the sales target, and as you see, everything was updated automatically after I pushed enter.
- Now, the only sales rep who meets the sales target is Jennifer, and she just makes it because she meets it exactly, so she gets a bonus of $1,000, whereas the rest of these guys did not meet the sales target, so they all got zero sales bonus.
- Let's see what happens if we make the sales target less, say $20,000. Now, more people should get bonuses, I think.
- Hit enter, and you see, everybody's getting sales bonuses because everybody has gotten at least $20,000 in monthly sales. So, this is the beauty of using sell references and formulas in Excel.
- Everything will update when you change one of the numbers. Thank you for following this course. I hope you enjoyed it so far. If you want to learn more about Excel, take this to the next level.
- I would recommend checking out our next course. I have added some information about it under this video. There is so much more you can do with Excel.
- For example, analysis of big data sets with pivot tables and pivot charts, and how to record macros. You will also learn how to use the 30 most used Excel functions, including VLOOKUP.
- I hope you will continue your journey with us. Until next time, take care.

---

<a id="q-295" name="q-295"></a>
### Question 295: But can I use cell references to get the same result?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=1510940103192707)* · [⬆ Top](#top)

- Part 1 - THE FUNDAMENTALS
- Spreadsheet Download Link
- Welcome to this beginner's course in Excel. I'm really excited that you decided to join me in this course.
- In this first video, I will teach you the fundamentals of Excel, and I will show you some tips and tricks on how you can use Excel as an efficient tool. In the next four videos, we are going to do 10 exercises.
- I believe the best way to learn Excel is to do exercises. So I recommend that you download the exercises before you watch the next videos.
- If you have any questions during the course, please contact me by writing a comment under the videos or by sending me an email. I hope you enjoy this course. Let's get started.
- When you first open Microsoft Excel, there's a lot of things that you need to be aware of. So let's go through some of the basics. First off, when you first open Microsoft Excel, you're presented with a worksheet.
- A worksheet contains cells, and so now you see me clicking on a few of these cells. There are columns in a worksheet. Those go along the top, and there are rows. Let's talk a little bit about the columns.
- You see the columns are labeled with letters. A, B, C, D, and so on. This goes on for quite some time. In fact, if I go over to the right, you'll see that this goes on for quite a few columns.
- In fact, there are hundreds and thousands of possible columns that you can include. Now, let's go back to the column A. Same thing goes for rows.
- If I go down the rows, you see that they're labeled with numbers, 1, 2, 3, and so on. As I scroll down, you'll see that there are hundreds, if not thousands of rows. In fact, you can even have a million rows.
- So you can deal with some pretty big data sets in Microsoft Excel. Now, columns and rows combine together to give us cell references. So let me just click on a cell.
- So you see here, I just arbitrarily clicked on a cell, and this cell, just like any other cell, has a reference. This particular cell is in column D, row 7. So we say that this cell's reference is D7.
- The same goes for any other cell on the worksheet. In addition to worksheet, a workbook, which is what you have when you open up Microsoft Excel, can contain multiple worksheets.
- So, since we're looking at one worksheet now, let's look at another one. At the bottom left-hand corner, you see that when you open up Microsoft Excel, there can be multiple worksheets. We are in sheet 1 at the moment.
- If we click on sheet 2, we'll go to a new sheet. That's something we're going to get to later. But you can add new sheets and subtract sheets at your will. The way you add a sheet is by clicking the plus sign here.
- And you see, I got a new sheet, sheet 3, and I can move that sheet around wherever I wish. And I can double-click on it and give it a new name.
- I could also get rid of the sheet if I don't want it by right-clicking on it and saying delete. And now I'm back to the original two sheets I started with.
- Next, let's learn how to insert text, numbers, and formulas into the cells. So, let's click on some arbitrary cell and first remember how the references work.
- So, I click here, I'm in cell H5, because I'm in column H, row 5. Now, let me start inserting some text. So, let's put some names of people I know. Inputing text is as simple as clicking in a cell and starting to type.
- Now, you can do this in two ways. When you click on a cell, you can directly type into the cell as you saw I just did.
- If you want to try the alternative way, you click on a cell, and then instead of typing directly, you can go up here into what's called the formula bar.
- And you can type your text numbers or formulas in here and hit enter and the text is in the cell. Also, notice that if I click in a cell, I can tell the cell reference both by noticing the column and the row.
- And by looking at the top left corner here, I'm in the name box, I get the cell reference. So, this cell is H5, as we learned earlier.
- I can also delete the contents of the cell quite easily by clicking on the cell one time and hitting the delete key, not the backspace key. I can also insert numbers into cell in much the same way.
- So, next to this cell in cell H, sorry, I5, let's type in some numbers. It's as simple as typing them in directly into the cell or through the formula bar.
- Finally, let's learn how to adjust the width of a column and then we'll move on to formulas. So, as you can see there's a lot of empty space here in the cell.
- If I don't like to see that empty space, I can change the width of the cell by simply going up to the cell to the right of that cell.
- The cell column, I can grab this edge and pull it to make it narrower or wider, as I wish. I can also double-click and the cell will automatically fit to all the contents in the column.
- Now, let's see what formulas look like in Excel. Sometimes it's interesting to not just input numbers and words, but to calculate some formula using those numbers. So, let's say that I want to add up these numbers.
- So, this will be a brief introduction to what formulas look like in Excel. Now, of course, I can pull out my calculator and add these numbers up, but it turns out Excel is quite a powerful calculator itself.
- So, I choose the cell where I want the sum to be located, maybe directly below, and then I go up to this section on the top right corner and I click on this arrow and choose sum.
- Excel automatically suggests a group of cells that I would like to sum. If that's correct, which it is, I can just hit enter here and I get the sum of these four cells.
- Now, I can also do that in any cell, not directly below, I can go to the right, for example, and I can go over here to auto sum, choose sum, and you see here, it's suggesting that I'm just summing this number.
- Sometimes, it does a good job, as you saw, and sometimes, it's not what you want. So, if you want to adjust what it suggested, you simply need to re-highlight the range that you're interested in.
- So, I want these four numbers summed. So, instead of hitting enter, I re-highlight what I'm interested and then hit enter. And I get the same exact result, which is 205.
- Now, a good tool when you're working in Excel is oftentimes you'll make a mistake and you'll want to undo that mistake. In the top left-hand corner, there are two arrows, curvy-looking arrows.
- One of them is undo and the other is redo. So, you can go back and forward undoing mistakes and redoing them if you want to go forward again.
- So, let's pretend the last thing that I did was a mistake, and I want it to go away. I can delete it, but I can also undo. So, let's click undo. And you see my formula for summing the cells disappears.
- I can redo it as well. Let's learn some basic arithmetic in Excel. So, on your keyboard, you're going to find a few symbols and they are quite what you would expect them to be. The plus sign, the minus sign.
- Multiplication is the asterisk or star symbol on the keyboard, and division is the forward slash. Let's actually use these to do some basic arithmetic.
- So, let's click on a cell directly to the right of plus and let's add two numbers. Whenever you want to do a formula in Excel, you need to start with the equal sign. So, let's add two plus two.
- So, you can use Excel as a very simple calculator. Let's subtract two from two. Let's multiply two times two.
- You see, I didn't start with the equal sign, and if you don't start with the equal sign, Excel will interpret this as some form of text. So, let's correct that.
- Now, it gets interpreted as a formula and it gets calculated, two divided by two. As we see, these are simple arithmetic, but Excel is capable of much more as well. But let's start with the basics.
- Now, in addition to the way that we just calculated these numbers, we could have also used cell references in our formula instead of typing in the numbers two plus two.
- For example, let's put the number two and five in these two cells. Now, if I want the sum of these two cells, I know already that I can do two plus five. Let's see, equals.
- Now, instead of typing two, I'm going to click on the cell that contains two, then use the plus sign. Then, instead of clicking five, I'm going to click on the cell that contains five. And I get the same result.
- And the same goes for all other forms of arithmetic. So, let's do some multiplication as well. So, let's say I want to multiply two times five. Of course, we know that equals ten.
- But let's use cell references equals two times five. Ten. Perfect. Let me say a word now about formatting.
- So, sometimes you want to format yourselves to represent currency, sometimes percentages, sometimes you want to show numbers with commas and decimal places. So, turns out you have complete control.
- So, click on the cell that you want to change the format of. Let's say this is a $50. So, if I want the dollar sign, I click on the cell. And as you can see, I can choose various currencies here.
- Euro, dollars, pounds, et cetera. And if I get this symbol, so this is two lessons in one, this just indicates that what I'm looking at here can fit in the cell. So, I need to adjust the column width. There we go.
- Not only do you see that if a cell is too small for its context to be viewed, you get the number sign, but you also see that we changed the format of this cell from just a plain old number to a currency, specifically dollars.
- Let's change the guy below to be Euros. Now, if we don't need the decimal places, we can also adjust those. So, you can do these individually and you can do these things simultaneously.
- So, if I want to do them simultaneously, I can highlight these two. And then I go over here and you see one of these increases the number of decimal places and one decreases. And I decrease them as I see fit.
- In addition to currency, sometimes you're dealing with percentages. So, let's say we're dealing with 25%. And I want this to be formatted as a percentage and not as a decimal format.
- So, I click on the cell and in the same group of operations here, I click on percentage. And now I have myself percentage. And I can increase and decrease the decimals as I see fit. One final word about formatting.
- Let's say we're dealing with a very big number. Let me make up a big number in cell I too. A very messy number. In fact, if it's very big, sometimes Excel automatically decides to use scientific notation.
- If you don't like scientific notation and you want to see this number, you can make the cell a little wider and then you're seeing it in its raw form. But still, wouldn't you agree that that's difficult to interpret?
- I would much rather have commas in the appropriate places. So, I click on the cell and there is an option in the same group with a comma. I click on comma.
- I have a problem which I faced before, which now I know means I need to make my cell wider. It's too small to contain the number. So, I make it wider and wider.
- And here I see that this was actually a giant number, 2,565,849,735 and 00 decimal places. I don't need those. Let me say another word about functions and formulas. As you saw earlier, we used the sum function.
- And then we did some basic arithmetic as well. Turns out there are tons and tons of more functions and formulas in Excel. Let me show you where you can start to find some of them.
- The first group are the most often used formulas. And they're in the home ribbon in the same group that we saw earlier, the auto sum group.
- So, if we click on the arrow, we see that there is a sum function, average, count, max, and min. These tend to be used so often that Excel has decided to put them front and center so you can access them very quickly.
- But it turns out there are a lot more functions. And one way to see some of them is to click on the formulas ribbon. And then you see all these functions. There's the group that we just looked at.
- But in addition to that, there are grouped financial functions, logical functions, text, date and time, look up in reference, math, and then some additional functions for more specific tasks.
- So, if there's something that you're thinking of doing in Excel, it turns out that there's probably a formula already ready for you to use. Alright, I think we did enough on this sheet.
- Let's go to the second sheet that you saw earlier, where we can continue developing some of our fundamental Excel skills. So, I'm going to click on sheet 2.
- And as you can see on sheet 2, I prepared some data for us to play around with. So, what are we looking at here very quickly? We're looking at some students, and we're looking at their test scores.
- And I see I have a column here, which is empty, which is called average, as well as the lowest average and highest average scores. Let's work on this data first, and then we'll move on to the second data set.
- So, let's get the average test score for all of these students. It turns out there are seven of them. So, how do I do this? Well, first off, I've decided I want to put the average for Barbara over here in cell F3.
- It's appropriate. How can I do this? Well, I'll go back to the home ribbon, and I'll go back to where I did the sum function, and I see that there's an average function.
- I click on the average function, Excel suggests the three numbers to the left. And those are the numbers I want to average, so I simply hit enter. And we see that Barbara's average test score was of 46.
- Not so great, is it? I want to do the same thing for Jennifer, Robert, James, all the way down to Linda. But I don't want to have to repeat that process each time.
- So, how can I use some of Excel's capabilities to make my life easier? Well, first, I did it for Barbara. I have to do that.
- When I'm done with that, if I want to repeat that same formula for all the rest of the rows, I simply go to the bottom right hand corner of the cell, and I get this black plus sign.
- Once I have that black plus sign, I click and I hold. And then I drag. I drag down until I'm satisfied, and then I stop. This is called auto filling.
- And what it does, as you can see, is it calculated the average score for each of the students. It basically repeated the same formula that I did for Barbara for the rest of the students. So, that's a great time saver.
- Let's also get the average test score for each of the tests. That might be interesting. This time, I'll put it under each test. So, I'll click on the cell, then I'll go over to AutoSum. Click Average.
- Excel suggests all the numbers above, which is appropriate, so I hit Enter. And I see the average score for test 1 was 50. Again, I don't need to repeat this for test 2 and 3.
- I simply can grab the bottom right hand corner and drag it to the right. Just like I dragged down earlier, I can auto fill to the left and to the right. Okay, great, that was really quick.
- If I wanted to get those averages with a calculator, it would have definitely taken me a lot longer than that. Let's also go ahead and get the average of all the scores for the students.
- Let's drag this cell one more to the right. And this 51.5, to me, indicates that the average of the averages was 51.5. Okay, what do I have here?
- I want to get the lowest average test score and the highest average test score. Here are the test scores. So, it turns out there is a function that will get both of these for us.
- So, the lowest or the minimum you might have seen this earlier is in the same group, minimum. Except this time, Excel is suggesting the wrong numbers. I need to give it the numbers I want it to find the minimum of.
- So, I highlight the average test scores of the students. And I see the minimum test score was in fact 33, which was James. For the max, it's very similar. I click in the cell and I go over to max.
- This time, Excel's not suggesting the right thing again. I need to highlight the appropriate numbers. And I know already just from looking at these numbers that the maximum is going to be 69.
- Let's see if the function works properly. And in fact, it does. Before we go on to the next dataset, let's also learn how to make charts in Excel. So, a real basic introduction to making charts.
- The quickest way to make a chart is if you can highlight the cells where you want to make the chart out of. So, I'm going to go ahead and highlight this group of cells.
- A group of cells sometimes is called a range or an array. I go over to the insert ribbon. And then I go over to charts. And I see that I have a lot of choices. So, I think an appropriate chart here may be a bar chart.
- So, I click on the bar chart group and I see I have a few choices. I hover over these and I get some previews. So, at this point, I'm going to go ahead and just take a 2D column chart.
- I can drag the chart and put it wherever I would like. I can make it bigger or smaller by grabbing the corner. I can rename the title of the chart by clicking on it and saying whatever I wanted to say. Start typing.
- And then I can play around with a little bit of formatting by using some of these presets over here. So, you see some of these are really pretty looking. So, let's just choose one. I like this one. Very edgy.
- And maybe instead of test chart, let's call this test scores. Okay, so that's how you make a chart. It's as quick as that.
- You can make a very pretty column chart by simply highlighting the range and then playing around a little bit with the chart styles. Retitling and you got yourself a very informative and pretty chart.
- Okay, now we're ready to move to this next data set here. So, let me scroll down a bit and zoom in a bit. By the way, you could zoom in and out in the bottom left hand corner. So, what are we looking at here?
- We're looking at the exchange rate of US dollars to euros. I have 300 US dollars in this cell and I want to convert that to euros.
- So, I know that if I had a calculator, I can multiply how many dollars I have by the exchange rate to euros. And I would get how many euros I have. Let's put that over here. Remember, formulas start with equal sign.
- Then I want to multiply this cell by this cell. And I see that 300 US dollars will give me 264 euros. I can do the same thing for each of the remaining cells, except there's going to be one problem.
- If I drag the formula down and I use the autofill skill that we learned a moment ago, let's see what happens. It looks like I'm getting unusual results. Something must be going wrong. Let's investigate.
- By clicking on the cell, I can look at the formula bar and I can see what's being done. In fact, I can even click in the formula bar and Excel will highlight the cells that are involved in the formula.
- And this helps me a lot in seeing what went wrong. So, look what happened here.
- When I used autofill and I dragged the initial formula I created down to the next cell, both the exchange rate reference and the dollar reference also moved down.
- They moved down because they are called relative references. Relative references move when you drag them up and down, left and right. Sometimes you want that to be the case.
- Sometimes you don't want the reference to change. In this case, you can reason that we wanted the reference to change from 300 to 250 for this cell, but we didn't want this cell reference to move.
- So, how can we fix that? Well, turns out there is a form of referencing called absolute referencing and that will actually cement the reference so it doesn't change when you use autofill and you drag a formula.
- So, let's correct this and see if it works. Let's delete the contents of all these cells. Let's go back to our original formula. Let's delete it and let's start from scratch. This cell equals this cell times this cell.
- That's exactly what we did. And that is not incorrect. However, if I intend to drag this formula down, I know what's going to happen. So, I want this cell to be an absolute reference and not move.
- So, the way I do that is I go in the formula bar and make sure that it's the correct cell I want to make absolute.
- So, I click on it and then I hit the F4 key on my keyboard and what Excel does is it puts dollar signs, as you can see, around the letter of the column and the number of the row. That is an absolute cell reference.
- Let's see what happens. 264, exactly what we got before. But let's now drag down and see what happens. Well, these look like reasonable results. Let's click on the last one and see exactly what happened.
- As we can see, when we drag the formula down, the row changed for this cell reference. But the exchange rates stayed the same because we used absolute cell references.
- So, sometimes relative cell references are appropriate and sometimes absolute cell references are important. Make sure you think through and determine which is appropriate.
- Let's conclude this initial video by going through some other autofill capabilities in Excel. So, turns out there are some convenient ways of using autofill so you don't have to type a lot.
- So, let's say you're working with data where you're dealing with the day of the week. So, you type the first day, Monday, and then you want to type Tuesday. It turns out you don't need to keep typing this.
- Just type Monday and in the same way that you used autofill for the formulas above. Grab the bottom right hand corner and drag to the right and you'll see a preview.
- Excel recognizes the word Monday and knows it's a day of the week. And if you drag it to the right, we'll fill the rest of the days of the week. Turns out we can do this with months as well, January.
- February, March, April, May, June, July, August, September, October, November, December. That saves us a lot of time. You can also do this with numbers. One, I want number two in the second cell so I can use autofill.
- I can grab the bottom right hand corner. This time, though, I have to hold the control key while I drag and Excel will increment up by one, up to the point where I'm interested and if I stop here, of course, I'll get 12.
- How about if you want to increment by some other number? So let's say we want to go two, four, six, eight. Well, there you have to train Excel a bit. If you start at two and you drag, it's going to go three next.
- So you don't want that. What you need to do is give it the second number and then highlight both of these.
- Then begin autofilling by grabbing the bottom right hand corner and Excel will automatically recognize that you're going up by two and will autofill the rest of the styles until you stop in increments of two.
- Finally, you could use this with some arbitrary names as well. Let's say you have a few teams that you're working on.
- Team one, instead of typing team two, team three, team four, I can simply drag and Excel will recognize this and autofill the team number. Everything we did here, you could also have done along the columns as well.
- So for example, team one, if I don't want to go left and right, I can go down and Excel will autofill going down as well.
- So you can use autofill with formulas and in other ways by dragging to the right, to the left, up or down, usually down and to the right. Thank you for watching this video.
- I hope you enjoyed it and learned something useful. In the next video, we're going to go through some exercises. Again, I recommend that you download the worksheet first and then try to do the exercises first.
- The best way to learn Excel is by doing. See you tomorrow!

---

<a id="q-296" name="q-296"></a>
### Question 296: What happens when your simple website starts getting more and more users?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1673177187931733/)* · [⬆ Top](#top)

- Comment for part 2 !!!
- #System Design from Zero to Millions of Users 🚀
- You start with a single server → hit scaling limits → explore vertical & horizontal scaling → introduce a Load Balancer → and then enter the world of database scaling.
- This is just the beginning.
- We’re breaking down the entire system design journey chapter by chapter, practically.
- This is Chapter 1 — Scale | Video 1.1
- Agar tu mein system design properly seek na hai, tu hai series tu maare le hai. Welcome to the first episode of our system design series.
- Ham lxu ki famous system design book, ko chapter by chapter, sub unit by sub unit, breakdown kar nye vande hai. Aur aaj hai video, 1.1. Chapter 1, scale from zero to millions of users.
- Bhi imagine kuru tu mneg website bhai. Start in mein tu maare pasik, bhoot simple setup hai. Eig server, jha tu maare kodra nora hai. Aur eig user jo tu maare le website, access kar nye. Lekin ek important question hai.
- User ko pata ke si chalega ki tu maare server exactly, kha par hai. Yaha hai aad hai kond saat DNS ka. Tu m browser mein domain name enter kar tu, DNS ko corresponding IP address mi resolf krita hai.
- Aad hai IP address basically server tak pohch nye ka, address hai. Abhi server tu maare persona laptop bhi osak saat hai. Jha sai ki local host. Aur ye tmari website ke lakhko users ko access kar nye wala hai.
- To tummeh production server ya virtual machine, chaleye hai chaleye. Aad haja sai users badege, eig server eventually enough nye ho. Ta bata hai kond saatapto scaling. To basic approach hai.
- Vertical scaling, matlab server ko, aur powerful bnado, moor CPU, moor RAM, peta machine. Seken aata hai, horizontal scaling. Matlab eig server ke jaga, multiple servers hi aad kar tu. Lekin abik naya problema aad haja.
- User ko kha sai pata chalega ki request kis server pejaneye. Yaha hai par aata hai, concept of load balancer. Load balancer users ke request ko multiple servers ke beach mein distribute kar tha hai.
- User ek public endpoint ko hit kar tha hai. Aur load balancer, internally available servers ke beach traffic distribute kar tha hai. Aur obviously, server ke saathanme data distor karanapadega.
- Yaha hai bata hai, agla big decision. SQL, ya no SQL. Aur scaling, data base, aur load balancer link ke saat saat, kaafi intersteem problema saage aane wali hai. To aeta chapter 1 ka, first step.
- Next video me haam, ii si system ko aage scale karengde. Aur agar system design ko, retna nahi hai, aactually samajna hai.
- To follow, because, haam is puri book ko, chapter by chapter, tactically breakdown kaane wali hai.

---

<a id="q-297" name="q-297"></a>
### Question 297: Back-of-the-envelope estimation se pata chalta hai ki actual bottleneck kahan hai: — YouTube ko design karn...

> *Source: [DietCokeCode](https://www.facebook.com/reel/2158402014777302/)* · [⬆ Top](#top)

**Full Question:** Back-of-the-envelope estimation se pata chalta hai ki actual bottleneck kahan hai: — YouTube ko design karna hai?

- YouTube ko design karna hai? Pehle numbers samjho. 📊
- → 50 uploads/sec
- → ~3.6 PB new storage/day
- → ~90 Tbps video delivery
- → ~70K views/sec
- → ~1400:1 read-to-write ratio
- Aur in numbers se directly design decisions nikalte hain:
- Transcoding → compute bottleneck
- Storage → cost & scale problem
- Video delivery → CDN/edge required
- Views → hot-key problem
- System Design interviews mein sirf numbers calculate mat karo — numbers ko design decisions se connect karo.
- Part 3 mein YouTube ka API + high-level architecture design karenge.
- Comment “PART 3” if you want the next part.
- In the last part, there is a requirement set. And those steps are the lowest in the entire interview. Numbers. This is not a busy work. Numbers tell you where the design will break. Let's start from uploads.
- Every minute of YouTube is uploaded 5-10 hours a day. That means 7-10,000 hours in a day. The average video is 10 minutes. So, every day is 43 lakh videos. That is, only 50 uploads per second.
- It seems to be less in the sun. But every upload has heavy transcoding. So, on the right side, the problem is not the request. It is a computer. Up storage. 1 hour video. All the formats are available for 5 GB.
- 7-20,000 hours into 5 GB. That means, daily 3.6 petabytes. A year's worth of 1.3 exabytes. A tip. Let's call it a unit's one step. GB, TB, TB, EB. Every step. In 2000. If we skip steps, then the answer is 1000.
- Now, the real monster. Watching. 1 billion hours is seen. 1 hour means 1 GB data. So, we have to deliver an exabyte. 90 terabytes per second. This is not possible from its server. Video should be 5% on the viewer's edge.
- And views should be 6 billion daily. That means, 7,000 views per second. In the viral video, everyone will wait for 1 counter. The problem of hot is ready. Read to write ratio, 1400 is to 1.
- Estimation, we always end up with bottlenecks. Bandwidth and storage costs will be eaten. Transcoding will be consumed. Views counts, hotkeys will be made. And each design decision has a reason behind it.
- Part 3 should be written in the comments. In the next part, API and high level architecture. Follow, and do not miss the series.

---

<a id="q-298" name="q-298"></a>
### Question 298: Ab baat karte hain ek deceptively simple problem ki: 3 GB video upload kaise hoga?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1435554235455931/)* · [⬆ Top](#top)

- Designing YouTube end to end — Part 4 🚀
- Weak network, connection drop at 80%... kya poora video dobara upload karna padega?
- Is part mein dekho:
- → Chunked & resumable uploads
- → Pre-signed URLs
- → Parallel uploads
- → Failed chunks ka retry
- → Transactional Outbox + Kafka
- → Incomplete uploads ka cleanup
- Aur ye sirf upload nahi hai — interview mein failure scenarios handle karna bhi equally important hai.
- Part 5 mein raw video ko watchable banayenge: transcoding + safety checks + processing pipeline.
- Comment “PART 5” if you want the next part.
- In the interview, one question is very common. Design YouTube end-to-end. And we are designing YouTube from zero to end-to-end. In the platform, there is a deceptively simple problem on video upload.
- Socho creator is uploading 3GB of phone from 3GB. Netwa is weak, 80% pick connection drop. Now, from zero to the other? Obviously not. How do YouTube solve this problem? First of all, let's start with our API servers.
- The service is made by a video ID whose status is uploading. And for every chunk, it gives a pre-signed URL. Pre-signed URL is a valid ticket. A specific place, a specific file or limited time value.
- Now, the client uploads 10 MB chunks directly to the store. After every successful chunk receives a receipt. The client tracks all the receipts. No chunk failed. Just send the same chunk again. Not a whole 3GB video.
- Now, interesting question. The upload service did not see actual bytes. So, how did it come to know that the upload was completed? The client says, it's done. All these receipts verify the storage.
- Every part exists, and it matches the expected data. That's all the parts of the mine and the final video. Then, the final check. The file's size is the same, which was mentioned at the start of the upload.
- Just like the airport. The passenger says, it's my 3 bags. The airline counts the tags and verifies it. Now, the app is inside. The creator came back. The system will check which parts are missing.
- The fresh URLs will take. And the same chunks will be uploaded. And if the creator has never come back. The upload session expires. And in storage, the incomplete chunks will eventually be cleaned up.
- The upload was successfully confirmed. The service is published on the video upload event. And here, an important distributed system problem comes. The database is updated. But, if it's not published on the cover event.
- Or if the event is published or if the database is updated. That's why it is used here. Transactional outbox. The database update and the event is to coordinate in a reliable way.
- This detail shows the interviewer that you are not only making boxes. Failure scenarios are also being thought. Part 5 should be written in the comments.
- In the next part, we will see how raw videos are actually watchable. Transcoding, safety checks and full processing pipeline. Follow and don't miss the series.

---

<a id="q-299" name="q-299"></a>
### Question 299: Now a rider has booked the system and the driver has sent a ride request But the driver has not seen the no...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1541082608146567/)* · [⬆ Top](#top)

**Full Question:** Now a rider has booked the system and the driver has sent a ride request But the driver has not seen the notification Now what will happen?

- 6 more AI certifications where the exam is included and costs $0. Part 2. Every detail below comes from the provider's own page (checked Oct 1, 2026). 🎓
- IBM SkillsBuild · AI Fundamentals: pass the graded quizzes + final assessment, Credly badge
- Cisco · Introduction to Modern AI: 6 hours, one comprehensive exam, Credly badge
- Neo4j · Generative AI Certification: 50 questions, 1 hour, 80% to pass. "There is no fee to register, take, or retake an exam"
- HubSpot Academy · AEO Fundamentals: a free certification exam on getting found by AI search
- Alteryx · Machine Learning Fundamentals: a 1-hour exam, free micro-credential
- Snowflake · Data Science Badge 6: hands-on LLM labs, graded by a robot, free badge
- Honest note: Snowflake's badge is graded labs, not a sit-down exam, and needs a free trial account.
- 📘 Get the Claude Code guide: https://hyperautomationlabs.gumroad.com/l/claude-code-guide
- 📲 Bite-size AI drops on Instagram: https://www.instagram.com/hyperautomationlabs/
- 🎬 Deep dives & full playbooks on YouTube: https://www.youtube.com/@hyperautomationlabs1045
- What rider will wait for the end of the ride?
- Or the same driver will go to the multiple ride request So let's solve these problems First of all we need to ensure that 1 driver will only get 1 ride request on 1st and for 1 ride request Only 1 driver can be notified for only 1 time To have the driver's request except for a decline To solve this problem we can use the registered log Whenever any driver will send the ride request In the same driver's ID, we will require a log in the register The TTA will be 10 seconds If the driver accepts the ride, then the data will be updated and the register log will be released And if the driver does not respond to the 10 seconds, then the log will automatically expire The same driver will send the same request to the same service But now there is a problem What will happen if the driver does not check the phone?
- For this we can use a delay Like Amazon SQS delay When the driver will send the request At the same time, we will do a delayed message The 10 second part process If the ride is not accepted, then the next available driver will send the request But there is a challenge in this approach So the driver will accept the ride after 10 seconds And the delayed message will also be the process So the race condition can come That's why this is a better solution Temporal or AWS step function Here you can make the entire driver matching process a durable workflow The workflow will request the driver Wait for 10 seconds And if the driver does not accept Then automatically the next driver will send the request And the most important thing is If our service crashes Then the workflow can be resumed after resizing the state But now we have solved the problem of the driver matching What happens when thousands of riders book's cab at the same time And how will the system work geographically?
- In the next part, we will solve this

---

<a id="q-300" name="q-300"></a>
### Question 300: How do you handle 100,000+ concurrent users during flash-sale traffic spikes?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1681400083605847/)* · [⬆ Top](#top)

- 1 AM. 100,000 people. One app.
- Uber system design, Part 1: functional and non-functional requirements.
- Follow so you don't miss Part 2: entities & APIs.
- Raatke ek bhajhe hai, stadiume concerta bhi khatam hoa hai aur ek lah kloog ek saath phone nikal ke kaab hoog kar hai chalo aj hiska system design kar thay jo rider sko neer bhai driver se kane kar thay uber hola ja se Pelleh functional requirement samas thay hafse pela rider start and end location dhal ke fair check karsak thay Dhoosa ra rider ride request karsak thay hoos estimated fair pe tisra request kartahi rider ko ek neer bhai aur available driver se match hoonah chay ye Chauta driver request acceptiya decline karsak thay and pick up drop location thay navigate karsak thay Rating ride sko advance me shidul kata hiya advance feature hai Pelleh core features design kar thay haf non functional requirement samas thay which will make our application better for users to use sabse pela low latency matching match ek minute ke anthar hoonah chay ye adar vais fail kar dho 2nd strong consistency kaki kisi driver ko ek saath multiple rides assign na ho tisra hi throughput karsak p kawar siya special events jb ekhi location p 100 ke request time ab requirement clear next realme entities or API's

---

[⬅ Prev: Page 2](01-system-design-distributed-architecture-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 4 ➡](01-system-design-distributed-architecture-p4.md)
