<a id="top"></a>
# 13. Testing, Observability, Git & Production Engineering (Part 2 of 2)

[⬅ Prev: Page 32](13-testing-observability-git-production-engineering-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md)

- **Page:** 33 of 33 | **Questions:** `Q2564–Q2594` (31 Q&As)
- **Topic Parts:** [Part 1 (`Q2464–2563`)](13-testing-observability-git-production-engineering-p1.md) · **Part 2 (`Q2564–2594`)**

<details>
<summary><strong>📑 Questions on This Page (Q2564–Q2594)</strong> — click to expand jump links</summary>

2564. [Question 2564: How do you implement Independent Deployment with CI/CD Pipelines?](#q-2564)
2565. [Question 2565: How do you use Schema Evolution Backward Compatibility ?](#q-2565)
2566. [Question 2566: What is Active-Active Multi-Region Deployment, and how does it work?](#q-2566)
2567. [Question 2567: What is Check Kubernetes Resource Usage, and how does it work?](#q-2567)
2568. [Question 2568: What is Understand the Impact Quickly, and how does it work?](#q-2568)
2569. [Question 2569: What is Central Entry Point, and how does it work?](#q-2569)
2570. [Question 2570: AI is replacing engineers faster than expected — How does it work and what are the key takeaways?](#q-2570)
2571. [Question 2571: How Do You Identify Memory Leaks in Python?](#q-2571)
2572. [Question 2572: Git becomes clearer when you understand the workflow — How does it work and what are the key takeaways?](#q-2572)
2573. [Question 2573: New to Git? This beginner-friendly guide explains 12 useful Git commands and shows how changes move... — Ho...](#q-2573)
2574. [Question 2574: How to Build AI Agents That Code for Hours?](#q-2574)
2575. [Question 2575: What is Blueprint for AI Gateway in Azure, and how does it work?](#q-2575)
2576. [Question 2576: 15 Essential AI Governance & Trust Concepts — How does it work and what are the key takeaways?](#q-2576)
2577. [Question 2577: GitHub becomes much easier when you understand the basic workflow — How does it work and what are the key t...](#q-2577)
2578. [Question 2578: What is AI roles are expanding fast, and how does it work?](#q-2578)
2579. [Question 2579: FUZZ TESTING — FINDING BUGS BEFORE USERS DO — How does it work and what are the key takeaways?](#q-2579)
2580. [Question 2580: Confused about where your code actually goes in Git?](#q-2580)
2581. [Question 2581: So what are the order of operations?](#q-2581)
2582. [Question 2582: Would you have solved this in an interview?](#q-2582)
2583. [Question 2583: Production down hai, aur aapka solution hai pool size badha dena?](#q-2583)
2584. [Question 2584: Ever wondered how GitHub instantly shows changed files and lines, even in repositories with millions of lin...](#q-2584)
2585. [Question 2585: Java Memory Leak ko kaise debug karoge?](#q-2585)
2586. [Question 2586: retry storm, API retries, exponential backoff, jitter, retry logic, backend engineering, system design, dis...](#q-2586)
2587. [Question 2587: So guys, I wanted to implement a feature for my project So, first I made a high level design And then AI sa...](#q-2587)
2588. [Question 2588: How Companies Ship Code From Concept to Production CI/CD Pipeline ?](#q-2588)
2589. [Question 2589: If a teammate pushed a broken commit right now, would your pipeline catch it before it reached production, ...](#q-2589)
2590. [Question 2590: Which Git Commands Do Senior Developers Use Daily Beyond commit and push?](#q-2590)
2591. [Question 2591: What are the consequences of using design patterns?](#q-2591)
2592. [Question 2592: Problem understanding — can you break down ambiguous requirements?](#q-2592)
2593. [Question 2593: Did you use that to tell us some of the audience?](#q-2593)
2594. [Question 2594: Now let's talk about the solid principles of the day 2 of LLD Interpreteration Before understanding the sol...](#q-2594)

</details>

---

<a id="q-2564" name="q-2564"></a>
### Question 2564: How do you implement Independent Deployment with CI/CD Pipelines?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1203840182809751/)* · [⬆ Top](#top)

- Each microservice should have its own build, test, and deployment pipeline. This ensures that deploying one service does not require redeploying others and reduces the risk of system-wide failures.
- Use Backward-Compatible APIs and Versioning
- Always design APIs to be backward compatible and use versioning (v1, v2, etc.). This allows old and new service versions to coexist during deployments, preventing breaking changes for dependent services.
- Apply Canary or Blue-Green Deployments
- Instead of releasing to all users at once, deploy the new version to a small subset of traffic first. Monitor metrics and logs before gradually increasing traffic.
- If issues occur, rollback can be performed quickly with minimal impact.
- Implement Circuit Breakers and Fallback Mechanisms
- Use patterns like Circuit Breaker (e.g., Resilience4j) to prevent failures in one service from cascading across the ecosystem.
- Fallback responses help maintain system availability even when a dependent service is unavailable.
- Leverage Service Discovery and Load Balancing
- Deploy new instances gradually and register them through service discovery. Load balancers can distribute traffic between old and new versions, ensuring smooth transitions and minimizing downtime.
- Monitor, Log, and Rollback Quickly
- Use centralized monitoring and logging tools such as Prometheus, Grafana, ELK, or Splunk. Track error rates, latency, and resource utilization after deployment.
- If anomalies are detected, perform an immediate rollback to the previous stable version.
- In a microservices ecosystem with 10+ services, the key is isolated deployments, backward compatibility, progressive rollout strategies, fault tolerance, and strong observability.
- These practices ensure that a deployment failure in one service remains isolated and does not impact the entire platform.

---

<a id="q-2565" name="q-2565"></a>
### Question 2565: How do you use Schema Evolution Backward Compatibility ?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1031741939444056/)* · [⬆ Top](#top)

- Maintain message schemas using tools like Apache Avro, Protobuf, or JSON Schema with a Schema Registry.
- New fields should be added as optional with default values so older consumers can still process messages without breaking.
- Design events so:
- New consumers can read old messages (forward compatibility).
- Old consumers can read new messages (backward compatibility). Avoid removing or renaming existing fields abruptly.
- Version Your Events Explicitly
- Include a version number in the event payload or topic metadata (e.g., version: v1, version: v2). Consumers can identify the version and apply the appropriate processing logic, enabling smooth upgrades.
- Use Consumer Feature Toggles and Gradual Rollout
- Deploy new consumers alongside old ones and gradually shift traffic. This allows teams to validate new functionality in production without impacting existing consumers.
- Maintain Multiple Consumer Versions Temporarily
- During migration, support both old and new consumer implementations. Once all consumers successfully adopt the new schema and processing logic, retire the older version safely.
- Perform Extensive Compatibility Testing
- Before deployment, test:
- Old consumer with new messages
- New consumer with old messages
- Mixed-version environments
- This ensures schema changes do not cause serialization, deserialization, or processing failures in production.
- Best Practice: Never make breaking schema changes directly. Use schema evolution, versioning, and gradual consumer upgrades to ensure zero-downtime Kafka deployments and seamless compatibility across consumer versions.

---

<a id="q-2566" name="q-2566"></a>
### Question 2566: What is Active-Active Multi-Region Deployment, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1550359809981469/)* · [⬆ Top](#top)

- Deploy critical banking microservices in multiple geographic regions using an active-active architecture.
- This ensures traffic can be served from any healthy region, reducing downtime and improving disaster recovery capabilities.
- Global Load Balancing and Intelligent Traffic Routing
- Use global load balancers with health checks to automatically route customer requests to the nearest healthy region. In case of a regional outage, traffic is seamlessly redirected without impacting users.
- Multi-Region Data Replication and Consistency Strategy
- Implement synchronous replication for critical transactional data where strong consistency is required, and asynchronous replication for less critical workloads.
- This balances availability, performance, and data integrity.
- Resilient Service Communication
- Incorporate circuit breakers, retries with exponential backoff, timeouts, and service mesh technologies to prevent cascading failures and ensure stable communication between microservices during partial outages.
- Automated Failover and Disaster Recovery
- Design automated failover mechanisms for databases, message brokers, and application services.
- Regularly test disaster recovery procedures to ensure Recovery Time Objective (RTO) and Recovery Point Objective (RPO) requirements are met.
- Comprehensive Monitoring and Observability
- Implement centralized logging, distributed tracing, real-time monitoring, and alerting across all regions. This enables rapid detection, diagnosis, and resolution of issues before they affect customers.
- Result: This architecture ensures continuous banking operations, minimizes downtime, maintains data integrity, and provides a seamless customer experience even during regional failures.

---

<a id="q-2567" name="q-2567"></a>
### Question 2567: What is Check Kubernetes Resource Usage, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1021346183886589/)* · [⬆ Top](#top)

- Start by identifying which pod or container is consuming high CPU and memory. Use commands like kubectl top pods and kubectl top nodes to monitor real-time resource usage.
- This helps confirm whether the issue is isolated to one microservice or affecting the entire cluster.
- Inspect Pod Logs and Application Errors
- Review application logs using kubectl logs <pod-name> to detect exceptions, infinite loops, memory leaks, failed retries, or excessive garbage collection.
- High resource usage is often linked to application-level issues such as unoptimized code or unhandled errors.
- Analyze Resource Limits and Requests
- Verify whether CPU and memory requests/limits are configured properly in the deployment YAML. If limits are too low, the container may throttle or restart frequently.
- If limits are too high, the service may consume unnecessary cluster resources.
- Monitor Container and JVM/Application Metrics
- Use monitoring tools like Prometheus and Grafana to analyze metrics such as CPU spikes, memory growth, thread count, request latency, and garbage collection behavior.
- This helps identify patterns and bottlenecks over time.
- Check Recent Deployments and Traffic Changes
- Investigate whether a new deployment, configuration change, or sudden traffic spike triggered the issue.
- Compare the current version with previous stable releases and review CI/CD deployment history to identify regressions.
- Perform Profiling and Scaling Analysis
- Use profiling tools to inspect CPU-intensive methods, memory allocation, and thread usage inside the application.
- If the service is healthy but overloaded due to traffic, consider enabling Horizontal Pod Autoscaling (HPA) or optimizing database/API calls to reduce resource consumption.

---

<a id="q-2568" name="q-2568"></a>
### Question 2568: What is Understand the Impact Quickly, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1914618619317827/)* · [⬆ Top](#top)

- First, identify what is broken, who is affected, and how severe the issue is. Check alerts, logs, dashboards, and customer reports to understand the business impact and prioritize accordingly.
- Check Recent Changes
- Most production issues happen because of recent deployments, configuration updates, or infrastructure changes. Verify recent releases, commits, feature flags, or database changes to quickly narrow down the root cause.
- Analyze Logs and Monitoring Tools
- Use application logs, server logs, monitoring dashboards, and tracing tools to find errors, latency spikes, failed API calls, or resource bottlenecks. This helps identify exactly where the failure started.
- Reproduce the Issue
- Try to reproduce the problem in staging or a controlled environment using the same inputs and conditions. Reproducing the issue makes debugging faster and helps validate the fix safely.
- Apply a Temporary Fix if Needed
- If the issue is critical, reduce impact immediately by rolling back deployment, restarting services, disabling faulty features, or scaling resources. Stabilizing production is the first priority.
- Find Root Cause and Prevent Recurrence
- After recovery, perform root cause analysis (RCA), document findings, add monitoring/alerts, improve test coverage, and implement preventive measures so the same issue does not happen again.

---

<a id="q-2569" name="q-2569"></a>
### Question 2569: What is Central Entry Point, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1403464501263241/)* · [⬆ Top](#top)

- All client requests first pass through the API Gateway instead of directly accessing microservices. This central layer handles cross-cutting concerns like security, monitoring, and traffic control.
- Authentication and Authorization
- The API Gateway validates user identity before forwarding requests.
- Use JWT or OAuth2 tokens issued by an Authentication Service.
- The gateway verifies the token signature and expiration.
- If valid, the request is forwarded to the required microservice.
- If invalid or missing, the gateway rejects the request with an unauthorized response.
- Rate Limiting
- Limit the number of requests per user, API key, or IP address.
- Use algorithms like Token Bucket or Leaky Bucket.
- Store counters in fast stores such as Redis.
- If the limit is exceeded, the gateway returns a 429 Too Many Requests response.
- Request Routing
- The gateway routes requests to appropriate microservices based on URL path, headers, or request type.
- /users → User Service
- /payments → Payment Service
- This removes the need for clients to know internal service locations.
- Centralized Logging
- Every request and response passing through the gateway is logged.
- Important details include:
- User ID or token
- API endpoint
- Response status
- Processing time
- Logs are sent to centralized systems like ELK Stack or Splunk for monitoring and debugging.
- Monitoring and Observability
- The gateway collects metrics such as request count, error rate, and latency.
- These metrics can be visualized using tools like Prometheus and Grafana to detect production issues early.
- Security Enhancements
- Additional protections can be added at the gateway level:
- IP filtering and blocking
- CORS management
- Input validation and request size limits
- Protection against common attacks like DDoS

---

<a id="q-2570" name="q-2570"></a>
### Question 2570: AI is replacing engineers faster than expected — How does it work and what are the key takeaways?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1198944568675480/)* · [⬆ Top](#top)

- It can already write, debug, and ship code in minutes.
- If your only value is “writing code”...
- you’re replaceable.
- The engineers who stay safe don’t code more.
- They design systems and use AI as leverage.
- That’s exactly what **“Before AI Takes Your Job”** breaks down —
- and helps you become AI-proof in 60 days.
- Or Follow & Comment “E-book” to get the ebook.

---

<a id="q-2571" name="q-2571"></a>
### Question 2571: How Do You Identify Memory Leaks in Python?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1853088349195404/)* · [⬆ Top](#top)

- Memory leaks can be difficult to spot in production. Start by monitoring memory growth, reproduce the workload, then profile allocations and long-lived objects to find what keeps growing.
- Tools such as tracemalloc, memory_profiler and objgraph can help narrow down the cause.
- What tools do you use for memory profiling?

---

<a id="q-2572" name="q-2572"></a>
### Question 2572: Git becomes clearer when you understand the workflow — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1774958740371787/)* · [⬆ Top](#top)

- Changes move from working directory to staging area, then into the local repo, and finally to the remote repo. Commands like add, commit, push, pull, fetch, merge, and diff control each step.

---

<a id="q-2573" name="q-2573"></a>
### Question 2573: New to Git? This beginner-friendly guide explains 12 useful Git commands and shows how changes move... — Ho...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/865440266424719/)* · [⬆ Top](#top)

**Full Question:** New to Git? This beginner-friendly guide explains 12 useful Git commands and shows how changes move... — How does it work and what are the key takeaways?

- New to Git? This beginner-friendly guide explains 12 useful Git commands and shows how changes move between the working tree, staging area, local repository and remote repository.
- Save it for your Git learning journey.

---

<a id="q-2574" name="q-2574"></a>
### Question 2574: How to Build AI Agents That Code for Hours?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/924036544048054/)* · [⬆ Top](#top)

- Long-running coding agents can be powerful, but they can also go wrong if there is no structure around them.
- The problem is not just the model.
- The real challenge is keeping the agent stable, focused, and measurable over time.
- To build reliable coding agents, you need:
- Clear planning
- Strong context management
- Independent evaluation
- Feedback loops
- Specific testable rules
- Temporary scaffolding
- Human oversight where needed
- Production-style validation
- A solo agent may be fast, but speed is not enough.
- Reliable AI systems separate roles:
- Planner defines the goal.
- Builder creates the solution.
- Evaluator checks the result.
- Feedback improves the next step.
- That is how agents move from random code generation to production-ready engineering workflows.
- The future of AI coding is not just “write code faster”.
- It is building agents that can work longer, stay aligned, and produce reliable outputs.

---

<a id="q-2575" name="q-2575"></a>
### Question 2575: What is Blueprint for AI Gateway in Azure, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1518992666044251/)* · [⬆ Top](#top)

- An AI Gateway is the control layer between your applications and AI models.
- Instead of every app calling AI services directly, the gateway helps manage:
- Authentication
- Cost control
- Model access
- Enterprise governance
- In Azure, this can connect services like Azure API Management, Azure OpenAI, Azure Monitor, Event Hub, Key Vault, Entra ID, and private networking.
- The goal is simple:
- make AI usage secure, observable, scalable, and controlled before it reaches production.
- For enterprise AI, the model is only one part of the system.
- The real strength comes from the gateway, monitoring, identity, and governance around it.

---

<a id="q-2576" name="q-2576"></a>
### Question 2576: 15 Essential AI Governance & Trust Concepts — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1742654170210365/)* · [⬆ Top](#top)

- Responsible AI is not only about building powerful models.
- It is about making sure those models are safe, fair, transparent, and properly controlled.
- Strong AI governance includes:
- Policy frameworks
- Accountability
- Risk classification
- Human oversight
- Data governance
- Model transparency
- Bias monitoring
- Security controls
- Auditability
- Explainability
- Compliance alignment
- Drift monitoring
- Incident response
- Access control
- Trust metrics
- These are the foundations that help organisations use AI with confidence.
- Without governance, AI can create hidden risks.
- With governance, AI becomes safer, more reliable, and easier to trust.

---

<a id="q-2577" name="q-2577"></a>
### Question 2577: GitHub becomes much easier when you understand the basic workflow — How does it work and what are the key t...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2226799954734975/)* · [⬆ Top](#top)

**Full Question:** GitHub becomes much easier when you understand the basic workflow — How does it work and what are the key takeaways?

- Git tracks changes locally.
- GitHub helps you store, share, and collaborate on code in the cloud.
- The core flow is simple:
- Make changes
- Push to GitHub
- Create a pull request
- Review and merge
- Key concepts to know:
- Repository = your project folder
- Commit = a saved snapshot of changes
- Branch = a separate line of development
- Pull Request = request to merge changes
- Clone = copy a GitHub repo to your computer
- Fork = copy someone else’s repo to your account
- Once you understand these basics, GitHub feels less confusing and much more useful for real development work.

---

<a id="q-2578" name="q-2578"></a>
### Question 2578: What is AI roles are expanding fast, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1326600926239345/)* · [⬆ Top](#top)

- In 2026, AI careers will not be limited to one job title.
- Some roles focus on building models.
- Some focus on deploying and monitoring AI systems.
- Some focus on safety, ethics, product strategy, and business impact.
- The biggest opportunity is not just learning AI tools.
- It is understanding where you fit in the AI ecosystem.
- Start with one direction.
- Build the right skills.
- Then grow from there.

---

<a id="q-2579" name="q-2579"></a>
### Question 2579: FUZZ TESTING — FINDING BUGS BEFORE USERS DO — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/4148516075459446/)* · [⬆ Top](#top)

- Fuzz testing is a software testing technique where random, malformed, or unexpected inputs are sent to an application or API to uncover crashes, security vulnerabilities, and unhandled edge cases.
- Instead of testing only “valid” inputs, fuzzing pushes systems beyond assumptions — revealing issues that traditional testing often misses.
- Why fuzz testing matters
- Detects crashes and memory leaks
- Exposes security vulnerabilities
- Improves API and system robustness
- Ideal for testing APIs, parsers, compilers, and network services
- If your system can survive bad input, it’s far more likely to survive real users.

---

<a id="q-2580" name="q-2580"></a>
### Question 2580: Confused about where your code actually goes in Git?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1324174416064204/)* · [⬆ Top](#top)

- GIT WORKFLOW — VISUALIZED 🔄
- This quick animation breaks it down step by step 👇
- 🧩 Working Directory → where you write code
- 📦 Staging Area → what you’ve marked for commit
- 🧠 Local Repository (HEAD) → your committed history
- ☁️ Remote Repository → shared source of truth
- Commands you’ll finally remember:
- git add → move changes to staging
- git commit → save a snapshot locally
- git push → send commits to remote
- git pull → fetch + merge from remote
- git diff HEAD → see what changed
- If Git ever felt confusing, watch this once and it clicks 💡
- Save it. Share it. Thank yourself later.

---

<a id="q-2581" name="q-2581"></a>
### Question 2581: So what are the order of operations?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=1264079454777376)* · [⬆ Top](#top)

- 1.(a) Introduction to Reporting and Practical Functions
- Hi everyone. In this video, I will show you how to use parentheses more effectively as well as develop the if function, reference sheets across the whole workbook, and use the V-lookup function.
- Let's get started with parentheses. In this section, I've set up a couple examples of using parentheses in formulas. So over here you see a function.
- I started to hit the function with a little apostrophe, so Excel won't evaluate the function just so that we can see it. As soon as I remove the parentheses, the function will be evaluated.
- But before I do that, I want to teach you how Excel uses parentheses and performs the order of operations.
- First off, we have this acronym which comes from mathematics, and this tells us the order the calculations are done.
- If you place a formula in a cell that has parentheses, exponents, multiplication, division, addition and subtraction, Excel will evaluate it in this order. First, it will evaluate parentheses.
- Then exponents, then multiplication and division together, and then addition and subtraction together.
- If you have multiple parentheses, for example, we'll see an example shortly, but if you have parentheses, and then within the parentheses you have more parentheses, Excel will always perform the parentheses inside first before it evaluates the parentheses on the outside.
- Okay, with this in mind, let's do a couple examples. First off, in this case, we have a very simple arithmetic calculation we want to do. We want to add 5, 6 and 7 and multiply by 8.
- Well, let's see what order Excel will use. First, it will do multiplication because multiplication comes before addition and subtraction. So it will multiply 7 times 6 and get 56. That will be the first thing it does.
- Then what's left is addition. It will add 5, 6, that's 11, and then that will be added to 56. And that's how we get 67. Let's see, in fact, if this is what we get by removing the apostrophe.
- So I click in the cell that I created earlier, and I delete the apostrophe. Now Excel will treat this as a function and evaluate it. In fact, we see I get 67. Perfect. Next, now I use some parentheses.
- Now Excel will first add what's inside these parentheses because parentheses are treated first. So it will add 5, 6 and 7. Okay, so that will give us 18 and then they will multiply 18 by 8, which is 164.
- Let's see if we get this result. Perfect. Next, in cell D5, I use a quite a bit of parentheses, addition and multiplication. So let's see what's going on here. First off, I have parentheses here.
- And then within this parentheses, I have parentheses here. And then within this parentheses, I have parentheses here minus this case. So what Excel will do first is add 5 and 6, 7 and 8, and put those results here.
- Then it will evaluate the next set of parentheses. So it will add, sorry, subtract these two numbers. And then once it's done subtracting these two numbers, it will add 10 and then we're at the last set of parentheses.
- And whatever result we get here will then be multiplied by 11. Okay, let's see this happen. 66.
- So you can go through that slowly and see that what we did was we got 11 minus 15 and then which of course we know is negative 4. We add that to 10, we get 6. And then we multiply that by 11 and we get 66. Perfect.
- So we know now the order of operations as far as arithmetic goes. Remember parentheses within parentheses get evaluated first. Now let's move on to doing some references across multiple sheets in a workbook.
- As you can see, this workbook has four sheets. In the next group, I'm going to be calculating the weighted score of these history class students.
- To do this, I'm going to first use the weights given to me on this sheet, sheet 1. Next, I'm going to use weighting from another sheet. So let's get there. First off, we see test 1 is 25%, test 2 is 25%, test 3 is 50%.
- Exam is 50%. Now, let's calculate the weighted score for Barbara all the way to William equals in parentheses. I'm going to multiply Barbara's first test score by the weight for test 1. I'm going to close parentheses.
- Then I'm going to add that to Barbara's test 2. But first, they should open parentheses, times the weight for test 2.
- And then finally, open parentheses, exam 2, final exam, I should say, times the weight for the final exam. If I hit enter, I'm going to get the weighted score for Barbara.
- However, this is not going to help me if I don't want to repeat it for Jennifer through William. So I should have made absolute references for the weights and left the exam references relative.
- So which were the references for the weights? C11, C12, and C13. Before I hit enter, I can modify my formula to get absolute references there.
- So by clicking in the formula bar, click on the cell C11, click F4 on the keyboard, I get the dollar signs, then do the same for C12 and C13.
- Each time I'm hitting F4 on my keyboard, I'm making those absolute cell references. Now we can hit enter, and we get the weighted score for Barbara to be 4.
- And we can drag this formula down using the bottom right hand corner, auto filling the grades, the weighted scores for the rest of the history class students. Okay, great.
- Next, we're going to get the weighted scores for each of the students using a different set of weights from these ones. These weights come from sheet two.
- Let's go over to sheet two and see these weights before we do this. We click on sheet two and we see that we have weights. In fact, they're the same weights.
- Let's change these weights slightly if we want to see difference results. So let's make exam 1, 30%, exam 2, 30%, and let's be careful. We'll have to reduce the final exam to 40%.
- So I just changed the weights so that we're going to obviously get slightly different numbers.
- Let's go over to sheet one, and let's click here and put the exam score for Barbara, the weighted score for Barbara in this cell.
- So once again, equals, open parentheses, test one score for Barbara, times, this time I'm not using these weights, I'm using the weights from sheet two.
- So the way I can reference a cell from another sheet is by clicking on the sheet. And as you can see, excel already filled out the information for the sheet number. Then clicking on the cell reference.
- And then I'm going to make this an absolute reference for the same reason why I did that for the weights in the previous weighted score. Clicking F4, I close parentheses, and then plus, now we go back to sheet one.
- Exam 2, in fact, we should first start with the parentheses.
- Exam 2 for Barbara, times the weight for test two, which comes from sheet two, F4, close parentheses, plus open parentheses, back to sheet one for her final exam score, times sheet two, the weight for the final exam score, absolute reference by hitting F4, close parentheses, hit enter, and we have a weighted score being 3.8, and we're not surprised that it's slightly different because we changed the weights just so we see different results.
- Now we can drag this formula down for the other students. Perfect. We have the weighted scores using the first weighting scheme and the weighted score using the second weighting scheme.
- The second weighting scheme was interesting because the weights were on another sheet from where we're performing the calculations. So now you know how to reference cells in other sheets in an Excel workbook.
- Okay, you're doing great. Now let's move on to learn more about the if function. If we click over to sheet three, we're going to see a little example that we've set up to learn more about the if function.
- In fact, what we're going to do here is nest if functions within each other. Sometimes that's called nested if functions.
- Okay, let's see what the scenarios about and then we'll see how the if function will be useful for us. So we have the score and then we have a category for each score. So a score between 0 and 29 should give you bad.
- 30 to 79 is okay. 80 to 94 is great and 95 and above is awesome.
- Now we have an example score of 35 and we want to see in which of these categories 35 falls into and then once we know which category it falls into we want to know whether it's bad, okay, great or awesome.
- Okay, obviously we can do this just using our eyeballs and we know that a score of 35 falls into this category which is okay. So we should get the result okay here.
- But however, we want to use Excel's to do this for us because Excel will automate this process and if we had 100 example scores we wouldn't need to do it manually but we can put a formula in which would do it automatically.
- Now let's remember the if function because this is going to be the function that's going to be useful here. Well, the if function has three major parts, a logical test.
- If the test is true we can get Excel to return some result for us and then comma, if the test is false we can get Excel to return something else for us. Okay, now what are some of the tests we can use?
- We can use less than greater than equal to less than or equal to greater than or equal to by the way you would type this like this and greater than or equal to like this.
- Okay, so those are some logical tests that we can use. However, in this case we're going to actually need to use more than one logical test.
- So the way we're going to do this is by nesting except it functions within each other. So we'll start out with an if function.
- We'll have a test and then we'll have a value if true and then if the values false we'll start a new if function and then we'll have another test and then so on and so forth and we'll use as many if functions as we need to get this result in one formula.
- Okay, let's get started. Let's click in the cell where we're going to perform the formula. Let's start by typing equals if open parentheses. The first logical test we're going to do is to see whether C11 is less than 30.
- If C11 is less than 30 that would mean we'd be in the bad category. It's good to start in the order from lowest category to highest. So comma, if this test is true, what do we want Excel to return? Well, bad.
- We can type bad in quotes or we can click on the cell that contains the word bad as well. Come on. What do we want Excel to do if this logical test is false?
- If this test is false we would like Excel to figure out whether it's in this group, this group or this group. So we can't just give it one result. We have to actually get it to do more testing.
- So we start another if function here. So if this test is false we're going to tell Excel to do another if. Now this if is going to have the test. If C11 is less than the maximum of the next group, which is 80.
- If it's less than if it's not less than 30, so it failed this test. And we're going to test if it's less than 80 to see whether it falls into this group.
- Okay, comma, if this is true, okay, comma, if it's false, we're going to test again whether it falls into this group. Now this group is less than 95.
- So we're going to see if C11, sorry, we're going to start with an if open parentheses logical test if C11 is less than 95. If it's if it failed the initial test, it wasn't in this group, it failed the next test.
- It's not in this group. Now we're testing whether it's in this group with this final logical test. comma, if it is in this group, we're going to get the label great.
- comma, if it failed all three of these tests, there's only one place it can be. And that is in the awesome group. So we don't need to do another logical test for the last category. We simply can type 95.
- That was the third test. I clicked somewhere and we lost to the 95. So just to remember, the first test was if it's less than 30, which would fall in this group.
- If that test failed, we test if it's less than 80, which would make it fall into the okay group. Finally, we tested if it's less than 95, which would make it fall into the great group.
- So let's click great if this is true. comma, if it failed all three of those tests, there's only one other place it can be. So value if false will be awesome. If all of these tests fail, it's got to be awesome.
- There's nowhere else it can be. And we're done. Now, before we hit enter, we have quite a few parentheses that we've opened. So we need to manage our parentheses carefully. We've opened one, two, three parentheses.
- So we need to close one, two, three parentheses. And Excel actually helps us a little using some color coding. So as soon as I close a parentheses, you see it gives me some color coding. Close a second parentheses.
- It matches that with the red parentheses. And then a third parentheses, we see I have closed the appropriate number of parentheses. Now I can enter.
- And in fact, we get okay, which is what we expected because 35 falls into the okay group. Perfect. So that's how you can develop the if function by nesting it.
- It can test multiple things in one cell and you can get the result that you're looking for. Okay, great. Now let's move on to the V lookup function.
- In sheet four, I have a little example where we're going to learn how to use a very powerful function in Excel called V lookup. V lookup stands for vertical lookup. And you'll see why in a moment.
- So what do we want to do here first off? Well, if you remember in sheet one, we had a bunch of students and we had their scores.
- Their weighted score as well as another waiting from a second set of weights from sheet two. In sheet four, there's a particular student, William. And we want to know his weighted score.
- Let's say the weighted score using sheet two. So we want to know Williams weighted score. But we want to do this automatically.
- Instead of typing 1.7 in, we want Excel to be able to find William and then when he finds William, go over and give me his weighted score from sheet two. Okay, so the process is we're going to vertically lookup William.
- That's why it's called the V lookup. You see this is vertical. It's going to look for William vertically when it finds William.
- Then we're going to tell Excel, don't give me his name, but give me his score, particularly this column.
- The way you communicate with Excel in a vertical lookup is by first telling it what to look for, then telling it where to look for it and then telling it when I find what I'm looking for, what do you want?
- You give it the column number. So this is column one, two, three, four, five, six. So that's how you would excel Excel to give me this score.
- And then there's a fourth part which says to find an exact match or an approximate match. But now let's actually do this together. Let's go back to sheet four. And in this cell, let's start working the V lookup function.
- So equals V lookup, open parentheses. First argument is what do you want to look up? Well, that's William's name, comma. The next thing you have to give V lookup is where do you want to look up?
- Well, that's on sheet one. And here, we're going to highlight all the way from the names, all the way to the final waiting from sheet two score.
- And down, it's typically a good idea to make this table an absolute reference by clicking F four. This way you lock this table in. This will be useful if we wanted to repeat this formula for a few rows.
- And we wanted to use auto fill, comma. The next thing we have to give it is now that I, when I find William's name, what do you want me to do? Well, I wanted to give me the sixth column. So I would type six.
- And it would know that I'm looking for column six in this table. Of course, number six is relative to the first column that I highlighted in the previous argument.
- And then finally, the last argument, comma, is either false or true. Zero or one is also allowed. False means give me an exact match. True means give me an approximate match.
- Since we're looking up a name like William, we want an exact match. So let's double click this or we could have also typed this close parentheses. And we're done giving Excel what it needs to perform if we look up.
- Let's hit enter. We hit enter. And in fact, it finds William's name and gives us his weighted score using the weights from sheet two. Let's confirm that that's the correct answer. In fact, it is.
- So that's a very powerful function in addition to the if function, the v lookup function. Okay, great. Your scale skills are getting really good. Keep practicing and do exercises to continue getting better in Excel.
- Until next time, goodbye.

---

<a id="q-2582" name="q-2582"></a>
### Question 2582: Would you have solved this in an interview?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1638330701365157/)* · [⬆ Top](#top)

- 1000 wine bottles. 🍷
- Exactly ONE has poison.
- You have just 24 hours to identify it.
- 1000 prisoners would be the obvious approach... but can we do better?
- The trick is to encode the bottle number into a binary pattern of sick/fine prisoners.
- 10 prisoners → 210 = 1024 possible combinations → enough to identify 1000 bottles.
- Comment “PUZZLES” if you want a full series of interview puzzles.
- Pai Managerialia final interview rounds, Puzzles Khafi Bar Pushe Gauta So imagine, King Kipas has 1000 bottles of wine, exactly 1 bottle of wine in Poison 1 Siple, exactly 24 is the effect of Poison and the party is tomorrow So minimum, how many testers should be able to identify King Poison bottle Rukhya Pro is simple, bring 1000 prisoners, bring each bottle of wine But can we do better with this?
- Let's start with small case Only 4 bottles and 2 Prisoner, 1 bottle of 2 or 3 wine Prisoner 2 has bottle of 1 or 3 Now look at the next day Only Prisoner 2 has bottle of 1, Prisoner 1 has bottle of 2 And both have bottle of 3 and no one has bottle of 4 Notice that we can identify 4 bottles of 2 Prisoner Why?
- Because only 2 bottles of 2 Prisoner are available Sick or fine, i.e.
- 0 or 1 2 Prisoner means 2 square equal 4 possible combinations So 10 Prisoner can do 2 to 10, 10 to 4 combinations And we need to identify 1000 bottles So we need 10 in the phone So let's see the actual implementation Take the bottles of 999 to number 9 And take every number to the binary Every binary digit will represent the Prisoner When one bottle of 1 is in the binary, the Prisoner will take a Siple So each Prisoner will roughly test half the bottle The next stage of Prisoner is sick Take care of it, and the fine will be 0 Take 10 bit number, convert it into a decimal And that is the Poison bottle number For example, if the result is 1, 0, 1, 0, 1, 0 So simply convert this binary into a decimal And you will get the Poison bottle number Here's the trick, we are not testing 1000 bottles individually We are encoding information in the Prisoner's sick or fine pattern If this is the end of the interview, then comment below And follow us for more such content

---

<a id="q-2583" name="q-2583"></a>
### Question 2583: Production down hai, aur aapka solution hai pool size badha dena?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1608239707662023/)* · [⬆ Top](#top)

- Connection is not available.”
- Bigger connection pools won’t fix connection leaks. They might just delay the crash.
- In this video, we break down 3 real-world mistakes that can exhaust your HikariCP connection pool:
- JDBC connections that never close
- Slow API calls inside transactions
- Error paths that don’t release resources properly
- Learn how to use try-with-resources, handle async processing with Kafka or RabbitMQ, and monitor active and pending connections before production goes down.
- Remember: Bigger pools don’t fix leaks. Better code does.
- And the crash bus will be a little late in the production. Let's understand. Why? There are 3 database with a team. Each has 10 connections. Total T's. And all the busy. One connection free.
- Deer sources were waiting for more requests in the line. Then they did the leak detection of the Hikari CP. 47 leak warnings. And all the three small things were due. Galdi number 1.
- JDBC connection opened but never closed. Query exception came. And that connection didn't go back. Fix. Try with resources. When you close yourself, every time. Galdi number 2. Transational method in slow API call.
- Here more developers are shocked. Spring, your database connection is kept till date. Until transaction is not committed. So if that API takes 3 seconds. Your connection is only after 3 seconds. Nothing is working. Fix.
- First commit. Then send an event on Kaaf or RAB at the same time. And send the second service to ASSync handle. Galdi number 3. Happy path handled. But error path forgot. Validation failed. Exception locked. Retro.
- And the connection never released. Fix. Try with resources. One is dangerous. But in the same way. All the pools full production down. So what to do? The leak detection threshold. Activate pending connections. Monitor.
- Pending zero super. And remember. Big pool. The leak doesn't fix. Petra code. And follow this production lessons.

---

<a id="q-2584" name="q-2584"></a>
### Question 2584: Ever wondered how GitHub instantly shows changed files and lines, even in repositories with millions of lin...

> *Source: [DietCokeCode](https://www.facebook.com/reel/978703585280669/)* · [⬆ Top](#top)

**Full Question:** Ever wondered how GitHub instantly shows changed files and lines, even in repositories with millions of lines of code?

- The secret isn’t comparing every line again and again it’s Merkle Trees and hashing.
- Instead of checking the entire repository, Git compares hashes, finds the branch where something changed, and drills down only into that part. That’s why Git is so fast, even at massive scale.
- If you’re learning Git or System Design, this is one concept you’ll keep seeing everywhere from Git to blockchains and distributed systems. 🚀
- Imagine your GitHub Repository in millions of lines of code Now you have made a branch, it has some changes and a PR race GitHub shows you almost instantly that these files are changing, these lines are adding and these lines are deleted Now think, if you have 10 million lines of code in your Repository, then what is your GitHub compared to one line of both versions every time?
- No. So how do you know exactly what is the change?
- Here it comes the concept of a Merkel tree But before understanding this, let's understand hashing Hashing, we convert some data into a fixed size value, which we call as hash For example, hello world is A8F3 And if we change only one character, we can change the hash completely And reverse the hash cryptographic and remove the original data It is practically impossible Now imagine, I have two huge data sets Instead of comparing the entire data, I only compare the hash Same hash, same data, different hash, then something has changed But one problem, hash has told me that something has changed But what has changed?
- This Merkel tree solves Let's see our Repository Repository has folders, files and actual content in the folders Now we can use hash to represent every level First of all, the actual file content of hash For example, file A is hash, file B is hash Now in hash, the hash derived from the parent structure hash A plus hash B is our folder hash And multiple folders make a high-level hash of the structure Eventually, we get a root hash that represents the entire structure Suppose you have two versions of the repository The hash A was the same, the hash B was the same If the root hash is the same, then nothing has changed But if the root hash is different, then we don't compare the entire repository In our tree, we do drill down Means, in the same repository, there are five directories One directory is the same, two is the same, three is the same, four is the same But five is the same Now we can find out that this directory is the same We don't need to investigate the rest of the directories Now go to the directory five, there are five files Similarly, file one is the same, two is the same, three is the same, four is the same But the hash of the file was different Now just investigate the file five And eventually, we can get the exact content where it is different Instead of comparing everything, we are doing compare the hash Find the different branch and only investigate that branch So that was mercury in detail, follows for more such content

---

<a id="q-2585" name="q-2585"></a>
### Question 2585: Java Memory Leak ko kaise debug karoge?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2047401445933481/)* · [⬆ Top](#top)

- Interview mein agar poocha jaye ki “Java application baar-baar crash ho rahi hai because of a memory leak how will you debug and fix it?”
- toh heap size increase karna first answer nahi hona chahiye. 😅
- Interview may, if interviewer poojde, your java application bhar bhar crash or hea because of memory leak How will you debug and fix it? So what will you say?
- First of all, i will not say this, i will increase the heap size Because if actual memory leak is, then the size increase will not be solved by the root Just crash the application, it will take some more time So first of all, i will check if it is actually memory leak or not For that, you can see heap uses and GC matrix, which can be seen on graph If you are growing the old and memory of GC, that is a big red flag Now next question, which object is the memory?
- For that i will take the heap dump for the application If the application is on server, then in modern JDKs, you can take heap dump from JCMD using this command This will be saved on the server of the heap dump You can also take heap dump using this command And in production, it is a useful option From this out of memory, we can automatically generate heap dump And save it on specified location Now we have the heap dump, now how will you analyze it?
- So you can analyze it in eclips, mat or visual vm, like tools And if you do not set up locally, then you have heap heroes like online heap dump analyzers Which you can download heap dump and check it But production in heap dump can be sensitive data So company policy and security requirement check it is important Now in analysis, I will see Which object is the most memory-detainting?
- Suppose i see, in hash, i have made 2 million users' objects So now actual investigation starts here I will check that these objects are not collecting garbage There is also an unbounded cache There is also a static collection continuously growing The object is unnecessarily holding Reference chain will trace the GC route and find actual culprit Then I will fix the route, for example, if the unbound cache is unbound Then I will add the TTI or maximize size And finally, I will apply fixed deploy I will reproduce on the same load and verify that the GC is not stable And if you have a system design and AI related Then follow the concept in simple way

---

<a id="q-2586" name="q-2586"></a>
### Question 2586: retry storm, API retries, exponential backoff, jitter, retry logic, backend engineering, system design, dis...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1792222912040089/)* · [⬆ Top](#top)

**Full Question:** retry storm, API retries, exponential backoff, jitter, retry logic, backend engineering, system design, distributed systems, fault tolerance, API reliability, microservices, cascading failures, backend scalability, software engineering, production systems, rate limiting, resilient systems, service overload — Is it always true?

- Retries are supposed to make your backend more reliable. Is it always true?
- 알고 kamu akkar , if you want it, then you'll be satisfied with your rent so with your creation it might be reliable but wedding is not engaged imagine that your service goes to dont好了 from怖uthupan bhai in consulted and reach montjidh and this will be the question that will be met by your production system So your production system won't be depend on the material so your production system is not hydrating you will add natural effects from other categories however you should know how to control it

---

<a id="q-2587" name="q-2587"></a>
### Question 2587: So guys, I wanted to implement a feature for my project So, first I made a high level design And then AI sa...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1519027382703974/)* · [⬆ Top](#top)

**Full Question:** So guys, I wanted to implement a feature for my project So, first I made a high level design And then AI said that they would review it And so, he asked me till now What will you be meeting me?

- How will you handle the counter-ancy? How will you handle the HKS? And this is a production-ready and a pipe-poded app And if you want to know Which skill I used, then check the caption

---

<a id="q-2588" name="q-2588"></a>
### Question 2588: How Companies Ship Code From Concept to Production CI/CD Pipeline ?

> *Source: [ByteByteGo](https://www.facebook.com/reel/1185254879508718/)* · [⬆ Top](#top)

- Let's dive into how companies ship code from concept to production. First, a product owner lays out what needs to be built. Developers get coding, regularly committing to Git to track every change.
- A CI-CD server, like CircleCI takes over to build the code, run unit tests, and perform code quality checks.
- If it passes, QA teams perform additional tests, like regression and performance checks in separate QA environments. After QA gives the green light, the build moves to the User Acceptance Testing (UAT).
- This is the final vetting before it goes live. Successful builds are then rolled out to production, with strategies like feature toggles, canary deployments, and A/B testing for a smooth release.
- Once live, site reliability engineers keep a close eye on performance using monitoring tools, like Prometheus and Datadog. They ensure everything runs without a hitch, ready to tackle any issue on the fly.

---

<a id="q-2589" name="q-2589"></a>
### Question 2589: If a teammate pushed a broken commit right now, would your pipeline catch it before it reached production, ...

> *Source: [Amigoscode](https://www.facebook.com/reel/1049656550897940/)* · [⬆ Top](#top)

**Full Question:** If a teammate pushed a broken commit right now, would your pipeline catch it before it reached production, or would a customer catch it for you?

- Deploying by hand is not careful. It is just slow and risky.
- CI/CD is not a tool you buy. It is a pipeline that builds, tests, and ships your code on every commit, so a human is never the thing standing between a change and production.
- Here is the mental model you should have
- Continuous Integration builds and tests every push automatically
- Problems surface in minutes, not on Friday at 5pm
- A pipeline runs stages in order: build, then test, then deploy
- Any failing stage stops the pipeline before bad code moves forward
- Continuous Delivery ships passing changes to staging then production
- The workflow lives as code in a yaml file next to your project
- Rollback is one revert because every release is small and traceable
- The mistake juniors make is treating deploys as a manual ritual. They build on their laptop, copy files to a server by hand, and hope nothing breaks before the weekend.
- Senior engineers let a pipeline gate every change. They do not ask whether the build passed, they let the pipeline refuse to ship until it does. Green means it goes. Red means it stops. No guessing, no heroics.
- That is the real shift. You stop trusting attention and start trusting automation.

---

<a id="q-2590" name="q-2590"></a>
### Question 2590: Which Git Commands Do Senior Developers Use Daily Beyond commit and push?

> *Source: [Amigoscode](https://www.facebook.com/reel/935252869194376/)* · [⬆ Top](#top)

- Senior developers do not just use git commit and push. They use a set of commands every day that most juniors never learn.
- git rebase for clean history
- git stash to shelve and restore work
- git cherry-pick to grab one commit from another branch
- git bisect to find the breaking commit automatically
- git reflog to recover lost work
- git reset to control staging with precision
- git log —oneline for quick history scans
- git diff —staged to review before committing
- These commands are not optional. They are what make you fast, precise, and reliable. Learn them and use them daily.

---

<a id="q-2591" name="q-2591"></a>
### Question 2591: What are the consequences of using design patterns?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3245499788968977/)* · [⬆ Top](#top)

- Take home Machine coding round
- The focus is not just on making the solution work, but on clean code, OOP/design principles, extensibility, edge cases, testing, and overall code quality.
- Companies use it to evaluate how you approach production-style coding without the pressure of a live interview.
- Today, companies also want you to interact with AI using the AI system design. Recently, one of my students came to the assignment. I had to complete this assignment one day. You can also use any AI tool.
- The assignment was the machine coding round. And the next day, you will get an interview. You will get questions from that. The questions you have asked, you will not be able to solve them.
- If you are using AI, you will not be able to use your brain. Why are they used? Why are they factory design patterns? Why did you use the decorator? Why is the design pattern not used? So, many questions have been asked.
- Why is this wrong? This style is wrong. So, many questions have been asked. Although, they have passed the interview. But, I wanted to warn you all. If you are asking the machine coding round.

---

<a id="q-2592" name="q-2592"></a>
### Question 2592: Problem understanding — can you break down ambiguous requirements?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3828059104001652/)* · [⬆ Top](#top)

- AI-Assisted Interview Round is a newer software engineering interview format where candidates are allowed or expected to use AI coding tools such as ChatGPT, Claude, Cursor, or GitHub Copilot while solving a problem.
- Typically, the interviewer evaluates:
- Prompting AI effectively — can you give useful context and instructions?
- Code review — can you identify bugs or bad assumptions in AI-generated code?
- Debugging — can you fix incorrect AI output?
- Design decisions — can you explain why you chose a particular approach?
- Testing — can you think of edge cases instead of blindly trusting AI?
- Engineering judgment — knowing when to accept, modify, or reject an AI suggestion.
- The key difference is: they are not testing whether AI can write code; they are testing whether you can use AI like a strong software engineer.
- Comment for roadmap

---

<a id="q-2593" name="q-2593"></a>
### Question 2593: Did you use that to tell us some of the audience?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1296538231903076/)* · [⬆ Top](#top)

- She switched from testing to development using the resources shared in the sheet
- new lld batch starting 18th May
- Brother, I recently thought about testing profiles in development because it didn't like testing at all. Yes, I followed the lead code 150, lead code 150 questions.
- That's why most of the questions are made by all the parties. Most of the party-based questions are made. First, you can focus on 150 questions, then you can focus on any other. You will need some more questions.
- System design, we have a separate list for it, which we have listed on the list of our resources. Now, the public has published the resources. HLD and LLD are both resources are also listed down.
- So, Brother, we have made a big sheet for the system design, which is more than 40 questions for LLD and HLD.
- And, Brother, I am an LLD student, so if you are doing an LLD, I am doing an interview, doing an interview and I am scared of you. So, we do live classes.
- We do live classes on weekdays and weekends, so you can join us, of course. And, how do you feed back? How do I teach you? Very good. I was a little scared about the graphs, I was scared about the LLD questions.
- I was scared about the hard-level questions, so after a long time, the low level of the parking lot, the elevator system, everything. So, he has cut down a lot many things in an easier way.
- Brother, that's not the right way. Let's talk about this, you can read the testimonials, you are doing a lot of students. So, join if you are doing a working professional, you are thinking of switching.
- So, Brother, come, let's read the LLD, let's read the live. And, how did we switch on the testing profiles? I have made a detailed roadmap for it. If you want the link, then comment on it.

---

<a id="q-2594" name="q-2594"></a>
### Question 2594: Now let's talk about the solid principles of the day 2 of LLD Interpreteration Before understanding the sol...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1403430244713141/)* · [⬆ Top](#top)

**Full Question:** Now let's talk about the solid principles of the day 2 of LLD Interpreteration Before understanding the solid principles, we have to understand why we are studying solid principles What is the reason?

- DAY2 Solid principles
- If you are in the software industry, then it is very important that you are writing the code You should have some properties like You should maintain the code, should have readability, you should have modified it, you can extend it The code you wrote should be reusable and easy to test If this feature is in your code, then you will be able to manage a better software engineer The first principle that comes in solid principles is the single responsibility principle Single responsibility principle says that no class or module is being made It should have only one reason to change it It should have only one responsibility If I make this particular class, you can see that this class is a user service class There are three things, first is the user data, second is the send email, third is the file data storage So there are three responsibilities in this particular class There are three reasons to change it If you change it in any way, you can also change it in email If you want to follow this, then what we have to do?
- We have to break the third part of the upper class The service will be different, the user repository will be different The user will create it, it will be different The second principle that we will study is the open closed principle Open closed principle says that you have made the module, the functionality You have changed the code once, it has tested it After testing, it has been merged If you change it in that class, then you can change it So there is a possibility that your code can be broken You can have a lot of problems Suppose you have a payment processor, which has the system of payments It is card payment, UPI payment, wallet payment I have to add it on the phone, I have to add it on the paper I have to add the condition here and write it logic This means that I have to modify the same class It can be because of my changes, this is the functionality of the entire class The one we have already tested, it will break We have to test it twice So to save it, the open closed principle is that it reinforces that your class should be open for extension but closed for modification What is the meaning of this?
- You have to make an interface, payment method That interface can implement different different functionalities You can implement it on card payment, UPI payment can implement it You can implement it on paper When you design it in this way, you code it in this way So you have not changed any existing classes If you are simply implementing an interface, you are not changing existing classes I have made a solid resource for LLD If you want to link that solid resource, then you have to comment I will send you a LLD roadmap Follow the following name, if you want to go to the roadmap

---

[⬅ Prev: Page 32](13-testing-observability-git-production-engineering-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md)
