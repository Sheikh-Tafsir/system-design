<a id="top"></a>
# 3. Caching, Redis & High-Performance Storage (Part 2 of 2)

[⬅ Prev: Page 10](03-caching-redis-high-performance-storage-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 12 ➡](04-messaging-kafka-event-driven-systems-p1.md)

- **Page:** 11 of 33 | **Questions:** `Q980–Q1004` (25 Q&As)
- **Topic Parts:** [Part 1 (`Q880–979`)](03-caching-redis-high-performance-storage-p1.md) · **Part 2 (`Q980–1004`)**

<details>
<summary><strong>📑 Questions on This Page (Q980–Q1004)</strong> — click to expand jump links</summary>

980. [Question 980: So how did 200 requests pass in just two seconds?](#q-980)
981. [Question 981: Bloom Filters don’t tell you an item exists. — So, how does it work?](#q-981)
982. [Question 982: But what happens when memory is full?](#q-982)
983. [Question 983: So how does it handle thousands of requests with one thread?](#q-983)
984. [Question 984: How to Optimize API Performance Pagination, Async Logging, Caching, Compression & Connection Pooling ?](#q-984)
985. [Question 985: What is Top Redis Use Cases, and how does it work?](#q-985)
986. [Question 986: Want to know why some apps respond quickly but struggle with a lot of users?](#q-986)
987. [Question 987: How Rust Fixed Discord's Latency Issues?](#q-987)
988. [Question 988: The hard part of caching is not the cache hit — How does it work and what are the key takeaways?](#q-988)
989. [Question 989: How can you set it locally and learn Redis?](#q-989)
990. [Question 990: Thundering Herd Problem occurs when a large number of requests simultaneously try to access the same... — H...](#q-990)
991. [Question 991: 50+ important Kafka and Redis Interview problems 🚀🚀 comment Kafka or anything to get the link in your DM — ...](#q-991)
992. [Question 992: Free masterclass on how to design a movie booking system — How does it work and what are the key takeaways?](#q-992)
993. [Question 993: 5 Patterns in System Design — Patants ayer ax l 23 S ?](#q-993)
994. [Question 994: Who will not leave the preempt between them?](#q-994)
995. [Question 995: How will you scale a system from 0 to 100 million users?](#q-995)
996. [Question 996: Crack System design Interviews follow this 7 week roadmap — How does it work and what are the key takeaways?](#q-996)
997. [Question 997: 50 Lakh, CTC, SD2, India, if you are in product based companies like Amazon, Razer, Flipp, Cardsales, Fours...](#q-997)
998. [Question 998: What is the real use of builder design pattern?](#q-998)
999. [Question 999: So, do we use the redis like the database?](#q-999)
1000. [Question 1000: If you think that Redis used as a cash, and there is no application, then it is wrong — How does it work an...](#q-1000)
1001. [Question 1001: lares not least your hiring manager round which mostly is up decision making round so if you like the... — ...](#q-1001)
1002. [Question 1002: And we will think that no LLD problem will come in the future, then how will we solve it?](#q-1002)
1003. [Question 1003: So, we use the redis like database?](#q-1003)
1004. [Question 1004: Raju, what is the balance between CDN and lot?](#q-1004)

</details>

---

<a id="q-980" name="q-980"></a>
### Question 980: So how did 200 requests pass in just two seconds?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1671928940572268/)* · [⬆ Top](#top)

- Your rate limiter allows only 100 requests per minute.
- The problem is the fixed-window algorithm. Send 100 requests just before the window resets and another 100 immediately after.
- That’s the boundary-burst problem.
- A sliding-window log prevents this by tracking request timestamps in Redis, but it requires more memory.
- [rate limiter, fixed window, sliding window, boundary burst, Redis, Redis sorted set, system design, system design interview, backend engineering, distributed systems, API rate limiting, 429 too many requests, atomic operations]

---

<a id="q-981" name="q-981"></a>
### Question 981: Bloom Filters don’t tell you an item exists. — So, how does it work?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/900926063087593/)* · [⬆ Top](#top)

- They tell you it definitely doesn’t exist or might exist.
- [Bloom Filter, backend development, system design, database optimization, cache penetration, hash functions, bit array, false positive, database performance, scalable systems, backend interview, software engineering, distributed systems, caching, Java developer, API performance, memory optimization, coding interview]
- So, Mr. Chaman water bloom filter. Bloom filter is the memory efficient way to check if something exists before clearing your TV. Imagine an array of size 10. Initially, all the bits are set to 0.
- Then someone adds user name of Yash. Then the hash function returns as the position of 2, 4 and 8. Then we set the bit to 1 at this position. Then later someone searches for the user name of a man.
- The hash function returns as the position of 2, 4 and 6. This is the bit at 6 position is 0. We can definitely say that the database does not contain the user name of a man. 44th reposition where 1.
- That's where the bloom filter says, definitely not present or possibly present. This simple check with the help of bloom filters prevents millions of unnecessary BB calls. Save this before your nice backend interview.

---

<a id="q-982" name="q-982"></a>
### Question 982: But what happens when memory is full?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4360582577604515/)* · [⬆ Top](#top)

- Redis is fast because it stores data in memory. But what happens when memory is full?
- That is where eviction policies come in.
- [Redis eviction policies, Redis cache, backend engineering, system design, distributed systems, cache memory, LRU cache, Redis LRU, Redis maxmemory, cache miss, database load, API latency, backend developer, software engineering, Redis tutorial, caching strategy, scalable systems, engineering interview]

---

<a id="q-983" name="q-983"></a>
### Question 983: So how does it handle thousands of requests with one thread?

> *Source: [ByteByteGo](https://www.facebook.com/reel/265470359944360/)* · [⬆ Top](#top)

- Why is Redis so FAST?
- Three reasons why Redis is lightning fast, the last one is a bit unintuitive. Redis stores all its data in memory rather than on disk, reading from RAM is way faster than from a hard drive.
- And since it's in memory, Redis taps simple yet powerful data structures like hash tables, linked lists, and skip lists. No messy on-disk storage to slow it down.
- And get this, Redis uses a single thread for network requests. I know it seems crazy, right? Wouldn't more threads be faster?
- In other databases, multi-threading can slow things down due to lock contentions, but Redis dodges all that by using just one thread. I/O multiplexing.
- This lets Redis efficiently juggle many requests with a single thread.

---

<a id="q-984" name="q-984"></a>
### Question 984: How to Optimize API Performance Pagination, Async Logging, Caching, Compression & Connection Pooling ?

> *Source: [ByteByteGo](https://www.facebook.com/reel/1562872107797156/)* · [⬆ Top](#top)

- Let's dive into optimizing API performance. First up, pagination. When you've got tons of data to send, break it into smaller chunks or pages. This way, your service stays fast, and users don't have to wait forever.
- Next, asynchronous logging. Instead of logging writes directly to disk every time, gather log data in memory and write it to the disk now and then. This cuts down on waiting time for disk operations. Third, caching.
- Use something like Redis to cache data you use a lot. Redis lets you get to your data super fast. Way quicker than asking your database every time.
- First check the cache and only ask the database if the cache doesn't have what you need. Fourth, payload compression. Shrink the size of the data you're sending and receiving with algorithms like gzip.
- Smaller data equals faster uploads and downloads. Finally, connection pooling. Avoid the overhead of opening and closing database connections all the time. A connection pool keeps these connections ready to go.
- This makes working with your databases much faster.

---

<a id="q-985" name="q-985"></a>
### Question 985: What is Top Redis Use Cases, and how does it work?

> *Source: [ByteByteGo](https://www.facebook.com/reel/784613323512841/)* · [⬆ Top](#top)

- Redis is a versatile tool. Here are the top ways we use it. One, caching. Store frequently accessed data like query results for faster lookup, drastically cutting database load.
- Two, share user session data across servers so they can be stateless and scale out. Three, distributed locks allow processes to coordinate turns so they don't conflict when accessing shared resources.
- Four, atomic counters easily track rate limits and scores — great for API throttling. Five, sorted sets help us build leaderboards by letting us add, remove, and query ranks efficiently. There you have it.
- Redis helps us scale, track, coordinate, and cache as we grow.

---

<a id="q-986" name="q-986"></a>
### Question 986: Want to know why some apps respond quickly but struggle with a lot of users?

> *Source: [ByteByteGo](https://www.facebook.com/reel/1406981606569816/)* · [⬆ Top](#top)

- Latency vs Throughput. Know the Difference?
- Let's dive into two key system design concepts, latency and throughput. Latency is about how fast your system responds to a single request. Lower latency means snappier performance for each user.
- Throughput measures how many requests an app can handle simultaneously. Higher throughput allows more users at once without issues. Here's the catch, optimizing for low latency can hurt throughput and vice versa.
- For example, caching frequently accessed data reduces latency, but limits available memory for added tasks, decreasing throughput. The goal? Find the right balance.
- You want to maximize throughput with acceptable per-request latency at a reasonable cost. This concept matters for all systems like web servers, databases, as user demand scales.

---

<a id="q-987" name="q-987"></a>
### Question 987: How Rust Fixed Discord's Latency Issues?

> *Source: [ByteByteGo](https://www.facebook.com/reel/284089217619173/)* · [⬆ Top](#top)

- Discord had crazy latency spikes. Their Go-based Read States service used a massive LRU cache to enable quick access to message status. With hundreds of thousands of cache reads a second, performance is critical.
- But those garbage collectors scanned the whole cache every two minutes, pausing everything. They reduced the cache size to minimize GC, but that tanked performance elsewhere. Rust to the rescue.
- No GC, no more awkward spikes. Rust's ownership memory model also frees cache items instantly on eviction. And swapping the cache from a HashMap to a BTreeMap was key.
- It stores data sequentially, maximizing cache locality for efficient scans. With Rust, Discord could crank that cache size way up. Now they see sub-millisecond latency and single-digit millisecond spikes.
- For your next project, consider Rust.

---

<a id="q-988" name="q-988"></a>
### Question 988: The hard part of caching is not the cache hit — How does it work and what are the key takeaways?

> *Source: [Amigoscode](https://www.facebook.com/reel/27819186431027403/)* · [⬆ Top](#top)

- It is everything around the miss: who fills the cache, when it goes stale, and what happens when two requests miss at once
- Cache aside is the pattern that makes those answers explicit. The application, not the cache, owns the logic.
- Here is the mental model you should have
- The application checks the cache first
- On a hit it returns the cached value and skips the database
- On a miss it reads from the database
- It then writes that value back into the cache with a TTL
- The next read for that key is now a fast hit
- On a write it updates the database and invalidates the cached key
- The mistake developers make is trusting the cache blindly
- They cache with no expiry and serve stale data for hours
- They forget to invalidate on writes
- They let a hot key expire and send a stampede of misses straight at the database
- Senior engineers treat the cache as a copy, never the truth
- They set a TTL that matches how stale the data is allowed to be
- They invalidate on write so reads stay correct
- They protect the database from stampedes when a popular key expires
- A cache buys you speed by holding a copy, and every copy is a promise you have to keep in sync.
- If a cached value went stale today, would your users notice before your monitoring did

---

<a id="q-989" name="q-989"></a>
### Question 989: How can you set it locally and learn Redis?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1167467232627880/)* · [⬆ Top](#top)

- There is no more important component in the design of the entire system. If you know Redis, then you can easily do a lot of questions. There are many optimizations used by Redis.
- If you want to master Redis, I have made all-in-one free resource. You work with Redis's internals. What are its important commands? I have made detailed resources for that.
- Many people are understanding Redis well by using these resources. If you want a resource DM, then comment on Redis. You will get all the details in your DM.
- You can check out my page, where I add content of the system design.

---

<a id="q-990" name="q-990"></a>
### Question 990: Thundering Herd Problem occurs when a large number of requests simultaneously try to access the same... — H...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2624934568012606/)* · [⬆ Top](#top)

**Full Question:** Thundering Herd Problem occurs when a large number of requests simultaneously try to access the same... — How does it work and what are the key takeaways?

- Thundering Herd Problem occurs when a large number of requests simultaneously try to access the same resource, causing sudden spikes in load and potentially overwhelming the system.
- Example: A popular Redis cache key expires → 10,000 requests hit the database simultaneously → Database overload.
- Cache TTL Jitter: Randomize expiration times.
- Request Coalescing (Singleflight): Only one request fetches data; others wait.
- Distributed Locking: Allow one worker to rebuild the cache.
- Stale-While-Revalidate: Serve stale cached data while refreshing in the background.
- Rate Limiting: Control incoming request volume.
- Common use cases: Cache expiration, service recovery, retry storms, and high-traffic systems
- Cash expires Rs.1000 and requests are directly coming to your DB for the same query. This problem can slow down your DB and crash sometimes. According to Man, it is a popular product.
- Cash has stored it in its 5-minute TTL.
- As it is going to be a 5-minute TTL expire, since it is very popular and if it expires at the same time, the amount of requests to access it, all of the data will be sent to the database because it is not available in cash.
- This problem is called Thundering Heart. Many requests can be attacked on your DB and your DB can be overwhelmed. For solving this problem, there are three ways. The first is request qualsing.
- All the requests that are sent to the DB are sent to the DB. Only one request can be sent to the DB. The answer will be sent to the DB. In the reddit, you will be able to install it in cash.
- The remaining remaining requests will be given to the cash. The second way is the early or probabilistic expire. As you are going to get the expire, you will predict that you will refresh it because its demand is more.
- As you are getting the expire, it is coming to you in 55 seconds. Then you will refresh your query and generate it. So, let's cover the entire slide of this interesting topic.
- In the live co-hut of the system design, you can join live co-hut in which you learn all the things in detail and prepare for the interview. The batches will start on this month-hand.

---

<a id="q-991" name="q-991"></a>
### Question 991: 50+ important Kafka and Redis Interview problems 🚀🚀 comment Kafka or anything to get the link in your DM — ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1095820662816247/)* · [⬆ Top](#top)

**Full Question:** 50+ important Kafka and Redis Interview problems 🚀🚀 comment Kafka or anything to get the link in your DM — How does it work and what are the key takeaways?

- Bhai, Thu, Mujay, Anfalow, Kar Dena, Agar, Yisheet, Thu, Mare, Help, Nahaing, Kaaf, Kao Redis, Related Questions, May, Yisheet, Patras, Questions, Kaaf, Kao Redis, Related Questions, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet, Yisheet,

---

<a id="q-992" name="q-992"></a>
### Question 992: Free masterclass on how to design a movie booking system — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1114950684535799/)* · [⬆ Top](#top)

- Free masterclass on how to design a movie booking system, Friday 7 pm, comment for join insta channel from bio to get joining link
- moubhi booking system , how to design , it is a very popular interview for this i am taking a free masterclass , in which we will make the end to end system and we will see how to handle it for the million users , how to scale it which databases are used , where is the redis use , where is the seat map , how is the show how the payments are handled , how the double booking is handled and how the edge cases are like this free masterclass has limited seats , you can see in the comment section , link in bio comment on masterclass , you will get details in dm and see how the moubhi booking system design is , and how to handle it in general in career , you will get guidance for it so tomorrow at 7 pm , we will come to the free masterclass , we will learn a lot in that class

---

<a id="q-993" name="q-993"></a>
### Question 993: 5 Patterns in System Design — Patants ayer ax l 23 S ?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1067620009589550/)* · [⬆ Top](#top)

- l S HK HK PU GI collection , recon , .
- Conquerancy, Control, Autimistic, Locking And how to use Redis and Locking These are all the things This pattern is very important I cover all the patterns in my cohort In the next week, the start of the life You can join the limited seats Comment, I will send you detailed resources

---

<a id="q-994" name="q-994"></a>
### Question 994: Who will not leave the preempt between them?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1433792312005612/)* · [⬆ Top](#top)

- Redis is single-threaded for command execution to avoid locks and reduce context switching.
- Since most Redis operations are extremely fast and in-memory, a single thread can handle a huge number of requests efficiently while maintaining simple, predictable data consistency.
- Link and Follow if this helped you understand
- One lakh operation can be performed by a single load of Redis. What is the fast-made Redis? Which one is Redis used? The name of this thing is Single Threaded.
- Single Threaded means that it will be one thread which will perform all the operations. Suppose you have to execute 10 operations. One thread will first take the operation and execute it.
- Then the other will take it and execute it. Who will not do it? Who will not do it? Who will not do the context switching? So these inefficiencies are because Redis is a memory. All of them are stored in the RAM.
- The operations of Redis are very small. So the context switching you are wasting time to execute it completely. It works in principle Redis.
- After a lot of experimentation, you know that if you keep single Threaded, the more the throughput will be, the more the operation will perform. So Redis is very fast.
- I have made a documentation on Redis which has all the information about the end to end Redis. You can also execute it with the command. I will send you all the details in the Redis.

---

<a id="q-995" name="q-995"></a>
### Question 995: How will you scale a system from 0 to 100 million users?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/906908435787960/)* · [⬆ Top](#top)

- Scaling a distributed system
- That is the exact question asked in a system design and it is very important. Let me explain you in 30 seconds. When a startup is going to start, these are the first thing they will do.
- They will host everything on a single server. Entire application as well as DB will be hosted on a single server. What is the problem occurring here? Problem will be DB and application.
- Both will compete for the resources. Limited amount of resources are available. Both application and DB try to compete for those amount of resources. The app too is separate DB and application.
- You will try to separate your application as well as DB. App server will be on a different configuration. DB will be on different configuration. Each component can be tuned independent.
- Okay, what is the bottleneck in this approach? Every request which is coming from app server is directly hitting your DB. So there is a need to add a cache here.
- As user count grows, the DB handle more queries and read operation starts slowing the DB. Everything will be coming to the DB. That's not a good thing in system design.
- Third stage is add caching that is going to give you one like to five like users. Guys, okay, adding a cache layer dramatically reduces load.
- Whatever request coming earlier now will hit the cache before even hitting the MySQL or your DB. So that is going to improve the latency.
- If you use the proper strategy for the cache, you might end up saving 80 to 90% of the reads will be hitting the cache only instead of your DB. Okay, what is the bottleneck here? Single app server.
- It can't handle the incoming request. There are a lot of requests coming in. So app server is can't handle that. Now you have to scale your app servers. Originally, that is the fourth stage multiple app servers.
- Now user will be requesting the load balancer. Now load balancer will be spreading your request across multiple app servers. Why we are using the radish?
- Redis will be serving another purpose here which is storing the session. So that entire sessions become state lab. You can route your request to any of the app server available.
- So that is where you can achieve this particular scale of number of users. A load balancer distribute traffic across multiple app servers. Each server is stateless, storing no session data locally.

---

<a id="q-996" name="q-996"></a>
### Question 996: Crack System design Interviews follow this 7 week roadmap — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/27192437013745521/)* · [⬆ Top](#top)

- After reviewing a structured 7-week plan, I realized the learning path is actually quite straightforward:
- Week 1: OOP + SOLID Principles
- Week 2-3: Design Patterns
- Week 4-5: Real-world LLD Problems (Parking Lot, Splitwise, Kafka, etc.)
- Week 6-7: Advanced Topics (Rate Limiter, LRU Cache, Notification Systems)
- The key isn't learning everything. It's learning the right concepts in the right order and practicing consistently.
- If you're targeting product companies and aiming for high-paying SDE roles, a structured roadmap can save months of random preparation.

---

<a id="q-997" name="q-997"></a>
### Question 997: 50 Lakh, CTC, SD2, India, if you are in product based companies like Amazon, Razer, Flipp, Cardsales, Fours...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1520028672843434/)* · [⬆ Top](#top)

**Full Question:** 50 Lakh, CTC, SD2, India, if you are in product based companies like Amazon, Razer, Flipp, Cardsales, Fours and other companies So if you are targeting SD2 or if you are targeting them, then this subject is very important, it has at least one round I am talking about low level design, first of all in low level design, you have to read the Oops concept First of all, you have to understand the class relationship, what is the association, the aggregation composition How do I make these diagrams?

- When the world ends, life gonna a whole lot simpler. 😂🌎
- How do I make these LLD subjects that test that yes, you can genuinely code Now you have to read solid principles, solid principles, single responsibility, open close list, co-ventrophy You have to find an idea, you have to understand what is the use of the list of substitution principles After that you have to master design patterns, create design patterns, factory abstract, factory, builder, singleton What is the real use of builder design patterns?
- This is all in your code, you ask in low level design After that there are structural design patterns, your adapter design pattern, decorator, facade, proxy, fly weight, composite, file system, how do I make this?
- How do I write on the notification? How do I make these two incompatible classes compatible?
- After that you have to master the behavioral design pattern, the strategy design pattern, observer design pattern How do you make a single object on a multiple object dependent? How can you ensure this?
- Create a design pattern, template, command design pattern After that you have to use the concept of soda boss Tamil because you have to use it After doing all this, you have to practice these questions from 50% to 15% LRU Cash, Bloom Filter, Parking Law, Task Management, Notification, Wending Machine, Trading System All the questions you have to practice And I cover all these questions and all the syllabus in my live LLD cohort In which there are live classes Weak Day batch has been launched And the working professional is suitable From 15th June, classes start I cover all the syllabus in my course In this particular course, there are add-ons that will be dedicated classes on Concurrency And one-on-one personalized guidance So that you can think better in your career There are limited seats, there are 10-12 seats If you want to check out, you can comment in the LLD road I will send you in the whole road Bye-bye, take care

---

<a id="q-998" name="q-998"></a>
### Question 998: What is the real use of builder design pattern?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/845374914960166/)* · [⬆ Top](#top)

- 50 Lakh, CTC, SD2, India, India, if you are in product based companies like Amazon, Razer, Payflip, Card, Salesforce and other companies.
- So if you are targeting SD2 or the profile of the company, then this subject is very important. This is at least one round. I am talking about low level design.
- First of all, you have to read in low level design, whoops concept. After that, you have to understand the class relationship, what is the association, aggregation composition. How do I make diagrams?
- This is an LLD subject, which tests that you can genuinely code. Now you have to read solid principles. Solid principles, single responsibility, open close list, coventry. You should have an idea.
- You should understand the use of the list of substitution principles. After that, you have to master design patterns. Creational design pattern, like factory abstract factory, builder singleton.
- All this in your code, in low level design, you are asked. After that, structural design pattern, you have adapter design pattern, decorator, facade, proxy, fly weight, composite. How do you make a file system?
- How do you write on the notification? How do you make two incompatible classes compatible? After that, you have to master the behavioral design pattern, which is a strategy design pattern, observer design pattern.
- How do you make a multiple object dependent on a single object? How can you ensure this? State design pattern, template, command design pattern. After that, you have to master the concept of solid principles.
- Because you have to use it. After doing all this, you have to practice 50% of these questions. LRU Cash, Bloom Filter, Parking Law, Task Management, Notification, Wending Machine Trading System.
- You have to practice all these questions. And I cover all these questions and all these syllabus. I am in my live LLD cohort, which contains live classes. Weak day batch has been launched.
- All the working professionals are suitable for them. I cover all the syllabus in my course. In this particular course, we have an add-on that will be dedicated to the concurrency class.
- And we will have one-on-one personalized guidance so that you can think better in your career. There are limited seats, there are 12 seats left. If you want to check out, you can check out. Comment below in the LLD road.
- I will send you all the road. Bye-bye, take care.

---

<a id="q-999" name="q-999"></a>
### Question 999: So, do we use the redis like the database?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1504126003909634/)* · [⬆ Top](#top)

- I started with this type of content.. with a though to show content that add value
- Raju, why are these redis used? What is in it? Redis is an open source in memory data store. It means that it keeps the data in the RAM which has a lot of read-write.
- Yes, but the more the redis are used, the more cache or temporary storage is used. Redis has a key value store. It means that the data is access to the key. But it is not only stringy, but also complex data structures.
- Like list, set, hash, sorted, set. And if the redis crash, there are two types of persistence in the redis. It is possible recovery. But for critical data, redis alone is not sufficient. It is stored in main DB as well.
- If it is the first job, then where will you get the biggest guidance? Follow Pradeep. And if you have already followed, then thank you very much.

---

<a id="q-1000" name="q-1000"></a>
### Question 1000: If you think that Redis used as a cash, and there is no application, then it is wrong — How does it work an...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2214261242674989/)* · [⬆ Top](#top)

**Full Question:** If you think that Redis used as a cash, and there is no application, then it is wrong — How does it work and what are the key takeaways?

- I will explain in a second what is the application for red. First of all, the application rate limit can be used as a rate limit, because it is supporting an additional support in the atomic operation.
- Then it comes to session stores. If there is a fast look up, then it can be used as a session store. Then it comes to distributed cash. You can scale it multiple times.
- If there is a clustering scaling, then you can use it as a distributed cash. LRU eviction is also there. If there is a real-time analytics hyper-log-log support, then you can use real-time analytics.
- If you want to send multiple subscribers message, then you can also use it as a pop-up. You can use fire and forget model. But a full-scale message is not like a calf, but you can work like a minor pop-up.
- If you want to make a leaderboard, if you want to manage a leaderboard, then there is no data structure from the red. Because it uses a sorted set. And in order of login, the insertion operation supports.

---

<a id="q-1001" name="q-1001"></a>
### Question 1001: lares not least your hiring manager round which mostly is up decision making round so if you like the... — ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2049541625604974/)* · [⬆ Top](#top)

**Full Question:** lares not least your hiring manager round which mostly is up decision making round so if you like the... — How does it work and what are the key takeaways?

- lares not least your hiring manager round which mostly is up decision making round so if you like the manager then you have 90% chance that you are coming to that company because the manager is the one who initiated the hiring now we are talking about the system design round that 80% of the time people fail how they are correct so for that you have to code like parking lot, elevator system, malaria cache, online jazz game, notification system, file system, url short and online this is a very big list I have made a very solid road in that you have to comment in lld road you will get to see the design patterns which you have to read and their solid resources I hope you liked this video comment in lld road if you want the road map then you can check out the bio link if you have not yet follow me in the middle of the video

---

<a id="q-1002" name="q-1002"></a>
### Question 1002: And we will think that no LLD problem will come in the future, then how will we solve it?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/4306532992934008/)* · [⬆ Top](#top)

- Since AI is here, the market condition of the market is very bad, people are not entering the interview. But if you are entering the interview, make sure you convert it.
- The LLD rounds in the interviews, I can help you in that. If you are in the LLD round, you will correct it.
- LLD rounds are asked in questions, like rate limiter, logger, file system, notification system, inventory, machine, pub, book, my show, LRU cash, boom filter, parking lot, I will do all the questions in my course.
- The recent launch has come, crash course, fast pace course, within a month, you are ready to do LLD. If you are looking for the job, actively interviewing, then this course is for you.
- This is not slow pace, this is fast pace course. Every week, there will be three classes on weekdays, so that you move your goal as soon as possible.
- In this, we will do the most important LLD interviews, we will do the core design patterns, we will do the problem solving, we will see how LLD interviews are going to be.
- Oops and solid principle, foundation will be strong. 8-10 pm will be the timing of this, a month's focused courses, then the entire syllabus will be completed. This will start with a limited seed sense.
- If you want to enroll, then go to the site, live code by Pradeep. If you want to hold hand, live code, mock interview, full on focus, then this course can help you a lot.
- If you want to enroll, because it is a limited seed, it starts from 20th to 20th. Let's meet in the course, bye bye, take care, Namaskar.

---

<a id="q-1003" name="q-1003"></a>
### Question 1003: So, we use the redis like database?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/708815911695896/)* · [⬆ Top](#top)

- Redis is a fast, in-memory key-value database that can be used as a caching system, session store, or message broker.
- It offers low-latency reads and writes due to its in-memory storage, making it suitable for applications requiring quick data access.
- Redis also supports various data structures and persistence options, allowing it to handle both transient and durable data
- Raju, why is this a redis use? What is it? Redis is an open source in memory data store. It means that it keeps data in RAM which means read write is very good.
- Yes, but the more the redis use cache or temporary storage is used. The value of the redis is a key. It means that the data is access to key. But it is not only string. But complex data structures are also there.
- Like list, set, hash, sorted set. And if redis cache is there? There are two kinds of persistence in redis. It is possible recovery. But for critical data, redis alone is not sufficient. It also stores in main DB.
- If you are the first one to start a job then where will you get the biggest guidance? Follow the Pradeep and if you have already followed then thank you very much.

---

<a id="q-1004" name="q-1004"></a>
### Question 1004: Raju, what is the balance between CDN and lot?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1210173150172434/)* · [⬆ Top](#top)

- A Content Delivery Network (CDN) and a Load Balancer both contribute to improving application performance, but they serve different purposes.
- A CDN focuses on reducing latency by caching content closer to users, while a Load Balancer distributes traffic across multiple servers to prevent overload and ensure reliability.
- Both are in networking, right? Yes, both are connected to traffic handling. But their work is a bit different. Okay, first tell us, what is CDN doing?
- CDN means that the content of the delivery network is a network of servers in the world. The static content of the website like the image, JAS, CSS, videos, is kept cache.
- When a user opens the website, the content comes from the most advanced edge servers. It is less latency and the website is low. Now tell us about the load balancer. Where does it sit?
- The load balancer is in the back-end infrastructure. When multiple application servers are there, the load balancer decides which request server is going to.
- This does not have a server overload and traffic is sufficiently distributed. It means that it is in the front of the CDN. The user has a load balancer behind it. In the back-end? The CDN traffic is going to be tested.
- The load balancer traffic is going to be tested. And brother, if it is the first job, then where will the biggest guidance be found? Follow the same brother, based on the best guidance job.

---

[⬅ Prev: Page 10](03-caching-redis-high-performance-storage-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 12 ➡](04-messaging-kafka-event-driven-systems-p1.md)
