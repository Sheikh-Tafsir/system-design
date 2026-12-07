<a id="top"></a>
# 7. Java, JVM & Spring Boot (Part 3 of 3)

[⬅ Prev: Page 20](07-java-jvm-spring-boot-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 22 ➡](08-frontend-javascript-typescript-react-next-js.md)

- **Page:** 21 of 33 | **Questions:** `Q1667–Q1686` (20 Q&As)
- **Topic Parts:** [Part 1 (`Q1467–1566`)](07-java-jvm-spring-boot-p1.md) · [Part 2 (`Q1567–1666`)](07-java-jvm-spring-boot-p2.md) · **Part 3 (`Q1667–1686`)**

<details>
<summary><strong>📑 Questions on This Page (Q1667–Q1686)</strong> — click to expand jump links</summary>

1667. [Question 1667: How does the Open-Closed Principle let you add new features without rewriting existing code?](#q-1667)
1668. [Question 1668: Why does adding on single payment method is creating this giant fields block?](#q-1668)
1669. [Question 1669: What is a TOCTOU Time-Of-Check to Time-Of-Use race condition bug and how do you prevent it?](#q-1669)
1670. [Question 1670: How Do Java Stream allMatch , anyMatch , and noneMatch Short-Circuit?](#q-1670)
1671. [Question 1671: How Does Java 21+ SequencedCollection.reversed Work Without Mutating the Original List?](#q-1671)
1672. [Question 1672: How Does Java Pattern Matching for switch Eliminate Manual Casting?](#q-1672)
1673. [Question 1673: Why Use Java Map.getOrDefault Instead of Checking containsKey Manually?](#q-1673)
1674. [Question 1674: Why Does Java Integer == Work for -128..127 but Fail Outside That Range?](#q-1674)
1675. [Question 1675: Why Does a return Inside a Java finally Block Override the try Block's Return Value?](#q-1675)
1676. [Question 1676: What Are 9 Essential Java Libraries Every Backend Developer Should Know?](#q-1676)
1677. [Question 1677: What is the single-ton design pattern?](#q-1677)
1678. [Question 1678: What is Zero Copy in Kafka, and how does it work?](#q-1678)
1679. [Question 1679: What is IBM Hiring, and how does it work?](#q-1679)
1680. [Question 1680: BCI graduate, 5-year-old is the experience of spring boot Can I switch to product based companies in top co...](#q-1680)
1681. [Question 1681: Brother,Why are you like this?](#q-1681)
1682. [Question 1682: 15+ most important LLD interview questions asked in top companies — How does it work and what are the key t...](#q-1682)
1683. [Question 1683: If you want to switch on a Java developer, then there are some questions lists that you ask the interviews ...](#q-1683)
1684. [Question 1684: Don't have kids — What is the encoder?](#q-1684)
1685. [Question 1685: How are your logic and problem solving skills?](#q-1685)
1686. [Question 1686: Because what happens is that in the international level, you do not matter in the interviews, which languag...](#q-1686)

</details>

---

<a id="q-1667" name="q-1667"></a>
### Question 1667: How does the Open-Closed Principle let you add new features without rewriting existing code?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1367962358620483/)* · [⬆ Top](#top)

- That is where the Observer Pattern helps.
- [Observer Pattern, Open Closed Principle, SOLID principles, Java design patterns, Spring Boot events, event-driven architecture, ApplicationEventPublisher, EventListener, software design, clean code, backend development, Java programming, system design, software engineering, loose coupling, extensible code, design pattern tutorial, coding interview]

---

<a id="q-1668" name="q-1668"></a>
### Question 1668: Why does adding on single payment method is creating this giant fields block?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2762006997504988/)* · [⬆ Top](#top)

- One new payment method. One more else-if.
- The Strategy Pattern keeps payment logic separate, cleaner, and safer to extend.
- [strategy pattern, design patterns, backend engineering, clean code, payment system, Java development, software design, SOLID principles, open closed principle, object oriented programming, software architecture, coding interview]
- Because the single classes resetting how every payment method should work, gate, UPI, create, card net banking etc. And everything is hard coded at the same place. Why is that a problem?
- Because every new payment method is forcing you to modify this class. So it becomes harder to maintain harder to test. And it can easily break the existing payment method.
- So how do we avoid changing this code every time? Use strategy pattern here. Create one common interface as payment strategy with pay methods. Now let UPI create a net banking. Have their own implementation.
- But how does app know which strategy to use? We can use factory registry or dependency injection setup to map the correct payment type with the correct payment strategy.
- After that whenever users select any payment method, we only need to call pay method of that particular payment type. And how do you add new payment method? Simply create a new strategy and register it.
- So your old payment logic remains untouched. So it is much easier to test, extensible and much safer.

---

<a id="q-1669" name="q-1669"></a>
### Question 1669: What is a TOCTOU Time-Of-Check to Time-Of-Use race condition bug and how do you prevent it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1011304414706887/)* · [⬆ Top](#top)

- The get check and put action are two separate, non-atomic operations.
- In a multithreaded environment, Thread B can sneak in between Thread A’s check and write, causing both to compute and store the value independently wasting resources and risking data inconsistency.
- [java, multithreading, race condition, concurrency, cache, toctou, thread safety, backend, bug, computeifabsent, hashmap, concurrenthashmap, software engineering, clean code, java developer]

---

<a id="q-1670" name="q-1670"></a>
### Question 1670: How Do Java Stream allMatch , anyMatch , and noneMatch Short-Circuit?

> *Source: [Amigoscode](https://www.facebook.com/reel/1183753587260096/)* · [⬆ Top](#top)

- Prints true. Every element (1, 2, 3) is 0. Also: anyMatch() for at least one and noneMatch() for zero matches. Short-circuits on first failure.

---

<a id="q-1671" name="q-1671"></a>
### Question 1671: How Does Java 21+ SequencedCollection.reversed Work Without Mutating the Original List?

> *Source: [Amigoscode](https://www.facebook.com/reel/1381949160446101/)* · [⬆ Top](#top)

- Prints [3, 2, 1]. The original list is unchanged. Also works on SequencedSet and SequencedMap. No more Collections.reverse() on a copy.

---

<a id="q-1672" name="q-1672"></a>
### Question 1672: How Does Java Pattern Matching for switch Eliminate Manual Casting?

> *Source: [Amigoscode](https://www.facebook.com/reel/3923283227802434/)* · [⬆ Top](#top)

- Prints 4. obj is String so matches case String s and s.length() returns 4. No casting needed. Type patterns replace long instanceof chains.

---

<a id="q-1673" name="q-1673"></a>
### Question 1673: Why Use Java Map.getOrDefault Instead of Checking containsKey Manually?

> *Source: [Amigoscode](https://www.facebook.com/reel/1591047072187874/)* · [⬆ Top](#top)

- Prints 99. getOrDefault() returns the value for key or the default if key is absent. Key “z” doesnt exist so 99 is returned. No more null checks or containsKey() patterns. Clean and expressive API.

---

<a id="q-1674" name="q-1674"></a>
### Question 1674: Why Does Java Integer == Work for -128..127 but Fail Outside That Range?

> *Source: [Amigoscode](https://www.facebook.com/reel/1482241473314191/)* · [⬆ Top](#top)

- Within that range == works because they’re the same cached object. Outside that range, new objects are created and == compares references. Always use .equals() for wrapper types. This is a classic gotcha.

---

<a id="q-1675" name="q-1675"></a>
### Question 1675: Why Does a return Inside a Java finally Block Override the try Block's Return Value?

> *Source: [Amigoscode](https://www.facebook.com/reel/2422402551564531/)* · [⬆ Top](#top)

- This returns 2, not 1. The finally block ALWAYS executes and its return overrides the try block’s return. Never put return statements in finally blocks — it swallows exceptions silently and makes debugging a nightmare.
- Interviewers use this to test your understanding of execution flow.

---

<a id="q-1676" name="q-1676"></a>
### Question 1676: What Are 9 Essential Java Libraries Every Backend Developer Should Know?

> *Source: [Amigoscode](https://www.facebook.com/reel/2198053367193834/)* · [⬆ Top](#top)

- 1. Apache Commons Lang
- 2. Google Guava
- 3. Jackson FasterXML
- 4. Slf4j, Logback
- 5. Hibernate
- 6. Spring Framework
- 7. Spring Boot
- 8. JUnit
- 9. Maven / Gradle

---

<a id="q-1677" name="q-1677"></a>
### Question 1677: What is the single-ton design pattern?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2281980042378809/)* · [⬆ Top](#top)

- Singleton Design Pattern is a creational design pattern that ensures a class has only one instance throughout the application and provides a global access point to it.
- Avoid creating multiple instances unnecessarily.
- Manage shared resources efficiently.
- Provide centralized access to a common object.
- Common use cases:
- Application Configuration Manager
- Cache Manager
- Thread Pool Manager
- Interview Tip: Singleton is commonly implemented using Enum, Bill Pugh (static inner class), or Double-Checked Locking in Java.
- The first design pattern that we are going to read is the single-ton design pattern. Before understanding it, I have to understand that what is the need for it?
- So what are some applications like your thread pool, your caches, loggers, configuration management, or database. There is a need for you to read that your instance should be the same.
- If multiple instances are the same, then it can be some problem. Problems can be that your inconsistent behaviour can be overuse of resources. Your programme will run into issues. What is the problem?
- Now, how should I avoid it? I am sure that I should only have one object in the whole programme. How should I ensure that? The solution of the same problem comes from your single-ton design pattern.
- Single-ton design pattern is a Creational design pattern. That guarantee is that the class has only one instance and provide a global point of access to it.
- As for the requirement, we need a centralized system where we can manage it. That is the single-ton design pattern. There are many ways to implement single-ton. The first way is to start with the lazy initialisation.
- In the lazy initialisation, we have created an instance. Our constructors have marked it private. We have checked the instance variable null. If it is null, it is not created. So create it.
- Next time, if someone calls it, then the instance will be null. The existing object will only be written. We have ensured that no object will be more than one object. So this is the lazy initialisation.
- Because this thread is not safe. Multiple threads can come together and create multiple objects. The next implementation is the thread safe. If multiple threads come, then there will be no issue.
- Because what we have used, we have used synchronised keyword. There is a thread that can come in this block at one time. Every time, whenever there is a function, whenever we call this get instance, then it will lock.
- What will happen with this? Our performance will be slow. Now, the best way to implement single-ton is to double locking algorithm. What we do is that our synchronised keyword is costly. So we have checked it.
- First of all, we check if the instance is null. If the instance is not null, if the instance is not null, then we will talk about synchronising. If the instance is already created, there is no need to lock it.
- We should simply return it. So here we have done synchronising it. So we call it double check. There are instances that are custom null, instances that are custom null. That's why it is called double check.
- If you are preparing for SD2, then you cannot miss this resource. In your interviews, 80% of the time questions will be asked in EC. I have made the LLD resource. If you want a link, then comment in the LLD road.
- You can go to bio.

---

<a id="q-1678" name="q-1678"></a>
### Question 1678: What is Zero Copy in Kafka, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1710080163417911/)* · [⬆ Top](#top)

- 0COPI, c'est normal flow your data is on the disk, you need to send a consumer disk, first of all, copy it on the kernel with kernel OS, buffer once your data is copied on the application layer so that you can send it on the sockets so here it is copying twice on one kernel level or on the application level then you need to send the sockets on the network what do you do to optimize this thing, use 0COPI nothing is very simple here all your logs are loaded on the kernel page on the kernel level here instead of copying to the application you can use directly send file system command and send it on the socket so this is the fact that you were creating an extra copy it was twice the time that it was saved so you have bypassed your JVM for data transfer this is the fact that your copies are low or CPU, higher throughput and what is the point in this, more CPU you are creating an extra copy more memory, blower F it uses the same property so the word unnecessary data copies through the application memory the use of the OAS mechanism commonly associated with send file payload does not need to copy it into the Kafka's broker JVM heap before sending it this is the benefit follow me for such videos we are going to make a lot of videos and if you want to study live, I will study live classes see you in the next video, follow

---

<a id="q-1679" name="q-1679"></a>
### Question 1679: What is IBM Hiring, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1811772176870356/)* · [⬆ Top](#top)

- & do this 5 positions for bank in the 5th hand developer, java developer & security expert hiring is going on if you like the job profile go to this link & send your resume in the job ID in this particular form i will refer all the details to my friends send them if you like the profile then you will refer there is only one or two days of time line share it with you soon people who need the job & comment i will send all the details follow & do this

---

<a id="q-1680" name="q-1680"></a>
### Question 1680: BCI graduate, 5-year-old is the experience of spring boot Can I switch to product based companies in top co...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1495273692396270/)* · [⬆ Top](#top)

**Full Question:** BCI graduate, 5-year-old is the experience of spring boot Can I switch to product based companies in top companies?

- Forget BCI graduate, forget it Your 5-year experience will be successful in ball mart Sales force will be successful in confluent company Value your experience Know that you can do any company All the skills you want to develop, you can do it But your experience is your demand for market

---

<a id="q-1681" name="q-1681"></a>
### Question 1681: Brother,Why are you like this?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/984396840871564/)* · [⬆ Top](#top)

- Why sit around with this heart?
- why are you not so happy Here you are, a engineer who requires solving the problem Why are you not able to say If the background is interested in you, you should build your site so that you can write those notes in your resume this is what I am working on I want to do abours the distributed system All these will need to be filled all through the site I have to show that interest.
- Anyways I am very interested in the backhand. I am Q.A.Y only but the side by side, I have taken the spring boot, I also read some books, I have made all the projects. I have made all the old projects.
- That interest, you have to show. It is not like you are Q.A.Y only and you are worried that I will be here. That is not how it thinks work. You have to show that interest as to you are interested in backhand also.
- Now you can switch to it. You just have to take those initial steps. That's how you can transition your roll from QA to back end of your year.

---

<a id="q-1682" name="q-1682"></a>
### Question 1682: 15+ most important LLD interview questions asked in top companies — How does it work and what are the key t...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1762233424754874/)* · [⬆ Top](#top)

**Full Question:** 15+ most important LLD interview questions asked in top companies — How does it work and what are the key takeaways?

- Core Design Patterns for interviews (Creational, structural, behavioural)
- Structured problem-solving approach: Requirement → Design → Clean Java Code
- OOPs & SOLID principles with real-world application
- How to think, communicate, and approach problems in interviews
- Mock interviews with personalized feedback
- 3 days/week live classes (weekday batches)
- 1-month focused crash course starting 20 April
- Designed for people actively looking for job/switch without waiting
- If you are looking for a job or you are looking for a job, then stop scrolling and listen carefully. Today's biggest problem is the interview call. If you are coming to interview, then you should understand yourself.
- And crack all the rounds and work hard. If you are preparing for software engineers roles, then it is the most important round. Low level design.
- In this, you will get a real-world problem, like the task-dueler notification system, elevator system. You have to code all these problems in a structured way. You have to make the class designs.
- And you have to use design patterns. Then you will be able to clear this round well. If you are struggling in low level design, then I have launched a course, which will be ready in one month.
- From 15 to 20 questions, all design patterns will be covered. You will get mock interviews, most important things, so that you can crack all the rounds in the low level design.
- In this batch, there are only 10 seats left. You can enroll quickly. There is a link in bio. So don't wait. If you want to learn low level design, then you should enroll in the course. You will get a lot of help.
- You can see the testimonials. There are lots of children's placements. To enroll, check the link in bio. And come quickly. It is the last date. See you in the course. Bye-bye. Take care.

---

<a id="q-1683" name="q-1683"></a>
### Question 1683: If you want to switch on a Java developer, then there are some questions lists that you ask the interviews ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/902923082639767/)* · [⬆ Top](#top)

**Full Question:** If you want to switch on a Java developer, then there are some questions lists that you ask the interviews If you have questions, then you won't fail any interview What is the difference between hash and concurrent hash?

- Java important questions
- What is the difference between lazy, valuable, and available? How do you work with garbage collection? What is the difference between rest and soaps? What is the fourth joint pool? What is the complete future?
- What is the solid principles? How do you make custom exceptions? How do you work with a third local? What is the difference between copy and right-arilist and rarilist?
- So there are many important questions about Java, like how do you work with executor service? How do you work with a third pool?
- So there are very interesting questions, if you will practice them, then you will know the answer. So you won't fail any interview of Java. If you want a link to this sheet, then follow and comment on the Java sheet.
- I will send you a link, see you in the next video. Bye-bye, take care.

---

<a id="q-1684" name="q-1684"></a>
### Question 1684: Don't have kids — What is the encoder?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1644136106742587/)* · [⬆ Top](#top)

- Don't have kids
- If you don't know the system design, you will get a lot of chances to get failed in the live stream. I will explain the entire flow of the live stream in 30 seconds. You are watching the live stream on GeoFortStar.
- Our first video captured from the camera is the uncompressed data. It is called live feed. Its resolution is much more. The step to the encoder compresses video. The data is recorded here.
- It will go to the encoder first. The hardware and servers that you convert data into raw, compressed format. H264, H265, compressed format. You can compress the high quality data. Why do we compress it?
- We can send it to the network quickly. After converting it, it sends the ingestion servers. The ingestion servers are the heart star. This is the entry point into the backend. Receive the live stream, validate it.
- After doing all this, it forwards transcoder. What are transcoder? This is the specialized server. Your video stream is converted into multiple qualities. You will see the heart star.
- When you stream live, your quality increases and decreases. As your network gives you data. That is why it converted the file into multiple formats. After converting it into a file, it becomes a file in the database.
- It is called Manifest file. The entire track is filled with 720p chunks. 480p chunks are sent to the origin server. The data is stored. AWS S3 is the example of this. Where are your origin servers?
- Your Mumbai Delhi, Hyderabad, your origin servers. Now, origin servers store live chunks temporarily. The CDNs are stored. What are the users and CDNs? These origin servers are stored with data. Like cloud, front, etc.
- These origin servers are stored with data. The CDN server is stored with batches from the origin. Now, what is the client's request? Getmaster.m3U8. Your file is stored in every 4 seconds.
- This request will be stored with the CDNs. The client uses algorithm. This is also used by adaptive bitrate algorithm. It is used by a protocol. Or by using dynamic adaptive streaming. What happens to this?
- It sees how the client's network is. So, he will decide which bit to show. Which piece to show. So that the client's experience is not bad. That is very, very important. This is the flow I have made.
- I have made a detailed document. You will not be able to see any related livestreams. You can comment and send the entire data. Follow the interesting videos. I will meet you in the next video. Bye.

---

<a id="q-1685" name="q-1685"></a>
### Question 1685: How are your logic and problem solving skills?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/974795971443072/)* · [⬆ Top](#top)

- 🎯 Comment “LANGUAGE” agar tumhe Programming Language Tracker chahiye! 📜🔥
- All the programming languages are available in which you can choose the language that you want. Welcome to video number 1 of the first job series. All the programming languages are Java, Python, C++, JavaScript.
- You can choose the language of the brain. Which language you choose? It's difficult, it's easy, it's easy. I don't understand. So this video is for you. I tell you the logic matter is more than language.
- But you need language. You need logic. You need to be good. You need to be good. So you can choose any language. Now this video is about which language I recommend and why? I will recommend you Java.
- Because you can do it in DSM once. Then you can shift it in backend. So it will be easy. C++ will learn and you will learn it. You can do it in DSM. You can make it in backend.
- I used to work in banking, enterprise, I used to work in good places. I used to work in many places. This is the programming language. Next video we will talk about DSM. How to do DSO master? What are free resources?
- Follow the channel and subscribe. See you in the next video. Bye bye, take care.

---

<a id="q-1686" name="q-1686"></a>
### Question 1686: Because what happens is that in the international level, you do not matter in the interviews, which languag...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/479247837790437/)* · [⬆ Top](#top)

**Full Question:** Because what happens is that in the international level, you do not matter in the interviews, which language is your programming?

- Pehli Job Video Series 🎓🎓🎓
- Video #1 Basics of programming
- Tumhari pehli job 🎓 lagane ke liye jo bhi Free resources and guidance chaiye wo apko milega iss Video Series m.
- Iss video series m sab kuch cover kiya jayega starting from programming language basics to learning core subjects.
- I am a software engineer Working in Product Based Company, I’ve Done my Master’s from IIIT Delhi after giving GATE Exam where I secured AIR-839, I’ve got placed in 2 company in my BTech itself, but due to some personal reason I choose to Do Mtech.
- Come along with me in this Video series by pressing the follow button and sharing the videos to increase the reachability.
- I will assure to give you the best tested resources which I have used personally.
- Thanks for reading you are awesome.
- Links are all in first comment, save the video
- If you are preparing for your first job, then do not miss this thing because it is very important. Programming basics I will tell you in a second that how you can learn a programming language in free.
- There are many languages in the market, but you can choose Python, Java, C++ and so on. How good is the fundamental and logic? So you have to code that logic in one language.
- In the age of the age of theス- 12 I have seen that programming does not matter in my language. It depends immediately on how fast it will depend on the fundamental baht.
- This list will find you for fundamental games, and you can practice all these topics.
- That is mentioned, how to use resources because lots of courses are paid because those who send all the courses, the thing about Ironic is that they are feed to everyone To use this playlist, for unicorn, I added the links to all languages inside the description.
- An important and video lecture, to become a more important documentation You have to add more documentation to the documentation because that will work in the company All these resources will be in my description Comment on basics Link will be in your DM Follow, so that you can miss a single video of this series Bye bye, take care, Namaskhar

---

[⬅ Prev: Page 20](07-java-jvm-spring-boot-p2.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 22 ➡](08-frontend-javascript-typescript-react-next-js.md)
