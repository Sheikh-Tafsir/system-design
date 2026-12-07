<a id="top"></a>
# 2. Databases, SQL, NoSQL & Query Optimization (Part 3 of 4)

[⬅ Prev: Page 7](02-databases-sql-nosql-query-optimization-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 9 ➡](02-databases-sql-nosql-query-optimization-p4.md)

- **Page:** 8 of 33 | **Questions:** `Q681–Q780` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q481–580`)](02-databases-sql-nosql-query-optimization-p1.md) · [Part 2 (`Q581–680`)](02-databases-sql-nosql-query-optimization-p2.md) · **Part 3 (`Q681–780`)** · [Part 4 (`Q781–879`)](02-databases-sql-nosql-query-optimization-p4.md)

<details>
<summary><strong>📑 Questions on This Page (Q681–Q780)</strong> — click to expand jump links</summary>

681. [Question 681: How do you deploy Independent Kafka Clusters Across Regions?](#q-681)
682. [Question 682: Verify Kafka Partitioning Strategy – Ensure events with the same key such as orderId or customerId ... — Ho...](#q-682)
683. [Question 683: What is Verify the partitioning strategy, and how does it work?](#q-683)
684. [Question 684: What is Cluster Sizing and Storage Planning, and how does it work?](#q-684)
685. [Question 685: Analyze the Existing Service & Identify Bounded Contexts — How does it work and what are the key takeaways?](#q-685)
686. [Question 686: How do you deploy Services Across Multiple Regions?](#q-686)
687. [Question 687: What is Leverage Kafka Partitioning for Ordering Guarantees, and how does it work?](#q-687)
688. [Question 688: Think both methods do the same thing?](#q-688)
689. [Question 689: How do you design Flow: Send SMS Only After Successful Payment Processing?](#q-689)
690. [Question 690: How do you use Saga Pattern?](#q-690)
691. [Question 691: What is Batch Processing, and how does it work?](#q-691)
692. [Question 692: Processing 1 million payment transactions per minute ~16,700 per second requires a Kafka design that... — H...](#q-692)
693. [Question 693: What is Horizontal Scaling with Auto-Scaling, and how does it work?](#q-693)
694. [Question 694: Find records missing from another table in SQL Server, without these two traps — Which customers have no or...](#q-694)
695. [Question 695: One bad value can break your whole SQL query — How does it work and what are the key takeaways?](#q-695)
696. [Question 696: Building a booking or appointment system?](#q-696)
697. [Question 697: Compare two tables in SQL Server and find every changed value, not just the easy ones — How many does your ...](#q-697)
698. [Question 698: Want to know each user's login streak?](#q-698)
699. [Question 699: How do you delete duplicate rows in SQL Server and keep only the latest one?](#q-699)
700. [Question 700: Find duplicate customer emails in SQL Server, without falling for these traps — 🔍 Want the actual records?](#q-700)
701. [Question 701: Got one row per sale but want one column per quarter?](#q-701)
702. [Question 702: Got one row per item but need one row per customer?](#q-702)
703. [Question 703: How do you find the top 3 products in every category in SQL Server?](#q-703)
704. [Question 704: Calculate a running balance with SUM OVER in SQL Server — How does it work and what are the key takeaways?](#q-704)
705. [Question 705: Want to compare each month with the one before?](#q-705)
706. [Question 706: What is the difference between ROW NUMBER vs RANK vs DENSE RANK in SQL Server: how they handle ties, and wh...](#q-706)
707. [Question 707: Trying WHERE rn = 1 in the same query?](#q-707)
708. [Question 708: CTE vs Temp Table in SQL Server: which should you use?](#q-708)
709. [Question 709: What is the difference between CTE vs Subquery in SQL Server, and when should you use each?](#q-709)
710. [Question 710: Why do SQL joins produce duplicate rows?](#q-710)
711. [Question 711: CROSS APPLY vs OUTER APPLY in SQL Server — Need each customer's latest order?](#q-711)
712. [Question 712: What is the difference between Correlated vs non-correlated subqueries in SQL Server, and when should you u...](#q-712)
713. [Question 713: Need order details like OrderID and Amount?](#q-713)
714. [Question 714: What is the difference between NOT EXISTS vs NOT IN in SQL Server, and when should you use each?](#q-714)
715. [Question 715: SELF JOIN in SQL Server, with a real-world example — How does it work and what are the key takeaways?](#q-715)
716. [Question 716: CROSS JOIN in SQL Server: when is it useful?](#q-716)
717. [Question 717: What is the difference between LEFT JOIN vs FULL OUTER JOIN in SQL Server, and when should you use each?](#q-717)
718. [Question 718: What is the difference between UNION vs UNION ALL in SQL Server, and when should you use each?](#q-718)
719. [Question 719: LIKE and pattern matching in SQL Server — How does it work and what are the key takeaways?](#q-719)
720. [Question 720: SQL Server CASE expression explained in 60 seconds — Wrong WHEN order?](#q-720)
721. [Question 721: What is the difference between SQL Server isnull vs coalesce: both replace NULL values, but isnull takes ex...](#q-721)
722. [Question 722: What is the difference between SQL count vs count column in SQL Server: count counts all rows, while count ...](#q-722)
723. [Question 723: What is ORDER BY looks simple, and how does it work?](#q-723)
724. [Question 724: TOP grabs the first N rows. OFFSET FETCH skips rows and fetches the next set, which is ideal for paging. He...](#q-724)
725. [Question 725: Where filters individual rows before the data is grouped?](#q-725)
726. [Question 726: SQL learning becomes easier when you follow a clear path — How does it work and what are the key takeaways?](#q-726)
727. [Question 727: How does MongoDB actually organise your data?](#q-727)
728. [Question 728: How do you return only the most recent order for each customer?](#q-728)
729. [Question 729: Need just the highest or lowest values?](#q-729)
730. [Question 730: CTEs make complex SQL easier to read and maintain — How does it work and what are the key takeaways?](#q-730)
731. [Question 731: Duplicate customer records can quietly create messy CRM data — How does it work and what are the key takeaw...](#q-731)
732. [Question 732: Advanced aggregation helps you summarise groups and calculate condition-based metrics in one query — How do...](#q-732)
733. [Question 733: Window functions let you calculate across related rows without collapsing the result set — How does it work...](#q-733)
734. [Question 734: Swipe through the full breakdown: why window functions preserve every row instead of collapsing them like G...](#q-734)
735. [Question 735: Duplicate records can quietly cause reporting errors and data quality issues — How does it work and what ar...](#q-735)
736. [Question 736: NULL doesn’t behave like a normal value in SQL — How does it work and what are the key takeaways?](#q-736)
737. [Question 737: How would you efficiently count how many times a word appears in a specific book?](#q-737)
738. [Question 738: that separates people who've memorized the syntax from people who actually understand what a CTE is doing b...](#q-738)
739. [Question 739: SQL is not processed in the same order it is written — How does it work and what are the key takeaways?](#q-739)
740. [Question 740: What is Master Python Tuples, and how does it work?](#q-740)
741. [Question 741: Think you know how to find the second-highest salary in SQL?](#q-741)
742. [Question 742: What is Master Python Lists, and how does it work?](#q-742)
743. [Question 743: that trips up even experienced developers?](#q-743)
744. [Question 744: Ever seen SQL statements sorted into DDL, DML, DCL, TCL, and DQL and wondered what that actually means?](#q-744)
745. [Question 745: Understand SQL’s logical processing order—not just the order it is written — How does it work and what are ...](#q-745)
746. [Question 746: Next row comparison is useful when you want to compare each record with what comes after it — How does it w...](#q-746)
747. [Question 747: Previous row comparison is a powerful SQL Server technique — How does it work and what are the key takeaways?](#q-747)
748. [Question 748: Yearly running totals are useful when you need cumulative values that reset every year — How does it work a...](#q-748)
749. [Question 749: Monthly running totals are useful when you want the total to restart every month — How does it work and wha...](#q-749)
750. [Question 750: Running maximum helps you track the highest value seen so far in SQL Server — How does it work and what are...](#q-750)
751. [Question 751: Running minimum helps you track the lowest value seen so far in SQL Server — How does it work and what are ...](#q-751)
752. [Question 752: Moving sum helps you add values across a rolling window in SQL Server — How does it work and what are the k...](#q-752)
753. [Question 753: Moving average helps you smooth out row-by-row changes in SQL Server — How does it work and what are the ke...](#q-753)
754. [Question 754: Running average helps you track how the average changes after each row — How does it work and what are the ...](#q-754)
755. [Question 755: Conditional running totals are useful when only some rows should contribute to the cumulative value — How d...](#q-755)
756. [Question 756: Running counts are useful when you want to number rows cumulatively without grouping the data — How does it...](#q-756)
757. [Question 757: Running total per group is used when each group needs its own separate cumulative total — How does it work ...](#q-757)
758. [Question 758: Running totals are one of the most useful SQL Server window function patterns — How does it work and what a...](#q-758)
759. [Question 759: NULL values are common in real data — How does it work and what are the key takeaways?](#q-759)
760. [Question 760: What is Convert text dates safely in SQL, and how does it work?](#q-760)
761. [Question 761: Need a default value instead of NULL?](#q-761)
762. [Question 762: Seek pagination becomes safer when your sort column has repeated values — How does it work and what are the...](#q-762)
763. [Question 763: Keyset pagination is a faster way to load the next page of data in SQL — How does it work and what are the ...](#q-763)
764. [Question 764: SQL pagination becomes easier when you know the OFFSET formula — How does it work and what are the key take...](#q-764)
765. [Question 765: SQL pagination helps you return data page by page instead of loading everything at once — How does it work ...](#q-765)
766. [Question 766: Data bucketing helps you turn raw numbers into meaningful groups — How does it work and what are the key ta...](#q-766)
767. [Question 767: SQL streak problems become much easier when you know the ROW NUMBER pattern — How does it work and what are...](#q-767)
768. [Question 768: Gap and island is a powerful SQL pattern for grouping continuous date ranges — How does it work and what ar...](#q-768)
769. [Question 769: LAG is useful when you need to compare each row with the previous row — How does it work and what are the k...](#q-769)
770. [Question 770: ROWS and RANGE can give different results in SQL window functions — How does it work and what are the key t...](#q-770)
771. [Question 771: Top N per group is one of the most useful SQL patterns — How does it work and what are the key takeaways?](#q-771)
772. [Question 772: IN and EXISTS can both help you check whether matching records exist in another table — How does it work an...](#q-772)
773. [Question 773: Semi join helps you find rows that have a match — How does it work and what are the key takeaways?](#q-773)
774. [Question 774: Anti join is a simple way to find what is missing — How does it work and what are the key takeaways?](#q-774)
775. [Question 775: What is SQL COUNT has three useful patterns, and how does it work?](#q-775)
776. [Question 776: Duplicate emails can quietly break your data quality — How does it work and what are the key takeaways?](#q-776)
777. [Question 777: Correlated subqueries are useful when the inner query depends on the current row from the outer query — How...](#q-777)
778. [Question 778: INTERSECT in SQL keeps only the rows that appear in both result sets — How does it work and what are the ke...](#q-778)
779. [Question 779: EXCEPT helps you find what exists in one result but not in another — How does it work and what are the key ...](#q-779)
780. [Question 780: UNPIVOT in SQL turns columns back into rows — How does it work and what are the key takeaways?](#q-780)

</details>

---

<a id="q-681" name="q-681"></a>
### Question 681: How do you deploy Independent Kafka Clusters Across Regions?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1745567463526930/)* · [⬆ Top](#top)

- Create separate Kafka clusters in different geographic regions (Primary and Disaster Recovery).
- This ensures high availability, so if the primary region fails, the secondary cluster can continue serving applications with minimal downtime.
- Use MirrorMaker 2 or Cluster Linking
- Configure Kafka MirrorMaker 2 (MM2) or Cluster Linking to continuously replicate topics, consumer offsets, and metadata from the primary cluster to the DR cluster. This keeps data synchronized in near real time.
- Ensure Reliable Replication Configuration
- Use a suitable replication factor, acks=all, idempotent producers, and retry mechanisms to guarantee message durability and minimize the risk of data loss during failures or network issues.
- Implement Automated Failover
- Configure DNS failover, load balancers, or orchestration tools to automatically redirect producers and consumers to the DR cluster when the primary region becomes unavailable. This reduces Recovery Time Objective (RTO).
- Monitor Replication Health
- Continuously monitor replication lag, broker health, throughput, and synchronization status using monitoring tools such as Prometheus and Grafana. Set up alerts to quickly detect and resolve replication issues.
- Regularly Test Disaster Recovery
- Perform periodic disaster recovery drills by simulating regional failures and validating failover, data consistency, and recovery procedures.
- Regular testing ensures the DR strategy is reliable and meets business continuity requirements.

---

<a id="q-682" name="q-682"></a>
### Question 682: Verify Kafka Partitioning Strategy – Ensure events with the same key such as orderId or customerId ... — Ho...

> *Source: [Codewithsushant](https://www.facebook.com/reel/4377412992519916/)* · [⬆ Top](#top)

**Full Question:** Verify Kafka Partitioning Strategy – Ensure events with the same key (such as orderId or customerId)... — How does it work and what are the key takeaways?

- Verify Kafka Partitioning Strategy – Ensure events with the same key (such as orderId or customerId) are always sent to the same partition, since Kafka guarantees ordering only within a single partition.
- Check Producer Configuration – Review settings like enable.idempotence, acks, retries, and max.in.flight.requests.per.connection to prevent retries from causing events to be written out of order.
- Inspect Consumer Concurrency – Confirm that a partition is processed by only one consumer thread at a time. Parallel processing of the same partition can result in out-of-order event handling.
- Monitor Consumer Lag and Rebalancing – Check for high consumer lag or frequent consumer group rebalances, as these can interrupt processing and lead to unexpected message sequencing.
- Validate Offset Management – Ensure offsets are committed only after successful processing. Incorrect offset commits can cause duplicate or skipped processing, making the order appear inconsistent.
- Analyze Logs and Metrics – Review producer logs, consumer logs, partition assignments, offsets, and timestamps to trace the complete event flow and identify where the ordering issue occurs.

---

<a id="q-683" name="q-683"></a>
### Question 683: What is Verify the partitioning strategy, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1698110248103362/)* · [⬆ Top](#top)

- Check whether related events are sent to the same partition. In messaging systems like Kafka, message ordering is guaranteed only within a single partition.
- If events with the same key are distributed across multiple partitions, consumers may process them out of order.
- Check consumer configuration and parallel processing
- Review the number of consumer instances, threads, and partition assignments. Multiple consumers or concurrent processing can cause messages to be handled in a different order, even if they were published correctly.
- Inspect offset management and commits
- Ensure offsets are committed only after successful message processing. Incorrect offset commits, consumer restarts, or retries can result in events being reprocessed or appearing out of sequence.
- Analyze processing delays and retry mechanisms
- Check for slow database operations, external API calls, or retry logic that may delay some events. Faster messages can finish processing before earlier ones, leading to out-of-order execution.
- Review producer and broker configuration
- Verify producer settings such as retries, idempotence, and maximum in-flight requests. Incorrect configuration can sometimes cause message reordering before consumers receive the events.
- Monitor logs and validate event sequence
- Use sequence numbers, timestamps, and correlation IDs to trace each event from producer to consumer. Comparing producer logs, broker metrics, and consumer logs helps identify exactly where the ordering issue occurs.

---

<a id="q-684" name="q-684"></a>
### Question 684: What is Cluster Sizing and Storage Planning, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1572026680947818/)* · [⬆ Top](#top)

- Estimate the total storage required based on data ingestion rate, retention period, replication factor, and expected growth.
- Provision enough disk capacity with additional buffer (20–30%) to avoid running out of space during traffic spikes or future expansion.
- Replication Factor and Fault Tolerance
- Use a replication factor of at least 3 to ensure high availability and data durability. Replicated partitions protect against broker failures, allowing the cluster to continue serving data without loss.
- Partitioning Strategy
- Choose an appropriate number of partitions to distribute data evenly across brokers and enable parallel reads and writes.
- Proper partitioning improves throughput, simplifies scaling, and prevents hotspots on individual brokers.
- Retention and Log Management
- Configure retention policies based on time (retention.ms) or size (retention.bytes) to efficiently manage the 100 TB of stored data.
- Enable log segment rolling and cleanup to reclaim storage automatically while meeting business retention requirements.
- Hardware and Performance Optimization
- Use high-capacity SSDs or fast NVMe storage, sufficient CPU and memory, and a high-bandwidth network (10 Gbps or higher).
- Dedicated disks for Kafka logs and proper OS tuning help maintain consistent performance under heavy workloads.
- Monitoring, Scalability, and Disaster Recovery
- Continuously monitor disk usage, broker health, consumer lag, and throughput using tools such as Prometheus and Grafana.
- Design the cluster to scale horizontally by adding brokers, and implement regular backups or cross-cluster replication (e.g., MirrorMaker 2) for disaster recovery and business continuity.

---

<a id="q-685" name="q-685"></a>
### Question 685: Analyze the Existing Service & Identify Bounded Contexts — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2580723325707541/)* · [⬆ Top](#top)

- Start by understanding the responsibilities of the current TransactionService. Identify independent business capabilities such as Payment, Account Management, Transaction History, Notifications, and Fraud Detection.
- These become separate microservices based on domain boundaries.
- Use the Strangler Fig Pattern
- Instead of rewriting everything at once, gradually move functionality from the monolith to new microservices. Route only specific requests to the new service while the remaining requests continue to use the old service.
- This minimizes risk and avoids customer impact.
- Introduce an API Gateway
- Place an API Gateway in front of the application so clients continue using the same APIs.
- The gateway intelligently routes requests to either the old TransactionService or the new microservices, making the migration completely transparent to customers.
- Decouple Communication with Events
- Use an event-driven approach with Kafka or another message broker for asynchronous communication.
- For example, after a transaction is completed, publish a TransactionCompleted event so services like Notifications, Analytics, and Fraud Detection can react independently without tight coupling.
- Migrate Data Incrementally
- Avoid moving the entire database at once. Gradually migrate data to service-specific databases using techniques like Change Data Capture (CDC), database replication, or dual writes (carefully implemented).
- Validate data consistency before retiring the old database.
- Deploy Gradually with Monitoring & Rollback
- Use Blue-Green or Canary Deployment to release new services to a small percentage of users first. Continuously monitor latency, error rates, and business metrics.
- If any issue occurs, quickly roll back to the previous version without impacting customers.

---

<a id="q-686" name="q-686"></a>
### Question 686: How do you deploy Services Across Multiple Regions?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1035743535583300/)* · [⬆ Top](#top)

- Deploy identical microservices in two or more geographic regions (e.g., US-East, Europe, Asia).
- This ensures that if one region becomes unavailable due to an outage or disaster, the other regions can continue serving user requests without interruption.
- Use Global Load Balancing and Traffic Routing
- Implement a global load balancer with DNS-based or latency-based routing to direct users to the nearest healthy region.
- If one region fails, traffic is automatically redirected to another active region, ensuring high availability.
- Replicate Data Across Regions
- Use cross-region database replication with synchronous or asynchronous replication based on business requirements. Regularly back up data and ensure consistency so applications can recover quickly with minimal data loss.
- Automate Infrastructure and Failover
- Use Infrastructure as Code (IaC) tools like Terraform or CloudFormation along with Kubernetes for automated deployments.
- Configure automatic health checks and failover mechanisms to reduce recovery time and eliminate manual intervention.
- Monitor, Test, and Validate Disaster Recovery
- Continuously monitor application health, infrastructure, and replication status using monitoring tools.
- Perform regular disaster recovery drills and failover testing to verify that systems can recover successfully during real-world failures.
- Ensure Stateless Services and Shared Configuration
- Design microservices to be stateless so they can run in any region without dependency on local storage.
- Store configurations, secrets, and session data in centralized or replicated services to maintain consistency across all regions.

---

<a id="q-687" name="q-687"></a>
### Question 687: What is Leverage Kafka Partitioning for Ordering Guarantees, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1446000360881483/)* · [⬆ Top](#top)

- Kafka guarantees message order only within a single partition.
- Design your topic with an appropriate number of partitions and ensure related messages (e.g., same user ID, order ID, or account ID) are routed to the same partition using a consistent partition key.
- This preserves ordering while enabling parallel processing across partitions.
- Process Partitions in Parallel, Not Messages Within a Partition
- Assign each partition to a dedicated processing thread or worker. Multiple partitions can be consumed concurrently, but messages from the same partition should be processed sequentially.
- This approach maximizes throughput while maintaining strict ordering guarantees.
- Use Key-Based Worker Queues
- For higher concurrency, consume records in parallel but route messages with the same key to the same worker queue.
- Each worker processes its queue sequentially, ensuring that messages for a particular entity are handled in order while allowing different keys to be processed simultaneously.
- Commit Offsets Only After Successful Processing
- Avoid committing offsets immediately after polling. Commit offsets only after all prior messages in the partition have been successfully processed.
- This prevents message loss and ensures that ordering is preserved during retries or consumer failures.
- Implement Ordered Retry Mechanisms
- If a message fails, pause processing for that partition or key until the failed message is handled. Processing subsequent messages before resolving the failed one can break ordering guarantees.
- Dead Letter Queues (DLQs) can be used for non-recoverable failures while maintaining system stability.
- Scale Through More Partitions Rather Than More Consumers Per Partition
- Since a partition can be consumed by only one consumer within a consumer group at a time, increasing the number of partitions is the preferred way to achieve greater parallelism.
- This allows multiple consumers to process data concurrently while preserving ordering within each partition.

---

<a id="q-688" name="q-688"></a>
### Question 688: Think both methods do the same thing?

> *Source: [Codewithsushant](https://www.facebook.com/reel/981709827803205/)* · [⬆ Top](#top)

- findById() vs getById() — One Interview Question That Confuses Many Java Developers! ☕🔥
- Not exactly! Understanding the difference can help you write better, optimized Spring Data JPA code and answer interview questions confidently.
- findById() • Hits the database immediately
- Returns Optional<T>
- Safe for handling missing records
- getById() / getReferenceById() • Returns a lazy-loaded proxy
- Database query executes only when data is accessed
- Ideal for setting entity relationships
- Rule of Thumb:
- Need actual data? ➜ findById()
- Need only a reference? ➜ getReferenceById()

---

<a id="q-689" name="q-689"></a>
### Question 689: How do you design Flow: Send SMS Only After Successful Payment Processing?

> *Source: [Codewithsushant](https://www.facebook.com/reel/965618019622772/)* · [⬆ Top](#top)

- Complete Payment Processing First
- The payment service should process the transaction and receive confirmation from the payment gateway. SMS should never be triggered before the payment status is confirmed as SUCCESS.
- Validate Payment Result
- After processing, check the payment response carefully. Only if the transaction status is successful (e.g., PaymentStatus.SUCCESS) should the system proceed to the notification step.
- Failed or pending payments should not trigger SMS notifications.
- Publish a Payment Success Event
- Instead of directly calling the NotificationService, the PaymentService can publish a PaymentCompleted event. This keeps services loosely coupled and improves scalability.
- NotificationService Listens for Success Events
- Send SMS and Handle Failures
- The NotificationService sends the SMS through an SMS provider. If SMS delivery fails, implement retry mechanisms, logging, and monitoring without affecting the completed payment transaction.
- Maintain Audit Logs and Tracking
- Store payment and notification records separately. This helps with troubleshooting, auditing, customer support, and ensuring that each successful payment results in exactly one SMS notification.
- Flow Summary:
- Customer → PaymentService → Payment Gateway → Payment Success → PaymentCompleted Event → NotificationService → SMS Provider → Customer Receives SMS.

---

<a id="q-690" name="q-690"></a>
### Question 690: How do you use Saga Pattern?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1658268085495181/)* · [⬆ Top](#top)

- 1. Use Saga Pattern
- Break the transaction into smaller steps with compensating actions.
- Debit from sender (Account Service)
- Record transaction (Transaction Service)
- Send notification (Notification Service)
- If any step fails:
- Execute compensation (e.g., refund the debited amount)
- Types of Saga:
- Orchestration-based → Central coordinator manages flow
- Choreography-based → Services communicate via events.
- 2. Ensure Idempotency
- Each operation should be safely retryable.
- Use unique transaction IDs
- Prevent duplicate debit/credit on retries.
- 3. Use Distributed Messaging (Event-Driven)
- Use tools like Kafka / RabbitMQ
- Ensure eventual consistency
- Account service emits AmountDebited
- Transaction service listens and processes
- Notification triggers after success.
- 4. Implement Retry & Dead Letter Queues
- Retry failed operations automatically
- Move failed messages to DLQ for manual inspection.
- 5. Maintain Transaction State
- Store intermediate states (PENDING, SUCCESS, FAILED)
- Helps in recovery and debugging.
- 6. Two-Phase Commit (Not Preferred)
- Ensures strong consistency but:
- Not scalable
- Risk of blocking.

---

<a id="q-691" name="q-691"></a>
### Question 691: What is Batch Processing, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/958692346641999/)* · [⬆ Top](#top)

- Process accounts in fixed-size chunks (using Spring Batch) to control memory usage and improve scalability.
- Optimized Database Queries
- Use proper indexing and bulk queries to avoid N+1 problems and reduce DB load.
- Parallel Processing
- Split accounts branch-wise or region-wise and process them in parallel threads or partitions.
- Off-Peak Scheduling
- Run interest calculation jobs during non-business hours to avoid impacting live transactions.
- Pre-Calculated Interest Storage
- Store daily/monthly interest values to prevent recalculating from scratch each time.
- Read Replicas for Reports
- Generate reports using read-only replicas instead of the primary database.
- Fault Tolerance & Retry
- Use checkpoints and retry mechanisms so only failed batches are reprocessed.

---

<a id="q-692" name="q-692"></a>
### Question 692: Processing 1 million payment transactions per minute ~16,700 per second requires a Kafka design that... — H...

> *Source: [Codewithsushant](https://www.facebook.com/reel/823194764193536/)* · [⬆ Top](#top)

**Full Question:** Processing 1 million payment transactions per minute (~16,700 per second) requires a Kafka design that... — How does it work and what are the key takeaways?

- Processing 1 million payment transactions per minute (~16,700 per second) requires a Kafka design that supports high throughput, scalability, reliability, and ordering guarantees.
- The architecture must ensure that the system can process payments efficiently without becoming a bottleneck.
- Understand the Throughput Requirement
- The first step is estimating the incoming load.
- 1,000,000 transactions per minute
- Approximately 16,700 transactions per second
- Kafka is capable of handling this scale, but achieving this requires proper topic design, partitioning, and horizontal scaling of consumers.
- The system must also account for peak traffic spikes, retries, and potential processing delays.
- Topic Design
- Instead of placing all events in a single topic, it is better to design topics based on the different stages of the payment workflow.
- This approach improves scalability and allows different services to process events independently.
- Example topic structure:
- Payment Transactions Topic – receives all incoming payment events.
- Payment Validated Topic – contains transactions that pass validation checks.
- Payment Processed Topic – contains successfully processed payments.
- Payment Failed Topic – stores failed transactions for investigation or retry.
- Payment Audit Topic – keeps an immutable record for auditing and compliance.
- Separating topics allows services such as validation, fraud detection, ledger updates, and notifications to consume events independently without interfering with each other.
- Partition Strategy
- Kafka achieves scalability through partitioning. Each partition allows parallel reading and writing of data.
- To handle approximately 16,700 messages per second, the topic should have many partitions so the load is distributed across multiple brokers and consumers.
- A typical design for this workload would include 50 to 100 partitions for the main payment topic. This provides several advantages:
- Enables parallel processing across many consumers
- Prevents a single partition from becoming a bottleneck.

---

<a id="q-693" name="q-693"></a>
### Question 693: What is Horizontal Scaling with Auto-Scaling, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/839495269159907/)* · [⬆ Top](#top)

- Deploy multiple stateless instances of TransactionService and enable auto-scaling based on CPU, memory, or request load. Use a load balancer to distribute traffic evenly.
- Asynchronous Processing
- Move non-critical operations (SMS, email, audit logs, analytics) to a message queue like Kafka or RabbitMQ. This prevents blocking the main transaction flow.
- Database Optimization
- Use read replicas for read-heavy operations, optimize indexes on transaction-related fields, and properly tune connection pooling to prevent DB exhaustion.
- Caching Layer
- Use Redis to cache frequently accessed data like account details or balance snapshots to reduce database load.
- Rate Limiting & Throttling
- Apply rate limiting at API Gateway level to prevent traffic spikes from overwhelming the service.
- Circuit Breaker & Fault Isolation
- Implement circuit breaker and bulkhead patterns to prevent cascading failures if downstream services slow down or crash.
- Observability & Proactive Load Testing
- Continuously monitor CPU, memory, RPS, DB connections, and queue lag. Perform load testing before peak events to identify bottlenecks early.

---

<a id="q-694" name="q-694"></a>
### Question 694: Find records missing from another table in SQL Server, without these two traps — Which customers have no or...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1630094874994881/)* · [⬆ Top](#top)

**Full Question:** Find records missing from another table in SQL Server, without these two traps — Which customers have no orders?

- "Which customers have no orders?" sounds simple. LEFT JOIN + IS NULL is the classic answer, but it's easy to get wrong.
- LEFT JOIN keeps every customer
- Dev has no orders, so all his order columns come back NULL.
- ⚠️ Trap 1: testing the wrong column
- WHERE o.Amount IS NULL also returned Ben, because his order simply had no amount yet.
- 🛠️ Fix: test the key → WHERE o.OrderID IS NULL. A real order never has a NULL ID.
- ⚠️ Trap 2: the filter in the wrong place
- "No orders in 2026?" With the date check in WHERE, the result was 0 rows, because WHERE runs after the join and the NULL rows fail the date test.
- 🛠️ Fix: move the date range into ON:
- AND o.OrderDate >= '2026-01-01'
- AND o.OrderDate < '2027-01-01'
- Now Cara and Dev show up correctly.
- Good to know:
- NOT EXISTS answers the same question, with the date inside the subquery
- NOT IN returns nothing if the subquery has even one NULL
- Look-alike keys ('C001' vs 'C1', leading spaces) make real matches look missing

---

<a id="q-695" name="q-695"></a>
### Question 695: One bad value can break your whole SQL query — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1168581986057945/)* · [⬆ Top](#top)

- SUM(CONVERT(decimal(10,2), AmountText))
- Msg 8114: Error converting data type varchar to numeric
- Use TRY_CONVERT instead. Values that can't convert become NULL, so the query keeps running.
- ⚠️ But watch out:
- SUM ignores NULLs, so your total can be wrong
- '1,250.00' fails because of the comma
- TRY_CONVERT(int, '') returns 0, not NULL
- Always list the rows that failed before you trust the result.
- Number's store is taxed. Here's how to convert them safely. Inus typed NA. Bruno's amount has a comma and Olaf's is empty. So let's just convert them and add them up. And it fails. One bad value stops the whole query.
- So we switch to try convert. No error this time. But some ignores the nulls. So Bruno's 1,250 is missing. Let's look row by row to see what happened. A null means the value was missing or couldn't convert.
- Bruno's comma made his fail. His comma is a thousand separator, so we remove it first. Now Bruno's amount is back. And only the NA row fails. Quick recap. Try convert gives null instead of an error. List the bad rows.
- And clean values the same way before converting. Watch out. Some ignores nulls. Empty strings can turn into zero. And number formats change from country to country. And check the result. Extra decimals get rounded.
- Values that are too big fail. And stray commas can slip through. SQL tips.

---

<a id="q-696" name="q-696"></a>
### Question 696: Building a booking or appointment system?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/29160975273525690/)* · [⬆ Top](#top)

- 📅 Detect overlapping bookings in SQL Server, without these 2 traps
- Building a booking or appointment system? Here's how to find clashes properly.
- ⚠️ Trap 1: BETWEEN includes the end
- b.StartTime BETWEEN a.StartTime AND a.EndTime flagged Lukas and Elena, but Elena starts at 10:30, exactly when Lukas finishes. Back-to-back isn't a clash.
- ⚠️ Trap 2: checking only start times
- Pierre (09:00–12:00) wraps right around Matteo (10:00–10:30). His start never falls inside Matteo's slot, so the clash was missed.
- 🛠️ The fix: the overlap rule
- Two bookings overlap when each one starts before the other ends:
- a.StartTime < b.EndTime
- AND b.StartTime < a.EndTime
- Result: Sophie & Lukas, and Matteo & Pierre. Both real clashes, no false alarms.
- Good to know:
- Self-join on Room, with a.BookingID < b.BookingID to list each pair once
- Make both times NOT NULL (unless open bookings are allowed), plus CHECK (StartTime < EndTime)
- Open bookings with no end time? Apply the same rule to both end times
- Run the check and the INSERT in one SERIALIZABLE transaction, so two users can't grab the same slot

---

<a id="q-697" name="q-697"></a>
### Question 697: Compare two tables in SQL Server and find every changed value, not just the easy ones — How many does your ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/987501664413343/)* · [⬆ Top](#top)

**Full Question:** Compare two tables in SQL Server and find every changed value, not just the easy ones — How many does your query catch?

- You've got an old and a new version of a table. Four customers changed their City or Phone. How many does your query catch? 👇
- ⚠️ Trap 1: <> skips NULL changes
- WHERE o.City <> n.City OR o.Phone <> n.Phone found only Cara.
- Ben's phone went from NULL to a number, Dev's went to NULL, and both vanished. Comparing with NULL gives "unknown", not true.
- 🛠️ Fix: EXISTS + EXCEPT
- WHERE EXISTS (SELECT o.City, o.Phone EXCEPT SELECT n.City, n.Phone)
- EXCEPT treats two NULLs as equal, so real changes show up. 3 found.
- ⚠️ Trap 2: case changes disappear
- Ana's city went from Leeds to LEEDS, but a case-insensitive column treats them as the same.
- 🛠️ Fix: add COLLATE Latin1_General_BIN2 on City.
- 4 of 4 changes found ✅
- Good to know:
- SQL Server 2022+: IS DISTINCT FROM is a NULL-safe <> for one column
- Compare every column that matters, using matching data types
- A binary collation still ignores trailing spaces
- To catch added or removed rows, use a FULL JOIN and test for a missing key

---

<a id="q-698" name="q-698"></a>
### Question 698: Want to know each user's login streak?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1410321000953942/)* · [⬆ Top](#top)

- Find consecutive login days in SQL Server
- Want to know each user's login streak? The "gaps and islands" trick does it in one query.
- Date minus a running number stays the same on back-to-back days
- That value labels each streak, so you can GROUP BY it
- MIN() gives the start date, COUNT(DISTINCT LoginDate) gives the length
- ⚠️ The trap: User 1 logged in twice on 2 Nov.
- ROW_NUMBER() numbered both rows, so a 3-day streak split in two.
- 🛠️ The fix: swap ROW_NUMBER() for DENSE_RANK().
- Same-day logins get the same number, and it's one streak again.
- Good to know:
- Keep long streaks only with HAVING COUNT(DISTINCT LoginDate) >= 3
- Column holds times? CAST it to date first, in an earlier CTE
- Use PARTITION BY UserID, and filter out NULL user IDs and dates
- Dates near 0001-01-01 can raise an error; DATEDIFF day numbers avoid it

---

<a id="q-699" name="q-699"></a>
### Question 699: How do you delete duplicate rows in SQL Server and keep only the latest one?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2091763668121351/)* · [⬆ Top](#top)

- It looks simple, but this is where most cleanup scripts go wrong. Here are the confusing parts 👇
- Preview first
- ROW_NUMBER() OVER (PARTITION BY LOWER(TRIM(Email)) ORDER BY UpdatedAt DESC) numbers each customer's rows, newest first. rn = 1 is the one you keep.
- ⚠️ 2️⃣ The tie trap
- Ben's rows 4 and 5 were both updated on 2 Nov, so which one gets rn = 1 isn't guaranteed. It can change between runs.
- 🛠️ Fix: add a tie-breaker → ORDER BY UpdatedAt DESC, CustomerID DESC
- Deleting from a CTE deletes real rows
- DELETE FROM r WHERE rn > 1 removes the records from the actual table. 3 rows gone.
- Use a transaction
- BEGIN TRAN, delete, capture the deleted IDs with OUTPUT INTO, review, then COMMIT or ROLLBACK.
- Good to know:
- Skip NULL and blank keys, or they form one big group
- NULL dates sort last with DESC, so they lose to any dated duplicate
- Same email doesn't always mean same person; agree the rule first
- Newest isn't always the best record to keep
- Check related tables before deleting
- Let's delete duplicates and keep the latest row. Anna has two rows, and Ben has three. Two of Ben's share a date. First, we preview. Row number counts each email's rows, newest first.
- The row numbered one is the one we keep. But rows four and five tie. So which one is kept isn't guaranteed. So we add customer ID as a tiebreaker. Now row five wins every time, so the result never changes.
- Next, we start a transaction and delete. Deleting from the comment table expression removes the real rows. Three are gone. Then we check the table before committing.
- Watch out for ties and null dates and review what you deleted before committing. And before you run it, agree the duplicate rule. Choose the right record to keep and check related tables. SQL tips.

---

<a id="q-700" name="q-700"></a>
### Question 700: Find duplicate customer emails in SQL Server, without falling for these traps — 🔍 Want the actual records?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1671770437942026/)* · [⬆ Top](#top)

- A simple GROUP BY Email looks right, but it hides two problems:
- ⚠️ Trap 1: GROUP BY puts all NULLs in one group.
- "No email" shows up as a duplicate with 2 copies.
- ⚠️ Trap 2: a leading space makes the same email look different.
- " ana@mail.com" doesn't match "ana@mail.com", so Ana's duplicate is missed.
- WHERE NULLIF(TRIM(Email), '') IS NOT NULL skips NULL and blank emails
- GROUP BY TRIM(Email) ignores hidden spaces
- HAVING COUNT(*) > 1 keeps only the real duplicates
- 🔍 Want the actual records? COUNT(*) OVER (PARTITION BY TRIM(Email)) lists every row for duplicate review.
- Good to know:
- Most SQL Server databases ignore case; on a case-sensitive one, add LOWER
- TRIM only removes spaces, not tabs or line breaks, and needs

---

<a id="q-701" name="q-701"></a>
### Question 701: Got one row per sale but want one column per quarter?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1095864256844912/)* · [⬆ Top](#top)

- 📊 Turn rows into columns in SQL Server, no PIVOT needed
- Got one row per sale but want one column per quarter? Conditional aggregation does it with SUM and CASE.
- One CASE per column keeps only the rows for that value
- GROUP BY sets the rows: one per Region
- SUM adds matching rows together: North's Q1 is 100 + 50 = 150
- ⚠️ The trap: no sales in a quarter gives NULL, not 0.
- East Q1, East Q3 and South Q2 came back NULL, and NULLs can break totals and charts.
- 🛠️ The fix: add ELSE 0 inside each CASE.
- Empty quarters now show 0.
- Good to know:
- Never use ELSE 0 with COUNT, or every row gets counted
- ELSE 0 suits SUM, but can distort AVG, MIN and MAX
- NULL amounts can also show as 0, so check for missing data first
- Columns are fixed: a new value needs a new line, or dynamic SQL

---

<a id="q-702" name="q-702"></a>
### Question 702: Got one row per item but need one row per customer?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2432824580856028/)* · [⬆ Top](#top)

- 🔗 Turn many rows into one list in SQL Server with STRING_AGG()
- Got one row per item but need one row per customer? STRING_AGG() joins the values for you.
- One row per group, with your own separator
- WITHIN GROUP (ORDER BY ...) sorts the list
- NULLs are skipped, with no extra separator added
- ⚠️ The trap: STRING_AGG has no DISTINCT option, so duplicates stay in.
- Ben's list showed "Case, Case, Charger, Phone".
- 🛠️ The fix: remove duplicates first with SELECT DISTINCT in a subquery or CTE.
- Now it's "Case, Charger, Phone".
- Good to know:
- Available from SQL Server 2017
- WITHIN GROUP needs database compatibility level 110 or higher
- Lists over 8,000 bytes? Cast to NVARCHAR(MAX) first
- In real tables, group by a unique ID, not a name

---

<a id="q-703" name="q-703"></a>
### Question 703: How do you find the top 3 products in every category in SQL Server?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/973979915360506/)* · [⬆ Top](#top)

- SELECT TOP (3) only gives the top 3 overall, not per category.
- ROW_NUMBER() OVER (PARTITION BY Category ...) in a CTE, then WHERE rn <= 3, gives 3 per category...
- but Tablet and Camera tied on 500, and Camera got cut.
- Switch to RANK() and both tied products stay in 3rd place.
- Let's find the top three products in every category. Notice, tablet and camera both sold 500. The obvious first try is select top three, but that gives the top three overall, not per category, just three rows.
- So instead, row number counts the products inside each category and we keep the first three. Now each category gets three, but camera has vanished, even though it tied. That's because row number never shares a number.
- Switch to rank and both tied products get third place. So remember, top three isn't per group, partition by category and filter in an outer query.
- And for ties, row number cuts them off, while rank keeps every product tied at third. SQL tips.

---

<a id="q-704" name="q-704"></a>
### Question 704: Calculate a running balance with SUM OVER in SQL Server — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1471777604906421/)* · [⬆ Top](#top)

- SUM(Amount) OVER (PARTITION BY AccountID ORDER BY TxnDate) looks right...
- but two transactions on the same day both show 300.
- The default RANGE frame adds same-date rows together.
- Fix: ORDER BY TxnDate, TxnID ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW.
- Now it steps 380, then 300, one row at a time.
- Let's build a running balance. Here are two accounts, and one has two payments on the same day. We start with some over, split by account.
- But every row just shows the account total, because we haven't told it in order yet. So let's order by date. Now it's running. But look at those two same day rows. They both show 300.
- Rows on the same date get added together. Add the transaction ID and use rows, and it steps through one row at a time. So partition by keeps each account separate, and order by makes it a running total.
- And for a balance you can trust, use rows with a unique order, and check for nulls. SQL tips.

---

<a id="q-705" name="q-705"></a>
### Question 705: Want to compare each month with the one before?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/40252620314351589/)* · [⬆ Top](#top)

- Compare current and previous records with LAG() in SQL Server
- LAG(Revenue) gives you the previous row's value.
- Forget PARTITION BY, and London's first month picks up Leeds' last month.
- Add PARTITION BY Store, then Revenue - LAG(Revenue) gives the month-on-month change: London +70 in month 3.
- Here's monthly revenue for two stores. Lag gives you the previous rose value. But look, London's first month picked up leads last month. That's wrong. The fix is partition by store.
- Now each store starts fresh, so its first month is null. Subtract lag from revenue, and you get the month on month change. London jumps 70 in month 3.
- Lag reads the previous row, and partition by keeps each group separate. Lead looks forward instead. And lag means previous row, not always previous month. SQL tips.

---

<a id="q-706" name="q-706"></a>
### Question 706: What is the difference between ROW NUMBER vs RANK vs DENSE RANK in SQL Server: how they handle ties, and wh...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1679222273570182/)* · [⬆ Top](#top)

**Full Question:** What is the difference between ROW_NUMBER vs RANK vs DENSE_RANK in SQL Server: how they handle ties, and when should you use each?

- Ben and Cara both scored 90.
- ROW_NUMBER: 1, 2, 3, 4. No shared numbers, so add a unique tie-breaker.
- RANK: 1, 2, 2, 4. Ties share a rank, then it skips.
- DENSE_RANK: 1, 2, 2, 3. Ties share a rank, with no gap.
- Now let's add rank, Ben and Cara share second place, and then it skips straight to 4. And with dense rank, they still share second place, but there's no gap. Dev comes third. So row number gives 1, 2, 3.
- Rank skips after a tie. Dense rank doesn't. Row number picks 1 per group. Rank suits competitions. Dense rank suits top levels. SQL tips.

---

<a id="q-707" name="q-707"></a>
### Question 707: Trying WHERE rn = 1 in the same query?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1905632573930632/)* · [⬆ Top](#top)

- Find the latest record for each customer with ROW_NUMBER() in SQL Server
- ROW_NUMBER() OVER (PARTITION BY Customer ORDER BY OrderDate DESC, OrderID DESC) numbers each customer's orders, newest first.
- Trying WHERE rn = 1 in the same query? You get Msg 207.
- Put it in a CTE, then filter rn = 1 for one latest order per customer.

---

<a id="q-708" name="q-708"></a>
### Question 708: CTE vs Temp Table in SQL Server: which should you use?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2599758943804649/)* · [⬆ Top](#top)

- Both find customers above the average total: Cara and Ana.
- A CTE (common table expression) only lasts for the statement that follows it.
- A temp table like #Totals is stored in tempdb and lasts for your session, so later statements can reuse it. You can even index it.
- Use a CTE for one-off logic, and a temp table to reuse results.

---

<a id="q-709" name="q-709"></a>
### Question 709: What is the difference between CTE vs Subquery in SQL Server, and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2660155624809288/)* · [⬆ Top](#top)

- Find customers whose total is above the average total.
- With subqueries, the same totals logic is written twice.
- With a CTE (common table expression), you define Totals once and use it twice. Same result, much easier to read.
- Just remember: a CTE only exists for the statement that follows it.
- Common Table Expression, or Subquery. Let's compare them in SQL Server. Here's our orders table, and we want customers whose total is above the average total. First, with Subqueries, it works, and we get Kara and Anna.
- But look closely, the same totals logic has to be written twice. Now, let's write it as a Common Table Expression, or CTE for short. We define the totals once, give them a name, and use that name twice.
- It's the same result, but much easier to read. But here's the catch. Try to use the CTE again in a later statement, and you get an error. A CTE only exists for the statement that follows it.
- So a Subquery is written in line, right where it's used. A CTE gives your logic a name you can reuse, and it reads from top to bottom.
- Just remember, a CTE isn't stored like a temp table, and if another statement comes before it, end that statement with a semicolon. SQL tips.

---

<a id="q-710" name="q-710"></a>
### Question 710: Why do SQL joins produce duplicate rows?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2944466092600934/)* · [⬆ Top](#top)

- Ana has 2 orders and 2 support tickets. Join both tables to Customers, and every order pairs with every ticket: 4 rows.
- Add SUM and COUNT, and her order total shows 300 instead of 150.
- The fix: total each table first, then join.

---

<a id="q-711" name="q-711"></a>
### Question 711: CROSS APPLY vs OUTER APPLY in SQL Server — Need each customer's latest order?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/915584261522900/)* · [⬆ Top](#top)

- Need each customer's latest order? APPLY runs a TOP (1) query for every customer.
- CROSS APPLY drops customers with no orders, like an INNER JOIN.
- OUTER APPLY keeps them with NULLs, like a LEFT JOIN.
- Use ORDER BY with TOP, and add a tie-breaker for predictable results.

---

<a id="q-712" name="q-712"></a>
### Question 712: What is the difference between Correlated vs non-correlated subqueries in SQL Server, and when should you u...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2111449819495617/)* · [⬆ Top](#top)

**Full Question:** What is the difference between Correlated vs non-correlated subqueries in SQL Server, and when should you use each?

- Non-correlated: compare each salary with the company average (43000). The subquery runs on its own.
- Correlated: add WHERE d.Dept = e.Dept, and everyone is compared with their own department's average.
- Run the correlated subquery alone, and you get an error, because it needs e.Dept from the outer query.
- Correlated or non-correlated subquaries. Let's look at the difference in SQL Server. Here we have five employees across three departments. First, a non-correlated subquery.
- We compare each salary with the average salary across the whole company. The subquery doesn't use anything from the outer query. That means we can highlight it and run it on its own.
- The average is 43,000, so Kara and Dev earn more than that. Now, let's make it correlated. We add one line, so the subquery matches each employee's department.
- Now everyone is compared with their own department's average, and we get Ben and Kara. Try running that subquery on its own, and you get an error. It needs e.department from the outer query, so it can't run by itself.
- So, a non-correlated subquery is independent and can run alone. A correlated one uses values from the outer row and depends on the outer query.
- SQL Server often optimizes correlated subquaries, so check the execution plan rather than assuming they're slow. SQL tips.

---

<a id="q-713" name="q-713"></a>
### Question 713: Need order details like OrderID and Amount?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2511925206000657/)* · [⬆ Top](#top)

- JOIN vs Subquery in SQL Server
- Use a JOIN just to find customers with orders, and Ana appears twice, once per order.
- An IN subquery only filters, so Ana and Ben come back once each.
- Need order details like OrderID and Amount? Then a JOIN is the right tool.

---

<a id="q-714" name="q-714"></a>
### Question 714: What is the difference between NOT EXISTS vs NOT IN in SQL Server, and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1627203042151004/)* · [⬆ Top](#top)

- With no NULLs, both find staff with no training record: Ben and Dev.
- Then one NULL StaffID is inserted, and the same NOT IN query returns 0 rows.
- NOT EXISTS checks for matching rows, so it still returns Ben and Dev.
- Prefer NOT EXISTS, or filter NULLs out of your NOT IN subquery.
- Not exists, and not in, often look like they do the same job in SQL Server. Here, not exists, find staff with no training record, and we get Ben and Dev. If we switch to not in, we get the same two people.
- Right now, there are no nulls, so both queries agree. But now, a training record with a null staff ID gets added. We run just that insert, and one row is affected.
- Run the same not in query again, and suddenly we get nothing back. With a null in the list, this not in check can never be true. Switch back to not exists, and Ben and Dev return.
- It only looks for matching rows, and the null doesn't match anyone. So when there are no nulls, the two give the same result. But as soon as a null appears, not in can let you down.
- That's why not exists is usually the safer choice. If you do use not in, filter out the nulls first. SQL tips.

---

<a id="q-715" name="q-715"></a>
### Question 715: SELF JOIN in SQL Server, with a real-world example — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2175487400042458/)* · [⬆ Top](#top)

- Each employee's ManagerID points to another row in the same table.
- Join the table to itself with two aliases, e for the employee and m for the manager, to get every manager's name.
- Use a LEFT JOIN to keep the CEO, who has no manager.
- Let's look at a self-join in SQL Server using a real-world example. In this staff table, the manager ID column points to another employee in the same table.
- To find each person's manager, we join the table to itself and give it two aliases. E for the employee and M for the manager. Now everyone has their manager's name, but Priya has disappeared.
- That's because Priya is the CEO, so she has no manager. If we switch to a left join, she comes back with null as her manager. The same self-join is also useful for reporting.
- If we group by manager, we can count how many direct reports each manager has. So to recap, you join the table to itself with two aliases.
- Match each employee to their manager and use a left join to keep the person at the top. You'll find this useful for organizational charts for comparing rows within one table and for counting related rows.

---

<a id="q-716" name="q-716"></a>
### Question 716: CROSS JOIN in SQL Server: when is it useful?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2178445866405051/)* · [⬆ Top](#top)

- Your monthly report skips months with no sales.
- CROSS JOIN builds every store × month combination, then LEFT JOIN the sales onto it.
- COALESCE(SUM(x.Amount), 0) shows 0 for the gaps.

---

<a id="q-717" name="q-717"></a>
### Question 717: What is the difference between LEFT JOIN vs FULL OUTER JOIN in SQL Server, and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1838595213838348/)* · [⬆ Top](#top)

- LEFT JOIN keeps every customer, but drops orders with no matching customer.
- FULL OUTER JOIN keeps unmatched rows from both sides.
- Find them with: WHERE c.CustomerID IS NULL OR o.OrderID IS NULL
- Left join versus full outer join in SQL Server. Let's look at the data first. Kara has no orders, and Order 104 has no matching customer.
- Left join keeps every customer, so Kara stays with nulls, but Order 104 is missing. Switch to full outer join, and you keep unmatched rows from both sides. Order 104 and Kara are both in.
- To find the mismatches, check each side's key with is null. Just the two rows with no partner. Then tidy it up. Koales swaps the null name for a readable label as unknown, quick recap.
- Left join keeps every row from the left table. Full outer join keeps unmatched rows from both, and the word outer is optional.

---

<a id="q-718" name="q-718"></a>
### Question 718: What is the difference between UNION vs UNION ALL in SQL Server, and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1720196666561375/)* · [⬆ Top](#top)

- UNION ALL keeps every row, duplicates included.
- UNION removes duplicates, but only when the whole row matches.
- Every SELECT needs the same number of columns.
- Right then, union versus union all in SQL Server. First, the data. Ben signed up online and in store, so he's in both tables. Union all just stacks the lot together and keeps every row, so Ben turns up twice.
- Swap it for union, and the duplicates get bent. Four unique emails sorted. Classic slip. Add a column to just one select, and you get error 205. Each select needs the same number of columns.
- Fix that, and here's the cheeky bit. Ben's back twice, even with union. It compares whole rows, and his source is different. Quick recap. Union all keeps everything and is usually cheaper.

---

<a id="q-719" name="q-719"></a>
### Question 719: LIKE and pattern matching in SQL Server — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1474774857853253/)* · [⬆ Top](#top)

- % matches any number of characters.
- _ matches exactly one character, so 'LAP_%' also returns LAPX01.
- To match a literal underscore, use 'LAP[_]%'.
- Here's like in pattern matching in SQL Server. Percent means any number of characters. So, Lap Percent finds names starting with Lap, even Lap Desk. Put Percent on both sides and you get Contains.
- Pro anywhere in the name, even inside Projector. Now, a trap, the underscore is a wildcard too. It matches any single character. So, LAPX01 sneaks in. The fix? Wrap the underscore in square brackets.
- Now, it's a literal underscore and only the LAP underscore codes come back. Square brackets also match one character from a set. Cm in brackets finds names starting with C or M.
- To recap, Percent means any number of characters. underscore means exactly one and square brackets match one from a set or range.

---

<a id="q-720" name="q-720"></a>
### Question 720: SQL Server CASE expression explained in 60 seconds — Wrong WHEN order?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1837960260548971/)* · [⬆ Top](#top)

- No ELSE? Unmatched rows return NULL
- Wrong WHEN order? 600 lands in 'Medium'
- First true WHEN wins: test the highest threshold first
- Use CASE inside COUNT/SUM for conditional totals
- If your usual hashtag set is different, swap it in for the last line.

---

<a id="q-721" name="q-721"></a>
### Question 721: What is the difference between SQL Server isnull vs coalesce: both replace NULL values, but isnull takes ex...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/5510709989154666/)* · [⬆ Top](#top)

**Full Question:** What is the difference between SQL Server isnull vs coalesce: both replace NULL values, but isnull takes exactly 2 arguments and returns the first argument's type, so a varchar(3) column truncates 'Unknown' to 'Unk', and when should you use each?

- coalesce returns the first non-NULL value from any number of arguments, with its result type based on all arguments (data type precedence). Shown live in SSMS.
- 📚 Free SQL roadmaps & lessons: https://datadriveninsights.uk
- 📝 Queries from the video:
- ISNULL(Phone, 'N/A') AS WithIsNull,
- COALESCE(Phone, 'N/A') AS WithCoalesce
- FROM dbo.Customers
- ORDER BY CustomerID;
- ✗ Msg 174: the isnull function requires 2 argument(s)
- SELECT Name, ISNULL(Mobile, Phone, Email) AS Contact
- ✓ First non-NULL contact
- SELECT Name, COALESCE(Mobile, Phone, Email, 'No contact') AS Contact
- The trap: Initials is varchar(3)
- ISNULL(Initials, 'Unknown') AS WithIsNull, -- 'Unk'
- COALESCE(Initials, 'Unknown') AS WithCoalesce -- 'Unknown'
- If isnull's first argument is a literal NULL, the replacement's type is used.
- coalesce arguments must have compatible data types; implicit conversions can fail, e.g. COALESCE('abc', 0) raises a conversion error.
- coalesce is standard SQL syntax, widely supported across database systems.
- is null versus coalesce in SQL Server. Three important differences. First, both functions can replace null values. Here, is null and coalesce return the same results when replacing missing phone numbers with NA.
- But is null accepts exactly two arguments. Passing three arguments causes an error. Coalesce supports multiple arguments.
- Here, it checks mobile, then phone, then email, and finally returns no contact if all three are null. Next, the data type trap. Is null usually keeps the first argument's data type and length.
- Here, unknown gets truncated to un-k, because the first argument is varf3r3. Coalesce uses data type precedence, and the full value unknown is preserved in this example.
- Finally, remember that coalesce follows standard SQL syntax, but implicit conversions can still fail. Use coalesce for multiple fallbacks.

---

<a id="q-722" name="q-722"></a>
### Question 722: What is the difference between SQL count vs count column in SQL Server: count counts all rows, while count ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/3608721045961867/)* · [⬆ Top](#top)

**Full Question:** What is the difference between SQL count(*) vs count(column) in SQL Server: count(*) counts all rows, while count(column) counts only non-NULL values, and when should you use each?

- See the left join trap live in SSMS: count(*) reports 1 order for a customer with 0, and how COUNT(o.OrderID) fixes it.
- 📝 Queries from the video:
- ✗ Counts Mia's unmatched row (she gets 1)
- SELECT c.Name, COUNT(*) AS Orders
- FROM dbo.Customers c
- LEFT JOIN dbo.Orders o
- ON o.CustomerID = c.CustomerID
- GROUP BY c.CustomerID, c.Name;
- ✓ Counts a non-nullable key from the right-hand table (she gets 0)
- SELECT c.Name, COUNT(o.OrderID) AS Orders
- Rows vs non-NULL values: 8 vs 6
- SELECT COUNT(*) AS AllRows, COUNT(ShippedOn) AS Shipped
- FROM dbo.Orders;
- Bonus: COUNT(DISTINCT col) counts unique non-NULL values.
- Count Star versus Count Column. They might look similar, but they count different things. In this left join, Count Star counts every result row. Somia appears with one, even though she has no orders.
- Now count the order ID instead. The missing order ID is null. Somia's count drops to zero. Next, the orders table contains eight rows, but only six non-null shipping dates. Count Star returns eight.
- Counting the shipping date column returns six. Here's the rule. Count Star counts rows, while Count Column skips nulls. With left joins, count a non-nullable column from the right hand table when counting matches.

---

<a id="q-723" name="q-723"></a>
### Question 723: What is ORDER BY looks simple, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1523092136242905/)* · [⬆ Top](#top)

- Each one is shown live in SSMS: the wrong query, the unexpected result, then the fix and the corrected result.
- Mistake 1: DESC applies to one column only
- ORDER BY City, Amount DESC
- → Only Amount is descending. City is still sorted A→Z.
- Fix: repeat DESC on each column
- ORDER BY City DESC, Amount DESC
- → City now runs Z→A, with Amount highest first within each city.
- Mistake 2: forgetting where NULLs go
- ORDER BY ShippedOn, OrderID
- → SQL Server sorts NULLs first in ascending order.
- Fix: sort a NULL flag first
- ORDER BY CASE WHEN ShippedOn IS NULL THEN 1 ELSE 0 END,
- ShippedOn, OrderID
- → NULLs move to the end, and the dates stay ascending.
- Mistake 3: numbers stored as text
- ORDER BY RefNo -- RefNo is VARCHAR
- → Sorted character by character: 100, 12, 2, 25, 3, 41, 7, 9
- Fix: cast for numeric order
- ORDER BY TRY_CAST(RefNo AS int)
- → 2, 3, 7, 9, 12, 25, 41, 100
- TRY_CAST sorts valid numeric strings numerically. Invalid conversions return NULL, which sorts first in ascending order. Best long-term fix: store numbers in a numeric column.
- No ORDER BY? Row order isn't guaranteed.
- 3 common order by mistakes in SQL Server and how to fix them. First, incorrect descending order. When sorting by multiple columns, DEX only applies to the column immediately before it.
- If you want both columns sorted in descending order, specified desk for each one. Second, misunderstanding null values. In SQL Server, null values appear first in ascending order and last in descending order.
- To place nulls last while keeping ascending order, use a case expression to assign them a higher sort priority. Third, sorting numbers stored as text. When a column uses VARTER, values are sorted as text, not as numbers.
- That's why 100 can appear before 2. The fix is to use tricast to convert valid numeric strings into integers before sorting. If conversion fails, tricast returns null for this example.

---

<a id="q-724" name="q-724"></a>
### Question 724: TOP grabs the first N rows. OFFSET FETCH skips rows and fetches the next set, which is ideal for paging. He...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1131734849540356/)* · [⬆ Top](#top)

**Full Question:** TOP grabs the first N rows. OFFSET FETCH skips rows and fetches the next set, which is ideal for paging. Here's both, live in SSMS in 30 seconds. — What's the difference?

- Limits the result to the first N rows
- Without ORDER BY, which rows you get isn't guaranteed
- Supports PERCENT and WITH TIES
- 🔹 OFFSET FETCH
- Skips rows, then fetches the next set
- Requires ORDER BY
- ISO-standard paging syntax (SQL Server 2012+)
- Paging tip: add a unique tie-breaker (like OrderID) for consistent ordering. Data changes between requests can still cause skipped or repeated rows.
- 📝 Queries from the video:
- SELECT TOP (3) *
- FROM dbo.Orders
- ORDER BY Amount DESC, OrderID DESC;
- OFFSET 3 ROWS
- FETCH NEXT 3 ROWS ONLY;
- For reliable pagination, use a unique tiebreaker. But remember, data changes between requests can still cause skipped or repeated rows. Follow data-driven insights for more SQL Server tips.

---

<a id="q-725" name="q-725"></a>
### Question 725: Where filters individual rows before the data is grouped?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1072631532044946/)* · [⬆ Top](#top)

- WHERE vs HAVING: same data, different results 👀
- WHERE filters individual rows before grouping. HAVING filters groups after totals like SUM() are calculated (in SQL's logical order).
- Where versus having in SQL Server? What's the difference? Both are used to filter data, but they work in different ways. In this example, we only keep orders where the amount is greater than 100.
- SQL Server then calculates the total for each customer. Having works a little differently. It filters groups based on their calculated totals.
- Here, we calculate each customer's total and only keep those with a total greater than 200. So here's an easy way to remember it. Where filters rows before grouping? Having filters groups after aggregation.

---

<a id="q-726" name="q-726"></a>
### Question 726: SQL learning becomes easier when you follow a clear path — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1887191832659864/)* · [⬆ Top](#top)

- Start with SELECT, WHERE, cleaning, and aggregation. Then move into joins, data changes, window functions, subqueries, and CTEs for real-world analysis.

---

<a id="q-727" name="q-727"></a>
### Question 727: How does MongoDB actually organise your data?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1589756939198340/)* · [⬆ Top](#top)

- MongoDB Foundations | MongoDB Learning Series
- Start with the foundations — documents, collections, databases, BSON, and how the document model compares conceptually with relational databases.
- Are you learning MongoDB for the first time, or already using it? Tell us below.

---

<a id="q-728" name="q-728"></a>
### Question 728: How do you return only the most recent order for each customer?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1786321332385790/)* · [⬆ Top](#top)

- Learn how ROW_NUMBER(), PARTITION BY, and ORDER BY work together to solve this common real-world SQL problem.
- Who ordered most recently? Sound simple, doesn't it? But how do we actually find the latest order for each customer? Using SQL? There's a neat way to do it. Let's work it out. Here's our orders table.
- Each customer has more than one order placed at different times. What we need is simple. Keep just the most recent order for each customer. So how do we get SQL to pick the right row? Now comes the key part.
- We rank the orders separately for each customer with the newest order first. That means the latest order gets row number one, and that's the row we want to keep. Here's what's happening behind the scenes.
- First, we partition the data by customer. So each customer gets their own group. Then we sort each group with the newest order first. Finally, row number gives every order a number, starting at one.
- So for every customer, row number one is the latest order. Now we build the first part of the query. Row number looks at each customer separately. Then sorts their orders from newest to oldest.
- We also use the order ID as a tie breaker, just in case two orders have the same date and time. That gives the latest order, row number one. Now, we only want the winner from each customer.
- So we filter for row number one, and that leaves exactly one selected order per customer. The order ID is simply our tie breaker when two timestamps are identical.
- And importantly, a higher order ID only means a later order if your data actually guarantees that. And there we have it. One result for each customer, showing only their most recent order.
- Alice, Bob, and Carol each keep just one row, the latest one. That's the pattern. Rank first, then keep row number one.

---

<a id="q-729" name="q-729"></a>
### Question 729: Need just the highest or lowest values?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2099440997664604/)* · [⬆ Top](#top)

- Learn how sorting and ranking works in pandas — from sorting single or multiple columns to ranking values, handling ties, selecting top or bottom results, and avoiding common inplace=True mistakes.
- Covered in this video:
- sort_values() • sort_index() • rank() • nlargest() • nsmallest() • multiple-column sorting • missing values • ranking ties • inplace=True
- A practical pandas guide for anyone working with Python and data analysis.
- Sorting and ranking in pandas, it sounds simple, but there's a bit more to it than most people realize. Let's look at the key tools, and when to use each one. The core toolkit is pretty straightforward.
- Sort values orders by one or more columns. Sort index orders by index labels. Rank assigns positions to values. And, and largest and and smallest, are handy when you only need the top or bottom results.
- Let's start with sort values. By default, it sorts column values in ascending order and returns a new data frame, leaving the original unchanged.
- Missing values are placed last by default, and NA position lets you move them to the beginning instead. You can also sort by multiple columns.
- The first column is your primary sort key, and the next column breaks any ties. Each column can even have its own direction, so one can be descending while another is ascending. And largest and and smallest.
- Select those rows directly. You can use one or more columns, and the keep option controls what happens with ties at the cutoff. With keep set to all, you may get more than an rows. Sort index works differently.
- Instead of sorting by column values, it sorts rows by their index labels. ascending is the default, or set ascending to false to reverse the order. NA position can also control where missing index labels are placed.
- Rank doesn't rearrange your rows. It assigns a rank to each value instead. By default, tied values receive the average of the ranks they span, and missing values keep an NA and rank.
- For ties, the method parameter gives you five choices. Average, Min, Max, First, and Dense. Min and Max can leave gaps after ties, while Dense doesn't.
- First breaks ties, according to the order the values appear in the data. And here's an important gotcha. Within place set to true, the data frame is modified, but the method returns none.
- So don't assign that return value back to DF, or DF will become none. Either reassign a normal call, or use in place equals true without assignment. And that's the pandas sorting and ranking toolkit.
- Sort values for columns, sort index for index labels, rank for positions, and N largest or N smallest for the extremes. Remember how missing values, ties, and in place behave, and you're good to go.

---

<a id="q-730" name="q-730"></a>
### Question 730: CTEs make complex SQL easier to read and maintain — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2157058848225689/)* · [⬆ Top](#top)

- Use a normal CTE to structure a query, and a recursive CTE to walk through hierarchy data step by step using an anchor member and a recursive member.

---

<a id="q-731" name="q-731"></a>
### Question 731: Duplicate customer records can quietly create messy CRM data — How does it work and what are the key takeaw...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1064138803257671/)* · [⬆ Top](#top)

**Full Question:** Duplicate customer records can quietly create messy CRM data — How does it work and what are the key takeaways?

- Here’s a practical SQL approach using "ROW_NUMBER()" to group matching emails, rank the newest record first, and keep only the latest entry.
- Duplicate customer records are common, when the same email address is registered more than once. Here, John and Sarah each have duplicate records. For each email, we want to keep the most recently created record.
- We can solve this using row underscore number. Partition by email creates a separate row number sequence for each email address. Ordering by created date, descending, puts the most recent record first.
- Customer IDs used as a tiebreaker when two records have the same creation time. Rn equals 1, keeps only the toe pranked record for each email.

---

<a id="q-732" name="q-732"></a>
### Question 732: Advanced aggregation helps you summarise groups and calculate condition-based metrics in one query — How do...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1058579980097053/)* · [⬆ Top](#top)

**Full Question:** Advanced aggregation helps you summarise groups and calculate condition-based metrics in one query — How does it work and what are the key takeaways?

- Use GROUP BY for groups, aggregate functions for summaries, and CASE inside SUM or COUNT-style expressions for focused totals.

---

<a id="q-733" name="q-733"></a>
### Question 733: Window functions let you calculate across related rows without collapsing the result set — How does it work...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2571153113402974/)* · [⬆ Top](#top)

**Full Question:** Window functions let you calculate across related rows without collapsing the result set — How does it work and what are the key takeaways?

- Use PARTITION BY to define the group, ORDER BY to control the sequence, and a ROWS frame for reliable running totals.

---

<a id="q-734" name="q-734"></a>
### Question 734: Swipe through the full breakdown: why window functions preserve every row instead of collapsing them like G...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1418902593429213/)* · [⬆ Top](#top)

**Full Question:** Swipe through the full breakdown: why window functions preserve every row instead of collapsing them like GROUP BY, the three common families (ranking, aggregate, value/analytic) and which ones actually require ORDER BY, the anatomy of PARTITION BY vs ORDER BY, and the default-frame trap that almost nobody mentions — omit the frame clause on a window aggregate with ORDER BY, and SQL Server silently defaults to RANGE, which can make tied rows share a cumulative result instead of progressing row by row. — What is a window function?

- What is a window function? Give an example. — the SQL question where the definition is easy, but the follow-ups are where people fall apart.
- Also covered: why you can't filter a window function result in WHERE, why the window's ORDER BY doesn't guarantee your output order, and exactly how to make the whole thing deterministic.
- Every claim in this carousel checked against Microsoft's own documentation, including the parts most explanations get slightly wrong.

---

<a id="q-735" name="q-735"></a>
### Question 735: Duplicate records can quietly cause reporting errors and data quality issues — How does it work and what ar...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1540257077421135/)* · [⬆ Top](#top)

**Full Question:** Duplicate records can quietly cause reporting errors and data quality issues — How does it work and what are the key takeaways?

- Learn how to detect and safely remove duplicates in SQL Server using GROUP BY, ROW_NUMBER(), CTEs and deterministic ordering — including the NULL behaviour that can easily catch you out.

---

<a id="q-736" name="q-736"></a>
### Question 736: NULL doesn’t behave like a normal value in SQL — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1043946545363540/)* · [⬆ Top](#top)

- Comparisons can return UNKNOWN, which affects filters, joins and subqueries in unexpected ways. Learn why IS NULL, NOT EXISTS and three-valued logic matter.

---

<a id="q-737" name="q-737"></a>
### Question 737: How would you efficiently count how many times a word appears in a specific book?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1050846704506005/)* · [⬆ Top](#top)

- System Design Interview: Word Count in a Book
- Instead of scanning the entire book for every request, preprocess the content and build a word-frequency index using "(BookID, Word) → Count".
- Build once. Look up fast. Scale for repeated queries.

---

<a id="q-738" name="q-738"></a>
### Question 738: that separates people who've memorized the syntax from people who actually understand what a CTE is doing b...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/28167130639592249/)* · [⬆ Top](#top)

**Full Question:** that separates people who've memorized the syntax from people who actually understand what a CTE is doing behind the scenes?

- Explain Common Table Expressions (CTEs) and their use — the SQL interview question that separates people who've memorized the syntax from people who actually understand what a CTE is doing behind the scenes.
- Swipe through the full breakdown: basic syntax, how recursive CTEs actually execute (anchor + recursive member), the specific restrictions SQL Server enforces on the recursive member, a CTE vs temp table vs view comparison you'll get asked as a follow-up, and a real deduplication use case with a deterministic ROW_NUMBER() pattern.
- This is the deep-dive version — every claim checked against Microsoft's own documentation, including the parts most tutorials get slightly wrong (the UNION ALL boundary rule, what "not materialized" actually means, and why a naive dedup query can silently pick the wrong row).

---

<a id="q-739" name="q-739"></a>
### Question 739: SQL is not processed in the same order it is written — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1938889920132947/)* · [⬆ Top](#top)

- This post breaks down the logical query processing order, from FROM/JOIN to OFFSET/FETCH, so you can understand why aliases, filtering, grouping, and sorting behave the way they do.

---

<a id="q-740" name="q-740"></a>
### Question 740: What is Master Python Tuples, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1034983095985887/)* · [⬆ Top](#top)

- Tuples are ordered collections whose item references cannot be added, removed or replaced after creation.
- In this lesson, you’ll learn:
- How to create tuples
- The one-item trailing-comma rule
- Basic and starred tuple unpacking
- Positive and negative indexing
- Why tuples are immutable
- How mutable objects inside tuples can still change
- What del actually removes
- Counting items with len()
- Membership tests with in and not in
- Iterating with for and enumerate()
- Remember: in checks whether a value exists, while not in checks whether it is absent. The result always depends on the tuple’s contents.

---

<a id="q-741" name="q-741"></a>
### Question 741: Think you know how to find the second-highest salary in SQL?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1989926011713130/)* · [⬆ Top](#top)

- The real interview challenge is handling duplicate salaries correctly. This post compares two reliable approaches, explains why DISTINCT matters, and highlights a common mistake that catches many developers.
- Save it for your next SQL interview!

---

<a id="q-742" name="q-742"></a>
### Question 742: What is Master Python Lists, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1800267224293367/)* · [⬆ Top](#top)

- Lists are ordered, mutable collections that can store different types of objects and allow duplicate values.
- In this lesson, you’ll learn:
- How to create a list
- Positive and negative indexing
- Accessing and updating items
- Using append(), insert() and extend()
- Removing items with remove(), pop(), del and clear()
- Assignment aliases versus shallow copies
- Common list methods
- The difference between sort() and sorted()
- Using len() and membership tests
- Iterating with for and enumerate()
- Remember: create, access, update and iterate.

---

<a id="q-743" name="q-743"></a>
### Question 743: that trips up even experienced developers?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/28393344693585430/)* · [⬆ Top](#top)

- ROW_NUMBER() vs RANK() vs DENSE_RANK() — the SQL interview question that trips up even experienced developers.
- Same data. Same ORDER BY. Three completely different results the moment two rows tie.
- Swipe through to see exactly how each function handles a tie, with a live example: two players tied at 88 points, and three different "correct" answers depending on which function you use.
- By the end you'll know exactly which one to reach for — pagination, leaderboards, or tiered grouping.

---

<a id="q-744" name="q-744"></a>
### Question 744: Ever seen SQL statements sorted into DDL, DML, DCL, TCL, and DQL and wondered what that actually means?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/4397426000496299/)* · [⬆ Top](#top)

- SQL Statements: How They're Commonly Grouped 🗂️
- These are informal teaching categories, not a rule from the SQL standard, that group statements by what they do:
- 🔹 DDL (Data Definition) — CREATE, ALTER, DROP, TRUNCATE* 🔹 DML (Data Manipulation) — INSERT, UPDATE, DELETE, MERGE* 🔹 DCL (Data Control) — GRANT, REVOKE 🔹 TCL (Transaction Control) — COMMIT, ROLLBACK, SAVEPOINT 🔹 DQL (Data Query) — SELECT (often taught as its own category, sometimes folded into DML)
- Worth knowing: these groupings vary by textbook and database system, and a few statements (TRUNCATE, MERGE) behave differently depending on the engine you're using. Swipe through the video for the full breakdown 👆

---

<a id="q-745" name="q-745"></a>
### Question 745: Understand SQL’s logical processing order—not just the order it is written — How does it work and what are ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1726406565243010/)* · [⬆ Top](#top)

**Full Question:** Understand SQL’s logical processing order—not just the order it is written — How does it work and what are the key takeaways?

- This example shows how FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, and LIMIT are logically processed.

---

<a id="q-746" name="q-746"></a>
### Question 746: Next row comparison is useful when you want to compare each record with what comes after it — How does it w...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1710570116733149/)* · [⬆ Top](#top)

**Full Question:** Next row comparison is useful when you want to compare each record with what comes after it — How does it work and what are the key takeaways?

- In SQL Server, LEAD() lets you read the next row’s value without using a self join.
- The key idea:
- LEAD(amount) gets the next amount.
- next_amount - amount shows the change compared with the current row.
- The last row returns NULL because there is no next row.
- This is helpful for trend analysis, sales movement, time-based comparisons, and spotting increases or drops between records.
- Use LAG() to compare with the previous row.
- Use LEAD() to compare with the next row.

---

<a id="q-747" name="q-747"></a>
### Question 747: Previous row comparison is a powerful SQL Server technique — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1318445986794023/)* · [⬆ Top](#top)

- Using LAG(), you can read the value from the row before the current row and calculate the difference.
- This is useful for:
- Tracking sales changes
- Comparing month-by-month values
- Finding increases or decreases
- Building trend reports
- Analysing performance movement over time
- The key idea:
- LAG(amount) gets the previous amount.
- amount - previous_amount gives the change.
- The first row returns NULL because there is no previous row.
- Simple function, very useful for trend analysis.

---

<a id="q-748" name="q-748"></a>
### Question 748: Yearly running totals are useful when you need cumulative values that reset every year — How does it work a...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/27963663216603147/)* · [⬆ Top](#top)

**Full Question:** Yearly running totals are useful when you need cumulative values that reset every year — How does it work and what are the key takeaways?

- In SQL Server, you can do this with SUM() and OVER() using PARTITION BY YEAR(date_column).
- The key idea:
- PARTITION BY YEAR(sale_date) restarts the total for each year.
- ORDER BY sale_date, sale_id controls the running order.
- ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW includes all previous rows plus the current row within that year.
- This is perfect for yearly sales tracking, financial reports, dashboards, and trend analysis.
- Simple concept, powerful result.

---

<a id="q-749" name="q-749"></a>
### Question 749: Monthly running totals are useful when you want the total to restart every month — How does it work and wha...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1393195575957955/)* · [⬆ Top](#top)

**Full Question:** Monthly running totals are useful when you want the total to restart every month — How does it work and what are the key takeaways?

- Instead of one continuous running total, you can partition the calculation by year and month.
- Example pattern:
- SUM(amount) OVER (PARTITION BY YEAR(sale_date), MONTH(sale_date) ORDER BY sale_date, sale_id)
- Group the running total by each month
- Order the rows by sale date
- Add each row to the month’s running total
- Restart the count when a new month begins
- The key idea:
- PARTITION BY YEAR(sale_date), MONTH(sale_date) creates a separate running total for each month.
- This is useful for monthly sales tracking, finance reports, revenue dashboards, order analysis, KPI monitoring, and month-to-date reporting.
- For a yearly running total, partition by YEAR(sale_date) instead.

---

<a id="q-750" name="q-750"></a>
### Question 750: Running maximum helps you track the highest value seen so far in SQL Server — How does it work and what are...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1724345465269935/)* · [⬆ Top](#top)

**Full Question:** Running maximum helps you track the highest value seen so far in SQL Server — How does it work and what are the key takeaways?

- Instead of finding one final maximum for the whole table, MAX() OVER keeps every row visible and updates the maximum as each new row appears.
- Example pattern:
- MAX(amount) OVER (...)
- Look at the current row
- Include all previous rows
- Return the highest amount seen up to that point
- Show the result on every row
- The running maximum only changes when a new higher value appears.
- This is useful for sales tracking, peak performance analysis, price monitoring, stock movement, KPI reporting, and any report where you need to know the highest value reached so far.
- To track the highest value separately for each customer, add PARTITION BY customer_name.

---

<a id="q-751" name="q-751"></a>
### Question 751: Running minimum helps you track the lowest value seen so far in SQL Server — How does it work and what are ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2196827050891002/)* · [⬆ Top](#top)

**Full Question:** Running minimum helps you track the lowest value seen so far in SQL Server — How does it work and what are the key takeaways?

- Instead of finding one final minimum for the whole table, MIN() OVER keeps every row visible and updates the minimum as each new row appears.
- Example pattern:
- MIN(amount) OVER (...)
- Look at the current row
- Include all previous rows
- Return the lowest amount seen up to that point
- Show the result on every row
- The running minimum only changes when a new lower value appears.
- This is useful for sales tracking, price monitoring, performance reports, risk checks, stock movement, and any report where you need to know the lowest value reached so far.
- To track the highest value instead, use the same pattern with MAX().

---

<a id="q-752" name="q-752"></a>
### Question 752: Moving sum helps you add values across a rolling window in SQL Server — How does it work and what are the k...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1641134196979927/)* · [⬆ Top](#top)

**Full Question:** Moving sum helps you add values across a rolling window in SQL Server — How does it work and what are the key takeaways?

- Instead of adding all previous rows from the start, a moving sum only looks at the current row and nearby previous rows.
- In this example:
- ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
- Take the current row
- Include the 2 previous rows
- Add those values together
- So each row shows a 3-row moving sum.
- The key idea:
- SUM() OVER calculates the sum without collapsing rows.
- ORDER BY sale_date, sale_id controls the rolling order.
- The tie-breaker sale_id keeps the result predictable when dates repeat.
- This is useful for sales trends, rolling revenue, short-term performance tracking, moving KPIs, financial reports, and demand analysis.
- For a 5-row moving sum, change the frame to:
- ROWS BETWEEN 4 PRECEDING AND CURRENT ROW

---

<a id="q-753" name="q-753"></a>
### Question 753: Moving average helps you smooth out row-by-row changes in SQL Server — How does it work and what are the ke...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1112168384540908/)* · [⬆ Top](#top)

**Full Question:** Moving average helps you smooth out row-by-row changes in SQL Server — How does it work and what are the key takeaways?

- Instead of averaging all rows from the beginning, a moving average looks at a smaller rolling window.
- In this example:
- ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
- Take the current row
- Include the 2 previous rows
- Calculate the average from those rows only
- So each row shows a 3-row moving average.
- The key idea:
- AVG() OVER calculates the average without collapsing rows.
- ORDER BY sale_date, sale_id controls the rolling order.
- The tie-breaker sale_id keeps the result predictable when dates repeat.
- This is useful for sales trends, moving KPIs, performance tracking, demand analysis, financial reporting, and any report where you want to smooth short-term changes.
- Small window change. Big reporting insight.

---

<a id="q-754" name="q-754"></a>
### Question 754: Running average helps you track how the average changes after each row — How does it work and what are the ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2305943779941181/)* · [⬆ Top](#top)

**Full Question:** Running average helps you track how the average changes after each row — How does it work and what are the key takeaways?

- Instead of calculating one final average, AVG() OVER keeps the rows visible and updates the average step by step.
- Example pattern:
- AVG(amount) OVER (...)
- Take the current row
- Include all previous rows
- Calculate the average up to that point
- Show the result on every row
- In SQL Server, casting the amount to decimal helps keep the average result clear and avoids integer-style output.
- This is useful for sales trends, performance tracking, moving reports, running KPIs, order analysis, and any report where you need to see how the average changes over time.
- Small window function. Big reporting value.

---

<a id="q-755" name="q-755"></a>
### Question 755: Conditional running totals are useful when only some rows should contribute to the cumulative value — How d...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1767302794290531/)* · [⬆ Top](#top)

**Full Question:** Conditional running totals are useful when only some rows should contribute to the cumulative value — How does it work and what are the key takeaways?

- In SQL Server, you can place a CASE expression inside SUM() to decide which rows are added.
- The key idea:
- CASE chooses which rows count toward the total.
- Completed orders add their amount.
- Cancelled or pending orders add 0.
- SUM(...) OVER(...) calculates the running total without collapsing rows.
- ORDER BY order_date, order_id keeps the running order predictable.
- This pattern is useful for paid orders, completed tasks, approved claims, active users, successful payments, and status-based reporting.

---

<a id="q-756" name="q-756"></a>
### Question 756: Running counts are useful when you want to number rows cumulatively without grouping the data — How does it...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1454840983117084/)* · [⬆ Top](#top)

**Full Question:** Running counts are useful when you want to number rows cumulatively without grouping the data — How does it work and what are the key takeaways?

- In SQL Server, COUNT(*) OVER() lets you count rows step by step while keeping every order visible.
- The key idea:
- COUNT(*) OVER(...) counts rows without collapsing them.
- ORDER BY order_date, order_id controls the running sequence.
- ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW includes all previous rows plus the current row.
- This is useful for order tracking, audit logs, activity timelines, queue positions, and row-by-row progress reports.
- Add PARTITION BY when you want a separate running count for each status, customer, category, or region.

---

<a id="q-757" name="q-757"></a>
### Question 757: Running total per group is used when each group needs its own separate cumulative total — How does it work ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2198122984316154/)* · [⬆ Top](#top)

**Full Question:** Running total per group is used when each group needs its own separate cumulative total — How does it work and what are the key takeaways?

- In this example, the running total restarts for each customer.
- Example pattern:
- SUM(amount) OVER (PARTITION BY customer_name ORDER BY sale_date, sale_id)
- PARTITION BY customer_name separates the calculation by customer.
- ORDER BY sale_date, sale_id decides the order inside each customer group.
- Each row adds to that customer’s running total only.
- The total restarts when the customer changes.
- The key idea:
- SUM() OVER keeps all rows visible, while PARTITION BY controls where the running total resets.
- This is useful for customer sales totals, department totals, monthly group totals, account balances, category-based reports, and any report where each group needs its own running calculation.
- Small change. Much more powerful reporting.

---

<a id="q-758" name="q-758"></a>
### Question 758: Running totals are one of the most useful SQL Server window function patterns — How does it work and what a...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/864849449624860/)* · [⬆ Top](#top)

**Full Question:** Running totals are one of the most useful SQL Server window function patterns — How does it work and what are the key takeaways?

- Instead of grouping rows, SUM() OVER() keeps every row visible and calculates the cumulative total step by step.
- Use this when you need to track sales growth, running balances, cumulative revenue, progress totals, or row-by-row reporting.
- The key idea:
- SUM(amount) OVER(...) calculates a total without collapsing rows.
- ORDER BY sale_date, sale_id controls the running order.
- ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW includes all previous rows plus the current row.
- Add PARTITION BY when you want a separate running total for each customer, category, or region.

---

<a id="q-759" name="q-759"></a>
### Question 759: NULL values are common in real data — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1928845254495767/)* · [⬆ Top](#top)

- ISNULL and COALESCE help you replace missing values with a fallback.
- Use ISNULL when you want one fallback value in SQL Server.
- Use COALESCE when you want to check multiple columns and return the first available value.
- The key idea:
- ISNULL(phone, 'No phone') replaces only missing phone numbers.
- COALESCE(phone, email, 'No contact') checks phone first, then email, then returns a default value.
- This is useful for contact details, reporting labels, missing values, and cleaner dashboard outputs.

---

<a id="q-760" name="q-760"></a>
### Question 760: What is Convert text dates safely in SQL, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1609791550716194/)* · [⬆ Top](#top)

- TRY_CONVERT is useful when your date column contains messy values like Invalid, N/A, or other text that cannot be converted into a real date.
- Instead of breaking the full query, TRY_CONVERT returns NULL when conversion fails.
- Key reminder:
- CONVERT may fail when the value is invalid.
- TRY_CONVERT keeps the query running and helps you identify bad date values safely.
- You can also use COALESCE to replace failed conversions with a default date when needed.

---

<a id="q-761" name="q-761"></a>
### Question 761: Need a default value instead of NULL?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1421950926427509/)* · [⬆ Top](#top)

- TRY_CAST is useful when your data looks numeric, but some values are messy.
- Instead of breaking the whole query when conversion fails, TRY_CAST safely returns NULL.
- TRY_CAST(amount_text AS decimal(10, 2))
- Valid values like 120.50 become numbers.
- Invalid values like N/A or Pending become NULL.
- This is very useful when cleaning imported data, CSV files, payment records, survey data, and any column stored as text but used for calculations.

---

<a id="q-762" name="q-762"></a>
### Question 762: Seek pagination becomes safer when your sort column has repeated values — How does it work and what are the...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/3991914521110225/)* · [⬆ Top](#top)

**Full Question:** Seek pagination becomes safer when your sort column has repeated values — How does it work and what are the key takeaways?

- If two products have the same price, using only price > @last_price can skip rows.
- That is why we add a tie-breaker column like product_id.
- The key logic:
- price > @last_price moves to higher prices.
- price = @last_price AND product_id > @last_product_id handles rows with the same price.
- This keeps the order stable and prevents missing or repeating rows between pages.
- Use this pattern when building APIs, infinite scroll, large product lists, dashboards, and search results where performance and accuracy matter.

---

<a id="q-763" name="q-763"></a>
### Question 763: Keyset pagination is a faster way to load the next page of data in SQL — How does it work and what are the ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1510392913635723/)* · [⬆ Top](#top)

**Full Question:** Keyset pagination is a faster way to load the next page of data in SQL — How does it work and what are the key takeaways?

- Instead of skipping rows with OFFSET, it uses the last seen value to continue from the next record.
- WHERE product_id > @last_product_id
- So if the last product shown was product_id = 2, the next page starts from product_id = 3.
- The pattern is:
- Use the last seen row value
- Filter with WHERE
- Return the next page with TOP
- Keep the order predictable with ORDER BY
- This is useful for APIs, infinite scrolling, large tables, dashboards, and search results where performance matters.
- Keyset pagination is often better than OFFSET pagination for large datasets because SQL does not need to skip thousands of rows first.

---

<a id="q-764" name="q-764"></a>
### Question 764: SQL pagination becomes easier when you know the OFFSET formula — How does it work and what are the key take...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1490316928976360/)* · [⬆ Top](#top)

**Full Question:** SQL pagination becomes easier when you know the OFFSET formula — How does it work and what are the key takeaways?

- Instead of manually calculating how many rows to skip, use:
- (@page_number - 1) * @page_size
- Page 3 with 2 rows per page:
- So SQL skips the first 4 rows and returns the next 2 rows.
- The pattern is:
- ORDER BY for predictable order
- OFFSET to skip rows
- FETCH NEXT to return the page size
- This is useful for APIs, dashboards, reports, search results, and table pagination.

---

<a id="q-765" name="q-765"></a>
### Question 765: SQL pagination helps you return data page by page instead of loading everything at once — How does it work ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/951776731215812/)* · [⬆ Top](#top)

**Full Question:** SQL pagination helps you return data page by page instead of loading everything at once — How does it work and what are the key takeaways?

- The common SQL Server pattern is:
- OFFSET 2 ROWS skips the first 2 rows.
- FETCH NEXT 2 ROWS ONLY returns the next 2 rows.
- So, page 2 with 2 products per page returns rows 3 and 4.
- This is useful when building reports, dashboards, APIs, tables, search results, and any UI where users move through data one page at a time.
- Key reminder:
- Always use ORDER BY for predictable pagination.

---

<a id="q-766" name="q-766"></a>
### Question 766: Data bucketing helps you turn raw numbers into meaningful groups — How does it work and what are the key ta...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1549853306724734/)* · [⬆ Top](#top)

**Full Question:** Data bucketing helps you turn raw numbers into meaningful groups — How does it work and what are the key takeaways?

- Instead of reading every order amount one by one, you can use CASE to label values into spend bands like:
- The key idea:
- SQL checks each WHEN condition from top to bottom.
- The first matching condition decides the bucket.
- This is useful for grouping customers, sales, scores, ages, prices, risk levels, and performance bands.
- You can also use a CTE or subquery, then GROUP BY the bucket to count how many records fall into each range.

---

<a id="q-767" name="q-767"></a>
### Question 767: SQL streak problems become much easier when you know the ROW NUMBER pattern — How does it work and what are...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1027356926668066/)* · [⬆ Top](#top)

**Full Question:** SQL streak problems become much easier when you know the ROW_NUMBER() pattern — How does it work and what are the key takeaways?

- The trick is to number each user’s login dates, then create a stable streak_key using DATEADD.
- Same key = same continuous login streak.
- The basic flow:
- Remove duplicate login dates
- Number each user’s logins in date order
- Create a streak key
- Group by user and streak key
- Use MIN, MAX, and COUNT to find the start, end, and length of each streak
- This is a powerful pattern for finding consecutive dates, login streaks, attendance periods, active days, and user activity gaps.

---

<a id="q-768" name="q-768"></a>
### Question 768: Gap and island is a powerful SQL pattern for grouping continuous date ranges — How does it work and what ar...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/993502900337150/)* · [⬆ Top](#top)

**Full Question:** Gap and island is a powerful SQL pattern for grouping continuous date ranges — How does it work and what are the key takeaways?

- It helps you turn separate rows into meaningful periods.
- In this example, attendance dates are grouped into continuous ranges:
- 2026-01-01 to 2026-01-03
- 2026-01-06 to 2026-01-07
- 2026-01-10 to 2026-01-10
- The key idea:
- ROW_NUMBER() numbers the dates in order
- DATEADD(DAY, -rn, work_date) creates a stable island key
- Rows with the same island key belong to the same continuous range
- MIN() and MAX() return the start and end dates
- Use this pattern for attendance streaks, subscription periods, login activity, downtime windows, and consecutive event tracking.

---

<a id="q-769" name="q-769"></a>
### Question 769: LAG is useful when you need to compare each row with the previous row — How does it work and what are the k...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1354340466190613/)* · [⬆ Top](#top)

**Full Question:** LAG is useful when you need to compare each row with the previous row — How does it work and what are the key takeaways?

- In this example, it helps measure the number of days between each customer’s orders.
- The key idea:
- LAG(order_date) reads the previous order date
- PARTITION BY customer_id keeps each customer separate
- ORDER BY order_date, order_id controls the sequence
- DATEDIFF(DAY, previous_date, current_date) calculates the gap
- First orders return NULL because there is no previous order to compare with.
- Use this pattern for repeat purchases, customer activity gaps, event timelines, login gaps, and churn analysis.

---

<a id="q-770" name="q-770"></a>
### Question 770: ROWS and RANGE can give different results in SQL window functions — How does it work and what are the key t...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1415952353639428/)* · [⬆ Top](#top)

**Full Question:** ROWS and RANGE can give different results in SQL window functions — How does it work and what are the key takeaways?

- The key difference is how they handle duplicate ORDER BY values.
- ROWS moves one physical row at a time.
- RANGE includes rows that share the same ORDER BY value.
- In this example, two rows have the same sale_date. With ROWS, the running total increases row by row. With RANGE, both matching dates are included together.
- A simple rule to remember:
- Use ROWS for predictable row-by-row running totals. Use RANGE when tied values should be treated together.
- Small window frame choice, big result difference.

---

<a id="q-771" name="q-771"></a>
### Question 771: Top N per group is one of the most useful SQL patterns — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1328912596103048/)* · [⬆ Top](#top)

- It helps you return the highest rows inside each category instead of only getting one overall top result.
- In this example:
- Top 2 Office products → Desk and Chair
- Top 2 Tech products → Laptop and Monitor
- The key idea:
- PARTITION BY restarts the ranking for each group
- ORDER BY amount DESC puts the highest values first
- ROW_NUMBER() gives each row a position inside its group
- WHERE rn <= 2 keeps only the top 2 rows
- Use this when you need top products, top customers, latest orders, highest scores, or best performers per category.

---

<a id="q-772" name="q-772"></a>
### Question 772: IN and EXISTS can both help you check whether matching records exist in another table — How does it work an...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2249572465855594/)* · [⬆ Top](#top)

**Full Question:** IN and EXISTS can both help you check whether matching records exist in another table — How does it work and what are the key takeaways?

- In simple cases, both can return the same result.
- Use IN when you are checking whether a value appears in a list or subquery result.
- Use EXISTS when you want to check whether at least one matching row exists.
- The key idea:
- IN checks matching values
- EXISTS checks matching rows
- NOT EXISTS is useful for finding missing records
- A simple SQL pattern to remember when comparing tables.

---

<a id="q-773" name="q-773"></a>
### Question 773: Semi join helps you find rows that have a match — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2429950167513733/)* · [⬆ Top](#top)

- In SQL, you can use WHERE EXISTS when you only care whether a related record exists, not how many matching rows there are.
- Customers table → all customers
- Orders table → customers with orders
- Semi join result → customers who placed at least one order
- The key idea:
- EXISTS checks for a matching row
- SELECT 1 is enough because the actual columns are not needed
- Duplicate orders do not duplicate the customer row
- A clean pattern for finding active customers, sold products, assigned tasks, or records that exist in another table.

---

<a id="q-774" name="q-774"></a>
### Question 774: Anti join is a simple way to find what is missing — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/851600384689886/)* · [⬆ Top](#top)

- In SQL, you can use LEFT JOIN with IS NULL to return rows from one table that have no matching row in another table.
- Customers table → all customers
- Orders table → customers who ordered
- Anti join result → customers who have not placed any orders
- The key pattern:
- LEFT JOIN keeps all rows from the left table
- WHERE right_table.id IS NULL keeps only the unmatched rows
- Useful for finding missing orders, unsold products, inactive users, or records that do not exist in another table.

---

<a id="q-775" name="q-775"></a>
### Question 775: What is SQL COUNT has three useful patterns, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1014542151325632/)* · [⬆ Top](#top)

- COUNT(*) counts all rows, including rows with NULL values.
- COUNT(column) counts only rows where that column is not NULL.
- COUNT(DISTINCT column) counts unique non-NULL values.
- The key idea:
- Use COUNT(*) for total records
- Use COUNT(column) for available values
- Use COUNT(DISTINCT column) for unique values
- Small difference, big impact when your data contains blanks or repeated values.

---

<a id="q-776" name="q-776"></a>
### Question 776: Duplicate emails can quietly break your data quality — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/989000827459148/)* · [⬆ Top](#top)

- In SQL, you can use ROW_NUMBER() with a CTE to keep one row from each duplicate group and delete the rest.
- The key idea:
- PARTITION BY groups the duplicate values
- ORDER BY decides which row stays
- rn = 1 is kept
- rn > 1 is removed
- A clean and practical pattern for handling repeated customer records.

---

<a id="q-777" name="q-777"></a>
### Question 777: Correlated subqueries are useful when the inner query depends on the current row from the outer query — How...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1907616849913868/)* · [⬆ Top](#top)

**Full Question:** Correlated subqueries are useful when the inner query depends on the current row from the outer query — How does it work and what are the key takeaways?

- In this example, each employee is compared with the average salary of their own department.
- That means the subquery is not calculated once for everyone — it is linked to each row being checked.
- Use it when you need row-by-row comparison with related data.

---

<a id="q-778" name="q-778"></a>
### Question 778: INTERSECT in SQL keeps only the rows that appear in both result sets — How does it work and what are the ke...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1542630074146496/)* · [⬆ Top](#top)

**Full Question:** INTERSECT in SQL keeps only the rows that appear in both result sets — How does it work and what are the key takeaways?

- Think of it as finding the overlap between two SELECT queries.
- Use it when you want to compare two lists and return only the common records.
- Simple rule: Both SELECT queries must return the same number of columns, in the same order, with compatible data types.
- Great for: Finding matching products
- Comparing customer lists
- Checking shared records between tables
- Finding common results without writing a JOIN

---

<a id="q-779" name="q-779"></a>
### Question 779: EXCEPT helps you find what exists in one result but not in another — How does it work and what are the key ...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1680086859895815/)* · [⬆ Top](#top)

**Full Question:** EXCEPT helps you find what exists in one result but not in another — How does it work and what are the key takeaways?

- In this example:
- Products table → all products
- Order items table → products that were sold
- EXCEPT returns only the products that never appeared in order_items.
- Use EXCEPT when you want to compare two result sets and keep only the rows from the first query that are missing from the second.

---

<a id="q-780" name="q-780"></a>
### Question 780: UNPIVOT in SQL turns columns back into rows — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/983225754462187/)* · [⬆ Top](#top)

- It is useful when your data is stored wide, but you need it in a row-based format for reporting, filtering, grouping, or analysis.
- In this example:
- Q1, Q2, and Q3 are separate columns.
- UNPIVOT converts them into:
- quarter → the label column
- amount → the value column
- So instead of one row per region, you get one row per region and quarter.

---

[⬅ Prev: Page 7](02-databases-sql-nosql-query-optimization-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 9 ➡](02-databases-sql-nosql-query-optimization-p4.md)
