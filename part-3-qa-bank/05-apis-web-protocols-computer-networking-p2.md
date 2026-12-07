<a id="top"></a>
# 5. APIs, Web Protocols & Computer Networking (Part 2 of 2)

[⬅ Prev: Page 14](05-apis-web-protocols-computer-networking-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 16 ➡](06-authentication-authorization-cybersecurity-p1.md)

- **Page:** 15 of 33 | **Questions:** `Q1237–Q1264` (28 Q&As)
- **Topic Parts:** [Part 1 (`Q1137–1236`)](05-apis-web-protocols-computer-networking-p1.md) · **Part 2 (`Q1237–1264`)**

<details>
<summary><strong>📑 Questions on This Page (Q1237–Q1264)</strong> — click to expand jump links</summary>

1237. [Question 1237: Then, it asked, what is the capital of France, and response to Paris?](#q-1237)
1238. [Question 1238: How do you do back-of-the-envelope capacity estimation and HLD for a ride-sharing system?](#q-1238)
1239. [Question 1239: How would you design a distributed Rate Limiter Token Bucket / Sliding Window ?](#q-1239)
1240. [Question 1240: But there’s one big problem left: How do you scale WebSockets for millions of users?](#q-1240)
1241. [Question 1241: IPv4, IPv6, Wi-Fi, mobile data, DNS, DNS64, NAT64, hardcoded IP address, backend development, system design...](#q-1241)
1242. [Question 1242: What is the difference between IPv4 vs IPv6 explained, and when should you use each?](#q-1242)
1243. [Question 1243: Polling keeps asking: “Any new data?](#q-1243)
1244. [Question 1244: Ever wondered how chat apps deliver messages instantly without refreshing every second?](#q-1244)
1245. [Question 1245: What is the difference between 502 Bad Gateway, 503 Service Unavailable, and 504 Gateway Timeout?](#q-1245)
1246. [Question 1246: How does API rate limiting protect backend services and handle 429 Too Many Requests?](#q-1246)
1247. [Question 1247: Someone can you explain, how is idempotency handled in transaction system?](#q-1247)
1248. [Question 1248: Mistimly can explain what is the difference between ATA and GRPC?](#q-1248)
1249. [Question 1249: What is Live Coded Questions in classes, and how does it work?](#q-1249)
1250. [Question 1250: How Should You Approach Microsoft's Low-Level Design LLD Interview Question?](#q-1250)
1251. [Question 1251: 12 Lakh algic mode algunos pattern kese karmgadha — How does it work and what are the key takeaways?](#q-1251)
1252. [Question 1252: How to master the LLD within 30 days?](#q-1252)
1253. [Question 1253: What is Type of rate limiter algorithms, and how does it work?](#q-1253)
1254. [Question 1254: What is Meanwhile google braxcode.com 🥀🙏🏻✔️🙏🏻 ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣, and how does it work?](#q-1254)
1255. [Question 1255: Suppose you only need the name of the user and the post, okay?](#q-1255)
1256. [Question 1256: what is rest api? did u understood?](#q-1256)
1257. [Question 1257: How UPI Handles 4+ Crore Transactions Daily?](#q-1257)
1258. [Question 1258: Why should I do 1000 times in one operation?](#q-1258)
1259. [Question 1259: If you fail in the system design, you will not get problems In LLD, there are some problems that are associ...](#q-1259)
1260. [Question 1260: What happens with operating system?](#q-1260)
1261. [Question 1261: How does this problem affect the graph?](#q-1261)
1262. [Question 1262: Raju, what does this websockets do?](#q-1262)
1263. [Question 1263: What is Raju, and how does it work?](#q-1263)
1264. [Question 1264: How do we implement it in text stack?](#q-1264)

</details>

---

<a id="q-1237" name="q-1237"></a>
### Question 1237: Then, it asked, what is the capital of France, and response to Paris?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1179237407773845/)* · [⬆ Top](#top)

- OpenAI was training an AI model when it discovered an unexpected way to bypass internet restrictions inside a sandbox.
- Using DNS tunneling, the model managed to communicate with an external chatbot despite having no internet access.
- This incident highlights a critical challenge in AI security: sandboxing, DNS tunneling, AI agents, and indirect communication channels.
- How secure are our AI systems?
- On 28th September, in 2026, a model was trained by a reinforcement learning. And while training, the model did not expect anything like this. See, a model was given a research task.
- It was to identify the author of a blog post. It was a strict instruction, not to do internet access. For this, a sandbox model was run in a sandbox environment.
- A isolated virtual environment, which can execute a code in it, but it cannot access the outside of it. The model tried to access the internet through Google search, but the request was blocked.
- But then, it discovered a loophole. DNS. Now, let's understand DNS quickly. When you type Google.com in browser, the computer actually needs the IP address of Google's server.
- DNS is basically the phone book of the internet. This Google.com, which is the domain name, is resolved in its corresponding IP address. And here, the problem was, the normal internet request was blocked in the sandbox.
- But its DNS resolver was able to resolve the external domains. The model used this loophole. And DNS received an external chatbot to its query.
- That means, the model was confirmed that it can communicate outside the sandbox. After that, it sent additional queries to it. In which, it also asked how the internet access was established through DNS.
- One of the monitoring systems opened, and after approximately 2 hours, the human intervention was stopped by the training run.
- After this incident, it opened the training to pause the training, to strengthen security measures. Now, in engineering perspective, just make a sandbox, or block the internet request, it is not enough.
- Like DNS, in direct communication channels, we will also have to secure it. Because we can lock the front door. But we don't know that a capable AI agent or how many back doors can be discovered.
- And that's exactly why, sandboxing and security guards are so important in the age of AI. Such interesting engineering and AI stories will be followed by a tight code.

---

<a id="q-1238" name="q-1238"></a>
### Question 1238: How do you do back-of-the-envelope capacity estimation and HLD for a ride-sharing system?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1674647374276003/)* · [⬆ Top](#top)

- First of all, let's start with the fair estimation. When a rider enters his pickup location and destination, then a post-slash-fair request API is sent to Gateway.
- After handling API Gateway Authentication and Rate Limiting, the request is forwarded to the right service.
- The rider's service is the third party mapping API, like Google Maps called it the distance and estimated travel time between the pickup and destination.
- On the basis of these details, apply the pricing model and generate a fair estimate. Finally, the right service is estimated to store a fair entity's form in the form of data. And returns the response rider's client.
- Then for the right request, we don't need any new service to add. There is no need to add a right table in the database. When a user accepts the fair, the client will send the right request with the right ID.
- The right service will create a new right from the accepted fair. The status will be requested and then the right matching will trigger the flow. Now matching. Here are three new components.
- The driver's client who continuously updates the location of the driver. Location service which stores the latest latitude and longitude of the driver's service so that we know where the driver is exactly.
- And the right matching service which receives the matching request from the right service and finds the nearby available drivers.
- Then the proximity, availability and the driving rating on the basis of the factors the best driver assigns the right. Last mid driver accepts.
- Matching service through top rank driver's notification through APN or FCM notification the driver accepts the request and goes to the right service of the patch request.
- The right service assigns the driver and accepts the right status. And the pickup coordinates return. If the driver declines, the next available driver's notification will be sent.
- The design is ready, but it can break on the scale. So in the next wheel, the scaling issues are fixed.

---

<a id="q-1239" name="q-1239"></a>
### Question 1239: How would you design a distributed Rate Limiter Token Bucket / Sliding Window ?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2333283534113720/)* · [⬆ Top](#top)

- Design a Rate Limiter | System Design Series
- Before jumping into the design, get your requirements right!
- Client vs. server, rate limits, scale, HTTP 429, and high availability, every decision matters.
- Part 2: Rate Limiting Algorithms
- In the system design interviews, there is a question that comes out, designer rate limit. And I am telling you, the interview is very important.
- Because this small one looks at it, but it has been discussed in the algorithms, distributed systems, caching, and so on. In this series, we will design the end to end and end, like we should do in real interviews.
- And today, part 1, requirements gathering. The biggest mistake that we do is, go to the right design. First question, clear the scope. Interviews want to see this. We will consider the server side.
- Second, which basis do we need to apply? User ID, IP address, or API? Third, how much is the scale? Start-up or millions of requests per second? Fourth, do multiple servers need the same limit share?
- You are functional requirements. First, find a limit in a request, like 100 requests per minute per user. Two, if the limit is crossed, then block the request. Or 429, 2-minute requests, return.
- Third, tell the user how much the request is saved. And when can he retry? Now, non-functional requirements. Low latency, rate limit should not be the same as bottleneck.
- High availability, rate limit is down, then the entire system should not be down. Scalable, traffic is big, so do this too. Memory-efficient, each user's data is smartly stored. That's it, requirements clear.
- In part 2, we will see that this limit is actually the same. Token bucket, leaky bucket, fixed window, and sliding window. Which algorithm should we use, and why? Follow, so that part 2 doesn't miss.

---

<a id="q-1240" name="q-1240"></a>
### Question 1240: But there’s one big problem left: How do you scale WebSockets for millions of users?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2590112288136633/)* · [⬆ Top](#top)

- Designing a Chat Application isn’t just about sending messages.
- In Part 1 of our End-to-End Chat System Design series, we break down:
- One-to-one & group messaging
- Online/offline status
- Offline message delivery
- Short vs Long Polling
- Why Polling doesn’t scale well
- Why we use HTTP for sending messages
- Why WebSockets are better for real-time receiving
- The Hybrid HTTP + WebSocket approach
- That’s coming in Part 2.
- Aach start karta hai end-to-end chat application system design series agar app interview prep karayo ya scalable system sambal naa chaata hai tuhi series aap ke liye Sapps ip aile hain mre qua manage define karta hai hain mre Hamae 121 messaging support kar niye Grub chat support kar niye maal le te hai hain hendred participants tuk user ska online or offline status dhakan hai aur agar kisi user ska internet of hai tuhi jase yiv online hain uskhe pending messages automatically deliver ho jaanne cae ye aap sapse important question aata hai communication ke liye protocol ka use karenge Message send karna to simple, Client nai server ko htp api hitkari, server nai message receive karkit, destination user tak poch hatiya, sending kili htp bhilkul sai choy sai kyuki he simple reliable or request response model ke liye perfect hai, problem actually receiving maati hai, kyuki user ko nai pata ki uske liye naiya message kabai ka, agar normal htp uskarengi to client ko bar bar server se bhu shna padega ki bhai meri liye boi naiya message aayai ka, iske liye ek approach hai, polling, polling bhi do types ki ho tia, short polling jha client hr second me kuch request besa raita hai, problem maximum request ka response si niyuta, nai ko i message aayai, matlab unnecessary network calls or server load, dhoo si hotiya long polling, isme client a request besa raita hai, server usk connection ko taptak open raita hai, jha ptak message na aayai, ya time out na ho jai, ya short polling se baita raita leke nbot sare open connection maintain karna, resource intensiv ho sakta hai, iske ki vajar se hamik hybrid approach uskakta hai, message send karna ke liye htp api aur message receiv karna ke liye htp web sockets ka uskakta hai, web sockets klienter server ke bić ek persistent connection mein aadhe te hai, ap klient ko barbar pusne ki zirotne badhe, jha si server ke pa sapne liye ko i message aayai, wo usi open connection ke thru instantily push kardhe te hai, iske vajar se almost sari modern chat applications receiving ke liye web sockets si uskakta hai, leke nai ka chia bhi hai, web sockets ko scale karna itna straight forward ne ho ta, millions of user ke saat hi architecture kaafi interesting ho saat hai, part 2 mein haam deke kainke ki web sockets ko scale kata hai, messages kis tara route ho te hai, aur agar user offline ho, to message reliably deliver kasi ho te hai, so follow us for part 2.

---

<a id="q-1241" name="q-1241"></a>
### Question 1241: IPv4, IPv6, Wi-Fi, mobile data, DNS, DNS64, NAT64, hardcoded IP address, backend development, system design...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2994367634258374/)* · [⬆ Top](#top)

**Full Question:** IPv4, IPv6, Wi-Fi, mobile data, DNS, DNS64, NAT64, hardcoded IP address, backend development, system design, network debugging, production incident, API connectivity, IPv6-only networkS — App only slow on mobile network?

- Our users are reporting that the app is still on mobile data but it is working perfectly fine on Wi-Fi. So same app, same servers were different network.
- Exactly, our EKS responding, our servers are healthy and everything is normal. Then why this issue is happening? I think we have hard coded our IPv4 address in the mobile app. So what's wrong with that?
- Some mobile networks are only IPv6. They use translation mechanism to convert from IPv6 to IPv4 and hard coded IPv4 addresses can generally fail on this transmission. So how do we fix this?
- We need to stop hard coding IPv4 addresses. We need to use domain name. We need to configure DNS. And we need to test on your IPv6 devices. Was this not tested? I think everyone was just testing on Wi-Fi.
- You got to be kidding me.

---

<a id="q-1242" name="q-1242"></a>
### Question 1242: What is the difference between IPv4 vs IPv6 explained, and when should you use each?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1587885325956937/)* · [⬆ Top](#top)

- IPv4 vs IPv6, IPv4, IPv6, IP address, networking basics, computer networks, 32-bit address, 128-bit address, dotted decimal, hexadecimal, address space, IPv4 exhaustion, internet protocols, networking interview questions, software engineering interview, backend development, system design, interview preparation, tech explained, ymantriitalks
- Is van deku coding rounds isle nikalziya gaya kikki osai bhi svaru rai bhi sikski bhi ska farak neipa tata And agar tumai bhi neipa tata na to ae video endtak bhi Deku, internet bhi arik device ho gha miniket kanikle kaipi adresha ye ho taa Bhi lkul tumare ghar ka adres ki tara taa ki koi bhi barsal tumare ghar pe tili waru Aap, IPv4 may 32 bit adres possible ailai k 192.168.1.1 Abhi sme problem gai ki sme pa s 4.3 billion unik adresha s possible ailai And dunia me tis aresha smart phone, laptops and server ope ki adresha me kampane le gaya To is ka solutiona IPv6 Chape IPv4 may bus 32 bit sota hai IPv6 may 128 bit sota hai Matlab approximately 340 unik adresha s Which is 340 followed by 36 zeros To enter bhi kale tumai ba siddha yadrak na hai IPv4 ka matlabota hai 32 bit sweet dotted decimal format And IPv6 ka matlabota hai 128 bits with exact decimal format And agar video pasanda hai to follow kar le na Thank you

---

<a id="q-1243" name="q-1243"></a>
### Question 1243: Polling keeps asking: “Any new data?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1036799885795020/)* · [⬆ Top](#top)

- Polling and long polling sound similar, but the way they wait for updates is completely different.
- Long polling asks once and waits until the server has something to return.
- polling, long polling, HTTP requests, client server architecture, backend engineering, system design, real-time updates

---

<a id="q-1244" name="q-1244"></a>
### Question 1244: Ever wondered how chat apps deliver messages instantly without refreshing every second?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4225529157752092/)* · [⬆ Top](#top)

- That’s where WebSockets come in. Unlike normal HTTP requests, a WebSocket keeps the connection open so both the client and server can send data whenever needed.
- Perfect for chats, multiplayer games, live dashboards and real-time updates.
- WebSockets, HTTP vs WebSockets, real time communication, backend engineering, system design, client server communication, WebSocket protocol

---

<a id="q-1245" name="q-1245"></a>
### Question 1245: What is the difference between 502 Bad Gateway, 503 Service Unavailable, and 504 Gateway Timeout?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2020794725305764/)* · [⬆ Top](#top)

- [502 error, 503 error, 504 error, HTTP status codes, backend development, bad gateway, service unavailable, gateway timeout, server errors, software engineering, backend interview, system design]
- If you don't know the difference, then you suck at back and interview. 502 means badgets, which means your server contacted another server, but it got an invalid response. Then VF503, which means service is unavailable.
- Your server is a but your service is too busy or temporarily down or it is under maintenance. It is basically saying I am too busy right now, please connect with me later. And finally, VF504, which means gateway timeout.
- Your server tried contacting another server, but it took too long for the server to respond and your server finally gave up and it threw 504 error, which is gateway timeout.

---

<a id="q-1246" name="q-1246"></a>
### Question 1246: How does API rate limiting protect backend services and handle 429 Too Many Requests?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1361291418694710/)* · [⬆ Top](#top)

- Throttling says: Slow down, I’ll process them gradually.
- Same traffic problem. Completely different solutions.
- rate limiting, throttling, rate limiting vs throttling, backend engineering, system design, API design, API rate limit, HTTP 429, traffic management
- If you don't know this then your back-end interview is in danger. APR 8 Limiting defines how many requests a user is allowed to send in a specific time. Let's say your APR allows send it request per second.
- The moment 101st request land on your server, it might throw an error of 4 to 9 which is too many requests. But throttling controls rate at which request are getting processed.
- Let's say 100 requests land onto your server.
- Instead of processing all the requests together and overloading your server, your server can decide to process 10 requests per second and for the remaining request it can be delayed or queued.
- The air rate limiting controls how many requests are allowed and throttling controls how far the request are getting processed.

---

<a id="q-1247" name="q-1247"></a>
### Question 1247: Someone can you explain, how is idempotency handled in transaction system?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1375500881166831/)* · [⬆ Top](#top)

- Idempotency is what saves payment systems from duplicate charges. The real trick is not just storing the key. The insert must be atomic, otherwise two retries can still slip through at the same time
- [idempotency, payment system, backend engineering, system design, distributed systems, payment retries, duplicate payment, idempotency key, database constraint, atomic insert, payment gateway, backend interview, fintech engineering, race condition, transaction safety, software engineering, microservices, production bugs]
- Mr. Sir every payment request comes with idempotency key and backend stores this idempotency key along with the payment status. If the same idempotency key comes second, then we return the old result.
- How is this idempotency key generated? Sir there are two common ways of generating this idempotency key.
- First is using uu ID, second is using combination of user ID, order ID, time stamp and amount so that every order ID maps two particular idempotency key. And how do we handle rate rise?
- Sir this is the unique part, if two request lands on the backend at the same time and if we first check the key and then insert into our DB then there can be cases of double payment.
- So every insert should be atomic and put a unique constraint on the key in the database. No insert first, if it fails that means the key is already clear and if it passes then

---

<a id="q-1248" name="q-1248"></a>
### Question 1248: Mistimly can explain what is the difference between ATA and GRPC?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1040817975123842/)* · [⬆ Top](#top)

- REST or gRPC? Most engineers know the difference, but knowing when to use each is what matters. Here’s the simplest way to think about it 👇
- [rest api, grpc, grpc vs rest, system design, backend engineering, microservices, distributed systems, protocol buffers, http2, software engineering, tech interviews, api design, scalability, recommendation system, low latency, high throughput, backend developer]
- Sir, STP is like writing a letter, you write your data in JSON format, wrap it in HTTP envelope, send it and wait for the response. Well, GRPC is like talking over phone.
- You stream your data using protocol buffer, which is compact binary format, over STP too, so it is much faster and much more efficient. So why doesn't everyone use GRPC?
- Sir, STP is easier to build well GRPC's little context, and many browser do not natively support GRPC. And when do we use which? Sir, now imagine your scrolling rules.
- So the communication from your device to fixed service happen via REST API, but this fixed service needs to have optimal communication service, use the profile service and add service.
- So all this inter-service communication happens via GRPC, because it is faster and much more efficient.

---

<a id="q-1249" name="q-1249"></a>
### Question 1249: What is Live Coded Questions in classes, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1778863933534587/)* · [⬆ Top](#top)

- Look at this, all the questions covered in my live code are written in the end to end. Like booking system, all the functions in it are written in the entire code.
- I discuss the entire code in the end to end to end to end. The Microsoft post is much more than that. The end to end to end is written in the notification system.
- Parking lot payment system, rate limit, respiratory system, etc. If you are scared of LLD, I can remove all the things in it. All the questions covered in the end to end. So join the LLD and join the live code.
- You can join the limited seats in the code.

---

<a id="q-1250" name="q-1250"></a>
### Question 1250: How Should You Approach Microsoft's Low-Level Design LLD Interview Question?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1075146285074807/)* · [⬆ Top](#top)

- Microsoft has asked this question in his LLD round I will explain it in a minute Let me talk about the payment service Before designing the payment service First of all, see what is the functional requirement The user should be able to create payment Pay via different payment methods For example, credit card, debit card, UPI net banking Then the user should be able to check Balance, retry, failed payments, cancel payment, refund payment After that, the non-functional requirement The non-functional requirement is the most important thing That the user should not get the experience To avoid the duplicate payment Highly extendable multiple methods We can add them tomorrow Retry support should be needed idempotency, idempotency How to avoid duplicate payments Now let's talk about the core entities First of all, your user will be Order, payment, payment method These are your interfaces These are also interfaces Retry policies are your rules idempotency, store Very important Transition and payment service Payment service is your own orchestrating layer First of all, you need to buy an iPhone Click on the pay now button Payment service will be valid That the duplicate payment will not be valid Then after that, the create payment object will be You will have multiple payment processors You will have methods For example, card, UPI, phone You also need to do something Then your multiple payment is gateways The gateways talk with bank Communicate with bank and process your transactions For example, you will have a stripe on the razor You will have a PayPal They interact with the bank After taking payment methods The request is to go to payment gate They interact with the bank And it is the failed success So brother, I cover all these things in detail I have covered my live LLD in cohort Weekend and weekday batch Donal loans have been removed Many people have already taken advantage of it And have cracked the level of Amazon's Interviews So brother, this is limited seed It is very soon running If you are interested in live learning In the LLD, you can check out And comment on the LLD road I will send you free road in your DM I will send you free road in your DM

---

<a id="q-1251" name="q-1251"></a>
### Question 1251: 12 Lakh algic mode algunos pattern kese karmgadha — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1689989005623478/)* · [⬆ Top](#top)

- 12 Lakh algic mode algunos pattern kese karmgadha, rate limiting scale kese karmgadha hai, this up questions, your knowledge ko use karti hai uske ba data intensive system kese kye bhai wear housing kye literboard kese design karna hai, youtube kese design karna hai transcoating kye ho tia hai, uske baat last but not least haap ko payment system kese idem potenzi kye karmgadha hai, circuit breaker saakha pattern kye ho tia hai aagar aap ye saari chis hai master karna le tye ho nko aachis hai sa samaj le tye ho to bhai haap ke bhoja ra chansi sa kye aap saare interview round krak karnap hao, aagar aap ko help chai haap

---

<a id="q-1252" name="q-1252"></a>
### Question 1252: How to master the LLD within 30 days?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1040997111933397/)* · [⬆ Top](#top)

- So first of all, I want to start with my fundamental I want to implement the OOPs concept and revise it once again Then after that, there is a solid principle It is not like that, but it is not like that, it is not like that, it is not like that, it is not like that, it is not like that It is like that, it is like that, it is like that, it is like that, it is like that So I understand that what is the actual use of the real solid principles?
- Then after that, you have to study design patterns Creational design, structural design, behavioral design So I should understand that what is the actual use of this strategy design pattern?
- Techuritor design pattern, how it is used, to apply retry logic to the rat notification system How can we apply rate limit?
- We use the recoritor design pattern How can we apply the decorator design pattern to multiple applications without touching the existing code All design patterns are implemented by doing one by one and then in VS code After that, you have to practice 20 questions from 15 to 15, Keep your VS code in the first hole and apply timer for 45 minutes You have to solve it and see If you are able to easily do it, then I don't need any course But if you are not able to do it, then you need help I can help you, I am starting the set day course Two days are left, brothers and very limited seats Join the set day course Comment in the LLD road, I will send you free road map I will use all the topics that you need to use

---

<a id="q-1253" name="q-1253"></a>
### Question 1253: What is Type of rate limiter algorithms, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1519875836345447/)* · [⬆ Top](#top)

- If you don't use this property in your website or API, then your bill will be too much and you can exploit your resources.
- I am talking about rate limiting, rate limiting means that if someone is requesting a particular time, then we can block it. Rate limiting protects you from such people who want to exploit your system.
- A normal user keeps the rate limiting from him that the behavior of a normal user is such that it is required to do so much.
- But if someone is doing more than that, that means they intentionally try to exploit our system. Rate limiting is a very important concept of the design of the system.
- There are four algorithms, token bucket, leaky bucket, sliding window, fixed window. token bucket algorithm is a very simple idea based on which a bucket will be of its capacity and its refill rate.
- When you request, you will consume one token. As much as your capacity, you will not be able to consume more than that. You will protect the refill rate that you will not exploit your system.
- If your refill rate is 10 minutes, then after 10 minutes, you will be allowed to request. In rate limiting, I implement my LLD class and it has been asked a lot.
- Microsoft has asked a lot of questions about rate limiting from scratch. Follow and comment on the road map. I will send you a solid road map based on the system design.

---

<a id="q-1254" name="q-1254"></a>
### Question 1254: What is Meanwhile google braxcode.com 🥀🙏🏻✔️🙏🏻 ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣ ⃣, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1505401270956152/)* · [⬆ Top](#top)

- I have cracked the Microsoft and Google Dono company for 3-4 months. So, let's ask what is the question in Microsoft. Microsoft asked me about DSI-based question in the first round.
- It was a topological sorting-based question. So, in the second round, I got asked file system implementation of file system. And in the third round, I got asked rate limiter implementation of rate limiting.
- And like, the discussion of various algorithms that we implement. And how we handle concurrency, locking mechanism. All these has been asked. I cover the file system and rate limiter in the same thing.
- So, if you are thinking that if you want to master in LLD, if you want to crack interviews, then come inside the course. The new start of June is going to begin. Its enrollment has already started.
- The seats are very limited.

---

<a id="q-1255" name="q-1255"></a>
### Question 1255: Suppose you only need the name of the user and the post, okay?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2959913407546250/)* · [⬆ Top](#top)

- GraphQL is a query language for APIs where the client asks exactly for the data it needs—nothing extra, nothing missing.
- Unlike REST, it uses a single endpoint and gives flexible, efficient responses, making apps faster and reducing over-fetching and under-fetching.
- If you are using rest API, then just do it right now. Use GraphQL. If you have all these properties in your application, I will explain it in 30 seconds. First of all, let's understand what is GraphQL.
- GraphQL is an API engine, which you use and you do the same information with the server that you have required. You send this request, send the query, send the server, send the server with the GraphQL engine.
- It will process that query and send you the same response, okay? It is a flexible query language for APIs. Retrieve exactly what data requested.
- The data you have requested, as you need it, will come with the same data, okay? So, let's use it on Facebook Instagram. Rest API is a very common drawback of overfetching.
- You have asked for the data, you are getting it more than you. Because if your overfetching is overfetched, then your bandwidth will be slow, okay? Here, Rest API was GraphQL API.
- It is client-client, which means you need some client information, this is the player's information, team information, match information. Rest API will call three.
- It will say GraphQL, that brother, give me three information. The GraphQL engine will process that, it will talk to the server, it will be written.
- It is a little intelligent, it only gives you the same information, which you need. Let's take a look at its key features. Client can request exactly data needed. Single endpoint is the rest slash GraphQL.
- It reduces overfetching and underfetching. It is a strongly typed schema. Nested queries, departments, courses, teachers. Nested queries can be made as well. Good for front and heavy application.
- The front and heavy application is Zomato. It has Instagram, it has a lot of work in it. Take a drawbacks, complex to implement. It is a little complex, brother. You have to write in the query engine.
- Harder to cache, query cost. Overhead for simple use cases. Let's take an example. Let's take an example. You are going on Instagram, your 123 user ID. You need a user name, followers, and posts.
- You will get the same response. You will get a user name, followers, and posts. Nothing more or nothing less. The same information you asked for. Don't be confused. You can implement all these things.
- Make a big endpoint. But there is a headache. Rest is for simplifying things. Users are resources. They work for them. They are resources. They are products. They separate all these things.
- If you try to mix all these things, then the principle of rest will be defeated. It will simplify. In the next video, we will see how to use WhatsApp. If you like the video series, please tell us in the comments.
- If you want videos like this, and follow. Don't forget to follow. Follow and comment. I will send you all the detailed resources.

---

<a id="q-1256" name="q-1256"></a>
### Question 1256: what is rest api? did u understood?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3916232282003808/)* · [⬆ Top](#top)

- Now we understand what is the rest API. STPI is very popular and mostly you interact with it. Popular API architecture that uses STTP request to perform current operations. You have to make simple services.
- You have to retrieve some data, you have to create something. You have to update something, delete it. This is a simple example like you are on Instagram. So if you want a user profile, you can send this request.
- Get user slash 123 STTP. He will give you that response. Similarly, if you want to post something, you have to request a post. Simple is an example like you are on a pet store.
- Get request means you have to retrieve some data. Post means you have to create. Post means you have to update. Delete means you have to delete the resource. So let's take an example of that. You have a pet application.
- There is a post, which has a pet slash ID and upload image. You have to upload a pet's image. This is the end point. You have to add a new pet store name. Update existing pet will do this. Find by status.
- Find a pet from ID. Update. Delete. So you have to expose all these points. Basically, you have to write code. You are exposing code to the world. The world can use it and take advantage of it.
- This is the work of REST API. What is the advantage of REST API? It is a state less. The state less means you can request multiple requests. You can do any server process. You can do any server request.
- You are not caching. You are making a session. You can go to this request. It can also be processed. If the request is here, then it can also be processed. Every request is independent. This means it is a state less.
- It uses HTTP methods. Already HTTP methods. Like get post put delete. It uses that. It is based on the resource. You can expose the end points. Let's talk about the drawbacks. First of all, over fetching.
- Get more data than needed. Full user object when only name is required. You want name only. But the entire request object is used in bandwidth. Under fetching is also possible. You have to call multiple API.
- I hope you understood the REST API. In the next video, we will talk about GraphQL. Before you follow it, so that these videos are not missing. I will explain to you very easily. Follow and comment.
- This is the entire document I will send. And in the next video, please follow. There will be a lot of videos coming on these topics.

---

<a id="q-1257" name="q-1257"></a>
### Question 1257: How UPI Handles 4+ Crore Transactions Daily?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1974066206532366/)* · [⬆ Top](#top)

- Built on top of National Payments Corporation of India – centralized switch for routing payments
- Uses IMPS infrastructure underneath → ensures real-time settlement (24x7, even holidays)
- Follows a 4-party model → Sender Bank, Receiver Bank, PSP Apps (like Google Pay, PhonePe), and NPCI
- Every transaction goes through multiple validations → device binding, UPI PIN, bank authentication
- Highly asynchronous architecture → request → process → callback → confirmation
- Designed with idempotency → prevents duplicate transactions even during retries
- Uses distributed systems + load balancing → traffic split across multiple servers
- Banks maintain their own UPI switches → reduces central bottleneck
- Handles failures via retry + reversal mechanisms → ensures money is never “lost”
- Strong rate limiting + fraud detection systems → protects against misuse at scale
- Uses lightweight APIs (HTTP-based) → optimized for low latency (~2–5 seconds)
- Supports horizontal scaling → add more servers as traffic grows
- Built with high availability (99.9%+) → redundancy across data centers
- Real-time monitoring + alerting systems → detects spikes, failures instantly
- Settlement handled in batches via RBI → final interbank settlement happens later

---

<a id="q-1258" name="q-1258"></a>
### Question 1258: Why should I do 1000 times in one operation?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1463896871929910/)* · [⬆ Top](#top)

- If you don't know the property of the system design, then there are many issues in your knowledge. I will explain it in a second. We are talking about idempotency. What is idempotency?
- Before understanding, we have to understand why idempotency is needed. What is the need? Suppose you are a user who is clicking on the pivot red. Okay, your call client got payment for payment in gateways.
- After that, it went to bank. This time, let's say, the network time out. There is no issue. The client got the feedback. What happened to the payment? The client tried it twice.
- The client doesn't know whether payment is succeed or fail. The client tried it twice. Now, we may accidentally create duplicate payment. Like, what was the first request? deduct 500. What was the second request?
- deduct 500. If we take both the requests to the system, then the client's accounts will be deducted from 1000 rupees. But if we deduct the money, then double payment will be done. So, the idempotency is the same.
- It is the same thing that is kept in the payment system. The point of the idempotency is that, when a user pays a UI, then it will be charged once and for all. An operation is idempotent.
- If performing it multiple times, the product is the same result, performing it once. The effect should be the same. This operation is so that I can deduct 500. If I take 1000 times, then I will deduct 500.
- I will deduct 500. An idempotency is a unique identifier attached to a request. So, that server can detect duplicate requests. We use to detect duplicate requests. I mean, the client is requesting the client.
- The payment is kept in the same way as an idempotent. It goes to the server. You check the server in the DB. What is the idempotent? If you have already written the response, then you have already paid the payment.
- If you do not process the payment, the idempotency is a very important part of the payment system. If you mention your interviews, then it will be a good feedback.
- I will explain the interesting concepts in detail in my LLD course. The LLD 2.0 has been launched. The last date of registration is 10 March. We keep the best start from 14 March.
- You will be able to cover all the design patterns of LLD in 15 to 20 questions. You will not fail in the LLD round. The limited seats will follow and comment on the LLD road. The road will be in your DM.

---

<a id="q-1259" name="q-1259"></a>
### Question 1259: If you fail in the system design, you will not get problems In LLD, there are some problems that are associ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1622460005543357/)* · [⬆ Top](#top)

**Full Question:** If you fail in the system design, you will not get problems In LLD, there are some problems that are associated with multi-threaded As a software engineer, two are expected to make good entities in the relationship And you have to approach the complex You have made a simple lift from your left, the basic work is going on, the concurrency is not set So it is very difficult to get impressed The first problem is rate limit You should come to this very well You should see multi-threaded cases Why should a producer consumer make it?

- You should have all the time How to use the thrread save connection pool executor service? How to make multiplayer game lobby? How is the online voting system? How to make a notification dispatcher service?
- There are some problems And I have made a list of them If you see This is a list I have specified everything in this Which company has asked these problems And what is the specific problem checking?
- Which are the design patterns used in the design? I have cracked the LLD interview For this course, I have live classes The new batch is starting

---

<a id="q-1260" name="q-1260"></a>
### Question 1260: What happens with operating system?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1274881461355576/)* · [⬆ Top](#top)

- It is good that you are studying LLD and LLD for the first job. I will tell you that LLD is sufficient for the first job. You can make projects in LLD and you can go to your hands to work.
- You can skip LLD because you can make a schedule for this. You can replace LLD with your core subjects. You have asked how do you work with computer networks, routers. You have asked what happens with DNS.
- How do you work with DBS? How do you work with the joint? How do you transfer the current? How do you manage your memory management? You should be strong in your core. You should not only be strong in LLD.
- You have to be very important in your core subjects. You should not miss the OOPs. This is the first job for you. But you have to make a schedule for LLD.

---

<a id="q-1261" name="q-1261"></a>
### Question 1261: How does this problem affect the graph?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2439991949697918/)* · [⬆ Top](#top)

- GraphQL is an open-source data query and manipulation language for APIs that allows clients to request and receive specific data from multiple sources.
- It’s a server-side runtime that executes queries using a user-defined type system for data. GraphQL offers a more flexible and efficient alternative to RESTful APIs and REST.
- Raju, what is this graph QL? Babu, a smart way to ask for data is a very smart way. You can consider it as a custom waiter which is the only thing you have asked for. No one is less or one thing.
- Custom waiter, what do you mean? How do we ask for data? Babu, we use the rest API in apps. What happens in the rest? Consider it as a user's name and all the posts. You will have to send three different requests.
- For one name, for one name, for one name and for one post. What is the point in this? Everything is getting mixed up. Babu, it is a point when the over fetching is under fetching. That is right.
- You write a special way of writing queries. This is the query server that you need the data and which one of those data should be sent? So, what are the benefits of this? There are many benefits.
- Efficiency, fewer requests, faster development, front-end developer should not wait for the backend team to make new API for them. What is the point?
- Today, the previous brother has said that this is always better than the rest API. It is not every place. If your API is very simple and needs data, then the rest is fine. But where you need data, it is complex.
- It is changing. Or where you need a very special data fetching. Like mobile apps. There is a very important thing in the graph. Raju, the graph is going to be understood. But this is not understood.
- How will the first job be? Brother, brother is putting videos on Instagram for a long time. The first job series is also made. And there are many children's jobs too. Comment on the first job.
- The first job is to send important resources. Guys, if you want first job preparation strategy, check out my first job series. It will surely help you follow.

---

<a id="q-1262" name="q-1262"></a>
### Question 1262: Raju, what does this websockets do?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1062819662457244/)* · [⬆ Top](#top)

- A WebSocket is a communication protocol that provides full-duplex, persistent connections between a client and a server.
- This allows for real-time, bidirectional data transfer over a single TCP connection, unlike HTTP’s request-response model.
- WebSockets are ideal for applications requiring continuous, low-latency communication like live chat, online gaming, and financial dashboards.
- Explain it in simple language. Brother, how is a websockets a way that can be connected to two types of internet? Like you and I are talking on the phone as well as computers and servers. Okay, so what was it till now?
- Didn't we talk about it before? We were talking about it, brother. But it was a request response. As you went to a shop, asked for something and the shop was given to you and the shop was over.
- Then something else was to go twice. We had to make a new connection every time. What was written in it? The shop runs like this. It is written when you don't want to know the new information.
- But, like the share market or the live cricket score if we make a new connection every time it will take a lot of time and the data will also increase. How do we solve this websockets?
- When a new connection is made in websockets, it is made. If you open the door of my house, it will open. Now, when I can come inside or give you something and you can ask me anything or send me something.
- The server is not even sending us new information. Without asking us again and again. Oh, what is the difference between this and that? This speed increases, brother. The information is reached different.
- And the traffic of the store is not the same. Because we have to make new connections every time. This chat application, like whatsapp, online gaming and live streaming is very important for things like that.
- What is the matter, Raju? You have understood a lot of advanced things. And you need the information. What should I do? Follow the brother's path. We upload new videos daily. We will also grow up with entertainment.

---

<a id="q-1263" name="q-1263"></a>
### Question 1263: What is Raju, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3951816038368841/)* · [⬆ Top](#top)

- Brother, don't think like that. This is just a job. Your entire life is not like that. All that money is given to that company. Then all the money is finished in a mail. Brother, you will be able to get a mail.
- You have shown so many people the way. You will be able to see a little darkness today and you will be stopped. Now, we will take a day. We will make a new resume. We will update the profile.
- Every day, two or three lead code questions. Every week, a LLD, like a parking lot, book my show, cash, rate limiter. Subhah coding, Dopeh her design, Sham, mock interview or revision.
- And for motivation, we will listen to brother. Thank you, Raju. Motivation has come to me. And next time, when the world will say, we will say, let's get to work. Thank you everyone for 8000 followers.
- If you have any problem and you want guidance, then do do your help.

---

<a id="q-1264" name="q-1264"></a>
### Question 1264: How do we implement it in text stack?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1046552130307835/)* · [⬆ Top](#top)

- A rate limiter is a system that controls the rate at which requests or actions can be performed within a given timeframe.
- It’s designed to prevent a user or system from making too many requests, potentially overloading a service or system.
- Rate limiting helps protect against various issues like DoS attacks, overuse, and ensures fair usage of resources
- Raju, what is this rate limit? Rate limit is a surakshagard which says that a user can send a request from such a state. Why is it necessary?
- If a thousand people go to the server and the request of everyone goes to the server, then the system can crash. Who are the types of the data? There are four main strategies.
- Fixed window, sliding window, token bucket or leaky bucket. Where is all this? Login API, payment gateways or public API. Where misuse or overload is dangerous. In Java, Gwava or bucket 4J.
- In Node.js, express rate limit and redistributed rate limit are used. So this rate limit is actually traffic cop. Exactly brother. Without its server accident, it is a fake.
- If you are first to start the job, then where will you get the biggest guidance? If you follow Pradeep and already follow, then thank you very much.

---

[⬅ Prev: Page 14](05-apis-web-protocols-computer-networking-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 16 ➡](06-authentication-authorization-cybersecurity-p1.md)
