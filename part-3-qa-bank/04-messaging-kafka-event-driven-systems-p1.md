<a id="top"></a>
# 4. Messaging, Kafka & Event-Driven Systems (Part 1 of 2)

[⬅ Prev: Page 11](03-caching-redis-high-performance-storage-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 13 ➡](04-messaging-kafka-event-driven-systems-p2.md)

- **Page:** 12 of 33 | **Questions:** `Q1005–Q1104` (100 Q&As)
- **Topic Parts:** **Part 1 (`Q1005–1104`)** · [Part 2 (`Q1105–1136`)](04-messaging-kafka-event-driven-systems-p2.md)

<details>
<summary><strong>📑 Questions on This Page (Q1005–Q1104)</strong> — click to expand jump links</summary>

1005. [Question 1005: Can Kafka guarantee no duplicate messages?](#q-1005)
1006. [Question 1006: 🎬 System Design Series Episode 49 — 😱 Can Kafka lose messages?](#q-1006)
1007. [Question 1007: Aapke system mein DLQ monitoring hai?](#q-1007)
1008. [Question 1008: As an Engineering Leader, how would you decide whether to introduce asynchronous communication?](#q-1008)
1009. [Question 1009: How would you design a system that processes millions of events without losing data during failures?](#q-1009)
1010. [Question 1010: Redis Streams vs Kafka — what’s the actual difference?](#q-1010)
1011. [Question 1011: Does Kafka delete messages after consumption?](#q-1011)
1012. [Question 1012: Your application sends an email only once, but the customer receives it three times. How is that possible?](#q-1012)
1013. [Question 1013: Your payment succeeds, but the order service goes down immediately afterward. How would you ensure the orde...](#q-1013)
1014. [Question 1014: What is Event-Driven Architecture in Microservices?](#q-1014)
1015. [Question 1015: How do you fix slow synchronous checkout flows using job queues?](#q-1015)
1016. [Question 1016: how would you handle one million orders per second first no single database can take a million rights per s...](#q-1016)
1017. [Question 1017: What happens when a single API request has to do too many things?](#q-1017)
1018. [Question 1018: Ever wondered how Kafka decides which partition a message should go to?](#q-1018)
1019. [Question 1019: Does Kafka really guarantee message ordering?](#q-1019)
1020. [Question 1020: So how can Kafka let multiple services read the same message?](#q-1020)
1021. [Question 1021: Kafka ko kaise yaad rehta hai ki consumer ne kaunsa message read kar liya?](#q-1021)
1022. [Question 1022: to usse kaise pata chalta hai ki kaunsa message kahan rakhna hai?](#q-1022)
1023. [Question 1023: How do message queues prevent your system from crashing during traffic spikes?](#q-1023)
1024. [Question 1024: how do thousands of other servers know about it without calling each other directly?](#q-1024)
1025. [Question 1025: How do you ensure one notification channel Email, SMS, or Push failing doesn't affect the others?](#q-1025)
1026. [Question 1026: Kafka topic mein 3 partitions hain aur 10 consumers. Actually messages process kitne consumers karenge?](#q-1026)
1027. [Question 1027: What could happen when it restarts, and how would you prevent duplicate processing?](#q-1027)
1028. [Question 1028: Kafka delivered message. Service processed it. Then crashed. Message comes back. Why?](#q-1028)
1029. [Question 1029: so why do companies use Kafka for streaming but RabbitMQ for messaging?](#q-1029)
1030. [Question 1030: Logs bolte: ✅ SUCCESS — 😳 but data gayab?](#q-1030)
1031. [Question 1031: Have you ever faced a scary production incident?](#q-1031)
1032. [Question 1032: Your microservices are generating duplicate events, causing incorrect account balances. How would you preve...](#q-1032)
1033. [Question 1033: Preventing Timeouts and Duplicate Jobs with Asynchronous Background Architecture](#q-1033)
1034. [Question 1034: 🤖 AI INTERVIEW CHALLENGE — How would you make this reliable?](#q-1034)
1035. [Question 1035: Synchronizing Downstream Systems With Change Data Capture CDC](#q-1035)
1036. [Question 1036: Distributed Systems Question: How do you troubleshoot and resolve Kafka consumer lag in production?](#q-1036)
1037. [Question 1037: One of the most common Kafka interview questions: — What is ACKS in Kafka?](#q-1037)
1038. [Question 1038: One of the most practical Kafka interview questions: — What is an Idempotent Consumer?](#q-1038)
1039. [Question 1039: Most important interview question what is Kafka?](#q-1039)
1040. [Question 1040: One of the most practical Kafka interview questions: — What is Rebalancing?](#q-1040)
1041. [Question 1041: A common Kafka interview question: — What is Consumer Lag?](#q-1041)
1042. [Question 1042: What is Dead Letter Queue DLQ and why is it used?](#q-1042)
1043. [Question 1043: Event Sourcing — What is event sourcing?](#q-1043)
1044. [Question 1044: What is MQ Message Queue and how does it work?](#q-1044)
1045. [Question 1045: When should you commit the consumer offset?](#q-1045)
1046. [Question 1046: Does increasing partitions always improve performance?](#q-1046)
1047. [Question 1047: Why do we need Replication Factor 1?](#q-1047)
1048. [Question 1048: Why is Kafka so fast even though it writes everything to disk?](#q-1048)
1049. [Question 1049: Why does Kafka use partitions instead of putting all messages into one queue?](#q-1049)
1050. [Question 1050: Why do message queues guarantee at-least-once delivery instead of exactly-once?](#q-1050)
1051. [Question 1051: Why do companies like Netflix, Uber, Amazon, and LinkedIn use Apache Kafka?](#q-1051)
1052. [Question 1052: What is Software Engineering Interview: Webhooks, and how does it work?](#q-1052)
1053. [Question 1053: Okay, how does Kafka organize these events?](#q-1053)
1054. [Question 1054: Ever wondered what happens behind the scenes when you order food on Zomato?](#q-1054)
1055. [Question 1055: Think of it like a registered parcel delivery — How does it work and what are the key takeaways?](#q-1055)
1056. [Question 1056: Why not use MQ?](#q-1056)
1057. [Question 1057: What is Synchronous Communication REST / HTTP APIs , and how does it work?](#q-1057)
1058. [Question 1058: MQ = Asynchronous communication between producer and consumer — How does it work and what are the key takea...](#q-1058)
1059. [Question 1059: Fault tolerance is not about preventing failure - it’s about designing systems that fail gracefully without...](#q-1059)
1060. [Question 1060: Live GPS streaming → Driver apps send location every few seconds via Kafka / PubSub — How does it work and ...](#q-1060)
1061. [Question 1061: What is Synchronous Communication, and how does it work?](#q-1061)
1062. [Question 1062: Example: A checkout screen asking a service → “Is this item in stock?](#q-1062)
1063. [Question 1063: Day 6/365 days — To design a microservice that needs data from other services without tight coupling — How ...](#q-1063)
1064. [Question 1064: How do Swiggy or Zomato show your delivery partner moving live on the map?](#q-1064)
1065. [Question 1065: 99% of developers get this wrong — Did you get it right?](#q-1065)
1066. [Question 1066: Rapido shows — 🔴 Why Show Rejections?](#q-1066)
1067. [Question 1067: What is Immediate Incident Assessment, and how does it work?](#q-1067)
1068. [Question 1068: How do you publish Every Order State Change as an Event?](#q-1068)
1069. [Question 1069: What is Understand the messaging pattern, and how does it work?](#q-1069)
1070. [Question 1070: Check the Producer Logs and Kafka Send Result — How does it work and what are the key takeaways?](#q-1070)
1071. [Question 1071: How do you use Order ID as the Kafka Message Key?](#q-1071)
1072. [Question 1072: What is Prevents Duplicate Messages, and how does it work?](#q-1072)
1073. [Question 1073: What is Increase Producer Message Size, and how does it work?](#q-1073)
1074. [Question 1074: What is Network Latency or Connectivity Issues, and how does it work?](#q-1074)
1075. [Question 1075: What is Topic Structure, and how does it work?](#q-1075)
1076. [Question 1076: What is Enable Exactly-Once Semantics EOS , and how does it work?](#q-1076)
1077. [Question 1077: How do you create an Outbox Table in MySQL?](#q-1077)
1078. [Question 1078: What is Asynchronous Message Processing Kafka , and how does it work?](#q-1078)
1079. [Question 1079: What is What Does It Indicate, and how does it work?](#q-1079)
1080. [Question 1080: How do you identify the Largest Topics?](#q-1080)
1081. [Question 1081: What is Increase Message Retention Period, and how does it work?](#q-1081)
1082. [Question 1082: What is Increase the Number of Consumers, and how does it work?](#q-1082)
1083. [Question 1083: What is Decouple Onboarding and Notification, and how does it work?](#q-1083)
1084. [Question 1084: How do you use Separate Topics for Critical Events?](#q-1084)
1085. [Question 1085: What is Increase Consumer Parallelism, and how does it work?](#q-1085)
1086. [Question 1086: Check if an immediate response is required — How does it work and what are the key takeaways?](#q-1086)
1087. [Question 1087: What is Kafka interview coming up, and how does it work?](#q-1087)
1088. [Question 1088: How would you queue requests when a downstream service is unavailable for several hours without losing data?](#q-1088)
1089. [Question 1089: What is Still confused about Kafka, and how does it work?](#q-1089)
1090. [Question 1090: What is Define a Retention Policy, and how does it work?](#q-1090)
1091. [Question 1091: What is Increase max.poll.interval.ms, and how does it work?](#q-1091)
1092. [Question 1092: What is Define a Clear Processing Order, and how does it work?](#q-1092)
1093. [Question 1093: What is Add a Priority Attribute to Events, and how does it work?](#q-1093)
1094. [Question 1094: How do you use Feature Flags Feature Toggles ?](#q-1094)
1095. [Question 1095: What is Analyze the Root Cause First, and how does it work?](#q-1095)
1096. [Question 1096: How do you use REST when an immediate response is required?](#q-1096)
1097. [Question 1097: How do you use Asynchronous Processing?](#q-1097)
1098. [Question 1098: How do you use Message Acknowledgment ACK Properly?](#q-1098)
1099. [Question 1099: How do you implement Exponential Backoff?](#q-1099)
1100. [Question 1100: What is Verify Consumer Commit Configuration, and how does it work?](#q-1100)
1101. [Question 1101: Kafka Producer Throughput Tuning High Hardware Capacity, Low Throughput — How does it work and what are the...](#q-1101)
1102. [Question 1102: What is Producer Retries After Timeout, and how does it work?](#q-1102)
1103. [Question 1103: If you want to become a backend engineer, learn Kafka — How does it work and what are the key takeaways?](#q-1103)
1104. [Question 1104: What is Event Ingestion Layer Webhook Gateway , and how does it work?](#q-1104)

</details>

---

<a id="q-1005" name="q-1005"></a>
### Question 1005: Can Kafka guarantee no duplicate messages?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/26997021343303698/)* · [⬆ Top](#top)

One of the most frequently asked Kafka interview questions:
The answer is:
It depends.
By default Kafka provides At-Least-Once Delivery, meaning duplicate...

---

<a id="q-1006" name="q-1006"></a>
### Question 1006: 🎬 System Design Series Episode 49 — 😱 Can Kafka lose messages?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/869334829589546/)* · [⬆ Top](#top)

🎬 System Design Series | Episode 49

😱 Can Kafka lose messages?

One of the most asked Kafka interview questions.

The answer is YES... but only if Kafka isn't configured correctly.

In this episode, you'll learn:
✅ Why Kafka can lose messages
✅ What acks=0, acks=1, and acks=all mean
✅ Which setting is used in production
✅ Interview-ready explanation in under 60 seconds

💬 Question: Which acks value do you use in production and why?

Keywords: Kafka, Apache Kafka, Kafka interview questions, Kafka message loss, Kafka acks, acks=0, acks=1, acks=all, Kafka producer, backend engineering, system design, distributed systems, microservices, software engineering, scalable systems, tech interview, backend developer, Java, Node.js, production systems, interview preparation.

---

<a id="q-1007" name="q-1007"></a>
### Question 1007: Aapke system mein DLQ monitoring hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/4093807610910397/)* · [⬆ Top](#top)

Users ko success response mil raha tha...
but backend orders process hi nahi kar raha tha.

500,000 customer orders Dead Letter Queue (DLQ) mein chale gaye —
aur 2 hafton tak kisi ko pata bhi nahi chala.

Real production engineering lessons:
✅ DLQ handling
✅ Retry mechanisms
✅ Queue monitoring
✅ RabbitMQ / Kafka concepts
✅ System design interview prep

Aapke system mein DLQ monitoring hai? 👀

---

<a id="q-1008" name="q-1008"></a>
### Question 1008: As an Engineering Leader, how would you decide whether to introduce asynchronous communication?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1622725085871539/)* · [⬆ Top](#top)

🔥 Scenario-Based Architecture & Engineering Leadership Question

Interviewer:
Your engineering team wants to introduce Kafka between two services because the current synchronous API is becoming slow. Another team argues that Kafka will add unnecessary complexity.

As an Engineering Leader, how would you decide whether to introduce asynchronous communication?

💡 Answer

I would first understand why the synchronous call is becoming a problem rather than assuming Kafka is the solution.

I’d evaluate:

- Does the caller need an immediate response?
- Can the operation tolerate eventual consistency?
- What happens if the downstream service is unavailable?
- Is the workload bursty?
- Do multiple consumers need the same event?
- Do we need buffering or replay?
- Can the team operate Kafka reliably?

Synchronous
Service A ─────→ Service B
Immediate Response
Asynchronous
Service A → Kafka → Service B
→ Service C
→ Service D

If the workflow doesn’t require an immediate response and benefits from decoupling, buffering, fan-out, or independent processing, asynchronous messaging may be the better architecture.

But if the operation requires an immediate, strongly consistent response, adding Kafka may simply introduce unnecessary complexity.

🎯 Leadership Insight

A strong engineering leader doesn’t choose Kafka because it’s scalable or popular.

The decision should be based on the business workflow, consistency requirements, failure model, and operational cost.

👉 Key concept:
Business Requirement → Communication Model → Trade-offs → Architecture Decision

---

<a id="q-1009" name="q-1009"></a>
### Question 1009: How would you design a system that processes millions of events without losing data during failures?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1119385917590453/)* · [⬆ Top](#top)

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: How would you design a system that processes millions of events without losing data during failures?

🎯 Scenario: Your Java-based banking platform consumes Kafka events for transactions, notifications, and account updates. During a production outage, consumers restart, processing slows down, and the business team worries that some events may be lost.

💡 How would you design reliable event processing?

1️⃣ Durable Messaging: Configure Kafka replication and appropriate producer acknowledgments to reduce the risk of losing acknowledged events.

2️⃣ Safe Offset Management: Commit consumer offsets only after the corresponding business operation has been successfully processed.

3️⃣ Idempotent Processing: Prevent duplicate business effects when Kafka redelivers events after a restart.

4️⃣ Retry & Dead-Letter Topics: Retry transient failures with backoff and route repeatedly failing events for investigation.

5️⃣ Monitoring & Recovery: Track consumer lag, processing failures, dead-letter volume, and recovery progress.

🏗️ Architecture Flow:

**Flow:** `Producer → Replicated Kafka Topic → Consumer → Database → Retry / Dead-Letter Topic`

🎯 Engineering Leader Insight: Reliable event processing is not just about Kafka configuration. It requires durable messaging, safe offset management, idempotency, and operational recovery procedures.

💬 YOUR TURN — INTERVIEW CHALLENGE!

Your consumer updates the database successfully but crashes before committing the Kafka offset. What happens when it restarts?

A) Kafka automatically rolls back the database update
B) The event may be delivered again
C) Kafka deletes the event immediately
D) The event is guaranteed never to be processed again

---

<a id="q-1010" name="q-1010"></a>
### Question 1010: Redis Streams vs Kafka — what’s the actual difference?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/28486999167595657/)* · [⬆ Top](#top)

Both can:
✅ Stream messages
✅ Support consumer groups
✅ Process messages later

So why would you choose one over the other?

The key difference is **architecture and scale**.

🔴 **Redis Streams** → Redis data structure, useful when Redis is already part of your system and you need simple event streaming.

🔵 **Kafka** → Distributed event streaming platform, designed for high-scale event processing with topics, partitions and consumer groups.

And in an interview, don’t just say:

❌ “Kafka is more scalable.”

Instead, explain **why** you would choose one based on:
→ Scale
→ Architecture
→ Requirements

**Same problem. Different architecture. 🚀**

---

<a id="q-1011" name="q-1011"></a>
### Question 1011: Does Kafka delete messages after consumption?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/2060269948247211/)* · [⬆ Top](#top)

One of the most misunderstood Kafka concepts:
The answer is NO.
Kafka retains messages based on configured retention policies.
This allows:
✅ Message...

---

<a id="q-1012" name="q-1012"></a>
### Question 1012: Your application sends an email only once, but the customer receives it three times. How is that possible?

> *Source: [Cake Port](https://www.facebook.com/reel/1093706839846286/)* · [⬆ Top](#top)

Day 124 / 365 – Backend Interview Series🚀
Q: Your application sends an email only once, but the customer receives it three times. How is that possible?
.
What Actually Happens?
Your application may execute the email-sending code only once — but that doesn't guarantee the email is delivered only once.
.
In a distributed system, retries, timeouts, duplicate messages, or provider-level retries can cause the same email to be delivered multiple times.
.
❌ “The code ran once” ≠ “the email was delivered once.”
❌ A timeout doesn't always mean the email wasn't sent.
.
How Can This Happen?
1️⃣ Timeout After Successful Send
↳ Your service sends the email successfully, but the email provider's response times out. Your service assumes it failed and retries.
.
2️⃣ Message Queue Redelivery
↳ A worker processes the message but crashes before acknowledging it. The queue delivers the same message again.
.
3️⃣ Consumer Retry
↳ The email operation succeeds, but the worker throws an exception afterward. The message is retried.
.
4️⃣ Multiple Consumers / Duplicate Jobs
↳ A scheduler, queue, or distributed worker system can accidentally create or process the same job more than once.
.
5️⃣ Email Provider Retries
↳ The provider may retry delivery when downstream mail servers temporarily fail or don't acknowledge delivery correctly.
.
----
How Would You Prevent It?
1️⃣ Use an idempotency key
↳ Generate a unique ID for each email event, such as order-123-confirmation.
.
2️⃣ Store delivery state
↳ Keep the event ID and processing status in a database so duplicate jobs can be detected.
.
3️⃣ Make the consumer idempotent
↳ If the same event arrives again, detect that it was already processed instead of sending another email.
.
4️⃣ Use an outbox pattern
↳ Store the business event and its email intent reliably so retries don't create uncontrolled duplicate jobs.
.
5️⃣ Understand provider guarantees
↳ Your application can make its own processing idempotent, but exactly-once email delivery cannot generally be guaranteed end-to-end.
.
----
Production Rule:
Design email/event processing for at-least-once delivery —

---

<a id="q-1013" name="q-1013"></a>
### Question 1013: Your payment succeeds, but the order service goes down immediately afterward. How would you ensure the orde...

> *Source: [Cake Port](https://www.facebook.com/reel/1387362242860908/)* · [⬆ Top](#top)

**Full Question:** Your payment succeeds, but the order service goes down immediately afterward. How would you ensure the order isn't lost?

Day 120 / 365 – Backend Interview Series🚀
Q: Your payment succeeds, but the order service goes down immediately afterward. How would you ensure the order isn't lost?
.
What Actually Happens?
Imagine this flow:
Payment Service → Order Service
.
Payment succeeds ✅
.
💥 Order Service crashes before the order is saved.
.
Now the customer has paid, but there is no confirmed order.
.
How Would You Design It?
1️⃣ Don't Depend on a Synchronous Call:
Don't make payment success depend on the Order Service being available at that exact moment.
.
2️⃣ Use the Outbox Pattern:
The Payment Service stores the payment result and an OrderCreated event in the same database transaction.
.
This prevents the payment record and event from getting out of sync.
.
3️⃣ Publish Through a Message Broker:
A background publisher (polling the outbox table, or CDC via Debezium) sends the event to Kafka/RabbitMQ.
.
If the Order Service is down, the message remains available for processing later. .
.
4️⃣ Order Service Processes When It Recovers:
Once the Order Service is back, it consumes the event and creates the order.
.
5️⃣ Make Processing Idempotent:
Message brokers guarantee at-least-once delivery, so the same event can arrive more than once.
.
The Order Service must not create duplicate orders — use a unique event/order ID to safely deduplicate.
.
6️⃣ Handle Permanent Failures:
After configured retries with backoff, move failed messages to a Dead Letter Queue (DLQ) for investigation and recovery.
.
7️⃣ Add a Compensating Transaction:
If the order can never be created (e.g., item permanently out of stock), don't let the payment sit unresolved.
.
Trigger a compensating action — refund or reverse the payment — so money and order state stay consistent.
.
---
Production Rule:
Never rely on a single synchronous call for a critical business workflow.
.
Use durable events + retries + idempotent processing + compensation for reliable communication between services.
.
🔁 Follow backendMorphism for Day 121 / 365

---

<a id="q-1014" name="q-1014"></a>
### Question 1014: What is Event-Driven Architecture in Microservices?

> *Source: [Cake Port](https://www.facebook.com/reel/1273965038258993/)* · [⬆ Top](#top)

Day 15 / 365 – Backend Interview 🚀

Q: What is Event-Driven Architecture in Microservices?
👉 Many developers think:
Services should directly call each other ❌
💀 That creates tight coupling and scaling issues.
.
✅ What is Event-Driven Architecture?
Event-Driven Architecture means:
👉 Services communicate by publishing and consuming events instead of calling each other directly.
.
🔁 How it works
1️⃣ A service performs an action
2️⃣ It publishes an event (e.g., “Order Created”)
3️⃣ Event is sent to a message broker (Kafka, RabbitMQ)
4️⃣ Other services consume the event and act accordingly.
.
💻 Real Example
👉 E-commerce system:
When order is created:
Order Service → publishes event: “Order Created”
.
Then automatically: • Payment Service processes payment 💳
• Inventory Service updates stock 📦
• Notification Service sends message 📩
.
👉 No direct calls between services
.
⚡ Why we use it
• Loose coupling between services ✅
• Better scalability 🚀
• Easy to add new services
• Fault tolerant (one service failure doesn’t break others)
.
.
❌ Without Event-Driven
Service A → calls Service B → calls Service C
👉 Chain dependency → system becomes fragile
.
.
🎯 Key Point
👉 No direct communication → only events
.
💡 Think of it like YouTube notification system
👉 You upload video → event triggered
.
.
🔁 Share with your developer friends

---

<a id="q-1015" name="q-1015"></a>
### Question 1015: How do you fix slow synchronous checkout flows using job queues?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1023424417217241/)* · [⬆ Top](#top)

A 12-second checkout usually happens not because payment processing is slow, but because post-payment tasks (such as sending confirmation emails) are chained synchronously onto the HTTP request.

1. **Separate the response from background work:** Return the checkout confirmation immediately once the payment succeeds, and offload all non-critical follow-up tasks.
2. **Add a background job queue:** Process tasks like receipt emails asynchronously and independently of the user request. If an email fails, the checkout still succeeds and the queue automatically retries without impacting the user.
3. **Monitor the queue:** A job failing silently in a queue is worse than failing in the request. Log every failed job and configure alerts when failure rates spike.

**Key Takeaway:**
Stop chaining post-payment tasks synchronously—pair fast responses with reliable, actively monitored background queues.

---

<a id="q-1016" name="q-1016"></a>
### Question 1016: how would you handle one million orders per second first no single database can take a million rights per s...

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1728168845536526/)* · [⬆ Top](#top)

**Full Question:** how would you handle one million orders per second first no single database can take a million rights per second It will fall over so you ne?

Interview questions #3

[Audio Transcript]
Interview question how would you handle one million orders per second first no single database can take a million rights per second It will fall over so you never write directly put a message queue like Kafka in front Kafka just depends orders to a log It absorbs the spikes so the database sees a steady flow next split the work partition orders by order ID So each partition handles one slice each partition has its own workers and writes to its own database shard need more speed add Partitions and workers that is horizontal scaling keep the API server stateless behind a load balancer so you can add servers anytime keep hot data like stock counts And it is so you are not hitting the database every time the trade-off orders become eventually consistent the user sees order placed a moment Before it is written real example LinkedIn runs Kafka at over seven trillion messages a day So the answer is queue the rights with Kafka partition by order ID and scale workers and shards horizontally save this for your next interview

---

<a id="q-1017" name="q-1017"></a>
### Question 1017: What happens when a single API request has to do too many things?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1746138639826880/)* · [⬆ Top](#top)

System Design Series — EP 09

What happens when a single API request has to do too many things?

Imagine a student registering for an event on CampusHub. The backend needs to:

Save the registration
Send an email
Send a notification
Update analytics
Update recommendations

Should the user wait for all of this to finish?

This is where Message Queues and Asynchronous Processing become useful.

In this episode, we build the concept from the problem and understand how message queues fit into a real system design.

🚀 What you'll learn

— Introduction
— The problem with synchronous processing
— Critical vs background work
— Synchronous vs asynchronous processing
— Producer → Queue → Consumer
— Decoupling services
— Pace matching & buffering
— Point-to-Point messaging
— Retries, backoff & Dead Letter Queue
— Duplicate processing & idempotency
— Message ordering
— Queue growth & scaling consumers
— Message Queue trade-offs
— Complete CampusHub architecture

💡 Key concepts
Message Queue
Producer and Consumer
Asynchronous Processing
Synchronous vs Async
Decoupling
Pace Matching
Point-to-Point
Pub/Sub
Retries
Dead Letter Queue
Duplicate Processing
Idempotency
Message Ordering
Queue Backlog
Consumer Scaling
🏗️ CampusHub System Design Series

📚 Previous Episodes

EP06 — Database Replication
https://youtu.be/H-UqWeOHlFs?si=P47Uyzj6nYKd8yRw

EP07 — Database Partitioning vs Sharding vs Replication
https://youtu.be/KtDsGx_Zq3g?si=FfZRgF6ZS79gYeHk

🚀 System Design Series Playlist

We are building one system step-by-step instead of learning isolated concepts.

EP01 — Scalability
EP02 — Load Balancer
EP03 — Active-Active vs Active-Passive Load Balancer
EP04 — DNS vs Load Balancer
EP05 — Database Scaling
EP06 — Database Replication
EP07 — Partitioning vs Sharding vs Replication
EP08 — Caching
EP09 — Message Queue ← You are here

Next:

EP10 — System Design Interview Framework

After that, we'll start solving actual System Design interview problems.

---

<a id="q-1018" name="q-1018"></a>
### Question 1018: Ever wondered how Kafka decides which partition a message should go to?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1034233915861942/)* · [⬆ Top](#top)

It's not random. Kafka uses a simple formula:

Message Key → Hash → Hash % Total Partitions → Partition

This ensures that messages with the same key always go to the same partition, preserving ordering and enabling scalable event processing.

If you're learning Kafka, System Design, or Backend Development, this is one concept you shouldn't miss.

---

<a id="q-1019" name="q-1019"></a>
### Question 1019: Does Kafka really guarantee message ordering?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1089028503782822/)* · [⬆ Top](#top)

Most developers answer "Yes."

But that's only partially correct.

In this episode, you'll learn:
✅ Why message order breaks in production
✅ Why different partitions change everything
✅ How Message Keys maintain ordering
✅ The exact interview answer every backend engineer should know

If you're preparing for system design interviews or working with Kafka in production, this is a concept you can't miss.

💬 Question:
Can Kafka guarantee message ordering across multiple partitions?
Answer in the comments 👇

Kafka, Apache Kafka, Kafka message ordering, Kafka partitions, Kafka producer, Kafka consumer, Kafka message key, Kafka interview questions, System Design, Distributed Systems, Backend Engineering, Software Engineering, Microservices, Event Driven Architecture, Kafka Ordering, Kafka Tutorial, Production Bugs, Kafka Concepts, Tech Interview, Backend With Sushil

---

<a id="q-1020" name="q-1020"></a>
### Question 1020: So how can Kafka let multiple services read the same message?

> *Source: [DarpanSharma](https://www.facebook.com/reel/899639629537004/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“In a normal queue, once someone takes a message, it’s gone. So how can Kafka let multiple services read the same message?”

🧠 BEGINNER EXPLANATION
Imagine a classroom notice board.
When a notice is pinned:
• Student reads it
• Teacher reads it
• Admin reads it
The notice doesn’t disappear after the first person reads it.
Now compare that to a token counter system:
One person takes the token.
It’s gone.
Traditional queues remove messages after consumption.
Kafka doesn’t remove them immediately.
It keeps them like a log on a board.

⚙️ TECHNICAL BREAKDOWN
🔹 Traditional Queue
• Message delivered to one consumer
• Once acknowledged → deleted
• Other consumers never see it
Model = push + remove.
🔹 Kafka
• Messages stored in partitions as an append-only log
• Messages are NOT deleted after read
• Each consumer tracks its own offset
• Multiple consumers can read independently
Model = read + track position.
So:
Consumer A reads from offset 10
Consumer B reads from offset 10
Message stays.
Deletion is time-based (retention policy), not read-based.

🚀 SYSTEM LEVEL INSIGHT
Why this is powerful:
• Multiple services can react to same event
• Easy replay of old events
• Fault tolerance
• Event-driven architecture becomes scalable
Example:
OrderPlaced event →
Inventory Service reads it
Notification Service reads it
Analytics Service reads it
Same message. Different systems.
Trade-off:
• Storage management required
• Retention tuning matters
• Consumers must manage offsets correctly
Kafka isn’t just a queue.
It’s a distributed commit log.

🎯 INTERVIEW FLEX
Traditional queues delete messages upon consumption, whereas Kafka persists messages in an append-only log and allows consumers to track their own offsets independently.

🔥 FINAL TRUTH
Queues remove messages.
Kafka remembers them.
Share with someone who thinks Kafka is “just a message queue.”

---

<a id="q-1021" name="q-1021"></a>
### Question 1021: Kafka ko kaise yaad rehta hai ki consumer ne kaunsa message read kar liya?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1057925417191289/)* · [⬆ Top](#top)

Is reel mein samjho Kafka Offsets — woh mechanism jo Kafka ko batata hai ki consumer kahan tak messages read kar chuka hai aur restart hone ke baad wahi se processing kaise continue hoti hai.

💡 Interview Tip:
Har Partition ka apna alag Offset hota hai. Offset poore Topic ka nahi hota. Ye concept Kafka interviews aur real-world distributed systems dono mein bahut important hai.

Agar ye concept clear ho gaya, to Kafka Consumer Groups, Rebalancing aur Offset Commit samajhna bahut easy ho jayega.

😨 Next Episode: Agar Consumer Offset save hone se pehle hi crash ho jaye, to kya hoga?

Keywords: Kafka, Kafka Offsets, Apache Kafka, Kafka Consumer, Kafka Consumer Group, Kafka Partition, Offset Commit, Auto Commit, Manual Commit, Distributed Systems, Event Driven Architecture, Event Streaming, Backend Engineering, System Design, Microservices, Scalable Systems, Software Engineering, Tech Interview, Backend Developer, Java, Spring Boot, Node.js, NestJS, High Level Design, HLD, Low Level Design, LLD, Coding Interview, Production Systems, Engineering Explained.

---

<a id="q-1022" name="q-1022"></a>
### Question 1022: to usse kaise pata chalta hai ki kaunsa message kahan rakhna hai?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1018963590766852/)* · [⬆ Top](#top)

🚀 EP43 | Kafka Mini Series

Kafka ke paas agar 1 crore messages aa jaye... to usse kaise pata chalta hai ki kaunsa message kahan rakhna hai? 🤯

Answer hai Kafka Topics.

Har type ke message ka apna Topic hota hai:
🛒 order-created
💳 payment-successful
👤 user-registered

Isse messages organized rehte hain aur services sirf wahi events read karti hain jo unhe chahiye.

Lekin... 🤔

Agar ek hi Topic mein 100 crore messages aa jaye... to Kafka slow nahi ho jayega?

⚡ Next Episode: Kafka Partitions

💬 Question: Agar aapko Orders aur Payments ke liye Kafka use karna ho, to kitne Topics banaoge?

Keywords: Kafka, Apache Kafka, Kafka Topics, System Design, Event Driven Architecture, Microservices, Distributed Systems, Backend Development, Software Engineering, Java, Spring Boot, Node.js, NestJS, Scalable Systems, Kafka Tutorial, Tech Reels

---

<a id="q-1023" name="q-1023"></a>
### Question 1023: How do message queues prevent your system from crashing during traffic spikes?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1289551519704653/)* · [⬆ Top](#top)

🔥 INTERVIEWER:

🧠 BEGINNER EXPLANATION
Imagine a restaurant kitchen.
If 1,000 customers rush in at once and shout orders directly to the chef, the kitchen collapses.
Instead, the waiter writes orders on a queue of tickets.
The chef processes them one by one at a manageable speed.
The queue absorbs the rush.
Software systems use the same idea.

⚙️ TECHNICAL BREAKDOWN
Without a queue:

Users → API → Database
Traffic spike → thousands of requests → system overload.
With a queue:

Users → API → Message Queue → Workers → Database
Now:
1️⃣ API quickly stores tasks in the queue
2️⃣ Workers process tasks gradually
3️⃣ System stays stable even during spikes
Popular queue systems:
Kafka
RabbitMQ
AWS SQS
Redis Streams

🚀 SYSTEM LEVEL INSIGHT
Queues decouple producers and consumers.
This allows:
load buffering
asynchronous processing
horizontal worker scaling
So when traffic spikes, tasks wait in the queue instead of crashing the system.

🎯 INTERVIEW FLEX
Message queues improve system resilience by buffering incoming requests and allowing worker services to process tasks asynchronously at a controlled rate.

🔥 FINAL TRUTH
Queues don’t reduce traffic.
They control how fast your system processes it.

---

<a id="q-1024" name="q-1024"></a>
### Question 1024: how do thousands of other servers know about it without calling each other directly?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1588245715760238/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If one server updates data... how do thousands of other servers know about it without calling each other directly?”

🧠 BEGINNER EXPLANATION
Imagine a school with thousands of classrooms.
If the principal changes the exam date,
he doesn’t call every classroom one by one.
Instead:
He announces it through a central system.
Every classroom hears the announcement
and updates the notice board.
Servers work similarly.
They don’t individually call each other.
They publish updates to a shared system.
Everyone listening updates themselves.

⚙️ TECHNICAL BREAKDOWN
In large apps:
There are usually:
• Multiple app servers
• One or more databases
• Message brokers or event systems
When data changes:

1️⃣ One server writes the update to the database.
2️⃣ The database or service publishes an event
like: “UserProfileUpdated.”
4️⃣ When they receive the event,
they refresh their cache or update local data.
This is done using:
• Message queues
• Replication mechanisms
No direct server-to-server communication needed.

🚀 SYSTEM LEVEL INSIGHT
Why this works:
• Central coordination (DB or broker)
• Asynchronous event propagation
• Caching + invalidation
• Replication between databases
But here’s the twist:
It’s rarely truly “instant.”
It’s usually:
Eventual consistency.
Meaning:
Updates spread very fast...
but not at the exact same millisecond everywhere.
Trade-off:
Strong consistency = slower
Event-driven propagation = faster but slightly delayed
Engineering chooses balance.

🎯 INTERVIEW FLEX
Distributed systems maintain synchronization using centralized data stores, replication mechanisms, and publish-subscribe messaging patterns to propagate state changes efficiently.
Most systems rely on eventual consistency rather than perfectly simultaneous updates.

🔥 FINAL TRUTH
Servers don’t constantly talk to each other.
They listen to shared updates.

---

<a id="q-1025" name="q-1025"></a>
### Question 1025: How do you ensure one notification channel Email, SMS, or Push failing doesn't affect the others?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1786016259486936/)* · [⬆ Top](#top)

Q: How do you ensure one notification channel (Email, SMS, or Push) failing doesn't affect the others?
✅ Answer:
Design the system using independent, event-driven services.
API Gateway receives the notification request.
Publish the request to a message broker (Kafka/RabbitMQ).
Create separate queues/topics for Email, SMS, and Push.
Each channel has its own microservice that consumes messages independently.
Use retry with exponential backoff for temporary failures.
Send failed messages to a Dead Letter Queue (DLQ) for later processing.
Implement Circuit Breaker to isolate unhealthy providers.
Monitor each channel with metrics, logs, and alerts.
💡 Result: If the Email provider is down, SMS and Push continue processing without interruption, making the system highly resilient and fault-tolerant.
Follow EcoGrowthPath for more Java, System Design & AI interview content! 🚀

---

<a id="q-1026" name="q-1026"></a>
### Question 1026: Kafka topic mein 3 partitions hain aur 10 consumers. Actually messages process kitne consumers karenge?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/2879481035757513/)* · [⬆ Top](#top)

🔥 Kafka Interview Trap

Interviewer: “Kafka topic mein 3 partitions hain aur 10 consumers. Actually messages process kitne consumers karenge?”

Candidate: “10.”

Aur interview wahi khatam ho gaya. 😅

But why?

Agar 10 consumers same consumer group mein hain aur topic mein sirf 3 partitions hain, toh maximum 3 consumers actively consume kar sakte hain.

Baaki consumers idle rahenge.

👉 Isliye Kafka mein consumers blindly increase karne se throughput nahi badhta.
Pehle check karo: partitions kitne hain?

More Consumers ≠ More Throughput 🚀

---

<a id="q-1027" name="q-1027"></a>
### Question 1027: What could happen when it restarts, and how would you prevent duplicate processing?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1371942291544387/)* · [⬆ Top](#top)

🚀 7 Kafka Concepts Every Backend Engineer Must Understand!

Kafka is more than a messaging system. Understanding how it manages partitions, offsets, consumers, replication and data cleanup is essential for designing reliable, scalable distributed systems.

Here are 7 important Kafka concepts explained visually:

1️⃣ Topic & Partition – Topics are divided into partitions, enabling parallel processing and higher throughput.

2️⃣ Offset – Every record has an offset within its partition. Reading a record doesn’t remove it.

3️⃣ Consumer Group – Consumers share partition ownership. When a consumer leaves, partitions can be reassigned.

4️⃣ Retention – Kafka can retain records based on time or size, even after consumers read them.

5️⃣ In-Sync Replicas (ISR) – Understand how leaders and sufficiently synchronized followers help maintain data durability.

6️⃣ Producer Acknowledgements –

- acks=0: No broker acknowledgement.
- acks=1: Leader acknowledgement.
- acks=all: Wait for all required in-sync replicas.

7️⃣ Compaction – Retains the latest surviving value for each key while cleaning up older values.

💡 Engineering Leader’s Tip:

Don’t just memorize Kafka configurations. Understand their impact on:

- Throughput and latency
- Message durability
- Consumer scalability
- Fault tolerance
- Data recovery

🎯 Interview Challenge:

Your Kafka consumer crashes after processing a message but before committing its offset.

What could happen when it restarts, and how would you prevent duplicate processing?

Think about offset management and idempotent processing.

---

<a id="q-1028" name="q-1028"></a>
### Question 1028: Kafka delivered message. Service processed it. Then crashed. Message comes back. Why?

> *Source: [Cake Port](https://www.facebook.com/reel/1563600851998730/)* · [⬆ Top](#top)

Day 77 / 365 – Backend Interview Series🚀
Q: Kafka delivered message. Service processed it. Then crashed. Message comes back. Why?
.
What Actually Happens: Kafka works on offset commit (ACK).
.
-----
Flow:
Message received
→ Service processes message
→ Offset committed (ACK)
→ Kafka marks message consumed
.
-----
Problem?
Service processed message successfully ✅
But crashed before offset commit 💀
.
Kafka thinks: “Offset not committed = message not processed”
.
So after restart, Kafka sends same message again.
.
Result:
❌ Duplicate order created
❌ Same payment processed twice
❌ Duplicate email/SMS sent
.
-----
Real Production Example:
Payment message received
→ Payment saved in DB ✅
→ Service crashed before ACK 💀
→ Kafka retries message
→ Payment processed again ❌
.
-----
Production Solution:-
1) Idempotency:
Before processing:
Check if event already handled.
.
if(alreadyProcessed(eventId)) {
return;
}
.
Process only once.
Ignore duplicate retry.
.
-----
2) Another Fix:
Commit offset only after successful processing.
Never commit before DB update.
.
-----
Production Rule:
Kafka guarantees at-least-once delivery, not exactly once.
Consumers must be idempotent.
.
-----
Interview One-Liner:
If service crashes before offset commit, Kafka redelivers the message. Prevent duplicate processing using idempotency.

---

<a id="q-1029" name="q-1029"></a>
### Question 1029: so why do companies use Kafka for streaming but RabbitMQ for messaging?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1079244104400242/)* · [⬆ Top](#top)

“Kafka and RabbitMQ both move messages between services...

🧠 BEGINNER EXPLANATION
Imagine two delivery systems.
RabbitMQ works like a courier.
A message is delivered to a worker and then removed from the system.
But Kafka works like a logbook.
Messages are stored in a long timeline, and multiple systems can read them whenever they want.
That difference changes everything.

⚙️ TECHNICAL BREAKDOWN
RabbitMQ
Traditional message queue.
Flow:
Producer → Queue → Consumer
Once consumed:
message removed
Best for:
• background jobs
• task queues
• request processing
• worker pipelines
Example:
send email
process payment
generate invoice

Kafka
Distributed event streaming platform.
Flow:
Producer → Topic → Consumers
Messages stay in the log for a configured time.
Multiple consumers can read the same message independently.
Example:
user login events
analytics pipelines
activity streams
real-time data processing

🚀 SYSTEM LEVEL INSIGHT
Key architectural difference:
RabbitMQ → message queue
Kafka → distributed event log
Kafka is optimized for:
• high throughput
• event replay
• streaming pipelines
• large-scale data ingestion
RabbitMQ is optimized for:
• reliable task delivery
• complex routing
• low-latency messaging

🎯 INTERVIEW FLEX
RabbitMQ is designed for reliable message delivery and task queues, while Kafka is built as a distributed commit log optimized for high-throughput event streaming and replay.

🔥 FINAl TRUT
RabbitMQ moves tasks.
Kafka records events.
That’s why they solve different problems.

---

<a id="q-1030" name="q-1030"></a>
### Question 1030: Logs bolte: ✅ SUCCESS — 😳 but data gayab?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1692535138430937/)* · [⬆ Top](#top)

SUCCESS... 😳 but data gayab?

Logs bolte: ✅ SUCCESS
Reality: ❌ DATA LOST

Reason?
👉 ACK before processing

Worker crash = message gone forever

Golden rule:
ACK after success + retries + DLQ

Keywords: queue bug, message queue, ACK issue, data loss, backend system design, kafka, redis queue, bullmq, nodejs backend

---

<a id="q-1031" name="q-1031"></a>
### Question 1031: Have you ever faced a scary production incident?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1863661548371528/)* · [⬆ Top](#top)

🚨 Monday morning. New feature launch hua... and suddenly production started dying 💀

Requests itni fast aa rahi thi ki consumers process hi nahi kar pa rahe the.

Exactly golgappa shop jaisa 😭
Customers continuously aa rahe hain... but serve slow ho raha hai.

Queue silently grow karti gayi... memory full... OOM killer activated... production almost unusable.

Isi liye senior engineers blindly infinite queues allow nahi karte.

Bounded queues, backpressure, DLQ, monitoring — production systems mein ye optional nahi hote.

Production bugs usually suddenly explode nahi karte... pehle silently grow karte hain 💀

Have you ever faced a scary production incident?

Keywords: backend engineering, queue overload, production issue, oom killer, nodejs, system design, backend developer, microservices, kafka, redis, rabbitmq, distributed systems, consumer lag, scalable systems, backend architecture

---

<a id="q-1032" name="q-1032"></a>
### Question 1032: Your microservices are generating duplicate events, causing incorrect account balances. How would you preve...

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4551421101742781/)* · [⬆ Top](#top)

**Full Question:** Your microservices are generating duplicate events, causing incorrect account balances. How would you prevent it?

🔥 SCENARIO-BASED SYSTEM DESIGN INTERVIEW CHALLENGE

Question: Your microservices are generating duplicate events, causing incorrect account balances. How would you prevent it?

🎯 Scenario: Your Java banking platform uses Kafka to process millions of financial events. During retries and consumer restarts, the same business event is processed multiple times, creating inconsistent balances.

💡 How would you solve this?

1️⃣ Unique Event ID: Assign a unique identifier to every business event.

2️⃣ Idempotent Consumer: Detect previously processed events and avoid applying the same business operation twice.

3️⃣ Atomic Database Transaction: Store the processed event and update the account balance in the same transaction.

4️⃣ Concurrency Control: Use optimistic locking or atomic database updates to prevent concurrent balance corruption.

5️⃣ Reconciliation: Regularly compare transaction records and account balances to detect inconsistencies.

🏗️ Architecture Flow:

Kafka Event → Deduplication → Atomic Balance Update → Audit & Reconciliation

🎯 Engineering Leader Insight: Reliable financial processing requires more than Kafka configuration. It requires idempotency, transactional consistency, concurrency control, and auditability.

💬 YOUR TURN — INTERVIEWERS, WHAT WOULD YOU CHOOSE?

Two consumers receive the same payment event simultaneously. Which mechanism is your strongest safeguard?

A) Redis cache check
B) Database unique constraint + atomic transaction
C) Kafka retries
D) Increasing the number of consumers

---

<a id="q-1033" name="q-1033"></a>
### Question 1033: Preventing Timeouts and Duplicate Jobs with Asynchronous Background Architecture

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1312427314398219/)* · [⬆ Top](#top)

Long-running tasks like generating a 45-second PDF export should be decoupled from the HTTP request-response cycle using an asynchronous job architecture.

1. **Return Immediately from the API:** Never execute heavy processing inside the request cycle. When the user triggers the export, create a job record and immediately return a job ID with status `processing` (around 200 ms response time) so the UI can show a progress indicator.
2. **Offload Execution to Background Workers:** Process the job asynchronously using a worker or queue system such as Inngest (well-suited for serverless), Trigger.dev, or BullMQ. Trigger execution via job events, configure automatic retries with exponential backoff on failures, and notify the user once complete.
3. **Enforce Idempotency Keys:** Attach a unique idempotency key to every request and check whether that key already exists before creating a new job. If the user clicks twice, the API returns the existing job rather than spawning duplicate work.

**Key Takeaway:** Move slow operations into event-driven background workers with idempotency keys to eliminate HTTP timeouts and duplicate jobs.

---

<a id="q-1034" name="q-1034"></a>
### Question 1034: 🤖 AI INTERVIEW CHALLENGE — How would you make this reliable?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1093148833594289/)* · [⬆ Top](#top)

🤖 AI INTERVIEW CHALLENGE

🚨 PRODUCTION SCENARIO

Your AI Agent updates a customer’s email address in the database.

✅ Database transaction succeeds
❌ Event publishing fails
⚠️ Downstream services never receive the update

How would you make this reliable?

✅ ANSWER:

1️⃣ Identify the dual-write problem. The database update and message publishing are separate operations, so one can succeed while the other fails.

2️⃣ Use the Transactional Outbox pattern. Save the customer update and an outbox event in the same database transaction.

3️⃣ Publish asynchronously. A background publisher reads pending outbox events and sends them to the message broker.

4️⃣ Make consumers idempotent. Duplicate event delivery must not cause duplicate business operations.

5️⃣ Monitor and recover. Track pending events, retries, processing failures, and outbox backlog. Provide safe replay and reconciliation mechanisms.

🎯 INTERVIEW TIP:

A successful database commit does not guarantee that an event was published. The Transactional Outbox pattern closes this reliability gap without requiring a distributed transaction.

💬 INTERVIEW CHALLENGE:

The message broker receives an event, but the publisher crashes before marking the outbox record as published.

What should your design expect?

A) The event can never be published again
B) The event may be published again, so consumers must handle duplicates
C) The database transaction automatically rolls back

---

<a id="q-1035" name="q-1035"></a>
### Question 1035: Synchronizing Downstream Systems With Change Data Capture CDC

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2460532837790078/)* · [⬆ Top](#top)

**The Problem / Risk:**
When your primary database changes, downstream systems can silently drift out of sync—leaving search indexes serving stale data, analytics showing yesterday's numbers, and notifications failing to fire.

**Solution / Architecture Steps:**
1. **Implement Change Data Capture (CDC):** Treat the primary database as the single source of truth and capture database changes as events.
2. **Route Events by Type:** Direct captured change events to the appropriate downstream consumers (search indexes, analytics pipelines, notification services).
3. **Catch Failed Deliveries:** Monitor and handle failed event deliveries so downstream systems do not silently miss updates.

**Key Takeaway:**
CDC establishes the primary database as the authoritative source of truth and ensures every downstream system stays synchronized with state changes.

---

<a id="q-1036" name="q-1036"></a>
### Question 1036: Distributed Systems Question: How do you troubleshoot and resolve Kafka consumer lag in production?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1912250872986462/)* · [⬆ Top](#top)

Answer :
Start by checking consumer lag metrics (Kafka offsets).

Identify if the issue is due to:
Slow processing → optimize logic, add batching, or scale consumers

Insufficient consumers → increase partitions & consumer instances

Rebalance issues → check frequent group rebalances

Broker/network bottleneck → monitor throughput & latency

Config tuning → adjust max.poll.records, fetch.min.bytes, session.timeout.ms

👉 Fix = Scale + Optimize + Tune configs + Monitor continuously

---

<a id="q-1037" name="q-1037"></a>
### Question 1037: One of the most common Kafka interview questions: — What is ACKS in Kafka?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1551112413409574/)* · [⬆ Top](#top)

One of the most common Kafka interview questions:
👉 What is ACKS in Kafka?
ACKS determines when a producer considers a message successfully written.
acks=0 • Fastest • Lowest reliability
acks=1 •...

---

<a id="q-1038" name="q-1038"></a>
### Question 1038: One of the most practical Kafka interview questions: — What is an Idempotent Consumer?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1665217904712551/)* · [⬆ Top](#top)

One of the most practical Kafka interview questions:
👉 What is an Idempotent Consumer?
An idempotent consumer can process the same message multiple times and still produce the same result.
Why is it...

---

<a id="q-1039" name="q-1039"></a>
### Question 1039: Most important interview question what is Kafka?

> *Source: [Hey Danish](https://www.facebook.com/reel/1079514401755407/)* · [⬆ Top](#top)

[Audio Transcript]
In an interview, interviewer can ask you what is Kafka. So let's understand this in next 60 seconds. Let's assume you have built something a e-commerce application similar to Amazon. Now, any user comes and user has placed some order. So that's goes to the order services. Now whenever the order gets placed, you have to trigger multiple things simultaneously. For example, you have to send the confirmation email, process the payment and update the inventory as well. So, one of the new approach to do this, that order services do this by their own. As soon as the order is placed, order services will send a confirmation email, process the payment and update the inventory as well. So this is the one new approach we can do this. But this is very problematic. For example, let's assume that email service is downed. Right. Now, if the email service is downed, then the email won't go there. So, order our user's deal, that's a bad experience. So, for solving that, we introduce something called Kafka. Instead of order services, calling every services, so like order plays, order services, one event will publish, brother, an order plays, and that now whoever cares about that, they consume that event. Like email is sent, so email services, they care about that, they consume that event and send the email. So this is what we call Kafka. Now, Kafka has three things. One is topic, producer or consumer. Producer are those who produce some kind of event. For example, here are order services, which are doing an event, producing, consumer are those who consume that event. For example, a order plays, and now you have to send some kind of email to the user, your order has successfully been placed. So email services can consume that. Then we have the topic. Topic is something called name-distream. We have to give the name to the different stream, that's what we call topic. So follow for more.

---

<a id="q-1040" name="q-1040"></a>
### Question 1040: One of the most practical Kafka interview questions: — What is Rebalancing?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1031203652578075/)* · [⬆ Top](#top)

One of the most practical Kafka interview questions:
👉 What is Rebalancing?
Kafka rebalancing occurs when:
• A consumer joins a group • A consumer leaves a group • Partitions are added
Kafka...

---

<a id="q-1041" name="q-1041"></a>
### Question 1041: A common Kafka interview question: — What is Consumer Lag?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4243862369207342/)* · [⬆ Top](#top)

A common Kafka interview question:
👉 What is Consumer Lag?
Consumer Lag is the difference between the latest message in a partition and the last message consumed.
High lag usually means:
• Consumers...

---

<a id="q-1042" name="q-1042"></a>
### Question 1042: What is Dead Letter Queue DLQ and why is it used?

> *Source: [Cake Port](https://www.facebook.com/reel/919510607600963/)* · [⬆ Top](#top)

Day 19 / 365 – Backend Interview🚀

Q: What is Dead Letter Queue (DLQ) and why is it used?

👉 Many developers think:
If message fails → just keep retrying ❌
💀 One bad message retrying forever = entire queue blocked

✅ What is DLQ?
👉 DLQ is a separate queue where
failed messages are moved after exceeding max retries

👉 Max retries = a limit you configure
Example: retry 3 times → still fails → move to DLQ

🔁 How it works
1️⃣ Message sent to main queue
2️⃣ Consumer tries to process it
3️⃣ Fails → retry happens
4️⃣ Exceeds max retry limit → moved to DLQ
5️⃣ Main queue continues normally ✅

❌ Without DLQ
• Same message retries forever 🔁
• Queue gets blocked 💀
• Other messages delayed
• System performance drops

✅ With DLQ
• Failed message isolated from main queue
• Other messages process normally
• System stays stable ✔

💻 Real Example
👉 Order Processing System
Message: "Process Order #123"
• Payment service fails ❌
• Retried 3 times
• Still fails

👉 Without DLQ → queue blocked 💀

👉 With DLQ → message moved aside, rest continue ✅
Developers later:
• Debug the issue 🔍
• Fix the data
• Reprocess safely

🛠️ Where is DLQ used?
• Apache Kafka ✅
• RabbitMQ ✅
• AWS SQS ✅
👉 All major messaging systems support DLQ natively

⚠️ Senior Insight (Most miss this)
👉 DLQ is NOT a dustbin — it's a safety net

👉 After a message lands in DLQ, you must:
• Set up alerts 🔔
• Analyse the root cause
• Fix and reprocess
👉 A DLQ nobody monitors = silent data loss

🎯 Key Point
👉 Don't retry forever
→ isolate failed messages → fix → reprocess

💡 Think like this
👉 Defective product on assembly line?
Move it aside — let the rest keep moving
That's DLQ ✅

🔁 Share with your developer friends

---

<a id="q-1043" name="q-1043"></a>
### Question 1043: Event Sourcing — What is event sourcing?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1204346721915718/)* · [⬆ Top](#top)

Event Sourcing

[Audio Transcript]
Interview question. What is event sourcing? Instead of storing only the current state, use to every change as an event in order. Think of a bank passbook. It does not just show your balance. It lists every deposit in every withdrawal. A normal table says balance is 500. How did it get there? That history is gone. With event sourcing, you append events, account opened. Deposit it 1000. With true 500. Events are never updated or deleted. To get the balance, you replay them. 1000-500 is 500. Replaying millions of events is slow. So you save a snapshot and deeply only the events after it. Other service is subscribed with the same events and build their own views like a statement or a fraud check. You get a full audit trail and you can rebuild the state at any point in time. The trade-off, it is more complex. Changing an event format is hard and reads need a separate view, which is why it pairs with CQRS. Real example, bank ledgers, payment systems and get all store changes this way. So the answer is, event sourcing stores every change as an append-only event and bids the current state by replaying them. Save this for your next interview.

---

<a id="q-1044" name="q-1044"></a>
### Question 1044: What is MQ Message Queue and how does it work?

> *Source: [Cake Port](https://www.facebook.com/reel/1910457302924602/)* · [⬆ Top](#top)

Day 4 / 365 – Backend Interview Series 🚀

Q: What is MQ (Message Queue) and how does it work?

❌ Common confusion:
People think MQ means RabbitMQ only.

✅ Actually:
MQ is a concept used for asynchronous communication between services.

1️⃣ What is MQ?
MQ (Message Queue) is middleware that allows systems to communicate using a:
Producer → Queue → Consumer model
It allows services to communicate without waiting for each other.

2️⃣ How MQ Works
Producer
Creates message (JSON/XML etc.) and sends it to the MQ broker.
Broker / Queue
Stores the message (usually FIFO).
Consumer
Reads the message, processes it, and sends ACK (acknowledgment).

3️⃣ Reliability Mechanism
If ACK received → message removed
If no ACK → message retried
If repeated failure → moved to Dead Letter Queue (DLQ)

4️⃣ Why MQ is Powerful
✅ Decouples services
✅ Handles traffic spikes
✅ Enables async processing
✅ Improves fault tolerance
✅ Prevents cascading failures

5️⃣ Popular MQ Tools
Some implementations of MQ:
• Apache Kafka
• RabbitMQ
• ActiveMQ
• Amazon SQS

👉 MQ is the concept
👉 These are tools that implement it.

---

<a id="q-1045" name="q-1045"></a>
### Question 1045: When should you commit the consumer offset?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/4092136254411502/)* · [⬆ Top](#top)

One of the most practical Kafka interview questions:
If you commit the offset before processing the message and the consumer crashes, Kafka assumes the...

---

<a id="q-1046" name="q-1046"></a>
### Question 1046: Does increasing partitions always improve performance?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/992813780169690/)* · [⬆ Top](#top)

One of the most overlooked Kafka interview questions:
The answer is No.
More partitions improve parallel processing, but they also increase:
•...

---

<a id="q-1047" name="q-1047"></a>
### Question 1047: Why do we need Replication Factor 1?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1953574325299587/)* · [⬆ Top](#top)

A common Kafka interview question:
Without replication:
• A broker failure can cause downtime • Data may become unavailable • Recovery becomes difficult
With...

---

<a id="q-1048" name="q-1048"></a>
### Question 1048: Why is Kafka so fast even though it writes everything to disk?

> *Source: [Cake Port](https://www.facebook.com/reel/1796764791357105/)* · [⬆ Top](#top)

Day 149 / 365 – Backend Interview Series🚀
Q: Why is Kafka so fast even though it writes everything to disk?
.
---
What Actually Happens?
Disk isn't always slow. Random access is slow.
.
Kafka only appends to the end of a log, in order, so it uses disk the fast way. The OS page cache also keeps recent data in memory.
.
---
Why It's Fast:
1️⃣ Append-Only Log
↳ Sequential writes, with no random seeks.
.
2️⃣ OS Page Cache
↳ Writes land in memory first and the OS flushes them to disk. Recent reads come from memory.
.
3️⃣ Zero-Copy Transfer
↳ Data moves from the page cache to the network without extra copies through the app.
.
4️⃣ Batching + Compression
↳ Many messages per request means fewer round trips and less data on the wire.
.
5️⃣ Partitions
↳ Reads and writes run in parallel across brokers and consumers.
.
---
But Is It Safe?
Yes, through replication, not instant disk flushes. With acks=all and min.insync.replicas, data survives a broker failure. The trade-off is a little more latency.
.
---
Production Rule:
Disk isn't slow. Random access is slow.
.
---
Interview One-Liner:
"Kafka is fast because it's an append-only log with sequential disk I/O, it uses the OS page cache and zero-copy transfer, batches and compresses messages, and scales with partitions. Durability comes from replication."
.
🔁 Follow backendMorphism for Day 150 / 365
.
Tomorrow: Interviewer: "Tell me about your project." Most people get this wrong 👀

---

<a id="q-1049" name="q-1049"></a>
### Question 1049: Why does Kafka use partitions instead of putting all messages into one queue?

> *Source: [Cake Port](https://www.facebook.com/reel/2033798873978263/)* · [⬆ Top](#top)

Day 110 / 365 – Backend Interview Series🚀
Q: Why does Kafka use partitions instead of putting all messages into one queue?
.
What Actually Happens?
Imagine millions of messages arriving every second.
.
If everything went into one partition:
❌ One consumer handles the workload
❌ Processing becomes a bottleneck
❌ Throughput is limited
❌ Scaling consumers doesn't help beyond that partition
.
Why Use Partitions?
1️⃣ Horizontal Scaling:
Kafka splits messages across multiple partitions, allowing multiple consumers to process them in parallel.
.
2️⃣ Higher Throughput:
Partitions allow reads and writes to happen concurrently across brokers.
.
3️⃣ Consumer Parallelism:
A consumer group can have multiple consumers, with different partitions assigned to them.
.
4️⃣ Ordering Where Needed:
Kafka guarantees ordering within a partition. Messages with the same key can be routed to the same partition to preserve their order.
.
5️⃣ Fault Tolerance:
Partitions can be replicated across brokers, so a broker failure doesn't necessarily mean data loss.
.
---
⚠️ Important Interview Point:
More partitions ≠ unlimited performance.

Too many partitions increase resource and operational overhead, and a consumer group cannot actively process more partitions in parallel than it has consumers.
.
---
Production Rule:
Partition for parallelism and scalability, but choose the partition key carefully when ordering matters.
.
---
Interview One-Liner:
Kafka uses partitions to distribute data and enable parallel processing, improving scalability, throughput, and fault tolerance.
.
🔁 Follow backendMorphism for Day 111/365

---

<a id="q-1050" name="q-1050"></a>
### Question 1050: Why do message queues guarantee at-least-once delivery instead of exactly-once?

> *Source: [Cake Port](https://www.facebook.com/reel/27843805538572000/)* · [⬆ Top](#top)

Day 103 / 365 – Backend Interview Series🚀
Q: Why do message queues guarantee at-least-once delivery instead of exactly-once?
.
What Actually Happens?
.
A producer sends a message.
.
The consumer processes it...
.
💥 But before sending the acknowledgment (ACK), the consumer crashes.
.
Did the message get processed or not?
.
The message queue can't be sure.
.
Why Does This Happen?
1️⃣ ACK Was Never Received:
If the broker doesn't receive an ACK, it assumes the message wasn't processed successfully.
.
2️⃣ The Message Is Delivered Again:
To avoid losing data, the broker redelivers the same message to the consumer.
.
3️⃣ Duplicates Are Safer Than Data Loss:
Processing the same message twice is usually better than silently losing it forever.
.
4️⃣ Consumers Must Handle Duplicates:
Production systems use idempotent consumers, unique message IDs, or deduplication logic to safely process redelivered messages.
.
---
.
Production Rule:
In distributed systems, preventing data loss is usually more important than preventing duplicate processing.
.
---
.
Interview One-Liner:
Message queues guarantee at-least-once delivery because network failures or consumer crashes can prevent ACKs from reaching the broker. To avoid message loss, the broker retries delivery, so consumers must be idempotent.
.
🔁 Follow backendMorphism for Day 104 / 365

---

<a id="q-1051" name="q-1051"></a>
### Question 1051: Why do companies like Netflix, Uber, Amazon, and LinkedIn use Apache Kafka?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1662101778427195/)* · [⬆ Top](#top)

🚀 System Design Series | Episode 42

Why do companies like Netflix, Uber, Amazon, and LinkedIn use Apache Kafka?

Imagine your Email Service goes down. Should your Order Service fail too?

In this video, I explain why modern microservices use Kafka to build decoupled, scalable, and reliable systems using a simple real-world e-commerce example.

📌 In this video you'll learn:

What problem Kafka solves
Why direct service-to-service communication is risky
Event-driven architecture
How Kafka decouples microservices
Why Kafka improves scalability and reliability

🎯 Next Episode: Producer vs Consumer

If you're preparing for Backend Interviews, System Design, or learning Microservices, this Kafka series is for you.

---

<a id="q-1052" name="q-1052"></a>
### Question 1052: What is Software Engineering Interview: Webhooks, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/785516031069359/)* · [⬆ Top](#top)

- Webhooks are an amazing way to build event driven systems. I use them pretty much every day for automations & large scale decoupled systems.
- The biggest issue is you have to depend on a 3rd party to send you notifications, so it’s best to combine with polling every once in awhile to make sure you don’t miss any.
- For today's software engineering interview, please explain web hooks. A web book provides a way for other applications to let your application know when an event happens. But let me explain this through a simple example.
- Let's say I'm using Stripe to process payments and I have some application which does other application logic.
- Whenever I want to know if there's a new payment, I have to make an API call to Stripe to get the payments and Stripe can return me a list of all the new payments.
- Making constant API requests to look for new data there does seem like a pain in this case.
- Exactly, it's slow because I might not make an API call right when a payment happens and it waste a lot of resources because I'm constantly making API calls to check for new payments whether or whether or not somebody actually made one.
- So here's where web hooks come in.
- I just sent Stripe a URL of where my web hook is on the server side and from that on out, anytime any event happens, in this case, a payment Stripe can send a post request with the information that I need.
- Okay, and then based on that notification, you can do something in real time. Exactly, now I'm not wasting resources making API requests to look for events that may not have happened.
- And as soon as an event happens, I'm able to do something like send to my users and email thanking them for buying.

---

<a id="q-1053" name="q-1053"></a>
### Question 1053: Okay, how does Kafka organize these events?

> *Source: [Arjaythedev](https://www.facebook.com/reel/728765633248367/)* · [⬆ Top](#top)

- Kafka Explained
- Kafka is hugely popular and widely used by tech giants like Netflix. It provides excellent redundancy and and handle huge amounts of data due to the partitioning and horizontal scaling strategy internally.
- For today's software engineering interview, we'd like you to explain Kafka. Kafka is a hugely scalable event and data streaming platform.
- Producer applications can publish events which are then handled and stored by Kafka. Consumer applications can pull Kafka to get different events that they care about. Events are organized into different topics.
- An application can publish events to multiple topics at once and consumers can also decide which topics they care about getting events from. Nice, now let's go a little deeper.
- How does Kafka scale to support so much traffic? First off, Kafka is usually made up of one or multiple clusters. Each cluster contains multiple brokers. You could think of a broker just like a regular Kafka server.
- The brokers can contain partitions from one or multiple different topics. Kafka also replicates your data for you so brokers can have different roles either as a leader or a replica.
- This means that when events are streamed through Kafka, you always have redundancy. In the case that your leader goes down, well, one of those replicas can take over as a leader and handle all the reads and writes.
- And what actually orchestrates all these brokers? In newer versions of Kafka, one of these brokers is promoted to the controller.
- The controller handles things like which partitions are on which brokers and what happens if one of these leaders goes down?

---

<a id="q-1054" name="q-1054"></a>
### Question 1054: Ever wondered what happens behind the scenes when you order food on Zomato?

> *Source: [BlackCask](https://www.facebook.com/reel/3295928953932258/)* · [⬆ Top](#top)

- 🍔 How Zomato/Uber eats Handles Millions of Food Orders Using Apache Kafka!
- Here’s how Kafka helps power a real-time food delivery system:
- 1. 📱 Order Placement – Customer places an order through the Zomato app.
- 2. ⚡ Order Service – Validates the order and publishes an event to Kafka.
- 3. 📨 Kafka Producer – Sends the OrderPlaced event to a Kafka topic.
- 4. 🔄 Kafka Broker – Stores and distributes events reliably.
- 5. 👨‍🍳 Restaurant Service – Consumes the event and starts food preparation.
- 6. 🚴 Delivery Service – Finds and assigns an available delivery partner.
- 7. 💳 Payment Service – Processes payment and publishes payment status events.
- 8. 🔔 Notification Service – Sends real-time order updates to customers.
- 9. 📊 Analytics Service – Processes order events for dashboards and business insights.
- Why Apache Kafka?
- Handles high-throughput event streams.
- Enables asynchronous communication.
- Decouples microservices.
- Supports fault tolerance and event replay.
- Scales horizontally as traffic increases.
- Key takeaway: Kafka allows multiple services to react to the same order event independently without tightly coupling the entire system.
- This is the power of Event-Driven Architecture in real-world system design!

---

<a id="q-1055" name="q-1055"></a>
### Question 1055: Think of it like a registered parcel delivery — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/835913152475495/)* · [⬆ Top](#top)

- Think of it like a registered parcel delivery:
- Each parcel has a tracking number (message ID).
- Courier won’t stop until recipient signs (ACK).
- If parcel is sent twice, recipient ignores duplicates because tracking number is the same.
- Parcels are sorted by number before being handed over (ordering).
- 1. The Core Problem
- Networks are unreliable → packets can be delayed, duplicated, or lost.
- Users may go offline → messages must be stored and retried.
- We need exactly-once delivery and correct ordering.
- 2. Message IDs & Sequencing
- Each message gets a unique ID (UUID or incrementing sequence per chat).
- Sender attaches sequence number → ensures ordering.
- Receiver uses this to detect duplicates and reorder if needed.
- 3. Acknowledgements (ACKs)
- Receiver sends an ACK back when message is received.
- If sender doesn’t get ACK → retries sending.
- Duplicate messages are ignored because of unique IDs.
- 4. Offline Handling
- If recipient is offline → message stored in Message Queue / Database.
- Delivered once recipient reconnects.
- ACK ensures sender knows it was eventually delivered
- 5. Ordering in Group Chats
- Use per-conversation sequence numbers.
- Messages may arrive out of order → client reorders before showing.
- For large groups, use causal ordering (Lamport timestamps or vector clocks).
- 6. Exactly-Once Delivery Guarantee
- Idempotency: same message ID processed only once.
- Deduplication: server checks if message ID already delivered.
- Retries + ACKs: ensure eventual delivery without duplication.

---

<a id="q-1056" name="q-1056"></a>
### Question 1056: Why not use MQ?

> *Source: [BlackCask](https://www.facebook.com/reel/25924322993905971/)* · [⬆ Top](#top)

- In our microservices architecture we used Apache Kafka for event-driven communication between services.
- For example, when a user completes a transaction, the Order service publishes an event to Kafka.
- Multiple services like Notification, Analytics, and Audit consume the same event asynchronously without impacting the main transaction flow.
- Interviewer: Why not use MQ?
- Traditional MQ systems like RabbitMQ or IBM MQ follow a queue-based model, where normally one consumer processes one message and the message is removed from the queue.
- But our requirement was different:
- Multiple services needed the same event:
- Order event had to be consumed by Analytics, Notification, and Audit services simultaneously.
- With MQ, this requires complex fan-out configuration, but Kafka naturally supports multiple consumers via consumer groups.
- Event replay requirement:
- Sometimes we needed to reprocess historical events for analytics or debugging.
- MQ deletes messages once consumed, but Kafka retains events for a configured time, allowing replay.
- Very high event volume:
- Our system generated a large number of events, and Kafka handles high throughput using partitioned topics, which scales better.
- Loose coupling:
- Kafka allows services to consume events independently at their own speed using offsets, while MQ is more queue-processing oriented.
- So MQ could handle simple queue-based messaging, but since our system needed event streaming, message retention, and replay capability, Kafka was a better fit.

---

<a id="q-1057" name="q-1057"></a>
### Question 1057: What is Synchronous Communication REST / HTTP APIs , and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1206156734653081/)* · [⬆ Top](#top)

- Synchronous Communication (REST / HTTP APIs)
- One service calls another service and waits for the response.
- Order Service → calls → Payment Service → waits for result.
- When you need an immediate response
- Simple request-response flow
- Low complexity systems
- Example tech:
- REST APIs, HTTP, gRPC
- Asynchronous Communication (Message Queues)
- Service sends a message to a queue and continues working without waiting.
- Order Service → sends message → Queue → Inventory Service processes later.
- When tasks don’t require instant response
- To reduce service dependency
- For background processing
- RabbitMQ, IBM MQ, ActiveMQ
- Event Streaming / Event-Driven Communication
- Order Created Event →
- Inventory Service updates stock
- Notification Service sends email
- Analytics Service records event
- When multiple services need the same data
- High scalability systems
- Real-time data processing
- 🎯 How to Decide Which One to Use
- Need immediate response -REST / HTTP
- Background tasks - Message Queue
- Multiple services reacting to same event - Event Streaming (Kafka)
- High scalability / real-time processing - Kafka
- Simple service communication - REST
- One-Line Interview Summary:
- Microservices communicate either synchronously using REST/gRPC or asynchronously using message queues and event streaming.
- REST is used when an immediate response is required, while queues or event streaming are preferred for decoupled, scalable, and event-driven architectures.

---

<a id="q-1058" name="q-1058"></a>
### Question 1058: MQ = Asynchronous communication between producer and consumer — How does it work and what are the key takea...

> *Source: [BlackCask](https://www.facebook.com/reel/895155553516795/)* · [⬆ Top](#top)

**Full Question:** MQ = Asynchronous communication between producer and consumer — How does it work and what are the key takeaways?

- MQ = Asynchronous communication between producer and consumer. Its a concept.
- Kafka & RabbitMQ = tools that implement it.
- MQ (Message Queue) is a middleware that allows systems to communicate asynchronously using a
- Producer → Queue → Consumer model.
- It helps systems talk to each other without waiting, improving scalability and reliability.
- 🧃 Easy Example (Layman + Technical)
- Example: Food Delivery App
- When you place an order:
- Order Service receives request
- It sends order details to MQ
- Payment Service consumes it
- Inventory Service consumes it
- Notification Service consumes it
- Even if notification fails, order still succeeds.
- That’s decoupling.
- ⚙️ Internal Working
- Producer Sends Message
- Creates message (JSON, XML, etc.)
- Sends to MQ broker over network
- Broker assigns ID / offset
- Message stored in memory or disk
- Broker Stores Message
- Message stored in queue (FIFO usually)
- If durable → written to disk
- Maintains order (within queue/partition)
- Tracks which consumer read which message
- Consumer Reads Message
- Pulls (or receives) message
- Processes business logic
- Sends ACK (acknowledgment)
- Acknowledgment Mechanism
- If ACK received → message removed
- If no ACK → retried
- If repeated failure → moved to Dead Letter Queue (DLQ)
- Multiple consumers can process messages
- Load distributed automatically
- Ordering guaranteed per partition
- 🔒 Why MQ is Powerful
- ✔ Decouples services
- ✔ Handles traffic spikes
- ✔ Improves fault tolerance
- ✔ Enables async processing
- ✔ Prevents cascading failures
- 🛠 Popular MQ Tools
- Some implementations of MQ:
- Apache Kafka
- MQ is the concept.
- These are tools that implement it.

---

<a id="q-1059" name="q-1059"></a>
### Question 1059: Fault tolerance is not about preventing failure - it’s about designing systems that fail gracefully without...

> *Source: [BlackCask](https://www.facebook.com/reel/2054624098721479/)* · [⬆ Top](#top)

**Full Question:** Fault tolerance is not about preventing failure - it’s about designing systems that fail gracefully without affecting us — How does it work and what are the key takeaways?

- Fault tolerance is not about preventing failure - it’s about designing systems that fail gracefully without affecting user experience.
- You cannot prevent all failure : Networks fail. Nodes crash. Deployments break. Disks die.
- Layered Fault Tolerance Design
- 🧱 1️⃣ Service-Level Resilience
- Circuit Breaker
- Use something like Resilience4j
- Stops repeated calls to failing service
- Prevents cascading failures
- Every external call must have timeout
- Never allow infinite waiting
- Retry with Exponential Backoff
- Retry only transient failures
- Add jitter to avoid retry storm
- 🧩 2️⃣ Isolation (Bulkhead Pattern)
- Separate thread pools for:
- Payment service
- Notification service
- Search service
- One failing service should not consume all resources
- ⚖️ 3️⃣ Load Handling
- Auto Scaling
- Use horizontal scaling (add instances)
- Health checks on instances
- Load Balancer
- Route traffic only to healthy nodes
- 🗄️ 4️⃣ Database Resilience
- Read replicas
- Connection pool limits
- Failover setup (Primary → Secondary)
- Use caching layer (like Redis)
- 🌍 5️⃣ Infrastructure-Level Fault Tolerance
- Deploy across multiple AZs (Availability Zones)
- Multi-region if critical
- Container orchestration like Kubernetes
- Auto restart failed pods
- Liveness/readiness probes
- 📬 6️⃣ Asynchronous Communication
- Instead of direct calls:
- Use message queue
- Event-driven architecture
- If one service fails, messages stay in queue
- 📊 7️⃣ Observability
- Centralized logging
- Distributed tracing
- Metrics and alerting.

---

<a id="q-1060" name="q-1060"></a>
### Question 1060: Live GPS streaming → Driver apps send location every few seconds via Kafka / PubSub — How does it work and ...

> *Source: [BlackCask](https://www.facebook.com/reel/25392905363725349/)* · [⬆ Top](#top)

**Full Question:** Live GPS streaming → Driver apps send location every few seconds via Kafka / PubSub — How does it work and what are the key takeaways?

- Geo indexing → City split into cells using Geohash / QuadTree
- Fast search → Nearby drivers fetched from Redis GEO / Elasticsearch
- Smart ranking → Filtered by ETA, availability, rating (road + traffic aware)
- Safe dispatch → Driver locked using atomic operations / distributed locks
- Not nearest driver. Fastest ETA wins.

---

<a id="q-1061" name="q-1061"></a>
### Question 1061: What is Synchronous Communication, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1644050353638315/)* · [⬆ Top](#top)

- Service waits for a response
- Simple, widely used
- Easy to debug
- Faster, binary protocol
- Strong contracts (Protobuf)
- Use when immediate response is required ❌ Tight coupling, latency sensitive
- Asynchronous Communication
- Fire-and-forget or event-driven
- Message Queues (RabbitMQ, SQS)
- Event Streaming (Kafka, Pulsar)
- Loose coupling, scalable, resilient ❌ More complex, eventual consistency
- Service Mesh / Sidecar
- Indirect communication
- Envoy + Istio / Linkerd
- Handles retries, timeouts, mTLS
- Observability & resilience built-in ❌ Operational overhead
- Database / Shared State (Not Recommended)
- One service reads another’s DB
- Breaks service boundaries ❌ Tight coupling & scaling issues
- API Gateway (Indirect)
- Services communicate via gateway (mostly for external clients)
- Centralized auth, rate-limiting ❌ Not ideal for internal service-to-service calls

---

<a id="q-1062" name="q-1062"></a>
### Question 1062: Example: A checkout screen asking a service → “Is this item in stock?

> *Source: [BlackCask](https://www.facebook.com/reel/1242430061102288/)* · [⬆ Top](#top)

- Synchronous calls (REST / gRPC) One service calls another and waits for the reply before moving on. Use this when the next step depends on the answer. Example: A checkout screen asking a service → “Is this item in stock?”
- Asynchronous communication (Queues / Messages) A service sends a message and doesn’t wait around. Use this when the work can happen in the background.
- Example: After a user updates their profile → logs, tracking, and emails happen later.
- Event-driven approach One action triggers an event, and multiple services react on their own. Use this when the same action affects many parts of the system.
- Example: “Subscription renewed” → invoice generated, dashboard updated, notification sent.
- gRPC (high-speed internal communication) Used for fast, frequent calls between internal services. Best when performance really matters. Example: A recommendation engine fetching scores from another service in real time.
- Quick way to decide 👇 Need an answer immediately → Sync Can be done later → Async One action, many reactions → Event-driven

---

<a id="q-1063" name="q-1063"></a>
### Question 1063: Day 6/365 days — To design a microservice that needs data from other services without tight coupling — How ...

> *Source: [BlackCask](https://www.facebook.com/reel/2430687830720215/)* · [⬆ Top](#top)

**Full Question:** Day 6/365 days — To design a microservice that needs data from other services without tight coupling — How does it work and what are the key takeaways?

- Day 6/365 days — To design a microservice that needs data from other services without tight coupling, I would follow these principles:
- 1 API Composition / Aggregator Pattern Introduce an orchestrator or aggregator service that calls the dependent services.
- The consumer service interacts with only one API, not all services directly.
- This keeps the core service clean and loosely coupled.
- 2 Asynchronous Communication (Event-Driven)
- Use events (Kafka/RabbitMQ) where possible instead of synchronous REST calls.
- Each service publishes domain events.
- The consuming service maintains a local read model built from events.
- Reduces runtime dependency and improves resilience.
- 3 Avoid Shared Databases
- Each service owns its data.
- Data is shared only via APIs or events, never direct DB access.
- Prevents schema-level coupling.
- 4 Use Contracts, Not Implementations Interact using well-defined DTOs and API contracts. Version APIs to avoid breaking changes. Never rely on internal fields or logic of other services.
- 5 Resilience Patterns Implement Circuit Breaker, Retry, Timeout, and Fallback (Resilience4j). Prevent cascading failures if one service is down.
- 6 Cache Where Appropriate
- Cache frequently used data at the aggregator layer
- Reduces repeated calls and dependency pressure.
- 7 Domain-Driven Design (DDD)
- Fetch only data relevant to the bounded context.
- Avoid pulling full objects-use minimal required attributes.
- I avoid tight coupling by using an API Aggregator or event-driven design, strict service boundaries, contract-based communication, and resilience patterns, ensuring services remain independent, scalable, and fault tolerant.

---

<a id="q-1064" name="q-1064"></a>
### Question 1064: How do Swiggy or Zomato show your delivery partner moving live on the map?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1508858221210822/)* · [⬆ Top](#top)

- The partner's app sends GPS pings every few seconds (more often when moving fast, less when idle).
- Pings go through a queue (Kafka). Only the LATEST location per order is kept in memory (Redis). No SQL write on every ping.
- Your app opens one persistent connection (WebSocket/SSE). The server pushes a new location only when it changes. No polling.
- The dot glides because your app animates between two GPS points (interpolation) and snaps to the road.
- The ETA comes from a routing service, refreshed every few seconds or after big changes, not on every ping.
- Tracking runs only while the order is active. History is saved later, asynchronously.

---

<a id="q-1065" name="q-1065"></a>
### Question 1065: 99% of developers get this wrong — Did you get it right?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1100997005723310/)* · [⬆ Top](#top)

- “Confluent is just Kafka with a markup.”
- The Real Problem
- Kafka is free to download. Running it in production is not free of effort.
- Step 1: Someone Has to Run It
- Self-managed Apache Kafka means your team handles:
- Broker setup and upgrades
- Partition rebalancing
- Disaster recovery
- Monitoring and capacity planning
- On-call for 3 AM broker failures
- Step 2: What Confluent Cloud Adds
- Confluent Cloud is a fully managed Kafka service. It handles:
- Provisioning and scaling
- Patching and upgrades
- Built-in monitoring and SLAs
- Extra tools: Schema Registry, ksqlDB, connectors
- You pay for the team you don’t have to hire.
- Step 3: Cost Isn’t Just the Bill
- Self-hosted Kafka looks cheaper on paper.
- Add engineer hours for setup, tuning, and incident response, and the gap shrinks fast.
- Step 4: When Self-Managed Makes Sense
- Strict data residency or compliance needs
- Existing platform team with deep Kafka expertise
- Very high, predictable volume where managed pricing doesn’t scale well
- What Senior Engineers Know
- This isn’t “which Kafka is better.” It’s “who should own operating it.”
- Interview Ready Line
- “Apache Kafka is the open-source engine; Confluent Cloud is a managed service built on it. Confluent Cloud trades cost for reduced operational burden like provisioning, scaling, and reliability are handled for you.
- Self-managed Kafka makes sense when you have the team and reasons, like compliance or cost at scale, to run it yourself.”
- Did you get it right? Comment ✅ or ❌ 👇

---

<a id="q-1066" name="q-1066"></a>
### Question 1066: Rapido shows — 🔴 Why Show Rejections?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1316346350696731/)* · [⬆ Top](#top)

- Rapido shows
- "10 captains rejected you" 😲
- Embarrassing? ❌
- Spinner spins. 30 secs. Nothing.
- User thinks → app broken 💀
- User cancels → opens Ola ❌
- With rejection counter 👇
- "3 captains rejected" 🤔
- "9 captains rejected" 😮
- User thinks → system working
- Transparency = Trust = Retention 🎯
- 🧠 Like hospital showing
- "Doctor in 20 mins" vs
- blank waiting room silence.
- You stay. You trust ✅
- 🔴 Surge Price Feels Fair
- Without rejections 👇
- Price jumps ₹80 → ₹140 😤
- User feels cheated 💀
- With rejections 👇
- 9 captains said no
- High demand = surge = fair ✅
- User accepts. Ride completes 💰
- System Behind It
- User requests ride 📱
- Kafka Message Queue 📥
- Matching Algorithm
- Geospatial Indexing →
- nearest captain found 📍
- Request sent to Captain 1
- Captain rejects ❌
- Counter → Redis ⚡
- WebSocket pushes to phone 🔌
- User sees "1 rejected" live
- Next captain found 🔄
- Repeat until accepted ✅
- After N rejections →
- Surge Pricing Engine activates 📈
- Higher fare → captain accepts ✅
- 🧠 Concepts used:
- Kafka · Redis · WebSocket ·
- Surge Pricing Engine ·
- Dynamic Pricing · Microservices ·
- Real Time Systems · Load Balancer ·
- Trust Engineering · UX Design
- Rapido didn't expose failure 😲
- They engineered trust 🧠
- Made surge feel fair 💰
- Built patience into UX ✅
- Drop 🛵 if this helped!

---

<a id="q-1067" name="q-1067"></a>
### Question 1067: What is Immediate Incident Assessment, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1438611401760282/)* · [⬆ Top](#top)

- First, I would check Kafka consumer lag, consumer group status, topic partitions, and application logs to understand how quickly the lag is increasing.
- I would identify which services or partitions are affected and assess the impact on order confirmations.
- Goal: Understand the severity of the incident and identify whether the issue is isolated or affecting the entire order-processing pipeline.
- Immediate Mitigation
- To reduce the lag, I would check whether consumers are healthy and restart any stuck or unhealthy consumer instances if necessary.
- If the application is healthy but processing capacity is insufficient, I would scale consumer instances, provided partition count and downstream capacity allow it.
- Goal: Restore order-processing throughput and reduce delays in customer order confirmations.
- Root Cause Analysis
- I would analyze consumer logs, Kafka metrics, processing latency, CPU and memory usage, and downstream API response times.
- I would check for slow database queries, retry loops, message-processing failures, rebalancing issues, or increased message volume.
- Goal: Identify whether the bottleneck is Kafka, consumer application logic, database performance, or an external dependency.
- Recovery and Validation
- Once the issue is addressed, I would monitor consumer lag, message-processing rate, error rate, and order confirmation latency.
- I would also verify that pending orders are being processed correctly and that no messages are lost or duplicated.
- Goal: Ensure the backlog is recovering and order confirmations are returning to normal.
- Monitoring and Alerting
- I would improve monitoring by setting alerts for rapidly increasing consumer lag, processing latency, failed messages, consumer inactivity, and abnormal retry rates.
- Alerts should trigger before the backlog starts affecting customers.
- Goal: Detect similar incidents early and reduce customer impact.

---

<a id="q-1068" name="q-1068"></a>
### Question 1068: How do you publish Every Order State Change as an Event?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3682639781910122/)* · [⬆ Top](#top)

- Whenever an order changes state, the Order Service publishes an event to Kafka instead of just updating the status in the database.
- For example: ORDER_CREATED → ORDER_CONFIRMED → PAYMENT_COMPLETED → SHIPPED → DELIVERED
- Each event contains the Order ID, event type, timestamp, previous state, new state, and other relevant details. This helps maintain a traceable order lifecycle.
- Use Kafka as the Event-Driven Backbone
- Kafka acts as a central event streaming platform. Multiple services can consume order events independently, such as Payment, Inventory, Shipping, Analytics, and Notification services.
- This reduces tight coupling between services because the Order Service doesn't need to call every downstream service directly whenever an order changes.
- Maintain Event Ordering Using Partition Keys
- I would use the orderId as the Kafka message key so that all events belonging to the same order go to the same partition.
- Kafka guarantees ordering within a partition, which helps maintain the correct sequence of events for an individual order.
- For example, ORDER_CREATED should be processed before ORDER_SHIPPED for that order.
- Build a Dedicated Order History Store
- Kafka is great for transporting and retaining events, but I wouldn't rely on Kafka alone as the complete order history database.
- I would have a dedicated consumer read events from Kafka and persist them into an immutable Order History Store, such as PostgreSQL, DynamoDB, or another database suitable for querying historical events.
- This would allow us to query:
- Every state change for a particular order.
- When the order moved from one state to another.
- Which service triggered the change.
- Why an order was cancelled or modified.

---

<a id="q-1069" name="q-1069"></a>
### Question 1069: What is Understand the messaging pattern, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2044846802869980/)* · [⬆ Top](#top)

- First, I would identify whether the requirement is event-driven or task-driven.
- Kafka is suitable for event streaming, where events are published and consumed by multiple services.
- RabbitMQ is suitable for task-oriented messaging, where messages are routed to queues and processed by workers.
- For example, an OrderPlaced event can be consumed by multiple services, whereas a GenerateInvoice task can be assigned to a worker.
- Choose Kafka for event streaming
- I would choose Kafka when the application needs to publish events continuously, handle high throughput, and allow multiple consumers to consume the same event independently.
- Kafka is particularly useful when events need to be retained for a certain period and consumers may need to replay them to recover, reprocess data, or build new downstream applications.
- Choose RabbitMQ for task-based messaging
- I would choose RabbitMQ when messages represent specific tasks that need to be processed by workers.
- It provides flexible routing, acknowledgments, retry mechanisms, and dead-letter queues, making it a good fit for asynchronous task processing.
- For example, sending emails, generating invoices, processing notifications, or executing background jobs.
- Consider scalability and message processing requirements
- I would evaluate the expected message volume, consumer concurrency, ordering requirements, and processing latency.
- Kafka is a strong choice for high-volume event pipelines and scalable stream processing, while RabbitMQ is often a better fit for flexible queue-based workload distribution and task processing.
- Use both when the application has different messaging needs
- If the application requires both event streaming and task processing, I would use Kafka and RabbitMQ together rather than forcing one technology to handle every use case.
- For example, in an e-commerce application:
- Kafka → OrderPlaced, PaymentCompleted, InventoryUpdated events.
- RabbitMQ → GenerateInvoice, SendNotification, ProcessRefund tasks.

---

<a id="q-1070" name="q-1070"></a>
### Question 1070: Check the Producer Logs and Kafka Send Result — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1145178641385077/)* · [⬆ Top](#top)

- First, I would check the producer logs to verify whether the order event was successfully sent to Kafka.
- In Spring Boot, I would inspect the KafkaTemplate.send() result using a callback or CompletableFuture to identify any publishing errors.
- Verify the Kafka Topic and Broker Configuration
- I would verify that the producer and consumer are connected to the correct Kafka cluster and topic.
- I would also check the bootstrap-servers configuration and confirm that the topic exists and has the expected partitions.
- Check the Consumer Group and Offset
- I would verify the consumer group ID and check whether the consumer has already processed the message or committed an offset incorrectly.
- I would also inspect the consumer group's lag to determine whether messages are waiting to be processed.
- Verify the Consumer Configuration and Listener
- I would check whether the @KafkaListener method is configured correctly and whether the consumer is running.
- I would also verify the topic name, deserialization configuration, and any errors occurring during consumer initialization.
- Check Serialization and Deserialization Errors
- I would verify that the producer's message format matches the consumer's expected format. For example, if the producer sends JSON but the consumer expects a different format, deserialization may fail.
- I would check application logs and the configured error-handling mechanism for details.
- Verify Message Delivery Using Kafka Tools
- Finally, I would use Kafka consumer group commands or a test consumer to check whether the message exists in the topic. If the message is present, I would focus on consumer configuration, offsets, and processing errors.
- If it is absent, I would investigate the producer, broker connectivity, and publishing configuration.

---

<a id="q-1071" name="q-1071"></a>
### Question 1071: How do you use Order ID as the Kafka Message Key?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2430993494311248/)* · [⬆ Top](#top)

- Use orderId as the Kafka message key so that all events belonging to the same order are routed to the same partition. Kafka maintains message order within a partition.
- Publish Events in the Correct Sequence
- Ensure events are published in the correct business order: ORDER_CREATED → ORDER_PAID → ORDER_SHIPPED. If multiple threads publish events concurrently, use appropriate synchronization to maintain the sequence.
- Process Messages Sequentially
- Manage Consumer Concurrency
- Kafka allows parallel processing across multiple partitions. Ensure events for the same order are not distributed across different partitions, and manage thread pools carefully to preserve processing order.
- Implement Event Sequence Validation
- Maintain the order status or event sequence number in the database. Process ORDER_PAID only after ORDER_CREATED, and ORDER_SHIPPED only after ORDER_PAID. Defer or retry events that arrive prematurely.
- Handle Retries and Failures Carefully
- If ORDER_PAID fails, prevent ORDER_SHIPPED from being processed before payment succeeds.
- Configure retries and error handling appropriately, and use idempotency to prevent duplicate events from causing repeated operations.

---

<a id="q-1072" name="q-1072"></a>
### Question 1072: What is Prevents Duplicate Messages, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2732734607141258/)* · [⬆ Top](#top)

- Kafka producer idempotence ensures that when a producer retries a message due to a network failure, Kafka does not write the same message multiple times to the partition.
- Example: If a producer sends an order event and retries because of a timeout, Kafka identifies the retry and avoids creating another record.
- Uses Producer ID (PID)
- Kafka assigns a unique Producer ID (PID) to each idempotent producer.
- Every producer gets a unique ID.
- Kafka uses this ID to identify the producer.
- It helps distinguish legitimate new messages from duplicate retries.
- Uses Sequence Numbers
- Kafka maintains sequence numbers for messages sent by each producer to a partition.
- Each message gets an increasing sequence number.
- Kafka tracks the last accepted sequence number.
- If the producer retries a message with an already accepted sequence number, Kafka rejects the duplicate.
- Maintains Ordering During Retries
- Idempotence helps maintain message ordering when retries happen.
- For example, if a producer sends messages A, B, and C, Kafka ensures that retries do not introduce duplicate records or disrupt the expected ordering within the partition.
- Does Not Prevent Application-Level Duplicates
- Producer idempotence has limitations.
- It does not prevent duplicates when:
- The application sends the same business event twice as separate send operations.
- The producer restarts and resends a message as a new event.
- Multiple producers publish the same business event.
- Solution: Use a unique business event ID or idempotency key and perform deduplication at the consumer or database level.

---

<a id="q-1073" name="q-1073"></a>
### Question 1073: What is Increase Producer Message Size, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1315496157375141/)* · [⬆ Top](#top)

- Configure max.request.size on the Kafka producer.
- This property controls the maximum size of a request that the producer can send to Kafka.
- I would configure it to support messages larger than 15 MB, allowing some additional overhead.
- Increase Broker Message Size
- Configure message.max.bytes on the Kafka broker.
- This property defines the maximum size of a message batch that the broker can accept.
- The broker configuration must be compatible with the producer's message-size configuration.
- Configure Consumer Fetch Limits
- Update the following consumer configurations:
- max.partition.fetch.bytes
- fetch.max.bytes
- These properties control how much data a consumer can fetch from Kafka.
- I would ensure consumers can fetch the required message size without encountering size-related errors.
- Check Replication and Topic Configuration
- Verify the topic-level max.message.bytes configuration.
- This is important because follower brokers must also be able to replicate large message batches successfully.
- Prefer Object Storage for Large Payloads
- Instead of publishing the complete 15 MB payload directly to Kafka, I would upload the payload to object storage such as Amazon S3.
- Then, I would publish a small Kafka message containing the S3 object key, URL, metadata, and correlation ID.
- Consumers would read the Kafka message and download the actual payload from S3.

---

<a id="q-1074" name="q-1074"></a>
### Question 1074: What is Network Latency or Connectivity Issues, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2898061037243226/)* · [⬆ Top](#top)

- Unstable network connectivity between Kafka brokers can prevent follower replicas from fetching messages from the leader on time.
- Solution: Monitor network latency, packet loss, and broker connectivity. Ensure stable communication between Kafka brokers.
- High Broker CPU or Memory Usage
- If a Kafka broker experiences high CPU utilization, memory pressure, or frequent garbage collection (GC) pauses, follower replicas may fail to replicate messages within the expected time.
- Solution: Monitor broker resource utilization, optimize JVM heap settings, and scale broker resources when necessary.
- Replication Lag
- When producers generate messages faster than followers can replicate them, follower replicas fall behind the leader. If they exceed the configured replica lag threshold, Kafka removes them from the ISR.
- Disk I/O Bottlenecks
- Slow disks or high disk utilization can delay message writes and reads, affecting follower replication performance.
- Solution: Use high-performance storage, monitor disk latency, and ensure sufficient disk capacity.
- Configure Acknowledgment and Replication Settings
- To protect message durability, configure producers and Kafka brokers appropriately.
- Important configurations:
- acks=all – Producer waits for acknowledgment from all currently in-sync replicas.
- replication.factor=3 – Maintains three copies of partition data.
- min.insync.replicas=2 – Requires at least two ISR replicas for successful writes with acks=all.
- enable.idempotence=true – Prevents duplicate writes caused by producer retries.
- Monitor ISR Changes and Configure Alerts
- Repeated ISR shrinking and expanding can indicate an underlying infrastructure or performance issue.
- Solution: Monitor Kafka metrics such as:
- UnderReplicatedPartitions
- UnderMinIsrPartitionCount
- IsrShrinksPerSec
- IsrExpandsPerSec
- Set up alerts using Prometheus and Grafana to identify issues before they affect production workloads.

---

<a id="q-1075" name="q-1075"></a>
### Question 1075: What is Topic Structure, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1183063417718927/)* · [⬆ Top](#top)

- Topic Structure
- I would create a dedicated Kafka topic, such as order-created, where the Order Service publishes an event whenever a new order is created.
- Topic name: order-created
- Event payload: Order ID, Customer ID, Product ID, Quantity, Amount, Timestamp.
- Use multiple partitions to support parallel processing.
- Use orderId as the message key to maintain ordering for events belonging to the same order.
- Example: When an order is created, the Order Service publishes an OrderCreated event to Kafka.
- Consumer Groups
- Inventory Service → inventory-group
- Payment Service → payment-group
- Notification Service → notification-group
- Each consumer group receives its own copy of the event independently.
- Example: When an order-created event is published, all three services consume the same event independently. Inventory reserves stock, Payment processes the transaction, and Notification sends an order confirmation.
- Retry Mechanism
- Retry the message for temporary failures.
- Use exponential backoff between retries.
- Configure a maximum retry count.
- After exhausting retries, move the message to a Dead Letter Topic (DLT).
- Example: If the Payment Service is temporarily unavailable, the event can be retried instead of immediately losing the payment request.
- Dead Letter Topic (DLT)
- I would use a separate Dead Letter Topic for messages that repeatedly fail processing.
- Example: payment-dlt, inventory-dlt, notification-dlt.
- Store the original event and failure details.
- Monitor failed messages using logging and monitoring tools.
- Allow investigation and controlled reprocessing after fixing the issue.
- Example: If a payment event consistently fails because of invalid data, it goes to payment-dlt without blocking other payment events.

---

<a id="q-1076" name="q-1076"></a>
### Question 1076: What is Enable Exactly-Once Semantics EOS , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4221403201329404/)* · [⬆ Top](#top)

- I would configure Kafka Streams with processing.guarantee=exactly_once_v2. This ensures that input offsets, state store updates, and output messages are committed atomically, preventing duplicate processing.
- Use Kafka Transactions
- Kafka transactions allow multiple operations, such as producing output messages and committing consumed offsets, to happen as a single atomic operation. If any operation fails, the entire transaction is aborted.
- Atomic Offset Management
- Instead of committing offsets separately, Kafka Streams commits consumed offsets as part of the transaction.
- This ensures that messages are not marked as processed unless the corresponding output records are successfully committed.
- Handle Application Failures
- If the application crashes during processing, Kafka automatically aborts incomplete transactions.
- When the application restarts, it reprocesses the uncommitted input records, ensuring that no data is lost or duplicated in the Kafka output.
- Configure Idempotent Producers
- I would enable idempotent production to prevent duplicate messages caused by producer retries. Kafka uses producer IDs and sequence numbers to identify duplicate requests and avoid writing them multiple times.
- Configure Consumers for Transactional Reads
- I would configure downstream consumers with isolation.level=read_committed. This ensures that consumers only read successfully committed transactional messages and ignore aborted transactions.

---

<a id="q-1077" name="q-1077"></a>
### Question 1077: How do you create an Outbox Table in MySQL?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1130180836390377/)* · [⬆ Top](#top)

- First, I would create an outbox_event table to store events that need to be published to Kafka.
- The table would contain:
- id – Unique event ID.
- aggregate_id – Business entity ID, such as Order ID.
- event_type – Type of event, such as ORDER_CREATED.
- payload – Event data in JSON format.
- status – PENDING or PROCESSED.
- created_at – Event creation timestamp.
- This table temporarily stores events until they are successfully published to Kafka.
- Save Business Data and Outbox Event in One Transaction
- In the Spring Boot service layer, I would use @Transactional to save both the business data and the corresponding outbox event in the same MySQL transaction.
- For example, when creating an order:
- Save the order into the orders table.
- Create an ORDER_CREATED event.
- Save that event into the outbox_event table.
- Both operations succeed or fail together.
- This ensures that we never save an order without recording its corresponding event.
- Create an Outbox Event Publisher
- Next, I would create a separate publisher component using Spring Boot's @Scheduled annotation.
- It periodically fetches PENDING events from the outbox table.
- For each event, it:
- Reads the event payload.
- Publishes the event to the appropriate Kafka topic.
- Waits for Kafka's acknowledgment.
- This separates event publishing from the main business transaction.
- Publish Events to Kafka
- I would use Spring Kafka's KafkaTemplate to publish events.
- For example, when an order is created, the publisher sends an ORDER_CREATED event to the order-events Kafka topic.
- I would use the aggregate_id as the Kafka message key to maintain ordering for events belonging to the same order.
- Once Kafka confirms successful publishing, the event can be marked as PROCESSED.

---

<a id="q-1078" name="q-1078"></a>
### Question 1078: What is Asynchronous Message Processing Kafka , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1487585656669443/)* · [⬆ Top](#top)

- Instead of calling the external payment service synchronously, I would use Kafka to process payment requests asynchronously.
- Each payment request is published to a Kafka topic, and a consumer processes messages independently. This prevents the entire application from waiting for the payment service response.
- Implement Retry with Exponential Backoff
- If the payment service returns HTTP 503 (Service Unavailable), I would retry the request using exponential backoff.
- First retry: 1 second.
- Second retry: 2 seconds.
- Third retry: 4 seconds.
- Fourth retry: 8 seconds.
- This avoids overwhelming the external service with repeated requests.
- Use a Retry Topic
- I would configure a separate retry topic in Kafka.
- When a payment request fails, instead of keeping the consumer thread blocked, I would publish the failed message to a retry topic with retry metadata, such as retry count and next retry time.
- Meanwhile, the main consumer continues processing subsequent messages.
- Configure Maximum Retry Attempts
- I would configure a maximum retry limit, such as 3 or 4 attempts. If the payment service continues returning HTTP 503 even after the maximum retries, the message should not be retried indefinitely.
- Implement Dead Letter Queue (DLQ)
- After exhausting all retry attempts, I would move the failed message to a Dead Letter Topic (DLQ). We can store the failure reason, payment ID, timestamp, and retry count for debugging and investigation.
- These messages can be reprocessed later after resolving the issue.
- Ensure Idempotency and Error Handling
- Since payment operations involve financial transactions, I would implement idempotency using a unique payment or transaction ID. This ensures that retrying the same request does not result in duplicate payments.
- I would also configure proper timeout handling and circuit breaker patterns to protect the application when the external payment service is unavailable.

---

<a id="q-1079" name="q-1079"></a>
### Question 1079: What is What Does It Indicate, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1473710514838772/)* · [⬆ Top](#top)

- Under-replicated partitions indicate that one or more follower replicas are not fully synchronized with the leader. This means Kafka's replication health is affected, and the cluster may have reduced fault tolerance.
- If another broker fails, there could be a risk of data unavailability.
- Possible Broker Failure
- One or more Kafka brokers might be down, restarting, or experiencing network connectivity issues.
- When a broker becomes unavailable, its replicas cannot fetch messages from the leader, resulting in under-replicated partitions.
- Network Issues
- Network latency, packet loss, or connectivity problems between Kafka brokers can prevent follower replicas from fetching data on time. This can cause replicas to fall behind the leader.
- High CPU, Memory, or Disk Usage
- If a broker experiences high CPU utilization, memory pressure, disk I/O bottlenecks, or insufficient disk space, it may not process replication requests efficiently. As a result, follower replicas can become out of sync.
- Investigate Using Kafka Monitoring Tools
- I would first check the number of under-replicated partitions and identify which brokers and topics are affected.
- Then I would use Kafka commands and monitoring dashboards to investigate broker health, replication lag, disk usage, CPU, memory, and network metrics.
- Useful commands:
- kafka-topics.sh --describe
- kafka-broker-api-versions.sh
- kafka-consumer-groups.sh --describe
- Troubleshooting and Resolution
- Based on the findings, I would restart unhealthy brokers if necessary, resolve network or disk issues, and check replica synchronization.
- Once the issue is fixed, I would monitor the cluster to confirm that all replicas have caught up and the under-replicated partition count has returned to zero.
- Learn • Practice • Grow 💻🔥

---

<a id="q-1080" name="q-1080"></a>
### Question 1080: How do you identify the Largest Topics?

> *Source: [Codewithsushant](https://www.facebook.com/reel/987553011087255/)* · [⬆ Top](#top)

- First, I would identify which Kafka topics are consuming maximum disk space.
- Check topic-level storage consumption.
- Identify high-volume topics.
- Compare disk usage across brokers.
- kafka-log-dirs.sh --bootstrap-server localhost:9092 --describe --broker-list 0,1,2
- Analyze Partition Distribution
- I would check how partitions are distributed across Kafka brokers.
- Identify brokers with high disk utilization.
- Check whether some partitions consume more space.
- Verify partition distribution and replication.
- Goal: Maintain balanced disk utilization across brokers.
- Review Retention Policies
- I would inspect the retention configurations of high-volume topics.
- Important configurations:
- retention.ms – Defines how long messages are retained.
- retention.bytes – Defines the maximum log size per partition.
- cleanup.policy – Defines whether Kafka deletes or compacts old records.
- For example, if a topic retains data for 30 days but the business requires only 7 days, I would discuss reducing the retention period.
- Optimize Retention Configuration
- After confirming business requirements, I would update retention settings.
- kafka-configs.sh --bootstrap-server localhost:9092 \
- entity-type topics \
- entity-name order-events \
- alter --add-config retention.ms=604800000
- Here, 604800000 milliseconds represents 7 days.
- This allows Kafka to remove expired log segments automatically.
- Enable Log Compaction Where Applicable
- For topics that store the latest state of an entity, I would consider enabling log compaction.
- Removes older records with duplicate keys during compaction.
- Retains the latest value for each key.
- Useful for customer profiles and inventory states.
- Configuration:
- cleanup.policy=compact

---

<a id="q-1081" name="q-1081"></a>
### Question 1081: What is Increase Message Retention Period, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/873880012442121/)* · [⬆ Top](#top)

- I would update the retention.ms property from one day to seven days.
- retention.ms=604800000
- 7 days = 604,800,000 milliseconds.
- This allows Kafka to retain messages for seven days before making them eligible for deletion.
- The configuration can be applied at the topic level.
- Check Retention Configuration
- I would verify the existing topic configuration using Kafka CLI.
- kafka-configs.sh --bootstrap-server localhost:9092 \
- entity-type topics \
- entity-name order-events \
- This helps identify the current retention settings.
- I would also check whether any broker-level configuration is affecting retention.
- Check Whether Existing Data Is Recoverable
- Increasing retention does not bring back messages that Kafka has already deleted.
- I would check the earliest and latest offsets of the topic.
- If the required offsets are still available, we can replay those messages.
- If Kafka has already deleted them, we need another recovery source.
- Check Backup and Replication Sources
- If the messages are no longer available in Kafka, I would investigate:
- Kafka MirrorMaker or replicated clusters.
- S3 or other archival storage.
- Database records containing order events.
- Event logs or backup systems.
- These sources may help recover the missing events.
- Configure Consumer Offset for Replay
- Once the required messages are available, I would reset the consumer group's offset to the required starting point.
- kafka-consumer-groups.sh \
- group order-service \
- topic order-events \
- reset-offsets \
- to-datetime 2026-10-28T00:00:00.000 \
- This allows the consumer to process events again from the specified date.
- I would ensure the consumer is stopped before resetting offsets.
- I would also validate duplicate processing and make the consumer idempotent.

---

<a id="q-1082" name="q-1082"></a>
### Question 1082: What is Increase the Number of Consumers, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1743138956976929/)* · [⬆ Top](#top)

- I would add multiple consumer instances under the same consumer group. Kafka distributes partitions among consumers, allowing multiple messages to be processed in parallel.
- For example, if a topic has 10 partitions, up to 10 consumers can actively consume those partitions in parallel.
- Increase Topic Partitions
- If the topic has fewer partitions than the required consumer parallelism, I would increase the number of partitions. More partitions allow Kafka to distribute the workload across more consumers.
- For example, increasing from 4 to 12 partitions allows up to 12 consumers to process messages concurrently.
- Process Messages in Batches
- For example, processing 500 records together can be more efficient than processing 500 individual requests.
- Optimize the Consumer Processing Logic
- I would identify the actual bottleneck in the consumer. It could be database queries, REST API calls, serialization, business logic, or external services.
- I would optimize queries, use connection pooling, caching, bulk database operations, or asynchronous processing where appropriate.
- Use Controlled Parallel Processing
- If the business logic allows it, I would use a thread pool or asynchronous processing to process multiple records concurrently.
- However, I would carefully manage offset commits, retries, and message ordering to avoid duplicate or out-of-order processing.
- Tune Kafka Consumer Configuration
- Finally, I would tune configurations such as max.poll.records, fetch.min.bytes, fetch.max.wait.ms, and max.partition.fetch.bytes based on the workload.
- I would also monitor consumer lag to verify whether the changes are actually improving throughput.

---

<a id="q-1083" name="q-1083"></a>
### Question 1083: What is Decouple Onboarding and Notification, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1655473346183148/)* · [⬆ Top](#top)

- The Customer Onboarding Service should complete the core onboarding transaction without waiting for the Notification Service. After successful onboarding, it publishes an event such as CustomerOnboarded.
- Use Kafka / Message Queue
- Publish the CustomerOnboarded event to a Kafka topic or message queue. The Notification Service consumes this event asynchronously. If Notification Service is down, the event remains in the queue instead of being lost.
- Return Success to Customer
- Once the onboarding transaction is successfully completed and the event is reliably published, the API can return a successful response to the customer.
- The customer does not need to wait for email/SMS/push notification delivery.
- Retry Failed Notifications
- When Notification Service comes back up, it consumes the pending events and processes them. For temporary failures, configure automatic retries with exponential backoff.
- Dead Letter Queue (DLQ)
- If a notification repeatedly fails—for example, due to invalid customer data or a permanent downstream issue—we can move the event to a DLQ.
- This prevents one problematic message from blocking other notifications and allows later investigation/reprocessing.
- Idempotency & Monitoring
- The Notification Service should use an idempotency key/event ID so that retrying the same event doesn't send duplicate notifications.
- We should also monitor queue lag, failed messages, retry counts, and DLQ size using appropriate alerts.

---

<a id="q-1084" name="q-1084"></a>
### Question 1084: How do you use Separate Topics for Critical Events?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2405675449840866/)* · [⬆ Top](#top)

- Create dedicated topics such as critical-events and non-critical-events.
- Critical events can then have their own consumers and resources, ensuring that a large volume of non-critical events doesn't delay important processing.
- Use Priority-Based Consumer Logic
- If both event types must remain in the same topic, include a priority field in the event, for example priority=HIGH or priority=LOW.
- The consumer can process critical events first using an in-memory priority queue or similar scheduling mechanism.
- Allocate Dedicated Consumer Resources
- Use separate consumer groups or dedicated consumer instances for critical processing. This allows critical events to have more CPU, memory, and consumer capacity without being affected by non-critical workloads.
- Increase Partitions and Consumer Parallelism
- Partition the topic appropriately and run multiple consumers for critical workloads. This helps increase throughput and reduces the time critical events spend waiting for processing.
- Use Retry & Dead-Letter Handling
- Critical events should have stronger retry mechanisms.
- If processing fails, retry with controlled backoff and eventually send the event to a DLQ (Dead Letter Queue) for investigation, rather than blocking the entire processing pipeline.
- Monitor Critical Event Lag
- Track metrics such as consumer lag, processing latency, failure rate, and throughput separately for critical events.
- Configure alerts when critical-event lag crosses a defined threshold so the system can automatically scale or trigger operational intervention.

---

<a id="q-1085" name="q-1085"></a>
### Question 1085: What is Increase Consumer Parallelism, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1462741399245828/)* · [⬆ Top](#top)

- Increase the number of consumer instances or consumer threads so that multiple messages can be processed concurrently. The number of active consumers should generally be aligned with the number of Kafka partitions.
- Increase Topic Partitions
- If the topic has too few partitions, consumers cannot process enough messages in parallel. Increasing partitions allows more consumers to work simultaneously and improves overall throughput.
- Tune Consumer Batch Settings
- Instead of processing one message at a time, configure the consumer to fetch and process messages in batches.
- Tune properties such as max.poll.records, fetch.min.bytes, and fetch.max.wait.ms based on workload and message size.
- Optimize Message Processing Logic
- Identify slow operations inside the consumer—such as database calls, REST APIs, serialization, or complex computations.
- Use batch DB operations, connection pooling, caching, asynchronous processing, and efficient serialization where appropriate.
- Check Consumer Lag & Rebalancing
- Monitor consumer lag to determine whether consumers are falling behind. Also check for frequent rebalances caused by slow processing.
- Tune max.poll.interval.ms, session.timeout.ms, and heartbeat.interval.ms appropriately.
- Scale Based on Consumer Lag
- During peak traffic, dynamically scale consumer instances based on lag and throughput. With proper partitioning, adding consumers allows more messages to be processed concurrently and helps bring the lag back down.

---

<a id="q-1086" name="q-1086"></a>
### Question 1086: Check if an immediate response is required — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1085052547814799/)* · [⬆ Top](#top)

- If Service A needs an immediate response from Service B to continue the business flow, I would keep REST.
- For example, during payment processing, if we need to know immediately whether the payment was successful, synchronous communication makes sense.
- Identify independent or non-blocking operations
- If Service A doesn't need to wait for Service B, I would consider using events.
- For example, after an order is created, sending an email, updating analytics, or generating notifications can happen asynchronously through Kafka.
- Look for high-volume communication
- If a service is receiving a very large number of requests from multiple services, event-driven communication can help reduce direct dependencies.
- Instead of many services continuously calling the same service, they can publish and consume events independently.
- Reduce tight coupling between services
- If Service A directly depends on Service B, and changes in B frequently impact A, that's a good candidate for event-driven communication.
- With events, A can publish something like OrderCreated, and interested services can consume it without knowing the internal implementation of A.
- Check failure and retry requirements
- For operations where temporary failures are acceptable and the work can be retried later, asynchronous messaging is useful.
- For example, if the notification service is temporarily down, the event can remain in Kafka and be processed when the service becomes available.
- Consider consistency and business requirements
- I would make sure eventual consistency is acceptable before moving to events.
- If the operation requires strong, immediate consistency—for example, checking account balance before a transaction—I would generally keep synchronous communication.

---

<a id="q-1087" name="q-1087"></a>
### Question 1087: What is Kafka interview coming up, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/37841936315420997/)* · [⬆ Top](#top)

- Here’s your last-minute Kafka cheat sheet — save it & crack it! 🔥

---

<a id="q-1088" name="q-1088"></a>
### Question 1088: How would you queue requests when a downstream service is unavailable for several hours without losing data?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3054738101584746/)* · [⬆ Top](#top)

- Use a Durable Message Queue
- Store incoming requests in a reliable message broker such as Kafka, RabbitMQ, Amazon SQS, or Azure Service Bus.
- These systems persist messages to disk, ensuring that requests are not lost even if the downstream service is unavailable for several hours.
- Acknowledge Only After Safe Storage
- Return a success response to the client only after the request has been successfully written to the queue. This guarantees that every accepted request is safely stored and can be processed later.
- Implement Retry with Exponential Backoff
- When the downstream service becomes unavailable, consumers should retry failed requests with exponential backoff and configurable retry limits.
- This prevents overwhelming the recovering service while ensuring requests are eventually processed.
- Use Dead Letter Queues (DLQ)
- If a request repeatedly fails after the maximum retry attempts, move it to a Dead Letter Queue instead of discarding it.
- This allows engineers to inspect, fix, and reprocess problematic messages without affecting normal traffic.
- Ensure Idempotent Processing
- Assign a unique request or message ID so that if the same message is processed multiple times due to retries, the downstream service can detect duplicates and avoid creating inconsistent or duplicate records.
- Monitor Queue Health and Recovery
- Continuously monitor queue length, message age, consumer lag, retry counts, and DLQ size.
- Configure alerts so the team is notified during prolonged outages and can verify that all queued requests are successfully processed once the downstream service recovers.

---

<a id="q-1089" name="q-1089"></a>
### Question 1089: What is Still confused about Kafka, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2960431857631201/)* · [⬆ Top](#top)

- This one reel explains the fundamentals of Apache Kafka—from Producers to Consumers, Topics, Partitions, and Replication.
- Save it. 🔄 Share it with your developer friends. ❤️

---

<a id="q-1090" name="q-1090"></a>
### Question 1090: What is Define a Retention Policy, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3531443313698877/)* · [⬆ Top](#top)

- Configure Kafka topics with an appropriate retention period (for example, 7–30 days) so that recent events remain available in Kafka, while older events are moved to long-term storage before they expire.
- Use a Kafka Sink Connector
- Leverage Kafka Connect with a sink connector (such as Amazon S3, Azure Blob Storage, or Google Cloud Storage) to continuously export Kafka events to low-cost object storage without affecting producers or consumers.
- Store Data in Optimized Formats
- Archive events in compressed columnar formats like Parquet or Avro. These formats reduce storage costs, improve query performance, and preserve schema information for future analysis.
- Organize Data by Time-Based Partitions
- Partition archived data by year/month/day/hour. This makes it easier to locate specific events, speeds up analytics, and minimizes the amount of data scanned during queries.
- Enable Easy Retrieval and Querying
- Use analytics tools such as Apache Spark, Trino, Athena, or Hive to query archived data directly from object storage. If older events need to be replayed, they can be loaded back into Kafka when required.
- Monitor and Automate the Archival Process
- Implement monitoring for connector health, failed transfers, and storage usage. Automate the archival workflow with alerts and retries to ensure no events are lost and the archive remains consistent and reliable.

---

<a id="q-1091" name="q-1091"></a>
### Question 1091: What is Increase max.poll.interval.ms, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1507697463888453/)* · [⬆ Top](#top)

- Configure max.poll.interval.ms to be greater than the maximum processing time (e.g., more than 10 minutes). This prevents Kafka from considering the consumer dead and triggering unnecessary rebalances.
- Process Messages Asynchronously
- Keep calling poll() regularly while processing messages in separate worker threads. This ensures heartbeats are sent on time and the consumer remains part of the consumer group.
- Use Manual Offset Commits
- Disable auto-commit and commit offsets only after successful message processing. This guarantees reliability and prevents message loss or duplicate processing.
- Break Large Tasks into Smaller Chunks
- Split long-running tasks into smaller, independent units. This reduces processing time per message, improves responsiveness, and makes recovery easier if failures occur.
- Scale Consumers or Optimize Processing
- Optimize the business logic to reduce processing time or add more consumer instances (based on the number of partitions) to improve throughput and reduce backlog.
- Use Retry Topics and Dead Letter Queue (DLQ)
- Move failed or long-running messages to retry topics or a DLQ after a defined number of retries. This prevents problematic messages from blocking the consumer and causing repeated rebalances.

---

<a id="q-1092" name="q-1092"></a>
### Question 1092: What is Define a Clear Processing Order, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1037258648685893/)* · [⬆ Top](#top)

- Identify the exact sequence in which topics should be processed (e.g., Customer → Order → Payment → Shipment).
- The consumer should move to the next topic only after successfully processing the previous one to maintain business consistency.
- Use Separate Consumer Logic with Orchestration
- Instead of processing all topics in parallel, create dedicated consumers for each topic and use an orchestrator or workflow manager to trigger the next processing step.
- This ensures the required sequence is always followed.
- Leverage Message Keys and Correlation IDs
- Use the same message key or a Correlation ID across related events. This helps track the complete business transaction and ensures messages belonging to the same workflow are processed in the correct order.
- Commit Offsets Only After Successful Processing
- Disable auto-commit and use manual offset commits. Commit the offset only after the current message is processed successfully. If processing fails, the consumer can retry without losing or skipping messages.
- Handle Failures with Retry and Dead Letter Topic (DLT)
- Implement retry logic for temporary failures and move permanently failed messages to a Dead Letter Topic (DLT). This prevents one bad message from blocking the entire processing sequence while allowing later analysis.
- Monitor Ordering and Processing Lag
- Use monitoring tools such as Kafka metrics, consumer lag dashboards, and logs to track processing order, failures, and lag. Configure alerts so any sequence break or delay is detected and resolved quickly.
- A robust design combines workflow orchestration, correlation IDs, manual offset management, retry/DLT mechanisms, and continuous monitoring to ensure messages from multiple Kafka topics are processed reliably in the required sequence.

---

<a id="q-1093" name="q-1093"></a>
### Question 1093: What is Add a Priority Attribute to Events, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/859996140146502/)* · [⬆ Top](#top)

- Include a priority field (e.g., HIGH, MEDIUM, LOW) in each event. Consumers can read this attribute and process high-priority events before non-critical ones.
- Use Separate Consumer Logic for Critical Events
- Configure consumers to identify critical events and handle them immediately, while non-critical events can be queued or processed later. This ensures urgent events are not delayed.
- Allocate More Resources to Critical Processing
- Assign dedicated consumer instances or increase the number of consumers for critical events. This improves throughput and reduces processing latency for high-priority messages.
- Implement Retry and Dead Letter Queue (DLQ)
- For critical events, use retries with backoff to recover from temporary failures. If processing still fails, move the event to a Dead Letter Queue for investigation without blocking other events.
- Monitor and Alert on Critical Event Lag
- Track consumer lag, processing time, and failure rates specifically for critical events. Configure alerts so that delays or errors are detected and resolved quickly.
- Consider Separate Topics for Long-Term Scalability
- If critical and non-critical traffic grows significantly, separate them into different Kafka topics.
- This provides independent scaling, resource allocation, and processing guarantees, making it easier to meet strict performance requirements.

---

<a id="q-1094" name="q-1094"></a>
### Question 1094: How do you use Feature Flags Feature Toggles ?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2092626178345101/)* · [⬆ Top](#top)

- Implement feature flags so the new functionality can be enabled or disabled without deploying new code.
- Initially, keep the feature disabled in production and enable it only for internal users or a small percentage of customers.
- Maintain Backward Compatibility
- Ensure all participating microservices support both the old and new behavior during the transition. APIs and Kafka events should be versioned if required so existing consumers continue to work without disruption.
- Deploy Services Independently
- Deploy each microservice one at a time using strategies like Canary Deployment or Blue-Green Deployment. This allows validating each service independently before enabling the complete end-to-end feature.
- Coordinate Through Events Instead of Tight Coupling
- Use asynchronous messaging (e.g., Kafka) wherever possible so services remain loosely coupled. New event consumers can process additional fields while older consumers continue functioning without failures.
- Monitor, Validate, and Roll Back Quickly
- Track metrics such as API latency, error rates, Kafka consumer lag, business KPIs, and logs using monitoring tools.
- If issues are detected, disable the feature flag or roll back the affected service immediately without impacting the entire system.
- Expand the Rollout in Phases
- After successful validation with internal users, gradually increase the rollout—from 5% to 25%, then 50%, and finally 100% of users.
- This phased approach minimizes production risk while ensuring the feature performs reliably at scale.

---

<a id="q-1095" name="q-1095"></a>
### Question 1095: What is Analyze the Root Cause First, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1509634156761017/)* · [⬆ Top](#top)

- Before taking any action, identify why the topic size is growing. Check producer traffic, consumer lag, retention settings, replication factor, and whether consumers are processing messages on time.
- This helps avoid treating only the symptom instead of the actual issue.
- Review and Optimize Retention Policies
- Kafka stores data based on retention time or retention size. Reduce retention.ms or configure retention.bytes so old messages are automatically deleted when they are no longer required by the business.
- This is usually the quickest way to reclaim disk space.
- Enable Log Compaction Where Applicable
- For topics containing the latest state of records (such as customer profiles or account details), enable log compaction.
- Kafka will keep only the latest value for each key, significantly reducing storage consumption while preserving the current state.
- Investigate Consumer Lag and Processing Delays
- Large consumer lag can prevent data from being cleaned up efficiently.
- Monitor consumer groups, identify slow consumers, optimize processing logic, increase consumer instances, or add partitions to improve throughput and reduce backlog.
- Scale Kafka Storage and Cluster Capacity
- If the growth is legitimate and expected, increase disk capacity, add more brokers, and rebalance partitions across the cluster.
- Horizontal scaling distributes data more evenly and prevents individual brokers from running out of space.
- Implement Monitoring and Alerting
- Set up proactive monitoring using tools like Kafka Exporter, Prometheus, and Grafana. Configure alerts for disk usage, topic growth rate, consumer lag, and broker health.
- Early detection helps prevent production outages before disk space reaches critical levels.
- A production-ready approach is to analyze topic growth, optimize retention, use log compaction where appropriate, reduce consumer lag, scale the cluster, and implement strong monitoring.
- This ensures Kafka remains stable, performant, and prevents broker failures due to disk exhaustion.

---

<a id="q-1096" name="q-1096"></a>
### Question 1096: How do you use REST when an immediate response is required?

> *Source: [Codewithsushant](https://www.facebook.com/reel/982117678029423/)* · [⬆ Top](#top)

- REST is the best choice when the calling service needs an instant result to continue processing.
- For example, during order placement, the Order Service may call the Inventory Service to check stock availability and wait for the response before confirming the order.
- Example: Order Service → Inventory Service → Stock Validation Response.
- Use Kafka for event-driven communication
- Kafka is ideal when services only need to be notified that something happened and don't require an immediate response. It allows producers and consumers to work independently.
- Example: After an order is created, an OrderCreated event is published to Kafka, and Payment, Notification, and Analytics services consume it asynchronously.
- Use REST for request-response workflows
- When business logic depends on the result of another service, REST provides a simple and reliable request-response pattern.
- Customer profile lookup
- Product details retrieval
- Account balance verification
- These operations typically require real-time data.
- Use Kafka for scalability and loose coupling
- Kafka helps decouple services, making the system more scalable and resilient. Producers don't need to know who the consumers are, and new consumers can be added without changing existing services.
- Example: A newly introduced Fraud Detection Service can start consuming payment events without impacting the Payment Service.
- Use REST for critical validations, Kafka for background processing
- A common architecture combines both approaches:
- REST handles critical validations that must complete before proceeding.
- Kafka handles non-blocking background tasks.
- REST → Validate payment before confirming an order.
- Kafka → Send email, generate invoice, update reports after order confirmation.

---

<a id="q-1097" name="q-1097"></a>
### Question 1097: How do you use Asynchronous Processing?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1016301847464914/)* · [⬆ Top](#top)

- Instead of processing events directly in the Kafka consumer thread, delegate the work to worker threads, thread pools, or async tasks.
- This allows the consumer to continue polling Kafka and prevents consumer group rebalancing due to long processing times.
- Increase Consumer Poll Configuration
- Configure settings such as "max.poll.interval.ms" appropriately for long-running workloads. This ensures Kafka does not consider the consumer dead while it is still processing a message.
- Implement Manual Offset Management
- Disable auto-commit and commit offsets only after successful processing. This prevents message loss and guarantees that unprocessed events can be retried if the consumer crashes.
- Use Retry and Dead Letter Queues (DLQ)
- For events that fail processing, implement retry mechanisms with exponential backoff.
- If retries are exhausted, route the event to a Dead Letter Queue (DLQ) for further investigation without blocking the main consumer flow.
- Offload Heavy Workloads
- For CPU-intensive or time-consuming tasks, publish the event to a separate processing service, background job system, or another Kafka topic. This keeps consumers lightweight and improves overall throughput.
- Ensure Idempotent Processing
- Since Kafka follows an at-least-once delivery model, duplicate events may occur.
- Design consumers to be idempotent so that processing the same event multiple times does not produce inconsistent results or duplicate side effects.This approach helps maintain high throughput, fault tolerance, scalability, and reliable message processing in Kafka-based systems.

---

<a id="q-1098" name="q-1098"></a>
### Question 1098: How do you use Message Acknowledgment ACK Properly?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1049657487409114/)* · [⬆ Top](#top)

- Configure the consumer to acknowledge messages only after successful processing. If the consumer crashes before sending the ACK, the message remains in the queue and can be reprocessed after restart.
- Enable Durable/Persistent Messages
- Store messages persistently in the message broker (e.g., Kafka, RabbitMQ). This ensures messages are not lost even if the consumer or broker restarts unexpectedly.
- Commit Offsets After Processing
- In Kafka, commit offsets only after the message has been processed successfully. This prevents the consumer from skipping unprocessed messages after a restart.
- Implement Retry Mechanisms
- Use automatic retries for temporary failures such as network issues or database downtime. This increases the chances of successful message processing without losing data.
- Use Dead Letter Queue (DLQ)
- If a message cannot be processed after multiple retries, move it to a DLQ. This prevents message loss while allowing problematic messages to be analyzed later.
- Design Idempotent Consumers
- Make consumer operations idempotent so that processing the same message multiple times does not cause duplicate records or inconsistent data. This ensures safe message reprocessing after restart.

---

<a id="q-1099" name="q-1099"></a>
### Question 1099: How do you implement Exponential Backoff?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1520593096435905/)* · [⬆ Top](#top)

- When an event processing attempt fails, wait before retrying.
- Increase the wait time exponentially after each failure.
- Retry 1 → 1 second
- Retry 2 → 2 seconds
- Retry 3 → 4 seconds
- Retry 4 → 8 seconds
- Formula: delay = baseDelay × (2 ^ retryCount)
- Set a Maximum Retry Limit
- Define a maximum number of retry attempts (e.g., 5 retries).
- Prevents infinite retry loops and unnecessary resource consumption.
- After reaching the limit, mark the event as permanently failed.
- Add Jitter to Avoid Retry Storms
- Introduce a small random delay to each retry.
- Prevents multiple failed events from retrying simultaneously and overwhelming the system.
- Calculated delay = 8 seconds
- Actual delay = 8 + random(0–2) seconds
- Use a Dead Letter Queue (DLQ)
- If all retry attempts fail, move the event to a DLQ.
- Allows operations teams to inspect, debug, and reprocess failed events later.
- Ensures no events are permanently lost.
- Ensure Idempotent Processing
- Retried events may be processed more than once.
- Design consumers so that processing the same event multiple times does not create duplicate records or inconsistent state.
- Common approaches include unique event IDs and deduplication checks.
- Monitor and Log Retry Activity
- Log every retry attempt, failure reason, and final outcome.
- Track metrics such as retry count, success-after-retry rate, and DLQ volume.
- Helps identify recurring issues and improves system reliability.
- Example Flow
- Event Fails → Retry after 1s → Retry after 2s → Retry after 4s → Retry after 8s → Retry after 16s → Move to DLQ if still failing
- This approach improves system resilience, prevents overwhelming downstream services, and ensures failed events are handled in a controlled and observable manner.

---

<a id="q-1100" name="q-1100"></a>
### Question 1100: What is Verify Consumer Commit Configuration, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1330432989181560/)* · [⬆ Top](#top)

- Check whether auto-commit or manual commit is enabled. Ensure offsets are committed only after successful message processing. Incorrect commit settings are a common cause of duplicate processing.
- Inspect Consumer Logs and Offset Lag
- Review consumer logs for commit failures, timeout errors, or exceptions. Compare current offsets, committed offsets, and consumer lag to identify where offset commits are failing.
- Analyze Consumer Group Rebalances
- Frequent rebalances can cause consumers to re-read messages if offsets are not committed before partition ownership changes. Investigate heartbeat failures, session timeouts, or consumer crashes.
- Validate Processing and Commit Sequence
- Ensure the application processes the message successfully before committing the offset. If a crash occurs after processing but before commit, the message will be consumed again.
- Check Broker and Network Health
- Verify broker availability, network stability, and request latency. Commit requests may fail or time out due to broker issues, resulting in offsets not being persisted.
- Test Failure and Recovery Scenarios
- Simulate consumer restarts, processing failures, and broker outages. Observing offset behavior during recovery helps identify the exact point where duplicate processing is introduced.

---

<a id="q-1101" name="q-1101"></a>
### Question 1101: Kafka Producer Throughput Tuning High Hardware Capacity, Low Throughput — How does it work and what are the...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1039245962095368/)* · [⬆ Top](#top)

**Full Question:** Kafka Producer Throughput Tuning (High Hardware Capacity, Low Throughput) — How does it work and what are the key takeaways?

- Increase Batch Size (batch.size)
- Kafka producers achieve better throughput when records are sent in larger batches rather than individually.
- Increasing batch.size allows more messages to be grouped into a single request, reducing network overhead and improving broker efficiency. Start with values like 64 KB–256 KB and tune based on workload.
- Tune linger.ms for Better Batching
- By default, producers send data almost immediately. Increasing linger.ms (e.g., 5–20 ms) gives the producer more time to accumulate records into larger batches.
- This slightly increases latency but can significantly improve throughput by reducing the number of requests sent to brokers.
- Enable Compression
- Use compression such as Snappy, LZ4, or ZSTD. Compression reduces the amount of data transmitted over the network and stored on brokers, often leading to higher throughput and lower bandwidth usage.
- ZSTD typically provides the best compression ratio with good performance.
- Increase Buffer Memory (buffer.memory)
- If the producer generates data faster than it can send, insufficient buffer space may become a bottleneck.
- Increasing buffer.memory allows the producer to queue more records in memory, preventing blocking and improving sustained throughput during traffic spikes.
- Optimize Acknowledgment Settings (acks)
- For maximum throughput, use acks=1 or acks=0 (if some data loss is acceptable). Lower acknowledgment requirements reduce the time producers wait for broker confirmations, resulting in faster message publishing.
- Choose the setting based on durability requirements.
- Increase Parallelism and Network Efficiency
- Use multiple producer threads or instances to fully utilize CPU and network resources. Also verify that broker-side settings, partition count, and network bandwidth are not limiting performance.
- More partitions enable higher parallelism and better throughput across the Kafka cluster.

---

<a id="q-1102" name="q-1102"></a>
### Question 1102: What is Producer Retries After Timeout, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1533226588169577/)* · [⬆ Top](#top)

- Kafka producers retry sending messages when acknowledgments are delayed or not received.
- In some cases, the broker may have already stored the message, but the producer does not know this and sends the same event again, resulting in duplicates.
- Network Failures or Broker Disconnects
- Temporary network interruptions between the producer and Kafka broker can create uncertainty about message delivery.
- To avoid message loss, the producer resends the event, which may lead to duplicate records if the original message was already committed.
- Application-Level Retry Logic
- Sometimes duplicate events are caused by the application itself rather than Kafka.
- For example, if an API request times out, the application may retry the same operation and publish the same event multiple times to Kafka.
- Producer Crash or Restart
- If the producer crashes after sending a message but before confirming successful delivery, it may resend the same event after restarting. Since Kafka already received the first message, the resend creates duplicates.
- Multiple Producer Instances
- In distributed systems, multiple producer services or instances may accidentally generate and publish the same business event simultaneously.
- This commonly happens in microservices environments without proper coordination or unique event tracking.
- Improper Consumer Offset Handling
- Sometimes duplicates appear because consumers reprocess old messages after failures, rebalancing, or incorrect offset commits.
- Although the producer sent the event once, the consumer processes it multiple times, making it look like a duplicate producer issue.

---

<a id="q-1103" name="q-1103"></a>
### Question 1103: If you want to become a backend engineer, learn Kafka — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1534276308413066/)* · [⬆ Top](#top)

- If you want to become a backend engineer, learn Kafka. Period. 🔥
- This is the technology powering real-time data pipelines at massive scale.
- Simple breakdown inside 👇
- Producers → Brokers → Partitions → Consumers
- Save & share with your developer friends 🚀

---

<a id="q-1104" name="q-1104"></a>
### Question 1104: What is Event Ingestion Layer Webhook Gateway , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1702324794536113/)* · [⬆ Top](#top)

- Create a secure webhook service to receive events from the payment gateway.
- Validate signatures (HMAC/API keys), enforce idempotency using event IDs, and quickly acknowledge requests to avoid duplicate retries.
- Event Normalization & Validation
- Convert all incoming payloads into a unified internal schema.
- Standardize fields like transaction ID, status, and timestamp, and enrich with internal data (user/order info) for consistency across systems.
- Kafka Producer Layer
- Publish normalized events to Kafka topics using a reliable producer.
- Use idempotent producers, acks=all, and partitioning (e.g., by transaction ID) to ensure ordering and durability.
- Stream Processing / Consumers
- Use Kafka consumers or stream processors to apply business logic.
- Handle order updates, notifications, and fraud checks while ensuring proper retry handling and DLQ (dead-letter queue) usage.
- Error Handling & Reliability
- Design for resilience across the pipeline.
- Implement retries with backoff, use DLQs for failed events, and monitor system health (lag, throughput, failures).
- Schema Management & Versioning
- Use a schema registry (Avro/JSON Schema) to manage event formats.
- Ensure backward/forward compatibility and safely evolve schemas without breaking downstream consumers.

---

[⬅ Prev: Page 11](03-caching-redis-high-performance-storage-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 13 ➡](04-messaging-kafka-event-driven-systems-p2.md)
