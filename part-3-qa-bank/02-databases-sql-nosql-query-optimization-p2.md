<a id="top"></a>
# 2. Databases, SQL, NoSQL & Query Optimization (Part 2 of 4)

[⬅ Prev: Page 6](02-databases-sql-nosql-query-optimization-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 8 ➡](02-databases-sql-nosql-query-optimization-p3.md)

- **Page:** 7 of 33 | **Questions:** `Q581–Q680` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q481–580`)](02-databases-sql-nosql-query-optimization-p1.md) · **Part 2 (`Q581–680`)** · [Part 3 (`Q681–780`)](02-databases-sql-nosql-query-optimization-p3.md) · [Part 4 (`Q781–879`)](02-databases-sql-nosql-query-optimization-p4.md)

<details>
<summary><strong>📑 Questions on This Page (Q581–Q680)</strong> — click to expand jump links</summary>

581. [Question 581: Why do software engineers love Postgres?](#q-581)
582. [Question 582: Can you think of a way to speed this up?](#q-582)
583. [Question 583: Okay, what if the marketing team wants more advanced features, like tracking where different signups to the...](#q-583)
584. [Question 584: Make sense, can you think of any other reason?](#q-584)
585. [Question 585: What database would you use for this password manager app?](#q-585)
586. [Question 586: So what if each container opens up 10 different connections?](#q-586)
587. [Question 587: Makes sense, what would the same application look like with a more stateless design?](#q-587)
588. [Question 588: Looks decent, but how are you going to interact with the database?](#q-588)
589. [Question 589: Okay, and what are some of the limitations with this approach?](#q-589)
590. [Question 590: Can you walk me through what a single API call might look like?](#q-590)
591. [Question 591: Okay thanks can you highlight some of the advantages of sharding?](#q-591)
592. [Question 592: Makes sense, but why do you have three different databases?](#q-592)
593. [Question 593: You can turn different things like images or text into a vector representation of themselves, but what does...](#q-593)
594. [Question 594: What is POV: big tech design review, and how does it work?](#q-594)
595. [Question 595: Load Balancing: Distribute incoming requests across multiple application instances — How does it work and w...](#q-595)
596. [Question 596: What is Real-world example, and how does it work?](#q-596)
597. [Question 597: Answe - Indexes improve SELECT query performance — How does it work and what are the key takeaways?](#q-597)
598. [Question 598: Debugging: How do you detect and resolve thread deadlocks in a running Java app?](#q-598)
599. [Question 599: What is ACID - Atomicity, Consistency, Isolation, Durability, and how does it work?](#q-599)
600. [Question 600: Add the column as nullable with no default value — How does it work and what are the key takeaways?](#q-600)
601. [Question 601: COUNT counts all rows in the table, including rows having NULL values — How does it work and what are the k...](#q-601)
602. [Question 602: GET has URL length limitations for complex searches — How does it work and what are the key takeaways?](#q-602)
603. [Question 603: Databases: Why is a database query slow on cold cache and fast on subsequent runs?](#q-603)
604. [Question 604: What is Horizontal vs Vertical Scaling?](#q-604)
605. [Question 605: TTL Time‐to‐Live : Each story is stored with a timestamp and a 24‐hour expiry flag — How does it work and w...](#q-605)
606. [Question 606: Is the failure random or at specific times?](#q-606)
607. [Question 607: I gave almost same answer as mentioned below using example of my current project — How does it work and wha...](#q-607)
608. [Question 608: What is Check Query Performance, and how does it work?](#q-608)
609. [Question 609: “One wrong operator = full data wipe — How does it work and what are the key takeaways?](#q-609)
610. [Question 610: An index is a data structure used to speed up data retrieval from a table. — 🔍 Why do we use Indexes?](#q-610)
611. [Question 611: Has this order changed since I last saw it?](#q-611)
612. [Question 612: SQL looks like it runs top-to-bottom, but the database has its own execution order — How does it work and w...](#q-612)
613. [Question 613: What is Frontend protection, and how does it work?](#q-613)
614. [Question 614: It checks whether you engineer for predictable traffic — How does it work and what are the key takeaways?](#q-614)
615. [Question 615: What is the difference between Partitioning vs Sharding vs Replication, and when should you use each?](#q-615)
616. [Question 616: It's not the network. It's trust + ledgers. — So what's slow?](#q-616)
617. [Question 617: Zero rows updated?](#q-617)
618. [Question 618: NoSQL isn't simply "faster". It's faster at some jobs and a worse fit for others — How does it work and wha...](#q-618)
619. [Question 619: Fix it in this order: — Millions of reads on one database?](#q-619)
620. [Question 620: Slow search? Adding an index is only the first half of the answer — How does it work and what are the key t...](#q-620)
621. [Question 621: Next greater element to the right, in O n — How does it work and what are the key takeaways?](#q-621)
622. [Question 622: Longest subarray with sum 0 in O n — How does it work and what are the key takeaways?](#q-622)
623. [Question 623: What is No primary key. Duplicate rows, and how does it work?](#q-623)
624. [Question 624: 50 people edit one Google Doc at once — How does it work and what are the key takeaways?](#q-624)
625. [Question 625: How does Paytm/PhonePe guarantee you're charged only ONCE?](#q-625)
626. [Question 626: Every element in an array lives at a specific memory address, calculated using this formula: — Why do array...](#q-626)
627. [Question 627: Auto-increment or UUID - which do you use?](#q-627)
628. [Question 628: The rows are gone — but the DISK SPACE they occupied is still reserved by the database file. Here's why: — ...](#q-628)
629. [Question 629: How does exactly ONE person get it?](#q-629)
630. [Question 630: "NoSQL scales better, so it must be faster" — this is one of the most repeated myths in system design inter...](#q-630)
631. [Question 631: A loop that runs n/2 times can only touch n/2 elements — how do you print all n?](#q-631)
632. [Question 632: How do you find the 2nd Highest Salary — Millions of Records?](#q-632)
633. [Question 633: String = "ABCABCBB" 📊 — char already in window?](#q-633)
634. [Question 634: String = "AABCCDDEE" 📊 — First non repeating char = ?](#q-634)
635. [Question 635: DELETE vs TRUNCATE 🗑️ — Which to Use When?](#q-635)
636. [Question 636: DELETE FROM users — Transaction not committed?](#q-636)
637. [Question 637: Instagram had 13 engineers 👨‍ — The fix they built?](#q-637)
638. [Question 638: SQL or NoSQL for banking?](#q-638)
639. [Question 639: Your app → 1000 records → 2 seconds 🐢 — Which 10 to show first?](#q-639)
640. [Question 640: How do you design a Unique Event Identifier?](#q-640)
641. [Question 641: How do you separate Write and Read Models CQRS ?](#q-641)
642. [Question 642: What is Broker Health & Availability, and how does it work?](#q-642)
643. [Question 643: What is Multi-Region Architecture, and how does it work?](#q-643)
644. [Question 644: Leader Broker Failure Every Kafka partition has one leader and one or more replicas — How does it work and ...](#q-644)
645. [Question 645: What is Increase the Replication Factor to 3, and how does it work?](#q-645)
646. [Question 646: What is Batch Size batch.size , and how does it work?](#q-646)
647. [Question 647: How do you create a Separate Consumer Group?](#q-647)
648. [Question 648: What is Idempotent Consumer, and how does it work?](#q-648)
649. [Question 649: How do you identify the Root Cause?](#q-649)
650. [Question 650: What is Change acks=1 to acks=all, and how does it work?](#q-650)
651. [Question 651: What is Check Partition Distribution, and how does it work?](#q-651)
652. [Question 652: How do you monitor Consumer Lag and Identify the Problem?](#q-652)
653. [Question 653: What is Exactly-Once Processing, and how does it work?](#q-653)
654. [Question 654: What is Check the Producer Acknowledgment acks , and how does it work?](#q-654)
655. [Question 655: How do you identify the Bottleneck Using Distributed Tracing?](#q-655)
656. [Question 656: How do you use a Separate Consumer Group for Replay?](#q-656)
657. [Question 657: This is the end of the world, this is the end of the world Why do you have to leave this world?](#q-657)
658. [Question 658: What is Check Consumer Lag & Throughput, and how does it work?](#q-658)
659. [Question 659: What is Measure and identify the slow query, and how does it work?](#q-659)
660. [Question 660: If the Order Service publishes the same event more than once — How does it work and what are the key takeaw...](#q-660)
661. [Question 661: What is Tight Coupling Between Services, and how does it work?](#q-661)
662. [Question 662: What is Tight Coupling Between Microservices, and how does it work?](#q-662)
663. [Question 663: How do you use the Saga Pattern?](#q-663)
664. [Question 664: How do you identify the Bottleneck?](#q-664)
665. [Question 665: What is Start a DB Transaction, and how does it work?](#q-665)
666. [Question 666: How do you identify the bottleneck first?](#q-666)
667. [Question 667: What is URI Path Versioning, and how does it work?](#q-667)
668. [Question 668: How do you use a Unique Constraint?](#q-668)
669. [Question 669: What is Verify MySQL Container Is Running, and how does it work?](#q-669)
670. [Question 670: How do you identify the Slow Query?](#q-670)
671. [Question 671: How do you use an Idempotency Key?](#q-671)
672. [Question 672: What is Check application and infrastructure metrics first, and how does it work?](#q-672)
673. [Question 673: How do you deploy independent Kafka clusters in each region?](#q-673)
674. [Question 674: What is Database made simple, and how does it work?](#q-674)
675. [Question 675: To identify the root cause of increased latency across distributed services — How does it work and what are...](#q-675)
676. [Question 676: What is Check basic network connectivity, and how does it work?](#q-676)
677. [Question 677: So the real question is: Which trade-off fits your system?](#q-677)
678. [Question 678: Still querying millions of rows the hard way?](#q-678)
679. [Question 679: How do you use Docker Volumes?](#q-679)
680. [Question 680: How do you design a URL Shortening Service TinyURL ?](#q-680)

</details>

---

<a id="q-581" name="q-581"></a>
### Question 581: Why do software engineers love Postgres?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1813922159329457/)* · [⬆ Top](#top)

- Why Developers Love PostgreSQL
- It’s pretty much the default pick for any system. Open source, good community, lots of extensions, easy to use.
- Well, it's been around for over 30 years, but unlike a lot of other software that old, it doesn't feel old and actually feels great to work with. The community's vibrant, it has great support and it's fully open source.
- You don't have to worry about things like vendor lock-in. Okay, but at the end of the day, it's just a SQL database. Well, yes, it is an amazing SQL database.
- You get the standard guarantees like acid and data correctness, but it also has amazing extensions for other things. We have PostGIS for Geospatial Data, PGVector for AI stuff, and even timescale DB for time series data.
- Okay, fine, but it doesn't scale that well, right?
- Well, while it doesn't scale horizontally for massively distributed workloads out of the box, 99% of applications don't actually need that and Postgres scales vertically amazingly for most applications.
- If you really needed horizontal scaling and distributed workloads, there are tools you can use to do it, but most people don't need that.

---

<a id="q-582" name="q-582"></a>
### Question 582: Can you think of a way to speed this up?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2021631165251166/)* · [⬆ Top](#top)

- System Design: Venmo
- This is how you *might* design a service like Venmo. Obviously oversimplified for the interview.
- For today's software engineering interview, we'd like you to design a system where users can send money to each other, like Venmo. Okay, I'm going to keep it super simple.
- When the user downloads the app, we're just going to get access to their bank account.
- And when they want to send money to another user, we'll just facilitate the transaction from their bank account to another user's bank account directly.
- Most transactions are done by people who already use the app and a transfer from one bank account to another bank account is a very slow operation.
- Okay, instead of transferring money from one user to another, we'll always just transfer money from users to ourselves and we won't actually give it to the users until they want to cash out.
- If we're going to do this though, we need to be a lot more careful about how we're logging and storing all this data.
- Every single time a transaction is made, we'll store the logs in a right, optimize, distribute a database like Cassandra. We need strong consistency and acid compliance for whose money is actually who's.
- We don't want to lose any rights and we can't have these be wrong. So we're going to use Postgres for storing who actually has what money. That makes sense.
- Can you explain how the money is actually moved between various accounts?
- When a user wants to send money to another user, that transaction will be logged to our Cassandra database and that money will go directly into our pooled bank account.
- This has all of our customers money and we keep track of who actually has what money in this Postgres database here.
- Now, because a lot of transactions are between users and our app and all the money is actually in our account all the time, we don't have to do an actual wire transfer when we want to move money from one client to another, which is a slow and expensive operation.

---

<a id="q-583" name="q-583"></a>
### Question 583: Okay, what if the marketing team wants more advanced features, like tracking where different signups to the...

> *Source: [Arjaythedev](https://www.facebook.com/reel/772863498792875/)* · [⬆ Top](#top)

**Full Question:** Okay, what if the marketing team wants more advanced features, like tracking where different signups to the wait list came from?

- System Design: Waitlist
- Waitlists are super common for product launches now, this is how you could build a simple one, and run it on a single VM.
- Though personally, I’d use FastAPI 😂.
- For today's software engineering interview, we'd like you to design a simple wait list. I'm going to keep this super simple. We'll have a very basic front end, a back end node server with one endpoint. Join.
- We'll only take in the user's email, and once that's done, we'll write to our database, Google Sheets. Explain to me how one endpoint and Google Sheets as the database is going to work.
- Because we're using Google Sheets, the marketing team can access everything they want directly in Google Sheets through Google Drive.
- So they don't need to do things like call-get endpoints, and we don't need to build a custom admin dashboard for them.
- Additionally, Google Drive handles things like permission and authentication for us, so we don't have to worry about building any of that. Okay, for that, we can use UTM links.
- When we share a link to our wait list, whether it's through social media or an affiliate, we'll give them a link that has these certain UTM parameters in the URL.
- Our front end will pick up these parameters, and it'll pass it to the back and when it makes the join call.
- Then our people on the Google Sheets can filter on whatever campaign or source they want to get all the marketing data they need.

---

<a id="q-584" name="q-584"></a>
### Question 584: Make sense, can you think of any other reason?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1505631700870009/)* · [⬆ Top](#top)

- Database Replication
- Usually, these are split up between a primary node and multiple replicas. And why might somebody do that? The first reason someone might do this is for availability purposes.
- Imagine your database server goes down for some reason, like your intern deploys bad code or your hosting service is having an outage.
- If you have a replica, your server can seamlessly switch to using the replica and keep your traffic going, making your service more highly available. The second reason is to improve throughput, particularly on reads.
- Imagine each database can only serve 100 transactions per second. Well, if you want to serve more than that, an easy way to do it is just duplicate your database and then split the traffic evenly between them.
- And what are some of the trade-offs to doing this?
- Well, we obviously now have to pay for and manage twice the amount of infrastructure for our databases, but we also need to handle which database is going to receive the rights and how those are going to be propagated to other nodes that we have replicated.
- There's a bunch of different ways to do this, but a common strategy is to just write to one primary node and then update your replicas later. But this does introduce some problems with data in consistency.

---

<a id="q-585" name="q-585"></a>
### Question 585: What database would you use for this password manager app?

> *Source: [Arjaythedev](https://www.facebook.com/reel/993042419449963/)* · [⬆ Top](#top)

- This is an example of making assumptions about a system and reasoning on non-functional requirements to make critical design decisions.
- There are some nosql databases that would work well for this (ie DynamoDB with strong consistency configured) that you could use if you needed massive scale or higher availability, you just need to justify why you did what you did.

---

<a id="q-586" name="q-586"></a>
### Question 586: So what if each container opens up 10 different connections?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1444717820046164/)* · [⬆ Top](#top)

- System Design: X
- The key takeaway in this video is use connection pools for your database.
- It can greatly reduce latency compared to opening a new connection on every request, and it can even save you from things like trying to open too many connections to one database at once.
- For today's software engineering interview, design a system to handle likes for an application like Twitter.
- Okay, when a user likes a tweet, it'll first send a request to our backend which is a spring application hosted on ECS Fargate so we can scale horizontally.
- Now, when we want to write to our database, we're just going to open a new connection to our Postgres database and update the post with the new like.
- So you open a new database connection for each request, that sounds like it would add a lot of latency.
- You're right, within our ECS Fargate container, we can open up a connection pool of connections that are always open to our database.
- Then when we want to write to the database, we can just grab one of these existing connections and write to the database. So we don't have to open up a new connection every time we want to write.
- That sounds like it would still overload the database. Okay, you bring up a good plan. We're going to have to move the connection pool to the server side. We can use something like RDS plus an RDS proxy connection pool.
- So all our ECS containers can actually get connection pools for the same RDS instance here without having multiple which can overload our database.
- Okay, that sounds a lot better, but what if I still wanted lower latency on writes?
- If you want even lower latency, we're going to have to make some trade-offs by moving to a no SQL database like DynamoDB, but you can trade away our strong consistency in exchange for lower latency.

---

<a id="q-587" name="q-587"></a>
### Question 587: Makes sense, what would the same application look like with a more stateless design?

> *Source: [Arjaythedev](https://www.facebook.com/reel/762919669629143/)* · [⬆ Top](#top)

- System Design: Stateless applications
- For today's software engineering interview, we'd like you to explain the difference between stateless and stateful architecture. In a stateful architecture, we store information about the users within our server.
- For example, if we had a Minecraft application, this would be like storing your inventory in memory on the Minecraft server. If the server crashes, we'd lose all this information.
- With a stateless design, we delegate that responsibility to the database. Now, all our server has to do is just run logic and if it needs to get information about the client, it can do that inside the database.
- What are some of the advantages of the stateless design here? Now, a huge advantage of this is that it makes horizontal scaling like this very easy because all the information is stored in the database.
- All we have to do is just go to any server we want and that can get information about the client from the database itself. All right, now what are some of the disadvantages?
- Well, as you might have noticed, we now have to make a request to our database which is an external server every time we want to get information. So this can add a lot of latency to our requests.
- Makes sense, now, is it possible to scale horizontally while maintaining a stateful architecture?
- You can do horizontal scaling with a stateful design, but now your load balancer needs to be able to maintain which request should go to which server because that server has a state itself.
- Additionally, if one of these server crashes, there is no redundancy. You're going to lose what's in RAM.

---

<a id="q-588" name="q-588"></a>
### Question 588: Looks decent, but how are you going to interact with the database?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1837462230137341/)* · [⬆ Top](#top)

- Who won? ORM vs Raw SQL
- All right, bro. Here's the architecture for that Python API everybody's been asking about.
- We're just going to be using fast API plus pedantic for validations and for our database, we're going to be using everyone's favorite post-gress.
- Yeah, we're just going to write the SQL queries and execute them like this, pretty standard stuff. So you're going to manually write and execute all these SQL queries.
- I mean, that can work, but have you heard of an ORM like SQL Alchemy? Yeah, I mean, I think I've heard of this, but isn't this just more complexity on top of our service? I would argue it's actually less complexity.
- Instead of having raw SQL queries everywhere, now you'll just have clean Python method invocations, and you don't have to manually sanitize against things like SQL injection.
- Okay, so I just define everything in Python, and then I can interact with my SQL database, just like a standard class or object. This is super nice. Yeah, exactly.
- There's tons of other benefits, and there are ORMs who are pretty much every language you'd ever want to use. Wow, this is great. Are there any downsides?
- Well, because the ORM is generating your SQL queries under the hood, you could miss out on some small performance optimizations. Also, you're not going to learn raw SQL the same as if you started without an ORM.
- Thanks, bro. I'll start redefining the tables in Python. Bye. Just ask chat GPT.

---

<a id="q-589" name="q-589"></a>
### Question 589: Okay, and what are some of the limitations with this approach?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2169339693565297/)* · [⬆ Top](#top)

- System Design: Notes App
- For today's software engineering interview, we'd like you to design something like the Notes app.
- Okay, I'll just build a Swift native front end and then we'll connect to an external Postgres server which will just store the user's notes and the title of each note.
- Nice and simple, but I don't think this will work if the user's not connected to the internet.
- Okay, then instead of connecting to an external database which will require network connectivity, we'll just switch using SQL Lite.
- We can run this directly on the user's phone so we won't need to connect to external database and we'll be able to store all their information right on their device.
- So SQL Lite runs a database server on the user's device. No, we don't actually need to run an entire server on their device.
- SQL Lite just uses one single file which contains all the information about the tables, the data, you name it. But we can interact with it just so we would any other SQL database.
- Well, it doesn't really scale for larger datasets and if we have a lot of concurrent rights, it's just not gonna work.
- Luckily for a use case like this where it's just one user writing their own notes, it should be perfect. Nice. Now, what if I did still want the ability to be able to access my notes over the network?
- Say, I want to access the same notes that I wrote on my phone on my computer. If the device isn't connected to any network, we'll just read and write to SQL Lite locally.
- When we are connected to a network, we can sync all that information off to our Postgres server. This won't enable us to do things like have more persistent notes in case somebody gets a new phone.
- And we can even do things like syncing across your iPhone, your iPad, and your laptop.

---

<a id="q-590" name="q-590"></a>
### Question 590: Can you walk me through what a single API call might look like?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1252596596354679/)* · [⬆ Top](#top)

- System Design: Reverse Image Search.
- Pretty simple application of a vector database here. Keep in mind the vector database does not store the actual images, but it stores the vector and a pointer to where the image is stored in S3
- For today's interview, we'd like you to design a system where users can search for images using an image, kind of like Google reverse image search.
- Okay, because the front end is out of scope, we're just gonna start here.
- Our entire back end is going to be Dockerized and it's going to be a Python application running on fast API, which is lightweight and should handle the kind of scale we need.
- For our databases, we're going to be using PGVector, which is an alteration on top of Postgres and we're going to be using S3 to store the actual images themselves. This looks good at a high level.
- Certainly, we're gonna start off with some API endpoint where users pass in an image and that's handled by fast API.
- Inside the actual logic of our API, we're going to be taking the image and we're gonna be passing it to Clip. Clip will be able to turn our image into a vector that we can use for a similarity search in the future.
- Now, we take that vector and we query our PGVector database. In a vector database, the only query we wanna make is given some vector, it returns similar vectors.
- Those similar vectors will have an associated link to an S3 bucket, which stores the actual image itself.
- Then we return all that information, including all the SVRLs, which can be rendered directly on the front end from S3. Okay, that sounds good. Can you go into a little more detail about how you're gonna handle scaling?
- Sure, because our app is already Dockerized, it's perfect for horizontal scaling.
- We can either go with a total AWS design, throw an application load balancer in front of it, and use ECS to scale and manage containers, or we could go with Kubernetes here and stick with the more open source architecture.

---

<a id="q-591" name="q-591"></a>
### Question 591: Okay thanks can you highlight some of the advantages of sharding?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1401418524403477/)* · [⬆ Top](#top)

- Database Sharding
- Ngl when I was in college I was interviewing for an internship and they asked me this question. Needless to say I did not get the job 😅.
- May extremely performant databases like DynamoDB or Cassandra use this under the hood to achieve great performance.
- Of course sharding is a practice where you take one large database and you split it into multiple different pieces which each holds some subset of the data called shards. Sure first off we have better performance.
- Databases can only scale to be so large and as they get bigger performance tends to degrade. With sharding we can get the same performance of having a small database but the amount of data is having a huge database.
- We also get an advantage in terms of availability. If one of our shards go down we still have access to a majority of the data with the other shards. Now can you highlight some of the disadvantages of sharding?
- To me sharding is kind of like having a microservices versus monolith debate. With more shards we get the advantage of the availability and performance but now we have to maintain each one of these shards independently.
- It's also difficult to aggregate data across multiple shards for a single query. Makes sense one more thing I'll add is that if you want to maintain acid compliance across shards it does cost you quite a bit of latency.
- Now imagine I have some database that has authors. In this database we have the authors last name and a unique identifier for every single author. Can you explain how you might turn this into a sharded database?
- Okay given that example with the Postgres database I would break it up into three different shards by author last name. A through ij through rs through z.
- Okay I think this is a decent approach but I'm a little concerned that using a last name to shard will result in uneven partitions and uneven query patterns across these shards.
- Can you think of a different way to do this? Okay you actually bring up a good point. How about instead we go to the hash of the UUID for each author?
- This should be pretty much totally random and our traffic should be evenly distributed pretty well. Sounds a lot better. Thanks for coming in.

---

<a id="q-592" name="q-592"></a>
### Question 592: Makes sense, but why do you have three different databases?

> *Source: [Arjaythedev](https://www.facebook.com/reel/625767247220101/)* · [⬆ Top](#top)

- System Design: Tinder 🔥
- Classic example of how multiple databases can work together to provide different things, ie low latency, analytics, specific query patterns.
- While this CAN be useful, it also introduces a lot of overhead and the potential for data mismatch so be careful.
- For today's software engineering interview, we'd like you to design the back end for something like Tinder.
- Sure, I'm only gonna focus on the matchmaking aspect of Tinder, so we're going to assume we have things like user profiles already in place.
- The matchmaking service is going to be hosted using ECS and we're gonna put that behind an application load balancer to distribute traffic.
- An important part of the user experience is quick swiping and instant matches, so we're going to load all the current swipe and match data into Redis.
- Now, we're also gonna keep a log of old swiping and match data into Postgres, which we can use for analytics and curating the algorithm.
- The last and final database we're going to use is a graph database, which will help us actually craft the relationships between different people on the app.
- Can you go into a little bit more detail about how the graph database is going to be used? Okay, imagine these are all different users of our app. Solid lines represent users that have matched with each other.
- Say we have user A who matches with user B. If user B matches with user C, then we know that user A might like user D and user E. Using a graph database, this is a very quick query.
- We can also do things like quickly finding users to have a lot of matches based on how many edges are leaving the different nodes.
- Feels like a little overkill given we could just count the user's matches in the SQL table. Anyways, what are we going to do when the user actually gets a match? Okay, you bring up a good point.
- In order to enable an event-driven architecture, we'll integrate with Amazon Simple Notification Service here.
- When a user gets a match, we can instantly notify something like the chat service or any service which could push a notification to the user to tell them that they have a new match.

---

<a id="q-593" name="q-593"></a>
### Question 593: You can turn different things like images or text into a vector representation of themselves, but what does...

> *Source: [Arjaythedev](https://www.facebook.com/reel/1218421873369181/)* · [⬆ Top](#top)

**Full Question:** You can turn different things like images or text into a vector representation of themselves, but what does that do?

- Vector Databases Explained
- Vector databases are super cool, and they make operations like similarity search very efficient. Some real world vector databases you can use are Pinecone or PGvector for the postgres Stans out there.
- For today's software engineering interview, we'd like you to explain what a vector database is.
- Certainly, unlike traditional relational databases or other noSQL databases, the purpose of a vector database is explicitly to store vectors. Yeah, that's obvious from the name. What is this actually useful for?
- Certainly, let's take an example where we want to store images in our vector database as vectors. To do this, we have to first convert those images into vectors. This is done using an embedding model.
- Something like Clip from OpenAI will take this and turn it into a list of 100 different numbers which is known as a vector. Now let's say I want to add another image to my database of another cat.
- An embedding model will generate a very similar vector as one of my initial cat because there are a lot of similarities between the two images. Now, certain embedding models like Clip work for both text and images.
- In this case, the text, a gray cat should generate a similar vector to my two pictures of gray cats from before. All right, I get it.
- Well, once you have vector representations of everything, then similarity search becomes a very efficient operation.
- If I want to look up a cat in my image database, I can easily make a search for it and I should get all my cat images right away.
- Some real-world use cases are things like an AI looking up resources that are similar to a user query or something like Google Reverse Image Search.

---

<a id="q-594" name="q-594"></a>
### Question 594: What is POV: big tech design review, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/699173065906080/)* · [⬆ Top](#top)

- The business people love analytics. Unfortunately, you’ve built your system for low latency queries coming from other microservices on the backend and your front end.
- There are plenty of solutions to this, but zeroETL makes a lot of sense in a lot of cases.
- No need to manage a fully ETL pipeline, and your business people get the full querying and dashboarding capabilities of SQL + quicksight. Seems like folks are enjoying this series, I’ll keep it going.
- All right, bro, I'm thinking this should be the architecture for the business side of our food ordering app. I think you're really gonna like it.
- No new database and the business people are just gonna use the same API as we do for our front end. It's great, hold on, bro.
- You're saying you wanna use our DynamoDB table which we built for single low latency queries to run complex ad hoc queries with a bunch of joins.
- This is gonna be both really slow and tank the performance of our database.
- I get what you're saying, man, but then we have to build a whole ETL job and handle all that extraction from Dynamo and move into some other database just to keep the business people happy.
- How about we just enable zero ETL from our DynamoDB table to Amazon Redshift and then our business people can use QuickSight or SQL queries without affecting our database performance at all.
- Dang, I never heard of the zero ETL stuff before.
- You're saying this is really just gonna automatically take changes from Dynamo, put them into Redshift and then our business people can use QuickSight or SQL queries against that Redshift database.
- Yes, bro, that's exactly what I'm saying. It's a super awesome feature. Dude, that is super nice. The business people are gonna love me. I wish they would love me too.

---

<a id="q-595" name="q-595"></a>
### Question 595: Load Balancing: Distribute incoming requests across multiple application instances — How does it work and w...

> *Source: [BlackCask](https://www.facebook.com/reel/1466270195477902/)* · [⬆ Top](#top)

**Full Question:** Load Balancing: Distribute incoming requests across multiple application instances — How does it work and what are the key takeaways?

- 1. Load Balancing: Distribute incoming requests across multiple application instances.
- 2. Caching: Use Redis to serve frequently requested data without hitting the database.
- 3. Message Queue: Use Kafka or RabbitMQ to buffer incoming requests and process them asynchronously.
- 4. Database Optimisation: Introduce indexing, query optimisation and connection pooling.
- 5. Horizontal Scaling: Use read replicas to distribute read traffic and partitioning to handle growing data.
- 6. Rate Limiting: Control incoming traffic to protect downstream services.
- 7. Fault Tolerance: Implement retries with exponential backoff, idempotency and dead-letter queues.
- 8. Monitoring: Track queue lag, database connections, latency and error rates to identify bottlenecks.
- Real-world scenario:
- During a flash sale, thousands of users place orders simultaneously.
- Instead of sending every request directly to the database, the system accepts orders, publishes events to Kafka and processes them reliably through consumers.
- Remember: Don’t simply scale the database. Design the entire system to absorb traffic, process requests reliably and prevent data loss.

---

<a id="q-596" name="q-596"></a>
### Question 596: What is Real-world example, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1862885691703121/)* · [⬆ Top](#top)

- Real-world example: An e-commerce application during a major sale needs to handle thousands of simultaneous users without crashing.
- Remember: The goal is to eliminate single points of failure and maintain performance under heavy traffic.
- 1. Use a Load Balancer to distribute incoming traffic across multiple servers.
- 2. Deploy multiple application instances to handle concurrent requests.
- 3. Use caching (Redis) to reduce repeated database queries.
- 4. Implement database indexing and query optimisation.
- 5. Use horizontal scaling to add more servers when traffic increases.
- 6. Use message queues like Kafka or RabbitMQ for asynchronous processing.
- 7. Implement monitoring and auto-scaling to handle traffic spikes.

---

<a id="q-597" name="q-597"></a>
### Question 597: Answe - Indexes improve SELECT query performance — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/2115515615730325/)* · [⬆ Top](#top)

- 1. More storage: Every index requires additional disk space to store indexed values and pointers to rows.
- 2. Slower INSERT: Whenever a new row is inserted, the database must update the relevant indexes.
- 3. Slower UPDATE: If an indexed column changes, the database must update its index as well.
- 4. Slower DELETE: When a row is deleted, its entries must also be removed from the indexes.
- 5. Maintenance overhead: Too many indexes increase database maintenance, rebuild and optimization overhead.
- 6. Not every column is useful: Columns with very few distinct values (e.g., Gender or Status) may not benefit much from a traditional index, depending on the query and database.

---

<a id="q-598" name="q-598"></a>
### Question 598: Debugging: How do you detect and resolve thread deadlocks in a running Java app?

> *Source: [BlackCask](https://www.facebook.com/reel/2040478169942941/)* · [⬆ Top](#top)

- Detect the deadlock:
- ✅ Take a thread dump when the application is hanging.
- ✅ Check for threads in BLOCKED/WAITING state.
- ✅ Look for a message like “Found one Java-level deadlock” in the thread dump.
- ✅ Identify which locks each thread is holding and waiting for.
- Debug the issue:
- ✅ Follow the thread dump stack trace to find the exact code/method causing the lock.
- ✅ Check why multiple threads are trying to acquire the same locks.
- ✅ Look for a circular dependency:
- Thread A → holds Lock 1 → waits for Lock 2
- Thread B → holds Lock 2 → waits for Lock 1
- Fix the deadlock:
- ✅ Make all threads acquire multiple locks in the same order.
- ✅ Keep synchronized/locked code as small as possible.
- ✅ Avoid unnecessary nested locks.
- ✅ Use tryLock() with a timeout where appropriate.
- Detect → Find lock cycle → Trace code → Fix locking

---

<a id="q-599" name="q-599"></a>
### Question 599: What is ACID - Atomicity, Consistency, Isolation, Durability, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1591323945666534/)* · [⬆ Top](#top)

- ACID - Atomicity, Consistency, Isolation, Durability
- Ensures every database transaction is processed reliably and safely.
- RDBMS - Relational Database Management System
- A database that stores data in tables with relationships between them.
- CAP Theorem - Consistency, Availability, Partition Tolerance
- States that a distributed system can guarantee only two of these three properties at the same time.
- CRUD - Create, Read, Update, Delete
- The four basic operations performed on database records.
- ETL - Extract, Transform, Load
- A process used to move and prepare data from multiple sources into a data warehouse.
- ERD - Entity-Relationship Diagram
- A visual blueprint showing tables, attributes, and relationships in a database.
- CTE- Common Table Expression
- A temporary named result set that makes SQL queries easier to read and maintain.
- OLTP - Online Transaction Processing
- Handles fast, real-time transactions like banking, shopping, or booking systems.
- OLAP - Online Analytical Processing
- Optimized for analyzing large volumes of data for reporting and business insights.
- 🔟 BASE - Basically Available, Soft State, Eventual Consistency
- A consistency model used in NoSQL databases to achieve high availability and scalability.

---

<a id="q-600" name="q-600"></a>
### Question 600: Add the column as nullable with no default value — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1405861641358324/)* · [⬆ Top](#top)

- Step 1: Add the column as nullable with no default value.
- Why? Fast metadata change, no table rewrite.
- Step 2: Deploy application code that supports both the old and new schema.
- Why? Ensures zero downtime during deployment.
- Step 3: Backfill existing data in small batches (e.g., 5K–10K rows).
- Why? Prevents long locks and high database load.
- Step 4: Monitor CPU, locks, and query performance during backfill.
- Why? Avoids impacting live users.
- Step 5: After backfill completes, add NOT NULL or DEFAULT constraint if required.
- Why? Ensures data integrity
- To avoid downtime, I first add the new column as nullable without a default, which is usually an online metadata change. Then I deploy application code that supports both old and new schemas.
- Next, I backfill existing data in small batches to avoid locking and performance issues. Finally, after validation, I enforce any NOT NULL or default constraints.

---

<a id="q-601" name="q-601"></a>
### Question 601: COUNT counts all rows in the table, including rows having NULL values — How does it work and what are the k...

> *Source: [BlackCask](https://www.facebook.com/reel/1065010176196292/)* · [⬆ Top](#top)

**Full Question:** COUNT(*) counts all rows in the table, including rows having NULL values — How does it work and what are the key takeaways?

- COUNT(*) counts all rows in the table, including rows having NULL values.
- COUNT(column_name) counts only non-NULL values of that particular column.
- Use COUNT(*) when you need the total number of records.
- Real Example: Total users registered in the application.
- Use COUNT(column_name) when you need to know how many records have a value in a specific column.
- Real Example: Number of employees who have been assigned a manager.
- Performance Perspective
- In modern databases (MySQL, PostgreSQL, Oracle, SQL Server), there is usually no significant performance difference between COUNT(*) and COUNT(1).
- COUNT(*) is generally preferred because it is more readable and semantically correct.

---

<a id="q-602" name="q-602"></a>
### Question 602: GET has URL length limitations for complex searches — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/2490803914755337/)* · [⬆ Top](#top)

- GET has URL length limitations for complex searches. - 100+ filters.
- GET exposes query parameters in the URL (logs, history, bookmarks).
- POST was being misused for read-only search operations.
- What it solves:
- QUERY provides correct semantics for complex data retrieval.
- Supports request body for large and nested filters.
- Example: Filter by price, brand, rating, location, and availability in one request.
- Clearly indicates a read-only operation (no data modification).
- Improves API readability and maintainability.
- Ideal for advanced search, reporting, and analytics APIs.
- Avoids encoding large JSON objects into the URL.
- Supports complex filtering, sorting, and pagination in a structured way.
- ‘Query’ supports now complex searches, also filtering in query params can be done here now.
- QUERY /products
- “category”: “Electronics”,
- “brand”: [“Apple”, “Samsung”]
- When I walked in the club, everything changed when I walked in the club It was like an army in a wild, you're on my body, I drippin' a door So he says, I heard you're a singer I live in a penthouse, it's on the east side, I can tell what he is

---

<a id="q-603" name="q-603"></a>
### Question 603: Databases: Why is a database query slow on cold cache and fast on subsequent runs?

> *Source: [BlackCask](https://www.facebook.com/reel/987705667364262/)* · [⬆ Top](#top)

- Cold Cache – Data and index pages are not in memory yet, so the DB reads from disk.
- Disk I/O – First query loads data from storage; later queries use faster memory cache.
- Lazy Loading – Database loads metadata, statistics, or indexes only when first accessed.
- Query Warm-up – Execute a sample query during startup.
- Keep-Alive Jobs – Run periodic queries to keep cache warm.
- Prepared Statements – Precompile execution plans.
- Connection Pooling – Reuse DB connections instead of creating new ones.
- Cache Preloading – Load frequently accessed data into memory at startup.

---

<a id="q-604" name="q-604"></a>
### Question 604: What is Horizontal vs Vertical Scaling?

> *Source: [BlackCask](https://www.facebook.com/reel/2080746239141838/)* · [⬆ Top](#top)

- Comment ‘PDF’ and follow to get pdf
- 1. What is Load Balancing?
- 2. What is Horizontal vs Vertical Scaling?
- 3. What is Caching and Why Is It Important?
- 4. What is Database Replication?
- 5. What is Sharding?
- 6. What is CAP Theorem?
- 7. What are ACID and BASE?
- 8. What is Eventual Consistency?
- 9. What is CDN (Content Delivery Network)?
- 10. What is a Message Queue (MQ) and Its Benefits?
- 11. What is Microservices Architecture?
- 12. What is an API Gateway?
- 13. What is Rate Limiting and How to Implement It?
- 14. What is Consistent Hashing?
- 15. What is a Bloom Filter?
- 16. SQL vs NoSQL
- 17. What is Denormalization and When to Use It?
- 18. Pagination vs Cursor-Based Pagination
- 19. What is Service Discovery?
- 20. What is the Circuit Breaker Pattern?
- 21. What is the Bulkhead Pattern?
- 22. What is Retry Logic and Exponential Backoff?
- 23. What is Idempotency?
- 24. What is Event Sourcing?
- 25. What is CQRS (Command Query Responsibility Segregation)?
- 26. What is Heartbeat and Health Check?
- 27. What is Distributed Tracing?
- 28. Logging vs Metrics vs Tracing
- 29. What is Disaster Recovery? Explain RPO and RTO.
- 30. How to Design a Scalable System?

---

<a id="q-605" name="q-605"></a>
### Question 605: TTL Time‐to‐Live : Each story is stored with a timestamp and a 24‐hour expiry flag — How does it work and w...

> *Source: [BlackCask](https://www.facebook.com/reel/2386334878531514/)* · [⬆ Top](#top)

**Full Question:** TTL (Time‐to‐Live): Each story is stored with a timestamp and a 24‐hour expiry flag — How does it work and what are the key takeaways?

- TTL (Time‐to‐Live): Each story is stored with a timestamp and a 24‐hour expiry flag.
- Database + Cache: Stories are saved in a database and often cached for fast retrieval.
- Background Jobs: A scheduled cleanup job (cron/queue workers) removes or marks expired stories.
- Access Control: When a user requests stories, the system filters out anything older than 24 hours.
- Scalability: Distributed systems ensure millions of stories can expire smoothly without downtime.
- Soft vs Hard Delete: Stories may first be hidden (soft delete) before being permanently removed (hard delete) for efficiency.

---

<a id="q-606" name="q-606"></a>
### Question 606: Is the failure random or at specific times?

> *Source: [BlackCask](https://www.facebook.com/reel/1895918964399465/)* · [⬆ Top](#top)

- I would approach this in a systematic way:
- 1. First, I check:
- Does it happen under high load?
- Is it affecting all users or specific ones?
- This helps identify if it’s load-related, network-related, or configuration-related.
- 2. Check application logs
- Look for connection errors like:
- connection refused
- max connections reached
- Identify timestamps and patterns
- 3. Verify database health
- Check if DB is up and reachable
- CPU / memory usage
- active connections
- See if connection limit is exceeded
- 4. Check connection pool configuration
- Common issue in real systems:
- Pool size too small → connections exhausted
- Connections not released properly → leaks
- I would verify:
- max pool size
- idle timeout
- connection leak issues
- 5. Network / infrastructure checks
- Check network latency between app and DB
- Firewall or security group issues
- DNS resolution problems (sometimes intermittent)
- 6. Recent changes / deployments
- Any recent code changes?
- DB config updates?
- Infrastructure changes?
- Intermittent issues often start after changes.
- 7. Reproduce the issue
- Simulate load using tools
- Check if failures occur under stress
- Based on findings:
- Increase connection pool size
- Fix connection leaks in code
- Optimize DB queries
- Add retry mechanism with backoff
- Set up monitoring & alerts
- Short Answer
- I would check logs to identif error patterns, verify database health and connection limits, review connection pool configuration for leaks or exhaustion, analyze network issues, and correlate with recent deployments.
- Then fix the root cause like tuning pool size, resolving leaks, or optimizing queries and add monitoring to prevent recurrence.
- Since it’s intermittent, I would especially suspect connection pool exhaustion or network latency spikes.

---

<a id="q-607" name="q-607"></a>
### Question 607: I gave almost same answer as mentioned below using example of my current project — How does it work and wha...

> *Source: [BlackCask](https://www.facebook.com/reel/3908604799443986/)* · [⬆ Top](#top)

**Full Question:** I gave almost same answer(as mentioned below) using example of my current project — How does it work and what are the key takeaways?

- I gave almost same answer(as mentioned below) using example of my current project, hence got selected, make sure u give examples during ur answer....
- Imagine an e-commerce app like Amazon or Flipkart during a Big Sale.
- Millions of users open the app at the same time to buy products. If the system is slow, we fix it step-by-step.
- First identify where the problem is (Monitoring)
- Check logs and monitoring tools to see which part is slow.
- API response slow
- Database queries slow
- Server CPU high
- Too many requests
- Tools commonly used: monitoring dashboards, logs, APM tools.
- During a sale, users search “iPhone”, and the search API takes 5 seconds instead of 200 ms.
- Scale the servers (Horizontal Scaling)
- Add more servers behind a load balancer so traffic is distributed.
- Instead of 1 server handling 1 million users, we run 10 servers.
- Traffic flow:
- User → Load Balancer → Multiple servers
- This prevents overload.
- If the same data is requested many times, store it in cache.
- On an e-commerce app:
- Product details
- Product images
- Price information
- Instead of hitting the database every time, we fetch it from cache.
- Common cache tools:
- This reduces database load drastically.
- Optimize Database Queries
- Sometimes slow queries cause the issue.
- When users search “Nike shoes”, the query scans the entire database.
- Optimize SQL query
- Use read replicas
- Use CDN for Static Content
- Images and videos should be served from CDN.
- Amazon Web Services CDN
- This reduces load on the main server.
- Use Queue for Heavy Tasks
- Some tasks should run asynchronously.
- Order placed →
- Instead of sending email instantly in same request → push it to queue.
- Apache Kafka
- So the user gets response quickly.
- Short Interview Conclusion
- First I would monitor the system to find the bottleneck.
- This helps the system handle millions of users efficiently.

---

<a id="q-608" name="q-608"></a>
### Question 608: What is Check Query Performance, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1474615647599373/)* · [⬆ Top](#top)

- Check Query Performance
- Use EXPLAIN or EXPLAIN PLAN to see if queries are slow.
- Look for missing indexes, inefficient joins, or large scans.
- Check Database Load
- High CPU, memory, or I/O can slow down data processing.
- Check if multiple heavy jobs or batch processes are running simultaneously.
- Index Optimization
- Ensure important columns used in WHERE/JOIN clauses are indexed.
- Avoid redundant indexes to reduce write overhead.
- Query Optimization
- Rewrite slow queries.
- Avoid SELECT *; fetch only required columns.
- Use batch inserts/updates if bulk operations are happening.
- Check Data Volume and Partitioning
- Large tables may benefit from partitioning or archiving old data.
- Check Transaction Locks
- Long-running transactions can block reads/writes.
- Identify blocked sessions and resolve locks.
- Monitoring & Alerts
- Set up alerts for slow queries.
- Monitor DB performance regularly to prevent future delays.
- 🔹 Strong Interview Line
- First, I identify if the issue is due to slow queries, missing indexes, or high DB load. Then I optimize queries, add proper indexing, check for locks, and monitor performance to ensure timely data loading.

---

<a id="q-609" name="q-609"></a>
### Question 609: “One wrong operator = full data wipe — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/929517289635061/)* · [⬆ Top](#top)

- “One wrong operator = full data wipe. Read your WHERE clause twice.”
- “<> is not your friend in DELETE 😭”
- “Always SELECT before you DELETE.”
- “SQL doesn’t forgive carelessness.”
- “Small mistake. Big consequences.”

---

<a id="q-610" name="q-610"></a>
### Question 610: An index is a data structure used to speed up data retrieval from a table. — 🔍 Why do we use Indexes?

> *Source: [BlackCask](https://www.facebook.com/reel/912902465027456/)* · [⬆ Top](#top)

- Think of it like an index in a book:
- Instead of reading every page, you directly jump to the required page.
- Faster SELECT queries
- Reduces full table scans
- Improves performance on large tables
- Slightly slows down INSERT, UPDATE, DELETE
- Uses extra storage
- 🧠 How does it work internally?
- Most DBs use B-Tree (or B+ Tree)
- Index stores sorted column values + row reference
- DB searches index → jumps to exact row
- When should we create an index?
- Column is used in WHERE, JOIN, ORDER BY.
- Table has large data.
- Column has high selectivity
- 🎯 Interview One-Liner
- “Index improves read performance by avoiding full table scans, but it comes with a trade-off on write operations.”

---

<a id="q-611" name="q-611"></a>
### Question 611: Has this order changed since I last saw it?

> *Source: [BlackCask](https://www.facebook.com/reel/1132396852196730/)* · [⬆ Top](#top)

- Single source of truth (Database)
- Order status is stored in DB (e.g. NEW, ASSIGNED)
- Only one final update is allowed
- Atomic update / transaction
- When a rider clicks Accept, backend runs query
- If rows affected = 1 → success
- If 0 rows → someone else already took it
- Prevents double assignment
- Optimistic locking (very common)
- Order has a version or updated_at
- Backend checks:
- If yes → reject accept request
- Distributed lock (for high scale)
- Use Redis / etcd / ZooKeeper
- Lock key: order_123
- First rider gets the lock
- Others get rejected immediately
- Event-driven confirmation
- Once assigned:
- Order service emits event
- All other riders’ apps receive update
- Accept button disappears
- Idempotency & retry safety
- Multiple clicks / network retries won’t create duplicates
- Same request = same result
- One-line interview answer
- “The backend uses atomic database updates or locking so that only one rider can successfully change the order from NEW to ASSIGNED.”
- Non tech version:
- “Even if two riders click Accept at the same time, the system allows only the first one to lock the order. The second request fails.

---

<a id="q-612" name="q-612"></a>
### Question 612: SQL looks like it runs top-to-bottom, but the database has its own execution order — How does it work and w...

> *Source: [BlackCask](https://www.facebook.com/reel/1604224014198226/)* · [⬆ Top](#top)

**Full Question:** SQL looks like it runs top-to-bottom, but the database has its own execution order — How does it work and what are the key takeaways?

- SQL looks like it runs top-to-bottom, but the database has its own execution order.
- Logical execution order of an SQL SELECT query
- Identify the tables
- Apply JOINs and ON conditions
- Build the working dataset
- Filter rows (row-level filtering)
- Aggregate functions are not allowed here
- Group rows for aggregation
- Filter groups (aggregate-level filtering)
- Pick columns
- Compute expressions & aggregates
- Aliases are created here
- 6) DISTINCT (if used)
- Remove duplicate rows
- Sort the result
- Can use column aliases
- 8) LIMIT / OFFSET (or TOP, FETCH)
- Restrict number of rows returned
- Easy way to remember
- From Where Group Having Select Distinct Order Limit

---

<a id="q-613" name="q-613"></a>
### Question 613: What is Frontend protection, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1471214204794489/)* · [⬆ Top](#top)

- Frontend protection
- Disable Pay button immediately after first click
- Show loader / “Processing payment...”
- Prevents most accidental double clicks
- Backend idempotency (MOST IMPORTANT)
- Use an Idempotency Key (unique request ID)
- Backend checks:
- If key already processed → return same response
- If new → process payment
- Guarantees only one transaction, even with retries
- Database constraint
- Unique transaction/order ID
- Enforce unique index in DB
- Final safety net
- Payment gateway support
- Most gateways support idempotent requests
- Same order ID → charged only once
- Frontend prevents mistake
- Backend prevents disaster

---

<a id="q-614" name="q-614"></a>
### Question 614: It checks whether you engineer for predictable traffic — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/3950630695081675/)* · [⬆ Top](#top)

- It checks whether you engineer for predictable traffic, not just throw autoscaling at every problem.
- If your system slows down or crashes every day at 9 AM, here’s what actually stabilizes it 👇
- 1) Prepare capacity before traffic hits Autoscaling reacts after load increases. For known peak times, servers should already be running.
- 2 Warm up caches ahead of peak hours Cold caches force every request to hit the database. Under heavy load, that’s an instant bottleneck.
- 3 Shift heavy background jobs out of peak windows Batch jobs competing with users is a silent killer. Peak hours should serve real users only.
- 4) Control request bursts with rate limiting Every request isn’t equally important. Throttle noisy clients so critical traffic survives.
- 5) Apply backpressure to protect downstream services If a dependency is slowing down, stop flooding it.
- Fail fast > cascading failures.
- Final takeaway: Traffic doesn’t kill systems. Lack of preparation does.
- SystemDesign, BackendDev, SoftwareEngineering, TechExplained, Interviews

---

<a id="q-615" name="q-615"></a>
### Question 615: What is the difference between Partitioning vs Sharding vs Replication, and when should you use each?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1112367351644287/)* · [⬆ Top](#top)

- Partitioning vs Sharding vs Replication. Same data problem, three different fixes 👇
- Partitioning: split a big table into smaller pieces (by range, hash or list), usually inside ONE database server. Faster queries, easier maintenance.
- Sharding: partitioning spread across MULTIPLE machines. Each shard holds a slice of the data. Solves storage + write scale.
- Replication: COPY the same data to multiple nodes. Solves availability, read scale and fault tolerance.
- Memory trick:
- Partition / Shard = split data
- Replication = copy data
- Real systems use all three: shard the data, then replicate each shard (leader + followers).
- Pick the shard key carefully, or one hot shard becomes your bottleneck.

---

<a id="q-616" name="q-616"></a>
### Question 616: It's not the network. It's trust + ledgers. — So what's slow?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2045712126106420/)* · [⬆ Top](#top)

- Internal transfer: 2 seconds. International: 2 days. Same internet. So what's slow? 👇
- Internal: one bank, one ledger. Debit + credit happen in a single ACID transaction. Done.
- International: no shared ledger. Every bank has its own, so money moves through correspondent banks (nostro/vostro accounts), one hop at a time.
- SWIFT only sends messages. It doesn't move money. Settlement happens separately.
- Every hop adds compliance checks (AML, sanctions), FX conversion, cut-off times, time zones and reconciliation.
- Many of these systems still run in batches, not 24/7.
- How it's improving: SWIFT gpi tracking, local instant rails (UPI, SEPA Instant), pre-funded local accounts (Wise-style), ISO 20022, CBDCs.

---

<a id="q-617" name="q-617"></a>
### Question 617: Zero rows updated?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2353760075427262/)* · [⬆ Top](#top)

- Two users click "Book Now" on the same dates at the same instant. Only one can win. Here's how 👇
- DB is the source of truth. A unique constraint on (listing_id, date) makes the database itself reject the second insert. Race condition solved at the lowest level.
- Atomic check + update in one transaction: UPDATE ... WHERE status = 'AVAILABLE'. Zero rows updated? You lost the race.
- Optimistic locking: a version column on the row. If the version changed, the write fails and retries.
- Temporary hold: Redis lock (SET NX + TTL) reserves the dates for ~10 mins while the user pays. Hold expires? Dates are released.
- Idempotency key so a double click or retry never creates two bookings.
- Loser gets a clear message: "Dates no longer available."

---

<a id="q-618" name="q-618"></a>
### Question 618: NoSQL isn't simply "faster". It's faster at some jobs and a worse fit for others — How does it work and wha...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1972781130349496/)* · [⬆ Top](#top)

**Full Question:** NoSQL isn't simply "faster". It's faster at some jobs and a worse fit for others — How does it work and what are the key takeaways?

- Banks pick SQL for correctness, not speed:
- ACID transactions: a transfer debits one account and credits another, or neither happens.
- Strong consistency: after a write, every read sees it. A balance can't be "eventually" right.
- Constraints and joins: the database itself blocks bad data (orphan rows, duplicate IDs).
- Flexible queries: auditors ask new questions every year. SQL answers them without redesigning the data.
- Maturity: decades of tooling, audits and backups.
- Where NoSQL wins: huge scale, simple key lookups, flexible schemas.
- Interview answer: choose the database for the workload, not the hype.

---

<a id="q-619" name="q-619"></a>
### Question 619: Fix it in this order: — Millions of reads on one database?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4680555378849534/)* · [⬆ Top](#top)

- Millions of reads on one database? A bigger server is not the first answer. 🔥
- Find the heavy reads: slow query log + EXPLAIN. Add the right index, remove N+1 queries.
- Cache hot data in Redis with a TTL. Most reads never reach the database.
- Add read replicas: writes go to the primary, reads go to replicas. Replication lag means a replica can be slightly stale.
- Use connection pooling so thousands of clients don't open thousands of connections.
- Precompute shared results and serve static data from a CDN.
- Shard only when the data no longer fits on one machine.
- Interview answer: reduce the reads first, then spread what's left.

---

<a id="q-620" name="q-620"></a>
### Question 620: Slow search? Adding an index is only the first half of the answer — How does it work and what are the key t...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1426189763035797/)* · [⬆ Top](#top)

**Full Question:** Slow search? Adding an index is only the first half of the answer — How does it work and what are the key takeaways?

- Don't guess. Fix it in this order:
- Measure: EXPLAIN ANALYZE shows where the 1000 ms goes.
- Basics: right composite index, select only needed columns, keyset pagination instead of big OFFSET.
- Move search to Elasticsearch: its inverted index finds matches without scanning millions of rows.
- Rank inside Elasticsearch and return only the top results, not thousands of rows.
- Update the index asynchronously, so DB writes stay fast.
- Cache popular searches in Redis.
- Precompute trending and best sellers.
- Partition big catalogs by category or region.
- Interview answer: measure first, then fix the slowest step.

---

<a id="q-621" name="q-621"></a>
### Question 621: Next greater element to the right, in O n — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1490590546464260/)* · [⬆ Top](#top)

- Next greater element to the right, in O(n). Two loops = O(n2): worst case about 5 billion steps for n = 105 🤔
- Monotonic stack: keep indexes still WAITING for a greater element. A bigger number arrives → pop them and give the answer.
- [2,1,2,4,3] → [4,2,4,-1,-1] ✅
- int[] ans = new int[n];
- Arrays.fill(ans, -1);
- Deque<Integer> st = new ArrayDeque<>();
- for (int i = 0; i < n; i++) {
- while (!st.isEmpty() && nums[i] > nums[st.peek()])
- ans[st.pop()] = nums[i];
- 🎯 Catch: duplicates. Pop only when STRICTLY greater (>), not >=. [2,2,3] → [3,3,-1]
- Each index is pushed once and popped once → O(n)
- ⏱ Time O(n) | Space O(n)

---

<a id="q-622" name="q-622"></a>
### Question 622: Longest subarray with sum 0 in O n — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1826811685406970/)* · [⬆ Top](#top)

- Longest subarray with sum 0 in O(n). Brute force checks every subarray: O(n2). 🤔
- Prefix sum idea: if the running sum is the same at two indexes, the elements between them add up to 0.
- Prefix sums: 9, 6, 9, 8, 14, 9
- 9 at index 0 and 5 → length 5 ✅
- Store the FIRST index of each sum in a HashMap:
- Map<Integer,Integer> first = new HashMap<>();
- first.put(0, -1);
- int sum = 0, best = 0;
- for (int i = 0; i < n; i++) {
- if (first.containsKey(sum))
- best = Math.max(best, i - first.get(sum));
- else first.put(sum, i);
- 🎯 Catches: put(0,-1) covers subarrays from index 0. Never overwrite the first index.
- ⏱ Time O(n) | Space O(n)

---

<a id="q-623" name="q-623"></a>
### Question 623: What is No primary key. Duplicate rows, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1614207763533666/)* · [⬆ Top](#top)

- No primary key. Duplicate rows. Delete exactly ONE copy. How? 🤔
- 💥 Problem: WHERE matches by values. Identical rows have identical values, so DELETE hits ALL copies.
- Fix: target one physical row.
- DELETE FROM t WHERE ctid = (
- SELECT ctid FROM t
- WHERE name='Ashish' LIMIT 1);
- SQL Server: DELETE TOP (1) FROM t WHERE ...;
- Oracle: delete the MIN(ROWID) match
- ⚠️ Run it in a transaction and check the row count (must be 1)
- 🎯 Real fix: add a primary key so this never happens again.

---

<a id="q-624" name="q-624"></a>
### Question 624: 50 people edit one Google Doc at once — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2908866262808735/)* · [⬆ Top](#top)

- 50 people edit one Google Doc at once. Nobody overwrites anyone. How? 🤔
- 💥 Trick: don't send the whole document. Send small operations (insert / delete).
- A: insert "X" at 0
- B: delete index 2 ("T")
- Naive result: "XCT" ❌ (A shifted everything)
- Operational Transformation (OT):
- Server puts operations in ONE agreed order
- Each op is adjusted against the ones before it. B's delete becomes index 3
- Everyone converges: "XCA" ✅
- ⚙️ Load: one server owns each doc session, live WebSocket, tiny ops, op log + snapshots
- 🔁 Alternative: CRDTs (merge rules built into the data)
- ⚠️ General approach, not Google's exact internals.

---

<a id="q-625" name="q-625"></a>
### Question 625: How does Paytm/PhonePe guarantee you're charged only ONCE?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4465952540399301/)* · [⬆ Top](#top)

- You click "Pay" — the app looks frozen — you click AGAIN. How does Paytm/PhonePe guarantee you're charged only ONCE? ⚡
- Naive: Every request that reaches the server gets processed as a new transaction → double-click or network retry = double charge
- Optimal: Idempotency Keys — the server remembers which exact transaction it already handled
- How it works:
- When you tap "Pay", the APP (client) generates a unique Idempotency Key for THIS transaction attempt — e.g., a UUID — and attaches it to the payment request.
- If the app retries (due to a timeout, no response, or you tapping again before getting a response), it sends the EXACT SAME key again — not a new one.
- The server checks: "Have I already processed a request with this idempotency key?"
- → If NO: process the payment normally, deduct the money, and store the result against this key
- → If YES: do NOT process it again — just return the SAME result/response that was returned the first time
- This check-and-store step must be ATOMIC (a single database operation), so that even if two retries arrive at nearly the same instant, only ONE of them actually processes the payment — exactly the same atomic "compare-and-swap" idea used to prevent double-booking in ticket systems.
- Tap 1 → key: "txn_8f2a1c" → not seen before → deduct ₹500, store result → SUCCESS
- Tap 2 (accidental double-click, same transaction) → key: "txn_8f2a1c" (same key, re-sent by the app) → ALREADY SEEN → return the SAME success response, no second deduction
- Key principle: the client controls WHEN to retry, but the server controls whether the retry actually does anything — by using the idempotency key as a unique fingerprint for "this specific transaction attempt," not for "this specific click."
- 📸 instagram.com/codenexuswithashish

---

<a id="q-626" name="q-626"></a>
### Question 626: Every element in an array lives at a specific memory address, calculated using this formula: — Why do array...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2007104879948247/)* · [⬆ Top](#top)

**Full Question:** Every element in an array lives at a specific memory address, calculated using this formula: — Why do arrays start at 0, not 1?

- "Why do arrays start at 0, not 1?" 30-second answer: it's not convention — it's the MATH of memory addresses ⚡
- element_address = base_address + (index × size_of_each_element)
- Where base_address is the memory address of the FIRST element in the array.
- With 0-based indexing:
- For the FIRST element (index 0):
- address = base_address + (0 × size) = base_address
- The first element's address IS the base address — no extra math needed, index 0 directly means "no offset from the start."
- With 1-based indexing (hypothetically):
- For the FIRST element (index 1):
- address = base_address + (1 × size) — this is WRONG, it points PAST the first element
- You'd need an extra subtraction every single time: address = base_address + ((index - 1) × size)
- That's one extra operation on EVERY array access, for the entire lifetime of the program.
- Why this matters for performance:
- Arrays are accessed constantly, in tight loops, often millions of times.
- Avoiding one subtraction per access, multiplied across billions of accesses over a program's lifetime, is a real, measurable performance win — not just elegance.
- Why Java specifically:
- Java's array indexing directly inherited this from C, which chose 0-based indexing for exactly this pointer arithmetic reason in the 1970s, when every CPU cycle mattered on much slower hardware.
- Java kept it both for performance and for familiarity to C/C++ developers.
- Key principle: 0-based indexing isn't a stylistic choice — it's the index value that makes "address = base + index × size" true with zero extra arithmetic.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-627" name="q-627"></a>
### Question 627: Auto-increment or UUID - which do you use?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1380095377619609/)* · [⬆ Top](#top)

- Both generate unique IDs. But one quietly slows your
- database as it grows. Here’s why 👇
- AUTO-INCREMENT (1, 2, 3...)
- New rows are added in ORDER, right next to each other.
- The database index stays tight and sequential.
- ✅ Fast inserts ✅ Small index
- 🎲 RANDOM UUID (a1f4-9c...)
- New IDs are random, so rows get inserted ALL OVER the index.
- The database constantly reorganizes pages (page splits).
- ❌ Slower inserts ❌ Bloated index at scale
- ⚖️ THE TRADE-OFF
- Auto-increment: fast, but predictable and easy to guess.
- UUID: unguessable and great for distributed systems,
- but heavier on the database.
- THE MODERN FIX — UUIDv7
- Time-ordered UUIDs combine BOTH benefits:
- unique + unguessable + sequential inserts.
- 🧠 The key insight: randomness is great for security
- but terrible for database index performance.
- Auto-increment or UUID - which do you use? Comment 👇
- systemdesign database backend softwareengineer techreels
- coding codinglife tech uuid postgresql interview growth career

---

<a id="q-628" name="q-628"></a>
### Question 628: The rows are gone — but the DISK SPACE they occupied is still reserved by the database file. Here's why: — ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1405495034880971/)* · [⬆ Top](#top)

**Full Question:** The rows are gone — but the DISK SPACE they occupied is still reserved by the database file. Here's why: — Where did the space go?

- Delete 1 million rows. Database file size doesn't shrink. Where did the space go? ⚡
- DELETE marks space as reusable, not "returned"
- When you delete a row, the database marks that row's space inside its data pages as free/reusable — available for FUTURE inserts.
- It does NOT shrink the actual file on disk, because rewriting the whole file on every delete would be incredibly slow.
- MVCC databases (like PostgreSQL) keep "dead tuples"
- In MVCC systems, a DELETE doesn't even remove the row immediately — it marks the old row version as invisible to new transactions but keeps it on disk until a cleanup process (VACUUM) removes it.
- Until VACUUM runs, that space isn't even marked reusable yet.
- Indexes don't shrink either
- B-tree indexes on the deleted rows also leave gaps — deleted keys create empty/half-empty index pages that aren't automatically compacted.
- Internal fragmentation
- Over time, this creates fragmentation: your table's file is full of scattered free gaps mixed with live data — technically "empty" space, but still occupied by the file, and not returned to the OS as free disk space.
- So where's the "freed" space?
- It's sitting INSIDE your database's data file as reusable internal space — ready to be filled by your NEXT inserts, but invisible to `df -h` or your OS's free-space count.
- The fix — reclaiming it for real:
- → PostgreSQL: VACUUM FULL (rewrites the table into a new, compact file, then swaps it in — but takes an exclusive lock)
- → MySQL/InnoDB: OPTIMIZE TABLE (rebuilds the table and its indexes, physically shrinking the file)
- → Regular VACUUM (Postgres) / autovacuum keeps things reusable internally but does NOT shrink file size
- 📸 instagram.com/codenexuswithashish

---

<a id="q-629" name="q-629"></a>
### Question 629: How does exactly ONE person get it?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1101651422600547/)* · [⬆ Top](#top)

- Lakhs of people click "Book Now" for the SAME seat at the SAME second on IRCTC. How does exactly ONE person get it? ⚡
- Naive: Check if seat is available, then book it → race condition: two requests can both see "available" at the same instant and both book it
- Optimal: Database-level locking + atomic operations, so only ONE request can ever succeed
- How it works:
- Pessimistic Locking (Row-Level Lock)
- When a request tries to book a seat, it acquires a LOCK on that seat's row in the database. Every other request for the same seat must WAIT until the lock is released.
- Only one request can hold the lock at a time — guaranteeing no double-booking.
- Atomic "Compare-and-Swap" Update
- Instead of "check, then update" as two separate steps, use a single atomic database operation like:
- UPDATE seats SET status='booked' WHERE seat_id=101 AND status='available'
- If two requests fire this at the same time, the database guarantees only ONE update actually succeeds (affects 1 row) — the other gets 0 rows affected, meaning "too late, already booked."
- Queue-Based Serialization (how IRCTC handles the THUNDERING HERD at 10 AM)
- Millions of requests don't hit the database directly.
- They're placed into a queue/virtual waiting room first, then processed in order — turning a chaotic race into an orderly line, protecting the database from being crushed by millions of simultaneous writes.
- Key principle: whichever approach is used, the DATABASE must guarantee atomicity — the "check and book" step must happen as ONE indivisible operation, never two separate steps that can be interleaved.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-630" name="q-630"></a>
### Question 630: "NoSQL scales better, so it must be faster" — this is one of the most repeated myths in system design inter...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2821006264940373/)* · [⬆ Top](#top)

**Full Question:** "NoSQL scales better, so it must be faster" — this is one of the most repeated myths in system design interviews. The truth depends entirely on your data and access patterns. — 💾 Is NoSQL Always Faster Than SQL?

- 💾 Is NoSQL Always Faster Than SQL? Not Even Close
- 🔴 The Common Assumption
- "NoSQL = built for scale = automatically faster than SQL."
- True in specific scenarios — false as a general rule.
- When NoSQL Actually Wins
- Data has NO fixed schema or changes frequently (e.g., user-generated content with varying fields)
- You need to scale WRITES horizontally across many nodes (e.g., IoT sensor data, logs)
- Data access is simple key-value lookups — no complex joins needed
- You're okay trading strong consistency for availability (eventual consistency is acceptable)
- When SQL Actually Wins
- Complex Relationships & Joins
- If your data has many relationships (orders → users → products → payments), SQL with proper indexing handles JOINs far more efficiently than manually stitching data across NoSQL collections.
- Strong Consistency Requirements
- Banking, inventory, financial transactions — SQL's ACID guarantees prevent data corruption that NoSQL's eventual consistency can allow.
- Well-Indexed, Structured Queries
- A properly indexed SQL table can outperform NoSQL for range queries, aggregations, and filtered searches — NoSQL often requires denormalization or multiple queries to achieve the same result.
- Smaller to Medium Datasets
- For most applications (not FAANG-scale), a single well-tuned SQL database easily handles the load — NoSQL's distributed complexity adds overhead with zero benefit.
- The Real Lesson
- "Faster" depends on the QUERY PATTERN, not the database type.
- NoSQL is optimized for scale and flexibility, not raw speed.
- SQL is optimized for consistency and relational integrity, not "modern-ness."
- Choosing between them should be based on your DATA MODEL and CONSISTENCY needs — not trends.
- Why This Matters in Interviews
- Interviewers want to see you evaluate trade-offs, not just pick the "trendy" choice
- Saying "NoSQL because it's faster" without justification is a red flag 🎯
- Senior engineers ask: "What are my query patterns, relationships, and consistency needs?" first
- Then comment 'SQL' and we'll send you a complete SQL vs NoSQL decision framework 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-631" name="q-631"></a>
### Question 631: A loop that runs n/2 times can only touch n/2 elements — how do you print all n?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1727661588342831/)* · [⬆ Top](#top)

- 🔁 Print All Elements — Loop Runs Only Half the Length
- Array = [1, 2, 3, 4, 5]. Print every element in order, but the loop must execute only ⌈n/2⌉ times, not n times.
- 🔴 The Confusion
- The trick isn't about touching fewer elements — it's about processing TWO elements PER iteration.
- Instead of printing 1 element per loop iteration, print 2 elements per iteration — one from the front half, one from the back half — using a single index that walks from both ends toward the middle...
- but wait, that changes order.
- Since we need elements printed IN SEQUENCE (1,2,3,4,5 — not reordered), the real trick is:
- Use index i and print arr[i] AND arr[i+1] in the SAME iteration, then jump i by 2 each time.
- Loop with i starting at 0, incrementing by 2 each time, running only n/2 (rounded up) times.
- In each iteration:
- If arr[i+1] exists (bounds check), print that too
- This way, 2 elements are printed per loop cycle — cutting total iterations in half while preserving order.
- Walkthrough with [1, 2, 3, 4, 5]
- n = 5, loop runs ⌈5/2⌉ = 3 times
- Iteration 1: i=0 → print arr[0]=1, print arr[1]=2
- Iteration 2: i=2 → print arr[2]=3, print arr[3]=4
- Iteration 3: i=4 → print arr[4]=5, (arr[5] doesn't exist → skip)
- Output: 1 2 3 4 5 ✅
- Loop ran only 3 times for a 5-element array 🎯
- Why This Works
- Time Complexity → still O(n) overall (same total work, just restructured)
- Loop iteration count → reduced to ⌈n/2⌉ ✅
- No extra space needed → O(1) space ✅
- Odd-length array → last iteration only prints 1 element (bounds check prevents out-of-range access) ✅
- Even-length array → clean pairs every iteration, no edge handling needed ✅
- Empty array → loop doesn't execute at all ✅
- ⚠️ This question isn't testing DSA knowledge — it's testing whether you can think OUTSIDE fixed patterns like "1 iteration = 1 element" 🎯
- 💬 Comment 'CODE' below 👇
- We'll send you the complete code 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-632" name="q-632"></a>
### Question 632: How do you find the 2nd Highest Salary — Millions of Records?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1382748377294177/)* · [⬆ Top](#top)

- Employee table with millions of rows. Find the second highest salary — efficiently, and correctly even with duplicate salaries.
- 🔴 Approach 1 — Naive (Nested MAX)
- Find the maximum salary first, then find the maximum salary that is less than that value.
- Works only for "2nd highest" specifically ❌
- Doesn't generalize to Nth highest
- Multiple full table scans on large data 💀
- 🟡 Approach 2 — ORDER BY + LIMIT/OFFSET
- Sort all salaries in descending order, skip the first one, and pick the next.
- Simple and works well for small-medium tables ✅
- Problem: duplicate salaries get skipped incorrectly — if top 2 salaries are equal, you won't get the true "2nd distinct" salary ❌
- Also requires a full sort — expensive without an index on salary 💀
- Approach 3 — DENSE_RANK() (Best for scale)
- Rank all salaries in descending order using DENSE_RANK, where equal salaries get the SAME rank and the next distinct salary gets the next rank (no gaps).
- Pick the salary where rank = 2.
- Handles duplicate salaries correctly ✅
- Single-pass ranking after sort — much faster on millions of rows ✅
- Easily extendable to "Nth highest" — just change rank = N ✅
- Why DENSE_RANK wins at scale
- ROW_NUMBER() → breaks ties, gives wrong result with duplicates ❌
- RANK() → leaves gaps in ranking, wrong for "Nth distinct" ❌
- DENSE_RANK() → correct ranking even with duplicates ✅
- Add an INDEX on the salary column — without it, even DENSE_RANK triggers a full table sort every time 🎯
- Edge Cases to Mention
- Only 1 distinct salary → return NULL, not error ✅
- All salaries same → 2nd highest doesn't exist → NULL ✅
- NULL values in salary column → filter with WHERE salary IS NOT NULL ✅
- ⚠️ Interviewers want to see you think about scale + duplicates + index — not just a working query 🎯
- 💬 Comment 'CODE' below 👇
- We'll send you the complete query for all 3 approaches 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-633" name="q-633"></a>
### Question 633: String = "ABCABCBB" 📊 — char already in window?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1519375363278894/)* · [⬆ Top](#top)

- String = "ABCABCBB" 📊
- Only uppercase letters A-Z
- Length N up to 105
- Find longest substring
- without repeating characters
- O(n) time ⚡ O(1) space 🤯
- 🔴 Brute Force O(n3)
- Check every substring
- Verify all chars unique
- Not acceptable ❌
- Optimized — Sliding Window
- + Fixed Array of size 26
- Only 26 uppercase letters ✅
- Array of size 26 tracks
- last seen index of each char
- Space = O(26) = O(1) 🎯
- left=0 right=0
- freq[26] = all -1
- Move right pointer →
- Move left to max(left,
- Update last seen index
- Track max window size 🎯
- "ABCABCBB" left=0
- r=0 A: freq[A]=0 len=1 max=1
- r=1 B: freq[B]=1 len=2 max=2
- r=2 C: freq[C]=2 len=3 max=3
- r=3 A: freq[A]=0 seen!
- left=max(0,0+1)=1
- freq[A]=3 len=3 max=3
- r=4 B: freq[B]=1 seen!
- left=max(1,1+1)=2
- freq[B]=4 len=3 max=3
- r=5 C: freq[C]=2 seen!
- left=max(2,2+1)=3
- freq[C]=5 len=3 max=3
- r=6 B: freq[B]=4 seen!
- left=max(3,4+1)=5
- freq[B]=6 len=2 max=3
- r=7 B: freq[B]=6 seen!
- left=max(5,6+1)=7
- freq[B]=7 len=1 max=3
- Answer = 3 ✅ "ABC" 🎯
- Time O(n3) Space O(1)
- HashMap approach
- Time O(n) Space O(n) 💀
- Array size always 26 🎯
- Empty string → 0 ✅
- All same chars "AAAA" → 1 ✅
- All unique "ABCD" → n ✅
- Single char → 1 ✅
- ⚠️ left pointer moves to
- max(left, last_seen+1)
- NOT just last_seen+1
- Prevents moving backwards 🎯
- 💬 Comment 'CODE' below 👇
- 📸 instagram.com/codenexuswithashish

---

<a id="q-634" name="q-634"></a>
### Question 634: String = "AABCCDDEE" 📊 — First non repeating char = ?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1687152592968306/)* · [⬆ Top](#top)

- O(n) time ⚡ O(1) space 🤯
- Here's complete approach 👇
- 🔴 Brute Force — O(n2)
- Check every char against
- all others. Too slow ❌
- 🔴 HashMap — O(n) space
- Count frequencies.
- Space O(n) 💀 Not acceptable ❌
- Optimized — Fixed Array
- Only 26 letters in alphabet ✅
- Use array of size 26
- as frequency counter 🧠
- Space = O(26) = O(1) ✅
- index 0 = 'a' count
- index 1 = 'b' count
- index 2 = 'c' count
- ...fixed size always ✅
- Step 1️⃣ First Pass
- Count frequency of
- each character 👇
- freq['A'-'A'] = freq[0]
- Store count at index
- Step 2️⃣ Second Pass
- Scan string left to right
- First char with freq = 1
- First Pass → freq array 👇
- String = "AABBCC"
- All frequencies = 2 ❌
- No non repeating char
- Return -1 or null ✅
- Time → O(n2) Space → O(1)
- Time → O(n) Space → O(n)
- Two passes = O(n)+O(n) = O(n)
- Array size always 26
- Never grows with input 🎯
- All repeating → return -1
- Single char → that char ✅
- First char unique →
- return first char ✅
- Last char unique →
- still found in second pass ✅
- Always mention edge cases 🎯

---

<a id="q-635" name="q-635"></a>
### Question 635: DELETE vs TRUNCATE 🗑️ — Which to Use When?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1030247396275106/)* · [⬆ Top](#top)

- Both remove data
- But very different internally
- Here's the complete answer 👇
- Data Manipulation Language
- Row by row deletion 🐢
- Each row individually removed
- Logged in transaction log 📝
- Each deletion recorded
- WHERE clause supported ✅
- Delete specific rows only
- DELETE FROM users
- WHERE age > 30 ✅
- Can be ROLLED BACK ✅
- Inside a transaction
- ROLLBACK → data back ✅
- Triggers FIRE 🔥
- ON DELETE trigger executes
- for every deleted row
- Slow on large tables 💀
- 1 million rows = 1M operations
- Data Definition Language
- Removes ALL rows at once ⚡
- Deallocates data pages
- Not row by row
- No WHERE clause ❌
- Cannot filter rows
- All or nothing 🔴
- Rollback behaviour 👇
- MySQL → cannot rollback 💀
- PostgreSQL → can rollback ✅
- (inside transaction)
- SQL Server → can rollback ✅
- Triggers do NOT fire ❌
- ON DELETE trigger skipped
- Resets AUTO_INCREMENT ✅
- Identity counter reset to 1
- DELETE does NOT reset it ❌
- Extremely fast ⚡
- Just deallocates pages
- 1 million rows = same speed
- Head to Head
- Feature · DELETE · TRUNCATE
- Command → DML · DDL
- Rollback → ✅ · Depends on DB
- Speed → Slow · Fast ⚡
- Logs → Row by row · Minimal
- Auto ID reset → ❌ · ✅
- Delete specific rows →
- DELETE with WHERE ✅
- Clear entire table fast →
- Need rollback safety →
- DELETE in transaction ✅
- Production data cleanup →
- Always DELETE with WHERE 🎯
- Never TRUNCATE in prod 💀
- DELETE · TRUNCATE · DML · DDL ·
- Transaction · Rollback · Triggers ·
- AUTO_INCREMENT · Data Pages ·
- Transaction Log · WHERE clause ·
- MySQL · PostgreSQL · SQL Server

---

<a id="q-636" name="q-636"></a>
### Question 636: DELETE FROM users — Transaction not committed?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1346007427704940/)* · [⬆ Top](#top)

- No WHERE clause 💀
- Production DB. All data gone.
- This is a production incident 🚨
- Here's the 6 step recovery 👇
- 🚨 Step 1 — Contain
- Stop all DB writes ✅
- Maintenance mode ON ✅
- Revoke DB access ✅
- Notify DBA + SRE + team ✅
- Goal → prevent more data loss
- 🔍 Step 2 — Easy Recovery First
- → ROLLBACK instantly ✅
- Auto-commit ON?
- → move to next steps
- Always check simplest
- option first 🎯
- 🔁 Step 3 — Read Replica
- Stop replication NOW ✅
- DELETE not propagated yet?
- → promote replica to primary ✅
- Fastest recovery option 🎯
- 💾 Step 4 — Recover Data
- Option 1 → PITR ⭐
- Restore DB to moment
- BEFORE the DELETE ⏰
- Needs MySQL binlogs
- or PostgreSQL WAL ✅
- Option 2 → Latest Backup
- Restore to new DB 💾
- Replay transaction logs
- to minimise data loss ✅
- 🧠 Step 5 — Last Resort
- No backup? No logs? 💀
- Rebuild from 👇
- Kafka event streams ✅
- Search indexes ✅
- Analytics warehouse ✅
- May need manual reconciliation
- Step 6 — Validate Before Live
- Check row counts ✅
- Verify foreign keys ✅
- Run health checks ✅
- Validate business data ✅
- Recovery not complete
- until data verified 🎯
- Enable PITR on all prod DBs ✅
- Maintain read replicas ✅
- Use soft deletes ✅
- RBAC → restrict prod access ✅
- Block DELETE without WHERE ✅
- Require approvals for
- production changes ✅
- 💬 Comment 'PDF' below 👇
- I'll DM complete recovery plan 📩
- 📸 instagram.com/codenexuswithashis

---

<a id="q-637" name="q-637"></a>
### Question 637: Instagram had 13 engineers 👨‍ — The fix they built?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/977112298438979/)* · [⬆ Top](#top)

- 100 million users. 400M photos daily 📸
- 1 database handling EVERYTHING.
- Then one viral post hit 💥
- 2 million photos in 1 hour.
- CPU → 100%. Response time → 30 seconds.
- Platform was dying in real time 💀
- 13 engineers stayed up that night.
- The fix they built? Database Sharding 👇
- WHAT IS SHARDING?
- Sharding = splitting 1 big database
- into smaller pieces called Shards.
- Each shard holds a portion of data.
- Each shard runs on its own server.
- Simple analogy 👇
- 1 librarian managing 10 crore books 😵
- 100 librarians, each managing 10 lakh books ✅
- That's sharding.
- WITHOUT vs WITH SHARDING
- Without Sharding:
- 1 DB stores all data
- 1 server handles all queries
- More users = slower queries
- CPU hits 100% = platform dies
- Single point of failure 💀
- With Sharding:
- Data split across multiple DBs
- Each server handles less load
- Add more shards = more scale
- 1 shard fails = rest still work
- Instagram scaled to billions ⚡
- HOW SHARDING WORKS
- Step 1️⃣ — Pick a Shard Key
- The column used to split data.
- Instagram used → User ID
- Twitter used → Tweet ID
- WhatsApp used → Phone Number
- Step 2️⃣ — Distribute Data
- User ID 1–1M → Shard 1
- User ID 1M–2M → Shard 2
- User ID 2M–3M → Shard 3
- Step 3️⃣ — Route the Query
- User 450K sends a request.
- System knows → go to Shard 1.
- Direct hit. No scanning all DBs.
- Step 4️⃣ — Scale Horizontally
- Traffic doubled? Add a new shard.
- No downtime. No single server overload.
- SHARDING STRATEGIES
- 🔹 Range Based Sharding
- Split by value range.
- User 1–1M → Shard 1
- User 1M–2M → Shard 2
- Simple but creates Hot Spots ⚠️
- (Celebrity accounts = 1 shard overloaded)
- 🔹 Hash Based Sharding
- hash(UserID) % total_shards
- Distributes evenly ✅
- No hot spots ✅
- But resharding is painful ⚠️
- 🔹 Directory Based Sharding
- Lookup table maps each key → shard
- Most flexible ✅
- with thousands of logical shards
- mapped to fewer physical shards 🏆
- 💬 Comment 'SHARD' below 👇

---

<a id="q-638" name="q-638"></a>
### Question 638: SQL or NoSQL for banking?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/987557860839117/)* · [⬆ Top](#top)

- Google uses NoSQL 🔍
- Your college taught SQL 🏫
- Banks use SQL 🏦
- WhatsApp uses NoSQL 💬
- Same world. Opposite choices.
- The answer? It depends. 🧠
- Here's when to use which 👇
- SQL — Structured data in tables 📊
- Fixed schema. Clear relationships.
- ACID guaranteed. Data never lost.
- Scale → Vertical (1 big server) ⬆️
- Use when → Banking, Hospitals,
- E-commerce orders, Airline booking 🏦
- NoSQL — Flexible data formats 📦
- Documents, Key-Value, Graph, Columns
- No fixed structure. Change anytime.
- Scale → Horizontal (add more servers) ➡️
- Use when → Chat apps, Social feeds,
- Gaming, Search indexes, Catalogs 💬
- ACID vs BASE
- Atomicity → all or nothing
- Transfer ₹500? Both debit+credit
- happen or neither. Never half ✅
- Consistency → DB always valid
- Isolation → no interference
- Durability → committed = permanent
- Basically Available → always responds
- Soft State → data may change
- Eventually Consistent → syncs later
- (exactly like Instagram view counts)
- WHEN TO USE WHAT
- Use SQL when →
- Data has relationships (orders→users)
- Money or critical data involved
- Schema is fixed and well defined
- Complex queries/reporting needed
- Use NoSQL when →
- Crores of users, billions of records
- Data structure changes frequently
- Speed > perfect consistency
- Simple reads and writes at scale
- 🏦 Banking → PostgreSQL (SQL)
- 💬 WhatsApp → Cassandra (NoSQL)
- 🔍 Google Search → Bigtable (NoSQL)
- 🛒 Flipkart orders → MySQL (SQL)
- 📱 Instagram feeds → Cassandra (NoSQL)
- 🎮 Leaderboards → Redis (NoSQL)
- INTERVIEW CHEAT SHEET 🎯
- Q: SQL or NoSQL for banking?
- A: SQL — ACID critical
- Money cannot be eventually consistent
- Q: SQL or NoSQL for WhatsApp?
- A: NoSQL (Cassandra) — billions of msgs
- Horizontal scale, simple reads
- Q: Can we use both? YES 🔥
- Polyglot Persistence →
- User profiles → PostgreSQL
- Sessions → Redis
- Messages → Cassandra
- Search → Elasticsearch
- Most FAANG systems use ALL of these ✅
- systemdesign

---

<a id="q-639" name="q-639"></a>
### Question 639: Your app → 1000 records → 2 seconds 🐢 — Which 10 to show first?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1694182191869245/)* · [⬆ Top](#top)

- Google → 100 billion pages → 0.25 sec ⚡
- Same problem. Different engineer 😎
- Here's what makes Google instant 👇
- 🔴 What Most Think
- Google searches live internet
- every time you type 🔍
- Physically impossible 😲
- Here's what actually happens 👇
- Google Never Searches
- Live Internet 😲
- It searches a pre-built copy
- called the Index 🗂️
- Googlebot crawls web 24/7 🤖
- Every word → mapped → stored
- You search → hits own DB
- Not internet. Ever ✅
- Inverted Index
- (The Core Genius)
- "Find pages with Python"
- Scan 100 billion pages 💀
- Never finishes ❌
- Python → [page1, page4, page99]
- Django → [page2, page4, page67]
- Search "Python Django" →
- intersection found instantly ⚡
- 📚 Like book index —
- find topic without
- reading every page 😎
- 10 billion pages match
- your search word 😱
- PageRank scores every page
- BEFORE you search 📊
- More pages linking to it
- = more trusted = higher rank
- Ranking done before
- your query even arrives ⚡
- Distributed Computing
- 1 server + 100 billion pages 💀
- Google shards index across
- 1000s of servers globally 🌍
- Your query → Load Balancer
- → 1000s of servers in PARALLEL ⚡
- Each searches its own shard
- Results combined → best 10
- returned in 250ms ✅
- 📚 1000 librarians searching
- different shelves simultaneously
- instead of 1 searching all 😎
- "IPL score" searched 10 crore times?
- First search → computed ✅
- Next 9.99 crore → Redis cache ⚡
- Zero computation. Instant result ✅
- 🧠 Concepts used:
- Inverted Index · PageRank ·
- Googlebot · Web Crawler ·
- Load Balancer · Redis Cache ·
- MapReduce · Parallel Processing ·
- Ranking Algorithm · Bigtable ·
- Colossus File System · Index Serving
- Google doesn't search internet 😲
- Pre-built index + parallel servers
- + Redis cache = 250ms magic ⚡
- Comment "PDF" i will dm complete system design architecture.

---

<a id="q-640" name="q-640"></a>
### Question 640: How do you design a Unique Event Identifier?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2330660671065561/)* · [⬆ Top](#top)

- Every event should have a unique eventId, ideally generated by the producer using UUID. If the same event is retried, the producer should reuse the same eventId rather than generating a new one.
- "eventId": "evt-12345",
- "orderId": "ORD-1001",
- "eventType": "ORDER_CREATED",
- "productId": "PROD-101",
- This allows the consumer to recognize duplicate deliveries of the same event.
- Maintain a Deduplication Store
- I would maintain a database table or persistent store to track processed event IDs. Before processing an event, the consumer checks whether its eventId already exists.
- If it exists, skip processing.
- If it doesn't exist, process the event and record the ID.
- This prevents duplicate event deliveries from triggering the same operation again.
- Implement Business-Level Idempotency
- Event IDs alone may not be sufficient because two different events can represent the same logical business operation.
- For example, two events may have different IDs but represent the same order's inventory reservation. In that case, I would use a business key such as:
- orderId + productId + operationType
- This ensures that the same inventory reservation cannot be applied twice, even if the events have different IDs.
- Use Database Transactions
- I would perform the inventory update and the deduplication record insertion within the same database transaction.
- Check whether the event or business operation was already processed.
- Update inventory quantity.
- Insert the processed event or business key.
- Commit the transaction.
- If any step fails, the transaction rolls back, preventing inconsistent inventory updates.

---

<a id="q-641" name="q-641"></a>
### Question 641: How do you separate Write and Read Models CQRS ?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1463094248481233/)* · [⬆ Top](#top)

- CQRS separates the write operations (commands) from the read operations (queries).
- The write model handles order creation and updates, while the read model is optimized for retrieving order details, order history, and order status.
- Kafka as an Event Backbone
- Whenever an order is created, updated, cancelled, or payment is completed, the write service publishes an event to Kafka. These events act as a reliable communication mechanism between the write and read sides.
- Build Read Models Asynchronously
- This allows read queries to be served without putting additional load on the write database.
- Handle Heavy Read Traffic Independently
- The read side can scale independently by adding more consumer instances and optimizing the read database. This helps handle high query traffic without impacting order creation or update operations.
- Event Replay and Recovery
- Kafka retains events for a configurable period. If the read database fails or a new read model is introduced, consumers can replay events to rebuild or recover the read model without directly querying the write database.
- Eventual Consistency
- Since read models are updated asynchronously, there may be a small delay between an order being written and appearing in the read model.
- We handle this using event ordering, idempotent consumers, retries, and monitoring consumer lag.

---

<a id="q-642" name="q-642"></a>
### Question 642: What is Broker Health & Availability, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1853401870119331/)* · [⬆ Top](#top)

- Monitor the overall health and performance of Kafka brokers.
- Broker uptime and availability – Ensure all brokers are running and healthy.
- CPU and memory utilization – Identify resource saturation.
- Disk usage – Monitor storage capacity and prevent disk exhaustion.
- Network throughput – Track incoming and outgoing traffic.
- Why? This helps identify broker-level bottlenecks, resource issues, and potential cluster outages before they impact applications.
- Producer Metrics
- Monitor how efficiently producers publish messages to Kafka.
- Messages produced per second – Measure publishing throughput.
- Producer request latency – Track the time taken to send messages.
- Error and retry rate – Identify failed requests and repeated retries.
- Record batch size – Understand batching efficiency.
- Why? This helps identify producer-side performance issues, network delays, and publishing failures.
- Consumer Metrics
- Monitor how efficiently consumers process messages.
- Messages consumed per second – Track consumption throughput.
- Processing latency – Measure how long consumers take to process messages.
- Failed processing rate – Monitor exceptions and processing failures.
- Consumer fetch latency – Identify delays in retrieving messages from Kafka.
- Why? This helps determine whether consumers are processing messages efficiently or falling behind.
- Partition Health & Distribution
- Monitor how partitions are distributed and performing across brokers.
- Partition count per broker – Identify uneven partition distribution.
- Leader and replica distribution – Detect imbalances.
- Under-replicated partitions – Identify replication issues.
- Offline partitions – Detect partitions unavailable for reads or writes.
- Why? This helps maintain availability, fault tolerance, and balanced workload distribution across the cluster.

---

<a id="q-643" name="q-643"></a>
### Question 643: What is Multi-Region Architecture, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4859331154351570/)* · [⬆ Top](#top)

- I would deploy the application across at least two geographically separate regions, such as AWS Mumbai and AWS Singapore.
- Each region would have its own application servers, load balancers, databases, caches, and supporting services.
- This ensures that if one region becomes unavailable, the second region can continue serving traffic independently without relying on the failed region.
- Cross-Region Data Replication
- I would configure cross-region replication for databases, storage, and other critical data.
- Depending on the business requirement, I would use synchronous replication for consistency-sensitive workloads or asynchronous replication to reduce latency and improve availability.
- For example, database changes in the primary region would continuously replicate to the secondary region, keeping it ready for disaster recovery.
- Disaster Recovery Strategy
- RTO: How quickly the application must recover.
- RPO: How much data loss the business can tolerate.
- Based on these targets, I would choose an appropriate DR model, such as Pilot Light, Warm Standby, or Active-Active.
- Automated Failover
- I would configure health checks and monitoring using services such as Route 53, CloudWatch, or equivalent infrastructure tools.
- If the primary region becomes unhealthy, the system would automatically redirect incoming traffic to the healthy secondary region using DNS-based routing or a global traffic manager.
- This minimizes manual intervention and reduces downtime.
- Data Consistency & Conflict Management
- In a multi-region environment, data consistency is critical, especially when both regions can accept writes.
- I would carefully define a write strategy, such as a single primary region for writes or an Active-Active model with conflict-resolution mechanisms.
- Depending on the use case, I would use versioning, timestamps, idempotency, and conflict-resolution rules to prevent duplicate or inconsistent data.

---

<a id="q-644" name="q-644"></a>
### Question 644: Leader Broker Failure Every Kafka partition has one leader and one or more replicas — How does it work and ...

> *Source: [Codewithsushant](https://www.facebook.com/reel/2616900312110371/)* · [⬆ Top](#top)

**Full Question:** Leader Broker Failure Every Kafka partition has one leader and one or more replicas — How does it work and what are the key takeaways?

- If the leader broker goes down, Kafka automatically elects an eligible in-sync replica (ISR) as the new leader. Producers then start publishing messages to the new leader.
- Message Availability and Data Loss Messages already acknowledged and replicated remain available. However, messages that were being published during the failure might fail temporarily.
- The producer must retry those messages to ensure successful delivery.
- Configure Producer Acknowledgements (acks=all) Configure the producer with acks=all so that the broker waits for acknowledgements from all required in-sync replicas before confirming successful message delivery.
- This provides stronger message durability and reduces the risk of data loss.
- Enable Producer Retries and Idempotence Configure retries to handle temporary broker failures. Enable enable.idempotence=true to prevent duplicate messages caused by producer retries.
- Also configure delivery.timeout.ms to control the maximum delivery time.
- Configure Replication Factor and Minimum ISR Set replication.factor=3 so each partition has three copies across different brokers.
- Configure min.insync.replicas=2 so at least two in-sync replicas must acknowledge writes when using acks=all. This allows the cluster to continue accepting writes when one broker goes down.
- Enable Safe Leader Election and Monitoring Set unclean.leader.election.enable=false to prevent an out-of-sync replica from becoming the leader and potentially causing data loss.
- Monitor broker health, offline partitions, under-replicated partitions, and ISR changes to identify failures quickly.

---

<a id="q-645" name="q-645"></a>
### Question 645: What is Increase the Replication Factor to 3, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1672055931022490/)* · [⬆ Top](#top)

- I would increase the replication factor from 1 to 3. This means each partition will have three replicas distributed across different brokers.
- One replica acts as the leader.
- Two replicas act as followers.
- If the leader broker fails, another replica can become the leader.
- This improves fault tolerance and availability.
- Configure min.insync.replicas = 2
- I would configure the minimum number of in-sync replicas to 2.
- At least two replicas must acknowledge a write.
- This ensures that messages are safely replicated.
- It reduces the risk of message loss during broker failures.
- Set Producer acks = all
- I would configure the producer with acks=all.
- The producer waits for acknowledgment from all required in-sync replicas.
- Messages are considered successfully written only after the required replicas acknowledge them.
- This improves message durability.
- Enable Unclean Leader Election = false
- I would disable unclean leader election.
- Kafka will not elect an out-of-sync replica as the leader.
- This prevents potential data loss.
- It prioritizes data consistency over availability.
- Distribute Replicas Across Different Brokers
- I would ensure that Kafka partitions and their replicas are distributed across multiple brokers.
- Avoid placing all replicas on the same broker.
- Use rack awareness to distribute replicas across different racks or availability zones.
- This protects against broker-level and rack-level failures.
- Monitor Replication and Broker Health
- I would continuously monitor Kafka cluster health.
- Monitor under-replicated partitions.
- Monitor offline partitions.
- Track ISR (In-Sync Replicas) changes.
- Configure alerts for broker failures and replication issues.

---

<a id="q-646" name="q-646"></a>
### Question 646: What is Batch Size batch.size , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2698839133920188/)* · [⬆ Top](#top)

- I would check whether the producer is sending small batches instead of grouping multiple messages together. Increasing the batch size can improve throughput by reducing the number of requests sent to brokers.
- Linger Time (linger.ms)
- I would check how long the producer waits before sending a batch. Increasing linger.ms slightly allows more messages to accumulate, improving batching efficiency and overall throughput.
- Compression (compression.type)
- I would verify whether compression is enabled, such as Snappy, LZ4, or Zstd. Compression reduces network bandwidth consumption, especially during peak traffic, and can improve throughput.
- Producer Buffer Memory (buffer.memory)
- I would check whether the producer buffer is getting exhausted. If brokers cannot process messages quickly enough, the producer buffer fills up, causing max.block.ms delays and eventually blocking producer threads.
- Broker CPU, Network & Disk I/O
- On the broker side, I would monitor CPU utilization, network throughput, disk I/O, and request-handler idle percentage.
- High CPU usage or network saturation can prevent brokers from handling incoming produce requests efficiently.
- Replication & Request Latency
- I would investigate replication delays, under-replicated partitions, request latency, and ISR changes. If replication is slow or brokers are overloaded, producer acknowledgements can take longer, reducing throughput.

---

<a id="q-647" name="q-647"></a>
### Question 647: How do you create a Separate Consumer Group?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1127076917032898/)* · [⬆ Top](#top)

- Create a new consumer group specifically for the search index rebuilding process.
- Keep the existing live consumer group unchanged.
- Assign a unique group ID to the reprocessing consumer.
- This ensures that replaying historical events does not impact live consumer offsets or processing.
- Reset Offsets to the Required Position
- Configure the new consumer group to read historical messages from the required point.
- Use auto.offset.reset=earliest to read from the earliest available offset.
- Alternatively, specify offsets or timestamps to replay events from a particular date.
- This provides control over how much historical data needs to be processed.
- Replay Events into a Separate Index
- Consume historical Kafka events and rebuild the search index independently.
- Process events using a dedicated indexing service.
- Write the processed data into a separate index, such as products_index_v2.
- Keep the existing production index available for live search requests.
- Ensure Idempotent Processing
- Make the indexing operation idempotent to avoid duplicate or inconsistent records.
- Use a unique business identifier or document ID.
- Use upsert operations instead of blindly inserting documents.
- Handle duplicate events and retries safely.
- Monitor and Validate the Rebuild
- Monitor the replay process to ensure all historical events are processed successfully.
- Track consumer lag, processing rate, and failed messages.
- Use retry mechanisms and a Dead Letter Queue (DLQ) for problematic events.
- Validate document counts and data consistency between the old and new indexes.
- Perform an Atomic Index Switch
- Once the rebuilding process is complete, switch search traffic to the newly created index.
- Validate that the new index contains the expected data.
- Use an index alias to switch from the old index to the new index.
- Continue processing live events during the rebuild and ensure the new index catches up before switching.
- Keep the old index available for rollback if any issue occurs.

---

<a id="q-648" name="q-648"></a>
### Question 648: What is Idempotent Consumer, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2094739981220379/)* · [⬆ Top](#top)

- Design the consumer so that processing the same event multiple times produces the same final result.
- For example, if an event updates an order status to CONFIRMED, processing it again should not create another update or duplicate business action.
- Use a Unique Event ID
- Assign a unique identifier (eventId) to every Kafka event.
- Before processing an event, check whether its ID has already been processed.
- Event ID: EVT12345
- If already processed, skip it.
- Otherwise, process the event and record its ID.
- Database Transaction
- Perform the business update and event ID insertion within the same PostgreSQL transaction.
- Insert the event ID into the processed-events table.
- Update the order record.
- Commit both operations together.
- If anything fails, roll back the entire transaction.
- Unique Constraint in PostgreSQL
- Create a unique constraint on the event_id column in the processed-events table.
- This prevents the same event from being processed successfully more than once, even if multiple consumers attempt to process it concurrently.
- Commit Kafka Offset After Database Commit
- Always commit the Kafka offset only after the PostgreSQL transaction succeeds.
- The sequence should be:
- Consume Kafka event.
- Process the event.
- Update PostgreSQL.
- Commit the Kafka offset.
- If the consumer crashes before offset commit, Kafka may redeliver the event, but database-level idempotency prevents duplicate business processing.
- Use the Transactional Outbox Pattern (When Publishing Events)
- If updating PostgreSQL also requires publishing another Kafka event, use the Transactional Outbox Pattern.
- This prevents inconsistencies between database updates and event publishing.

---

<a id="q-649" name="q-649"></a>
### Question 649: How do you identify the Root Cause?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1175619051695555/)* · [⬆ Top](#top)

- First, I would check broker-level metrics such as CPU utilization, disk I/O, network throughput, request rate, and disk usage.
- Using monitoring tools like Prometheus and Grafana, I would identify why one broker is handling more workload than others.
- Analyze Partition Distribution
- I would check how partitions and their replicas are distributed across all brokers. If too many partitions are assigned to one broker, it can create an uneven workload and increase CPU and disk utilization.
- Check Leader Distribution
- I would analyze the partition leader distribution because leaders handle most read and write requests.
- If one broker has too many partition leaders, I would redistribute leadership across other brokers to balance the incoming traffic.
- Rebalance Partitions
- I would use Kafka's partition reassignment mechanism to move partitions from the overloaded broker to underutilized brokers. This helps distribute disk I/O, network traffic, and processing workload more evenly.
- Investigate Hot Partitions
- I would check whether a particular topic or partition is receiving unusually high traffic.
- If a hot partition is causing the bottleneck, I would review the partition key strategy and consider increasing the number of partitions to distribute traffic more effectively.
- Monitor After Rebalancing
- After making changes, I would monitor CPU usage, disk I/O, request latency, and consumer lag across all brokers. I would also verify that replication is healthy and that the workload is distributed evenly.

---

<a id="q-650" name="q-650"></a>
### Question 650: What is Change acks=1 to acks=all, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4597640380555119/)* · [⬆ Top](#top)

- With acks=1, the producer receives an acknowledgment once the leader broker writes the message.
- If the leader fails before replication, the message might be lost.
- With acks=all, the producer receives acknowledgment only after all in-sync replicas (ISR) have acknowledged the write.
- This provides stronger durability.
- Configure Replication Factor
- I would set the replication factor to at least 3.
- This means each partition has one leader and two follower replicas.
- If one broker fails, another replica can take over.
- This reduces the risk of data loss.
- Configure min.insync.replicas
- This ensures that at least two replicas are in sync when accepting writes with acks=all.
- If fewer than two replicas are available, the producer receives an error instead of accepting a potentially unsafe write.
- Enable Producer Retries
- I would configure retries so that temporary network failures or broker issues don't immediately cause message delivery failures.
- I would also enable enable.idempotence=true to prevent duplicate messages caused by producer retries.
- This helps maintain reliable message delivery.
- Consider Performance Trade-offs
- With acks=all, the producer may experience higher latency because it waits for acknowledgments from the in-sync replicas.
- Throughput might decrease slightly due to additional replication and acknowledgment overhead.
- However, we get stronger durability and reduced risk of message loss.

---

<a id="q-651" name="q-651"></a>
### Question 651: What is Check Partition Distribution, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1410624167726123/)* · [⬆ Top](#top)

- First, I would check how messages are distributed across all Kafka partitions.
- Use Kafka monitoring tools to check the message count and offset of each partition.
- Identify whether one partition has significantly more messages than others.
- Check whether the imbalance is consistent or happening only during peak traffic.
- Solution: Identify which partition is receiving more traffic and investigate why.
- Verify Message Key Strategy
- Kafka uses message keys to decide which partition receives a message.
- If we use the same key for many messages, Kafka may send all those messages to the same partition.
- This creates a hot partition, where one partition receives more traffic than others.
- For example, if we use customerId as the key and one customer generates most of the traffic, that partition becomes overloaded.
- Solution: Review the key strategy and choose a key that distributes messages more evenly while preserving ordering requirements.
- Check Producer Configuration
- I would investigate how producers are publishing messages to Kafka.
- Verify whether a custom partitioner is configured.
- Check whether producers are explicitly sending messages to a specific partition.
- Review whether the default partitioning strategy is distributing messages correctly.
- Solution: Fix incorrect partitioning logic and ensure messages are distributed more evenly.
- Analyze Consumer Group Performance
- Next, I would check whether consumers are processing messages at different speeds.
- Check consumer lag for each partition.
- Identify whether one consumer is continuously behind.
- Verify CPU, memory, processing time, and error rates.
- Solution: Optimize slow consumer processing and increase consumer instances if necessary.
- Review Partition Count and Rebalancing
- I would check whether the current number of partitions is sufficient for the workload.
- If the number of partitions is too low, parallel processing becomes limited.
- Adding partitions can increase consumer parallelism.
- Verify consumer group rebalancing and partition assignments.

---

<a id="q-652" name="q-652"></a>
### Question 652: How do you monitor Consumer Lag and Identify the Problem?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1585046550307784/)* · [⬆ Top](#top)

- First, I would check consumer lag using Kafka Consumer Group CLI, Prometheus, or Grafana.
- I would monitor current offset, committed offset, and partition-wise lag.
- I would identify whether lag is increasing across all partitions or only specific partitions.
- This helps determine whether the issue is with a particular consumer or the entire consumer group.
- Check Consumer Application Performance
- I would check application logs, CPU, memory, GC activity, and thread utilization.
- I would verify how much time each consumer takes to process a message.
- I would also check whether consumers are stuck due to slow processing, exceptions, retries, or frequent database calls.
- If message processing is slow, I would optimize the consumer logic.
- Check Partition Distribution and Consumer Count
- I would check the number of Kafka partitions and active consumers in the group.
- Kafka assigns one partition to only one consumer within a consumer group at a time.
- If we have 10 partitions and only 3 consumers, we can increase the consumer count up to 10 to improve parallelism.
- However, adding more consumers than partitions will not improve throughput.
- Identify Downstream Service Bottlenecks
- I would check whether the consumer is waiting for external services such as databases, REST APIs, or other microservices.
- For example, if every Kafka message triggers a database call and the database is slow, consumer throughput will decrease.
- I would check API response times, database query performance, connection pool utilization, and timeout errors.
- If required, I would optimize database queries, introduce batching, or improve connection pooling.
- Optimize Consumer Processing
- I would optimize message processing using batch consumption instead of processing messages individually wherever possible.
- I would introduce asynchronous processing carefully, ensuring message ordering and offset commits are handled correctly.

---

<a id="q-653" name="q-653"></a>
### Question 653: What is Exactly-Once Processing, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1695250441963203/)* · [⬆ Top](#top)

- Exactly-once processing ensures that each transaction has only one business effect, even if the message is delivered multiple times. This is the preferred approach for payment processing, banking, and financial systems.
- Idempotency to Prevent Duplicates
- I would assign a unique transaction ID or idempotency key to every transaction.
- If the same request is received multiple times due to retries, the system checks whether it has already been processed and prevents duplicate charges.
- At-Least-Once Delivery to Avoid Data Loss
- I would use at-least-once message delivery with acknowledgments and retries.
- If a consumer fails before acknowledging a message, the message is delivered again, ensuring that the transaction can be processed rather than lost.
- Database Transactions for Data Consistency
- I would use database transactions to ensure that financial updates are committed atomically.
- For example, when transferring money, the debit and credit operations should succeed together or roll back together to avoid inconsistent account balances.
- Kafka and Transactional Processing
- If the system uses Kafka, I would use producer acknowledgments, appropriate replication, consumer offset management, and Kafka transactions where applicable.
- For atomic updates across a database and Kafka, I would consider the Transactional Outbox Pattern to avoid inconsistencies between database changes and event publishing.
- Reconciliation and Failure Recovery
- I would maintain transaction statuses such as PENDING, SUCCESS, and FAILED. If a service crashes or a payment response times out, the system would verify the transaction status before retrying.
- Periodic reconciliation would identify missing, duplicated, or inconsistent transactions.

---

<a id="q-654" name="q-654"></a>
### Question 654: What is Check the Producer Acknowledgment acks , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1141308218583158/)* · [⬆ Top](#top)

- I would first check the producer's acks configuration. With acks=all, the producer receives acknowledgment after all in-sync replicas have acknowledged the write.
- However, if a timeout occurs before the acknowledgment reaches the producer, the message might still have been written successfully.
- Check the Producer Callback
- I would use a producer callback to determine whether the send operation completed successfully or failed.
- The callback provides metadata, such as the topic, partition, and offset, when the broker acknowledges the message. If the callback reports a timeout, the final write status may remain uncertain.
- Verify the Message Using Topic, Partition, and Offset
- If the producer received an acknowledgment before the timeout, I would use the returned topic, partition, and offset to verify the message's presence in Kafka.
- If no acknowledgment was received, I would search using a unique message ID or correlation ID.
- Consume the Message from Kafka
- I would use a Kafka consumer to check whether the message exists in the target topic. I would consume from the relevant partition and inspect the message key, unique ID, and payload.
- This helps confirm whether the message was actually published, although consumer isolation settings and retention policies must also be considered.
- Configure Retries and Idempotence
- I would configure producer retries and enable idempotence using enable.idempotence=true. This helps prevent duplicate records caused by retries within the supported producer session.
- However, it does not guarantee exactly-once processing across an entire application workflow.
- Use a Unique Message ID to Handle Uncertain Outcomes
- If the producer times out and the write status remains unknown, I would use a unique business ID or event ID to check for duplicates before retrying.
- For critical workflows, I would also consider an idempotent consumer or a deduplication mechanism to ensure the same business event is not processed twice.

---

<a id="q-655" name="q-655"></a>
### Question 655: How do you identify the Bottleneck Using Distributed Tracing?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2736565310075101/)* · [⬆ Top](#top)

- I would use distributed tracing tools such as OpenTelemetry, Jaeger, or Zipkin to trace the request across all 4 downstream services.
- I would analyze the latency of each service and identify which one is contributing the most to the overall response time.
- Example: If Service A takes 50 ms, Service B takes 100 ms, Service C takes 800 ms, and Service D takes 70 ms, Service C is the primary bottleneck.
- Analyze Logs and Metrics
- I would check application logs and monitoring dashboards using tools such as Prometheus, Grafana, or OpenObserve.
- I would analyze CPU utilization, memory consumption, database query time, error rates, and response-time percentiles such as P95 and P99 to identify performance issues.
- Example: If Service C has high CPU utilization and increased response time, I would investigate inefficient processing, resource constraints, or excessive database operations.
- Optimize Downstream Calls
- I would check whether the 4 downstream services are being called sequentially or in parallel.
- If the calls are independent, I would execute them concurrently using Java's CompletableFuture or an appropriate reactive programming approach.
- Example: If four services each take 200 ms and are called sequentially, the total time is approximately 800 ms. If called in parallel, the total could be approximately 200 ms, plus coordination overhead.
- Optimize Database Queries and Introduce Caching
- If a downstream service is slow because of database operations, I would analyze slow queries, check execution plans, add appropriate indexes, and eliminate unnecessary database calls.
- For frequently accessed data, I would consider caching using Redis.
- Example: If Service C repeatedly fetches the same product information from a database, caching frequently requested data could reduce database load and improve response time.

---

<a id="q-656" name="q-656"></a>
### Question 656: How do you use a Separate Consumer Group for Replay?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1783190396708248/)* · [⬆ Top](#top)

- I would create a dedicated Kafka consumer group for replay instead of using the existing production consumer group.
- This ensures that replaying historical events does not affect the production consumer's offsets or interrupt normal processing.
- Example: order-replay-consumer-group
- Reset Offsets to the Required Time Range
- Since we need to replay last week's data, I would identify the start and end timestamps and use Kafka's offsetsForTimes() API to find the offsets corresponding to those timestamps for each partition.
- I would then seek to the starting offsets and stop consuming when the end timestamp is reached.
- This allows us to replay only the required time range instead of processing the entire topic.
- Make the Consumer Idempotent
- During replay, the same event might be processed multiple times. To prevent duplicate database records, I would use an event ID or a unique business key and implement idempotent database operations, such as UPSERT.
- For example, if an order event is processed twice, the database should not create duplicate orders.
- Process Events in the Correct Order
- Kafka guarantees ordering within a partition, but not across all partitions. I would preserve partition-level ordering and ensure that events affecting the same entity are processed in the correct sequence.
- For example, an order should transition from CREATED to CONFIRMED before moving to SHIPPED.
- Manage Offsets and Database Transactions Carefully
- I would disable automatic offset commits and commit offsets only after the corresponding database updates succeed.
- If database processing fails, the consumer should retry the event or send it to a dead-letter topic for investigation.
- Since Kafka and the database generally do not share a transaction, I would use idempotent processing to handle cases where a database update succeeds but the offset commit fails.

---

<a id="q-657" name="q-657"></a>
### Question 657: This is the end of the world, this is the end of the world Why do you have to leave this world?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1719343549157516/)* · [⬆ Top](#top)

- If an event must be processed in the exact order in which it was generated, the key is to ensure that all related events are written to the same Kafka partition.
- Kafka guarantees ordering within a partition, not across partitions.
- Use a meaningful partition key
- Choose a key that represents the entity whose events must remain ordered, such as orderId, customerId, or transactionId.
- For example, all events for orderId = 12345 should use the same key.
- Partition using the key
- Kafka's producer will hash the key and consistently route events with the same key to the same partition.
- OrderCreated
- OrderShipped
- OrderDelivered
- This guarantees their relative order is maintained.
- Avoid multiple partitions for the same entity
- If events for the same orderId are distributed across different partitions, Kafka cannot guarantee their ordering. So, never randomly partition events when ordering is required.
- Use a single consumer within the partition
- Kafka assigns a partition to only one consumer within a consumer group at a time. This allows the consumer to process records sequentially based on their Kafka offsets.
- Handle producer retries carefully
- Enable appropriate producer settings such as enable.idempotence=true to prevent duplicate records during retries.
- Also, be careful with asynchronous processing—if the consumer processes messages in parallel, application-level ordering can still be broken.
- Scale based on the ordering boundary
- If the requirement is global ordering for every event, use one partition. If ordering is only required per entity, such as per orderId, use multiple partitions with orderId as the key.
- This provides scalability while preserving ordering where it matters.

---

<a id="q-658" name="q-658"></a>
### Question 658: What is Check Consumer Lag & Throughput, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1789805808826976/)* · [⬆ Top](#top)

- First, I would check the consumer group lag, records consumed per second, and producer throughput. I’d also check whether the lag is happening on a specific partition or across all partitions.
- This helps determine whether the problem is with the consumer itself or with partition distribution.
- Check Consumer Processing Time
- I would check how much time the consumer takes to process each message.
- If there are slow database calls, external API calls, complex business logic, or synchronous operations, they could be reducing the consumer throughput.
- For example, if one message takes 500 ms to process, the consumer may not be able to keep up with a high publishing rate.
- Increase Consumer Parallelism
- If the consumer application has enough resources, I would increase the number of consumer instances/threads so that messages can be processed in parallel.
- But the important point is that consumer parallelism is limited by the number of Kafka partitions. For example, if there are 10 partitions, having 20 consumers in the same consumer group won't give 20-way parallelism.
- Optimize the Consumer Logic
- Next, I would optimize the actual processing. For example:
- Use batch processing instead of processing every message individually.
- Optimize database queries and indexes.
- Avoid unnecessary external API calls.
- Use connection pooling.
- Move heavy processing to asynchronous/background workers where appropriate.
- The goal is to increase the records-per-second processing rate.
- Check Kafka & Consumer Configuration
- I would also verify configurations such as max.poll.records, fetch.min.bytes, fetch.max.wait.ms, and max.poll.interval.ms.
- If processing takes too long, an inappropriate max.poll.interval.ms can even cause consumer rebalances.
- I would also check for frequent rebalances, broker issues, network latency, and partition skew.

---

<a id="q-659" name="q-659"></a>
### Question 659: What is Measure and identify the slow query, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2572429443220497/)* · [⬆ Top](#top)

- I would check API response time using tools like Spring Boot Actuator, APM, logs, or distributed tracing.
- Then I would identify whether the delay is actually coming from the database query rather than application logic or network calls.
- Analyze the SQL query execution plan
- I would run the query using EXPLAIN or EXPLAIN ANALYZE to understand how the database executes it. I would look for full table scans, expensive joins, incorrect indexes, sorting, and large numbers of scanned rows.
- Optimize indexes and query structure
- Based on the execution plan, I would add or modify indexes on frequently used WHERE, JOIN, ORDER BY, and GROUP BY columns.
- I would also avoid unnecessary columns and replace inefficient queries with optimized joins or queries where appropriate.
- Optimize JPA/Hibernate usage
- If using Spring Data JPA, I would check for problems such as the N+1 query issue. I could use JOIN FETCH, @EntityGraph, projections, or optimized repository queries to reduce unnecessary database calls.
- I would check whether the application is repeatedly fetching the same data. For frequently accessed and relatively stable data, I could introduce Redis caching or an appropriate application-level cache.
- I would also use pagination instead of loading thousands of records at once.
- Test, monitor, and validate the improvement
- After optimization, I would compare query execution time, API latency, CPU/database load, and throughput before and after the change.
- I would also test under realistic load to make sure the optimization works in production-like conditions.

---

<a id="q-660" name="q-660"></a>
### Question 660: If the Order Service publishes the same event more than once — How does it work and what are the key takeaw...

> *Source: [Codewithsushant](https://www.facebook.com/reel/2838558143180078/)* · [⬆ Top](#top)

**Full Question:** If the Order Service publishes the same event more than once — How does it work and what are the key takeaways?

- If the Order Service publishes the same event more than once, the Payment Service should be designed to handle duplicate messages safely. I would use idempotent processing along with a unique event/order ID.
- Use a Unique Event ID
- Every Kafka message should contain a unique eventId or transactionId. The Payment Service uses this ID to identify whether the event has already been processed.
- Maintain a Processed-Events Table
- Before processing the payment, store the eventId in a database table such as processed_events. If the same event arrives again, the service checks the table and skips it.
- Use a Unique Database Constraint
- Add a UNIQUE constraint on eventId or orderId in the payment transaction table. This provides an additional safety layer so the same payment cannot be inserted twice.
- Make the Payment Operation Idempotent
- The payment API should produce the same final result even if it receives the same request multiple times.
- For example, if ORDER123 is already marked as PAID, another payment request for ORDER123 should not charge the customer again.
- Commit DB Update and Message Processing Carefully
- Process the payment and record the processed event within the same database transaction where possible. This prevents a situation where the payment succeeds but the duplicate-check record is not saved.
- Use Kafka Consumer Offset Management
- Configure the consumer so offsets are committed only after successful processing. Kafka can still redeliver messages after failures, so offset management alone is not enough—it should be combined with idempotency.

---

<a id="q-661" name="q-661"></a>
### Question 661: What is Tight Coupling Between Services, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1739097880506418/)* · [⬆ Top](#top)

- If one microservice directly depends on the internal implementation or database of another service, a small change can impact multiple services.
- Fix: Define clear service boundaries and communicate through well-defined APIs/events.
- Shared Database
- If multiple microservices directly access the same database tables, they are not truly independent. A schema change in one service can break several others.
- Fix: Prefer database-per-service and expose required data through APIs or events.
- Contract/API Compatibility Issues
- If Service A changes its API and Service B depends on the old contract, both services may need to be tested and deployed together.
- Fix: Use backward-compatible APIs, API versioning, and consumer-driven contract testing.
- Monolithic CI/CD Pipeline
- The services may be separated at the code level but still use a single pipeline that builds, tests, and deploys the entire application together.
- Fix: Create independent CI/CD pipelines for each deployable service, with automated tests and controlled promotion.
- Missing Automated Integration & Contract Tests
- If the team depends on full end-to-end testing for every change, deployments become slow and tightly coordinated.
- Fix: Use a testing pyramid: unit tests → contract tests → integration tests → limited E2E tests.
- Incorrect Service Boundaries
- Sometimes a system is split into multiple services technically, but the services are still part of one business transaction or release unit. This creates a distributed monolith.
- Fix: Re-evaluate service boundaries around business capabilities, minimize synchronous dependencies, and use asynchronous events where appropriate.

---

<a id="q-662" name="q-662"></a>
### Question 662: What is Tight Coupling Between Microservices, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2343393549755906/)* · [⬆ Top](#top)

- If one service depends heavily on another service's implementation or release, changes cannot be deployed independently.
- Microservices should communicate through well-defined APIs/contracts rather than sharing internal implementation details.
- Shared Database or Shared Schema
- If multiple services directly access the same database tables, a database change in one service can impact other services. This creates strong runtime and deployment dependencies.
- Ideally, each microservice should own its data and expose it through APIs/events.
- Insufficient Contract Testing
- If teams need to run the complete application test suite for every service change, there may be a lack of consumer-driven contract testing.
- Contract tests verify that a service's API remains compatible with its consumers without requiring the entire system to be deployed.
- Incorrect CI/CD Pipeline Design
- The deployment pipeline may be designed as a monolithic pipeline, where any service change triggers build, test, and deployment of all services.
- Each microservice should ideally have its own CI/CD pipeline and deployment lifecycle, with integration tests triggered selectively where necessary.
- Synchronous and Excessive Service Dependencies
- If Service A → Service B → Service C → Service D must all be available for a simple operation, deploying one service becomes risky.
- Reduce unnecessary synchronous dependencies and consider asynchronous communication using events/message brokers such as Kafka where appropriate.
- No Proper Versioning / Backward Compatibility
- If an API change immediately breaks existing consumers, services cannot be released independently. Use API versioning, backward-compatible changes, and a strategy such as expand-and-contract for API/database changes.

---

<a id="q-663" name="q-663"></a>
### Question 663: How do you use the Saga Pattern?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1567610674484355/)* · [⬆ Top](#top)

- Break the business transaction into a sequence of local transactions. Each microservice updates its own database and then triggers the next step through an event or command.
- Example: Order Service → Payment Service → Inventory Service.
- Use Events for Communication
- After successfully committing its local transaction, a service publishes an event such as OrderCreated or PaymentCompleted. The next service consumes the event and performs its own local transaction.
- This keeps services loosely coupled.
- Implement Compensation Transactions
- If a later step fails, previously completed operations can be logically undone using compensating actions.
- Example: Payment succeeds → Inventory fails → trigger RefundPayment to compensate the payment.
- Use the Transactional Outbox Pattern
- Store the database update and the event to be published in the same local database transaction. A background publisher then sends the event to Kafka or another message broker.
- This prevents the situation where the database update succeeds but the event is lost.
- Make Operations Idempotent
- Consumers should safely handle the same event multiple times because message brokers can deliver duplicates.
- For example, if PaymentCompleted is received twice, the Payment Service should not charge the customer twice.
- Handle Failures with Retry & Dead-Letter Queue
- Transient failures can be handled using retries with exponential backoff. If an event repeatedly fails, move it to a Dead-Letter Queue (DLQ) for investigation or later reprocessing.

---

<a id="q-664" name="q-664"></a>
### Question 664: How do you identify the Bottleneck?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1656604145883040/)* · [⬆ Top](#top)

- First, I would analyze metrics such as CPU, memory, request rate, response time, error rate, and database usage using monitoring tools.
- This helps identify whether the bottleneck is in the service, database, or downstream dependency.
- Horizontally Scale the Service
- I would create multiple instances of the high-traffic microservice and place them behind a load balancer. This distributes incoming requests across multiple instances instead of putting all the load on a single instance.
- Enable Auto Scaling
- I would configure horizontal auto-scaling based on CPU utilization, request rate, latency, or queue depth.
- During traffic spikes, new instances are automatically added, and when traffic decreases, unnecessary instances are removed.
- Implement Caching
- For frequently accessed or relatively static data, I would use a distributed cache such as Redis. This reduces repeated database calls, improves response time, and decreases the load on the database.
- Use Asynchronous Processing
- If the service performs heavy or time-consuming operations, I would use Kafka, RabbitMQ, or Amazon SQS to process them asynchronously. This keeps the API responsive and allows background workers to scale independently.
- Optimize Database & Dependencies
- I would also check whether the database or downstream services are becoming bottlenecks.
- Techniques such as connection pooling, database indexing, read replicas, query optimization, circuit breakers, and rate limiting can help improve overall scalability.

---

<a id="q-665" name="q-665"></a>
### Question 665: What is Start a DB Transaction, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1663580901782157/)* · [⬆ Top](#top)

- The consumer receives a Kafka message and starts a database transaction. All related DB operations are performed within this transaction.
- Process the Kafka Message
- The consumer validates the message and performs the required business logic, such as creating or updating an order, payment, or customer record.
- Commit DB Transaction First
- If all DB operations succeed, the DB transaction is committed. If any operation fails, the transaction is rolled back so that partial data is not persisted.
- Commit Kafka Offset Only After DB Success
- I configure the consumer so that the Kafka offset is committed only after the DB transaction succeeds. If the application crashes before the offset is committed, Kafka can redeliver the message.
- Make the Consumer Idempotent
- Because Kafka can redeliver messages, the consumer should safely process the same event multiple times. For example, I can store a unique eventId or use a unique database constraint to prevent duplicate processing.
- Use the Outbox Pattern When DB + Kafka Publishing Is Required
- If processing requires updating the DB and publishing another Kafka event, I use the Outbox Pattern.
- The DB update and an outbox record are committed in the same DB transaction, and a separate publisher reliably sends the outbox event to Kafka.

---

<a id="q-666" name="q-666"></a>
### Question 666: How do you identify the bottleneck first?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1830742161670469/)* · [⬆ Top](#top)

- Monitor CPU, memory, request rate, latency, thread pools, DB connections, and error rates.
- Use tools like Prometheus/Grafana, APM, and distributed tracing to confirm whether the service itself, database, network, or downstream dependency is the bottleneck.
- Horizontally scale the bottleneck service
- Instead of scaling the entire application, run multiple instances of the high-traffic microservice behind a Load Balancer/API Gateway.
- 10,000 RPS → Load Balancer → Instance 1 | Instance 2 | Instance .
- Enable auto-scaling
- Configure Horizontal Pod Autoscaler (HPA) or cloud auto-scaling based on CPU, memory, RPS, queue depth, or latency.
- When traffic increases, new instances are automatically created; when traffic drops, unnecessary instances are removed.
- Remove unnecessary synchronous work
- If the service performs expensive operations, move non-critical processing to Kafka/message queues. The API can respond quickly while background consumers process tasks asynchronously.
- This also helps absorb traffic spikes.
- Optimize database and downstream dependencies
- Scaling application instances alone won't help if the database becomes the bottleneck. Introduce caching (Redis), read replicas, connection pooling, indexing, and proper partitioning where appropriate.
- Also check whether downstream services can handle the increased request rate.
- Add resilience and traffic protection
- Use rate limiting, circuit breakers, bulkheads, retries with backoff, and backpressure to prevent traffic spikes from cascading through the system.
- Combine this with continuous monitoring and load testing to determine the optimal scaling limits.

---

<a id="q-667" name="q-667"></a>
### Question 667: What is URI Path Versioning, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1317312977033650/)* · [⬆ Top](#top)

- Include the version directly in the URL, such as /api/v1/users and /api/v2/users. This is simple, explicit, and easy to understand. Existing clients can continue using v1 while new clients migrate to v2.
- Header-Based Versioning
- Pass the API version through a custom header, for example API-Version: 2. This keeps URLs clean and allows the same resource URL to serve different versions.
- It is useful when we want versioning to remain independent of the URL structure.
- Content Negotiation
- Maintain Backward Compatibility
- When introducing v2, I would avoid immediately removing v1. Existing clients should continue working while v2 is adopted.
- I would use techniques such as deprecated fields, default values, adapters, and backward-compatible database changes where possible.
- Separate Contracts & Business Logic Carefully
- Different API versions should have clearly defined request/response DTOs. I would avoid duplicating the entire business logic for every version.
- Instead, version-specific controllers/DTO mappings can translate requests into a common internal domain/service model.
- Deprecation & Migration Strategy
- Every version should have a defined lifecycle: introduce → migrate → deprecate → retire.
- I would monitor usage of older versions, communicate deprecation timelines, provide migration documentation, and remove an old version only after its clients have migrated.

---

<a id="q-668" name="q-668"></a>
### Question 668: How do you use a Unique Constraint?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2464129500747041/)* · [⬆ Top](#top)

- Create a unique constraint for the appointment slot, for example (doctor_id, appointment_time). Even if two requests reach the application simultaneously, the database allows only one booking.
- Use Database Transactions
- Wrap the booking operation inside @Transactional. This ensures checking availability and creating the booking happen as one atomic operation.
- Use Pessimistic Locking
- When reading the appointment slot, use a database lock such as PESSIMISTIC_WRITE.
- @Lock(LockModeType.PESSIMISTIC_WRITE)
- Optional<AppointmentSlot> findById(Long slotId);
- The first transaction locks the row, while the second request waits until the first transaction completes.
- Consider Optimistic Locking
- Add a @Version field to the entity:
- private Long version;
- If two transactions update the same slot, the second transaction receives an OptimisticLockException, which can be converted into a "Slot already booked" response.
- Don't Trust Only the Availability Check
- Avoid this pattern:
- Check slot → Available
- User A User B
- Both requests can see the slot as available. Instead, the database constraint/locking must enforce exclusivity.
- Handle the Race Condition Gracefully
- If the second request fails because the slot was already booked, catch the database exception and return something like:
- HTTP 409 CONFLICT
- "message": "This appointment slot has already been booked."

---

<a id="q-669" name="q-669"></a>
### Question 669: What is Verify MySQL Container Is Running, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/997552266637330/)* · [⬆ Top](#top)

- First, check whether the MySQL container is actually running and healthy.
- Use docker ps and docker logs <mysql-container> to identify startup failures, authentication issues, or initialization problems.
- Check the Database Hostname
- A common Docker mistake is using localhost in Spring Boot configuration. Inside a container, localhost refers to the Spring Boot container itself, not the MySQL container.
- Use the MySQL Docker service/container name instead.
- spring.datasource.url=jdbc:mysql://mysql:3306/mydb
- Verify Docker Network Configuration
- Ensure both containers are connected to the same Docker network. Containers on the same user-defined network can communicate using service names.
- docker network inspect my-network
- For Docker Compose, define both services under the same Compose application/network.
- Validate Database Credentials and Configuration
- Check spring.datasource.username, spring.datasource.password, database name, port, and environment variables. Also verify that the credentials configured in Spring Boot match the MySQL container configuration.
- spring.datasource.username=root
- spring.datasource.password=secret
- Avoid hardcoding credentials in production; use environment variables or secrets.
- Check MySQL Port and Connectivity
- Make sure MySQL is listening on port 3306 inside the container. From the Spring Boot container, test connectivity to the MySQL service.
- docker exec -it spring-app sh
- Then verify whether the database hostname and port are reachable. You don't need to expose port 3306 to the host for container-to-container communication if both containers share a Docker network.
- Check Startup Order and Health
- Sometimes Spring Boot starts before MySQL is ready to accept connections. depends_on alone may not guarantee database readiness. Use a MySQL health check and configure the application to start/retry appropriately.

---

<a id="q-670" name="q-670"></a>
### Question 670: How do you identify the Slow Query?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1699736521291278/)* · [⬆ Top](#top)

- First, measure where the latency is coming from using Spring Boot Actuator, application logs, APM tools, or Hibernate SQL logs.
- Check API response time and database execution time separately to confirm that the database query is actually the bottleneck.
- Analyze the SQL Query
- Once the query is identified, run it directly against the database and use EXPLAIN / EXPLAIN ANALYZE to understand the execution plan.
- Look for full table scans, inefficient joins, excessive rows scanned, or expensive sorting/grouping operations.
- Optimize Indexes
- Check whether columns used in WHERE, JOIN, ORDER BY, and frequently used search conditions have appropriate indexes. Adding the right indexes can significantly reduce the number of rows the database needs to scan.
- However, avoid unnecessary indexes because they increase storage and write overhead.
- Optimize the JPA/Hibernate Query
- Review the repository method or JPQL query. Avoid fetching unnecessary columns or entities. Use DTO projections when only a few fields are required.
- Also check for the N+1 query problem and use appropriate JOIN FETCH, entity graphs, or batch fetching where necessary.
- Reduce the Amount of Data Retrieved
- Don't load thousands of records when the API needs only a small subset. Implement pagination, filtering, and limits using Spring Data's Pageable or database-level limits.
- This reduces database processing, memory consumption, and network overhead.
- Test, Monitor & Validate the Fix
- After optimization, compare the before-and-after query execution time and API response time under realistic load. Run load tests and monitor database CPU, connections, query latency, and application metrics.
- Finally, verify that the optimization improves performance without changing the API's functional behavior.

---

<a id="q-671" name="q-671"></a>
### Question 671: How do you use an Idempotency Key?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1360536429578825/)* · [⬆ Top](#top)

- The client sends a unique Idempotency-Key with every payment request. The server stores this key along with the payment result.
- If the same key arrives again, the API returns the previous response instead of processing the payment again.
- Store the Key with a Unique Constraint
- Maintain an idempotency_key column in the payment/request table and add a UNIQUE constraint. This provides database-level protection against duplicate requests, even when multiple requests arrive simultaneously.
- Use Database Transactions
- Process the payment and update its status inside a transaction. For example, create the payment record and mark it as PROCESSING atomically.
- If something fails, the transaction can roll back and prevent an inconsistent payment state.
- Handle Concurrent Requests Carefully
- Two identical requests can arrive at almost the same time. Use mechanisms such as unique constraints, row-level locking, or atomic insert operations so that only one request becomes the owner of the payment processing.
- Make the Payment Operation Idempotent
- The downstream payment provider should also receive a unique transaction/reference ID. If the same transaction is sent again, the provider should recognize it and avoid charging the customer twice.
- Return the Original Response for Retries
- After successful processing, store the response associated with the idempotency key. When the client retries, return the same payment status/transaction ID rather than creating another transaction.

---

<a id="q-672" name="q-672"></a>
### Question 672: What is Check application and infrastructure metrics first, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3721761574641432/)* · [⬆ Top](#top)

- Start with CPU, memory, GC activity, thread count, thread-pool utilization, and request latency. The key question is whether the bottleneck is in the application itself or the underlying infrastructure.
- Compare metrics at 100 requests vs. 10,000 requests to identify what saturates first.
- Investigate database performance and connection pools
- A very common bottleneck is the database. Check slow queries, query execution plans, locks, indexes, and whether the application is making too many database calls.
- Also inspect the HikariCP connection pool—if all connections are busy and requests are waiting for a connection, latency can increase dramatically under load.
- Look for thread-pool exhaustion
- Spring Boot/Tomcat has a finite number of request-processing threads. If requests perform blocking operations such as database calls, external API calls, or file I/O, those threads can become exhausted.
- Check active threads, queued requests, and thread dumps to determine whether threads are blocked or waiting.
- Check external service dependencies
- If the API calls other services, investigate their latency, rate limits, timeouts, and connection pools.
- A downstream service becoming slow can cause threads in the Spring Boot application to pile up, creating a cascading performance problem.
- Profile the application and look for inefficient code
- If infrastructure and dependencies look healthy, use profiling/APM tools to identify hot methods, excessive object creation, synchronization issues, expensive serialization, N+1 queries, or inefficient algorithms.
- Also check for excessive logging, especially synchronous logging under high traffic.
- Run a controlled load test and identify the saturation point
- Reproduce the issue with tools such as JMeter, Gatling, or k6 and gradually increase traffic: 100 → 500 → 1,000 → 5,000 → 10,000 requests.
- Correlate throughput and latency with CPU, DB connections, threads, GC, and downstream calls. This helps determine exactly which resource becomes the bottleneck first.
- Suit torn down but the wheels stand stronger We lost just proves what's gone wrong City in chaos, danger rose Still the one that nobody knows Faces pass with no memory Broken tide loss History yet the mission never fades Hopes to vibe

---

<a id="q-673" name="q-673"></a>
### Question 673: How do you deploy independent Kafka clusters in each region?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1630587942032059/)* · [⬆ Top](#top)

- Run a separate Kafka cluster in Region A and Region B rather than stretching one Kafka cluster across regions. Each cluster should have its own brokers, controllers, storage, networking, and monitoring.
- This avoids cross-region latency affecting Kafka's normal replication and keeps a regional failure from taking down the entire cluster.
- Replicate topics asynchronously across regions
- Use MirrorMaker 2 (MM2) or an equivalent Kafka replication solution to replicate topics from the primary region to the DR region.
- Replicate the required topics, partitions, consumer-group offsets, and relevant topic configurations.
- Asynchronous replication is generally preferable across regions because synchronous replication would introduce significant network latency and availability trade-offs.
- Define RPO and RTO explicitly
- Decide how much data loss and downtime the business can tolerate.
- For example, an RPO of 1–5 minutes means the DR cluster can be slightly behind the primary, while an RTO of 15 minutes means the application should be able to switch to the DR region within that time.
- Monitor replication lag continuously so the team knows whether the current RPO is being maintained.
- Design a controlled failover mechanism
- During a regional outage, stop or fence producers in the failed region if possible, promote the DR Kafka cluster, and redirect producers and consumers to Region B through DNS, service discovery, or configuration management.
- Consumer offsets should be replicated so consumers can resume close to where they stopped. Avoid uncontrolled active-active writes unless the application is specifically designed to handle duplicate events and conflicts.
- Handle duplicates and ordering correctly
- Cross-region replication is normally at-least-once, so applications should be designed to tolerate duplicate messages. Use stable event IDs and idempotent processing where possible.
- Kafka ordering is guaranteed only within a partition, so preserve appropriate partitioning keys—such as customer_id or order_id—when replicating topics.

---

<a id="q-674" name="q-674"></a>
### Question 674: What is Database made simple, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2050474582497057/)* · [⬆ Top](#top)

- A quick visual guide to the major database types and how to choose the right one for your use case. 🚀

---

<a id="q-675" name="q-675"></a>
### Question 675: To identify the root cause of increased latency across distributed services — How does it work and what are...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1775629446972732/)* · [⬆ Top](#top)

**Full Question:** To identify the root cause of increased latency across distributed services — How does it work and what are the key takeaways?

- To identify the root cause of increased latency across distributed services, I would follow the request end-to-end and progressively narrow down where the delay is introduced.
- Start with monitoring and establish the baseline
- I would compare current latency with historical metrics, looking at P50, P95, and P99 latency. I’d also check whether the increase affects all requests, specific endpoints, or only certain services/regions.
- Trace requests across services
- I would use distributed tracing to follow a request through the entire system. This helps identify which service, API call, database query, or external dependency is consuming most of the time.
- Check service-level metrics
- Once the slow service is identified, I’d examine CPU, memory, thread pools, connection pools, garbage collection, request queues, and concurrency.
- A resource bottleneck or thread/connection exhaustion can cause latency to increase even when the application itself hasn't changed.
- Investigate databases and external dependencies
- I would check database query latency, locks, slow queries, cache hit rates, and connection-pool utilization.
- I’d also investigate third-party APIs or downstream services, because latency in one dependency can propagate through the entire request chain.
- Look for recent changes and infrastructure issues
- I would correlate the latency increase with recent deployments, configuration changes, traffic spikes, infrastructure changes, or scaling events.
- Comparing healthy and unhealthy instances can quickly reveal whether the issue is related to a particular release or node.
- Reproduce, isolate, and validate the fix
- After forming a hypothesis, I would reproduce the issue under controlled load and test the suspected bottleneck.
- Once a fix is applied, I’d verify it using the same latency metrics and traces to ensure P95/P99 latency returns to the expected baseline.
- Kallakara perehaasidhi jimuzun ke taladhiye hava Nazara hindiya dungiya ne Daasikinja me naavichata ra Surum

---

<a id="q-676" name="q-676"></a>
### Question 676: What is Check basic network connectivity, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1561750692114197/)* · [⬆ Top](#top)

- First, verify that the container can reach the database server. From inside the container, use tools such as ping, curl, nc, or telnet to test the server's IP address and database port.
- For example, for PostgreSQL, check whether port 5432 is reachable.
- Verify the database hostname and port
- Confirm that the application is using the correct database hostname/IP address and port. Check environment variables, configuration files, and connection strings.
- Make sure the hostname resolves correctly from inside the container using nslookup or getent hosts.
- Check firewall and security rules
- Ensure that the database server's firewall, cloud security group, network ACL, or other security controls allow incoming connections from the container's IP/subnet.
- The database port must be open specifically for the required source network.
- Verify the database is listening on the correct interface
- The database may be running but listening only on localhost (127.0.0.1). Check the database configuration and make sure it listens on the server's network interface, such as 0.0.0.0 or the appropriate private IP.
- Also verify that the database service is actually running.
- Check database authentication and access permissions
- Once network connectivity works, verify the username, password, database name, and authentication rules. For example, PostgreSQL's pg_hba.conf must allow connections from the container's network/subnet.
- Also confirm that the user has permission to access the required database.
- Check container and application configuration/logs
- Finally, inspect the container's environment variables, Docker/Kubernetes networking configuration, and application logs.
- Look for errors such as connection refused, connection timed out, DNS resolution failed, or authentication failed.
- These errors help identify whether the problem is network-related, configuration-related, or authentication-related.

---

<a id="q-677" name="q-677"></a>
### Question 677: So the real question is: Which trade-off fits your system?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1054440524210349/)* · [⬆ Top](#top)

- In distributed systems, you can’t have Consistency, Availability, and Partition Tolerance — all three at once.
- 🔹 CP → Consistency + Partition Tolerance
- 🔹 AP → Availability + Partition Tolerance
- 🔹 CA → Consistency + Availability
- From banking & payments to social media, e-commerce, and analytics, understanding CAP helps you make better system design decisions.

---

<a id="q-678" name="q-678"></a>
### Question 678: Still querying millions of rows the hard way?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1435842305055223/)* · [⬆ Top](#top)

- Learn SQL Data Partitioning and make your queries faster, databases scalable, and maintenance easier. 💻⚡
- In this reel, you'll learn:
- What partitioning is
- Range, List, Hash & Composite Partitioning
- Real SQL examples ✅ Best practices & interview tips.

---

<a id="q-679" name="q-679"></a>
### Question 679: How do you use Docker Volumes?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1271591192699587/)* · [⬆ Top](#top)

- Store database files in a Docker volume instead of inside the container.
- Docker volumes exist independently of containers, so even if a container is deleted, the database data remains safe and can be attached to a new container.
- Mount Persistent Storage
- Map a host directory or external storage (such as NFS, EBS, Azure Disk, or Persistent Disks) to the database container.
- This ensures that data is stored outside the container's writable layer and survives container recreation.
- Use Container Orchestration Persistent Volumes
- In Kubernetes, use Persistent Volumes (PV) and Persistent Volume Claims (PVC). These provide durable storage that remains available even if pods are restarted or deleted, ensuring application continuity.
- Implement Regular Backups
- Schedule automated database backups to external storage such as cloud object storage or a backup server. Backups protect against accidental deletion, corruption, or infrastructure failures and enable disaster recovery.
- Separate Application and Database Containers
- Keep the database in its own dedicated container with persistent storage, while the application runs in a separate container.
- This separation allows the application container to be updated or replaced without affecting the stored database data.
- Enable High Availability and Disaster Recovery
- Use database replication, snapshots, and monitoring to improve reliability. If a container or host fails, the database can be restored or switched to a replica with minimal downtime, ensuring business continuity.

---

<a id="q-680" name="q-680"></a>
### Question 680: How do you design a URL Shortening Service TinyURL ?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1021591307391877/)* · [⬆ Top](#top)

- Functional & Non-Functional Requirements
- Functional Requirements:
- Generate a unique short URL for a given long URL.
- Redirect users from the short URL to the original URL.
- Support optional custom aliases and URL expiration.
- High availability (99.99% uptime).
- Low latency (redirection in milliseconds).
- Scalability to support billions of URLs.
- High reliability and fault tolerance.
- High-Level Architecture
- The client sends a long URL to the API server.
- The application server generates a unique short code using Base62 encoding or an ID generator.
- The mapping between the short code and long URL is stored in a distributed database.
- During redirection, the service looks up the short code (preferably from cache) and redirects the user to the original URL using an HTTP 301/302 response.
- Database Design
- Store mappings in a NoSQL database (e.g., Cassandra or DynamoDB) for horizontal scalability.
- Table Structure:
- ShortCode (Primary Key)
- ExpirationTime
- UserID (Optional)
- Partition data across multiple servers using consistent hashing to handle billions of records.
- Scalability & Performance
- Use Redis as a cache to store frequently accessed URL mappings and reduce database reads.
- Deploy multiple stateless application servers behind a Load Balancer to distribute traffic.
- Use database replication and sharding to scale storage and improve availability.
- Employ asynchronous logging and analytics to avoid impacting request latency.
- URL Generation Strategy
- Generate unique short URLs using Base62 encoding (A–Z, a–z, 0–9), allowing billions of unique combinations with short strings.
- Alternatively, use distributed ID generators (e.g., Snowflake IDs) to avoid collisions.
- Validate uniqueness before storing the mapping.
- Support custom aliases by checking availability before assignment.

---

[⬅ Prev: Page 6](02-databases-sql-nosql-query-optimization-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 8 ➡](02-databases-sql-nosql-query-optimization-p3.md)
