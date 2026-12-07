<a id="top"></a>
# 1. System Design & Distributed Architecture (Part 4 of 5)

[⬅ Prev: Page 3](01-system-design-distributed-architecture-p3.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 5 ➡](01-system-design-distributed-architecture-p5.md)

- **Page:** 4 of 33 | **Questions:** `Q301–Q400` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q1–100`)](01-system-design-distributed-architecture-p1.md) · [Part 2 (`Q101–200`)](01-system-design-distributed-architecture-p2.md) · [Part 3 (`Q201–300`)](01-system-design-distributed-architecture-p3.md) · **Part 4 (`Q301–400`)** · [Part 5 (`Q401–480`)](01-system-design-distributed-architecture-p5.md)

<details>
<summary><strong>📑 Questions on This Page (Q301–Q400)</strong> — click to expand jump links</summary>

301. [Question 301: How do multiple servers coordinate without stepping on each other’s work?](#q-301)
302. [Question 302: How does WhatsApp deliver a single group message to 2,000 members almost instantly?](#q-302)
303. [Question 303: Node crash ho jaaye toh distributed system ko kaise pata chalta hai?](#q-303)
304. [Question 304: The first step in any system design interview is understanding the requirements. — Designing YouTube?](#q-304)
305. [Question 305: System Design Tribune Kaik Bhooti Common Question How would you design an Instagram feed?](#q-305)
306. [Question 306: If the communication channel is unreliable, can two generals ever be 100% certain that the other general re...](#q-306)
307. [Question 307: How does YouTube show timeline previews almost instantly?](#q-307)
308. [Question 308: What can entry-level software engineers do to stay irreplaceable in the age of AI?](#q-308)
309. [Question 309: This AI can estimate where a photograph was taken using visual clues from the image alone — How does it wor...](#q-309)
310. [Question 310: CPUs are cheaper than GPUs, but GPUs can perform thousands of calculations simultaneously, making them much...](#q-310)
311. [Question 311: How can a brief load-balancer flicker cause a WebSocket thundering-herd outage across 500K clients?](#q-311)
312. [Question 312: What step-by-step framework should you follow in any System Design interview?](#q-312)
313. [Question 313: Black Friday sale time when Amazon has a classic 10X, then how does it handle it?](#q-313)
314. [Question 314: How Instagram handles millions of likes in few seconds explained?](#q-314)
315. [Question 315: Imagine Karwa's 90th November 2023 India or Australia's final match or bookmash opay bus 1 seat available 2...](#q-315)
316. [Question 316: AMIS, ANGOO, GAL, MIKRO, SOFT, ASAPI, TEC, COMPANY, ZACHKAL, LAKIA, SYSTEM, DESIGN, INTRIO, COSTAN, PUSHRIN...](#q-316)
317. [Question 317: Sure, but how many users do we have?](#q-317)
318. [Question 318: So can you summarize back pressure?](#q-318)
319. [Question 319: Does your frontend need 50 addresses?](#q-319)
320. [Question 320: How does Event-Driven Architecture work, and what problems does it solve?](#q-320)
321. [Question 321: What if a thread crashes while holding a lock?](#q-321)
322. [Question 322: What happens when the leader of a distributed system suddenly crashes?](#q-322)
323. [Question 323: That tiny notification on your phone has a massive distributed system behind it. 📲 — And when things fail?](#q-323)
324. [Question 324: How does Google discover billions of webpages?](#q-324)
325. [Question 325: How do distributed servers generate unique IDs without a central database?](#q-325)
326. [Question 326: Why shouldn't adding a cache server overload your database Consistent Hashing ?](#q-326)
327. [Question 327: How would you design YouTube at scale?](#q-327)
328. [Question 328: 1 billion photos. — How much storage?](#q-328)
329. [Question 329: What are the foundational steps in a System Design interview Consistent Hashing & Scaling ?](#q-329)
330. [Question 330: How do you prevent one failing service from taking down your entire application Circuit Breaker ?](#q-330)
331. [Question 331: How do you handle a distributed transaction when Payment succeeds but Inventory fails Saga Pattern ?](#q-331)
332. [Question 332: That is not always a bug. Sometimes it is eventual consistency doing its job. — Payment done but order pend...](#q-332)
333. [Question 333: How does Twitter generate billions of unique tweet IDs without collisions?](#q-333)
334. [Question 334: Chaman can explain what is Gossip protocol?](#q-334)
335. [Question 335: Chamanif Solek let him get dropped on youtube and Netflix, how do the handle scaling?](#q-335)
336. [Question 336: What actually happens to your bean between new and ready?](#q-336)
337. [Question 337: Your traffic doubles overnight and one server quietly falls over while everyone watches the dashboard turn ...](#q-337)
338. [Question 338: Why Does 0.1 + 0.2 Fail Equality == in IEEE 754 Floating-Point Arithmetic?](#q-338)
339. [Question 339: What Are the Top 12 System Design Building Blocks?](#q-339)
340. [Question 340: 10 WEEK INDAR LLD & HLD can master AI System Design I launched a weekday batch in which you can study... — ...](#q-340)
341. [Question 341: Outlook outage explained — So, what did Microsoft do?](#q-341)
342. [Question 342: One crore package is Coinbase company You can get the highest package in India If you join Coinbase What is...](#q-342)
343. [Question 343: Fundamentals questions to crack any system design round — How does it work and what are the key takeaways?](#q-343)
344. [Question 344: You will never fail LLD round again — How does it work and what are the key takeaways?](#q-344)
345. [Question 345: The SG2 interview has been cracked and asked by brother to design a system What are the topics that are ver...](#q-345)
346. [Question 346: What is Rubrik company system design sheet, and how does it work?](#q-346)
347. [Question 347: Only 2 Months left.. crack system design interviews in 2 months comment for details and free resources — Ho...](#q-347)
348. [Question 348: What is the latest article in the market?](#q-348)
349. [Question 349: 2 months of hard work is needed for system design follow & comment for details — How does it work and what ...](#q-349)
350. [Question 350: 4 months of salary in Amazon SG-2 If you want to become an SG-2 — How does it work and what are the key tak...](#q-350)
351. [Question 351: So we designed, we implemented the notification status in them and notification channel, right?](#q-351)
352. [Question 352: RazorPay Hiring Process 🎉 — What's your payment discussion?](#q-352)
353. [Question 353: I am looking at the clouds behind me — How does it work and what are the key takeaways?](#q-353)
354. [Question 354: What is Trending system design questions, and how does it work?](#q-354)
355. [Question 355: What is Crack Nvidia master these questions, and how does it work?](#q-355)
356. [Question 356: Open challenge to follow this calender and get referrals after 8 weeks — How does it work and what are the ...](#q-356)
357. [Question 357: tum kisi bhi company ka system design round crack kar pawge agar tamaare basic swar fundamental questions.....](#q-357)
358. [Question 358: What is Learn practical system design, and how does it work?](#q-358)
359. [Question 359: Brother recently cracked the SD-2 interview and asked brother what was the reason for that?](#q-359)
360. [Question 360: Why you want to use a change rate capture?](#q-360)
361. [Question 361: You are watching the video on YouTube and your internet is fluctuating So you will notice that the quality ...](#q-361)
362. [Question 362: YouTube or Netflix can never buffer Because, He is a very interesting technology His name is Adaptive & Ret...](#q-362)
363. [Question 363: Random but Important questions of system Design — How does it work and what are the key takeaways?](#q-363)
364. [Question 364: What is Thankyou for this feedback, and how does it work?](#q-364)
365. [Question 365: In two months, you can interact with your system design by following this road In low-level design, you hav...](#q-365)
366. [Question 366: Switch Job in 2 months — What is the shortening?](#q-366)
367. [Question 367: What is the use of optimistic locking?](#q-367)
368. [Question 368: What is Service to Product based company Transition, and how does it work?](#q-368)
369. [Question 369: What is the data based partitioning and sharding?](#q-369)
370. [Question 370: And what was the shortening of your fundamentals?](#q-370)
371. [Question 371: If you want to become a software engineer, or a senior software engineer, or a staff engineer, then what ar...](#q-371)
372. [Question 372: What is Flippcard, and how does it work?](#q-372)
373. [Question 373: Companies are expecting everything from a candidate in this competitive era make sure your are right... — H...](#q-373)
374. [Question 374: There is a top-fint company in India If you want a job in it, it is a round of interviews The first round i...](#q-374)
375. [Question 375: Then walking into Monday stand up with the same feeling, why I'm not doing it full-time?](#q-375)
376. [Question 376: If you have given the interview of the LLDHLD, then what question have you asked?](#q-376)
377. [Question 377: Bhai East Bandheen & Testing Profiles & Development I have learnt recently Because it was not exactly testi...](#q-377)
378. [Question 378: bhai AI ne puri industry ki halat karab kar diya IT industry puri barbaad ho chukye AI ki vajase iss par ko...](#q-378)
379. [Question 379: This is high level design, this is low level design, what is the difference?](#q-379)
380. [Question 380: Eiffel, if you are using it in your code, it is a very good way to say that you can use it in a very good w...](#q-380)
381. [Question 381: 10 important questions of system design check bio for details — How does it work and what are the key takea...](#q-381)
382. [Question 382: Today we have designed Google Maps in the class of Achildi What is the tailing in it?](#q-382)
383. [Question 383: Why should the application be required?](#q-383)
384. [Question 384: DSA can help you clear the coding round. — Can you design systems that scale?](#q-384)
385. [Question 385: How to decorate anything, how to make an object with the decorator design pattern?](#q-385)
386. [Question 386: STTPS is converted into STTP Your request can be read For this, you should not need 2-3 servers It can also...](#q-386)
387. [Question 387: In Amazon's SG2 round, a question was asked, how will you design Uber?](#q-387)
388. [Question 388: How is the location of the Zomato Riders?](#q-388)
389. [Question 389: Will not fail DSA anymore?](#q-389)
390. [Question 390: And the reason is, why are we reading all these things?](#q-390)
391. [Question 391: Interview in 7 days then do these problems, New batch starting in 2 Days — How does it work and what are th...](#q-391)
392. [Question 392: System Design rounds are nowadays asked to everyone 🚀 new HLD and LLD batches are starting this month join ...](#q-392)
393. [Question 393: What else is going on in the Amazon?](#q-393)
394. [Question 394: Patterns you should know for system design — How to use pop-up?](#q-394)
395. [Question 395: What Are 5 Core LLD Problems Asked in Amazon Interviews Uber Eats, Rate Limiter, Notification, Splitwise, L...](#q-395)
396. [Question 396: The master's leather architecture is very important for the system design I will explain it in a minute Fir...](#q-396)
397. [Question 397: bhai ae kuch kushans ne jo trend kar rai aj kal jaise bhai fit band design kar na notification system... — ...](#q-397)
398. [Question 398: And brother, how did he crack the interviews?](#q-398)
399. [Question 399: What is bhai, and how does it work?](#q-399)
400. [Question 400: How do we make strategies in the resume?](#q-400)

</details>

---

<a id="q-301" name="q-301"></a>
### Question 301: How do multiple servers coordinate without stepping on each other’s work?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1808384546704990/)* · [⬆ Top](#top)

- That’s where Apache ZooKeeper comes in.
- From Leader Election and Configuration Management to Distributed Synchronization, ZooKeeper helps distributed systems stay coordinated and consistent.
- Understand how ZooKeeper works and why technologies like Apache Kafka and Hadoop rely on it.
- A must-know concept for anyone learning System Design, Backend Development, and Distributed Systems.
- Imagine that you are a multinational company's boss and you have created 5 sub-savvy managers in a room together. You have had a very big project and said that it is complete tomorrow. But it is a twist.
- They called all the managers' phones and called them to keep a complete silence in the room. Zero communication, no talking, no texting. Now what will happen? Two managers will do the same.
- One second will be overright and the other will be a disaster of the entire project. Exactly where we start, the biggest problem of tech-wide is the distributed system's chaos.
- When all the servers in the cloud are not able to coordinate, then the system can crash. And the entire task is to tame the entire task. Now the task is done by Zooki.
- Zooki is basically a coordinator, a central manager, who works for 3 big companies behind the studies. First of all, the leader election.
- If your main server crashes, then the rest of the servers will start learning that you will become a boss. Zooki has a new leader in selecting the new leader. So that the system can continue the coordination.
- Second is the configuration management. If you don't want to change the setting of 100 servers, then you won't go to the same server manually.
- You will update the configuration of Zooki and the connected servers can discover that change. Third, the most important thing is the traffic control, i.e. distributed synchronization.
- If two machines want to modify the same type of data, then they can be conflicted. Zooki helps in coordination through locks and synchronization through Zooki. And it says that in line, I am one by one.
- The funny thing is that Zooki doesn't store your main application data on Zooki.
- But this is the air traffic controller of those big servers, which will be very difficult to coordinate the system without the traffic and speed. But now, an interesting question. What will happen if Zooki is down?
- Will the traffic and speed be stopped? Or will the entire distributed system run in chaos? And how will the servers coordinate without Zooki? If you want to know this, then comment on Zooki.
- Next part, we will decode that when Zooki is down, then what happens in the back end?

---

<a id="q-302" name="q-302"></a>
### Question 302: How does WhatsApp deliver a single group message to 2,000 members almost instantly?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1688516302990109/)* · [⬆ Top](#top)

- The answer is Fan-Out Write.
- A common mistake in System Design interviews is assuming the server sends messages to every user one by one. That approach doesn’t scale when you have millions of groups.
- In this reel, I explain:
- Why the naive approach fails
- What Fan-Out Write is
- How queues and workers process messages in parallel
- Why WhatsApp-like chat systems use this pattern at scale
- If you’re preparing for System Design interviews, Backend Engineering, or learning Distributed Systems, this is a must-know concept.
- If you want to design a group chat feature on a large scale, then how will you do it? This is the beginning of the real system design. So let's say in a group, there are 2,000 members. One member sent a message.
- How will you reach the rest of the message? First of all, it will be in your mind that it will be simple. As soon as you get the request, the server will take the message and send all the members.
- The problem here is that if you send a message in 5 milliseconds, you will send a message in 2,000 seconds. Now think, what is the solution that is feasible? Because in WhatsApp, millions of groups will be there.
- So in this case, our server will never be able to survive. In order to solve the problem, a pattern used in the distributed system is called fan out.
- The simple meaning of fan out means that a incoming message will be converted to 100 of independent delivery tasks. Now the fan out is in two ways. Fan out, read and write. We will cover the fan out in the coming video.
- Now we understand the fan out right now. Now solve this problem for us to solve the fan out right. So when we will get the fan out right, what will happen? As the user's message will be sent to the server.
- What will you do? You will divide that message into 2,000 tasks. As much as our group members and all the tasks will be pushed into a queue. Now multiple workers will be attached to that queue.
- Worker's work is to read a queue message and process it. Worker will take one message and process it. Similarly worker 2 and so on. Now all these workers are working first.
- This means that all these messages will be processed together. That's why in real-time chat systems, we use the fan out right.
- Because mostly, the expectation of chat applications is that if a user sent a message, the message should be sent to the user instantly. So now you know.

---

<a id="q-303" name="q-303"></a>
### Question 303: Node crash ho jaaye toh distributed system ko kaise pata chalta hai?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1769571154348746/)* · [⬆ Top](#top)

- Gossip Protocol ko samjho with a simple example of 5 nodes.
- The interviewer asked, if there is a node crash in your distributed system, how will the rest of the nodes come to know? And you gave a gossip protocol, so now its working is also necessary to explain.
- Let's start with a story. I know that your distributed system has 5 nodes. Note 1 and Note 5. Every node has its list maintained, in which other nodes have the time record of their latest heartbeat.
- After the heartbeats interval, the heartbeats exchange with each node. The number of nodes is 12 to 11 minutes. Note 1 is checking its list. Note 3, Note 4 and Note 5's heartbeats are 400. Note 2's count is 200.
- Note 2's heartbeats are not updated as expected. Note 1 is suspicious that the number of nodes is increasing. But what if we only consider Note 1 and declare Note 2 dead? Note 1 is a network of nodes.
- Note 1 will check the rest of the nodes. Note 3, Note 4 and Note 5's list are not updated as expected. If the other nodes are observing similar patterns, Note 2's fail is more strong.
- And on the basis of its failure detection, Note 2 can mark the failure. Just like that, nodes share information in the opposite direction. And gradually, failure information spread in the entire cluster. Like a gossip.
- And it is called a gossip protocol. Its most advantage is that there is no dependency on any central monitor. And in large distributed systems, what can be the health monitor of nodes?
- But remember, heartbeats do not mean that nodes are not crash. Network delay is also a reason. So, in practical systems, timeouts and multiple observations are taken on the basis.
- So, next time, interview and ask the distributed system, how will note failures detect? You should come to explain the work of gossip protocol.

---

<a id="q-304" name="q-304"></a>
### Question 304: The first step in any system design interview is understanding the requirements. — Designing YouTube?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1449821423666096/)* · [⬆ Top](#top)

- Designing YouTube? Don’t start with Kafka, Redis, S3 or CDN.
- In Part 1, we break down:
- Users, devices & scale
- Functional requirements
- Reliability, latency & scalability
- Strong vs eventual consistency
- And most importantly — understanding **WHY** each requirement matters.
- Comment **PART 2** if you want us to continue designing YouTube end to end, component by component.

---

<a id="q-305" name="q-305"></a>
### Question 305: System Design Tribune Kaik Bhooti Common Question How would you design an Instagram feed?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2980406685626688/)* · [⬆ Top](#top)

- Designing Instagram Feed at scale is not as simple as it looks. 👀
- The real challenge starts when millions of users are involved.
- And when a user with 100M+ followers posts something... things get interesting. 👀
- What would you do?
- Comment “Part 2” for the solution.
- Most people directly start designing a paya and database But Instagram feed has a real challenge Imagine you open an Instagram Show them latest posts that you follow So what will be the simple approach?
- You will get all the followings of users You will get their latest posts fetched You will merge and make a feed Let's call it Fan Out On Read But Imagine You follow 10-10 years Every time you open a feed, you will have to check the posts Not scalable So instead, we use Fan Out On Write When a user posts create a post Let us publish an event Fan Out workers consume that event and post ID in the pre-computed feed of followers And we can store this feed in the Redis So when you open Instagram Feed already pre-computed So Reads become extremely fast But now there is an interesting problem Imagine Virat Kohli has posted something And their 100 million followers Will we publish that one post in 100 million feeds?
- Obviously not So then how will we solve this problem? Part 2 should be made, comment it Part 2

---

<a id="q-306" name="q-306"></a>
### Question 306: If the communication channel is unreliable, can two generals ever be 100% certain that the other general re...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1642091520594098/)* · [⬆ Top](#top)

**Full Question:** If the communication channel is unreliable, can two generals ever be 100% certain that the other general received the message?

- The Two Generals Problem sounds like a simple story about two generals trying to coordinate an attack... but it exposes one of the most fundamental problems in Distributed Systems.
- No matter how many acknowledgments you send, you can always end up needing one more acknowledgment to confirm the previous one.
- And that’s exactly where the infinite loop begins. 🤯
- A simple story, but a deep lesson about reliable communication, acknowledgments, and distributed systems.
- #DistributedSystems #SystemDesign #TwoGeneralsProblem #OperatingSystems #ComputerScience BackendEngineering SoftwareEngineering TechReels Coding SystemDesignInterview
- Socho is in general, both of them have to attack on a fort, but both of them have attacked, so they will win. If only one general attacks, then he will lose.
- Now the problem is that both of them have to communicate with each other, but their communication channel is not reliable.
- Socho thinks this is an interesting story, but this is actually a very famous operating system and distributed systems interview problem. So this problem is called the two general's problem.
- Now let's see, what is the problem in actually? The two general's are on different hills and they have a valley that is controlling the enemy.
- Generally, a general b-quake message is sent through the message that they attack at 9 a.m. tomorrow morning. But generally, how will one know whether this message is reached or not?
- Because the message can be captured in between. So generally, when this message is received, then a acknowledgement is sent that I have received a message, I will attack at 9 a.m.
- You all know that b-quake message has been received, but generally, how will b-quake know that its acknowledgement is not reached till 8 a.m.
- So generally, another message is sent that I have received your acknowledgement. Then generally, b-quake and then generally start here in the infinite loop of acknowledgments.
- Each message should be confirmed for one more message, and if you have any information space, if communication is not reliable, then both the two general's can never be 100% sure that they are committed to the same decision.
- And this twist is not the perfect solution of this problem. So, how do we handle this problem in real system? TCP, retries, timeout, acknowledgments and residences are impossible problems. How do we do this?
- How does the practical system be reliable? 100% certainty is possible now. Its multiple approaches. If you want part 2, then comment part 2 and we will cover these approaches in detail.

---

<a id="q-307" name="q-307"></a>
### Question 307: How does YouTube show timeline previews almost instantly?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1133086222521223/)* · [⬆ Top](#top)

- The trick isn’t processing the video on every hover.
- It’s pre-generated frames + CDN + caching + sprite sheets 🚀
- A simple system design concept that looks easy... until you’re asked to design it in an interview.
- What system design concept should I explain next?
- Do you know Youtube Timeline per this preview is so fast that it shows how fast it is. Means, move on to the timeline of the video. And almost instantly, the time time of that exact time comes.
- But imagine, give an interview, design Youtube timeline preview system. Can you actually design it? Watch the video till the end. First of all, think of a simple approach. Move on to the time time.
- From the video, the frame of that time time is extracted. The user has shown it. Sound is simple. But this approach is terrible. Because, when you move the mouse, you can even generate hundreds of events.
- And if you want to process the video on every moment, then the system's CPU and network will explode. So, what is the actual trick? Don't generate the frame on the run time.
- In the time of the video upload, we can generate the frame periodically. For example, every 5 seconds, 10 seconds, 15 seconds. And store the frames on the CDM. Now, let's hover on the user timeline.
- Suppose, the video is 10 minutes. The timeline is 1000 pixels. And the cursor is 400 pixels. So, we will get a simple calculation from time to time. 400x1000 x 600 is equals to 240 seconds.
- Now, we know that we should preview around 240 seconds. And if the interval of preview is 5 seconds, then 240x5 is equals to thumbnail number 48. That's it. Now, the server does not need to process the video.
- Just fetch the thumbnail. But there is also a problem here. The mouse is continuously moving. Every moment, the network request is absolutely not. That's why, we will debounce the mouse event and cache the thumbnail.
- And another interesting optimization is the sprite sheets. Instead of thousands of individual images, we can pack multiple preview frames in a single large image. Then, the manifest will tell us the frame of 240 seconds.
- This is the XY position of the sprite. So, download a sprite. And show the front-end save required portion. This result, no video processing on every hover.
- Minimal network request, fast CDM delivery, and instant looking preview. If you want to understand such practical systems and concepts in a simple way, tell us in the comment section below the next video. And follow.

---

<a id="q-308" name="q-308"></a>
### Question 308: What can entry-level software engineers do to stay irreplaceable in the age of AI?

> *Source: [Latentism](https://www.facebook.com/reel/2384353175698252/)* · [⬆ Top](#top)

- Here's what entry level job seekers can do to become hard to replace in the age of AI: 💡
- AI can write code, resumes, and emails. It can't build trust, show ownership, or prove real skill. So focus on this:
- Build real projects, not just certificates: Ship something people can open, use, and test
- Learn the fundamentals: Data structures, databases, networking, and system design never go out of date
- Use AI as a tool, but understand every line: If you can't explain it in an interview, don't submit it
- Pick one domain and go deeper: Payments, healthcare, logistics, or e-commerce. Domain knowledge makes you stand out
- Show your work in public: Post what you build and learn on GitHub, LinkedIn, or Instagram
- Learn to debug and review: Finding why something broke is a skill AI still can't own
- Communicate clearly: Explaining your thinking and trade-offs gets you hired
- That's the difference:
- Anyone can generate code with AI.
- Not everyone can explain it, fix it, and take responsibility for it.
- Be that person.
- #AI #FreshersJobs #EntryLevel #CareerGrowth #SoftwareEngineering Developers JobSearch EngineerBeatsAI
- The easiest people to fire are the people you haven't hired yet, which again is why you see the hiring of recent college graduates.
- Look, Dario Amade, the CEO of Anthropic, laid it out very clearly, and he's been doing so repeatedly, saying, we're going to automate away up to 50% of entry-level white-collar jobs in the next several years, and I believe him.

---

<a id="q-309" name="q-309"></a>
### Question 309: This AI can estimate where a photograph was taken using visual clues from the image alone — How does it wor...

> *Source: [Latentism](https://www.facebook.com/reel/1390479252957280/)* · [⬆ Top](#top)

**Full Question:** This AI can estimate where a photograph was taken using visual clues from the image alone — How does it work and what are the key takeaways?

- It combines computer vision, multimodal AI and geographic data to analyse photographs and find possible location matches.
- Key Features
- ▪️ AI-powered photo geolocation
- ▪️ Estimates where an image was captured
- ▪️ Narrows down possible locations using visual details
- ▪️ Identifies vehicle makes and models
- ▪️ Uses maps and geographic information for comparison
- ▪️ Provides supporting evidence for its estimates
- ▪️ Shows confidence levels and an uncertainty radius
- ▪️ Generates detailed investigation reports
- The technology combines image recognition, OCR, mapping data, web search and AI reasoning to connect visual clues with real-world locations.

---

<a id="q-310" name="q-310"></a>
### Question 310: CPUs are cheaper than GPUs, but GPUs can perform thousands of calculations simultaneously, making them much...

> *Source: [Latentism](https://www.facebook.com/reel/1003332082129017/)* · [⬆ Top](#top)

**Full Question:** CPUs are cheaper than GPUs, but GPUs can perform thousands of calculations simultaneously, making them much better suited for training large AI models. — So why not use CPUs instead?

- Here's why NVIDIA GPUs dominate AI:
- Parallel Processing: GPUs have thousands of smaller cores designed to handle many calculations at once.
- Matrix Multiplication: AI training involves massive mathematical operations that GPUs are optimized to accelerate.
- High-Bandwidth Memory: GPUs move large amounts of data quickly, reducing performance bottlenecks.
- Tensor Cores: NVIDIA GPUs have specialized hardware for accelerating AI computations.
- CUDA Ecosystem: NVIDIA offers software libraries and developer tools that make it easier to build and run AI workloads.
- Because cheaper hardware doesn't always mean cheaper computing. A CPU might take significantly longer to complete the same AI workload, increasing the overall cost.
- And CPUs aren't disappearing. They still handle application logic, data processing, operating systems, and coordinate workloads alongside GPUs.
- The real reason NVIDIA is winning isn't just its hardware. It's the combination of GPUs, CUDA, memory, networking, and software.
- #NVIDIA #GPU #CPU #AI #MachineLearning DeepLearning CUDA AIEngineering TechExplained EngineerBeatsAI

---

<a id="q-311" name="q-311"></a>
### Question 311: How can a brief load-balancer flicker cause a WebSocket thundering-herd outage across 500K clients?

> *Source: [Latentism](https://www.facebook.com/reel/2961407660903806/)* · [⬆ Top](#top)

- A system has 500,000 clients connected through WebSockets.
- Then the edge load balancer briefly restarts or loses connectivity.
- Existing WebSocket connections drop
- All 500,000 clients try to reconnect
- They reconnect at almost the same time
- Every reconnect hits the authentication servers
- Auth servers suddenly face a massive traffic spike
- They become overloaded
- More requests fail → more retries → even more traffic
- This is called the Thundering Herd problem.
- The network issue wasn't necessarily the biggest problem.
- The real problem was that every client reacted to the failure at the same time.
- How do you prevent it ?
- → Exponential backoff
- → Randomized retry/jitter
- → Connection rate limiting
- → Load shedding
- → Capacity planning
- → Graceful reconnection strategies
- In distributed systems, how your system fails can matter just as much as how it works.
- #SystemDesign #DistributedSystems #WebSockets #BackendEngineering #SoftwareEngineering Scalability Microservices DevOps CloudComputing AIEngineering EngineerBeatsAI

---

<a id="q-312" name="q-312"></a>
### Question 312: What step-by-step framework should you follow in any System Design interview?

> *Source: [Latentism](https://www.facebook.com/reel/29261818596758821/)* · [⬆ Top](#top)

- Requirements → Scale → APIs → Database → Architecture → Bottlenecks → Scaling → Failure Handling → Trade-offs
- System Design Roadmap 👇
- Fundamentals • Client-Server architecture • HTTP/HTTPS • REST APIs • DNS • Latency vs throughput • Horizontal vs vertical scaling
- Databases • SQL vs NoSQL • Indexing • Transactions & ACID • Replication • Partitioning & Sharding • Database scaling
- Caching • Redis • Cache-aside • TTL • Eviction policies • Cache invalidation • Distributed caching
- Load Balancing • Load balancers • Reverse proxies • API Gateway • Service discovery • Auto-scaling
- Messaging • Kafka • SQS/RabbitMQ • Producers & consumers • Partitions • Ordering • Retries & DLQ • Idempotency
- Distributed Systems • CAP theorem • Consistency • Eventual consistency • Distributed locks • Replication • Fault tolerance • Saga pattern
- Microservices • Service boundaries • REST vs gRPC • Database per service • Circuit breakers • Rate limiting • Event-driven architecture
- Reliability • Logging • Metrics • Distributed tracing • Timeouts • Retries • Disaster recovery • RPO & RTO
- Practice These Systems • URL Shortener • Rate Limiter • WhatsApp • Instagram • YouTube • Uber • Payment System • Notification System
- Don’t memorize diagrams.
- Understand why each component exists, where the bottlenecks are, how the system scales, and what happens when things fail.
- #SystemDesign #SystemDesignInterview #SoftwareEngineering #CodingInterview #BackendDevelopment DistributedSystems Microservices Java SpringBoot TechCareers EngineerBeatsAI

---

<a id="q-313" name="q-313"></a>
### Question 313: Black Friday sale time when Amazon has a classic 10X, then how does it handle it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1759091778514489/)* · [⬆ Top](#top)

- How Amazon handles Black Friday sale traffic
- Amazon Black Friday traffic, Black Friday system design, system design explained, backend engineering, auto-scaling, load balancing, predictive scaling, traffic spike, peak traffic, server capacity, distributed systems
- And it has a small 3-scaling lessons that the engineer should know. First of all, Amazon has to increase its server. Let's say, before sale, it started running on 100 server.
- Then, it started running on 1000 server, so that the incoming traffic should crash from its website.
- After that, Amazon has to scale its load balancers, so that the incoming traffic should be down from the load balancers, and the load balancers should also target their traffic.
- And the third and most important thing is predicting. Amazon has first estimate that on Black Friday, people will be on their website.
- So, Amazon has to scale its server as much as possible, so that Black Friday will not crash from all the smooths, and they will not be on their website. And that's how Amazon handles Black Friday sale.
- And if you like the video, hit that follow button. Thank you.

---

<a id="q-314" name="q-314"></a>
### Question 314: How Instagram handles millions of likes in few seconds explained?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1811261617667126/)* · [⬆ Top](#top)

- Instagram system design, Virat Kohli, distributed systems, message queue, batch writing, caching, eventual consistency, database optimization, backend engineering, system design interview, scalable architecture, database bottleneck, software engineering, high-level design, Redis cache, Kafka, distributed counters, backend development, database scaling, coding interview
- If you upload something on your Instagram, then there are lots of likes in the mintos. And if you write this likes directly on the database, then there will be a whole Instagram down in the mintos.
- So, there are 3 things to use for this. The first message is that even if the event is coming, you can send a message to it. So that the event will become a daily process. Second is batch writing.
- Now, don't write directly on the db. Set a counter. And when a counter becomes 1,000, then write directly on the database, which will save your rights.
- But there is no such thing, because people will have to see how much likes they have on that post. So, this is what you use as a caching. Now, whatever is counter, it is directly updated on the caching.
- And like a counter directly, we will show it to caching. But now, it has an interesting twist. It can happen that you can see some more like a counter and some more.
- And after some time, we will see all the same like a counter. This is called eventual consistency. And on this Instagram, you can find the likes handle in some mintos.

---

<a id="q-315" name="q-315"></a>
### Question 315: Imagine Karwa's 90th November 2023 India or Australia's final match or bookmash opay bus 1 seat available 2...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4810178142643314/)* · [⬆ Top](#top)

**Full Question:** Imagine Karwa's 90th November 2023 India or Australia's final match or bookmash opay bus 1 seat available 2 more me same time bookmark click on it so what will happen now?

- How Book my show handles race condition
- BookMyShow system design, double booking, race condition, Redis lock, SET NX EX, distributed locking, seat reservation, ticket booking system, atomic operations, lock expiry, TTL, database unique constraint, concurrency control, payment reconciliation, late payment, booking consistency, backend engineering, system design interview, distributed systems
- So our request will go on a different server and both the servers will check the seat available so what will both get the seat?
- No, this is our race condition and its solution is ready we will lock the seat on the ready using set an x and dx command an x means usually the seat will be locked but it will not be locked and if you will lock the seat then a single user will lock the seat and the x means that after a second C lock automatically it will expire if the payment is successful then the seat will be available but if the payment is successful then booking will be confirmed that the seat will be locked and the database will be updated so if your payment is successful then your lock will expire so in this case you will not be ticklish because the lock will not be valid and your payment will be refunded and if you want to know more about the seat then follow

---

<a id="q-316" name="q-316"></a>
### Question 316: AMIS, ANGOO, GAL, MIKRO, SOFT, ASAPI, TEC, COMPANY, ZACHKAL, LAKIA, SYSTEM, DESIGN, INTRIO, COSTAN, PUSHRIN...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/985866253812056/)* · [⬆ Top](#top)

**Full Question:** AMIS, ANGOO, GAL, MIKRO, SOFT, ASAPI, TEC, COMPANY, ZACHKAL, LAKIA, SYSTEM, DESIGN, INTRIO, COSTAN, PUSHRING, WICH ISTRO, DESIGN, NYOTU And, if you ask me, then I want to answer like this First of all, I want to clarify the requirement of how many users will be able to focus on a single functionality Then, if your interviewer says that you have a single user And, you have to focus on a single functionality, then you will be able to solve like this Now, imagine that you have to upload 2GB files of your client So, back in, first of all, you will be able to make a couple of sessions And, you will be able to give a pre-signed URL of the object store So that, a client directly uses a stream to upload his files But, imagine that your 90% file will be uploaded And, your internet disconnects So, what will you do?

- Here’s how we’d design YouTube’s video upload system to handle millions of users.
- system design, design youtube, youtube system design, video upload architecture, multipart upload, presigned url, amazon s3, object storage, distributed systems, backend engineering, system design interview, sde2 interview
- For this, we will use multi-part upload Which will break the video in the chat And, which will remain in your remaining chat Which will disconnect the internet Which will not be uploaded And, that will be the same upload Now, your upload will be complete What will you do?
- Now, from this video, the event will be taken And, after which, the background work will be converted into a different resolution This will be called a transcoding And, you will be able to scale the users' storage and workers independently But, what will happen if your worker's processing crashes So, we will solve this in the next video So, follow this

---

<a id="q-317" name="q-317"></a>
### Question 317: Sure, but how many users do we have?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1448242863880823/)* · [⬆ Top](#top)

- Designing highly scalable Prasad distribution system
- system design, system design interview, prasad distribution system, Navratri, backend engineering, distributed systems, capacity planning, concurrency, multithreading, thread pool, shared task queue, load balancing, idempotency, atomic redemption, QR tokens, rate limiting, backpressure, partitioning
- Mr. Chaman designed a highly scalable pressure distribution system for this Naurar. assume there are two like users and you have 10-hour short distributed pressure and each user takes approximately 5 minutes to.
- Okay, let's assume that people are rating in parallel, just like multi-threading in the distributed system. There are multiple tasks can execute parallelly without them waiting for each other.
- That's nice, but how many controls do we need? Okay, let's assume that for each user it takes approximately 10 seconds to distribute pressure and each counter can serve up to 3600 users in panels.
- So, we will require approximately 56 counters and for broken, let's keep it up to 17. What if one counter has 500 people waiting and another counter just 10?
- We will use the common two to assign people next to available counter, similar to threatful Agents share tasks. What if someone collects pressure twice? We can have unique QR tokens with atomic rate mention.
- One QR token can be written only once. That's sad I'm hoping so. What if 50,000 people are at some rating? We will use rate limiting and back pressure to admit people in batches.

---

<a id="q-318" name="q-318"></a>
### Question 318: So can you summarize back pressure?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1662876788789047/)* · [⬆ Top](#top)

- What is back pressure explained
- [Kafka, back pressure, coding, system design, scaling, engineering]
- Mr. Chaman, your app is producing 10,000 requests per second, but your consumer, it can consume only 1,000 requests per second. What will happen in this scenario?
- Sir, in this scenario, messages can keep piling up your consumer, lagging on his list, so you can see increases, and eventually, queue can run into resources. So how will you handle this?
- Sir, that's where back pressure and through control comes into the picture. How will back pressure help?
- We can limit the number of messages that comes into the system, we can throttle the producer or we can start processing the messages in batches. What about scaling the consumers?
- We can also add more consumers, but in Kafka, we cannot keep adding consumers for that, because useful parallelism is limited by the number of partitions.
- Don't let the work into the system faster than the system can safely handle the work.

---

<a id="q-319" name="q-319"></a>
### Question 319: Does your frontend need 50 addresses?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1620062489915646/)* · [⬆ Top](#top)

- 50 microservices. Does your frontend need 50 addresses? 👀
- An API Gateway gives your backend one entry point for routing, authentication, rate limiting and more. But what happens when the gateway goes down?
- API gateway, system design, microservices, backend development, request routing, authentication, rate limiting, caching, logging, high availability, scalability, distributed systems, backend architecture, API design, software engineering, system design interview, reverse proxy, load balancing

---

<a id="q-320" name="q-320"></a>
### Question 320: How does Event-Driven Architecture work, and what problems does it solve?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1424964212933801/)* · [⬆ Top](#top)

- Publish an event. Let interested services react.
- Less coupling, easier scaling, but retries, duplicates and ordering get harder.
- event driven architecture, system design, backend engineering, distributed systems, Kafka, RabbitMQ, message queues, microservices, asynchronous communication, software architecture, SDE interview, backend interview, scalability, loose coupling, event producer, event consumer, eventual consistency
- Event ribbon architecture. Let's you place an order. Now, order service needs to call inventory service, payment service, notification service, analytics service, etc.
- This creates a lot of direct dependency, but with event ribbon architecture, order service simply need to publish an event of order created by a rapid and keomore cuff node.
- Now, inventory service can listen to this event and update the stock notification service can listen to this event and send out the confirmation email.
- And order service does not even care who is listening to this event and adding a new consumer, it is super easy, so the services are very loosely coupled, but there's a trade-off.
- Now, you need to handle the retry duplicate transaction, ordering an eventual consistency. So, that's event ribbon architecture, publish the event and let the investor service listen to you.

---

<a id="q-321" name="q-321"></a>
### Question 321: What if a thread crashes while holding a lock?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2165626160716858/)* · [⬆ Top](#top)

- If the lock isn’t released properly, other threads could keep waiting indefinitely.
- The fix: always release locks safely using cleanup logic like finally, and for distributed locks use timeouts/leases so the lock automatically expires if the owner dies.
- A small failure can turn into a big concurrency problem.
- distributed systems, thread lock, concurrency, deadlock, locks, mutex, distributed lock, lock timeout, lock lease, backend engineering, system design interview, software engineering, multithreading, race condition, fault tolerance, Java concurrency, backend development, interview questions

---

<a id="q-322" name="q-322"></a>
### Question 322: What happens when the leader of a distributed system suddenly crashes?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/943779664760932/)* · [⬆ Top](#top)

- The servers don’t wait for a human to fix it.
- They hold an election.
- That’s Leader Election, and it’s a key idea behind algorithms like Raft.
- leader election, raft algorithm, distributed systems, system design, system design interview, backend engineering, software engineering, consensus algorithm, raft consensus, distributed consensus, fault tolerance, server failure, majority voting, backend development, system architecture, leader node, distributed computing, coding interview, scalability, software developer

---

<a id="q-323" name="q-323"></a>
### Question 323: That tiny notification on your phone has a massive distributed system behind it. 📲 — And when things fail?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1397729749197525/)* · [⬆ Top](#top)

- Queue → Workers → Preferences → Push / SMS / Email
- And when things fail? Retry, deduplicate, and eventually DLQ.
- Day 10 of System Design Interview. 🚀
- notification system, system design, notification architecture, message queue, distributed systems, backend engineering, software engineering, FCM, APNs, dead letter queue, DLQ, idempotency, deduplication, push notifications, backend development, system design interview, message queues, notification service

---

<a id="q-324" name="q-324"></a>
### Question 324: How does Google discover billions of webpages?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1404279341614292/)* · [⬆ Top](#top)

- It with a Web Crawler.
- URL Frontier → Crawl → Parse → Extract Links → Deduplicate → Repeat.
- Simple loop. Massive-scale system design.
- Day 9 of covering the System Design Interview book.
- web crawler, system design, URL frontier, crawling, Google crawler, web crawling, bloom filter, deduplication, robots.txt, rate limiting, distributed systems, backend engineering, software engineering, system design interview, crawler architecture, URL deduplication, content parser, backend development

---

<a id="q-325" name="q-325"></a>
### Question 325: How do distributed servers generate unique IDs without a central database?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1571988227746332/)* · [⬆ Top](#top)

- Snowflake ID = Timestamp + Machine ID + Sequence Number.
- Simple idea. Massive scale.
- snowflake id, snowflake id system design, distributed id generation, unique id generation, system design interview, backend engineering, distributed systems, scalable systems, timestamp machine id sequence, 64 bit id, twitter snowflake, backend interview, software engineering, system design concepts, id generator, distributed database, high level design, hld interview

---

<a id="q-326" name="q-326"></a>
### Question 326: Why shouldn't adding a cache server overload your database Consistent Hashing ?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1037317275880860/)* · [⬆ Top](#top)

- But with hash(key) % servers, moving from four to five servers can remap roughly 80% of your keys.
- That’s why distributed systems use consistent hashing.
- consistent hashing, system design, hashing algorithm, distributed systems, cache server, cache miss, database overload, hash ring
- A startup lost millions of dollars because of this hashing issue and surprisingly it happened right after they added one more matching server. So this is day 5 of covering system design interview.
- So this startup routed the keys using the formula key module on number of server. With 4 server it was morello 4 but as soon as they added one more server it became morello 5.
- So 80% of the keys had to be remapped due to which there were lot of cashmys which overloaded the database and eventually their complete application what crash. The solution to this problem is consistent hashing.
- This mapping complete has space into a ring each key maps to the first server from clockwise and whenever you add a new server only the key never into it gets affected and whenever you remove a server only the key surrounding it needs to be mapped to the next server from clockwise.
- Normal hashing remaps almost everything and consistent hashing remaps only the things which are required. And follow by Mantrik also our day 6 of system design interview.

---

<a id="q-327" name="q-327"></a>
### Question 327: How would you design YouTube at scale?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1366367204986865/)* · [⬆ Top](#top)

- “Design YouTube.”
- Your first move shouldn’t be drawing boxes.
- Follow this four-step HLD framework:
- Understand → Propose → Deep-dive → Wrap up
- So this is day 3 of curving system design interview and today let's understand the framework to answer this actually motions. Step 1 is understand and estimate.
- Clarify on the requirement, user, journey, estimated traffic, read and write ratio and the system question. Don't solve for the wrong problem.
- Step 2 is propose high-level design, show the major component in your design and how the data will flow through each of these components. Step 3 is day 5.
- Explore critical section in your project like database, caching, queueing, sharding, replication, etc. And explain why did you make this certain decision. And step 4 is wrap up.
- Discuss bottle lake, failures in areas monitoring plate-offs and future scaling. A strong candidate does not directly jump to a solution, their structure and leads the conversation.

---

<a id="q-328" name="q-328"></a>
### Question 328: 1 billion photos. — How much storage?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1025081690159082/)* · [⬆ Top](#top)

- Approximately 2 petabytes. 🤯
- That’s back-of-the-envelope estimation: assume, round, and estimate the scale.
- system design, back of the envelope estimation, storage estimation, petabyte, billion photos, data storage, capacity estimation, backend engineering, software engineering, system design interview, bit byte KB MB, scalability, interview preparation, tech education, coding interview, computer science, distributed systems, YmantriiTalks

---

<a id="q-329" name="q-329"></a>
### Question 329: What are the foundational steps in a System Design interview Consistent Hashing & Scaling ?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1360620872252744/)* · [⬆ Top](#top)

- system design, application scaling, scalability, backend engineering, vertical scaling, horizontal scaling, load balancer, database replication, caching, message queues, database sharding, distributed systems, SQL vs NoSQL, software architecture, stateless servers, system design interview, backend development, high level design, HLD, engineering interviews
- This is day 1 of covering system design interview and today we are talking about scaling users from 0 to 1 million.
- Whenever you start building an application, you need a single server for both your application and database. And once you are number of users in place, you need to increase the memory and CPU of your server.
- This is called as vertical scaling, but once the threshold of the CPU and memory is reached, you need to add more server, piano and a load balance. This is called as horizontal scaling.
- After this you need to enable replication on your dataless, family handles right and replica handles very well.
- You need to test frequently your data, move the slower jobs to message flow and add logging and monitoring to your application for system reliability.
- So the crux of the lesson starts small, identify the virtual ex and resolve them to scale your application. Follow for day 2 for system design interview lesson.

---

<a id="q-330" name="q-330"></a>
### Question 330: How do you prevent one failing service from taking down your entire application Circuit Breaker ?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4431691593735102/)* · [⬆ Top](#top)

- That is exactly what the Circuit Breaker Pattern prevents.
- Circuit breaker pattern, backend engineering, system design, cascading failure, microservices, distributed systems, payment service
- If you don't know this, then you will find it in your interview. Assume that your application payment service is called. And the payment service is failed. So your request will be a little delayed and failed.
- Now the second request will also be a little delayed and eventually failed. Now the request will be a thousand rupees. If it is all delayed, then your connection will be applied to the threads block.
- Now the payment service will be applied to your application. So we call this a Cascading Failure. So we use this to fix it.
- If a certain number of requests is failed, then the circuit will be rejected directly by the request or it will fall back.
- And there are three states, first is closed state, which means that everything is working properly. Second is open state, which means that the service is down and the request is started to reject.
- And third is half open, which means that some requests are seen that the service is up or not. If it comes up, then it will close its state. If it does not come up, then its state will not be open.
- So the circuit will be a Cascading Failure. And if the video is like that, then follow it.

---

<a id="q-331" name="q-331"></a>
### Question 331: How do you handle a distributed transaction when Payment succeeds but Inventory fails Saga Pattern ?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1072588058431248/)* · [⬆ Top](#top)

- With separate databases, one rollback cannot undo everything.
- Saga Pattern handles this using compensating actions like refunding the payment and cancelling the order.
- Saga Pattern, distributed transactions, microservices, compensating transactions, choreography, orchestration, system design, backend engineering
- If you don't know, you don't have a back end. You can assume that there is an order place in Amazon. Now your order is created, you are a presser detector. But the inventory service says, oh no, I don't have this.
- In this case, you don't have a simple road back. Because it is a distributed system. And the direct service has its own DB. Like the order service has its own DB, the payment service has its own DB.
- So, you also use the Saga pattern. Saga pattern is basically a budget transaction. It gives you a small transaction. Now, you have to step on your own. And let's say that some steps fail.
- So, the Saga pattern is a step-by-step compensating action done. So that you have a role back. So, in this case, if your inventory is failed, then the payment service will refund you.
- The order service will cancel your order. So, basically, in distributed systems, where you have to plan a recovery after failure, then the Saga pattern will be used again.

---

<a id="q-332" name="q-332"></a>
### Question 332: That is not always a bug. Sometimes it is eventual consistency doing its job. — Payment done but order pend...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/994444773482760/)* · [⬆ Top](#top)

**Full Question:** That is not always a bug. Sometimes it is eventual consistency doing its job. — Payment done but order pending?

- eventual consistency, payment system, order pending, backend engineering, distributed systems, system design, payment processing, microservices, async events, message queue, software engineering, backend interview, database consistency, tech explained, coding interview, scalable systems, engineering concepts, app architecture

---

<a id="q-333" name="q-333"></a>
### Question 333: How does Twitter generate billions of unique tweet IDs without collisions?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1569244088171739/)* · [⬆ Top](#top)

- How does Twitter generate billions of unique tweet IDs without collisions? The answer is one of the smartest algorithms in distributed systems: Snowflake ID.
- Snowflake ID, Twitter Snowflake, distributed systems, system design, backend engineering, software engineering, unique ID generation, Twitter architecture, scalable systems, machine ID, timestamp, sequence number, database design, coding interview, SDE interview, backend developer, tech explained, computer science, distributed computing, Ms Chimni

---

<a id="q-334" name="q-334"></a>
### Question 334: Chaman can explain what is Gossip protocol?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2520182645101407/)* · [⬆ Top](#top)

- What is Gossip Protocol? Explained
- [gossip protocol, distributed systems, system design, cassandra, kafka, scalability, fault tolerance, backend engineering, microservices, cloud computing, software engineering, service discovery, system design interview]
- So Mr. Senna, imagine you are at a party and you tell a piece of information to a friend. Then that friend tells information to three other people and eventually the information is spread across party.
- That's exactly how Gossip protocol works in the distributed system. Instead of centers, I've got broadcasting all the information across nodes. Each node picks random neighbors and broadcast information along them.
- And this enables pass the information further. Mr. Chaman can explain when to use it. Sir Gossip protocol is used to spread information like any node failure, new node joining or any configuration update.
- It takes log and rounds for everyone to get that information. Where is it used and what are the advantages and disadvantages? Sir Gossip protocol is used in Apache, Cassandra, Redis, Cluster etc.
- And the biggest advantage is that there is no single point of failure. Even if any node crashes in between, the information is still appropriate. And the trade-off is that it is eventual consistent.
- Some nodes might learn information a little later.

---

<a id="q-335" name="q-335"></a>
### Question 335: Chamanif Solek let him get dropped on youtube and Netflix, how do the handle scaling?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1568090784922727/)* · [⬆ Top](#top)

- Millions of people can hit play at 7 PM and Netflix still keeps streaming smoothly.
- The secret is not just adding more servers.
- Platforms prepare for traffic spikes before they happen, cache content closer to users around the world, adjust video quality based on network conditions, and prioritize playback when systems are under pressure.
- That is how modern streaming platforms handle internet-scale traffic.
- [netflix system design, youtube architecture, video streaming, cdn explained, adaptive bitrate streaming, autoscaling, predictive scaling, load shedding, streaming architecture, distributed systems, backend engineering, cloud computing, aws autoscaling, scalability, traffic surge, system design interview, software engineering, edge caching, netflix engineering, youtube engineering]
- So sir, multiple things happen in parallel. First is the pre-skill, they know the launch time, so hours before they spin up extra servers on AWS or GCP using the auto-skilling groups.
- Second is CDN, instead of request directly going to server, the content is cash at CDN level. So the request is served through the nearest geographical location of CDN server.
- Third is adaptive bitrate streaming, if the network gets super-digested, the resolution on the user device is automatically dropped. The user still keeps watching but loses some pixel.
- And fourth is load-sharing, if things get really bad features like recommendation, commenting, etc. so that your streaming is still alive.

---

<a id="q-336" name="q-336"></a>
### Question 336: What actually happens to your bean between new and ready?

> *Source: [Amigoscode](https://www.facebook.com/reel/2022834948361013/)* · [⬆ Top](#top)

- Most developers know Spring creates their objects. Far fewer know the stages in between.
- A Spring bean is not just constructed. It is instantiated, wired, post processed, and initialized before it is ever handed to you.
- Here is the mental model you should have
- Component scan finds the classes that should become beans
- Spring instantiates the bean, usually through its constructor
- Dependencies are injected to populate its fields
- Aware callbacks and BeanPostProcessors run before initialization
- Init logic runs through afterPropertiesSet or an init method
- The bean is now ready, and on shutdown its destroy logic runs
- The mistake developers make is doing real work in the constructor
- They touch injected dependencies before injection has happened
- They put startup logic in the constructor instead of an init callback
- They never learn why a proxy or a value was null too early
- Senior engineers respect the phases
- They keep constructors cheap and free of dependency use
- They put startup work in an init callback where dependencies exist
- They know a BeanPostProcessor is where the framework wraps their bean in a proxy
- The container is not magic. It is a defined lifecycle, and knowing the order tells you exactly when your code can safely run.
- If an injected dependency was null in your constructor today, would you know which phase had not run yet
- A spring bean is not just constructed, it is grown through phases. The container scans and instantiates it. Injects its dependencies, runs post-processors, then fires your init callback. Only then is it ready for you.
- Keep Constructors cheap and let each phase do its job.

---

<a id="q-337" name="q-337"></a>
### Question 337: Your traffic doubles overnight and one server quietly falls over while everyone watches the dashboard turn ...

> *Source: [Amigoscode](https://www.facebook.com/reel/4337162873204760/)* · [⬆ Top](#top)

**Full Question:** Your traffic doubles overnight and one server quietly falls over while everyone watches the dashboard turn red — How does it work and what are the key takeaways?

- The instinct is to buy a bigger machine
- That buys you a week, then the same wall arrives taller
- A load balancer is not a bigger server. It is one front door that stands in front of many servers and decides where each request goes
- Once you see it that way, scaling stops being a panic and becomes a setting
- Here is the mental model you should have
- Every request hits the load balancer first, never a server directly
- The balancer spreads requests across a pool of identical servers
- Round robin, least connections, and IP hash decide who gets the next request
- Health checks ping each server on a fixed interval
- A server that fails its check is pulled from the pool automatically
- Live traffic reroutes to the healthy servers with no human in the loop
- Adding capacity is adding a server to the pool, not rewriting the app
- L4 balances on connections, L7 balances on the actual HTTP request
- The mistake juniors make is treating the load balancer as plumbing they configure once and forget
- They copy an upstream block
- They point it at two servers
- They never test what happens when one of those servers dies at 3 AM
- Senior engineers design for the failure first
- They ask how fast a dead server is detected
- They ask where sticky sessions break when a node drops
- They ask whether a health check tests the database or just the port
- They treat the balancer as the part of the system that has to stay calm when everything else is on fire
- One door in front. Many servers behind. That is the whole idea
- If one server in your pool died right now, how long before your balancer noticed and stopped sending it traffic
- Traffic spikes and every request slams one server. Its load bar maxes out, it stalls, and users start getting dropped. The fix is simple. Put one machine in front of your servers. That machine is the load balancer.
- Every request now hits the balancer first. It becomes the single front door for all of your incoming traffic. Then it spreads the load across many servers.
- Round Robin sends request one here, two there, three onward, then loops back around. Here is the real payoff. The balancer pings each server with health checks.
- When one goes dark, it rerouts that traffic to the healthy ones instantly. In practice, you pick an algorithm. Round Robin, least connections, or IP hash. In NGINX, you just list your servers in an upstream block.
- You will see it everywhere. Layer 4 versus Layer 7, sticky sessions, health intervals, and scaling out. One door, many servers.

---

<a id="q-338" name="q-338"></a>
### Question 338: Why Does 0.1 + 0.2 Fail Equality == in IEEE 754 Floating-Point Arithmetic?

> *Source: [Amigoscode](https://www.facebook.com/reel/1946723116234479/)* · [⬆ Top](#top)

- Floating point arithmetic is not exact. 0.1 + 0.2 = 0.30000000000000004 in IEEE 754. Never compare doubles with ==. Use Math.abs(a - b) epsilon or BigDecimal for precise calculations.
- Financial applications should ALWAYS use BigDecimal.

---

<a id="q-339" name="q-339"></a>
### Question 339: What Are the Top 12 System Design Building Blocks?

> *Source: [Amigoscode](https://www.facebook.com/reel/807969568066508/)* · [⬆ Top](#top)

- 1. Distributed Messaging Queues: Facilitates communication between different system parts by providing a reliable message broker.
- 2. DNS (Domain Name System): Translates human-readable domain names into IP addresses for proper routing of traffic.
- 3. Load Balancer: Distributes incoming network traffic across multiple servers to prevent overload and ensure efficiency.
- 4. Distributed Caching: Stores frequently accessed data in memory to reduce database load and speed up response times.
- 5. Database: Stores and manages data; includes relational databases and document databases.
- 6. Distributed Task Scheduler: Manages the execution of tasks across multiple servers for efficiency and reliability.
- 7. Observability: Measures system performance and health through monitoring, logging, and tracing.
- 8. Unstructured Data Storage: Handles large amounts of unstructured data like multimedia files and documents.
- 9. Scaling Services: Ensures application can handle increased load by dynamically adding resources.
- 10. Publish-Subscribe Model (Pub-Sub): Allows asynchronous communication between services with decoupled messaging.
- 11. Unique ID Generator: Provides unique identifiers to maintain data integrity and consistency in distributed systems.
- 12. Rate-Limiting: Controls the rate of client requests to a server to prevent overload and ensure fair usage.

---

<a id="q-340" name="q-340"></a>
### Question 340: 10 WEEK INDAR LLD & HLD can master AI System Design I launched a weekday batch in which you can study... — ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/41283695634562589/)* · [⬆ Top](#top)

**Full Question:** 10 WEEK INDAR LLD & HLD can master AI System Design I launched a weekday batch in which you can study... — How does it work and what are the key takeaways?

- 10 WEEK INDAR LLD & HLD can master AI System Design I launched a weekday batch in which you can study within your weekday LLD & HLD has launched a weekday batch in which you can join limited steels and in this we will study all the details of LLD and all the design patterns and questions In HLD we will have all the concepts and questions with the fundamentals so after this course we will have all the details of LLD & HLD and you will be able to interact with all the company Check all the details, all the details will be in the link in the description comment on the LLD & HLD You will get all the details in the D.M.
- You can also check the links in the bio

---

<a id="q-341" name="q-341"></a>
### Question 341: Outlook outage explained — So, what did Microsoft do?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1812402329881018/)* · [⬆ Top](#top)

- Last Thursday, Outlook went down for almost 24 hours. It wasn't a hacker or a cyber attack. It was a network upgrade.
- Let me explain what actually broke because this is a system design lesson you'll get asked about in interviews.
- On November 12, more than 130,000 people in the US alone reported that Outlook, Teams and Microsoft 365 weren't working. Emails didn't load and meetings didn't connect and it wasn't fixed for nearly a full day.
- Microsoft said the problem started with an issue during an earlier network capacity upgrade. In other words, they were adding capacity and that change caused the outage. Here's the interesting part.
- On the affected servers, the process that sets up secure connections got overwhelmed. Every time you open Outlook, your device first does a secure handshake with the server before any email moves.
- That handshake costs real CPU. When too many of them pile up at once, the server stops accepting new requests. Now think about what millions of clients do when a connection fails. They retry again and again.
- So, a server that's already struggling gets even more traffic. It's like a traffic jam where every stuck car keeps honking and trying to cut in.
- They moved connection traffic across their wider worldwide infrastructure to spread the load, added more servers and pushed a configuration change to fix how those servers behaved. Service was fully restored by Saturday.
- Here are three takeaways for your next HLD interview. One, a capacity upgrade is a deployment too. Roll it out gradually and keep a plan to roll it back. Two, secure connections aren't free. Plan capacity for handshakes.
- Not just for requests. Three, clients need exponential back off with jitter. Otherwise, your users end up taking down your own servers. Even Microsoft gets this wrong at scale.

---

<a id="q-342" name="q-342"></a>
### Question 342: One crore package is Coinbase company You can get the highest package in India If you join Coinbase What is...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1694210432409127/)* · [⬆ Top](#top)

**Full Question:** One crore package is Coinbase company You can get the highest package in India If you join Coinbase What is the interview process of Coinbase?

- Software Engineer Interview Process
- Recruiter Screening – Resume, experience, and cultural fit.
- Online Assessment (CodeSignal) – Coding problems, algorithms, and problem-solving.
- Technical Screening – Live coding and practical problem-solving.
- Coding Rounds – DSA, clean code, and pair programming.
- System Design Round – HLD, scalability, distributed systems, and reliability.
- Behavioral Round – Ownership, collaboration, and past project experience.
- Important Preparation Topics
- DSA: Arrays, HashMaps, Trees, Graphs.
- LLD: OOP, design patterns, concurrency.
- HLD: Payment systems, distributed transactions, idempotency, caching, Kafka.
- Behavioral: Ownership, execution, communication.
- Difficulty: Generally challenging, with strong emphasis on practical coding and system design for experienced engineers.
- How many rounds are there?
- The total is 6 rounds Basic start, logical reasoning After that progressive coding There are 4 levels 90 minutes round You have to add a feature on every level After that your machine coding is around After that your expertise, knowledge Which is your field technical expertise Its system design is round After that AI is assisted round And then on the side of the last Your behavioural round So how to crack Coinbase company?
- What questions have you asked for in the last 2 months?
- I have made a detailed sheet for that If you have any questions about DAS You will get any questions about behavioural And you will get this interview experience Comment it in your DM Follow it If you want to help you in the system design I can help you in the machine coding round Check the link in the bio

---

<a id="q-343" name="q-343"></a>
### Question 343: Fundamentals questions to crack any system design round — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1132782995911835/)* · [⬆ Top](#top)

- tung kisi bhi company s system design round crack krpauge agar tungare basic swar fundamental questions clear hai ye kuch bhaara questions hai bhai jasai youtube ke andar tung padhoge video upload flow streaming flow hwatsap uber in ke andar tko kya kya topics hai tung tungko master kar ne nesai uber ke andar geo indexing matching search pricing kya hta hai google map thangar tiling kya hta hai geo search kya se karm kar tha hai routing kya hta hai notification ke andar asing grown as processing kasi karoge rate limiter key value distributed cash search auto complete payment system skender idem potency or saga kya kya se use ota hai distributed task to doler priority curie tries delayed job kya se use ota hai leaderboard kya andar Redis kya se use ota maal karta shwattid set ka logging ke hinder kya se haap log agariation karta to click agariation karta to bhai ye sari cisa me cover karta na bhai live echeldi ko hinder kya andar jasai bhai amazon zasi company logon crack krk hai 85 alpya tka package lagaha je logon kya saat to bhai 10 aktubhara se klaas se start one waliya to to seek na jhati o system design bhaot time to try karoge leke nai saval mein aar hai bhai can definitely help you to bhai join krstak te ho mera course comment kado hai echeldi sari detail to mare dm me ajan kya

---

<a id="q-344" name="q-344"></a>
### Question 344: You will never fail LLD round again — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1485329113808364/)* · [⬆ Top](#top)

- If you don't fail in any company's low level design round, if your fundamentals are very strong, you come from a solid principle, you have seen a lot of important design patterns, your concurrency fundamentals are very strong, and from 10 to 15 problems, you have seen a lot of code.
- There will be a company in which the LLD round is, you will not fail, it is my guarantee. I cover all these things in my live LLD co-hut, which will start in 3 days.
- You can join it, and LLD as a hard subject, you can crack easily and easily master it. Comment it, LLD or you can also check details, a free roadmap and course related information will be available in your DM.

---

<a id="q-345" name="q-345"></a>
### Question 345: The SG2 interview has been cracked and asked by brother to design a system What are the topics that are ver...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3769501643223088/)* · [⬆ Top](#top)

**Full Question:** The SG2 interview has been cracked and asked by brother to design a system What are the topics that are very important to you?

- System Design Rounds at amazon, topics which are very important
- First of all, you have to know the gap. Then some technologies for example, Redis, Caffca, asynchronous processing and DB's deep knowledge. You should definitely take it.
- In the HLD, all these topics will be read to you, their list will be found and I cover all the things in my life. All the things are a two Z, eight weeks of life. And brother, you can crack it and interview any company.
- So you are limited seats. If you are thinking of enrolling, then comment on the link in the bio and send it to me in the detailed road. And brother, what are you going to do in the Amazon? My onboarding.

---

<a id="q-346" name="q-346"></a>
### Question 346: What is Rubrik company system design sheet, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2858424614551409/)* · [⬆ Top](#top)

- India ke andar so sabse da pesa dhiti hai Onme se ek company ho diya rubrik Rubrik ke andar kiya llda chaldi round hai Unske compilation sheet me ne bha naiye hai Jiske andar last ke 2-3 month ki andar Jio questions arc hai llda chaldi Aur multi-threading se related Unki detail sheet hai Iska use karke tum bozata chche se prepare krsak te ho Aur asi similar company so bozata package dhiti hai Unko krack karne ka sapna dhe sak te ho prepare krsak te ho Meritaviyat kharab hai Phil bhi mein content bha naraun ki I really want to help you Aap check out krsak te ho saarid detail Comment kar do rubrik detail saarid dhiti hai

---

<a id="q-347" name="q-347"></a>
### Question 347: Only 2 Months left.. crack system design interviews in 2 months comment for details and free resources — Ho...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1648487663691350/)* · [⬆ Top](#top)

**Full Question:** Only 2 Months left.. crack system design interviews in 2 months comment for details and free resources — How does it work and what are the key takeaways?

- In this year, only 2 months are left and 2 months need you to crack any interview of the system design. There are 2 parts of the system design, low-level design and high-level design.
- In low-level design, all these topics have to be read and practiced by some questions. In high-level design, all these topics have to be read and these questions have to be read.
- After this, you have to give 10 to 15 mock interviews. In this video, we have made detailed road map which has free resources along with these road map. And you will get all the resources that you will get free.

---

<a id="q-348" name="q-348"></a>
### Question 348: What is the latest article in the market?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1834248977716257/)* · [⬆ Top](#top)

- Avoid negative people
- Our experience is very negative, because of which our brain gets damaged and we can't focus on studies, we can't focus on learnings. The coffee discussions are also in the office.
- It's the same thing that the AIM and Leof are all over the world. All the things are going to be ruined. I will go there and do the things I will do. You don't have to focus on all these things.
- You have to keep your positive attitude, to keep your positive attitude, to keep your positive attitude. You should have discussed that recently, this reduction has been made on the Razer.
- Their latency has been optimized. What have they done? They should have your curiosity. What is the technology? What is the open source contribution? If your mindset is that type, you don't have to worry about it.
- Because they don't want to do 90% of it. 90% of people should be gossiped about it. They are talking about their time in IT. If you are in IT, you should be curious about it. What new things are going to happen?
- What are the advancements and how the latency is reducing? How the code is written? If the AI is not written, what is written? We were not able to think about it. This is the project approach.
- I hope you have a lot of people who are generally negative about AI. I know that the problem. But the AI is a destruction. You don't have control over it. You have control over your mind.
- How can you keep your mind positive? You can only focus on learning. And 90% of people can come forward. Tell us in the comment how this approach is proactive and positive. Keep on learning.

---

<a id="q-349" name="q-349"></a>
### Question 349: 2 months of hard work is needed for system design follow & comment for details — How does it work and what ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2552989348518352/)* · [⬆ Top](#top)

**Full Question:** 2 months of hard work is needed for system design follow & comment for details — How does it work and what are the key takeaways?

- LLD + HLD + AI System Design Live Weekend Cohorts — Enrolments Open
- Master System Design with a structured 10-week live program built for SDE-1, SDE-2 and Senior Engineer interviews.
- 100% Live Weekend Classes
- OOP, SOLID & Design Patterns
- Concurrency & Multithreading
- Redis, Kafka, Elasticsearch, Caching & Sharding
- Load Balancing, Replication & Consistent Hashing
- 19+ HLD Case Studies
- 22 LLD Interview Problems
- Live Coding + Hands-on Design Exercises
- Interview-focused Problem Solving
- 🤖 AI System Design
- ChatGPT-style Systems
- RAG & Document Q&A
- Vector Search, Embeddings & Reranking
- AI Agents & Tool Execution
- LLM Gateway & Model Routing
- Streaming & AI Scalability
- Reliability, Evaluation & Cost Optimization
- 🎯 Mock Interviews + Personalized Feedback
- 🎯 1:1 Guidance & Doubt Support
- 🎯 Lifetime Recording Access
- 🎯 Private Sys Titans Community
- HLD Weekend 2.0 — 24th October
- LLD Weekend 5.0 — 31st October
- ⚡ Limited Seats — Filling Fast
- Enrol Now: livecohortbypradeep.com
- Only for two months there is a system design to crack any interview. There are two parts of the system design. Low level design and high level design.
- In the low level design, you have to read these books, all these design patterns and questions. Now you will be able to become a master of low level design. After that, the high level design.
- There are some concepts to read. They are simple concepts. After that, all these questions. And these are all edge cases. Edge cases are very important for fundamental deep dives.
- I have made the system design in a free road. And make free resources. Comment the system design. All your details will be in your DM. Follow, like and save this video.

---

<a id="q-350" name="q-350"></a>
### Question 350: 4 months of salary in Amazon SG-2 If you want to become an SG-2 — How does it work and what are the key tak...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3178231539041774/)* · [⬆ Top](#top)

**Full Question:** 4 months of salary in Amazon SG-2 If you want to become an SG-2 — How does it work and what are the key takeaways?

- 4 months of salary in Amazon SG-2 If you want to become an SG-2, you have to go on a senior profile So don't skip this video I'll give you a really good information To become an SG-2, you have to go on a senior profile The most important round is low-level design round To master low-level design round You have to learn this kind of syllabus First of all, you have to learn OOPs concept Fist solid principle, Fid design patterns You have to learn some design patterns After that, you have to do questions This is the minimum of 10 questions you have to do I have studied a lot of people Already a lot of people have studied around In Amazon, SG-2, you have to go on a senior profile You have to go on a senior profile of 85 L.P.
- You have to go on a senior profile If you want to learn LLD, you have to go on a senior profile You can check out the details in bio And comment on the system design You will get a free roadmap in your D.M You can follow it You can read the LLD You can follow it in your cohort Like this video

---

<a id="q-351" name="q-351"></a>
### Question 351: So we designed, we implemented the notification status in them and notification channel, right?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1136877328779377/)* · [⬆ Top](#top)

- requirements, then non-sensual requirement. Okay? There's a poor entity notification. You will have template and notifications render and all these things. Then we defined this main class notification system.
- Here we are adding notification ID, user ID, channel, and this status subject and message. And here we have decided that one, the constructor, which will show me full, show me full. Okay. Okay. Great. Nice.
- Templates also have taken great, man. Not a different center, that is. So asynchronous. So asynchronous. Those things, I think we have not. So that is the only missing part, okay? It's a really good design.
- Just add the asynchronous executor, okay?

---

<a id="q-352" name="q-352"></a>
### Question 352: RazorPay Hiring Process 🎉 — What's your payment discussion?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1133977239101913/)* · [⬆ Top](#top)

- By Razer, the top Fintank company in India, if you want a job within that, it's a round of interviews. The first round is the LLD's machine coding round. It runs for 2 hours from 90 minutes.
- You'll see a problem in this list. You'll see a problem in this list. It requires non-functional design. It needs solid principles. It needs design patterns. It needs to demonstrate everything.
- Today's handling is very important. It has high level design round. It runs for 75-75 minutes. You'll get a problem in this same fundamentals. You'll need to analyze and handle it. You'll need to go deep-tips.
- The important thing is that you'll analyze the trends. How to design a distributed cache. How to make a job scheduler. How to make a Google Docs. How to make a payment system. The third round is the LLD HLD mix round.
- The senior who will be here will ask you the mix question of LLD HLD. You'll be able to create a lot of technical equipment. You'll be able to create a lot of technical equipment. The last round is the hiring manager.
- You'll be able to discuss feedback. You'll be able to create technical questions about the work you've done in previous years. Your expectation and the behavioural questions are discussed.
- The last but not least, your HR round. What do you want? What do you want? You'll get all the answers. Comment on this. You'll get a lot of questions related to the LLD HLD in your road.
- You'll be able to prepare the questions related to the round.

---

<a id="q-353" name="q-353"></a>
### Question 353: I am looking at the clouds behind me — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1443676077712240/)* · [⬆ Top](#top)

- So clouds are the most important integral part of any HRD or system design route. If you have any problem with cloud infrastructure and HRD system design, then you have a problem with cracker. So follow my friend.

---

<a id="q-354" name="q-354"></a>
### Question 354: What is Trending system design questions, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1615533456733685/)* · [⬆ Top](#top)

- In the last 2-3 months, the new system design questions are made by the Pandora questions.
- What are the questions in which company are they mentioned and if you are preparing for the design rounds then this question will start.
- The new type of questions are made by the Pandora questions and if you are preparing for the design rounds then this question is made by the Pandora questions and if you are preparing for the design rounds then this question will start.

---

<a id="q-355" name="q-355"></a>
### Question 355: What is Crack Nvidia master these questions, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1476555604317750/)* · [⬆ Top](#top)

- Design a thread-safe LRU cache.
- Design a hashmap without STL.
- Design a bounded blocking queue.
- Design a thread pool.
- Design a priority-based task scheduler.
- Design a memory allocator supporting malloc and free.
- Design a memory pool for fixed-size objects.
- Design a reader–writer lock.
- Design a concurrent circular buffer.
- Design an asynchronous logging library.
- Design a timer service for millions of scheduled tasks.
- Design a connection pool.
- Design a rate limiter supporting multiple policies.
- Design a file download manager.
- Design an internal metrics collection system.
- Design a distributed job scheduler.
- Design a distributed key-value store.
- Design a distributed cache.
- Design a distributed message queue.
- Design a large-file transfer service.
- Design a GPU resource scheduler for multiple tenants.
- Design a model inference-serving platform.
- Design a dynamic batching scheduler for inference requests.
- Design a model loading and eviction service across GPUs.
- Design checkpoint and recovery for distributed training.
- bhaiya ghar thung ko Nvidia krack krnna hai to normal system design pdne se naay ho gha Nvidia ka boh zata focus hrata hai Kon currency per aur partitioning per boh zata hai OAS related fundamental concepts per ja se hun ke famous questions me se hai bhaiya tharad pool design krnna file download manager design krnna internal matrix collection design krnna distributed cache design krnna aur bounded buffer design krnna producer consumer read write log Kon currency ba boh zata focus hrata hai ye kuch bhii s questions hai jo bhaiya tumun agar padle hai to Nvidia ja se sari kumpri tum krack krn boh zata boh zata pdne se naay ho gha hun ke questions to bhaiya komment kar do Nvidia ka kuch bhii komment kar do to mare dmme list ajai ki follow jarur krnna aur list me ne banar ki se ke solutions bhii mere pas hai komment kar do sari detail to mare dmme ajain ki

---

<a id="q-356" name="q-356"></a>
### Question 356: Open challenge to follow this calender and get referrals after 8 weeks — How does it work and what are the ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1489363799730553/)* · [⬆ Top](#top)

**Full Question:** Open challenge to follow this calender and get referrals after 8 weeks — How does it work and what are the key takeaways?

- LLD + HLD + AI System Design Live Weekend Cohorts — Enrolments Open
- Master System Design with a structured 10-week live program built for SDE-1, SDE-2 and Senior Engineer interviews.
- 100% Live Weekend Classes
- OOP, SOLID & Design Patterns
- Concurrency & Multithreading
- Redis, Kafka, Elasticsearch, Caching & Sharding
- Load Balancing, Replication & Consistent Hashing
- 19+ HLD Case Studies
- 22 LLD Interview Problems
- Live Coding + Hands-on Design Exercises
- Interview-focused Problem Solving
- 🤖 AI System Design
- ChatGPT-style Systems
- RAG & Document Q&A
- Vector Search, Embeddings & Reranking
- AI Agents & Tool Execution
- LLM Gateway & Model Routing
- Streaming & AI Scalability
- Reliability, Evaluation & Cost Optimization
- 🎯 Mock Interviews + Personalized Feedback
- 🎯 1:1 Guidance & Doubt Support
- 🎯 Lifetime Recording Access
- 🎯 Private Sys Titans Community
- HLD Weekend 2.0 — 24th October
- LLD Weekend 5.0 — 31st October
- ⚡ Limited Seats — Filling Fast
- Enrol Now: livecohortbypradeep.com
- open challenge, if you want to switch to this road, follow 2 months in which you have to optimize all the week in LLD how to optimize the resume, how to optimize the link, how to take referrals i have mentioned all the details in this road and if you don't want to switch to this road, then you can't do anything because the same question is asking the company this road map is going to print out and you can follow the week by week 2 months and every week i send an update that our road map progress is going on and if you have followed 2 months, i will give you the referral of top companies so to download this and to give a link to this, comment on the road map all the details will be in the DM, follow and like the video, save it so that the video will open

---

<a id="q-357" name="q-357"></a>
### Question 357: tum kisi bhi company ka system design round crack kar pawge agar tamaare basic swar fundamental questions.....

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1091330853730280/)* · [⬆ Top](#top)

**Full Question:** tum kisi bhi company ka system design round crack kar pawge agar tamaare basic swar fundamental questions... — How does it work and what are the key takeaways?

- tum kisi bhi company ka system design round crack kar pawge agar tamaare basic swar fundamental questions clear hai ye kuch bhaara question sain bhai kisi youtube ke andar tum padoge video upload flow streaming flow what sap uber in ke andar kya kya ka topics hai tum kum master kar ne kisi uber ke andar geo indexing matching search pricing kya ho tain kya ho tain kya ho tain geo search kasi kaam kar tain routing kya ho tain notification ke andar async grownus processing kasi ka rugu rate limiter key value distributed cash search auto complete payment system is kender idem potenti or saga kya kya kya kya kya kya kya kya use u to distributed task to doler priority Q retries delayed job kya kya kya kya kya use u to lead reward kender Redis kya kya kya kya s is tamal karta shottad set ka login ke inar kya kya kya log agariation karta ho klik agariation karta ho to bhai ye sari chisam ka kata ho pe kya liye hai cheldi ko hud ke inar kya jissi hai bhai amazon zasi company logon it crack kar kiyayi hai 85 lp taka package lagaha jyodge sath tu bhai 10 Aktubhara se klaas se start one waliyat, tu sikna chaathe o system design, bhaot time ja try karru lekin nai saval mein maar hai tu bhai can definitely help you tu bhai join krstak te ho mera course, comment kar do hai, chaili saari detail, tu mare dm mein ajan ge

---

<a id="q-358" name="q-358"></a>
### Question 358: What is Learn practical system design, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1145565074672488/)* · [⬆ Top](#top)

- LLD + HLD + AI System Design Live Weekend Cohorts — Enrolments Open
- Master System Design with a structured 10-week live program built for SDE-1, SDE-2 and Senior Engineer interviews.
- 100% Live Weekend Classes
- OOP, SOLID & Design Patterns
- Concurrency & Multithreading
- Redis, Kafka, Elasticsearch, Caching & Sharding
- Load Balancing, Replication & Consistent Hashing
- 19+ HLD Case Studies
- 22 LLD Interview Problems
- Live Coding + Hands-on Design Exercises
- Interview-focused Problem Solving
- 🤖 AI System Design
- ChatGPT-style Systems
- RAG & Document Q&A
- Vector Search, Embeddings & Reranking
- AI Agents & Tool Execution
- LLM Gateway & Model Routing
- Streaming & AI Scalability
- Reliability, Evaluation & Cost Optimization
- 🎯 Mock Interviews + Personalized Feedback
- 🎯 1:1 Guidance & Doubt Support
- 🎯 Lifetime Recording Access
- 🎯 Private Sys Titans Community
- HLD Weekend 2.0 — 24th October
- LLD Weekend 5.0 — 31st October
- ⚡ Limited Seats — Filling Fast
- Enrol Now: livecohortbypradeep.com
- In the system design, if you practice hands-on exercises, you will be able to understand better. As you can do the implementation of the Redis, which can run all the commands in the Redis.
- You can see the implementation of the calf, how the calf can be a consumer partitioning, how the consumer is balancing, how all the things are managed.
- You can see the size of the elastic search, how the elastic search handles the fuzzy search. You can exercise the db-sharding, which you will be able to understand about db-sharding.
- You are distributing the load on three postgres equal instance. I do all the practical exercises in my life. You can join my course with practical approach. There are a lot of limited seats in it.
- The weekend batch has been launched, so you can master the system design in your free time. All the details are available in the bio and the system design will be available in your Dm.

---

<a id="q-359" name="q-359"></a>
### Question 359: Brother recently cracked the SD-2 interview and asked brother what was the reason for that?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/991456783238537/)* · [⬆ Top](#top)

- Amazon SDE-2 Interview Process 👇
- Online Assessment — DSA + Work Style
- DSA Round — Problem Solving + Leadership Principles
- LLD Round — OOP, SOLID, Design Patterns
- HLD Round — Scalable System Design
- Bar Raiser / Hiring Manager — Technical + Deep LP Questions
- Leadership Principles are asked in almost every round.
- Brother, there are 4 rounds in the Amazon. In this, there is a DS-HLD LED. And once again there is a technical behavioural question. So brother, whatever questions you have asked brother and brother will also agree.
- All these sheets have come from the LLD-HLD. All the questions that I had told in my life, your question is repeating from this sheet. If you want the link of the sheet should be in the DM. Then comment on the Amazon.
- I will send the sheet and use it. You can interact with any company's entire round. Next, brother. About 100%.

---

<a id="q-360" name="q-360"></a>
### Question 360: Why you want to use a change rate capture?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2396066401205395/)* · [⬆ Top](#top)

- The experience of 5 years and you are only grinding D.S. So you are doing something wrong in your preparation. Look, 5 years experience has a lot of expectations. D.S. L.L.D. HL.D. Behavioural round A.I.
- Assisted coding round. This is the expectation of 5 years experience. From the expectation of L.L.D. You have to solve the solid principle of Concurrency Fundamentals and you have to solve the question of L.L.D. HL.D.
- can be a depth understanding. This is not what you will use. You should understand why you want to use it. Why you want to reduce it? What is D.B. What resources to use? When you have to scale it?
- All the depth understanding will be expected. So brother, if you are struggling in L.L.D. and HL.D. So my 10-week program is in which I am designing the system. L.L.D. and HL.D. with A.I. assisted coding round.
- You can join my cohort. There are already a few people joining. After course, you will not struggle in the system. This is my guarantee. So brother, let's do more questions in this. Let's do more interviews.

---

<a id="q-361" name="q-361"></a>
### Question 361: You are watching the video on YouTube and your internet is fluctuating So you will notice that the quality ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1625138169072717/)* · [⬆ Top](#top)

**Full Question:** You are watching the video on YouTube and your internet is fluctuating So you will notice that the quality of the quality is degraded But your video continuously keeps running I have said that the quality changes from high quality to low quality You will notice the same thing in the same match There is no pixel, there is no pixel, there is no blur Then it will be clear, then it will be blurry This is what we call adaptive bitrate streaming So how is adaptive bitrate streaming?

- First of all, when you upload a video on YouTube There are different chunks of it You convert every chunk into different format We call this process transcoding You convert it into a different quality And save it on database Transcoding means converting a video and audio File from one encoding format Quality into multiple other formats Why do we do it?
- Because in India, you speed up different networks You are traveling in the train, your speed is changing But you don't have to stop the video You uploaded the video Transcoding, after transcoding, different conversions And you stored every chunk on your cloud Now there is a manifest file generated That manifest file, HLS and Dash Use protocols to generate it This is your YouTube player This is continuously analysed, what is your speed?
- If your speed is fast Then the fast chunks will be downloaded from the CDN If your speed is slow Then the slow chunks will be downloaded from the internet If you have different quality chunks Your player is downloading it He knows what his speed is He downloaded it on high speed If your speed is drop Then he will download the 480 chunk And he will play The player will play this chunk Then he will play it in low quality Then he will play it in low quality Like speed is good, then he will improve So let us say that we are adaptive bit rate streaming So brother, in such an interesting video I cover you in co-hurt You can join live LLD and HDD co-hurt This is going to start from the next week Live classes, assignments, notes, recordings Your community batch So you can join me Follow me and like this video Save this video And if you want such interesting videos Follow me

---

<a id="q-362" name="q-362"></a>
### Question 362: YouTube or Netflix can never buffer Because, He is a very interesting technology His name is Adaptive & Ret...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1821984782330434/)* · [⬆ Top](#top)

**Full Question:** YouTube or Netflix can never buffer Because, He is a very interesting technology His name is Adaptive & Retreat Streaming You are watching the video on YouTube You are watching the video on YouTube What will be your notice?

- Youtube and netflix rarely do the buffering ✅
- Understand adaptive bitrate streaming
- The quality of this quality is 0 But your video continuously runs I have said that in the network, quality changes from high quality to low quality You will notice the same thing in the same match Which is on the hotstar Some big sulks, some big sulks, some big sulks, started to blurry Then there is clear & blurry This is what we call adaptive bitrate streaming So Bhai Adaptive bitrate streaming is what happens First of all, when you upload a video on YouTube Different different chunks are there You convert every chunk into different formats This is what we call transcoding You convert it into a different quality and save it on database Transcoding means converting a video and audio file from one encoding format Quality into multiple other formats Why do we need it?
- Because in India, you have different network speeds You are traveling in the train, your speed is changing But your video shouldn't have stopped When you uploaded the video Transcoding, after transcoding, you convert it into different versions and you stored every chunk on your cloud Now, there is a manifest file generated It is used as a manifest file, HLS and Dash by using protocols This is your YouTube player It continuously analyzes your speed If your speed is fast Then you will download the fast chunks from the CDN If your speed is slow Then you will download the slow chunks from the Internet If you have different quality chunks Your player, when he is downloading it He knows what his speed is He downloaded it on the high speed If your speed is drop Then he will download the 480 chunk The player who is playing this chunk Then he will play it in low quality Then he will play it in low quality Like the speed is good, then he will improve So, we call it adaptive bitrate streaming So brother, in such an interesting video I cover you in the co-hurt You can join live, LLD and HLD co-hurt In the next weeks, these classes will start Live classes, assignments, notes, recordings Your community batch So, you can join me Follow me and like this video Save this video And if you want such interesting videos Then follow me

---

<a id="q-363" name="q-363"></a>
### Question 363: Random but Important questions of system Design — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2008120303232024/)* · [⬆ Top](#top)

- Hai System Design, You can practice this many times Many times you can practice many questions Many random questions can be asked And the last 5 of them is my favorite First of all, first of all, the Distributed Job Shedular Then, the Feature Flag Platform Design Distributed Configuration Service Distributed Web Crawler A.B.
- Testing Platform Banana And then, the Real-Time Leaderboard It is a very important question Then, Distributed Workflow Engine How to make it a service Then, Multi-Tenant Authorization Service Then, Large Scale File Deduplication Workers So, if you want this sheet in DM, then comment on the System Design And practice it properly Then, your Sard, Sattras, Siena, Belak, Package

---

<a id="q-364" name="q-364"></a>
### Question 364: What is Thankyou for this feedback, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2990613707969409/)* · [⬆ Top](#top)

- I attended your calls, your session from US. It's Saturday, Sunday, morning, 6.30. Yes. Actually, made me a coffee at it. Your videos actually helped me. Yeah, I never really learned designing earlier.
- And I wanted to start with LLE, but then I realized I need a journey knowledge first. I thought maybe that's something that I need first, and then I can start coding around it, like taking small problems and solving it.
- That's when I went on Instagram, saying the source on Instagram, and I just tried.
- I thought I'd give it a shot because other than this, your class actually gave me how to approach a problem, which is actually a good thing, and it's also helping my work as well. So that is something that I learned.
- And yeah, I did not really complete your entire video game yesterday, because I have to go back, come again to the point, and I was still having. And the only market that I gave is in one of the classes itself.
- And yeah, I need to interact with other people who are doing the same thing.

---

<a id="q-365" name="q-365"></a>
### Question 365: In two months, you can interact with your system design by following this road In low-level design, you hav...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/981316387611868/)* · [⬆ Top](#top)

**Full Question:** In two months, you can interact with your system design by following this road In low-level design, you have to read all the things Is this a list for them?

- Best roadmap for system Design, crack system design in 8 weeks ✅✅✅✅
- Is there a question for them? Is there a design pattern for them? Is there a high-level design for them? Is there a road for ATV for them? Is there a fundamental concept for all the details? Is there a question for them?
- And how do you give them a mock interview? In all the details, you will get them in this road If you comment on the system design, you will get all the details in your DM

---

<a id="q-366" name="q-366"></a>
### Question 366: Switch Job in 2 months — What is the shortening?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1413563857554688/)* · [⬆ Top](#top)

- LLD + HLD + AI System Design Live Weekend Cohorts — Enrolments Open
- 10 Weeks of Structured System Design Preparation
- 100% Live Weekend Classes
- OOP, SOLID & Design Patterns
- Concurrency & Multithreading
- Redis, Kafka, Elasticsearch, Caching & Sharding
- Load Balancing, Replication & Consistent Hashing
- 19+ HLD Case Studies
- 22 LLD Interview Problems
- Hands-on System Design Exercises
- Live Coding & Interview-Focused Problem Solving
- 🤖 NEW: AI System Design
- Design ChatGPT-style AI Systems
- RAG & Document Q&A Systems
- Vector Search, Embeddings & Reranking
- AI Agents & Tool Execution
- Multi-Model / LLM Gateway Design
- Streaming, Model Routing & AI Scalability
- AI Reliability, Evaluation & Cost Optimization
- 🎯 Mock Interviews + Personalized Feedback
- 🎯 1:1 Guidance & Doubt Support
- 🎯 Lifetime Access to Recordings
- 🎯 Private Sys Titans Community
- 🎯 Designed for SDE-1, SDE-2 & Senior Engineer Interviews
- HLD Weekend 2.0 starts 24th October
- LLD Weekend 5.0 starts 31st October
- ⚡ Limited Seats — Filling Fast
- Enrol Now: livecohortbypradeep.com
- You can only think of a job in 2 months, if you know the system design in this road, then there are two parts in the system design. First, you have to study the high level design and the high level design.
- If you want to know more than 10 to 15 questions, then you can think of a top product based company. You too, WhatsApp, Uber, Google Maps, Rate Limiter, Distributed Cash, Search Auto Company.
- You can ask good and good companies. And what is your fundamentals? How do you do the replication? Indexing, Kafka, SQS, Redis. Then let's come to low level design.
- First of all, you have to study very well in low level design. After that, your design patterns. There are many different patterns, like single turn factory, builder, adapter, decorator, proxy composition.
- All these are asked. Microsoft has a composition design pattern. If you want to make a chat GPT like this model, you can use it there. Decorator design pattern notification system.
- You have to do 10 to 15 questions, parking lot, elevator, trading system, split wise, food delivery. This is a very important question. All the questions in the top companies have been asked.
- So brother, I will read all these things in my live classes. You have already seen that 85 LPs are the main solution to crack people. Amazon cancels did to crack people from their best.
- You can join my live cohort, which is in LLD and Rachildi. I read both my live cohort, 8v8-10v cohort. You can join them. They are very limited seats. Also comment, or check the link in the bio.
- All your details will be in your DM.

---

<a id="q-367" name="q-367"></a>
### Question 367: What is the use of optimistic locking?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1610966653816256/)* · [⬆ Top](#top)

- DB Locking explained
- Optimistic and pessimistic locking is a very famous interview question, I will explain it in a minute. First of all, let's see what is locking. Suppose you have a shared resource, there is a movie ticket.
- Multiple users are trying to book that sheet. So during that time, the race condition should not come. We have to lock it in order to ensure that the data is updated. It is not corrupt.
- Because there are two types of locking. Optimistic and pessimistic. First of all, let's see what is pessimistic locking. Passimistic locking means negative. You agree that locking is very important.
- Whenever I want to update someone, I will first lock this word. Lock means that when I am working on this word, no one else in this world is allowed to do any operation on this particular word.
- Let's talk about pessimistic locking. You acquire lock in advance and you perform your operation. Then you also release lock. Its command is to select star from seats, where seat is goes to 10.
- You want to lock this word. For update, this is a way to show pessimistic locking. Passimistic locking assumes that there must be conflicts. Lock it before update. Other transactions will be waiting.
- When you work on it, other queries will be waiting for this to get freed. Safe under high contention. When you are following a lot of people's resources, during that time, it is important to use pessimistic locking.
- First of all, you will acquire lock. Then you will read the data. You will update it. You will commit it. Then you will release lock. Other transactions will wait here.
- Basically, the use case in the bank is used in ticket booking. High contention in inventory. What was the disadvantage? When you lock here, other transactions will be waiting. Latency improves.
- You maintain version number. For every row. You do not lock that row. You maintain version number. Version number is 5. When you update that row, then you will assume that version number will be 5.
- But if you update this thing for some time, then you will update the version number. And you will know that there is something here. So, when you try to re-try, I will try to fix it.
- Optimistic locking does not acquire lock in advance. They assume that conflicts are there. The world is very good. No lock up front. Read data plus version number. Version number is with you.
- When you update, then you update that version number will match. If conflicts happen, re-try on fail. Okay. If conflict happens, then you will try to re-try. Version number, you read.
- What is the difference between locking? You do not lock very much. You resolve that when there is something conflict. Best for low contention. When many users do not want to read heavy systems.
- First of all, read data and process the version number. When you update, then check that when I read the version number. If yes, then you will try to re-try. It is used to update profile, cut, document metadata.

---

<a id="q-368" name="q-368"></a>
### Question 368: What is Service to Product based company Transition, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3999839710157411/)* · [⬆ Top](#top)

- If you want to go to a product-based company, then you have to follow this method.
- First of all, you have to work on your strengths, your core technology, you can develop Java Spring Boot, back-end engineers, full-stack developers, AI engineers.
- Your core strengths should come to you very well, your project should be very good around you. After that, you can come to your interview skill, which has D.S.A.L.D.HLD and your behavioral rounds.
- D.S.A.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C.C, Then, you have to give more interviews, which gives you confidence. Then, you have to come to the third step in resume and project positioning.
- From this, you have to decide whether your resume will be selected or not. By trust me, I have seen a lot of people who are not selected.
- If you also have a reason for them, that your project is not an important market, then you have to change your projects to a new section. You have to see impact, ownership, scale and results.
- After that, you have to make a strategy, whether you have to apply, which network to reach out, what target you will have, and how much time you have to give.
- That is a very tiring process, but if you are very consistent and dedicated, then you get it easily. Many people apply inconsistently, or do not do such a strategy. That is wrong.
- I can help you to master the system design, which will always be asked in interviews. Most of the people have also cracked 85 LPs, Amazon's HZ2 crack.
- You can study testimonials, I will give you a lot of skills in the design of the system design. From 10 to 10, you will start the class. Join us.
- It is a very less seat, we cover questions, mock interviews, live classes, assignments, notes. By the way, you get a community in which you can get a referral. For joining, comment, or check the links in the bio.
- You will get a detailed resource. Thank you very much.

---

<a id="q-369" name="q-369"></a>
### Question 369: What is the data based partitioning and sharding?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1095677190000001/)* · [⬆ Top](#top)

- The design of the system design is so important that if you read it, your fundamental will be strong, guarantee it.
- First, read about scalability, then about availability, reliability and fault tolerance, consistency, cap theorem. What is the load balancing? What is the cash strategy? What is the cash strategy?
- How is the synchronous processing done? How is it decoupled? What is the multiple services? What is the rate limiting and the back pressure? What is the observability?
- These are all fundamentals that you should come to if you want to give any round of the design. If this fundamental is weak, then you will struggle every place. This is my guarantee.
- After doing this fundamental, you have to solve all these questions. In which, WhatsApp, Uber, Google Maps, notification system, distributed cash, distributed tax scheduler, leaderboard, logging frame.
- You have to question all these questions. I cover all these things in my life, in which you build all the fundamentals in your life class. And, my best students have cracked the interview.
- Amazon, KSG2 and 85 LP packages are also available. You can join your life course, LLD combo bars. We read LLD and HLD live. Everything is limited. Join quickly. Comment. Anything is available.
- I will get all the details in your DM.

---

<a id="q-370" name="q-370"></a>
### Question 370: And what was the shortening of your fundamentals?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1143473098196013/)* · [⬆ Top](#top)

- Just think of it as a job in two months. If you know about system design in this road, there are two parts in system design. From high level design to low level design. You have to study in high level design.
- This is a 15-day question. If you want to come to this 15-day question, think about the top product base. You too, WhatsApp, Uber, Google Maps, Rate Limiter, Distributed Cash, Search Auto Company.
- Asked by good companies. How does it work? Indexing is the case as a reddit. Now let's come to low level design. First of all, you have to study very well in low level design. After that, your design patterns.
- There are many things that are very important. Single-ton Factory, Builder, Adapter, Decorator, Proxy Composition. All are asked. In Microsoft, there is a composition design pattern.
- If you want to make a model like a chat GPT, you have to use it there. Decorator design pattern notification system is used. You have to do 10-15 questions.
- Parking lot, elevator, trading system, split wise, food delivery. This is a very important question. The top companies have asked all the questions. So brother, I will read all these things.
- In the live classes, you have already seen 85 LP crack people, Principal Solution Argit. Amazon KSG2 crack people from their best. You can join my live cohorts which are in LLD and Rachildi. I read both my live cohorts.
- 8V, 8V, 10V, live cohorts. You can join them. They are very limited seats. If you comment very nicely or check the links in the bio, all the details will be in your DM.

---

<a id="q-371" name="q-371"></a>
### Question 371: If you want to become a software engineer, or a senior software engineer, or a staff engineer, then what ar...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1049729468072319/)* · [⬆ Top](#top)

**Full Question:** If you want to become a software engineer, or a senior software engineer, or a staff engineer, then what are the rounds that I will tell you in this video?

- Became a software Engineer at Zomato Zomato is this correct process 😀
- LLD + HLD + AI System Design Live Weekend Cohorts — Enrolments Open
- 10 Weeks of Structured System Design Preparation
- 100% Live Weekend Classes
- OOP, SOLID & Design Patterns
- Concurrency & Multithreading
- Redis, Kafka, Elasticsearch, Caching & Sharding
- Load Balancing, Replication & Consistent Hashing
- 19+ HLD Case Studies
- 22 LLD Interview Problems
- Hands-on System Design Exercises
- Live Coding & Interview-Focused Problem Solving
- 🤖 NEW: AI System Design
- Design ChatGPT-style AI Systems
- RAG & Document Q&A Systems
- Vector Search, Embeddings & Reranking
- AI Agents & Tool Execution
- Multi-Model / LLM Gateway Design
- Streaming, Model Routing & AI Scalability
- AI Reliability, Evaluation & Cost Optimization
- 🎯 Mock Interviews + Personalized Feedback
- 🎯 1:1 Guidance & Doubt Support
- 🎯 Lifetime Access to Recordings
- 🎯 Private Sys Titans Community
- 🎯 Designed for SDE-1, SDE-2 & Senior Engineer Interviews
- HLD Weekend 2.0 starts 10th October
- LLD Weekend 5.0 starts 31st October
- ⚡ Limited Seats — Filling Fast
- Enrol Now: livecohortbypradeep.com
- First of all, there is a round called dsa plus backend fundamental. There is a medium level question in which you can ask about dsa. After that, your backend fundamental is right, it can be called dd fundamental.
- You can talk about the caching strategies. Then there is a round called LLD round, which is also a machine coding round.
- It runs for an up to minute from the start to the end of the round, which can be given a few questions in this list.
- And you will expect it, you will get solid principles, design patterns, extendable code, and a bug free code, which can be used in production.
- Then your HLD round, which runs for a few minutes, can be given a few questions in this list, which you will have to understand, to talk about caching strategies for the caching systems, to talk about caching systems, to talk about caching systems, to talk about caching systems, How you can handle the concurrency, scale, and you can manage a 1.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000, you can manage a 1.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000.000000.000 learn how to manage all your crops in the region.
- Then there will be a hiring manager, whose project is in the same position and insident of the process. And there will be a behavioral question, which will lead to the internal development of the project.
- You will get financial support in the previous projects. Then there will be a resolution, but at least not only your HLD round is a cultured fit round.
- What is the motivation, how much is the notice period, all that is discussed. Comment on Zomato. I will come to your DM in a detailed road. If you want to crack companies like this.
- And I will tell you, I will read the HLD HLD. Check out all the courses in the live classes. All the questions asked by these companies. Let's discuss. Check out the link in the bio for enrollment.

---

<a id="q-372" name="q-372"></a>
### Question 372: What is Flippcard, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3076760006004170/)* · [⬆ Top](#top)

- Flippcard, Matta, Intude, Netflix, Slack In sub-companies in a question Puchaj, His Name & Notification System Thamjataon, This Second, Kandar Hapsa, Baleh, Functional Requirement Ki Bhaat Karnayata, To Notification System Should be able to send messages via email, SMS Support different types of transactional Messages, Promotional Messages, High Priority Low Priority, Hona Chie, Acing Processing Hona Chie, Kueke Dwara, Basic Retry Mechanism, Hona Chie, Track Status, Karnachie Panding, Sand & Fail Bhai Bhaat Karnayataon, Non- Functional Requirement Ki Ki Bhai Skable Hona Chie Handle High Volume, Low Latency Rani Chie Ritra & Mechanism Extensive Hona Chie, Noon Type Channel, Padgarasugt Bhai Bhai Design Co-rentities E-Nam Hona Chie, ChinalType Priority Type Stata Core Classes Notification Notification Worker Thread Notification Service Despatcher Channel Factory Interface Multipul Chaipe Stratory design Better Bhai Bhai Bhai Amazing Overwhelm Corridic Bhai Bhai Bhai Channels, Type, Email, SMS, Push, Priority, High-Low, Type, Transctional, Promotional, Status, Pending, Send Terus ke baad bhai Notification Ki Klaas Bhanali, Uri Ghatra Klaasai Eskender Channels Hai Aapke Paa, Email Hai, SMS Hai, Push Hai Eskender Channels Hai Aapke Konkreet Klaasai Zogai, Factory Bhanani Badegi Channels Ki Bhai A Saari Chhizamai, Detail Mee Padaatham Saam Jhatam, Pani Live Klaas Ke Indra, Jiske Indra, Limited Seeds, Srethi Hai Aap Live Environment Mee, Questions Poo Saak Te Ho, On Demand Aapke Doubt Solk

---

<a id="q-373" name="q-373"></a>
### Question 373: Companies are expecting everything from a candidate in this competitive era make sure your are right... — H...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1733170412154321/)* · [⬆ Top](#top)

**Full Question:** Companies are expecting everything from a candidate in this competitive era make sure your are right... — How does it work and what are the key takeaways?

- Companies are expecting everything from a candidate in this competitive era make sure your are right prepared and your Fundamentals are super Solid.
- I help folks crack System Design Interviews check bio link for details
- AI ki vajashe aur layoffs ki vajashe kompetition bhoz ada bhaar chuka hai aagar aap kisi bhi profile mein interview zethe hai to whaap aa jo expectations hai bhoodha zguna jaadha bhaar chukhi hai aap ko aane chi saare subject LLD, HLD, DIA se behavioural rounds aap ketchani chi AI assisted coding aane chi hai to bhai aap ki bhoz ada help karsaktao aagar aap sotrao in interview zko krak karni ke liye ka bhi bhi product based aasap na nai kaka to mhaapke ios ke help karsaktao i teach in live cohort low level design and high level design aidshe ten week kai fundamental course oth hai jis ke an daram basic se start kare ke advanced level ke questions karte hai pandraase zada questions i malLD ke karte hai pandraase zada question ma itchendi ke karte hai aagar aap kai fundamental bko ngay tu bhai har jaga haa aagar fundamental bhoz ada strong hoomge kui bhi random caution bhoonga na aap uskan sur figure out kare loge ae mhaare students ke testimonial tu pandasaktao Latch & Limited Seeds Soothi.
- Indole & Check & Comment. All the details will be in your DM.

---

<a id="q-374" name="q-374"></a>
### Question 374: There is a top-fint company in India If you want a job in it, it is a round of interviews The first round i...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1400390228926920/)* · [⬆ Top](#top)

**Full Question:** There is a top-fint company in India If you want a job in it, it is a round of interviews The first round is the LLD's machine coding round It runs for 2 hours from 90 minutes You will see a problem in this list It has a non-functional design It has solid principles, design patterns It has to demonstrate all the things Today's handling is very important It has a high-level design round It runs for 75 minutes from 45 to 75 minutes It has the same fundamental problem You have to scale it, analyze it, handle it You have to go in deep types The important thing is that how you analyze the trending topics How to design a distributed cache How to make a job scheduler How to make a Google Docs How to make a payment system The third round is the LLD HLD mix round It will become a senior He will ask you the mix question of the LLD HLD You will create a lot of technical equipment You will create edge cases And deep types The last round is the Hiring Manager round You will discuss your projects You will get feedback You have worked in previous work You can ask technical questions about it Your expectation and behaviour The last but not least your HR round You will get the payment discussion How much do you need?

- Interview process Series video:1 Razorpay
- 🔵 1. Recruiter Screening – Experience, role fit, notice period, compensation.
- 🔵 2. Coding / DSA – Medium-level problem solving and clean coding.
- 🔵 3. LLD Round – OOP, SOLID, design patterns, concurrency; problems like Rate Limiter, Scheduler, Cache.
- 🔵 4. HLD / System Design – Payment Gateway, Notification System, Webhooks, Kafka-based systems; focus on scalability, retries, idempotency and failures.
- 🔵 5. Backend Deep Dive – Java/Go, DB transactions, SQL, Redis, Kafka, microservices, multithreading.
- 🔵 6. Project Deep Dive – Architecture, scale, bottlenecks, production issues and your contribution.
- 🔵 7. Hiring Manager – Ownership, leadership, conflicts, decision-making and behavioral questions.
- You will get all the information Comment on the LLD You will get a detailed roadmap If you have any questions related to this round You will be able to prepare

---

<a id="q-375" name="q-375"></a>
### Question 375: Then walking into Monday stand up with the same feeling, why I'm not doing it full-time?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1368515415362930/)* · [⬆ Top](#top)

- A few months ago, I made one of the biggest decisions of my life.
- I quit my high-paying software engineering job.
- Not because I hated my job.
- Not because things were going badly.
- But because I realised there was something I wanted to build much more deeply — teaching.
- For years, I worked as a software engineer, learned from great teams, built real-world systems, prepared for interviews, switched companies, and experienced the challenges that developers face while growing in their careers.
- Along the way, I started sharing what I was learning.
- One student became ten.
- Ten became hundreds.
- Messages started coming from people who cracked interviews, switched jobs, understood System Design for the first time, or simply became more confident engineers.
- That changed something for me.
- I realised I didn’t just enjoy teaching.
- I genuinely loved it.
- So I decided to take the risk.
- I left the comfort of a stable salary and started building Sys Titans full-time.
- Today, my days are filled with teaching LLD, HLD, System Design, mentoring engineers, creating content, designing better learning experiences, and constantly learning myself.
- There is uncertainty.
- There is pressure.
- There are days when entrepreneurship feels much harder than having a regular job.
- But there is also something incredibly satisfying about waking up every morning and building something you truly believe in.
- My goal is simple:
- Help developers become engineers who can think deeply, design scalable systems, crack better opportunities, and become confident in their craft.
- I don’t know exactly where this journey will take me.
- But quitting my job taught me one thing:
- Sometimes the safest career decision isn’t the one that gives you the highest salary.
- It’s the one that gives you a reason to keep building.
- This is just the beginning.
- I quit my hyping job at top product-based companies to start teaching. It was May 2026, one year at NetApp, good pay, good title, nothing left to prove. And still, every day I feel something is missing in my life.
- I had a really good degree, all-India rank, product-based company experience before that, everything right on paper.
- I can even crack good fan companies, but in 2022, I started with one-on-one teaching and few YouTube videos on the side, just helping people one at a time. And in January 2026, it's still holding down my job.
- I started teaching weekend group cohort in whatever free time I had left. That's when it has stopped feeling like a hobby.
- Massages start pouring in, my student-lending offers at Amazon, Razor Pay, RubeRake, their cracking 85 LPL job, and I was giving those weekends everything I had.
- If I really like this, this was continuously running for three months in my mind. Why not full-time? Why you are not doing it full-time?
- One ordinary Tuesday made a sprint, I stopped writing my status update and asked myself, if I already know where I create the most value.
- After lots of discussion with a family, wife, and few good folks who genuinely care, just saving off the past three years, a growing student base, and one scary conviction that Pradeep don't worry, you will do wonders.
- If not, then anyway you will come back. I quit and went all in, built a live cohort by Pradeep, low-level design and high-level design courses. I helped hundreds of engineers to crack the system design rounds.
- Every day I teach in live classes and seeing those happy faces when teach and explain some concept is the dopamine of the day. It is a calculated risk as come from a middle-class family, we really don't do these things.
- All thanks to my beautiful and supporting life partner to back me and convince that go ahead, we will see what will happen.

---

<a id="q-376" name="q-376"></a>
### Question 376: If you have given the interview of the LLDHLD, then what question have you asked?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1089035593492137/)* · [⬆ Top](#top)

- System Design Question Bank in Comment Section
- comment what questions asked to you in system design with company name
- A very crazy idea has come to me that let us make a repository in this comment section. Write in the comment.
- And this whole comment that will be the chain of the repository, which can be seen by the people who refuse to prepare the question. Many people ask a lot of questions.
- Please write a comment on your questions and like this video. Then save it so that when you are preparing the LLDHLDHLD, then what question should I ask? I can see this comment from the comment section.
- I start my own chains.

---

<a id="q-377" name="q-377"></a>
### Question 377: Bhai East Bandheen & Testing Profiles & Development I have learnt recently Because it was not exactly testi...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1545683797585488/)* · [⬆ Top](#top)

**Full Question:** Bhai East Bandheen & Testing Profiles & Development I have learnt recently Because it was not exactly testing What was the use of our audience?

- Job switched from Testing To Dev
- For DSC I followed the lead code 150, lead code 150 questions That is the most of the questions you get All the patents What are the most of the patents?
- Most of the patents are questions First you get 150 questions Then you can focus on any other You will need some questions What is the system design?
- System design we have a separate list For our resources we have a list We have given the public resources HLD & LLD are both resources Are also listed down For this system design we have made a very sheet Which is more than 40 questions For LLD & HLD And I am also a student in LLD If you are doing an interview It is fear of interviewing you We do live classes 8-9 classes Weekday and weekends You can join How do you feel?
- How do you feel?
- Testing profiles I have made a detailed roadmap If you want a link Then comment

---

<a id="q-378" name="q-378"></a>
### Question 378: bhai AI ne puri industry ki halat karab kar diya IT industry puri barbaad ho chukye AI ki vajase iss par ko...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2039322420116166/)* · [⬆ Top](#top)

**Full Question:** bhai AI ne puri industry ki halat karab kar diya IT industry puri barbaad ho chukye AI ki vajase iss par koi bhaat hi ni garrar hai mhe ska bhaat karna chaatam ki halat kia hai tum search kar ke dhik ho google ke andar leof tum ko hazarau ki matra me leof dhik rai hong ke badi company ska tu pata bhi chal jaa tha hai boh sari choti company soti hai mid size company soti hai Indian IT firm sa jhaapar leof ho tha hai silent leof ho tha hai kisi ko pata ni chal tha hai oki koi badi khabar bhani hi ni pati hai recently merik dos microsoft meha uska leof ho tha hai bhaat atcha kaam kar tha hai best engineer tha uska leof ho tha hai Amazon ke andar bhaar sare leof ho tha merko kye sa pata bhai ma system design prattam lldi hai childi us mein bhai daily merko kuala tha hai kisi ki emi art ki hai kisi ke family expenses ke koi bangler mer hai hai hai drabad mer hai hai situations kaafi zada karab hai tricky hai iss ka solution ka hai kisi koi nahin pata hai kye sa iss solution kye sa nahin kaal sa kita hai tise bhaat kompetitiv ho ne wali hai dhaas jawab hu wonki usepne leene wale hazaa raawing ge vui juayati j hai ka concept hai boss saare log unemployed ho sakti hai situation mein isp reality hai ayak totum dikh luigkbar k i tada Powerful hai Sam Altman aur j-cloud ka jutne bhi founders logam nu ne recently abhi si pe baat kii ki iske li voi kuch bana bhi rhai ki bhai kiasse hain thisko control kar sakti hai ay je tada Powerful ho ar hai So bro hai agar tu mese situation mein ho tu tu dhidim kar sakti ho merko hain baat kar sakti hai But solution is that you have to be very competitive Industry is not the same, the year before, the flourishing industry is growing Multiply switching Recently, a child's placement has been put He was asking me that brother Pradhi has 2 offers Which one should I choose?

- The stability will be more So brother, stability is not the same in this industry Work your money and go to another company The stability is the end of this industry I don't believe in fear I really deliver positive people But reality should come in front of me Ok?
- No one will talk about this You will not be so direct So I hope if you are in this situation If you are scared, then you can talk to me I will try to help you I will try to help you in upscaling also So brother, the thing to understand I will not say this, I will not say this, I will understand everything There is nothing big This is reality in the industry in 2006 And the situation can be worse, who knows What you want to do is If you are feeling in a job Preparation, side-by-side, you can start Don't wait that you will start Basically, you will start at the end This is the solution There is no other solution in this industry Comment and tell your feedback Tell your comments Do you agree with this What is your point of view on AI's bubble or reality?

---

<a id="q-379" name="q-379"></a>
### Question 379: This is high level design, this is low level design, what is the difference?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1422514669970195/)* · [⬆ Top](#top)

- HLD VS LLD what is the difference
- HLD (High-Level Design): Focuses on overall system architecture — services, databases, APIs, caching, load balancing, scalability, availability, messaging, etc.
- Example: Designing the architecture of Uber.
- LLD (Low-Level Design): Focuses on code-level design — classes, objects, interfaces, relationships, SOLID principles, design patterns, and concurrency.
- Example: Designing the classes for a Parking Lot system.
- High level design, the focus area is architecture, scale, reliability, consistency, availability.
- The building blocks are services, database, cache and queues, like messenger queues, we have, Kafka, you have, those are the focus areas.
- The key decisions which you need to make is where data lives, how the services which communicate, how will you scale the system, those are the decisions you need to make, how will you keep the system consistent, how will you keep the system available, the common topics are load balancing, sharding, replication, consistency, availability, consistent hashing, all those are common topics.
- Interview output has to be an architecture diagram, API gateways, data flows and everything, you need to discuss a lot of trade-offs.
- Now comes to the low level design, the focus area is classes, responsibilities, how will you divide things into modules, the key decisions which you need to make, who owns the behavior, what is the algorithm you are going to use, how will you make this system extendable, testable and maintainable.
- The common topics which you need to study is, oh, solid principle design patterns and the basic common concurrency controls.
- The interview output is a class diagram or a working code or a pseudo code which is clearly representing your classes, interfaces and the responsibilities.
- If you want to learn both high level design and low level design, I have a weekend live cohort running, starting on 10th October, I will be teaching everything from basics till the advanced level so that we can crack top product based companies.
- Check out all the details in the bio, follow and like this video.

---

<a id="q-380" name="q-380"></a>
### Question 380: Eiffel, if you are using it in your code, it is a very good way to say that you can use it in a very good w...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2234749207381240/)* · [⬆ Top](#top)

**Full Question:** Eiffel, if you are using it in your code, it is a very good way to say that you can use it in a very good way I am talking about the strategy design pattern First of all, let us understand the problem Suppose you have a payment system in which you have to support different types of payment Credit card, UPI, Paypal So what you will write in your code, you will write a simple class in which you will make a method in which you will have a payment type And if you are using Eiffel's letter, if you are using credit card, then you can use it in your code UPI, Paypal, Paypal, Paypal, Paypal So this is the problem Because if you want to add something tomorrow, you have to add a payment on your phone So this problem will be that you have to change the code So this is a violation If you want to add something, remove something Then open close principle will be violated That you will get a very big problem If you change your existing code, then you will get a client problem This problem solves the strategy design pattern So you will make an interface of payment strategy Which will be the method of payment And all the available methods will implement it So you will make this type of structure It will be an interface And the different types of strategies will be here Your UPI credit card, Paypal You can also add multiple tomorrow So we have written the code here The interface After that you have implemented your credit card You have implemented the UPI Now it is independent You are not dependent on one or the other So your service will not be decoupled with anyone You don't know what is the Paypal You don't know what is the UPI You don't know what is the credit card You only know that the payment strategy is the interface of the name Which you can set in the run time You can pass the strategy through dependency injection And when you will call the payment method, then the payment strategy will be removed If the payment strategy is in the Paypal, then this will be the first call If the UPI is in it, then the VUP will be the first call So brother, I read all these interesting things I have already joined a lot of people in my life You can join them Weekend, Live, HLD, LLD, Cohort Which are more than 15 questions in which All design patterns are written on the code So that the reasoning is understood Brother, we are reading this design pattern So what is the reason?

- Design Pattern Series
- 1. Strategy Design Pattern
- Are you trying to solve the fundamental problem? Comment, LLD will be in your DM in a detailed road

---

<a id="q-381" name="q-381"></a>
### Question 381: 10 important questions of system design check bio for details — How does it work and what are the key takea...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/4401576460080764/)* · [⬆ Top](#top)

**Full Question:** 10 important questions of system design check bio for details — How does it work and what are the key takeaways?

- Believe me, these are 10 very, very important questions of system design you should master before a next interview. Wait till the end, I'll give you a free roadmap to practice all these questions.
- First question, URL shortener, then practice rate limiter, then practice notification system, payment system, WhatsApp design, Google map, Uber design, notification system, payment system, search autocomplete system, design leaderboard, click aggregator systems.
- These are some questions which you should know before going to your next interview of top hyping companies. Without them, if you go, you will definitely fail the system design round. This is a free roadmap for you.
- Just go over this roadmap. You will understand what all the topics you need to master to crack all these questions.
- As you might know, I run a live cohort where I teach all these questions along with a lot of fundamentals in the live cohort.
- If you are struggling with system design, make sure to check out my course link is present in the bio.

---

<a id="q-382" name="q-382"></a>
### Question 382: Today we have designed Google Maps in the class of Achildi What is the tailing in it?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1098326399244616/)* · [⬆ Top](#top)

- Google map design
- Where is the CDN used? What is the use of routing algorithms? We made an LLD and saw that multiple clients How CDN and Tiles are used, Maps are used, Surge are used Which algorithm is used in routing?
- The process of fling is used by the Kafka And by basic idea that how is the routing partitioning?
- We have discussed a lot of other things in the class of 2 hours If you are thinking of a course where all these things are shown For example, Radys, Elastic Surge, Kafka demo And the whole syllabus is covered in which The question is more than 15 Twitter, Uber, WhatsApp, Google notification, e-distributed I cover all these things in my live at Achildi cohort So you can join it The batch is going to start in the limited seats

---

<a id="q-383" name="q-383"></a>
### Question 383: Why should the application be required?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1776849226962349/)* · [⬆ Top](#top)

- You are learning system design the wrong way
- You study the system in a very wrong way. I will explain what is the right way to study the system in a minute. The system design is a very fundamental subject.
- If you are stuck in a random question, then if your fundamentals are weak, if you do not think of the first principle, then you cannot come out of that situation. This is a guarantee.
- To master the system design, you have to strong your fundamental. What is the leader election principle? How do we get a cash strategy? Why is there a strategy? What is the use of the flame?
- What is the meaning of high throughput? Why should the partition be more? Why should there be a scale? Why should there be a consistency? Why should there be availability? What is the partition tolerance?
- When all these fundamentals are strong, from the basic level, then you can think of any random question. I don't need to depend on new technology. You can think directly about the answer.
- What can be the answer in the situation? After studying all these fundamentals, you have to solve 10 to 15 questions using any fundamental. Many people start studying articles. They have a problem there.
- Only when they are studying, they feel that they have come to me. The booking system. But when they come to the actual interview, then everything is blanked here.
- That is why you have to build your own design from the first principle thinking. Think about the time of 45 minutes. Think about the question yourself. What are you thinking at that time? How are you approaching it?
- From the first principle thinking, one by one, build your own design. Over the time, from 10 to 15 questions, you will be able to understand your foundation is very strong. You will be able to approach it very well.
- This is the way it looks in DS. This is the approach in LLD. This is the approach in HLD. So if you want to study in a detailed road for 8 weeks, then comment on the HLD system design. It will come in your D.M.
- My help is that you have to study LLD in LLD. I study in live classes. You can study in a budget in LLD. Let us know in the co-head and comment on the HLD system design.

---

<a id="q-384" name="q-384"></a>
### Question 384: DSA can help you clear the coding round. — Can you design systems that scale?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1068854085896136/)* · [⬆ Top](#top)

- But as you move toward SDE-2, Senior Engineer and higher roles, System Design becomes equally important.
- Companies want to know:
- Can you choose the right database?
- Can you handle millions of users?
- Can you justify your trade-offs?
- Don’t wait for the interview call to start learning HLD & LLD.
- Start building your System Design fundamentals early.

---

<a id="q-385" name="q-385"></a>
### Question 385: How to decorate anything, how to make an object with the decorator design pattern?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/4663536530558682/)* · [⬆ Top](#top)

- In the LLD class, we read about the abstract factory design pattern, the whole code is written on it, how you can get three options.
- Then we saw the composition and the decorator design pattern, like the decorator in the entire SMS notification, how you can make load, balancer, genie, and integration.
- How do we make the composition and file system of the design pattern? The whole code is written on it. So, this is the same live coding.
- In the LLD classes, if you can join the interest shoulders and join the live HLB and LLD cohort, and we will have a class room with us.

---

<a id="q-386" name="q-386"></a>
### Question 386: STTPS is converted into STTP Your request can be read For this, you should not need 2-3 servers It can also...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1595514682111261/)* · [⬆ Top](#top)

**Full Question:** STTPS is converted into STTP Your request can be read For this, you should not need 2-3 servers It can also be done on one server Then load balancer Load balancer is also done on reverse proxy Apart from that, it balances the load By this load balancer, multiple load It is to distribute it evenly So that it doesn't get overvalued If only one server is available, then load balancer is not needed Then let's talk about the API gateway API gateway is a proxy API gateway is a load balancer Apart from that, it has more features What features can you do with authentication?

- Reverse proxy vs load balancer vs api gateway
- Reverse proxy, load balancer or api gate may be a huge difference I will explain in a minute firstly, Reverse proxy Reverse proxy, your servers your backend may harm them It's between client and server forwarding the request on the servers the client never talked to the backend directly directly, but this cannot be done directly Why you cannot talk about privacy issues You can hack their servers you don't want to expose these Reverse proxy, if 1 server is also there, then it is also a Reverse proxy Because it hides your IPs and ports So, TLS termination is also done i.e.
- You can do rate limiting Agregate routing Or your request is read And you can reach the correct microservice So, API gateway is kind of a solution to every problem you have A reverse proxy load balancer with business logic layered on top It knows about your actual API surface Not just your IP Route the path The path that you can route it properly So, multiple microservices Generally, you use the API gateway So, API gateway is the most expensive Then load balancer is a reverse proxy So, I hope you understood in this video Like the video if you liked it

---

<a id="q-387" name="q-387"></a>
### Question 387: In Amazon's SG2 round, a question was asked, how will you design Uber?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/4485525345054633/)* · [⬆ Top](#top)

- Make it a HDD. So let me give you a basic idea. First of all, you are a client, you can be a rider, driver. Both people interact with this system. It is a rider, driver.
- First of all, we will authenticate that we are a valid and identify that yes, we are a valid person, now they can request for a ride. So first of all, you will have two services.
- You will have a rider service, a driver service. Riders service is responsible for all the rides which are rider can request. Drivers will be managing all the drivers. Add, remove, block, whatever they want to do.
- Track, do everything. Then brother, this is a matching service. First of all, let's understand the flow. You have requested, let's say you have a rider who has requested your service.
- So that request will go to your rider service, the rider service will go to the matching service. Matching service will talk about the driver service, how many available drivers are there in this location.
- How do they know? Using location service, location is the work of the service. Tell me, brother, how many drivers are there in your vicinity? How many drivers are there?
- In your vicinity, in your circle, you will come, 5 minutes, 10 minutes, 10 minutes, 10 minutes. So, they have 100 riders available, 100 drivers available for one rider.
- So, they will send all the requests, 5-5 seconds gap, I want to request, request, request, request, whatever driver will accept, you will match it with that person. So, this is the work of the matching service.
- If you request a ride, the service that is running, it is the matching service. They use the location service, definitely. And your data is there. What happens in the data layer? You store the profile of the user.
- You store the trip record. You store the geo-special indexing. You can cache the frequently accessed data, search time, you can navigate it easily.
- Mapping and routing, you can use Google Maps API, you can use it in routing, you can use it in routing, you can use it in fair calculation, you can calculate it from here.
- Real-time data pipeline, you can use it in any data, whatever is the message, whatever is the user activity, you can send it in real-time data pipeline, you can do it in the Kafka.
- From there, your analytics engine, pricing, payment services. You can send a payment gateway here. Payment and billing, dynamic pricing. There are many things that I cover in detail in my course. If you are interested,

---

<a id="q-388" name="q-388"></a>
### Question 388: How is the location of the Zomato Riders?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2266871337491577/)* · [⬆ Top](#top)

- How is the location of Uber driver constantly updated? What is the background behind it? I will explain it in 30 seconds. You have a Zomato Riders location update which is sending you the location of the location.
- With the tracking service. And the location of the tracking service is updated. Send it to the phone and update the location. You know, thousands of riders send the location of the service.
- And brother, this service will not be able to handle it. This service will crash. That's why it is introduced to a concept called buffering. What does buffering mean? That brother, send it directly.
- First, put that thing here. The service will take it on its own pace. So, as soon as you have put your location here. You are now independent. Thousands of thousands of people are putting their things here.
- And the service that they are putting on their pace. And they are processing it with you. And this idea is called event streaming. Multiple events you can stream with you. You can take a lot of people on your pace.
- It is a service technology that enables this thing. A distributed event streaming platform which can handle millions of messages per second. You can store it durably. You can send a message.
- You can consume it with thousands of people. Independent message is your durable. You can consume it with anyone. Read only. Okay, store them. You can replay it. You can decable it. This service is independent now.
- Brother, you have to wait for it. Tracking service. He is accepting his pace on his pace. Multiple services can communicate in the app. How can you do it?
- As soon as the audit log needs some data, he will take it from here. He is directly pricing data. He will not cut the shopping cart. It is a component of a lot of components.
- Broker, Topic, Partition, Offset, Segment, Replicator, Leader. In such detail, I will explain to you in the future. In the course of my course, follow and comment. In the detailed road, you will come to me.
- I will master the system design. In the next video, we will cover the topic and how to use it in the top and partition. And what is the role of the offset? Let us know in the video in the video.
- Comment on how you like the video.

---

<a id="q-389" name="q-389"></a>
### Question 389: Will not fail DSA anymore?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2899045947095485/)* · [⬆ Top](#top)

- Now you will not fail the interviews, because I have taken a solid resource for you There are 2 months of free resource in this plan Every day you have to read the topics, what resources to use Every resource's YouTube videos will be with you Every topic's free YouTube videos will be with you What role I have to follow, what topics I have to focus more on What questions to solve, what are 70-plus questions, 100-plus questions Different different seed is present on the entire internet I have made a consolidated managed seed You can use the preparation of your DSC If you have followed these 2 months Then all your DSC interviews will be done Follow and comment from the DSC, it will come in your DM

---

<a id="q-390" name="q-390"></a>
### Question 390: And the reason is, why are we reading all these things?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1039765532002349/)* · [⬆ Top](#top)

- If you want to crack an LLD round in any company, then keep this in mind, first of all, you have to study solid principles. Use the fundamental of design patterns, practice them well.
- I understand that there are no design patterns, how can we use them and how can we use them. Then, these are the 15 questions that you have to practice.
- And to practice the concurrency control, you have to forget, or reject. It is so important that you can crack an interview round by using it.
- I cover all these things in my life, in my life classes, I read all these things. Basically, we discuss everything, we understand the use of everything. Why are we reading a design pattern?
- If you are interested in learning in detail, then join my life. It is already the end of this month, the final dates are announced. So, we can join them and meet them in life.

---

<a id="q-391" name="q-391"></a>
### Question 391: Interview in 7 days then do these problems, New batch starting in 2 Days — How does it work and what are th...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1371839697877154/)* · [⬆ Top](#top)

**Full Question:** Interview in 7 days then do these problems, New batch starting in 2 Days — How does it work and what are the key takeaways?

- If you have your interviews in 7 days, then these are very very important questions of system design which you need to master.
- The very first question is URL shortener, second question is notification system, third question is booking system, then whatsapp design, then payment system, then google maps and uber design.
- These are very fundamental questions and many many problems are related to these problem.
- When you are mastering these problems, make sure that you go to the deep dives, understand the exact technology which always they are working on.
- If you want a detailed roadmap around system design, then you can comment system design or if you want a live cohort in which all these questions along with 15 other questions covered, then you can join my live cohort which is starting in 2 days.
- In 8 weeks you will be mastering system design and cracking interviews.

---

<a id="q-392" name="q-392"></a>
### Question 392: System Design rounds are nowadays asked to everyone 🚀 new HLD and LLD batches are starting this month join ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1755366248698645/)* · [⬆ Top](#top)

**Full Question:** System Design rounds are nowadays asked to everyone 🚀 new HLD and LLD batches are starting this month join now — How does it work and what are the key takeaways?

- If you are a data scientist, ML engineer, software engineer, ML ops engineer, AI engineer, whatever it is, it doesn't matter. System design rounds are very, very important and very, very useful for you.
- If you are not able to crack those rounds, then it will be very difficult for you to switch your role and file a new job. These are mandatory skills. LLD HLD are very, very important.
- If you want to master these LLD HLD, do these 15 questions of LLD, do these 15 questions of HLD, your fundamentals will be really solid. You should be able to tackle any question in the interview.
- LLD HLD combo is launched. You can master LLD HLD in just 8 weeks. Check out the details for live cohort command system design for a detailed roadmap.

---

<a id="q-393" name="q-393"></a>
### Question 393: What else is going on in the Amazon?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2662815897520988/)* · [⬆ Top](#top)

- System Design Questions asked in amazon sde-2
- We have cracked the SG2 in Amazon's SG2, which is the most important thing to do with the topics.
- First of all, you should know the cap theorem, then some technologies, for example, Redis, Kafka, asynchronous processing, and DB's deep knowledge, you should definitely know it.
- In the HLD, you will get all the topics, you will get the list of them, and you will cover all the things in your life.
- You will get all the things in your life for eight to eight weeks, and you will be able to crack all the things in your life.
- So, you will get limited seats, if you are thinking of doing an enrollment, then comment on the link in the bio and the system, and send it to you in the detailed road map. Nice. Unwording.

---

<a id="q-394" name="q-394"></a>
### Question 394: Patterns you should know for system design — How to use pop-up?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1531835001465548/)* · [⬆ Top](#top)

- This is a 5-6 pattern system design. If you are doing it, then it is very good for your system design. First is the scaling read, second is the scaling writes, third is the async processing. You can use cash strategies.
- 5 is basically your pop-up. How to use pop-up? You can use it there, but pop-up is very useful in general. And there is a lot of content window. How to ensure double booking? How to enforce locking? On D.B.
- level, cash level and multiple levels. I will do a detailed roadmap of your design. You can use any company's roundcrackers.

---

<a id="q-395" name="q-395"></a>
### Question 395: What Are 5 Core LLD Problems Asked in Amazon Interviews Uber Eats, Rate Limiter, Notification, Splitwise, L...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1721664246630892/)* · [⬆ Top](#top)

**Full Question:** What Are 5 Core LLD Problems Asked in Amazon Interviews (Uber Eats, Rate Limiter, Notification, Splitwise, Locker)?

- Amazon LLD rounds 🚀🚀
- You should know the reason Comment on a detailed list of LLD rounds You can practice from here And you can join my live batches And you are preparing for LLD seriously

---

<a id="q-396" name="q-396"></a>
### Question 396: The master's leather architecture is very important for the system design I will explain it in a minute Fir...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/28133896572908262/)* · [⬆ Top](#top)

**Full Question:** The master's leather architecture is very important for the system design I will explain it in a minute First of all, look at a normal server with you and a DB Your DB is handling both the reads and requests Now we want to scale it So what you can do is that the reads are different on the different devs So the ones on the right are master's The ones on the left are replicated or slave's Now we want to scale the reads and writes independently The reads are much more important for the system than the ones on the right So how do you do it?

- master slave architecture
- The master is processing all the writes And you will have a load balancer which will have all your replicas So you will have a read request It will have all your replicas And the replicas are complete copies Exit copies The ones on the right are replicas So what will happen after the replicas?
- The ones that have changed in that particular devs will give you all these synchronously The replicas that you have updated And you will have a master down What will happen in that situation?
- The replicas will be a master again If it's a down Then the replicas will be a master So what are the benefits?
- You can scale the reads, it's a fall tolerant If you have a down, then you can do it Which can be distributed I cover all these things In the HD cohort You can join the live classes It's a weekday batch After the rest of the office Read the system design and crack the interviews If you comment, the system design will come in your DM

---

<a id="q-397" name="q-397"></a>
### Question 397: bhai ae kuch kushans ne jo trend kar rai aj kal jaise bhai fit band design kar na notification system... — ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1079967011259526/)* · [⬆ Top](#top)

**Full Question:** bhai ae kuch kushans ne jo trend kar rai aj kal jaise bhai fit band design kar na notification system... — How does it work and what are the key takeaways?

- bhai ae kuch kushans ne jo trend kar rai aj kal jaise bhai fit band design kar na notification system design kar na aap ko klik aggregator design kar na recent li amazon ne puch hai Robinhood payment gateway Razer pe design kar na aar bhai drop box me shone sko puch hai real-time streaming data pipeline bha na na ae kuch kushans ne jo trend kar na aar bha zada puch hai saa jaa raay ae kushans ki list hai aar e saare kushans maa cover kar na upne live achildi ko hurt maa maa je sko join kar sak te hap start hoonne wala hai aar bhai ye sko shone ki list chaiya to comment kar do ae kchildi maa bheez doonga

---

<a id="q-398" name="q-398"></a>
### Question 398: And brother, how did he crack the interviews?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/927057403088381/)* · [⬆ Top](#top)

- Amazon SDE-2 Complete Interview Experience
- Hello everybody, Welcome to this video. My name is Pradeep Kumar. Today I have a question. Brother recently, he has cracked the S.G.2 round. He used to work in the first urban clap.
- He had been transitioning from there to the Amazon Bangor. How many rounds were used for preparation? You will find out all the details in the video.
- If you are preparing for the Amazon company, then brother, all the information will be found in this interview. We will talk about DSRound, LLD Round, HLD Round. And what are the questions in the behavioural round?
- We will discuss these two things in this video. Let's start this video. So brother, first of all, we will talk about how many rounds were used for the interview. Let me tell you a little bit about it. Yes.
- So, in the Amazon, first of all, there is a wave. After the live end, if you have a short list in your resume, then there is a wave signal. Just two or three B.S.A.s questions. And some behavioural questions. Okay.
- After clearing this, you will get four rounds. First two rounds are eliminated. Okay. First round is from DSRound. Second, LLD. Third is HLD. And fourth is from the RAZRound. From the RAZRound. So, the total is 4 rounds.
- Excluding the RAZRound. So, all these are the RAZRound. Yes, kind of. If you have a short list in the first two rounds, then you will get a clear list. So, you will get a schedule from the first two rounds. Okay.
- If you have selected these two, then you will get two rounds. Which will be eliminated. So, brother, first of all, what was the question in DSRound? And what was the topic of the question?
- I know the question cannot be explained. What was the answer for the topic of the 16th round? Yes. So, it is about 1 hour approximately. In which 15 minutes are for leadership principles.
- So, behavioural questions are asked around it. In 45 minutes, you are expected to solve two questions. In which you can also follow up. Okay.
- So, normally, Amazon's questions are around heaps, Hash maps, Threes, And stacks, queues, in their rounds. And in 45 minutes, there are two questions expected. There are two questions. And the hard questions are asked.
- Medium, I would say medium. The medium question is asked by both the questions. But in case, they ask from the follow-up.
- For example, if there are two parts of the question, then it is very possible to solve the first and second. Okay. The follow-up might be hard. The follow-up is not normal. Okay. The medium is not normal. Okay.
- So, brother, if you want to prepare DSR, then you have to question the medium level. So, brother, I think, brother, you were mentioning the sheet. You were doing a sheet. Yes.
- So, first of all, if you start first time, then you will highly suggest that you do 75 questions. Okay. So that you can understand a basic understanding.
- So, after that, if you have time, then you can do a big sheet for 450 questions. If you have time, then you have 250 questions. Sorry, sheet. Okay.
- So, brother, if you are an experienced person, then you should target 700 questions first. And if you think you can do more questions, then you have 450 sheets. So, you can do that too. Yes. Okay.
- So, brother, this is our DSR part. So, brother, let's talk about LLD round. In which many people fail. 90% people fail in the early round. So, what will you discuss in the LLD round? What will we tell them?
- Listen carefully. So, brother, how do you prepare the LLD round? And what are the questions? The questions cannot be explained again. But, similarly, there is a sheet of questions that you want to recommend.
- Tell me about the LLD round. SD2, L5 level, L4 level. LLD round is very important. Okay. So, first of all, you should have a lot of deep understanding about solid principles. How they apply their use cases.
- After that, it is very important that you have design patterns. From 17 to 20 plus design patterns. 23. But, 8 to 10, design patterns are very famous. Single, 10 decorator and facade, 3 decorator, strategies.
- These are very important. With their implementation, you should know that they have use cases. In every question. After that, 8 to 10 famous questions, they should definitely memorize them. How do you solve them?
- With the design pattern, the implementation. So, there are a lot of famous questions. So, with the split wise elevator. I will mention here. I have made a 15-year-old question list.
- So, from there, you can see, brother's main point is to tell, that by design patterns, you should read the solid principles. And, by implementing. From 10 to 15 or 8 to 10 questions, you should read live code.
- From there, you will understand that, after you will not feel nervous within the led round. So, brother, this is our led round. And, for preparation, this is your basic. Read all these things. Okay.
- So, now, let's talk about the HLD round. The HLD round is a very important round. There are a lot of people in it. Because, brother, in it, your conceptual knowledge is discussed. The trade-offs are discussed.
- How do you scale the system? All the discussions. So, brother has cracked the HLD round. So, brother asks, what is important? What is the topic of the episode? The Amazon is to crack interviews.
- The HLD round is also a round of 1 hour in Amazon. Okay. And, in that respect, you have to solve one question. And, you have to solve a major question. You have to solve the scale too. So, you can step by step.
- First step, you should make a basic bear bones. That you should work with it. With database and servers. Then, you have to solve the scale. How can I incorporate it?
- So, if any problem is given, then functional requirement and non-function requirement. Then, we discuss approximation. Yes.
- So, after the functional non-functional, you have to see how much expected user, daily, active users can be found. So, it is expected that when you want to see it, it is necessary that you can skip it.
- No, you should know that you can come as soon as possible. Normally, you can make it for the highest scale. Very nice. So, after that, you have to figure out the entities and make a minimum viral product. Yes.
- After that, there are discussions. After that, the interviewer asks you that, if you want to write a scale, then what will happen? Here, this bottleneck, how can you figure it out? It is a trade-off discussion.
- Why can't you do this? Yes. So, there is a lot of importance that you have to use technology such as Kafka, Reddish, Oh, brother Rabbit Time queue. How are your DB types? How do you use your DB? How do you use it?
- How do you use it? MySQL And basically, how do you use PostgreSQL? How do you benefit from it? How do you use CDN? All these technologies should have an idea. Okay.
- All these technologies should have an idea of how to work. So, brother, deep dives are very important. Deep dives will come from you and you will ask, if this is a break, then how will you handle it?
- For example, how do you work in the UBER case? What is the exact technology in it? You should know it. You can correct it like this. So, brother, what else do you want to ask? Is there any other question for deep dives?
- No, deep dives have touched all your core concepts. And you don't have the breadth of his knowledge and depth of his knowledge. They have seen it. Your score is decided on its basis.
- Apart from that, in Amazon, there are two questions about leadership principles. What do you ask in leadership principles? For example, Amazon's solar leadership principles one of them is bias for action. Okay.
- So, in your life, in your previous work, in your experience, you have to tell a story. Where you have to demonstrate this particular leadership principle. Understood.
- In your bias for action, you have to demonstrate that you have to tell a story. Star format. Star format is correct today. Okay. So, brother, these three rounds have come from your D.S.A.L.I.
- The last but not least is our bar reserve. Yes. Our own round, Amazon has a highest bond, which is a very successful experience. Yes. And, brother, let me tell you a little bit about it. How did you ask questions?
- Bar reserve is basically your team, your future team, which you are not taking. Okay. It is some very senior person who has taken a lot of interviews. Okay. At Amazon, that bar reserve is an integral.
- It is very heavily focused on leadership principles. In your behavior, they prove a lot. And they ask, why did they do this? Why did they do this? Okay. Apart from that, they will give you 20-25 minutes' time.
- It can be a technical question. It can be LED also. It can be HD also. It can be D.S.A also. Anything can be asked. Bar reserve, you are judging. Overall, you are a good fit. Good fit for team and good fit for Amazon.
- Nice. Nice question. Anything can be asked. So, brother, finally, after giving so many rounds and after a lot of months, brother has cracked the round. And, what is your team's team like?
- And, what is your team's team like? I am a team like that. And, other brother, all the best for your Amazon. And, the journey ahead is also very good. It is going to be good for you.
- Your growth in the growth has a lot of opportunities in the Amazon. It is going to be good for you. So, you can grow. And, brother, the audience is looking at you. They want to tell you that I am providing live classes.
- HLD, LLD, D.S.A. You can join live. Weekdays, weekends. There are things that people of their batches have cracked the Amazon. So, brother, you can go and read testimonials.
- And, if you are looking for live classes or in 8 weeks, I can teach you such skills that I can crack the interviews. So, brother, you can check out my website. You will find out all the details.
- Thank you so much, brother, for joining. And, thank you so much for giving your time. Thank you so much, brother. So, how do you feel about the interview? I am very, very good. I think, I am giving the interview.
- So, brother, I have seen the sheets of the personnel. And, those are very helpful. I mean, if I get the resource first, I think, all my interview questions were the same. I see. So, you will also get the resource free.
- You can check out the website. There are all the resources mentioned. Till then, take care. Bye-bye, everybody. See you.

---

<a id="q-399" name="q-399"></a>
### Question 399: What is bhai, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1343712114413302/)* · [⬆ Top](#top)

- bhai, hekuch qoshtions ne,jo trend kar rhaay ajkal jai sa, bhai fit band design kar na, notification system design kar na aapkuk klik agregator design kar na, recent li amazon ne, pooch ha hai Robinhood, payment gateway, razor pe design kar na aapkha, drop box meeshone, hekuch pooch ha hai real time streaming data pipeline banana hekuch qoshtions ne,jo trend kar na, bhozhatap pooch ha, jaaray in qoshtions ki list hai alli sare koshtions ma cover kar na upne live achildi ko hurt meh, jis ko join kar sakti haap start hne wala hai aur bhai, iis koshtion ki list haiya to comment kar na achildi ma behez doonga

---

<a id="q-400" name="q-400"></a>
### Question 400: How do we make strategies in the resume?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1856910759012404/)* · [⬆ Top](#top)

- How to switch free masterclass today at 5 pm comment and u will receive a whatsapp link
- So how to do this? For that, there is a free master class. Today, 5 o'clock and there are limited seats in it. The system design of the LLLDF is not made in the free. How do we reach recruiters? How can we reach calls?
- We will discuss all the details. There is a free master class in the free master class. Join the group you have joined. The link will be in the description. Comment, all the details will be in your DM.

---

[⬅ Prev: Page 3](01-system-design-distributed-architecture-p3.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 5 ➡](01-system-design-distributed-architecture-p5.md)
