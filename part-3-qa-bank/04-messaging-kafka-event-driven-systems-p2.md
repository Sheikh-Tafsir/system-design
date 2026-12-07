<a id="top"></a>
# 4. Messaging, Kafka & Event-Driven Systems (Part 2 of 2)

[⬅ Prev: Page 12](04-messaging-kafka-event-driven-systems-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 14 ➡](05-apis-web-protocols-computer-networking-p1.md)

- **Page:** 13 of 33 | **Questions:** `Q1105–Q1136` (32 Q&As)
- **Topic Parts:** [Part 1 (`Q1005–1104`)](04-messaging-kafka-event-driven-systems-p1.md) · **Part 2 (`Q1105–1136`)**

<details>
<summary><strong>📑 Questions on This Page (Q1105–Q1136)</strong> — click to expand jump links</summary>

1105. [Question 1105: What is Analyze existing REST interactions, and how does it work?](#q-1105)
1106. [Question 1106: What is Standardize the Audit Event Schema, and how does it work?](#q-1106)
1107. [Question 1107: What is Define Requirements Clearly, and how does it work?](#q-1107)
1108. [Question 1108: What is Adopt Event-Driven Architecture EDA , and how does it work?](#q-1108)
1109. [Question 1109: Behind every real-time application is a powerful data pipeline — How does it work and what are the key take...](#q-1109)
1110. [Question 1110: A notification system using Kafka is designed as an event-driven architecture where all notification reques...](#q-1110)
1111. [Question 1111: What is Core Idea, and how does it work?](#q-1111)
1112. [Question 1112: What is Control Producer Throughput, and how does it work?](#q-1112)
1113. [Question 1113: Inside Kafka: Where Data Moves in Real-Time — How does it work and what are the key takeaways?](#q-1113)
1114. [Question 1114: To ensure strict ordering for a specific account in Kafka — How does it work and what are the key takeaways?](#q-1114)
1115. [Question 1115: What happens when a broker fails?](#q-1115)
1116. [Question 1116: What is Partition-Based Load Distribution, and how does it work?](#q-1116)
1117. [Question 1117: What is Messages Stored Only in Memory, and how does it work?](#q-1117)
1118. [Question 1118: What is Real-Time Event Ingestion, and how does it work?](#q-1118)
1119. [Question 1119: What happens when one service goes down and suddenly your entire order fails?](#q-1119)
1120. [Question 1120: Kafka can handle millions of messages per minute, but how?](#q-1120)
1121. [Question 1121: But what happens when your consumers suddenly start experiencing severe lag?](#q-1121)
1122. [Question 1122: What happens when a Kafka consumer crashes?](#q-1122)
1123. [Question 1123: Because it is true that Kafka is never a problem, it is a problem, how do we use it?](#q-1123)
1124. [Question 1124: Duplicate events se double payment kaise rokoge?](#q-1124)
1125. [Question 1125: MySQL aur Kafka ke beech consistency kaise break hoti hai?](#q-1125)
1126. [Question 1126: Kafka vs RabbitMQ — Which one have you worked with?](#q-1126)
1127. [Question 1127: Ever wonder about the architectural patterns powering the apps and platforms we use every day?](#q-1127)
1128. [Question 1128: Why Use Async Message Queues Kafka/RabbitMQ Instead of Synchronous Service Calls?](#q-1128)
1129. [Question 1129: How Do You Scale WebSockets Horizontally Beyond One Server Using Redis Pub/Sub?](#q-1129)
1130. [Question 1130: Transactional Outbox Pattern is a distributed system design pattern used to ensure reliable event publishin...](#q-1130)
1131. [Question 1131: What does it do to optimize this thing?](#q-1131)
1132. [Question 1132: What is Kafka and Redis 50+ questions, and how does it work?](#q-1132)
1133. [Question 1133: What does this thing optimizes the Kafka?](#q-1133)
1134. [Question 1134: Multiplication system has multiple components First of all, we understand the flow You can have a client, m...](#q-1134)
1135. [Question 1135: bhai low-level design ka use kar ke mere ke student ne data pipeline ko jo time tha wo 90 minutes se... — H...](#q-1135)
1136. [Question 1136: five design patterns which you should know, and the number one is my favorite — How does it work and what a...](#q-1136)

</details>

---

<a id="q-1105" name="q-1105"></a>
### Question 1105: What is Analyze existing REST interactions, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/999242352601769/)* · [⬆ Top](#top)

- Identify which service calls are synchronous, slow, or tightly coupled. Focus on flows that can tolerate asynchronous processing, such as order handling, notifications, or background jobs.
- Define clear business events
- Convert REST operations into meaningful events (e.g., OrderCreated, PaymentCompleted). Events should represent facts that already happened, not commands or internal steps.
- Introduce Kafka alongside REST (hybrid phase)
- Keep existing APIs running while adding Kafka producers in key services. This ensures stability and allows gradual adoption without breaking current functionality.
- Implement producers and consumers
- Services publish events after completing actions, and other services consume them instead of calling APIs. Consumers should be idempotent and capable of handling duplicate or failed messages.
- Ensure data consistency and reliability
- Use patterns like the Transactional Outbox and Saga to manage distributed data. Accept eventual consistency and design systems to handle delayed updates safely.
- Gradually remove REST dependencies
- Once event flows are stable and verified, reduce direct service-to-service REST calls. Fully transition to event-driven communication where appropriate, keeping REST mainly for queries.

---

<a id="q-1106" name="q-1106"></a>
### Question 1106: What is Standardize the Audit Event Schema, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1203000821770290/)* · [⬆ Top](#top)

- Define a consistent structure for all audit logs (eventId, timestamp, userId, action, serviceName, status, metadata).
- Use formats like Avro or Protobuf with a schema registry so events remain consistent and evolve safely across services.
- Use Kafka as a Central Event Bus
- Publish all audit events to a dedicated Kafka topic (e.g., audit-logs). Partition strategically (by userId or service) to maintain ordering where needed, and configure retention based on compliance requirements.
- Instrument Each Microservice
- Each service should produce audit events asynchronously using a shared logging library. This ensures minimal performance impact and enforces uniform logging logic across all services.
- Enable End-to-End Traceability
- Propagate a trace ID (correlation ID) across all services using tools like OpenTelemetry. This allows you to reconstruct complete request flows across microservices.
- Build a Central Audit Consumer
- Create a dedicated service that consumes audit events from Kafka, validates them, and stores them in systems like Elasticsearch or databases for querying, reporting, and compliance.
- Ensure Reliability and Security
- Configure Kafka with strong delivery guarantees (acks=all, retries, idempotence). Secure data using encryption, access control, and masking of sensitive fields to meet compliance and security standards.

---

<a id="q-1107" name="q-1107"></a>
### Question 1107: What is Define Requirements Clearly, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2755465881504210/)* · [⬆ Top](#top)

- Identify expected throughput (requests/messages per second)
- Understand latency constraints
- Decide on consistency requirements (strong vs eventual)
- Plan for peak traffic and burst loads
- Choose Appropriate Communication Pattern
- Synchronous (REST/gRPC) → simple but limited scalability
- Asynchronous (event-driven) → preferred for high throughput
- Use pub-sub systems like Apache Kafka for decoupling
- Use Message Brokers / Streaming Systems
- Buffer incoming traffic and smooth spikes
- Enable producer-consumer decoupling
- Apache Kafka
- Optimize Data Serialization
- Use compact formats:
- Protobuf (fast and lightweight)
- Avro (schema-based, efficient)
- Avoid heavy formats like XML
- Use Efficient Communication Protocols
- Prefer high-performance protocols like gRPC
- Use HTTP/2 for multiplexing
- Enable compression to reduce payload size
- Apply Batching Techniques
- Send multiple messages in a single request
- Reduces network overhead and improves throughput

---

<a id="q-1108" name="q-1108"></a>
### Question 1108: What is Adopt Event-Driven Architecture EDA , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/976836495293372/)* · [⬆ Top](#top)

- Instead of synchronous REST calls between services, shift to an event-driven model using a message broker like Apache Kafka.
- Services publish events (e.g., OrderCreated, PaymentProcessed)
- Other services consume asynchronously
- This removes tight coupling and improves throughput.
- Use Distributed Messaging System (Kafka)
- Partition topics to enable parallel processing
- Use consumer groups for horizontal scaling
- Ensure durability via replication
- This allows handling millions of events efficiently.
- Implement Asynchronous Communication
- Replace blocking calls with non-blocking communication
- Use event queues instead of direct service calls
- Improves responsiveness and avoids cascading failures.
- Introduce Circuit Breaker Pattern
- Use tools like Resilience4j
- Prevent repeated calls to failing services
- Provide fallback responses
- Protects system from failure storms.
- Apply Bulkhead Isolation
- Isolate resources (thread pools, connections) per service
- Failure in one service doesn’t impact others.
- Enable Retry with Backoff Strategy
- Retry failed messages with exponential backoff
- Avoid overwhelming the system during failures
- Improves reliability without overload.
- Ensure Idempotency in Consumers
- Handle duplicate events safely
- Critical for exactly-once or at-least-once delivery systems.

---

<a id="q-1109" name="q-1109"></a>
### Question 1109: Behind every real-time application is a powerful data pipeline — How does it work and what are the key take...

> *Source: [Codewithsushant](https://www.facebook.com/reel/933267633004906/)* · [⬆ Top](#top)

**Full Question:** Behind every real-time application is a powerful data pipeline — How does it work and what are the key takeaways?

- Apache Kafka makes it possible to handle millions of events with scalability, fault tolerance, and high throughput — all in one system ⚡

---

<a id="q-1110" name="q-1110"></a>
### Question 1110: A notification system using Kafka is designed as an event-driven architecture where all notification reques...

> *Source: [Codewithsushant](https://www.facebook.com/reel/3264303667063583/)* · [⬆ Top](#top)

**Full Question:** A notification system using Kafka is designed as an event-driven architecture where all notification requests are proces — How does it work and what are the key takeaways?

- A notification system using Kafka is designed as an event-driven architecture where all notification requests are processed asynchronously.
- The system ensures reliable delivery of messages through multiple channels like SMS, Email, and Push while maintaining scalability and fault tolerance.
- Kafka acts as the backbone that decouples the sender from the processing services.
- Notification Service (Entry Point)
- The system begins with a Notification Service that receives requests from backend systems or applications.
- This service validates the request, enriches it with metadata such as priority or user preferences, and prepares it for processing. Instead of sending notifications directly, it publishes an event to Kafka.
- Kafka as the Messaging Layer
- Kafka acts as a distributed message broker that stores and streams notification events. Each notification request is written to a Kafka topic.
- This ensures that messages are durable and can be consumed by multiple services independently. Kafka enables asynchronous communication, which improves system performance and reliability.
- Topic Design
- The system can use a single topic containing all notification events or separate topics for each channel like SMS, Email, and Push.
- A single topic simplifies management, while multiple topics allow better scaling and isolation of workloads depending on traffic.
- Consumer Services (Channel Workers)
- Separate services are responsible for each notification channel:
- SMS service handles text messages
- Email service handles email delivery
- Push service handles mobile or app notifications
- Each service consumes messages from Kafka, processes only the relevant ones, formats the content, and sends it through external providers.

---

<a id="q-1111" name="q-1111"></a>
### Question 1111: What is Core Idea, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2742988716051574/)* · [⬆ Top](#top)

- The goal is to build a centralized audit logging system where:
- Each microservice generates audit events
- Events are pushed to Kafka
- Central systems consume and store them
- This ensures scalability, reliability, and decoupling.
- High-Level Architecture
- Microservices → Kafka → Consumers → Storage / Monitoring
- Microservices act as producers
- Kafka acts as a durable event pipeline
- Consumers handle processing and storage.
- Audit Event Structure
- Each audit event should include:
- Service name
- Action performed (e.g., LOGIN, CREATE_ORDER)
- Resource affected
- Status (SUCCESS / FAILURE)
- Metadata (extra details)
- Correlation ID (for tracing)
- Standardization ensures easy querying and compliance.
- Event Generation in Microservices
- Each service logs key actions like:
- Authentication events
- Data changes (create/update/delete)
- Sensitive operations
- Use a shared logging library to:
- Maintain consistency
- Automatically attach context (user, trace ID)
- Reduce duplicate logic.
- Kafka as the Backbone
- Kafka provides:
- High throughput
- Fault tolerance
- Event durability
- Topic Strategy
- Use a main topic: audit.logs
- Optionally create domain-specific topics
- Partitioning
- Maintains ordering where required.

---

<a id="q-1112" name="q-1112"></a>
### Question 1112: What is Control Producer Throughput, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2019318552319368/)* · [⬆ Top](#top)

- The first step is to slow down the producer so it doesn’t overwhelm Kafka or consumers.
- Configure batching using batch.size and linger.ms
- Limit request rate using max.in.flight.requests.per.connection
- Implement rate limiting at application level
- This ensures producers send data in a controlled manner instead of flooding the system.
- Scale Consumers Horizontally
- Kafka is designed for parallel consumption using partitions.
- Increase the number of consumers in a consumer group
- Ensure topic has enough partitions to support parallelism
- More consumers = faster processing = reduced lag
- Increase Topic Partitions
- If consumer scaling is limited:
- Increase number of partitions in the topic
- This allows more parallel consumption
- ⚠️ Important: Partitioning strategy must ensure proper key distribution.
- Optimize Consumer Processing
- Sometimes the bottleneck is not Kafka, but slow business logic.
- Use async processing or multithreading
- Optimize database calls or external API calls
- Use bulk processing instead of one-by-one handling
- Faster consumers reduce backlog quickly.
- Implement Consumer Flow Control
- Consumers can control how much data they fetch:
- Tune max.poll.records
- Adjust fetch.min.bytes and fetch.max.wait.ms
- This prevents consumers from getting overwhelmed with too many records at once.
- Use Buffering / Queue Layer
- Introduce a buffer between Kafka and processing layer:
- Use in-memory queues or systems like Redis
- Helps absorb traffic spikes temporarily.
- Dead Letter Queue (DLQ)
- If some messages are slow or failing:
- Send problematic messages to a DLQ
- Prevents blocking the main processing pipeline.

---

<a id="q-1113" name="q-1113"></a>
### Question 1113: Inside Kafka: Where Data Moves in Real-Time — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1449299130323224/)* · [⬆ Top](#top)

- Think of Kafka as the nervous system of modern apps 🧠⚡
- Every event flows, gets stored, and is processed instantly.
- ➡️ Producers create events
- ➡️ Topics organize the stream
- ➡️ Partitions split the load for speed
- ➡️ Brokers handle storage & durability
- ➡️ Consumers read and react
- ➡️ Consumer groups scale effortlessly
- 💥 Result: Fast, reliable, and scalable data pipelines.
- Built for systems that can’t afford to slow down.

---

<a id="q-1114" name="q-1114"></a>
### Question 1114: To ensure strict ordering for a specific account in Kafka — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1613792336508027/)* · [⬆ Top](#top)

- To ensure strict ordering for a specific account in Kafka, the producer logic must be designed carefully around partitioning and controlled message flow.
- 🔹 1️⃣ Use Account ID as the Message Key
- Kafka guarantees ordering only within a partition, not across partitions.
- So the key idea is:
- Assign account ID as the message key
- Kafka will always send messages with the same key to the same partition
- All events for one account go to a single partition
- Order is preserved automatically.
- 🔹 2️⃣ Ensure Sequential Message Sending
- Ordering can break if messages for the same account are sent in parallel.
- Best practice:
- Send messages for a specific account one by one (sequentially)
- Avoid multiple threads producing messages for the same account simultaneously.
- 🔹 3️⃣ Enable Idempotent Producer
- Retries can cause duplicate or out-of-order messages.
- Use an idempotent producer
- This ensures:
- No duplicates
- Order is preserved even during retries.
- 🔹 4️⃣ Control In-Flight Requests
- Kafka allows multiple unacknowledged requests at once.
- If one request fails and retries, it may arrive out of order
- Limit in-flight requests (ideally to 1 for strict ordering).
- 🔹 5️⃣ Use Reliable Acknowledgment Settings
- To avoid data loss and maintain order:
- Wait for full acknowledgment from Kafka (all replicas) before sending the next message.

---

<a id="q-1115" name="q-1115"></a>
### Question 1115: What happens when a broker fails?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1464514065403164/)* · [⬆ Top](#top)

- Leader Failure
- Each partition has a leader and multiple follower replicas
- If the leader broker goes down:
- Kafka automatically elects a new leader from the In-Sync Replicas (ISR)
- Producers and consumers automatically switch to the new leader.
- ✔ Minimal disruption
- ✔ No manual intervention
- Follower Failure
- If a follower broker fails:
- There is no impact on read/write operations
- The leader continues serving requests
- ✔ System remains fully operational.
- Data Safety via Replication
- Kafka replicates data across multiple brokers using Replication Factor (RF)
- RF = 3 → Data stored in 3 brokers
- If 1 broker fails → data is still available
- ✔ No data loss (if ISR is maintained)
- 🔹 How Kafka maintains high availability
- Replication Mechanism
- Partitions are replicated across brokers
- Ensures fault tolerance and durability.
- Automatic Leader Election
- Kafka controller detects broker failure
- Instantly promotes a follower to leader.
- In-Sync Replicas (ISR)
- Only fully synchronized replicas are eligible for leader election
- Prevents inconsistent data
- Producer Acknowledgments
- acks=all ensures data is written to all ISR replicas
- Guarantees strong durability even during failures.

---

<a id="q-1116" name="q-1116"></a>
### Question 1116: What is Partition-Based Load Distribution, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/945284424686008/)* · [⬆ Top](#top)

- Kafka topics are divided into partitions, and these partitions are the unit of parallelism. Kafka assigns these partitions to consumers within the same consumer group.
- Each partition is consumed by only one consumer in the group.
- A single consumer can read from multiple partitions.
- Kafka automatically distributes partitions across consumers to balance the workload.
- Example explanation:
- If a topic has 6 partitions and there are 3 consumers in the same group, Kafka will distribute the partitions so that each consumer processes about 2 partitions, ensuring the work is evenly shared.
- Role of the Group Coordinator
- Kafka uses a component called the group coordinator, which is a broker responsible for managing the consumer group.
- The group coordinator handles:
- Consumer registration and membership
- Partition assignment
- Monitoring consumer health
- Triggering rebalancing when needed
- When a consumer joins the group, it communicates with the coordinator to receive its assigned partitions.
- Kafka uses specific strategies to distribute partitions among consumers in a balanced way.
- Common strategies include:
- Range strategy – Assigns sequential partitions to consumers.
- Round-robin strategy – Distributes partitions evenly across all consumers.
- Sticky strategy – Tries to keep previous assignments to reduce movement of partitions.
- These strategies help maintain efficient load balancing.
- Rebalancing Mechanism
- Kafka performs rebalancing whenever the number of consumers in a group changes.
- Rebalancing occurs when:
- A new consumer joins the group
- A consumer leaves or crashes
- The number of topic partitions changes
- During rebalancing, Kafka redistributes partitions among the available consumers so that the workload remains evenly balanced.

---

<a id="q-1117" name="q-1117"></a>
### Question 1117: What is Messages Stored Only in Memory, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1616253053024083/)* · [⬆ Top](#top)

- One common reason is that messages are stored only in application memory while the service is running. Memory is temporary, so when the service restarts, everything stored in memory is cleared and the messages are lost.
- Use a messaging system that persists messages to disk or a database. Reliable message brokers like Apache Kafka or RabbitMQ store messages on disk so they survive service restarts and system failures.
- Non-Durable Queues
- Configure queues to be durable and mark messages as persistent. Durable queues ensure that the queue structure and messages are stored on disk and can be recovered after a restart.
- Missing Message Acknowledgment
- In message processing systems, consumers usually send an acknowledgment (ACK) after successfully processing a message.
- If acknowledgments are not handled properly, messages might be lost when the service crashes or restarts.
- Use reliable acknowledgment mechanisms. The message broker should confirm whether the consumer has processed the message. If the service fails before sending the ACK, the message will be re-delivered to another consumer.
- No Retry or Dead Letter Handling
- If message processing fails and the system does not have a retry mechanism, the message may simply be discarded, resulting in data loss.
- Implement a retry mechanism and a Dead Letter Queue (DLQ).
- Failed messages are retried multiple times.
- If they still fail after several attempts, they are moved to the DLQ for further investigation.

---

<a id="q-1118" name="q-1118"></a>
### Question 1118: What is Real-Time Event Ingestion, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/4201480616740126/)* · [⬆ Top](#top)

- Capture all transactions instantly using an event-driven system (e.g., Kafka) to handle high volume with low latency.
- Data Validation & Enrichment
- Clean and enrich transactions with user history, device info, location, and risk signals.
- Real-Time Feature Engineering
- Generate on-the-fly features like transaction velocity, amount deviation, and geo anomalies using in-memory stores.
- Fraud Detection Engine
- Apply a hybrid approach:
- Rule-based checks for known fraud patterns
- ML models for behavioral and anomaly detection.
- Decision Engine
- Combine rule and ML outputs to generate a fraud risk score and take actions—approve, challenge, or block—within milliseconds.
- Action & Notification Layer
- Trigger transaction blocking and notify users via SMS, email, or app alerts in real time.
- Feedback Loop & Monitoring
- Log outcomes, monitor fraud KPIs, and retrain models continuously to reduce false positives.
- A real-time fraud detection system uses streaming architecture, hybrid rules + ML, and low-latency decisioning to detect and prevent fraud instantly while improving accuracy through continuous feedback.

---

<a id="q-1119" name="q-1119"></a>
### Question 1119: What happens when one service goes down and suddenly your entire order fails?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1527119719243670/)* · [⬆ Top](#top)

- That’s not just a bug
- That’s an architecture problem
- This is where Apache Kafka comes in
- Instead of tightly coupling every service through direct API calls Kafka lets us publish events that multiple services can independently consume
- And the best part
- Those events don’t just represent the current state
- They give us an immutable history of what actually happened
- This is Part 1 of the Kafka series
- We’ll go from Kafka basics to partitions consumer groups replication and eventually production level architecture
- #Kafka #ApacheKafka #SystemDesign #DistributedSystems #BackendDevelopment SoftwareEngineering Microservices TechReels SystemDesignInterview BackendEngineering
- Agahtoomare application may ait service downhune kivaja saip ura order fail hoja hai to problem si rwbakki nahin tumare architecture mein problem hai imaging krho hum e coffee ordering app bhanyata hai user ne phones ek vaneeralate order kara ab order service ko kya kare nakda pe ther paymentservys ko payment kara mein hai berestraa display ko order hum nai loyalty service ko points add kare nai hain aur inventory service ko coffee beans aur cups ka stock update kan to initiali hum kya kare nai order service ek ke kar ke sab ko API koal kare eg payment successful, inventory successful, barista successful, but suddenly loyalty service down ok.
- Now we will fail the customer's order, obviously not, but if the order service directly is calling everyone then exactly this problem is created, if a service is down then the entire system is tangled, this is what we call the spaghetti problem, now you think simple, write an order place in a database and other services will read the database but here is another problem, database primarily tells us the current state, for example order equal, caramel latte, but if he had ordered the vanilla latte, then in the database the history of vanilla latte has been overrighted, but what if the analytics teams know how many times the customer has changed their order, that history is currently gone, we actually just need the current state, we need every action record, an immutable history of everything that happened, and here is the center of the box, the box is explained in simple language as permanent event dairy, instead of order service directly calling payment loyalty and so on, we publish an event that by order 101 placed, the cost of the event is stored, the payment service is consumed, the loyalty service is consumed by the user and the inventory service, now if any service is down then there is no problem, there is an event in the cost of the cost, the service will come back and in the same event we will process, and the most powerful part is that these events are not only for the current consumers, tomorrow your analytics service comes, they can read the old events and reconstruct the history of the business, we call this concept event streaming, and the cost of the concept is implemented on a massive scale, of course the basic building blocks they also understand, the applications that create the event are the producer, the one who reads it is the consumer, the events are organized in categories, they are topics, and of course the servers where the data actually store, they say brokers, multiple brokers are made up of a Kafka cluster, so flow is the producer topic consumer, but here it is easy to understand the Kafka, real magic starts when we ask that if a topic comes in millions of events then how will the Kafka handle this data, multiple consumers how will it be processed, and if this Kafka server crashes then what will the data be?
- we have to understand that Kafka is the most important concept, partitions, consumers, groups, replications, we will see in the next part, this is part one of the Kafka series, so if Kafka has to understand the production level from zero then follows for the next part because next part is where Kafka actually gets interesting.

---

<a id="q-1120" name="q-1120"></a>
### Question 1120: Kafka can handle millions of messages per minute, but how?

> *Source: [DietCokeCode](https://www.facebook.com/reel/40010492061930469/)* · [⬆ Top](#top)

- The answer starts with Partitions.
- Instead of putting every message into one giant list, Kafka splits a topic into multiple partitions that can be processed in parallel.
- But then comes the next question:
- If you have 100 partitions, how do you process them with 100 consumers?
- And what happens if one consumer crashes?
- That’s where Consumer Groups come in.
- This is Part 2 of Kafka From Zero to Production, where we break Kafka down one concept at a time.
- #Kafka #ApacheKafka #SystemDesign #DistributedSystems #BackendEngineering SoftwareEngineering Java Microservices TechReels SystemDesignInterview

---

<a id="q-1121" name="q-1121"></a>
### Question 1121: But what happens when your consumers suddenly start experiencing severe lag?

> *Source: [DietCokeCode](https://www.facebook.com/reel/981658874592580/)* · [⬆ Top](#top)

- Kafka interviews are not just about knowing concepts — they’re about knowing what happens in real-world scenarios. 👀
- In this scenario, we break down how Kafka maintains event ordering using partitions and message keys, and how producer idempotence handles retries without creating duplicates or messing up the order.
- That’s coming in Part 2 👀
- Comment Part 2 if you want the complete approach!
- Interviews may Kafka's related scenario based questions kaffeebar pucho jata hai Maaluaik order ke events hai order created, payment confirmed, shipment requested aur hme exactly this order ko maintain karna hai to Kafka ji kye se karega sabse bhali Kafka orderings sirf single partition ke ender guarantee kar tha hai isle hame tino events ko same partition mein bhajna hava iske liye hme same message ki use karega jeha order ID jeha se order and score 101 ek perfect kye hai Kafka ki ko hash kar ke partition decide kar tha hai to same ki one events same partition mein jayenge leke nintribu yehne liye kye hai what if order created fail uya aur producer nes ko retry kye ho sagta hai original request actually broker tha k pohch kye yo but acknowledgement lost uya producer retry kye hai hai haa aur duplicant event create ho sagta hai yeh retry kye time events ka order disturb ho sagta hai jav use karte hai producer item potence enable dot item potence equal to iske sa producer haa record ko sequence number dhe hai order created zero payment confirmed one shipment requested to broker sequence track krta hai agar sequence zero already accept ho sagta hai aur producer ho sagta retry krta hai Kafka duplicate right ne karega agar sequence one missing her sequence two haa hai broker ho sagta hai so message kye hame partition level order in tethi hai aur producer item potence retries ke time duplicate aur ordering issues handle krta hai leke nkaf kha mein ek aur comment scenario hai agar suddenly hape consumer ho sagta hai to kye simply more consumers add kar dhenge iskha answer jaanne ke le comment karo part two and follow us for more such content

---

<a id="q-1122" name="q-1122"></a>
### Question 1122: What happens when a Kafka consumer crashes?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1182100004498233/)* · [⬆ Top](#top)

- What happens when a Kafka consumer crashes? Will messages be lost or processed twice?
- Let’s understand Offset Commit, At Most Once vs At Least Once, and Automatic vs Manual Commit in Part 1 of our Kafka Deep Dive Series.
- Next up: Consumer Groups & Rebalancing!
- We all know that Kafka is an event streaming platform where producers publish events and consumers consume them. But what happens if a consumer suddenly crashes on a new consumer takes its place?
- How will the new consumer know exactly where to resume reading messages from? Will it continue all the previous message again or will some messages get lost?
- This is where an important Kafka concept comes into play Offset Commit. We're starting a Kafka deep dive series to explore some of Kafka's most important concepts in detail.
- Whenever a consumer reads message from a partition, it internally maintains an Offset that tells it where to read the next message from.
- The consumer periodically commits its progress to Kafka which stores these offsets in an internal topic called underscore underscore consumer underscore offsets.
- This allows a consumer to resume consumption from its last committed offset after restarting. But here's an interesting question, should we commit offsets before processing a message or after processing it?
- There are two approaches, first at most once. Here the consumer commits the offset before processing the message. If the consumer crashes after commuting, but before processing, the message gets skipped permanently.
- Second, at least once. Here the consumer processes the message first and commits the offset afterwards.
- If the consumer crashes after processing, but before commuting, the same message gets processed again after restarting. This prevents message loss, but can lead to duplicate process.
- That's why making your processing logic id important is important.
- Now offset commits can happen in two ways, automatic commit where the consumer automatically commits offset at configured intervals and manual commit where we decide exactly when to commit offsets.
- Manual commits offer two options, commit sync which waits for the commit to complete and commit async which is non blocking and generally faster.
- In the upcoming videos we'll explore other important Kafka concepts like consumer groups, partition assignment and rebalancing in detail, so stay tuned.

---

<a id="q-1123" name="q-1123"></a>
### Question 1123: Because it is true that Kafka is never a problem, it is a problem, how do we use it?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1070192509381713/)* · [⬆ Top](#top)

- Kafka khud production mein problem nahi hai. Usko galat use karna hai.
- Infinite retention, unnecessary partitions, giant topics, oversized messages aur ignored consumer lag — ye 5 mistakes tumhari Kafka pipeline ko silently break kar sakti hain.
- Aur sabse dangerous part? Har baar CPU ya error logs mein kuch suspicious dikhe, zaroori nahi. Kabhi-kabhi problem tab tak dikhti hi nahi jab tak production impact na ho jaaye.
- Is reel mein samjho 5 common Kafka anti-patterns, real-world scenarios aur unke practical fixes.
- Agar tum Backend Developer ho, System Design ki preparation kar rahe ho, ya production mein Kafka use karte ho, toh save kar lo. Interview mein bhi kaam aayega.
- These 5 Kafka mistakes are the result of the production of silent killers and maybe they are still doing it. So let's do one by one. Number 1, make Kafka database.
- Each trip event with infinite retention has been put into Kafka. Then a simple question, what was the date of the trip? The answer was 40 minutes. Remember, Kafka's event is stored in the state.
- Number 2, without thinking of thousands of participants. A logistic company's load was only 50 messages per second and partitions were 2,000. A broker was restarted and in leader election it was 45 seconds.
- The entire pipeline was stopped. These partitions pay 10 gunas load zero drama. Number 3, a giant topic, everything is in it. Order payments, email, everything will be gone.
- Recommendation service, 80% false data filter was doing. And the time of sale has changed. The rule is simple. 1 domain, 1 topic. Number 4, big messages. A health care platform was sending 10 MBs.
- Record to large exception and 2 hours in pipeline. Fix, claim check pattern, file S3 and send it link in Kafka. Number 5, consume a lack of ignore. A bank of fraud deduction consumer on the weekend.
- Lag, 5 million records. Fraud transactions are not checked for hours. And CPU graph is normal. That's why no one knows. Lag monitor, alert. This is Kafka's duty. Then use Kafka in production.
- This is the question of Kafka in the interview. Remember these 5 killers. For real world engineering tips, follow.

---

<a id="q-1124" name="q-1124"></a>
### Question 1124: Duplicate events se double payment kaise rokoge?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1075002218688267/)* · [⬆ Top](#top)

- Kafka interview mein sirf “Retry laga denge” bolna enough nahi hai.
- Interviewer pooch sakta hai:
- Event loss kaise prevent karoge?
- Bug fix ke baad poori event history replay kaise karoge?
- Aur in teeno problems ka solution alag hai.
- 1. Event Loss — Producer + Broker Reliability
- acks=all, min.insync.replicas aur idempotent producer.
- 2. Duplicate Events — Idempotent Consumer
- Unique event ID, deduplication aur atomic database transactions.
- 3. Reprocessing — Deterministic Consumer
- Same events, same final state. Aur replay ke time unnecessary side effects nahi.
- Yaad rakho: Event loss, duplicate processing aur reprocessing ek hi problem nahi hain.
- Agar tum Java Backend, Kafka ya System Design interviews ki preparation kar rahe ho, toh is concept ko save kar lo. Interview mein kaam aayega.
- In the interview, you asked if you have an interview or an event-driven architecture. The interview will be clear, so how will you handle the event-loss?
- If you come to duplicate events and have to replay the entire data, then most of the people are stuck here.
- Because they think that there is only one problem, and when you click on the retrial, the difference is that these three problems are different, and the three are different. The first problem is event-loss.
- The event has never reached. The producer has sent the broker down, the retrial is not there. The leader has accepted it, but the replicator has already crashed.
- The fix is not in consumer, the fix is in producer and broker. There are all the axiots in the Kafka. The main instant replicator is more than one, and the producer of the item is on the producer.
- The second problem is duplicates. The twist is that duplicates are fixed by the loss of the loss. At least one's delivery means where the doubt is sent there twice. The consumer has processed the payment.
- The same event will come again before committing the offset. The customer's card has been charged twice. The fix is the item-potent consumer. Every event has a unique idea.
- Before processing, check whether this idea is first seen or not. And to save the idea and apply the effect, both should be in the same transaction. If the crash is in between, the problem will come back.
- The third problem is reprocessing. This is not an accident. This is what happens when it is asked. The bug fix was offset reset. The full history replicator is here. There is no work here.
- Here is the deterministic consumer. The same event, the same final state, every time. And the replicator should not be in the emails and payments. The side effects should be different from the state rebuilds.
- So remember. The loss of the fix is producer and broker. Duplicate the fix, item-potent consumers. Reprocessing the fix, deterministic logic. One broker, three failures, three fixes.
- Next time, if you write on resume, you can keep the answer ready. Follow the next system design question.

---

<a id="q-1125" name="q-1125"></a>
### Question 1125: MySQL aur Kafka ke beech consistency kaise break hoti hai?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1103382272298682/)* · [⬆ Top](#top)

- Production mein order save ho gaya, lekin Kafka event kabhi publish hi nahi hua. Result? Order lost nahi hua database mein, par warehouse ko uske baare mein pata hi nahi chala. 🚨
- Ye hai Dual Write Problem — aur backend system design interviews mein ek important concept.
- Is reel mein samjho:
- 🔹 Dual Write Problem kya hai?
- 🔹 @Transactional Kafka ko guarantee kyun nahi karta?
- 🔹 Transactional Outbox Pattern is problem ko kaise solve karta hai?
- 🔹 Debezium polling se better approach kyun ho sakta hai?
- Agar aap Java, Spring Boot, Kafka ya System Design seekh rahe ho, toh ye concept production systems aur interviews dono ke liye important hai.
- Part 2 mein samjhenge Debezium aur Change Data Capture (CDC) — jisse database ke logs read karke events publish kiye ja sakte hain.
- Comment “PART 2” if you want the Debezium explanation! 👇
- Production make order gap or interview make offer 2nd of the same Customer has ordered Success screen but where is the order?
- Never reach No error nor alert Think about it Springgoo tab Order came You did 2 work First I saved the order in my SQL Second Send an event on the Kafka so that they can know inventory and notification Means for one work 2 different places In one database 1 Kafka And this is a dual write problem Both places are written But no guarantee Both of them will be successful Now think Dewey order saved And in the next meeting 2nd of the Kafka Order is not an event Or after Dewey commit App crashed Retry who will do it It was in memory And in the interview Common mistake Add the read transactional No Transactional only database is saved The Kafka is not his problem 2 other systems No shared commit So what is the fix?
- Transactional outbox pattern 2 places 1 place Order save And in the same transaction In an outbox table Event be saved Commit 2 save Fail Then a relay process Every second Pull out the outbox table New events are taken And publish the Kafka App crashed It is safe in event db But wait Every second database Pull out When a new event Not only This is better Which is The lock on the database Name is Debezium In part 2 Follow

---

<a id="q-1126" name="q-1126"></a>
### Question 1126: Kafka vs RabbitMQ — Which one have you worked with?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1483818446986059/)* · [⬆ Top](#top)

- Both move messages between services, but they solve very different problems.
- RabbitMQ is great for routing and processing tasks.
- Kafka is built for storing, streaming, and replaying events.
- Kafka, RabbitMQ, Kafka vs RabbitMQ, message broker, message queue, event streaming, distributed systems, system design, backend engineering, Apache Kafka, RabbitMQ exchange, Kafka topics, Kafka partitions, consumer offset, event driven architecture, task queue, software engineering, system design interview

---

<a id="q-1127" name="q-1127"></a>
### Question 1127: Ever wonder about the architectural patterns powering the apps and platforms we use every day?

> *Source: [ByteByteGo](https://www.facebook.com/reel/788649952710600/)* · [⬆ Top](#top)

- Top Architectural Patterns
- Let's unpack five key designs. Layered Architecture separates components into presentation, business logic, and data access layers. A classic example is model view presenter.
- Then we have event-driven architecture, where components communicate by events. CQRS is a good example, separating write from read operations.
- Microkernel architectures keep core functionality in a small kernel and extensibility through plug-ins. The Eclipse IDE showcases this with its plug-in-based architecture.
- Microservices architecture breaks applications into small, loosely coupled services. Netflix uses this for everything from recommendations to billing. Monolithic architecture bundles all components into a single unit.
- The modular monolith emphasizes clear boundaries within the codebase for easier maintenance.

---

<a id="q-1128" name="q-1128"></a>
### Question 1128: Why Use Async Message Queues Kafka/RabbitMQ Instead of Synchronous Service Calls?

> *Source: [Amigoscode](https://www.facebook.com/reel/1316879433616144/)* · [⬆ Top](#top)

- If email service is down, the entire order fails. Use async messaging with a queue (Kafka/RabbitMQ). Save the order, publish an event, return immediately. Downstream services process independently.
- Decouple and fail gracefully.

---

<a id="q-1129" name="q-1129"></a>
### Question 1129: How Do You Scale WebSockets Horizontally Beyond One Server Using Redis Pub/Sub?

> *Source: [Amigoscode](https://www.facebook.com/reel/2143406426409244/)* · [⬆ Top](#top)

- With multiple servers, user A on Server 1 can’t directly message user B on Server 2.
- Use a pub/sub system like Redis Pub/Sub — when Server 1 gets a message for user B, it publishes to a channel that Server 2 subscribes to. Horizontal scaling requires coordination.

---

<a id="q-1130" name="q-1130"></a>
### Question 1130: Transactional Outbox Pattern is a distributed system design pattern used to ensure reliable event publishin...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/29861232620146982/)* · [⬆ Top](#top)

**Full Question:** Transactional Outbox Pattern is a distributed system design pattern used to ensure reliable event publishing between a database and a message broker like Kafka. — Why is it needed?

- How it works:
- Application saves business data and an event in an Outbox table within the same DB transaction.
- A background worker or CDC (Debezium) reads the Outbox table.
- The event is published to Kafka.
- Consumers process the event asynchronously.
- Prevents the dual-write problem (DB updated but Kafka publishing fails).
- Ensures events aren’t lost after a successful DB commit.
- Provides reliable eventual consistency between services.
- Example: Order placed → Order saved in DB + Outbox event → Kafka → Notification Service.
- Interview Tip: The Outbox Pattern typically guarantees at-least-once delivery, not exactly-once processing. Consumers should be idempotent to handle duplicate events.

---

<a id="q-1131" name="q-1131"></a>
### Question 1131: What does it do to optimize this thing?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/967385916427235/)* · [⬆ Top](#top)

- Kafka Zero Copy = Kafka sends data from the OS page cache directly to the network socket, avoiding unnecessary copying through application memory.
- What does zero copy mean? First of all, let's understand a normal flow. On your data disk, you have to send a consumer. First of all, you copy the data on the kernel.
- With kernel OS buffer, the data is copied on your application layer so that you can send it on the sockets. Okay, so there are two more copies here. On one kernel level or on the application level.
- Then you have to send the socket to the network and then in the consumer. It uses zero copy. Nothing is very simple. All your logs are here. First of all, you have to load the kernel on the kernel page.
- On the kernel level. From there, directly, instead of copying to the application layer, you can use the directly send file system command and send it on the socket. So, what is the benefit of this?
- When you were creating an extra copy. It was like double time. That's your reason. So, you have passed your bypass. The JVM for data transfer. What is the benefit of this?
- The fewer copies, the lower CPU, higher throughput. And what is the loss in this? More CPU. You are creating an extra copy. More memory. Moreover, it uses the same property of the Kafka.
- So, the word unnecessary data copies through the application memory. The Kafka uses OS mechanism commonly associated with send file. Payload does not need to copy it into the Kafka's broker, JVM heap, before sending it.
- This is the benefit. For such videos, follow me. I am going to make a lot of videos. If you want to study live, I will study live classes too. Let's meet in the next video. Follow.

---

<a id="q-1132" name="q-1132"></a>
### Question 1132: What is Kafka and Redis 50+ questions, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1089553847052824/)* · [⬆ Top](#top)

- Please follow me if you don't have the help of this sheet of Kafka and Redis related questions There are 50 questions of Kafka and Redis related questions of the sheet which are covered in every technical depth Starting from the ISR, consumer lag, zero copy All Kafka questions are asked in the interviews Redis related questions are also asked Many people only fail in small technical questions Now it will not happen I have made this sheet with answers So comment Kafka Your DM will be sheeted And read it It is very important Kafka and Redis There is no question of Kafka and Redis Comment and follow

---

<a id="q-1133" name="q-1133"></a>
### Question 1133: What does this thing optimizes the Kafka?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1795781238128700/)* · [⬆ Top](#top)

- Zero-copy is an operating system optimization that lets Apache Kafka transfer data from disk straight to the network card without passing it through the Kafka application memory
- One thing that makes a lot of effort is its name is zero copy. I will explain it in 30 seconds. What does zero copy mean? First of all, let's understand a normal flow. Your data is on the disk.
- You have to send a consumer. First of all, you copy it on the kernel. You copy it on the kernel OS buffer. There, your data is copied on the application layer so that you can send it on the socket.
- Okay, so here it is copying twice. It is on one kernel level or on the application level. After that, you have to send the socket to the network and on the consumer. What does it do? It uses zero copy.
- Nothing is very simple here. All your logs are here. First of all, the data is loaded in the kernel page cache. It goes on the kernel level.
- There, directly, instead of copying to the application layer you can use the directly send file system command and send it on the socket. So, what is the benefit of this? When you were creating an extra copy.
- It was twice the time that it was saved. So, you have passed the bypass here. What is the benefit of the Kafka JVM for data transfer? What is the benefit of this? There are fewer copies. Lower CPU, higher throughput.
- And what is the purpose of this? More CPU. You are creating an extra copy. More memory, more memory. What is the benefit of the Kafka?
- So, the benefit of the Kafka is the unnecessary data copies through the application memory. The benefit of the Kafka uses OS mechanism commonly associated with send file.
- Payload does not need to copy it into the Kafka's broker JVM heap before sending it. This benefit is the benefit. Follow me for such videos. If you want to study live, I will study live classes.
- See you in the next video. Follow.

---

<a id="q-1134" name="q-1134"></a>
### Question 1134: Multiplication system has multiple components First of all, we understand the flow You can have a client, m...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1405239281747697/)* · [⬆ Top](#top)

**Full Question:** Multiplication system has multiple components First of all, we understand the flow You can have a client, mobile application You can have a web application Second, services can also be They will send the request to the notification system Before the API gateway request It will authenticate that the request is valid After that, your request will go to the notification service Where your business logic will be How do you want to send the notification?

- Entire logic resides in business Template engine will be there You can take the idea What type of templates you want to make? What type of notification you want to send?
- The user preference will be The user's consequence Which type of notification we want from the user You will have data layer You can store the notification If you want to try re-try You can store it The user's data is also with you After that, the notification service You can send your request to the message queue Why does the message queue forward?
- Because thousands of requests are bombarded here There will be a lot of notification The workers who work directly Push notification worker Email delivery worker SMS delivery worker They will not be able to handle the load Directly synchronously That is why we have to send the signal That is why we have to send the signal That is why we have to store the message So the message queue will be there The workers will send the message And the notification message will be there That push notification can also be sent to the email After that, the workers will send their data Your third party provider Actually, your phone is sent to you FCM Apple Push for Apple Devices Firebase Cloud Manager for our Android Sandgrade, as you want to send the third party You can use SMS to send it The basic idea is that the notification system This is not a complete design If you want to understand the notification in detail So that you can do as you do So that my live cohorts have been launched From 18th July The classes of live classes Follow and comment on the system design All the details will come to you And to get the basic idea and notification system I want to interact with the interviews So I will meet you in the next video

---

<a id="q-1135" name="q-1135"></a>
### Question 1135: bhai low-level design ka use kar ke mere ke student ne data pipeline ko jo time tha wo 90 minutes se... — H...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1488750025997153/)* · [⬆ Top](#top)

**Full Question:** bhai low-level design ka use kar ke mere ke student ne data pipeline ko jo time tha wo 90 minutes se... — How does it work and what are the key takeaways?

- bhai low-level design ka use kar ke mere ke student ne data pipeline ko jo time tha wo 90 minutes se reduce kar ke 10 minutes kar di to bhai e story a my ek student ki jhano ne aapni company ganna re geeshu siap solve kar hai te to dekha ki data pipeline mein 90 minutes ka time lagra hai jabh rune debak kiya to pata chalao jo kafka ke connection se wo multiple times kriya tore te ideli wo reuse onee chayethe baat wo harbar kriya tore te hi haapar ono ne use ka singleton design pattern ki bhai ek hi object kriya to ka uc ko baarbar haap use kar sakti ho iska use kar ke ki hava jo number of connection te wo significantly reduce hoge and jo connection kriya tore time lagra hai wo reduce baagar ono message bhi dek sakti ho none personali merkoi message bheja to bhai low-level design ko ka deep man understand kar ke paa jaayethe to aap kaa kaa usko use nain kar sakti ho bhai course ka last day bachaha hai kaal course ka start hoja aayethe kaar haapko interest tootsap join kar sakti ho mil thank course ka nidhar

---

<a id="q-1136" name="q-1136"></a>
### Question 1136: five design patterns which you should know, and the number one is my favorite — How does it work and what a...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1463852185206564/)* · [⬆ Top](#top)

**Full Question:** five design patterns which you should know, and the number one is my favorite — How does it work and what are the key takeaways?

- Fifth one is decorator design pattern. When there is a need to add things dynamically, you want to add things without changing or existing code.
- For example, you have a notification system, you want to add a retry mechanism without changing the notification logic, you can use decorator design pattern. Fourth one is singleton design pattern.
- When there is a need that your entire system should have only one single instance of a particular class, then this design pattern helps.
- For example, configuration manager, logger system cache instance, you want only one instance of that in an entire system. Singleton design pattern will be used. Third one is observer design pattern.
- When there is a need that one object changes should reflect multiple other objects.
- Change in one object should impact other objects, event driven architecture, Kafka consumer, Pub, Sub, notification system, these uses observer design pattern. Second one is factory design pattern.
- When there is a need to hide the object creation logic completely from the business, then the factory design pattern will work.
- For example, you need, you have five types of notification, you really don't care how they are created. You will just add the factory hey, give me the object, it will simply give you that object.
- Now the first in the list is a strategy design pattern. This is a really, really important and very common design pattern. Let's see of different types of things.
- Let's for example, to short, shorting is a problem and more short, quick short, heap short, selection short, these are strategies to solve the shorting problem.
- Dynamically you can change the strategies to solve a specific problem. That is a strategy design pattern. Okay, it is really, really simple and easy to understand.
- If you really want to learn LLD in depth and crack all your LLD interviews, check out my resource and courses, comment LLD roadmap, I'll send you free roadmap, check out my course for extra details.
- Bye bye, take care Namaskar.

---

[⬅ Prev: Page 12](04-messaging-kafka-event-driven-systems-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 14 ➡](05-apis-web-protocols-computer-networking-p1.md)
