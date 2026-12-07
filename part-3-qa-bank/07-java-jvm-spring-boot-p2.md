<a id="top"></a>
# 7. Java, JVM & Spring Boot (Part 2 of 3)

[⬅ Prev: Page 19](07-java-jvm-spring-boot-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 21 ➡](07-java-jvm-spring-boot-p3.md)

- **Page:** 20 of 33 | **Questions:** `Q1567–Q1666` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q1467–1566`)](07-java-jvm-spring-boot-p1.md) · **Part 2 (`Q1567–1666`)** · [Part 3 (`Q1667–1686`)](07-java-jvm-spring-boot-p3.md)

<details>
<summary><strong>📑 Questions on This Page (Q1567–Q1666)</strong> — click to expand jump links</summary>

1567. [Question 1567: Most beginners write: — So what is the problem here?](#q-1567)
1568. [Question 1568: Then why do companies like Amazon, Microsoft, Infosys and TCS use Nexus or Artifactory instead?](#q-1568)
1569. [Question 1569: Maven and Gradle both solve the same problem. Why was Gradle introduced then?](#q-1569)
1570. [Question 1570: Can everyone get their own parking slot?](#q-1570)
1571. [Question 1571: Why does Hibernate throw LazyInitializationException when the data exists in the database?](#q-1571)
1572. [Question 1572: Was it just to reduce the number of lines of code?](#q-1572)
1573. [Question 1573: Why does Java need both int and Integer when both store numbers?](#q-1573)
1574. [Question 1574: Java Interview Question — But why does it allow ONLY ONE?](#q-1574)
1575. [Question 1575: Why does HashMap convert a LinkedList into a Red-Black Tree after more than 8 nodes?](#q-1575)
1576. [Question 1576: Why does HashMap start with an initial capacity of 16?](#q-1576)
1577. [Question 1577: Why is HashMap faster than Hashtable?](#q-1577)
1578. [Question 1578: Java Interview Question 5️⃣ — Why is HashMap NOT Thread Safe?](#q-1578)
1579. [Question 1579: Java Interview Question 1️⃣2️⃣ — Why is HashMap lookup O 1 ?](#q-1579)
1580. [Question 1580: But do you know WHY rehashing is expensive?](#q-1580)
1581. [Question 1581: Why does HashMap use power of 2 capacity?](#q-1581)
1582. [Question 1582: Why does "parallelStream " sometimes make app slower?](#q-1582)
1583. [Question 1583: Why were Records introduced when we already had POJOs?](#q-1583)
1584. [Question 1584: Java Interview Question: Why does modifying a returned List change the original data?](#q-1584)
1585. [Question 1585: Why do we have Entity, DTO and DAO? Why not use one class everywhere?](#q-1585)
1586. [Question 1586: Why does @Async or @Cacheable silently do nothing in Spring Boot?](#q-1586)
1587. [Question 1587: Why does @Transactional sometimes not work in Spring Boot?](#q-1587)
1588. [Question 1588: Then why do Validation Groups even exist?](#q-1588)
1589. [Question 1589: You have a constructor... — So WHY do we need @PostConstruct?](#q-1589)
1590. [Question 1590: Why do we use ResponseEntity in Spring Boot when returning an object already works?](#q-1590)
1591. [Question 1591: Used @Valid in Spring Boot but validation still isn't working?](#q-1591)
1592. [Question 1592: Why is volatile not enough for thread safety?](#q-1592)
1593. [Question 1593: Which language can handle the most users on a $12 server?](#q-1593)
1594. [Question 1594: Why do so many software engineers hate Java?](#q-1594)
1595. [Question 1595: Spring Boot Architecture: Why separate Controller, Service, and Repository layers?](#q-1595)
1596. [Question 1596: What is HashMap stores data in key-value pairs, and how does it work?](#q-1596)
1597. [Question 1597: Java Core: Why does list.remove inside a for-each loop throw ConcurrentModificationException?](#q-1597)
1598. [Question 1598: Java Threads & Exceptions are interview favorites — How does it work and what are the key takeaways?](#q-1598)
1599. [Question 1599: A curated pack of Core Java interview questions covering fundamentals, OOP, strings, and commonly asked con...](#q-1599)
1600. [Question 1600: Array length is a field — Why the difference?](#q-1600)
1601. [Question 1601: Concurrency: What are the pitfalls of synchronizing entire methods in multithreaded Java?](#q-1601)
1602. [Question 1602: Java Collections: Difference between HashMap and Hashtable?](#q-1602)
1603. [Question 1603: 95% of backend rounds boil down to Stream API — How does it work and what are the key takeaways?](#q-1603)
1604. [Question 1604: How is ReentrantLock different from the synchronized keyword in Java?](#q-1604)
1605. [Question 1605: What is the use of final, finally, and finalize ?](#q-1605)
1606. [Question 1606: Here interviewer wants to understand your knowledge of design patterns and internal workings — How does it ...](#q-1606)
1607. [Question 1607: Agar tu me java me ye nahi pata to to me ke kuch nahi pata Aav me to me pata aath nahi jeady ke jeary ou je...](#q-1607)
1608. [Question 1608: In Java, what exactly happens inside the JVM when an OutOfMemoryError occurs, and does the application alwa...](#q-1608)
1609. [Question 1609: In Java, why must you override hashCode whenever you override equals ? What breaks in a HashMap if you don’t?](#q-1609)
1610. [Question 1610: Both the Stream and the for loop sum the same list. Why is the Stream sometimes 5x slower?](#q-1610)
1611. [Question 1611: Why is String immutable in Java, and what is the String pool?](#q-1611)
1612. [Question 1612: Java HashMap: two different keys land in the same bucket — How does it work and what are the key takeaways?](#q-1612)
1613. [Question 1613: Why doubly linked?](#q-1613)
1614. [Question 1614: A 1.2 GB Spring Boot image is rarely your code — How does it work and what are the key takeaways?](#q-1614)
1615. [Question 1615: Check empty String in Java: str.length == 0 or str.isEmpty — How does it work and what are the key takeaways?](#q-1615)
1616. [Question 1616: Java heap = 1 GB. Pod still OOMKilled — How does it work and what are the key takeaways?](#q-1616)
1617. [Question 1617: 1 item left. 10,000 users click Buy at the same second — How does it work and what are the key takeaways?](#q-1617)
1618. [Question 1618: Same field values. HashMap still returns null — How does it work and what are the key takeaways?](#q-1618)
1619. [Question 1619: Can a class implement two interfaces with the SAME method name?](#q-1619)
1620. [Question 1620: Words: "eat","tea","tan","ate","nat","bat" — group all the ANAGRAMS together — How does it work and what ar...](#q-1620)
1621. [Question 1621: The rule: finally ALWAYS executes before the method actually returns — no exceptions pun intended . But if ...](#q-1621)
1622. [Question 1622: Pass by value vs pass by reference in Java?](#q-1622)
1623. [Question 1623: What is Array, and how does it work?](#q-1623)
1624. [Question 1624: How do you design an LRU Cache — get key and put key, value , both in O 1 time?](#q-1624)
1625. [Question 1625: Array: 4, 1, 2, 1, 2 — every number appears twice, except one — How does it work and what are the key takea...](#q-1625)
1626. [Question 1626: CORE JAVA — COMPLETE HANDBOOK 13 Pages — How does it work and what are the key takeaways?](#q-1626)
1627. [Question 1627: Master the core fundamentals and crack your next technical round with ease — How does it work and what are ...](#q-1627)
1628. [Question 1628: Array = 4, 2, 1, 3, 4, 4, 4 📊 — How does it work and what are the key takeaways?](#q-1628)
1629. [Question 1629: hashCode vs equals — Can we override only one?](#q-1629)
1630. [Question 1630: 5 devices. 1 Netflix account 📱 — or block streaming?](#q-1630)
1631. [Question 1631: Hello Fox, when I started DSI, one of the questions has listed my couple of tips in which language should I...](#q-1631)
1632. [Question 1632: What is Java Thread Lifecycle Explained ☕, and how does it work?](#q-1632)
1633. [Question 1633: What is Java Stream API in Real-World Banking, and how does it work?](#q-1633)
1634. [Question 1634: How do you reduce Consumer Batch Size?](#q-1634)
1635. [Question 1635: What is How HashMap Works Internally in Java, and how does it work?](#q-1635)
1636. [Question 1636: Ever wondered what happens behind the scenes when you use put , get , or remove in Java?](#q-1636)
1637. [Question 1637: Virtual Threads in Java 21 — Concurrency Made Simple — How does it work and what are the key takeaways?](#q-1637)
1638. [Question 1638: What is Check JVM Heap & GC Metrics, and how does it work?](#q-1638)
1639. [Question 1639: How do you monitor JVM memory over time?](#q-1639)
1640. [Question 1640: What is Isolation of Applications, and how does it work?](#q-1640)
1641. [Question 1641: How do you use a multi-stage Docker build?](#q-1641)
1642. [Question 1642: Threads aren't just about running code in parallel—they're the foundation of high-performance applications ...](#q-1642)
1643. [Question 1643: What is Check the Container Memory Limits, and how does it work?](#q-1643)
1644. [Question 1644: If you're learning Java multithreading, this is a concept you must know. — Runnable or Callable?](#q-1644)
1645. [Question 1645: What is One instance. Infinite possibilities, and how does it work?](#q-1645)
1646. [Question 1646: What is Ever wondered what happens behind SpringApplication.run , and how does it work?](#q-1646)
1647. [Question 1647: What is Spring Boot Dependency Injection made simple, and how does it work?](#q-1647)
1648. [Question 1648: From "main " to a fully running application — How does it work and what are the key takeaways?](#q-1648)
1649. [Question 1649: Java Streams = Write less, do more — How does it work and what are the key takeaways?](#q-1649)
1650. [Question 1650: Java Virtual Threads = Massive concurrency without the complexity — How does it work and what are the key t...](#q-1650)
1651. [Question 1651: MUL NAN SAM SAM RAKHE TIR E JAN JHE RAKHE JODE MURI GHE LADO ROUE VI CHORI BODE SE HORI MUL NAN AYE JAVA......](#q-1651)
1652. [Question 1652: Not all data is created equal—choose wisely ⚖️ — How does it work and what are the key takeaways?](#q-1652)
1653. [Question 1653: What is Code smarter, not harder, and how does it work?](#q-1653)
1654. [Question 1654: Level up your coding game with Java 8 features — How does it work and what are the key takeaways?](#q-1654)
1655. [Question 1655: But what happens when two keys collide?](#q-1655)
1656. [Question 1656: What is Stop NullPointerException like a PRO 🚫💥, and how does it work?](#q-1656)
1657. [Question 1657: How does Docker solve the 'works on my machine' dependency and environment mismatch problem?](#q-1657)
1658. [Question 1658: Ever wondered if async code can actually run in parallel?](#q-1658)
1659. [Question 1659: Python vs Java 27 for Enterprise AI — Why could Java win enterprise AI workloads?](#q-1659)
1660. [Question 1660: Why did Java make 'public static void main' optional, and what does it mean for developers?](#q-1660)
1661. [Question 1661: Will it print 2, 3, or throw an exception?](#q-1661)
1662. [Question 1662: Ever wondered what actually happens inside a Java HashMap when you call put ?](#q-1662)
1663. [Question 1663: HashMap uses a key’s hashCode to find its bucket. — Can you find the bug?](#q-1663)
1664. [Question 1664: Did you find the bug before the reveal?](#q-1664)
1665. [Question 1665: Which solid principle is this code breaking?](#q-1665)
1666. [Question 1666: Then why does replacing one bird with another crash the program?](#q-1666)

</details>

---

<a id="q-1567" name="q-1567"></a>
### Question 1567: Most beginners write: — So what is the problem here?

> *Source: [IntelliGuru](https://www.facebook.com/reel/923601754020381/)* · [⬆ Top](#top)

Most beginners write:

@Autowired private UserService userService;

But experienced developers often avoid this 🤯

Why?

In this reel, we’ll understand: ✅ Field Injection ✅ Why it’s considered bad practice ✅ Reflection-based injection ✅ Constructor Injection ✅ Why Constructor Injection is preferred in real projects 🚀

[Audio Transcript]
Most Springboard beginners use at the right auto-wire directly on fields, but many experience developers consider this as a bad practice. Why? Let's understand this properly. Most beginners write dependency injection like this and this is called field injection. It is simple, easy and works perfectly fine. So what is the problem here? Biggest problem is your class becomes tightly dependent on Spring Framework because now it's spring injects dependency using reflection internally and testing becomes harder. Suppose you want to press this class manually. Now you cannot easily create object using constructor because dependency is hidden inside field injection. That's why experience developers prefer constructor injection. If we have to inject any dependency you have to define that particular service or that particular class and then you have to pass as a parameter. Now in this approach dependency becomes clear, mandatory and easier to test. Another important advantage with constructor injection dependency can be marked finer, which means it cannot change accidentally after object and this is considered as much safer design. So remember this forever. Field injection is simple but hard to test and less recommended. Constructor injection is cleaner, testable and preferred in real projects. That's why many experience developers are using at the right auto-wire directly on fields. Please follow for Delhi Springboard Concepts.

---

<a id="q-1568" name="q-1568"></a>
### Question 1568: Then why do companies like Amazon, Microsoft, Infosys and TCS use Nexus or Artifactory instead?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1780357196288853/)* · [⬆ Top](#top)

🚀 Spring Boot Interview Series – Maven Part 9
If Maven Central already contains almost every Java library...
🤔 Then why do companies like Amazon, Microsoft, Infosys and TCS use Nexus or Artifactory instead?
In this reel, you'll learn:
✅ Why enterprise projects don't depend directly on Maven Central
✅ How Nexus & Artifactory improve build speed
✅ Why companies store their own internal libraries
✅ One of the most frequently asked Maven interview questions
🎯 Interview Tip:
Companies use Nexus/Artifactory for:
✔ Faster Builds
✔ Better Security
✔ Internal Libraries
✔ Centralized Dependency Management

---

<a id="q-1569" name="q-1569"></a>
### Question 1569: Maven and Gradle both solve the same problem. Why was Gradle introduced then?

> *Source: [Cake Port](https://www.facebook.com/reel/1717235442661413/)* · [⬆ Top](#top)

Day 106 / 365 – Backend Interview Series🚀
Q: Maven and Gradle both solve the same problem. Why was Gradle introduced then?
.
What Actually Happens?
Both Maven and Gradle automate building, testing, and dependency management.
.
But as projects became larger and more complex, Maven's limitations became more noticeable.
.
Why Was Gradle Introduced?
1️⃣ More Flexible Build Scripts:
Maven uses XML (pom.xml).
.
Gradle uses Groovy/Kotlin DSL, making build scripts more concise and programmable.
.
2️⃣ Faster Builds:
Gradle supports incremental builds and build caching.
.
Only the changed parts are rebuilt, reducing build time.
.
3️⃣ Better Customization:
Maven follows a strict convention.
.
Gradle provides greater flexibility for custom build logic and complex workflows.
.
4️⃣ Handles Large Multi-Module Projects Better:
Both support multi-module projects.
.
Gradle is generally more efficient for large projects because of its performance optimizations.
.
5️⃣ Choose the Right Tool:
✅ Maven → Simple, convention-based projects with a lower learning curve.
.
✅ Gradle → Large, complex projects where build speed and flexibility matter.
.
---
Production Rule:
Choose the build tool based on your project's complexity, team familiarity, and performance requirements—not just popularity.
.
---
Interview One-Liner:
Gradle was introduced to provide faster builds, more flexible build scripting, and better scalability for large projects, while Maven remains simpler and convention-driven.
.
🔁 Follow backendMorphism for Day 107 / 365

---

<a id="q-1570" name="q-1570"></a>
### Question 1570: Can everyone get their own parking slot?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1253313247855019/)* · [⬆ Top](#top)

🚀 Java Interview Question 7️⃣

🤯 Why Hash Collisions Happen?

Imagine an apartment with only 16 parking slots but 1000 residents.

Can everyone get their own parking slot?

Of course not.

Sooner or later, multiple cars will have to share the same parking area.

HashMap faces a similar challenge.

Since HashMap has a limited number of buckets, multiple keys can eventually land in the same bucket.

This situation is called a Hash Collision.

💡 Important Interview Point:

A collision does NOT always mean two keys have the same hashCode.

Even different hashCodes can map to the same bucket and cause a collision.

👇 Question for you:

If collisions keep increasing, won't HashMap become slower and slower?

We'll uncover that mystery in the next reel:
👉 Why HashMap Converts To Tree After 8 Nodes? 🤯

---

<a id="q-1571" name="q-1571"></a>
### Question 1571: Why does Hibernate throw LazyInitializationException when the data exists in the database?

> *Source: [Cake Port](https://www.facebook.com/reel/4249161958662592/)* · [⬆ Top](#top)

Day 147 / 365 – Backend Interview Series🚀
Q: Why does Hibernate throw LazyInitializationException when the data exists in the database?
.
--
What Actually Happens?
Lazy fields aren't loaded with the entity. Hibernate loads them later, on first access, using a proxy.
.
But that load needs an open Session. If the Session is already closed when you touch the field, Hibernate can't query the DB and throws the exception.
.
The data is fine. The connection to fetch it is gone.
.
---
Common Causes:
1️⃣ Access Outside the Transaction
↳ The service method returned, the Session closed, then the controller or serializer touched the lazy field.
.
2️⃣ JSON Serialization
↳ Jackson reads the lazy collection after the transaction ended.
.
3️⃣ Returning Entities from the API
↳ Entities leak lazy relations to layers that have no Session.
.
---
How to Fix It:
✅ Fetch what you need up front: JOIN FETCH or @EntityGraph
✅ Return DTOs, not entities (this fixes most cases)
✅ Keep lazy access inside @Transactional
✅ Use a projection when you only need a few fields
.
---
What NOT to Do:
❌ Switch everything to EAGER. It causes N+1 queries and heavy joins.
❌ Enable open-in-view just to hide the error. Spring Boot enables it by default, and it keeps a DB connection held for the whole request. Many teams turn it off.
.
---
Production Rule:
Decide what to load before the transaction ends, not after.
.
---
Interview One-Liner:
"LazyInitializationException happens when a lazy association is accessed after the Session closes. I'd fetch what's needed with JOIN FETCH or an entity graph and return DTOs instead of entities."
.
🔁 Follow backendMorphism for Day 148 / 365
.
Tomorrow: Why is Redis so fast even though it's single-threaded? 👀

---

<a id="q-1572" name="q-1572"></a>
### Question 1572: Was it just to reduce the number of lines of code?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1390931376528086/)* · [⬆ Top](#top)

Java 8 introduced Streams... but WHY? 🤔

Was it just to reduce the number of lines of code?

❌ NO!

That answer is incomplete.

Before Java Streams, we often wrote loops and conditions and explicitly told Java HOW to process the data.

For example:

➡️ Iterate
➡️ Check a condition
➡️ Transform the value
➡️ Add it to another collection

With Streams, we can express WHAT we want to do:

⚡ filter()
⚡ map()
⚡ collect()

This is the real power of Java Streams.

BEFORE STREAMS:
🧠 Focus more on HOW to process the data

WITH STREAMS:
🎯 Express WHAT you want to do with the data

Java Streams brought a more declarative and functional-style approach to data processing, making operations easier to read, compose, and express.

🎯 Interview tip:

Don't simply say:
“Streams were introduced to reduce code.”

A stronger answer is:

“Java Streams were introduced to provide a declarative, functional-style way to process sequences of data.”

---

<a id="q-1573" name="q-1573"></a>
### Question 1573: Why does Java need both int and Integer when both store numbers?

> *Source: [Cake Port](https://www.facebook.com/reel/1324710416296862/)* · [⬆ Top](#top)

Day 69 / 365 – Backend Interview Series🚀
Q: Why does Java need both int and Integer when both store numbers?
.
What Actually Happens:
.
✅ int = primitive type
→ Stores value directly in memory
→ Faster and lightweight

int age = 25;
.
✅ Integer = wrapper class (object)
→ Wraps int inside an object
→ Supports methods + null values

Integer age = 25;
.
-----
Why Integer exists?
Java collections only accept objects
❌ List<int> → not allowed
✅ List<Integer> → works
.
List<Integer> scores = new ArrayList<>();
scores.add(100);
.
-----
Big Difference:
❌ int cannot be null
✅ Integer can be null
.
Integer marks = null; // valid
int marks = null; // compile error
.
-----
Performance Difference:
✅ int → faster, less memory
❌ Integer → object creation overhead
→ Autoboxing/unboxing happens internally
.
Integer x = 10; // boxing
int y = x; // unboxing
.
-----
When to Use What?
✅ int → loops, counters, calculations
✅ Integer → Collections, nullable fields, APIs/JPA
.
-----
Interview One-Liner:
int is a primitive for fast performance. Integer is an object wrapper used for Collections, null handling, and object-based APIs.

---

<a id="q-1574" name="q-1574"></a>
### Question 1574: Java Interview Question — But why does it allow ONLY ONE?

> *Source: [IntelliGuru](https://www.facebook.com/reel/996528959782165/)* · [⬆ Top](#top)

🚨 Java Interview Question

HashMap allows a null key...

But why does it allow ONLY ONE? 🤯

Let's say:

👉 map.put(null, "Java")

and again:

👉 map.put(null, "Spring")

Will HashMap store both?

❌ No.

The second value replaces the first one.

But why?

Because HashMap treats all null keys as the SAME key internally.

That's why:

❌ Multiple null keys are not allowed

✅ Multiple null values are allowed

This is one of the most commonly asked Java interview questions.

👇 Interview Question:

Why does HashMap allow only one null key?

---

<a id="q-1575" name="q-1575"></a>
### Question 1575: Why does HashMap convert a LinkedList into a Red-Black Tree after more than 8 nodes?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1741821943624223/)* · [⬆ Top](#top)

🚀 Java Interview Question 8️⃣

🤯 Why does HashMap convert a LinkedList into a Red-Black Tree after more than 8 nodes?

Imagine searching for the last person in a long queue.

You have to check every person one by one. 😓

That's exactly what happens when too many HashMap entries end up in the same bucket.

To keep searching fast, Java converts that LinkedList into a Red-Black Tree, reducing the search time from O(n) to O(log n).

💡 Interview Tip:
Treeification doesn't happen just because there are 8 nodes.

It happens only when:
✔️ Bucket size is more than 8
✔️ HashMap capacity is at least 64

👇 Here's a question for you:

Why did Java choose **8** as the threshold?
Why not **5** or **10**? 🤔

We'll answer that in the next reel.

---

<a id="q-1576" name="q-1576"></a>
### Question 1576: Why does HashMap start with an initial capacity of 16?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1510375500241946/)* · [⬆ Top](#top)

🚀 Java Interview Question 1️⃣1️⃣

🤯 Why does HashMap start with an initial capacity of 16?

Why not 8?
Why not 32?

Because Java's engineers wanted the perfect balance between memory and performance.

👉 If the capacity is too small, HashMap resizes frequently, and every resize requires rehashing all existing entries.

👉 If the capacity is too large, most buckets remain empty, wasting memory.

That's why Java chose **16** as the default—it avoids frequent resizing while keeping memory usage efficient for most applications.

💡 Interview Takeaway:
✔️ Small capacity → More resizing & rehashing
✔️ Large capacity → More memory waste
✔️ Default capacity 16 → Best balance between performance and memory

👇 Here's a question for you:

Why does HashMap resize when it's **75% full** instead of **50%** or **90%**? 🤔

We'll answer that in the next reel!

---

<a id="q-1577" name="q-1577"></a>
### Question 1577: Why is HashMap faster than Hashtable?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1065989746356673/)* · [⬆ Top](#top)

Java Interview Question 🤯

Why is HashMap faster than Hashtable?

If your interview answer is simply:

“Because HashMap is not synchronized.”

You're on the right track... but let's go one level deeper. 👇

Hashtable synchronizes its operations, which introduces synchronization and locking overhead.

HashMap doesn't synchronize by default.

So in typical non-concurrent usage, HashMap can avoid that overhead and provide better performance.

But here's the interview trap:

❌ Don't say: “HashMap is always faster.”

Because HashMap is not thread-safe.

If multiple threads need to access the same map concurrently, the answer isn't simply “use HashMap.”

👉 That's where ConcurrentHashMap comes in.

Remember this:

⚡ HashMap → Not synchronized
🔒 Hashtable → Synchronized, legacy
🚀 ConcurrentHashMap → Designed for concurrent access

Interview question for you:

If Hashtable is synchronized, why don't we simply use Hashtable whenever multiple threads are accessing a map?

---

<a id="q-1578" name="q-1578"></a>
### Question 1578: Java Interview Question 5️⃣ — Why is HashMap NOT Thread Safe?

> *Source: [IntelliGuru](https://www.facebook.com/reel/27386591834355593/)* · [⬆ Top](#top)

🚨 Java Interview Question 5️⃣

Why is HashMap NOT Thread Safe? 🤯

Many developers know that HashMap is not thread safe, but very few can explain WHY during an interview.

Remember this:

✅ Single Thread → HashMap works perfectly

❌ Multiple Threads → Data inconsistency can occur

That's why Java provides ConcurrentHashMap for multithreaded environments.

Have you ever been asked this question in an interview? 👇

---

<a id="q-1579" name="q-1579"></a>
### Question 1579: Java Interview Question 1️⃣2️⃣ — Why is HashMap lookup O 1 ?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1044609671272991/)* · [⬆ Top](#top)

🚀 Java Interview Question 1️⃣2️⃣

🤯 Why is HashMap lookup O(1)?

Imagine finding Page 8,764 in a book with 10,000 pages.

Would you start from Page 1?

❌ No!

You directly jump to the required page.

That's exactly how HashMap works.

Instead of searching every entry one by one, HashMap calculates the bucket using the key's hash and directly jumps to the correct location.

That's why lookups are **O(1)** on average.

💡 Interview Takeaway:
✔️ HashMap uses hashing to calculate the bucket index.
✔️ It directly accesses the correct bucket instead of scanning the entire map.
✔️ Even if collisions occur, HashMap searches only within that bucket, not the whole map.

👇 Interview Question for You:

Can HashMap lookup ever become slower than **O(1)**?
If yes, when does that happen? 🤔

Let's discuss in the comments! 👇

---

<a id="q-1580" name="q-1580"></a>
### Question 1580: But do you know WHY rehashing is expensive?

> *Source: [IntelliGuru](https://www.facebook.com/reel/2235509187290514/)* · [⬆ Top](#top)

🚨 Java HashMap Interview Question 14

You know HashMap resizes...

But do you know WHY rehashing is expensive? 🤯

Imagine your HashMap has thousands of entries.

Now the capacity changes:

**Flow:** `16 Buckets → 32 Buckets`

Sounds simple?

❌ Not really.

HashMap can't simply copy every entry into the same bucket position.

Why?

Because the table capacity has changed, so the entries may need to be redistributed into their new bucket positions.

That's where REHASHING comes in. 🔥

And here's the important interview point:

100 entries
→ 100 entries need to be processed

1,000,000 entries
→ potentially 1,000,000 entries need to be processed

That's why a resize/rehash operation is O(n) with respect to the entries being processed.

💡 Remember:

Resize = Create a larger table

Rehash = Redistribute existing entries

Rehashing = Expensive O(n) work

🔥 Interview Question:

"If rehashing is expensive, why doesn't HashMap resize more frequently?"

What's your answer? 👇

---

<a id="q-1581" name="q-1581"></a>
### Question 1581: Why does HashMap use power of 2 capacity?

> *Source: [Cake Port](https://www.facebook.com/reel/1535655831461200/)* · [⬆ Top](#top)

Day 55 / 365 – Backend Interview series🚀
Q: Why does HashMap use power of 2 capacity?
.
Reason = PERFORMANCE + better bucket distribution
.
----
🔁 First Understand the Problem
👉 HashMap stores data in buckets
👉 Need to decide WHICH bucket a key goes into
.
Example: map.put("user1", "backendMorphism);
.
👉 Java calculates: bucketIndex = hash % capacity
.
❌ But modulo "%" is expensive at massive scale 💀
.
----
⚡ Java’s Optimization Trick
Instead of: hash % capacity
.
HashMap uses: hash & (capacity - 1)
.
Example: Capacity = 16
hash & (16 - 1)
hash & 15
.
👉 Bitwise "&" is MUCH faster than modulo "%" ✅
----
💀 Why Power of 2 Matters
👉 This trick works properly ONLY when capacity is power of 2
.
Example: Capacity = 16 ✅
Binary: 1111
.
👉 Gives even bucket distribution
👉 Fewer collisions
👉 Better performance
.
❌ Capacity = 10
Binary becomes messy
👉 Uneven bucket usage
👉 More collisions 💀
.
----
🔥 Bonus Senior Point
👉 Default HashMap capacity = 16
👉 Resize happens when: size > capacity × loadFactor
.
Default load factor: 0.75
.
👉 Capacity 16 → resize after 12 entries
👉 New capacity = 32 (double)
.
✔ Rehashing improves distribution
✔ But resizing is expensive 💀
.
----
⚠️ Senior Insight
👉 Power of 2 is NOT random
👉 It enables ultra-fast bucket calculation using bitwise operations
👉 Tiny optimization → huge impact at billions of operations/day 🔥
.
----
🎯 Key Point
✔ Power of 2 = faster bucket lookup
✔ Uses "hash & (capacity - 1)" instead of "%"
✔ Better distribution + fewer collisions ✅

---

<a id="q-1582" name="q-1582"></a>
### Question 1582: Why does "parallelStream " sometimes make app slower?

> *Source: [Cake Port](https://www.facebook.com/reel/1330949935659513/)* · [⬆ Top](#top)

Day 78 / 365 – Backend Interview Series🚀
Q: Why does "parallelStream()" sometimes make app slower?
.
What Actually Happens:
.
Many developers think: Parallel = Faster
.
But in production, "parallelStream()" can actually slow your application.
.
Example:
List<Integer> numbers = List.of(1,2,3,4,5);
.
numbers.parallelStream().forEach(System.out::println);
.
Looks faster... but not always.
.
1️⃣ Small Data = More Overhead
Parallel stream creates multiple threads.
.
Thread creation + task splitting + merging result = overhead.
.
For small collections, normal stream is usually faster.
.
2️⃣ CPU Context Switching
Too many parallel tasks
→ Threads compete for CPU
→ Frequent context switching
→ App becomes slower
.
More threads ≠ More performance
.
3️⃣ Shared Resource Bottleneck
Example:
users.parallelStream().forEach(this::callDatabase);
.
10 threads hitting same DB
→ Connection pool exhausted
→ Queries wait
→ Performance drops 💀
.
4️⃣ Blocking Operations Kill Performance
"parallelStream()" works best for:
✅ CPU-heavy tasks
.
Bad for:
❌ DB calls
❌ API calls
❌ File I/O
.
Because threads sit idle waiting.
.
5️⃣ ForkJoinPool Contention
By default, "parallelStream()" uses common thread pool.
.
Other async tasks may already use same pool.
.
Result: Everything slows down.
.
-----
Production Rule:
Use "parallelStream()" only for CPU-intensive work on large datasets.
Don’t blindly use it for DB/API calls.
.
-----
Interview One-Liner:
"parallelStream()" can become slower because thread management, context switching, blocking calls, and shared resource contention create more overhead than benefit.

---

<a id="q-1583" name="q-1583"></a>
### Question 1583: Why were Records introduced when we already had POJOs?

> *Source: [Cake Port](https://www.facebook.com/reel/977890205054917/)* · [⬆ Top](#top)

```
Day 86 / 365 – Backend Interview Series🚀
Q: Why were Records introduced when we already had POJOs?

What Actually Happens?
Before Java Records, creating a simple data class required lots of boilerplate code.

Example:

class User {
private final String name;
private final int age;

// constructor
// getters
// equals()
// hashCode()
// toString()
}

Most of this code is repetitive.
.
-----
Why Were Records Introduced?
1️⃣ Less Boilerplate Code
A Record automatically generates:
✔ Constructor
✔ Getters
✔ equals()
✔ hashCode()
✔ toString()

Example: record User(String name, int age) {}

Same result with much less code.
.
2️⃣ Immutable by Default
Record fields cannot be modified after creation.

This makes code safer and easier to reason about.
.
3️⃣ Perfect for Data Transfer Objects
Records work great for:
✔ API Requests
✔ API Responses
✔ DTOs
✔ Event Messages
.
4️⃣ Not a POJO Replacement
Records are designed for carrying data.

For complex business logic and mutable objects, regular classes are still better.
.
-----
Production Rule:
Use Records when your class mainly holds data.

Use regular classes when you need mutable state or complex behavior.
.
-----
Interview One-Liner:
Records were introduced to reduce boilerplate and provide immutable, data-focused classes while keeping the code concise and readable.
.
🔁 Follow backendMorphism for Day 87 / 365
```

---

<a id="q-1584" name="q-1584"></a>
### Question 1584: Java Interview Question: Why does modifying a returned List change the original data?

> *Source: [Code with Mayank](https://www.facebook.com/reel/2002178813719280/)* · [⬆ Top](#top)

The answer is: Java passes object references by value.

When a method returns a List, it returns a reference to the same List object in memory, not an independent copy.

For example:

List<String> original = new ArrayList<>();
original.add(“A”);
original.add(“B”);
List<String> returned = original;
returned.add(“C”);
System.out.println(original);

Output:

[A, B, C]

Why? 🤔

Because both original and returned point to the same List object in heap memory.

So, modifying the list through either reference changes the same underlying object.

💡 How to avoid this?

If you want an independent list, create a copy:

List<String> returned = new ArrayList<>(original);

Now modifying returned won’t modify the original list structure.

🔥 Interview follow-up: What’s the difference between a shallow copy and a deep copy in Java?

Follow Mayank | Developer & Creator ⚡ for more Java, Spring Boot and backend interview questions.

Java interview questions, Java List, Java pass by value, Java object references, Java heap memory, ArrayList, shallow copy vs deep copy, Java collections, Core Java interview, Java developer interview.

---

<a id="q-1585" name="q-1585"></a>
### Question 1585: Why do we have Entity, DTO and DAO? Why not use one class everywhere?

> *Source: [Cake Port](https://www.facebook.com/reel/947168335018890/)* · [⬆ Top](#top)

Day 87 / 365 – Backend Interview Series🚀
Q: Why do we have Entity, DTO and DAO? Why not use one class everywhere?
.
What Actually Happens?

Many beginners think:
👉 One class should be enough.

But in real applications, each layer has a different responsibility.
.
-----
Why Separate Them?
1️⃣ Entity
Represents a database table.

Contains JPA annotations and is used to read/write data from the database.
.
2️⃣ DTO (Data Transfer Object)
Used to transfer data between client and server.

Helps hide sensitive fields like:
✔ Password
✔ Internal IDs
✔ Audit fields
.
3️⃣ DAO (Data Access Object)
Responsible for database operations.

It keeps SQL/JPA logic separate from business logic.
.
-----
Why Not Use One Class Everywhere?
Using the same class for everything:
❌ Exposes database structure to clients
❌ Makes code harder to maintain
❌ Couples API with database design
❌ Increases security risks
.
-----
Production Rule:
Keep responsibilities separate.

Entity → Database
DTO → API
DAO → Data access
.
-----
Interview One-Liner:
Entity represents database data, DTO transfers data between layers, and DAO handles database operations. Separating them improves security, maintainability, and clean architecture.
.
🔁 Follow backendMorphism for Day 88 / 365

---

<a id="q-1586" name="q-1586"></a>
### Question 1586: Why does @Async or @Cacheable silently do nothing in Spring Boot?

> *Source: [Cake Port](https://www.facebook.com/reel/1651697926500096/)* · [⬆ Top](#top)

Day 146 / 365 – Backend Interview Series🚀
Q: Why does @Async or @Cacheable silently do nothing in Spring Boot?
.
---
What Actually Happens?
These annotations work through a proxy.
.
Spring wraps your bean in a proxy that adds async or caching behavior. If a call doesn't go through the proxy, the annotation is ignored. There's no error and no warning.
.
---
Common Causes:
1️⃣ Self-Invocation
↳ One method calls another in the same class (this.method()). The call skips the proxy.
.
2️⃣ Not a Spring Bean
↳ You created it with `new`, so Spring never wrapped it.
.
3️⃣ Missing @EnableAsync / @EnableCaching
↳ Without them, the annotations are just decoration.
.
4️⃣ Private or Final Methods
↳ Proxies can't intercept them. Use public, non-final methods.
.
5️⃣ Wrong Return Type (@Async)
↳ Use void, Future, or CompletableFuture. A plain return value won't give you async behavior.
.
---
How to Fix It:
✅ Move the annotated method to a separate bean and call it from there
✅ Inject the other bean, not `this`
✅ Add @EnableAsync / @EnableCaching on a config class
✅ Configure your own executor and cache manager
✅ Test it: log the thread name for @Async, count DB calls for @Cacheable
.
---
Production Rule:
If a Spring annotation "does nothing," suspect the proxy first.
.
---
Interview One-Liner:
"@Async and @Cacheable are proxy-based, so self-invocation, non-managed beans, private methods, or a missing @Enable annotation bypass them silently. I'd move the method to a separate bean."
.
🔁 Follow backendMorphism for Day 147 / 365
.
Tomorrow: Why does Hibernate throw LazyInitializationException when the data exists? 👀

---

<a id="q-1587" name="q-1587"></a>
### Question 1587: Why does @Transactional sometimes not work in Spring Boot?

> *Source: [Cake Port](https://www.facebook.com/reel/1334979918589226/)* · [⬆ Top](#top)

```
Day 74 / 365 – Backend Interview Series🚀
.
Q: Why does @Transactional sometimes not work in Spring Boot?
.
What Actually Happens:
.
Many developers think:
@Transactional = automatic rollback always.
But in production, it sometimes silently fails.
.
1️⃣ Self Invocation Problem (Most Common)
@Service
public class UserService {

public void createUser() {
saveUser(); // transaction won't work
}

@Transactional
public void saveUser() {
// DB operation
}
}
.
Why?
Spring transaction works using proxy objects.
Internal method call bypasses proxy → transaction ignored.
.
Fix:
Call transactional method from another Spring bean.
.
2️⃣ Exception Type Problem
By default:
✅ Rollback → RuntimeException
❌ No rollback → Checked Exception
.
@Transactional
public void save() throws Exception {
throw new Exception("Error");
}
.
Transaction may commit unexpectedly.
.
Fix:
@Transactional(rollbackFor = Exception.class)
.
3️⃣ Method Visibility Problem
❌ private method → transaction ignored
❌ protected sometimes problematic
✅ public works properly
.
Spring proxy only intercepts public methods.
.
4️⃣ Wrong Bean Creation
UserService service = new UserService();
.
❌ No Spring bean → no proxy → no transaction
.
Always use: @Autowired / constructor injection
.
5️⃣ Async / Multi-thread Issue
@Async
@Transactional
public void saveData() {
}
.
New thread = transaction context lost.
Transaction may not behave as expected.
.
-----
Production Rule:
If @Transactional not working → check:
Proxy → Exception → Visibility → Bean → Thread
.
-----
Interview One-Liner:
@Transactional sometimes fails because Spring transactions work through proxies, and issues like self-invocation, checked exceptions, private methods, manual object creation, or async execution bypass transaction management.
```

---

<a id="q-1588" name="q-1588"></a>
### Question 1588: Then why do Validation Groups even exist?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1232383508931223/)* · [⬆ Top](#top)

Have you ever wondered...

If @Valid already validates your request...

🤔 Then why do Validation Groups even exist?

The answer is simple:

Different APIs often need different validation rules.

✅ Create User → Password is mandatory.

✅ Update User → Password should be optional.

This is exactly why Validation Groups were introduced in Spring Boot.

Once you understand this concept, you'll know when to use @Valid, @Validated, and Validation Groups in real-world projects.

🚀 Want to learn Spring Boot Validation from beginner to advanced with live coding and internal working?

---

<a id="q-1589" name="q-1589"></a>
### Question 1589: You have a constructor... — So WHY do we need @PostConstruct?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1391031479852006/)* · [⬆ Top](#top)

You have a constructor...

So WHY do we need @PostConstruct? 🤔

Here’s where it fits in the Spring Bean lifecycle:

**Flow:** `Object Created → Dependencies Injected → @PostConstruct → Bean Ready 🚀`

@PostConstruct marks a lifecycle callback that runs after dependency injection has completed.

That makes it useful for one-time initialization such as:

✅ Validating configuration
✅ Initializing required in-memory data
✅ Performing setup that depends on injected dependencies

And remember:

@PostConstruct does NOT run every time you call a method on the bean.

It runs as part of that bean's initialization lifecycle. 🔥

🎯 Interview Answer:

“@PostConstruct is used for initialization logic that should execute after dependency injection has completed and before the bean is considered fully initialized.”

---

<a id="q-1590" name="q-1590"></a>
### Question 1590: Why do we use ResponseEntity in Spring Boot when returning an object already works?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1466833814770082/)* · [⬆ Top](#top)

In this short video, you’ll learn: ✅ What is ResponseEntity
✅ Why developers use it in real projects
✅ How it gives control over Status Codes, Headers & Responses
✅ Difference between returning Object vs ResponseEntity
This is one of the most important Spring Boot interview concepts for backend developers 🚀

---

<a id="q-1591" name="q-1591"></a>
### Question 1591: Used @Valid in Spring Boot but validation still isn't working?

> *Source: [IntelliGuru](https://www.facebook.com/reel/1694798915095658/)* · [⬆ Top](#top)

Most developers think adding @Valid is enough...

But there are 3 common mistakes that stop validation from working.

In this reel, you'll learn:
✅ Why @Valid fails
✅ Common mistakes developers make
✅ How Spring Boot validation actually works

Want the complete Validation Masterclass?

It covers: 🚀 @Valid 🚀 @Validated 🚀 Validation Groups 🚀 ConstraintViolation 🚀 Hibernate Validator 🚀 Internal Working

---

<a id="q-1592" name="q-1592"></a>
### Question 1592: Why is volatile not enough for thread safety?

> *Source: [Cake Port](https://www.facebook.com/reel/978821575210186/)* · [⬆ Top](#top)

```
Day 104 / 365 – Backend Interview Series🚀
Q: Why is volatile not enough for thread safety?
.
What Actually Happens?
Many developers think adding volatile makes shared variables thread-safe.
.
It doesn't.
.
volatile guarantees visibility, but it doesn't guarantee atomicity.
.
Why Does This Happen?
1️⃣ volatile Makes Updates Visible:
When one thread updates a volatile variable, other threads immediately see the latest value.
.
2️⃣ Operations Like count++ Are Not Atomic:
count++ actually performs three steps:
a) Read
b) Increment
c) Write

Another thread can modify the value between these steps.
.
3️⃣ Race Conditions Still Happen:
If multiple threads execute count++ simultaneously, some updates can be lost even when the variable is volatile.
.
4️⃣ Use the Right Tool:
Use volatile for visibility only.
.
For thread-safe updates, use synchronization, locks, or atomic classes like AtomicInteger.
.
---
Production Rule:
Use volatile to share the latest value between threads, not to protect compound operations.
.
---
Interview One-Liner:
volatile guarantees visibility of changes across threads but does not make compound operations like count++ atomic, so it alone cannot ensure thread safety.
.
🔁 Follow backendMorphism for Day 105 / 365
```

---

---

<a id="q-1593" name="q-1593"></a>
### Question 1593: Which language can handle the most users on a $12 server?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1461806355804414/)* · [⬆ Top](#top)

- Go vs Rust vs Java. $12 Server
- Go, Rust, or Java. Server has one CPU and two gigs of RAM. I built the exact same application in all three languages. Oh, with its standard net HTTP library, Rust with Axum and Java with Spring Boot.
- The entire stack is NGINX plus the API, running with SQLite all on the same VPS. I used a second server to generate load with something called K6.
- It generates thousands of virtual users, which do things like scrolling the feed, liking posts, and creating posts.
- The past 95% of requests have to finish an under half a second and 99% of requests in less than one second, and less than one percent of requests can fail.
- The server has to sustain this capacity for at least five minutes, so we're not just testing a bursty workload, we're testing for a sustained traffic. Java went first. It passed at 10,000 users, then failed at 12,000.
- We finally landed at 10,250 users, or roughly 950 requests per second. This used roughly 300 megabytes of RAM. Then go. Go also failed at 12,000 users, but passed at 11,750.
- This is about 1100 requests per second, and it used roughly 70 megabytes of RAM. Rust passed at 12,000, which was actually the limit that I had planned to test that with my server.
- So I raised the limit to 15,000, which failed. After some binary search, we finally reached the limit at 14,050 users. Over 1300 requests per second running on one VPS.
- I ran the same experiment using Postgres instead of SQLite, and results were between 5,700, so dramatically lower.

---

<a id="q-1594" name="q-1594"></a>
### Question 1594: Why do so many software engineers hate Java?

> *Source: [Arjaythedev](https://www.facebook.com/reel/799344916338591/)* · [⬆ Top](#top)

- Why devs hate Java.
- I’m more of a Kotlin enjoyer myself, though Java has a special place in my heart because it was my first language.
- I think Java is a great language, has good frameworks, well supported, and certainly one to know if you want to work in big tech.
- The first reason is the verbosity. If you wanna do something as simple as printing out Hello World and Java, you need to hold this crap. Modern languages like Python, let you do simple things in one line.
- Okay, yeah, you have to write a little bit more but it does perform better than a lot of other languages like Python.
- Yeah, performance is generally good but for Java applications, we have to worry about the Java Virtual Machine or JVM which adds a ton of overhead.
- If we're doing something like serverless functions in Java, this can really affect our cold start times. Okay, that's something to consider but at least it is super awesome for object-oriented programming.
- Sure, it's great for object-oriented programming but it's only great for object-oriented programming. If you wanna do anything like functional or procedural programming, good luck.
- Java's probably the worst language you could pick for that.
- Okay, but Java is super stable and so many enterprise code bases are written with it but because Java is both so old and so stable, odds are when you go to work on one of these companies, you'll start encountering legacy code bases which are really suck to work on and are written in Java.
- So you start to associate that bad legacy code with Java and suddenly you hate Java.

---

<a id="q-1595" name="q-1595"></a>
### Question 1595: Spring Boot Architecture: Why separate Controller, Service, and Repository layers?

> *Source: [BlackCask](https://www.facebook.com/reel/29745329068392029/)* · [⬆ Top](#top)

- Controller = Request Handling
- Service = Business Logic
- Repository = Database Operations
- 1. Separation of Concerns: Each layer has a specific responsibility.
- 2. Maintainability: Clean, structured code is easier to modify and debug.
- 3. Reusability: Business logic in the Service layer can be reused by multiple Controllers.
- 4. Testability: We can independently write unit tests for Controllers and Services.
- 5. Loose Coupling: Changes in one layer have minimal impact on other layers.
- 6. Readability: Controllers remain lightweight and focus only on handling HTTP requests and responses.
- 7. Scalability: A layered architecture makes it easier to extend and manage large applications.

---

<a id="q-1596" name="q-1596"></a>
### Question 1596: What is HashMap stores data in key-value pairs, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/1642056197667159/)* · [⬆ Top](#top)

- 1. HashMap stores data in key-value pairs.
- 2. It uses the key’s hashCode() to calculate the bucket location.
- 3. If multiple keys map to the same bucket, a collision occurs.
- 4. Java handles collisions using a linked list or a balanced tree (when applicable).
- 5. The equals() method identifies the correct key.
- 6. HashMap allows one null key and multiple null values.
- 7. It is not thread-safe by default.
- Real-world example: HashMap is useful when storing employee IDs as keys and employee details as values for fast lookups.
- Remember: hashCode() identifies the bucket, while equals() checks key equality.

---

<a id="q-1597" name="q-1597"></a>
### Question 1597: Java Core: Why does list.remove inside a for-each loop throw ConcurrentModificationException?

> *Source: [BlackCask](https://www.facebook.com/reel/1852861282552265/)* · [⬆ Top](#top)

- Ans- ConcurrentModificationException
- 1. For-each uses an Iterator internally.
- 2. What happens when you remove an element?
- Using list.remove() directly modifies the list structure.
- The Iterator detects this unexpected modification and may throw “ConcurrentModificationException.”
- 3. Why does this happen?
- ArrayList maintains a modification count (modCount).
- The Iterator maintains an expected modification count.
- When they don’t match, the Iterator detects the modification and may throw an exception.
- 4. How to remove elements safely?
- Use Iterator.remove() while iterating.
- Use removeIf() when removing elements based on a condition.
- 5. Important interview point:
- This exception can occur even in a single-threaded application.
- It is not guaranteed every time because Java’s fail-fast behaviour is best-effort.
- Remember: Never directly modify an ArrayList while iterating over it using a for-each loop.

---

<a id="q-1598" name="q-1598"></a>
### Question 1598: Java Threads & Exceptions are interview favorites — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1111790645173943/)* · [⬆ Top](#top)

- Not just theory — this workbook covers:
- Real-world Java examples
- Interview questions
- Actual follow-up questions
- Answers + explanations
- Practical scenarios
- Perfect for Java developers preparing for interviews.

---

<a id="q-1599" name="q-1599"></a>
### Question 1599: A curated pack of Core Java interview questions covering fundamentals, OOP, strings, and commonly asked con...

> *Source: [BlackCask](https://www.facebook.com/reel/1786992599171255/)* · [⬆ Top](#top)

**Full Question:** A curated pack of Core Java interview questions covering fundamentals, OOP, strings, and commonly asked concepts. — Preparing for a Java interview?

- All you ladies, fuck yo, pussy like this Shake your body, don't stop, don't miss All you ladies, fuck yo, pussy like this Shake your body, don't stop, don't miss Just do it

---

<a id="q-1600" name="q-1600"></a>
### Question 1600: Array length is a field — Why the difference?

> *Source: [BlackCask](https://www.facebook.com/reel/1792969602124882/)* · [⬆ Top](#top)

- Every Java array has a built-in length field.
- Since it is a field/property, we access it directly without brackets.
- 2. List size() is a method
- List is part of the Java Collections Framework.
- size() is a method provided by the Collection interface.
- Since it is a method, we need () to invoke it.
- 3. Why the difference?
- Arrays have a fixed size once created, so their length is stored as an intrinsic property.
- Lists are dynamic collections whose size can change, so Java provides a method to return the current size.
- 4. Easy way to remember
- Array → length → field
- String → length() → method
- Collection/List → size() → method

---

<a id="q-1601" name="q-1601"></a>
### Question 1601: Concurrency: What are the pitfalls of synchronizing entire methods in multithreaded Java?

> *Source: [BlackCask](https://www.facebook.com/reel/3209011639308743/)* · [⬆ Top](#top)

- synchronized void process() {
- callDatabase(); // slow
- If 100 threads call process():
- 1 thread → works
- 99 threads → wait
- That’s how synchronized can become a production bottleneck.
- 1. Many threads need the same lock
- synchronized allows only one thread at a time.
- Other threads have to wait.
- 2. High traffic makes it worse
- In production, thousands of requests may come at the same time.
- If all need the same lock, many threads get blocked.
- 3. Large synchronized block
- If too much code is inside synchronized, the lock is held longer.
- More threads have to wait.
- 4. Slow operations inside
- DB calls, API calls, file operations, etc. can take time.
- The lock remains occupied during that time.
- 5. Performance impact
- More waiting → higher response time → lower throughput.
- 6. How to fix it
- Keep the synchronized block small.
- Move slow operations outside the lock.
- Use alternatives like AtomicInteger or ConcurrentHashMap when suitable.
- Check thread dumps/profiling to identify actual lock contention.

---

<a id="q-1602" name="q-1602"></a>
### Question 1602: Java Collections: Difference between HashMap and Hashtable?

> *Source: [BlackCask](https://www.facebook.com/reel/2142099983020495/)* · [⬆ Top](#top)

- 1. Both are Map implementations
- Store data as key → value.
- Example: 101 → “John”
- 2. Main difference: Synchronization
- Hashtable is synchronized → its methods are thread-safe by default.
- HashMap is not synchronized → better performance in single-threaded use.
- 3. Null handling
- HashMap → allows 1 null key and multiple null values.
- Hashtable → allows neither null key nor null value.
- 4. Performance
- HashMap is generally faster because it doesn’t synchronize every operation.
- Hashtable can be slower because of synchronization overhead.
- Hashtable is an old/legacy class from early Java.
- HashMap was introduced later as part of the Collections Framework.
- 6. Which one should I use?
- Normal application → HashMap
- Need thread-safe Map → usually ConcurrentHashMap, NOT Hashtable
- Hashtable is mainly encountered in legacy code.

---

<a id="q-1603" name="q-1603"></a>
### Question 1603: 95% of backend rounds boil down to Stream API — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/3026801044179532/)* · [⬆ Top](#top)

- 95% of backend rounds boil down to Stream API.
- Nail these stream API coding questions, and you’re in.

---

<a id="q-1604" name="q-1604"></a>
### Question 1604: How is ReentrantLock different from the synchronized keyword in Java?

> *Source: [BlackCask](https://www.facebook.com/reel/2487403005013758/)* · [⬆ Top](#top)

- 2026 Java Interview Questions - Part 1
- 1. How is ReentrantLock different from the synchronized keyword in Java?
- 2. What role does the volatile keyword play in concurrent programming?
- 3. Can you explain how ThreadLocal maintains thread-specific data internally?
- 4. What’s the difference between fail-fast and fail-safe collection iterators?
- 5. How did Java 8 solve the diamond problem introduced by multiple inheritance through interfaces?
- 6. Compare PermGen and Metaspace in Java memory management.
- 7. In what ways does the G1 Garbage Collector improve over CMS GC?
- 8. What exactly is a functional interface, and why is it important for lambda expressions?
- 9. What are effectively final variables in Java lambdas, and why are they required?
- 10. How would you identify, troubleshoot, and resolve memory leaks in a Java application?
- If u can’t explain above topics, u r already rejected...🙅

---

<a id="q-1605" name="q-1605"></a>
### Question 1605: What is the use of final, finally, and finalize ?

> *Source: [BlackCask](https://www.facebook.com/reel/1434667061321031/)* · [⬆ Top](#top)

- As many people commented on my previous reel for answer pdf, uploading it again pdf will be sent directly to dm.
- 🔹 Core Java Fundamentals
- What is the difference between == and .equals() in Java?
- What is the difference between HashMap and ConcurrentHashMap?
- What happens if you override equals() but not hashCode()?
- What is the difference between String, StringBuilder, and StringBuffer?
- Can we change return type in method overloading and overriding?
- Explain Encapsulation, Abstraction, Inheritance, and Polymorphism with real examples.
- What is the difference between abstract class and interface (after Java 8)?
- How do you implement a thread-safe Singleton pattern?
- What is the difference between composition and inheritance?
- 🔹 Exception & Memory Handling
- What is the difference between throw and throws?
- What is checked vs unchecked exception? Give examples.
- What is OutOfMemoryError and when does it occur?
- Explain how Garbage Collection works in Java (basic idea).
- 🔹 Multithreading & Advanced
- What is the difference between synchronized block and ReentrantLock? When would you use each?

---

<a id="q-1606" name="q-1606"></a>
### Question 1606: Here interviewer wants to understand your knowledge of design patterns and internal workings — How does it ...

> *Source: [BlackCask](https://www.facebook.com/reel/911948254819911/)* · [⬆ Top](#top)

**Full Question:** Here interviewer wants to understand your knowledge of design patterns and internal workings — How does it work and what are the key takeaways?

- Here interviewer wants to understand your knowledge of design patterns and internal workings.
- Yes ✅ You can perform Dependency Injection (DI) using Core Java.
- In Core Java, DI is done manually using:
- Constructor Injection
- Setter Injection
- The object (dependency) is created outside the class and passed into it, instead of creating it inside using new.
- Frameworks like Spring automate this process using an IoC container, but in Core Java, we handle it manually.
- SDP is the best design pattern to achieve it.

---

<a id="q-1607" name="q-1607"></a>
### Question 1607: Agar tu me java me ye nahi pata to to me ke kuch nahi pata Aav me to me pata aath nahi jeady ke jeary ou je...

> *Source: [BlackCask](https://www.facebook.com/reel/1989683991589162/)* · [⬆ Top](#top)

**Full Question:** Agar tu me java me ye nahi pata to to me ke kuch nahi pata Aav me to me pata aath nahi jeady ke jeary ou jevi me ki aath nahi si bhi se gannum Jeady ke is nathing but java development kit Iske nama hi developed nara?

- Day 5/365 days posts, Follow and Comment ‘pdf’ will share the notes #reelsindia
- #viral #tech #teach #software code java jdk jre jvm IT j2ee backend frontend js C C++
- Developer, software developer, reels,yt,youtube,blackcask_,coding,vibes,programming,dsa,java
- Jeary iske nama hi java runtime environment Runtime what it is going to be used for running the java application So java application ko runne kli jeary ka use hoga And java virtual machine is nothing but its a machine which is going to make it a platform independent It is going to be responsible for running the bite code So, it fulfills the slogan of right once run anywhere.
- So, this is what JDK Jayari and JVM is. If you like this content, then just save it now. Comment me, I will give you the interview, ready notes for it. Like, follow and share for more such videos. Thank you.

---

<a id="q-1608" name="q-1608"></a>
### Question 1608: In Java, what exactly happens inside the JVM when an OutOfMemoryError occurs, and does the application alwa...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1405751631365355/)* · [⬆ Top](#top)

**Full Question:** In Java, what exactly happens inside the JVM when an OutOfMemoryError occurs, and does the application always crash?

- Interviewer: In Java, what exactly happens inside the JVM when an OutOfMemoryError occurs, and does the application always crash?
- Allocation fails: no free space for a new object.
- The JVM runs garbage collection and tries to grow the heap up to -Xmx.
- Still no space? It throws OutOfMemoryError in the thread that asked for memory.
- It's an Error, not an Exception. By default the JVM keeps running: other threads continue, but the app may be unstable.
- Types: Java heap space, Metaspace, GC overhead limit exceeded, unable to create native thread.
- Debug: -XX:+HeapDumpOnOutOfMemoryError, then open the dump in Eclipse MAT.

---

<a id="q-1609" name="q-1609"></a>
### Question 1609: In Java, why must you override hashCode whenever you override equals ? What breaks in a HashMap if you don’t?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1148695617945203/)* · [⬆ Top](#top)

- Interviewer: In Java, why must you override hashCode() whenever you override equals()? What breaks in a HashMap if you don’t?
- HashMap first uses hashCode() to pick a bucket, then equals() to find the key inside it.
- Without your own hashCode(), Java uses the default one, based on object identity. Two “equal” objects usually get different hash codes.
- They land in different buckets, so equals() is never even called. map.get() returns null and a HashSet keeps duplicates.
- The contract: equal objects MUST have equal hash codes. (Same hash code does not mean equal.)
- Fix: Objects.hash(field1, field2) using the same fields as equals(). Or use a record.

---

<a id="q-1610" name="q-1610"></a>
### Question 1610: Both the Stream and the for loop sum the same list. Why is the Stream sometimes 5x slower?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1768604564221380/)* · [⬆ Top](#top)

- Interviewer: Both the Stream and the for loop sum the same list. Why is the Stream sometimes 5x slower?
- Here’s the answer 👇
- Boxing: Stream<Integer> unboxes every value. A for loop on int[] uses raw primitives.
- Overhead: streams build a pipeline, lambdas and iterators before any work starts.
- Memory: List<Integer> holds scattered references, so the CPU gets more cache misses.
- Small data + JIT warm-up: setup cost dominates.
- Fix: IntStream or mapToInt().sum() avoids boxing.
- Not always slower: on large, warmed-up runs the gap often shrinks. Benchmark with JMH.

---

<a id="q-1611" name="q-1611"></a>
### Question 1611: Why is String immutable in Java, and what is the String pool?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/3676662285834427/)* · [⬆ Top](#top)

- A String can't change after it is created. Every "change" (toUpperCase, concat) returns a NEW String.
- String pool: literals are shared. If a shared String could change, every reference would change.
- Security: file paths, class names and URLs are Strings. They can't be altered after validation.
- Thread safety: immutable = safe to share, no locks.
- HashMap keys: the hashCode is cached and never changes.
- String pool = a special area in the heap that keeps one copy of each literal.
- String a = "hi"; String b = "hi";
- a == b → true (same pooled object)
- String c = new String("hi");
- a == c → false (new heap object)
- a.equals(c) → true (same content)
- c.intern() == a → true
- Always compare Strings with equals().

---

<a id="q-1612" name="q-1612"></a>
### Question 1612: Java HashMap: two different keys land in the same bucket — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1740252950408512/)* · [⬆ Top](#top)

- Java HashMap: two different keys land in the same bucket. What happens? 👇
- key.hashCode() is spread, then index = (n-1) & hash picks the bucket.
- Collision: the bucket already has an entry. HashMap compares the hash and calls equals().
- Same key? The value is replaced. Different key? It's added to a linked list in that bucket.
- Long chains are slow. Lookup drifts from O(1) toward O(n).
- Java 8 change 🌳
- When a bucket reaches 8 entries (and the table has at least 64 slots), the list becomes a red-black tree. Worst case: O(n) → O(log n). It turns back into a list at 6 or fewer.
- Also: the table doubles when size > 0.75 × capacity.
- Always override equals() and hashCode() together.

---

<a id="q-1613" name="q-1613"></a>
### Question 1613: Why doubly linked?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2370096767109638/)* · [⬆ Top](#top)

- Design an LRU Cache with O(1) get and put. One data structure isn't enough. You need two 👇
- Brute force: a list of keys, scanning to find or move items. That's O(n).
- The trick: HashMap + Doubly Linked List
- HashMap: key → node, so lookup is O(1).
- Doubly linked list: most recent at the head, least recent at the tail.
- get(key): find the node, move it to the head, return the value.
- put(key, val): add a new node at the head. If full, remove the tail node and its map entry.
- Why doubly linked? Removing a node from the middle in O(1) needs its prev pointer.
- Dummy head and tail nodes avoid null checks.
- Java shortcut: LinkedHashMap(accessOrder = true).
- Time: O(1) | Space: O(capacity)

---

<a id="q-1614" name="q-1614"></a>
### Question 1614: A 1.2 GB Spring Boot image is rarely your code — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2928361370882564/)* · [⬆ Top](#top)

- A 1.2 GB Spring Boot image is rarely your code. It's everything around it. 🔥
- Fix it in this order:
- Multi-stage build: compile in a JDK stage, copy only the JAR into the final image. No source, no .m2 cache, no build tools.
- Smaller runtime: JRE-only, slim or distroless base instead of a full JDK. Go further with jlink.
- Layered JARs: dependencies rarely change, so only your small app layer is rebuilt and pushed per deploy.
- .dockerignore: keep target/, .git and logs out of the build context.
- Interview answer: measure first (docker history), then fix the biggest layer.

---

<a id="q-1615" name="q-1615"></a>
### Question 1615: Check empty String in Java: str.length == 0 or str.isEmpty — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1581582433229537/)* · [⬆ Top](#top)

- str == "" → compares references. new String("") == "" is false!
- str.equals("") → works, but roundabout
- Both length() == 0 and isEmpty() give the same result. isEmpty() is preferred: it reads better.
- Real catches:
- null → both throw NullPointerException. Use: str == null || str.isEmpty()
- " " (spaces) is NOT empty. Use isBlank() (Java 11+)
- Note: arrays use arr.length, Strings use length()
- s.isEmpty(); // false
- s.isBlank(); // true
- 🎯 Say this: "isEmpty() is clearer, same result. But check null first, and use isBlank() for whitespace."

---

<a id="q-1616" name="q-1616"></a>
### Question 1616: Java heap = 1 GB. Pod still OOMKilled — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2094661344574540/)* · [⬆ Top](#top)

- Java heap = 1 GB. Pod still OOMKilled. Why? 🤔
- 💥 Heap ≠ total memory. Kubernetes limits the WHOLE container. The JVM also uses metaspace, thread stacks, code cache, direct/native buffers and GC overhead.
- Count everything: heap + metaspace + threads + native
- Size by percentage: -XX:MaxRAMPercentage (e.g. 50-75) instead of a fixed -Xmx, leaving headroom
- Never set the pod limit equal to the heap
- Monitor container memory, not just heap
- 🔍 Debug: kubectl describe pod shows OOMKilled (exit 137). Use -XX:NativeMemoryTracking=summary
- 🎯 Say this: "Heap is only part of JVM memory. I'd size heap as a % of the container limit, leave room for non-heap memory, and monitor total usage."

---

<a id="q-1617" name="q-1617"></a>
### Question 1617: 1 item left. 10,000 users click Buy at the same second — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4667860276799596/)* · [⬆ Top](#top)

- 1 item left. 10,000 users click Buy at the same second. Only one gets it. How? 🤔
- 💥 Root cause: race condition. Every request reads stock = 1 before anyone writes 0. Check-then-update oversells.
- Fix: make check + update ONE atomic step:
- UPDATE products
- SET stock = stock - 1
- WHERE id = ? AND stock > 0;
- Rows updated = 1 → order placed ✅
- Rows updated = 0 → out of stock ❌
- Other options:
- Optimistic lock (version column)
- SELECT ... FOR UPDATE
- Redis atomic DECR / Lua for flash sales
- ⚠️ A Java synchronized block fails once you have 2+ app servers.
- 🎯 Hold stock with a timeout while the user pays.

---

<a id="q-1618" name="q-1618"></a>
### Question 1618: Same field values. HashMap still returns null — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/40179053531685414/)* · [⬆ Top](#top)

- Same field values. HashMap still returns null. Why? 🤔
- 💥 Root cause: your key class doesn't override equals() and hashCode(). Java falls back to reference identity, so two "identical" objects are different keys.
- 🔍 What get() does:
- Calls key.hashCode() to pick a bucket. Default hashCode is identity-based, so the new object usually points to a different bucket
- Even in the same bucket, equals() defaults to ==, which is false
- Override BOTH equals() and hashCode(), using the same fields
- Or use a record (Java 16+), which generates them for you
- ⚠️ Bonus trap: changing a key's field AFTER put() changes its hashCode. The entry is stuck in the old bucket. Use immutable keys.
- 🎯 Interview tip: "equal objects must have equal hash codes". Say it out loud.

---

<a id="q-1619" name="q-1619"></a>
### Question 1619: Can a class implement two interfaces with the SAME method name?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1403695208583044/)* · [⬆ Top](#top)

- Can a class implement two interfaces with the SAME method name? The answer depends on something most people miss ⚡
- Case 1 — Both are plain ABSTRACT methods (no default body)
- interface Flyable {
- interface Swimmable {
- class Duck implements Flyable, Swimmable {
- public void move() {
- System.out.println("Duck moves");
- Compiles FINE. One single implementation in Duck satisfies BOTH interfaces — there's no ambiguity because neither interface provides actual behavior to conflict with.
- Case 2 — BOTH interfaces provide a DEFAULT implementation
- default void move() { System.out.println("Flying"); }
- default void move() { System.out.println("Swimming"); }
- // ❌ COMPILE ERROR if left as-is:
- // "class Duck inherits unrelated defaults for move() from types Flyable and Swimmable"
- Why Case 2 fails:
- Java has NO rule for automatically picking one default over another — it refuses to guess which behavior you actually want, so it forces YOU to resolve the ambiguity explicitly.
- The fix for Case 2 — override and choose explicitly:
- Flyable.super.move(); // explicitly call Flyable's version
- // or Swimmable.super.move();
- // or write completely new logic here
- Key principle: a naming collision between two interfaces is only a problem when there's an actual CONFLICTING IMPLEMENTATION (default methods) to choose between.
- Plain abstract method declarations never conflict — they're just a contract the class has to fulfill once.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1620" name="q-1620"></a>
### Question 1620: Words: "eat","tea","tan","ate","nat","bat" — group all the ANAGRAMS together — How does it work and what ar...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/4051597078467214/)* · [⬆ Top](#top)

**Full Question:** Words: ["eat","tea","tan","ate","nat","bat"] — group all the ANAGRAMS together — How does it work and what are the key takeaways?

- Expected groups: ["eat","tea","ate"], ["tan","nat"], ["bat"]
- Best approach: HashMap with a sorted-word key — O(n·k log k) time
- How it works:
- Anagrams always produce the SAME result when you sort their letters — "eat", "tea", and "ate" all sort to "aet". So "sorted letters" becomes a perfect KEY to group words by.
- For each word:
- → Sort its letters to get a canonical key (e.g., "eat" → "aet")
- → Use a HashMap where this sorted key maps to a list of original words
- → Add the current word to the list under that key
- Any two words that are anagrams will ALWAYS land in the same list, because they produce the identical sorted key.
- Example walkthrough:
- "eat" → sorted "aet" → map: {"aet": ["eat"]}
- "tea" → sorted "aet" → map: {"aet": ["eat", "tea"]}
- "tan" → sorted "ant" → map: {"aet": ["eat", "tea"], "ant": ["tan"]}
- "ate" → sorted "aet" → map: {"aet": ["eat", "tea", "ate"], "ant": ["tan"]}
- "nat" → sorted "ant" → map: {"aet": [...], "ant": ["tan", "nat"]}
- "bat" → sorted "abt" → map: {"aet": [...], "ant": [...], "abt": ["bat"]}
- Final groups (the map's values): ["eat","tea","ate"], ["tan","nat"], ["bat"]
- Why it works:
- Sorting guarantees that any permutation of the same letters produces an identical result — so instead of comparing every word to every other word, each word only needs to look up its own canonical form, once.
- Time: O(n·k log k) — n words, each sorted in O(k log k) | Space: O(n·k) for the map.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1621" name="q-1621"></a>
### Question 1621: The rule: finally ALWAYS executes before the method actually returns — no exceptions pun intended . But if ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1719048756891965/)* · [⬆ Top](#top)

**Full Question:** The rule: finally ALWAYS executes before the method actually returns — no exceptions (pun intended). But if finally has its OWN return statement, it completely REPLACES whatever the try block was about to return. — Which one wins?

- try AND finally both have a return statement. Which one wins? Here's the exact mechanism ⚡
- public static int test() {
- // Calling test() returns: 2
- Execution order, step by step:
- try block runs, reaches "return 1" — but Java does NOT exit the method yet
- The value 1 is computed and held temporarily, waiting to be returned
- Before actually returning, Java ALWAYS executes the finally block first
- finally block runs "return 2" — this is a NEW return statement, and it COMPLETELY DISCARDS the pending value of 1
- The method returns 2 — the try's return value never makes it out
- Even more surprising — this also swallows EXCEPTIONS:
- throw new RuntimeException("Error!");
- Why this happens:
- A return (or throw) inside try doesn't immediately exit the method — it's "pending" until finally finishes running, because finally is guaranteed to run for cleanup (closing files, releasing locks, etc.) no matter what happened in try.
- If finally itself returns or throws, that NEW control-flow statement takes priority completely — the pending one is discarded, not combined.
- Key principle: a return/throw inside finally always wins, and it isn't just "executed after" — it genuinely erases whatever try was about to do.
- This is exactly why experienced Java developers almost NEVER put a return statement inside a finally block — it's a well-known anti-pattern that hides bugs and silently swallows exceptions.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1622" name="q-1622"></a>
### Question 1622: Pass by value vs pass by reference in Java?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/2967975990202579/)* · [⬆ Top](#top)

- "Pass by value vs pass by reference in Java?" Here's the truth: Java is ALWAYS pass by value — even for objects ⚡
- There is no true "pass by reference" in Java. What confuses people is that for objects, the VALUE being passed is the reference (memory address) itself — a COPY of that reference, not the original.
- Example 1 — Primitive (int)
- void increment(int x) {
- // a is still 5 — a COPY of the value was passed, original untouched
- Example 2 — Object, MUTATING it (change IS visible outside)
- void addItem(ArrayList<Integer> list) {
- list.add(4); // modifies the SAME object the copied reference points to
- ArrayList<Integer> myList = new ArrayList<>(Arrays.asList(1, 2, 3));
- addItem(myList);
- // myList is now [1, 2, 3, 4] — changed!
- Example 3 — Object, REASSIGNING the reference (change is NOT visible outside)
- void reassign(ArrayList<Integer> list) {
- list = new ArrayList<>(Arrays.asList(9, 9, 9)); // list now points to a NEW object
- reassign(myList);
- // myList is still [1, 2, 3, 4] — unchanged!
- Why this happens:
- Java copies the reference's value into the method's parameter. Mutating through that copied reference (Example 2) changes the shared object both point to.
- Reassigning that copied reference (Example 3) only changes what the LOCAL copy points to — the original variable outside still points to the old object.
- Rule of thumb: MUTATE the object → caller sees the change. REASSIGN the reference → caller does NOT see the change. This is why Java is correctly described as "pass by value of the reference," not "pass by reference."
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1623" name="q-1623"></a>
### Question 1623: What is Array, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1464873685465362/)* · [⬆ Top](#top)

- Array: [2, 7, 11, 15], target = 9 — find the INDICES of the two numbers that add up to it. Answer: [0, 1] ⚡
- Best approach: HashMap (one pass) — O(n) time
- How it works:
- Walk through the array once. For each number, calculate its COMPLEMENT (target - current number). Check if that complement is already in the HashMap:
- → If YES, you found your pair — return the complement's stored index and the current index
- → If NO, store the current number and its index in the HashMap, and keep going
- Example walkthrough — [2, 7, 11, 15], target=9:
- i=0, num=2 → complement = 9-2 = 7 → not in map yet → store {2: 0}
- i=1, num=7 → complement = 9-7 = 2 → 2 IS in map at index 0! → return [0, 1]
- Why it works:
- Instead of searching the rest of the array for a match (which needs nested loops), you check if the match has ALREADY been seen — a HashMap gives that check in O(1), so the whole array only needs one pass.
- Time: O(n) | Space: O(n) for the HashMap.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1624" name="q-1624"></a>
### Question 1624: How do you design an LRU Cache — get key and put key, value , both in O 1 time?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1736930740883249/)* · [⬆ Top](#top)

- Best approach: HashMap + Doubly Linked List — O(1) for both operations
- How it works:
- Maintain a Doubly Linked List where nodes are ordered by recency — most recently used at the HEAD, least recently used at the TAIL.
- Maintain a HashMap that maps key → node reference, for instant O(1) lookup.
- → If key exists in HashMap, jump directly to its node in O(1)
- → Move that node to the HEAD (it's now most recently used)
- → Return its value
- put(key, value):
- → If key exists, update its value and move it to the HEAD
- → If key doesn't exist and cache is full, remove the node at the TAIL (least recently used) from both the list and the HashMap
- → Insert the new node at the HEAD, add it to the HashMap
- HashMap gives instant access to any node — no searching.
- Doubly Linked List allows removing and re-inserting a node at the head in O(1), since each node knows its prev and next neighbors directly — no shifting like an array.
- Time: O(1) for get() and put() | Space: O(capacity) — the map and list together never hold more than "capacity" entries.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1625" name="q-1625"></a>
### Question 1625: Array: 4, 1, 2, 1, 2 — every number appears twice, except one — How does it work and what are the key takea...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1581131743484242/)* · [⬆ Top](#top)

**Full Question:** Array: [4, 1, 2, 1, 2] — every number appears twice, except one — How does it work and what are the key takeaways?

- Array: [4, 1, 2, 1, 2] — every number appears twice, except one. Find it in O(n) time, O(1) space ⚡
- Brute force: HashMap frequency count → O(n) space
- Optimal: XOR the whole array → O(1) space
- for num in arr:
- return result
- Why it works — 2 XOR properties:
- a ^ a = 0 (a number XORed with itself cancels to 0)
- a ^ 0 = a (XOR with 0 leaves it unchanged)
- XOR is also commutative + associative, so order doesn't matter — every duplicate pair cancels out, and only the single number survives.
- Time: O(n) | Space: O(1) — one variable, one pass.
- Bonus: same idea (extended) solves "find 2 unique numbers" and "every other number appears 3 times" — different XOR/bit variations.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1626" name="q-1626"></a>
### Question 1626: CORE JAVA — COMPLETE HANDBOOK 13 Pages — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1448379030482018/)* · [⬆ Top](#top)

- Page 1 — Overview & Topics Covered
- Page 2-3 — Java Basics (Data Types, Variables, Casting, Control Flow)
- Page 4 — OOPs Concepts (Encapsulation, Inheritance, Polymorphism, Abstraction)
- Page 5 — Control Flow Statements (loops, break/continue/return)
- Page 6 — Operators (Arithmetic, Bitwise, Logical, Precedence)
- Page 7 — Strings (Immutability, String Pool, StringBuilder vs StringBuffer)
- Page 8 — Multithreading (Thread Lifecycle, Synchronization, Daemon Threads)
- Page 9 — Collections Framework (List, Set, Map, Queue — full comparison)
- Page 10 — Exception Handling (Hierarchy, try-catch-finally, Custom Exceptions)
- Page 11 — Memory Management (JVM Areas, Garbage Collection, OutOfMemoryError)
- Page 12 — Advanced Topics (Generics, Lambda, Streams, Optional, Records)
- Page 13 — Complete Summary — everything in one view
- Why this matters:
- 🎯 Build strong fundamentals
- 🎯 Write efficient, clean code
- 🎯 Handle real interview scenarios
- 🎯 Crack interviews with confidence
- Java isn't about memorizing syntax — it's about understanding WHY things work the way they do. This handbook gives you both 💪
- 💬 Comment 'JAVA' below — I'll DM you more resources 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1627" name="q-1627"></a>
### Question 1627: Master the core fundamentals and crack your next technical round with ease — How does it work and what are ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/27706406899059927/)* · [⬆ Top](#top)

**Full Question:** Master the core fundamentals and crack your next technical round with ease — How does it work and what are the key takeaways?

- Here is Part 1 of the Core Java Top 50 Interview Questions & Answers Handbook — broken down into clean, handwritten-style visual notes, diagrams, and key concept breakdowns.
- What’s covered in this set:
- JVM, JRE, and JDK architecture & memory breakdown
- OOPs pillars, modifiers, and inheritance nuances
- String vs. StringBuilder vs. StringBuffer & SCP
- Collections framework hierarchy and HashMap internals
- Multithreading lifecycle, synchronization, volatile, and thread controls
- Robust exception handling rules (try-with-resources, multi-catch, custom propagation)
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1628" name="q-1628"></a>
### Question 1628: Array = 4, 2, 1, 3, 4, 4, 4 📊 — How does it work and what are the key takeaways?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1529201665559479/)* · [⬆ Top](#top)

- Find majority element
- appearing more than n/2 times
- O(n) time ⚡ O(1) space 🤯
- Here's complete approach 👇
- 🔴 Brute Force — O(n2)
- Check every element
- against all others 💀
- Not acceptable ❌
- 🔴 HashMap — O(n) space
- Count frequencies
- Moore's Voting Algorithm
- Majority element appears
- more than n/2 times ✅
- It will ALWAYS survive
- if we cancel opposites 🗳️
- Think of it as election 👇
- Majority candidate vs everyone
- For every vote against →
- cancel one vote for ✅
- Majority always wins 🎯
- Step 1️⃣ Find Candidate
- candidate = first element
- For each element 👇
- If same as candidate →
- If different →
- new candidate = current element
- Step 2️⃣ Verify Candidate
- Count actual frequency
- of candidate in array
- If count > n/2 → answer ✅
- candidate=4, count=1
- i=1 → 2 ≠ 4 → count=0
- New candidate=2, count=1
- i=2 → 1 ≠ 2 → count=0
- New candidate=1, count=1
- i=3 → 3 ≠ 1 → count=0
- New candidate=3, count=1
- i=4 → 4 ≠ 3 → count=0
- New candidate=4, count=1
- i=5 → 4 = 4 → count=2 ✅
- i=6 → 4 = 4 → count=3 ✅
- Verify → 4 appears 4 times
- Time → O(n2) Space → O(1)
- Time → O(n) Space → O(n)
- Moore's Voting ✅
- Just 2 variables
- candidate and count 🎯
- No majority element →
- verify step catches it ✅
- All same elements →
- that element is answer ✅

---

<a id="q-1629" name="q-1629"></a>
### Question 1629: hashCode vs equals — Can we override only one?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1321531883083019/)* · [⬆ Top](#top)

- The contract between them 🤝
- Here's the complete answer 👇
- Checks logical equality 🟰
- Are two objects same?
- Default → compares memory
- address not values ❌
- Override → compare actual
- field values ✅
- Returns integer 🔢
- Used by HashMap, HashSet
- to find correct bucket 🪣
- The Contract 🤝
- a.equals(b) = true ✅
- a.hashCode() == b.hashCode() ✅
- Same hashCode does NOT
- mean equals = true ✅
- This is Hash Collision 🎯
- hashCode() must return
- same value consistently ✅
- Override Only equals()? 💀
- u1.equals(u2) = true ✅
- u1.hashCode() ≠ u2.hashCode() ❌
- HashMap stores them in
- DIFFERENT buckets 😱
- HashMap.get() returns null 💀
- Override Only hashCode()? 💀
- equals() still uses ==
- Two equal objects not found ❌
- HashSet allows duplicates 😱
- Golden Rules
- Always override BOTH ✅
- Use same fields in both ✅
- Lombok @EqualsAndHashCode
- generates both automatically ✅
- Java Records auto
- generate both ✅
- hashCode · equals · Contract ·
- HashMap · HashSet · Bucket ·
- Hash Collision · Lombok ·
- Java Records · Reference Equality
- equals() = are they same? 🟰
- hashCode() = where to find? 🗺️
- Break contract = bugs forever 💀
- 💬 Comment 'CODE' below 👇
- I'll DM complete example 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1630" name="q-1630"></a>
### Question 1630: 5 devices. 1 Netflix account 📱 — or block streaming?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1623695709379587/)* · [⬆ Top](#top)

- How does Netflix allow
- Here's the full answer 👇
- Plans and Stream Limits
- Netflix Standard with Ads → 2 streams
- Standard → 2 streams
- Premium → 4 streams simultaneously [Eskimo](https://www.eskimo.travel/en/blog/how-many-devices-can-use-netflix?claude-citation-96a2712e-d6c7-450d-ae8b-aa5608bbb581=a16a0ddc-febb-470c-8574-927f983689ac)
- Login on unlimited devices ✅
- Stream only on plan limit ✅
- How Netflix Tracks Streams
- Every time you press PLAY 👇
- Netflix creates a session
- record in DB 📊
- Session looks like 👇
- deviceID: mobile-xyz
- sessionID: abc123
- status: STREAMING ✅
- lastHeartbeat: timestamp ⏰
- The Heartbeat System
- Every 30–60 seconds
- your device sends a
- heartbeat ping to Netflix 💓
- "I am still watching" ✅
- No heartbeat received? 👇
- Netflix marks session INACTIVE
- Frees up that stream slot ✅
- This is how Netflix knows
- you paused or closed app 🎯
- What Happens on 5th Device
- Device 5 presses PLAY 📱
- Netflix checks DB 👇
- How many ACTIVE streams
- for this account? 🔍
- Finds 4 already streaming 💀
- Plan allows max 4 ❌
- Returns error instantly 👇
- "Too many people watching" 😂
- Playback Token
- Each stream gets a
- Token expires every few mins
- Device must refresh it
- No refresh = stream stops ✅
- Cannot share token between
- devices easily 🔐
- Concurrent Ses

---

<a id="q-1631" name="q-1631"></a>
### Question 1631: Hello Fox, when I started DSI, one of the questions has listed my couple of tips in which language should I...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1864241977968630/)* · [⬆ Top](#top)

**Full Question:** Hello Fox, when I started DSI, one of the questions has listed my couple of tips in which language should I learn DSI?

- Scan the QR code with your phone's camera and enter this code.
- Java, Python, C++ or anyone? I kept restarting, I kept switching, but I learned nothing. So DSI is not language specific.
- In every interview run, no one will ask you to write the code in specific language or in any platform, lead code, GFG or anyone. You can choose your own language, you can write the code and submit it.
- So here is the only rule that matters. If you know any language, use it, do not overthink it. If you do not know any language, pick literally anyone. Java, C++, Python or anyone.
- Start with any language today, the only thing that matters is starting, but here is a bigger question. Do we still need to learn DSI in this AI era? We will discuss this in next video.

---

<a id="q-1632" name="q-1632"></a>
### Question 1632: What is Java Thread Lifecycle Explained ☕, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2176387163312944/)* · [⬆ Top](#top)

- Understanding thread states is the key to mastering multithreading in Java. Learn how threads move, wait, execute, and finish behind the scenes. 🔥
- #Java #Programming #Coding #Developer #Multithreading JavaDeveloper SoftwareEngineering CodeNewbie

---

<a id="q-1633" name="q-1633"></a>
### Question 1633: What is Java Stream API in Real-World Banking, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1147783060979860/)* · [⬆ Top](#top)

- From filtering transactions to fraud detection — see how Streams process data cleanly, efficiently & powerfully. 🚀

---

<a id="q-1634" name="q-1634"></a>
### Question 1634: How do you reduce Consumer Batch Size?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1159300287035200/)* · [⬆ Top](#top)

- Configure max.poll.records to limit the number of messages fetched in each poll. Processing smaller batches reduces the number of objects held in memory at a time.
- Optimize Message Processing:
- Avoid unnecessary object creation, duplicate payload copies, and loading large datasets into memory. Process messages efficiently and release references to processed objects.
- Identify and Fix Memory Leaks:
- Check for unbounded collections, static references, and improperly managed caches. Use Heap Dumps, VisualVM, or Java Flight Recorder (JFR) to identify objects that are consuming excessive memory.
- Tune JVM Heap and Garbage Collection:
- Configure appropriate heap sizes using -Xms and -Xmx. Use G1GC where appropriate and analyze GC logs to identify frequent Full GC events and long garbage collection pauses.
- Control Consumer Concurrency:
- Avoid creating too many consumer threads or worker threads. Excessive concurrency increases memory consumption because each thread maintains its own processing state, buffers, and objects.
- Optimize Kafka Fetch Configuration:
- Tune fetch.max.bytes and max.partition.fetch.bytes to control the amount of data fetched from Kafka. This helps prevent large message batches from consuming excessive heap memory.

---

<a id="q-1635" name="q-1635"></a>
### Question 1635: What is How HashMap Works Internally in Java, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1092159883820834/)* · [⬆ Top](#top)

- Hashing | Collisions | Tree Bins | Resizing
- Master Core Java & crack interviews!

---

<a id="q-1636" name="q-1636"></a>
### Question 1636: Ever wondered what happens behind the scenes when you use put , get , or remove in Java?

> *Source: [Codewithsushant](https://www.facebook.com/reel/28247833858253012/)* · [⬆ Top](#top)

- How HashMap Works Internally in Java 🔥
- Key Concepts Covered:
- Internal data structure (Array + Linked List + Red-Black Tree)
- How put() and get() work step by step
- Hash and index calculation
- Collision handling
- Resizing and rehashing
- Time complexity: O(1) average case and O(log n) in tree-based buckets
- Interview Tip: Understanding HashMap internals is essential for Java developer interviews.

---

<a id="q-1637" name="q-1637"></a>
### Question 1637: Virtual Threads in Java 21 — Concurrency Made Simple — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/27906317205737273/)* · [⬆ Top](#top)

- Virtual Threads are lightweight JVM-managed threads designed to handle thousands or even millions of concurrent I/O-bound tasks with minimal overhead.
- ⚡ Same code. More concurrency. Better scalability.
- 🌐 High-traffic web servers
- 🗄️ Database operations
- 🔗 External API calls
- 📩 Message processing
- 📁 I/O-intensive applications
- Key takeaway: Write simple blocking code and let the JVM handle the concurrency. 💡

---

<a id="q-1638" name="q-1638"></a>
### Question 1638: What is Check JVM Heap & GC Metrics, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2404097753448807/)* · [⬆ Top](#top)

- Monitor heap usage, GC frequency, and old-generation utilization using JVM metrics, Actuator, JVisualVM, JConsole, or Grafana/Prometheus.
- If memory keeps increasing after Full GC, it is a strong indication that objects are still being retained.
- Take a Heap Dump
- Capture a heap dump when memory usage is high using tools such as jmap, JDK Mission Control, or your container's diagnostic mechanism.
- Analyze it with Eclipse MAT and look for objects consuming the most memory and their GC Roots / reference chains.
- Look for Memory Leaks
- Investigate common causes such as:
- Static collections continuously growing
- Unbounded Map/List
- Incorrect caching
- ThreadLocal values not cleared
- Event/listener registrations
- Objects accidentally retained by long-lived services
- For example, a cache without a maximum size or TTL can continuously grow until the JVM struggles with memory.
- Check Database, HTTP & Messaging Resources
- Verify that resources are properly closed. Look for:
- Unclosed DB connections/statements
- Large JDBC result sets
- HTTP response bodies not released
- Kafka consumers/producers accumulating data
- Unbounded message queues
- Use connection-pool metrics and thread dumps to identify abnormal resource usage.
- Analyze Application Logs & Traffic Patterns
- Compare memory growth with request volume, specific APIs, batch jobs, scheduled tasks, and recent deployments.
- If memory increases only after a particular API or job executes, profile that code path and check whether it loads large datasets into memory—for example, fetching millions of database rows into a List.
- Profile the Application & Reproduce the Issue
- Use JFR (Java Flight Recorder), JDK Mission Control, VisualVM, or an APM tool to identify allocation hotspots and long-lived objects.
- Then reproduce the workload in a lower environment, apply the fix, and verify that heap usage stabilizes after GC rather than continuously climbing.

---

<a id="q-1639" name="q-1639"></a>
### Question 1639: How do you monitor JVM memory over time?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1711246583435795/)* · [⬆ Top](#top)

- Use tools such as Spring Boot Actuator, Micrometer, JVisualVM, or Grafana to monitor heap usage, GC activity, and memory trends.
- If memory keeps increasing after garbage collection and does not return to a stable level, it is a strong indication of a leak.
- Analyze Garbage Collection (GC)
- Check GC logs and JVM metrics. If garbage collection is happening frequently but the old-generation memory continues to grow, objects are likely being retained unnecessarily instead of being garbage-collected.
- Take and compare heap dumps
- Capture heap dumps at different points in time using tools such as Eclipse MAT, JProfiler, or VisualVM. Compare the dumps to identify which classes are increasing in number and consuming the most memory.
- Find GC roots and retained objects
- In a heap-dump analyzer, inspect the GC roots and reference chains of suspicious objects.
- This helps identify what is preventing objects from being garbage-collected—for example, a static collection, cache, listener, ThreadLocal, or long-lived Spring bean.
- Check common application-level causes
- Look for unbounded caches, static collections, unclosed resources, excessive session storage, ThreadLocal usage, event listeners, and objects stored in singleton beans.
- For example, adding objects continuously to a static List without removing them can cause a classic memory leak.
- Reproduce and verify the fix
- Run a load test while monitoring memory. After fixing the suspected issue, take another series of heap dumps and verify that object counts stabilize and GC can reclaim memory.
- A successful fix should show stable post-GC heap usage rather than continuous growth.

---

<a id="q-1640" name="q-1640"></a>
### Question 1640: What is Isolation of Applications, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1098326319798204/)* · [⬆ Top](#top)

- Docker runs each Java application inside its own container. This prevents one application from affecting another and keeps their files, processes, and dependencies separate.
- Different Java Versions
- Each application can use a different Java version. For example, one container can run Java 8 while another runs Java 17 or Java 21, without conflicts.
- Dependency Management
- All required Java libraries, frameworks, and system dependencies can be packaged inside the container. This ensures that the application has everything it needs to run consistently.
- Easy Deployment
- A Docker image contains the application and its runtime environment. The same image can be deployed on a developer's machine, testing server, or production server with minimal configuration changes.
- Resource Control
- Docker allows resources such as CPU and memory to be limited for individual containers. This helps prevent one Java application from consuming all the resources of the host machine.
- Scalability and Maintenance
- Containers can be easily started, stopped, removed, or replicated. If more instances of a Java application are required, additional containers can be created quickly.

---

<a id="q-1641" name="q-1641"></a>
### Question 1641: How do you use a multi-stage Docker build?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2902176286841780/)* · [⬆ Top](#top)

- Separate the build environment from the final runtime image. Build the Spring Boot JAR in one stage using Maven/Gradle, then copy only the required JAR into a lightweight JRE image.
- This reduces both build overhead and final image size.
- Leverage Docker layer caching
- Copy files that change less frequently first. For example, copy pom.xml/build.gradle and download dependencies before copying the application source code.
- This allows Docker to reuse the dependency layer when only source files change.
- Cache Maven/Gradle dependencies
- Dependency downloads can take significant time in large Spring Boot projects.
- Use BuildKit cache mounts for directories such as Maven's .m2 or Gradle's .gradle cache so dependencies don't need to be downloaded on every build.
- Use a .dockerignore file
- Exclude unnecessary files such as .git, target, build, IDE files, logs, documentation, and local configuration. A smaller Docker build context means Docker spends less time transferring and processing files.
- Avoid unnecessary work inside the Docker build
- Don't run expensive tests, static analysis, or other CI tasks during every Docker image build unless they're specifically required.
- A common approach is to run tests separately in CI and keep the image build focused on packaging the application.
- Use Spring Boot layered JARs
- Spring Boot supports layered JARs that separate dependencies, the Spring Boot loader, and application code.
- This is particularly useful because application code changes frequently while dependencies usually don't, allowing Docker to reuse dependency layers instead of rebuilding everything.

---

<a id="q-1642" name="q-1642"></a>
### Question 1642: Threads aren't just about running code in parallel—they're the foundation of high-performance applications ...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1083247264081240/)* · [⬆ Top](#top)

**Full Question:** Threads aren't just about running code in parallel—they're the foundation of high-performance applications — How does it work and what are the key takeaways?

- Learn how threads work internally, their lifecycle, context switching, memory sharing, and why multithreading matters in Java.

---

<a id="q-1643" name="q-1643"></a>
### Question 1643: What is Check the Container Memory Limits, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/999331052939421/)* · [⬆ Top](#top)

- First, verify whether the container has a memory limit configured. Even if the host server has plenty of free RAM, the container can only use the memory allocated to it.
- Use commands like docker inspect or kubectl describe pod to check the configured memory limits and determine if the application is hitting them.
- Review JVM Heap Configuration
- Check the JVM options such as -Xms and -Xmx. If the maximum heap size is too small compared to the container's memory limit, the application may run out of heap memory.
- Ensure the JVM is configured to be container-aware and that the heap size is appropriate for the allocated resources.
- Analyze Memory Usage and Garbage Collection (GC)
- Enable GC logging and monitor heap usage using tools like jstat, jcmd, or Java Flight Recorder (JFR).
- If garbage collection runs frequently but memory is not reclaimed, it may indicate excessive object allocation or inefficient memory management.
- Investigate for Memory Leaks
- Capture a heap dump using jmap or jcmd and analyze it with tools such as Eclipse MAT or VisualVM.
- Look for objects that continue growing in memory, large collections, or references preventing garbage collection, which are common signs of a memory leak.
- Monitor Container and Application Metrics
- Use monitoring tools like Prometheus and Grafana or docker stats/kubectl top to compare container memory usage with JVM heap usage.
- This helps identify whether memory is being consumed by the Java heap, native memory, thread stacks, direct buffers, or other non-heap components.
- Check Application Logs and OOM Events
- Review application logs, container logs, and Kubernetes events for OutOfMemoryError or container OOMKilled messages.
- This helps determine whether the JVM itself exhausted heap memory or whether the operating system/container runtime terminated the process because it exceeded the container's memory limit.

---

<a id="q-1644" name="q-1644"></a>
### Question 1644: If you're learning Java multithreading, this is a concept you must know. — Runnable or Callable?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1335405398004927/)* · [⬆ Top](#top)

- Use Runnable when you just need to execute a task.
- Use Callable when you need a result or want to handle checked exceptions.
- Master the basics, write better concurrent code, and ace your interviews! 🚀

---

<a id="q-1645" name="q-1645"></a>
### Question 1645: What is One instance. Infinite possibilities, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/859842123853011/)* · [⬆ Top](#top)

- One class. One instance. Infinite possibilities. 🚀
- Master the Singleton Design Pattern—a must-know concept for every Java developer and coding interview.

---

<a id="q-1646" name="q-1646"></a>
### Question 1646: What is Ever wondered what happens behind SpringApplication.run , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1634516607604702/)* · [⬆ Top](#top)

- From loading configurations to bean creation, auto-configuration, and starting the embedded server—this is the complete Spring Boot startup journey. 🔥
- Mastering these internals will make debugging, optimization, and system design much easier.

---

<a id="q-1647" name="q-1647"></a>
### Question 1647: What is Spring Boot Dependency Injection made simple, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1548830490279838/)* · [⬆ Top](#top)

- Understanding how beans are created & wired internally 🔥

---

<a id="q-1648" name="q-1648"></a>
### Question 1648: From "main " to a fully running application — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2277739086295097/)* · [⬆ Top](#top)

- Spring Boot does a lot more than just
- "SpringApplication.run()" 👨‍💻⚙️
- Understanding the magic behind the scenes = becoming a better developer 🔥

---

<a id="q-1649" name="q-1649"></a>
### Question 1649: Java Streams = Write less, do more — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1494084295603986/)* · [⬆ Top](#top)

- Transform data like a pro using filter(), map(), collect() and build cleaner, smarter Java code.
- Master the Stream API and level up your coding game one pipeline at a time 💻⚡
- Better readability
- Functional programming style
- Powerful data processing

---

<a id="q-1650" name="q-1650"></a>
### Question 1650: Java Virtual Threads = Massive concurrency without the complexity — How does it work and what are the key t...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1354560853209752/)* · [⬆ Top](#top)

**Full Question:** Java Virtual Threads = Massive concurrency without the complexity — How does it work and what are the key takeaways?

- Handle millions of lightweight tasks with simpler, scalable code using Project Loom. ☕⚡

---

<a id="q-1651" name="q-1651"></a>
### Question 1651: MUL NAN SAM SAM RAKHE TIR E JAN JHE RAKHE JODE MURI GHE LADO ROUE VI CHORI BODE SE HORI MUL NAN AYE JAVA......

> *Source: [Codewithsushant](https://www.facebook.com/reel/1496116735632468/)* · [⬆ Top](#top)

**Full Question:** MUL NAN SAM SAM RAKHE TIR E JAN JHE RAKHE JODE MURI GHE LADO ROUE VI CHORI BODE SE HORI MUL NAN AYE JAVA... — How does it work and what are the key takeaways?

- MUL NAN SAM SAM RAKHE TIR E JAN JHE RAKHE JODE MURI GHE LADO ROUE VI CHORI BODE SE HORI MUL NAN AYE JAVA KHAL TIR E KHAE JAVA KHAL TIR E

---

<a id="q-1652" name="q-1652"></a>
### Question 1652: Not all data is created equal—choose wisely ⚖️ — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/3250824518423654/)* · [⬆ Top](#top)

- Primitives = speed ⚡ + simplicity
- Wrappers = flexibility 🔄 + functionality
- Master both, and your Java code goes from basic to professional 💻🔥
- Rule of thumb:
- Keep it primitive unless you need the power of objects.

---

<a id="q-1653" name="q-1653"></a>
### Question 1653: What is Code smarter, not harder, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/979784364515712/)* · [⬆ Top](#top)

- Functional Interfaces in Java = the secret sauce behind clean, powerful lambda expressions.
- One abstract method, endless possibilities.
- ✔️ Write less boilerplate
- ✔️ Improve readability
- ✔️ Think in behavior, not just code.
- From Predicate to Function, these tiny interfaces make a BIG impact.
- Master this → level up your Java game.

---

<a id="q-1654" name="q-1654"></a>
### Question 1654: Level up your coding game with Java 8 features — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1484411669981370/)* · [⬆ Top](#top)

- Cleaner code, better performance, and powerful functional programming tools — this is where modern Java truly begins 💻🔥
- From Lambda Expressions to Streams API, every feature is designed to make your code smarter, shorter, and more efficient.
- If you're not using these yet... you're missing out! 👀

---

<a id="q-1655" name="q-1655"></a>
### Question 1655: But what happens when two keys collide?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1269032378687146/)* · [⬆ Top](#top)

- HashMap in Java isn’t magic... it’s smart engineering 🧠⚙️
- Every key goes through a hash function → lands in a bucket → and stores data efficiently 📦
- That’s where linked lists (and trees in modern Java) step in 🔗🌳
- And when things grow?
- HashMap resizes itself to keep performance fast ⚡
- Master this, and you’re already ahead in DSA & interviews 🚀
- #Java #HashMap #DataStructures #Coding #Programming DSA TechExplained

---

<a id="q-1656" name="q-1656"></a>
### Question 1656: What is Stop NullPointerException like a PRO 🚫💥, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1736761704363783/)* · [⬆ Top](#top)

- Java 8 introduced Optional — a smarter way to handle null values and write clean, readable code 👨‍💻✨
- ✔️ Avoid unexpected crashes
- ✔️ Write safer & expressive code
- ✔️ Handle missing values like a pro
- Don’t check for null... wrap it with Optional!
- Master methods like map(), filter(), orElse(), and orElseThrow() to level up your Java skills 🚀
- Never use get() directly without checking — that’s a trap!
- 💬 Comment “JAVA” if you found this helpful.
- 🔁 Share with your coding friends
- #Java #Java8 #Optional #CodingTips #Programming JavaDeveloper BackendDeveloper LearnJava CodeSmart Developers TechReels JavaTips CleanCode

---

<a id="q-1657" name="q-1657"></a>
### Question 1657: How does Docker solve the 'works on my machine' dependency and environment mismatch problem?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2635929783559413/)* · [⬆ Top](#top)

- tu mne application to wipe kut kare kye banali, but server pe deploy karti hi dependencies, missing build, failed or patni kittane eras ane lage.
- agal tu mne doker ke baare hai pata ho ta to ye problems avoid osak ti ti ti. suppose tu mne spring good application bana hai, tu mare laptop mne Java 21 specific dependencies aur configuration hai.
- aur application perfect li chal rhe ye. but jab same application production server pe deploy hi, Java version different osaktai dependency missing osaktai hai, configuration different osaktai hai.
- jas ke waise application billi niyogi, yeh hi doker kama tha hai. nao kisi bhi application ko doker aise kana hai, actuali bhaat simpel hai.
- tu mne doker file li kna ho da hai, jas mne tu mne define kut kye application ko run karni ke li kuen sa environment chai ye. kya file skope karni aur application kye se run hogi.
- for example, yeh hain baul rhein Java 21 use karoo application ki jar file ko copy karoo aur i se run karoo. abh i s doker file se hain baul doker image billi karti hai.
- using this kamaal doker build, image ko tum application ka blu print samasak teo. abh i s image ko actually run karti ho to uska ek container create ho ta hai.
- so image ho hai blu print hai, container ho hai, our running instance application ka. aur agar tumari application ho hai, multiple services, like backend, database or ready sa hai.
- tu doker compose se tum in sub ko ek saath manage ho run karsak teo. aur aise i waise doker tumari application ho consistent, potable or easier to deploy bhaat hai.
- agar tum doker ko doker ko doker ko doker ko doker me to mein detail medium article bhaat simpel hai.

---

<a id="q-1658" name="q-1658"></a>
### Question 1658: Ever wondered if async code can actually run in parallel?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1592750965964907/)* · [⬆ Top](#top)

- Concurrency, Parallelism & Async sound similar, but they solve very different problems.
- Concurrency → Multiple tasks making progress
- Parallelism → Multiple tasks executing at the same time
- Async → Don’t block while waiting
- And remember:
- Understanding this distinction is super important when you’re designing scalable systems or working with multithreaded applications.
- #SystemDesign #SoftwareEngineering #BackendDevelopment #DistributedSystems #Concurrency Parallelism Async Java Programming Coding TechReels SoftwareDeveloper SystemDesignInterview
- Can Async Code run in parallel?
- If you don't know this concept, then watch this video till the end Because after that you will never confuse your concurrency, parallelism and async Let's take a simple example Imagine a restaurant has a chef And he has three orders Order 8 pizza, order B, salad, order C, pasta Now what does chef do?
- If he works on pizza, then switch to salad, then pasta And then back to pizza This is concurrency Means multiple tasks are in progress But it is not necessary that you are executing the same time Basically A, then B, then C, then A, then B Now imagine a restaurant has two chefs Chef 1 is making pizza, Chef 2 is making salad Now in this case both are working on the same time That's parallelism Means multiple tasks are simultaneously executing Typically multiple CPU cores That's why CPU has a heavy work like image processing, video encoding and metrics calculations These are all benefits from parallelism Now let's say async Chef has put pizza in oven Now can he wait 10 minutes before the oven?
- Yes But async itself does not mean parallel Async code can run on single thread And async code can use multiple threads or cores So async operations can have parallel execution They are different concepts, but it's possible So remember this Concurrency means to manage multiple tasks Parallelism means to execute multiple tasks at the same time Async means to not block the time of waiting And most importantly, concurrency is not parallelism Parallelism is not async and async is not concurrency If you don't have system design or AIK Practical concept is not in simple language So follow us for more such content

---

<a id="q-1659" name="q-1659"></a>
### Question 1659: Python vs Java 27 for Enterprise AI — Why could Java win enterprise AI workloads?

> *Source: [Latentism](https://www.facebook.com/reel/1145526094685421/)* · [⬆ Top](#top)

- but enterprise could be won by Java.
- What Java 27 improves
- Compact object headers on by default (96 → 64 bits), so less memory per object
- G1 garbage collector is now the default everywhere
- Post-quantum hybrid key exchange for TLS 1.3
- Structured concurrency (still preview) for parallel model calls
- What the Spring side adds
- Spring AI 2.0 (GA June 12, 2026), built on Spring Boot 4
- Portable APIs for chat models, vector stores, tool calling, and RAG
- Virtual threads, so slow LLM calls don't exhaust thread pools
- That's the difference:
- Python helps you build the model.
- Java helps you serve AI to real users inside real production systems.
- One note: Java 27 is not an LTS release. If you want long-term support, Java 25 LTS is the safer pick.
- #Java #SpringBoot #SpringAI #AI #BackendDevelopment SoftwareEngineering EngineerBeatsAI

---

<a id="q-1660" name="q-1660"></a>
### Question 1660: Why did Java make 'public static void main' optional, and what does it mean for developers?

> *Source: [Latentism](https://www.facebook.com/reel/27282225158142729/)* · [⬆ Top](#top)

- Java just made its most iconic line of code optional. ☕🤯
- For decades, beginners had to write "public static void main(String[] args)" just to run a simple Java program.
- With Java 25, compact source files and instance "main" methods make it possible to get started with much less boilerplate.
- Beginners can learn Java without unnecessary boilerplate.
- Experienced developers can continue using existing code without rewriting applications.
- Interview candidates still need to understand "static", classes, objects, and the traditional entry point.
- Enterprise applications using Spring Boot and microservices can continue using the traditional structure.
- Java isn't removing the "main" method. It's making the way you start a program more flexible.
- The goal? Make Java easier to learn without sacrificing its power for large-scale applications.
- #Java #Java25 #Programming #SoftwareEngineering #Coding BackendDevelopment SpringBoot Developer TechNews EngineerBeatsAI

---

<a id="q-1661" name="q-1661"></a>
### Question 1661: Will it print 2, 3, or throw an exception?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2907244736327192/)* · [⬆ Top](#top)

- 🐛 Guess the output Java Edition!
- This code looks perfectly fine... until you run it. 👀
- Java programming, Java interview questions, find the bug, guess the output, Java Set, Set.of, Java collections, Java exceptions, coding challenge, SDE interview, software engineer, Java developers

---

<a id="q-1662" name="q-1662"></a>
### Question 1662: Ever wondered what actually happens inside a Java HashMap when you call put ?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2167409217522787/)* · [⬆ Top](#top)

- hashCode() helps find the bucket.
- equals() finds the exact key.
- And when collisions increase, things get even more interesting with linked lists, red-black trees, and resizing.
- Java HashMap, HashMap internals, Java interview, backend engineering, hashCode, equals method, hash collision, red black tree, Java collections, software engineering, coding interview, SDE interview

---

<a id="q-1663" name="q-1663"></a>
### Question 1663: HashMap uses a key’s hashCode to find its bucket. — Can you find the bug?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1603831184648004/)* · [⬆ Top](#top)

- After key.add(3), the hash changes, so map.get(key) looks in a different bucket and returns null.
- Fix: use immutable keys, or store List.copyOf(key).
- [Java, HashMap, Java HashMap, mutable key, Java interview, Java bug, find the bug, coding interview, backend development, software engineering, Java developer, hashCode, equals, DSA, programming challenge, coding challenge, interview question, backend engineer]

---

<a id="q-1664" name="q-1664"></a>
### Question 1664: Did you find the bug before the reveal?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/3115529738643536/)* · [⬆ Top](#top)

- This Java code looks correct, but “User found” never prints. 👀
- == compares object references, not text values.
- if (“Yash”.equals(name))
- Java, Java programming, Java interview, Java strings, string comparison, equals method, reference equality, object equality, Java bug, coding challenge, debugging, programming interview, software developer

---

<a id="q-1665" name="q-1665"></a>
### Question 1665: Which solid principle is this code breaking?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1521178846690486/)* · [⬆ Top](#top)

- If a class needs fake methods, your interface is the problem.
- Small interfaces. Honest contracts. That’s ISP.
- interface segregation principle, ISP principle, SOLID principles, clean code, Java programming, object oriented programming, software design, system design, coding interview
- It is breaking interface aggregation principle, which states that the class should not be forced to implement any method which gate does not require.
- Instead of creating one larger interface, we need to break down this interface into smaller interface for specific amplities.
- And here every animal can eat, but not every animal can fly, but still this interface forces off to implement fly. Can't we keep fly method as MP?
- Then the code is lying, anyone using animal interface will assume that a fly method will work. But if we pass dog, then the fly method will do nothing at the run, and it will crash the code. How would you fix this code?
- Keep common abilities in animal interface and move specific applications to separate interfaces.

---

<a id="q-1666" name="q-1666"></a>
### Question 1666: Then why does replacing one bird with another crash the program?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1323884056624200/)* · [⬆ Top](#top)

- Every bird is a bird... right? 🐧
- That’s exactly what the Liskov Substitution Principle helps you avoid.
- liskov substitution principle, solid principles, solid interview questions, java interview, object oriented programming, oop concepts, java backend, software engineering, system design, low level design, clean code, coding interview, backend development, java tips, design principles, coding best practices, programming concepts, sde interview

---

[⬅ Prev: Page 19](07-java-jvm-spring-boot-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 21 ➡](07-java-jvm-spring-boot-p3.md)
