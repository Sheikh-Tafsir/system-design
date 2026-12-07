<a id="top"></a>
# 2. Databases, SQL, NoSQL & Query Optimization (Part 4 of 4)

[⬅ Prev: Page 8](02-databases-sql-nosql-query-optimization-p3.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 10 ➡](03-caching-redis-high-performance-storage-p1.md)

- **Page:** 9 of 33 | **Questions:** `Q781–Q879` (99 Q&As)
- **Topic Parts:** [Part 1 (`Q481–580`)](02-databases-sql-nosql-query-optimization-p1.md) · [Part 2 (`Q581–680`)](02-databases-sql-nosql-query-optimization-p2.md) · [Part 3 (`Q681–780`)](02-databases-sql-nosql-query-optimization-p3.md) · **Part 4 (`Q781–879`)**

<details>
<summary><strong>📑 Questions on This Page (Q781–Q879)</strong> — click to expand jump links</summary>

781. [Question 781: CUBE in SQL creates every subtotal combination automatically — How does it work and what are the key takeaw...](#q-781)
782. [Question 782: What is GROUPING SETS makes SQL summaries cleaner, and how does it work?](#q-782)
783. [Question 783: Percent by group is where window functions become really useful — How does it work and what are the key tak...](#q-783)
784. [Question 784: Window functions make percentage calculations much cleaner — How does it work and what are the key takeaways?](#q-784)
785. [Question 785: Moving averages help you see the trend behind noisy data — How does it work and what are the key takeaways?](#q-785)
786. [Question 786: LAST VALUE looks simple... until the window frame catches you — How does it work and what are the key takea...](#q-786)
787. [Question 787: FIRST VALUE is useful when you want the “top” value repeated beside every row in a group — How does it work...](#q-787)
788. [Question 788: What is NTILE in SQL made simple, and how does it work?](#q-788)
789. [Question 789: What is the difference between RANK vs DENSE RANK in SQL made simple, and when should you use each?](#q-789)
790. [Question 790: What is Recursive CTE in SQL made simple, and how does it work?](#q-790)
791. [Question 791: CTEs make SQL much easier to read when the logic starts getting messy — How does it work and what are the k...](#q-791)
792. [Question 792: CROSS APPLY is perfect when you need a row-by-row lookup in SQL — How does it work and what are the key tak...](#q-792)
793. [Question 793: Dynamic PIVOT is useful when your column values keep changing — How does it work and what are the key takea...](#q-793)
794. [Question 794: PIVOT in SQL — turn rows into columns — How does it work and what are the key takeaways?](#q-794)
795. [Question 795: NULLIF in SQL — avoid divide-by-zero errors cleanly — How does it work and what are the key takeaways?](#q-795)
796. [Question 796: COALESCE in SQL — simple, clean, and very useful — How does it work and what are the key takeaways?](#q-796)
797. [Question 797: Conditional aggregation is one of the most useful SQL patterns for real reporting — How does it work and wh...](#q-797)
798. [Question 798: What is SQL Gotcha You Should Know, and how does it work?](#q-798)
799. [Question 799: What is Most SQL users get this wrong, and how does it work?](#q-799)
800. [Question 800: COUNT ≠ COUNT column 🧮 — 🔹 What’s the difference?](#q-800)
801. [Question 801: Python Output Puzzle 🐍 Dictionary & enumerate — How does it work and what are the key takeaways?](#q-801)
802. [Question 802: D-Functions in Excel – Powerful Database Functions! — ✨ Why Use D-Functions?](#q-802)
803. [Question 803: SQL JOINs, explained visually Same 2 tables, different JOIN → different rows — How does it work and what ar...](#q-803)
804. [Question 804: One AWESOME spreadsheet function is called IMPORTHTML — How does it work and what are the key takeaways?](#q-804)
805. [Question 805: What is Cache Penetration querying non-existent IDs and how do Bloom Filters prevent it?](#q-805)
806. [Question 806: What happens when a celebrity with 100M followers posts?](#q-806)
807. [Question 807: How do ride-sharing apps handle massive traffic spikes and surge pricing e.g., New Year's Eve ?](#q-807)
808. [Question 808: Imagine Karo a cried sharing platform at around 1 crore drivers and her driver her 5 second may be your loc...](#q-808)
809. [Question 809: How does Google Maps find a petrol pump near you in milliseconds?](#q-809)
810. [Question 810: Manage Shop , where only one car is a cutting chair and waiting room has limited chairs Now if a shop has n...](#q-810)
811. [Question 811: How does BookMyShow handle flash-sale seat locking without double-booking?](#q-811)
812. [Question 812: You have a table with 1 million+ records, and a new record is inserted every 10 seconds. How would you add ...](#q-812)
813. [Question 813: What is the Dining Philosophers Problem and how does it apply to real-world concurrency?](#q-813)
814. [Question 814: And the most interesting thing about this question Is that only after understanding this example You can un...](#q-814)
815. [Question 815: What happens when Kafka receives an event, but the producer loses the acknowledgement?](#q-815)
816. [Question 816: Ever wondered how a simple findAll can trigger 101 database queries?](#q-816)
817. [Question 817: Can a data structure tell you that a record is definitely NOT in your database without actually querying th...](#q-817)
818. [Question 818: How do you know if an API is actually fast?](#q-818)
819. [Question 819: How should you recover from an accidental production SQL DELETE without overwriting newer writes?](#q-819)
820. [Question 820: What are the core System Design fundamentals every backend engineer should learn?](#q-820)
821. [Question 821: Chamanever API is slow, how will you invest in it?](#q-821)
822. [Question 822: Is this like a system design interview or a fantasy round?](#q-822)
823. [Question 823: One ₹500 order. Three items. SQL says ₹1,500. 🥲 — Did you catch it?](#q-823)
824. [Question 824: The Round Robin logic looks correct, but currentIndex is shared between multiple threads. — Did you find th...](#q-824)
825. [Question 825: Two transactions. Two locks. Neither can move. 🔒 — The simplest prevention?](#q-825)
826. [Question 826: What if one server says I am then and other server fails?](#q-826)
827. [Question 827: What happens when an async function in JavaScript/Node.js misses error handling or await?](#q-827)
828. [Question 828: How do you prevent race conditions when two users book the last seat simultaneously?](#q-828)
829. [Question 829: How do apps find restaurants within 100m without scanning the whole city?](#q-829)
830. [Question 830: How do optimistic/pessimistic locks prevent double-booking when two users click Book at the same time?](#q-830)
831. [Question 831: What happens when database replicas have different values?](#q-831)
832. [Question 832: 70 mobile logins + 50 web logins should equal 120. — So why does SQL return only 85?](#q-832)
833. [Question 833: Calling a transactional method from the same class bypasses the Spring proxy — Can you find bug in this code?](#q-833)
834. [Question 834: How do B-Tree database indexes work internally to speed up queries?](#q-834)
835. [Question 835: Offset Pagination vs Cursor Pagination — How do they compare at scale?](#q-835)
836. [Question 836: SQL, query, injection, developer, dev, startup, hacking — This query looks simple, right?](#q-836)
837. [Question 837: What is the CAP Theorem and how do you choose between CP and AP systems?](#q-837)
838. [Question 838: Chairman, what is SQL amplification problem?](#q-838)
839. [Question 839: Why can putting a filter on the right table in WHERE turn a LEFT JOIN into an INNER JOIN?](#q-839)
840. [Question 840: Why select start considered as bad practice?](#q-840)
841. [Question 841: Why can subtle SQL filtering or NULL logic produce unexpected query results?](#q-841)
842. [Question 842: Chairman, can you find bug in this ethical query?](#q-842)
843. [Question 843: Your database is not always slow. Sometimes your query is just searching without an index. — So what does i...](#q-843)
844. [Question 844: Why does comparing with NULL = NULL instead of IS NULL in SQL return zero rows?](#q-844)
845. [Question 845: How do you identify and fix N+1 or slow-query database bottlenecks?](#q-845)
846. [Question 846: What is the difference between COUNT , COUNT column , and COUNT DISTINCT in SQL?](#q-846)
847. [Question 847: What is N+1 query problem and how do you fix it?](#q-847)
848. [Question 848: Which one would you choose for booking the last seat on a flight?](#q-848)
849. [Question 849: Have you ever felt stuck at the junior level, wondering what actually separates a junior developer from a s...](#q-849)
850. [Question 850: Why Can't AI Replace System-Level Debugging for Slow Database Architecture?](#q-850)
851. [Question 851: Why Use Keyset/Cursor Pagination Instead of OFFSET for Deep Pages?](#q-851)
852. [Question 852: How Do You Prevent Disasters When Running SQL UPDATE Without a WHERE Clause?](#q-852)
853. [Question 853: Why Must SQL Check NULL Values With IS NULL Instead of = or !=?](#q-853)
854. [Question 854: CDC Change Data Capture is a technique used to capture database changes INSERT — How does it work and what ...](#q-854)
855. [Question 855: And if the leader crashes, Who will become a new leader?](#q-855)
856. [Question 856: But what if you're getting thousands of requests per second?](#q-856)
857. [Question 857: Interviewer's favourite question, CDC, Change Data Capture What's the problem of Fundamental?](#q-857)
858. [Question 858: How do you solve the outbox design pattern?](#q-858)
859. [Question 859: hayagar thumare micro service ke fundamental v kye hai to thumare har jaga yushu ho gha sistan design to......](#q-859)
860. [Question 860: datea-based Shardeng & Partitioning interviewee question is very fundamental if you don't find out or do no...](#q-860)
861. [Question 861: First of all, let's understand, what is the number of cases?](#q-861)
862. [Question 862: Consumer Rebalancing : — Rebalancing, why is it important?](#q-862)
863. [Question 863: Partitioning and sharding difference is not known to many people Let me explain it in a minute Partitioning...](#q-863)
864. [Question 864: What is Hands-on Exercises in the HLD Cohort, and how does it work?](#q-864)
865. [Question 865: What is check bio for details, and how does it work?](#q-865)
866. [Question 866: Live Demo of database sharding — Like why some concept is used?](#q-866)
867. [Question 867: Thundering Herd is a system design problem where many requests/processes simultaneously try to access the.....](#q-867)
868. [Question 868: 1,000 people are trying to book a seat in the same second What will be done in this situation in database?](#q-868)
869. [Question 869: The connection is down here, what will we do in servers?](#q-869)
870. [Question 870: What is the system where eventual consistency is important?](#q-870)
871. [Question 871: How will you handle the conference?](#q-871)
872. [Question 872: How to beat 99% of cyber job applicants — What is availability?](#q-872)
873. [Question 873: Double booking problem in the design of the system is very important and it asks you in the interview I wil...](#q-873)
874. [Question 874: It is tightly coupled with MySQL database class What is the purpose of tight coupling?](#q-874)
875. [Question 875: What is the gap in the system design?](#q-875)
876. [Question 876: What happens to single-tone design pattern?](#q-876)
877. [Question 877: What is the point of tight coupling?](#q-877)
878. [Question 878: And Raju, who are the questions in the interview?](#q-878)
879. [Question 879: So this is the answer to the user's microsecond?](#q-879)

</details>

---

<a id="q-781" name="q-781"></a>
### Question 781: CUBE in SQL creates every subtotal combination automatically — How does it work and what are the key takeaw...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/999553952462629/)* · [⬆ Top](#top)

**Full Question:** CUBE in SQL creates every subtotal combination automatically — How does it work and what are the key takeaways?

- It helps you calculate:
- Category + region totals
- Category-level subtotals
- Region-level subtotals
- All in one query.
- CUBE(category, region) is useful when you want a full summary from multiple angles without writing separate queries.

---

<a id="q-782" name="q-782"></a>
### Question 782: What is GROUPING SETS makes SQL summaries cleaner, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/962560603270422/)* · [⬆ Top](#top)

- Instead of writing separate queries for:
- product totals
- category subtotals
- you can return them together in one result set.
- That’s the power of GROUPING SETS.
- It helps when you need reports, dashboards, exports, or summary tables where different levels of aggregation are shown together.
- One query. Multiple summary levels. Cleaner reporting.

---

<a id="q-783" name="q-783"></a>
### Question 783: Percent by group is where window functions become really useful — How does it work and what are the key tak...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1708537143831071/)* · [⬆ Top](#top)

**Full Question:** Percent by group is where window functions become really useful — How does it work and what are the key takeaways?

- Instead of calculating one grand total, PARTITION BY category creates a separate total for each category.
- That means each product is compared only against its own group:
- Tech products compare with Tech total.
- Office products compare with Office total.
- Perfect for category share, regional contribution, department spend, product mix, and grouped dashboard metrics.

---

<a id="q-784" name="q-784"></a>
### Question 784: Window functions make percentage calculations much cleaner — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/4432903830314337/)* · [⬆ Top](#top)

- Instead of writing a separate total query, SUM(amount) OVER () gives the grand total beside every row.
- Then each row can calculate its own share of the total safely using NULLIF.
- Each row amount ÷ total amount × 100
- Perfect for sales contribution, product share, revenue split, and dashboard reporting.

---

<a id="q-785" name="q-785"></a>
### Question 785: Moving averages help you see the trend behind noisy data — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2007691063183476/)* · [⬆ Top](#top)

- Instead of looking at each sale alone, SQL can calculate an average across the current row and nearby rows using a rolling window.
- Sales trends
- Daily performance
- Website traffic
- Revenue patterns
- Time-series analysis
- The key idea:
- ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
- This means SQL uses the current row plus the previous 2 rows to calculate a 3-row moving average.

---

<a id="q-786" name="q-786"></a>
### Question 786: LAST VALUE looks simple... until the window frame catches you — How does it work and what are the key takea...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/855910797082022/)* · [⬆ Top](#top)

**Full Question:** LAST_VALUE looks simple... until the window frame catches you — How does it work and what are the key takeaways?

- By default, LAST_VALUE may only look up to the current row.
- That’s why a full window frame matters:
- ROWS BETWEEN UNBOUNDED PRECEDING
- AND UNBOUNDED FOLLOWING
- Use it when you want the true last value across the whole partition.

---

<a id="q-787" name="q-787"></a>
### Question 787: FIRST VALUE is useful when you want the “top” value repeated beside every row in a group — How does it work...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1002345565724835/)* · [⬆ Top](#top)

**Full Question:** FIRST_VALUE is useful when you want the “top” value repeated beside every row in a group — How does it work and what are the key takeaways?

- In this example, each salesperson still appears as a separate row, but SQL also shows the highest salesperson within their region.
- FIRST_VALUE reads the first value from an ordered window.
- PARTITION BY restarts the calculation for each group.
- ORDER BY decides which row becomes first.
- Great for ranking-style comparisons, regional leaders, top performers, and grouped analysis.

---

<a id="q-788" name="q-788"></a>
### Question 788: What is NTILE in SQL made simple, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1288899793440094/)* · [⬆ Top](#top)

- NTILE helps you split ranked rows into equal performance groups.
- In this example, salespeople are sorted by total sales from highest to lowest, then divided into 4 groups using NTILE(4).
- Group 1 contains the highest performers.
- Group 4 contains the lowest group in this ranking.
- Use NTILE when you want to create buckets like quartiles, performance bands, customer segments, or ranked groups.

---

<a id="q-789" name="q-789"></a>
### Question 789: What is the difference between RANK vs DENSE RANK in SQL made simple, and when should you use each?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/843157792180416/)* · [⬆ Top](#top)

- Both are used when you want to rank rows, especially when ties exist.
- The difference:
- RANK gives the same rank to tied rows, but leaves a gap after the tie.
- DENSE_RANK gives the same rank to tied rows, but continues without gaps.
- If two students share rank 2, RANK jumps to 4.
- DENSE_RANK continues with 3.
- Use RANK when the gap matters.
- Use DENSE_RANK when you want continuous ranking groups.

---

<a id="q-790" name="q-790"></a>
### Question 790: What is Recursive CTE in SQL made simple, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/787405301003272/)* · [⬆ Top](#top)

- A recursive CTE helps you build hierarchy data level by level.
- Perfect for examples like:
- Employee → Manager structure
- Category → Subcategory trees
- Folder → Subfolder paths
- Parent → Child relationships
- The key idea:
- Anchor query starts the hierarchy.
- Recursive query finds the next level.
- UNION ALL connects both parts.
- Level increases step by step.

---

<a id="q-791" name="q-791"></a>
### Question 791: CTEs make SQL much easier to read when the logic starts getting messy — How does it work and what are the k...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1650472756190529/)* · [⬆ Top](#top)

**Full Question:** CTEs make SQL much easier to read when the logic starts getting messy — How does it work and what are the key takeaways?

- Instead of writing everything in one long query, you can break the work into clear steps.
- In this example:
- First, the CTE calculates total sales for each customer.
- Then, the final query filters only customers with total sales above 300.
- Clean pattern:
- WITH = define the temporary result
- CTE = name the step
- Final SELECT = read from that step
- This is one of the best habits for writing SQL that is readable, maintainable, and interview-friendly.

---

<a id="q-792" name="q-792"></a>
### Question 792: CROSS APPLY is perfect when you need a row-by-row lookup in SQL — How does it work and what are the key tak...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2403539916794443/)* · [⬆ Top](#top)

**Full Question:** CROSS APPLY is perfect when you need a row-by-row lookup in SQL — How does it work and what are the key takeaways?

- In this example, each customer runs a small subquery to pick their latest order using TOP 1.
- The key idea:
- CROSS APPLY = run the subquery for each outer row
- TOP 1 = keep the best matching row
- ORDER BY = decide which row becomes “best”
- And when you still want to keep customers with no matching orders, switch to OUTER APPLY.

---

<a id="q-793" name="q-793"></a>
### Question 793: Dynamic PIVOT is useful when your column values keep changing — How does it work and what are the key takea...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/860400747108482/)* · [⬆ Top](#top)

**Full Question:** Dynamic PIVOT is useful when your column values keep changing — How does it work and what are the key takeaways?

- Instead of manually adding Q1, Q2, Q3, Q4 every time, SQL can build the column list automatically and run the final PIVOT query dynamically.
- Use this when reporting columns are not fixed, such as quarters, months, categories, regions, statuses, or product groups.
- Static PIVOT = fixed columns
- Dynamic PIVOT = flexible columns

---

<a id="q-794" name="q-794"></a>
### Question 794: PIVOT in SQL — turn rows into columns — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1231117002266052/)* · [⬆ Top](#top)

- PIVOT is useful when you want to reshape data and compare values side by side.
- In this example, quarterly sales are stored as rows, then converted into separate Q1 and Q2 columns for each region.
- Use it when your raw data is long, but your report needs a cleaner, wider summary view.

---

<a id="q-795" name="q-795"></a>
### Question 795: NULLIF in SQL — avoid divide-by-zero errors cleanly — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2407236633109606/)* · [⬆ Top](#top)

- One small function. One very practical use case.
- NULLIF() helps you safely handle calculations when a denominator might be zero — especially useful for CTR, ratios, percentages, and performance metrics.
- In this example, it prevents SQL from breaking when impressions = 0, and returns NULL instead of an error.
- A simple pattern worth remembering:
- safer calculations
- cleaner reporting queries
- better handling of edge cases
- If you work with ratios in SQL, this is one to keep in your toolkit.

---

<a id="q-796" name="q-796"></a>
### Question 796: COALESCE in SQL — simple, clean, and very useful — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/982670827727587/)* · [⬆ Top](#top)

- When your data has NULL values, COALESCE helps you return the first available value from a list.
- Email second
- Fallback message last
- So instead of showing blank values, your query can return the best available contact detail.
- Small function. Big difference in cleaner outputs.

---

<a id="q-797" name="q-797"></a>
### Question 797: Conditional aggregation is one of the most useful SQL patterns for real reporting — How does it work and wh...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1343631714492762/)* · [⬆ Top](#top)

**Full Question:** Conditional aggregation is one of the most useful SQL patterns for real reporting — How does it work and what are the key takeaways?

- Instead of writing separate queries for each status, you can count multiple groups in one result using SUM + CASE.
- This is especially useful for dashboards, summaries, and quick business checks where you need totals like:
- Completed orders
- Pending orders
- Cancelled orders
- Total orders
- The key idea is simple:
- CASE decides which rows count.
- THEN 1 includes the row.
- ELSE 0 ignores it.
- SUM adds the matching rows.
- A small pattern, but a powerful reporting habit.

---

<a id="q-798" name="q-798"></a>
### Question 798: What is SQL Gotcha You Should Know, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2324644001333109/)* · [⬆ Top](#top)

- NOT IN looks harmless — until NULL sneaks into the subquery.
- If the subquery returns even one NULL, your query can return ZERO rows due to SQL’s three-valued logic. 😬
- Best practice:
- Use NOT EXISTS instead — it’s NULL-safe and works exactly as intended.
- Rule of thumb:
- NOT IN + NULL = broken logic
- NOT EXISTS = predictable results

---

<a id="q-799" name="q-799"></a>
### Question 799: What is Most SQL users get this wrong, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2274523646362413/)* · [⬆ Top](#top)

- You cannot use aggregate functions like COUNT() in the WHERE clause.
- WHERE COUNT(*) > 5
- ✔️ HAVING COUNT(*) > 5
- 🔹 WHERE filters rows before grouping
- 🔹 HAVING filters results after aggregation
- Think of it this way:
- Use WHERE to filter raw data
- Use HAVING to filter grouped results
- This small distinction causes big SQL bugs in real projects.

---

<a id="q-800" name="q-800"></a>
### Question 800: COUNT ≠ COUNT column 🧮 — 🔹 What’s the difference?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/1452624576430757/)* · [⬆ Top](#top)

- Many SQL users assume both do the same — but they don’t.
- Counts all rows in the table
- Includes rows with NULL values
- COUNT(column)
- Counts only non-NULL values in that column
- Rows with NULL in the column are ignored
- Example insight
- If a table has 5 rows but only 3 rows contain a value in a column, then:
- COUNT(column) → 3
- Key takeaway:
- Use COUNT(*) when you want total rows.
- Simple difference — big impact in analytics.

---

<a id="q-801" name="q-801"></a>
### Question 801: Python Output Puzzle 🐍 Dictionary & enumerate — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/705725392417499/)* · [⬆ Top](#top)

- Find the output of this program 👇
- `enumerate(range(2))` returns tuples `(0, 0)` and `(1, 1)`.
- The dictionary gets updated using both the index and the value from each tuple.
- Final output:
- `{0: 0, 7: 0, 1: 1, 8: 1}`
- Key takeaway:
- `enumerate()` always returns a tuple `(index, value)`
- Dictionary keys are assigned based on expressions, not insertion order
- In Python 3.7+, dictionaries preserve insertion order, but order doesn’t affect correctness
- Simple logic — but easy to misread 😉

---

<a id="q-802" name="q-802"></a>
### Question 802: D-Functions in Excel – Powerful Database Functions! — ✨ Why Use D-Functions?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=1300161117764380)* · [⬆ Top](#top)

- Excel provides D-functions (Database functions) to perform calculations on a specific subset of data within a database-like table.
- These functions allow you to filter data based on given criteria before performing operations like sum, count, average, and more.
- 🔹 Common D-Functions in Excel:
- DCOUNT – Counts numeric values in a filtered dataset.
- =DCOUNT(database, field, criteria)
- DCOUNTA – Counts both numeric and text values in a filtered dataset.
- =DCOUNTA(database, field, criteria)
- DSUM – Adds up values in a column based on a given condition.
- =DSUM(database, field, criteria)
- DAVERAGE – Returns the average of selected values in a dataset.
- =DAVERAGE(database, field, criteria)
- DMAX – Finds the largest value that meets the criteria.
- =DMAX(database, field, criteria)
- DMIN – Finds the smallest value that meets the criteria.
- =DMIN(database, field, criteria)
- DGET – Extracts a single value from a filtered dataset.
- =DGET(database, field, criteria)
- 🔹 How It Works (Example Usage of DSUM):
- If you have a Sales Table and want to sum sales where the product is "Laptop," use:
- =DSUM(A1:C10, "Sales", E1:F2)
- (Where E1:F2 contains the filtering condition: "Product = Laptop")
- ✔️ Helps analyze large datasets efficiently
- ✔️ Works like an advanced FILTERED SUMIFS/COUNTIFS
- ✔️ Reduces the need for complex formulas
- Try using D-Functions to supercharge your Excel data analysis! 🚀💡

---

<a id="q-803" name="q-803"></a>
### Question 803: SQL JOINs, explained visually Same 2 tables, different JOIN → different rows — How does it work and what ar...

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=1852747598885392)* · [⬆ Top](#top)

**Full Question:** SQL JOINs, explained visually Same 2 tables, different JOIN → different rows — How does it work and what are the key takeaways?

- Follow the green lines to see exactly who's kept, who's dropped and where NULLs appear. INNER, LEFT, RIGHT, FULL OUTER, CROSS, plus self join, anti-join and 3 traps that quietly change your results.

---

<a id="q-804" name="q-804"></a>
### Question 804: One AWESOME spreadsheet function is called IMPORTHTML — How does it work and what are the key takeaways?

> *Source: [DataDrivenInsights](https://www.facebook.com/watch/?v=932552718338817)* · [⬆ Top](#top)

- It lets you import data from a table or list on a website.
- This video shows an example of how you can use it.
- Suppose you want to import a table of the list of largest cities from Wikipedia.
- You could use the following formula:
- =IMPORTHTML("https://en.wikipedia .org/wiki/List_of_largest_cities", "table", 2)
- The first argument is the URL
- The second argument is the type of data to import (either "list" or "table”)
- The third argument is the index of the table or list on the page. In this case, we're importing the 2nd table on the page.
- Once you enter this formula Google Sheets will automatically import the table into your spreadsheet.

---

<a id="q-805" name="q-805"></a>
### Question 805: What is Cache Penetration querying non-existent IDs and how do Bloom Filters prevent it?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1071817552335757/)* · [⬆ Top](#top)

- Hr,Met Your API only if I can request all the ideas which do not exist In the future I can download your database Let's understand how Imagine your application has got ready-stached You are ordering details User Requests for Order ID99 First of all, you get readies But due to the order of cache you do not get any requests DataBase Check and Order doesn't exist And API returns our 4 to 4 Now let's see Aga Ratakar har baar ek ney renda motor ID request kare 99192993 to har request cache me miss hogi aur database tak jai ghi asi hazaro request database me anne seri load kireet karsak tiye and this is called cache penetration isko sol karene gili hum 3 tegnik s use karsak tiye pala negative caching aga database me data ney milta to radis me not found marker store kardo with a short TTL aagli bar same ID ki request aayi ghi to database hit ney hoga dosra bloom filter yey quickly check karsak tiye ki koye ID definitly exist ney garti agar ID definitly ney hai to database query skip karsak tiye tisra rate limiting ek user ya ip se anne wali request ko limit kardo takia attackers database ko overload nagar sak ab ek interesting question agar attacker har baar ek ney renda my ID request kare to negative caching kitni help kareeghi kard me batao aur asi practical system design concepts ke liye follow karlow

---

<a id="q-806" name="q-806"></a>
### Question 806: What happens when a celebrity with 100M followers posts?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1821886272196969/)* · [⬆ Top](#top)

- 100M writes can crush your database and cache.
- last realme, humne sanjata ki instagraam ka feed kya sa design karte leke issi ka ek famous extended problem hai, what is celebrity post something with 100 million followers, suppose Virat ko li ke 100 million followers hai ab Virat ko li na ek post kia agar hum normal fan out on right use kar rain, to system ko kya karna padekha ois post ko 100 million users ke feed mein push kar na padekha matlab ek post ke li ha 100 million rights aur agar Virat ke saat aur bhi celibritis ekhi time per post kar de database aur cash pim massive load asakta hai issi problem ko hum celibriti problem bolte hai to solution kya, hum sab users ke li ha same strategy use nai karte normal users fan out on right post kia follow us ke feed mein push kar do but celibriti ke li ha fan out on read celibriti ka post kira ek bar store karo aur jab ko user apna feed open kare tab uske normal feed ke saat celibriti ke post fetch kare ke merge and rankar do so architecture becomes normal user fan out on right celibriti is fan out on read aur real world systems mein usually dono ka hybrid approach use ota hai because at scale one strategy doesn't fit everyone but celibriti problem ka ek aur problem hai database level pe comment karo agar next real mein is ka solution sab nai

---

<a id="q-807" name="q-807"></a>
### Question 807: How do ride-sharing apps handle massive traffic spikes and surge pricing e.g., New Year's Eve ?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1591620706050690/)* · [⬆ Top](#top)

- Kafka queues, horizontal scaling, geographic sharding and read replicas.
- That's the full series! Comment the next system you want me to design.
- Imagine Karo New Year's Eve, 1000th of Rida is 1-7 cab booked Now think what our ride sharing system will handle so many requests Or ride matching service overload hooker request drop Let's solve this If we directly start every request, then ride matching service overload And request drop is also possible Its solution is Message Q Every ride request is added in Q And ride matching service will consume Q from Q Like Q grow, we can add more service instances For this we can use Calf And in an important detail, we will commit the message of Calf When matching successfully completed If service crash, then Message Q will be available And other instances can process it We can use Q's on the basis of geographical reasons Finally, when the system will grow more Then only service will not be enough to scale vertically Better approach will be geographic sharding Meaning users and ride related data will distribute different shards on their geographical reasons Along with that, we will use the Redis replica So that it can be re-traffic distributed With this request, the service and data will reach The latency will reduce and the throughput will improve And at the same time, multiple shards queries will be needed When a rider passes a shard boundary With this, we can avoid scatter gather queries So now our ride sharing application can handle driver conflicts Unresponsive drivers, sudden traffic spikes or geographical scaling And finally, your cab arrives This is how we take a basic ride sharing design and make it a production idea Comment on the next concept of system design

---

<a id="q-808" name="q-808"></a>
### Question 808: Imagine Karo a cried sharing platform at around 1 crore drivers and her driver her 5 second may be your loc...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1436249038160103/)* · [⬆ Top](#top)

**Full Question:** Imagine Karo a cried sharing platform at around 1 crore drivers and her driver her 5 second may be your location update is sent every second 20 lakh updates now think how all the updates will handle here are 2 major problems first is rights if every location update is stored directly in the db then to handle the massive ride load infrastructure will be very important and cost will also be skyrocketed another problem is proximity search when a rider requests a ride then we have to find the available drivers but for the millions of drivers to find the nearby drivers we have to scale the full table so the query will be extremely slow normal B-tree indexes also geographically coordinates like multi-dimensional data are not ideal so what is the solution for this?

- 10M drivers, each updating location every 5 seconds = 2M writes/sec.
- do the updates so that the rights are less in the database and for proximity search post GIS like use geospecial solution which can index the geographical data but here is a problem until the batch data is written in the database then the location of the driver can be changed that is, we can match the basis of the outdated location on the driver so for this problem we can use the radius there is a in-memory data store which is a high frequency location updates and proximity searches can be handled efficiently the Redis internally geo-hashing used in which latitude-longitude is converted into a 52-bit score and is stored in a sorted set to update the location of the driver use geo-add and find the nearby driver geosurge and geo-drivers are not updating their location they will remove a periodic clean-up job from the radius we have already registered so since drivers are sending their location in every 5 seconds we can quickly rebuild the location data of course on the radius we can make a recovery from the assistance and application but now there is a problem in every 5 seconds the location updates are taking place in every situation there are so many frequent updates not really here we can use adaptive location update intervals if the driver is in traffic or is slowly moving then they will send less location updates but if they are driving fast or they are changing the direction of the frequency so the updates will be more frequent this will reduce the unnecessary network requests the server's load reduce and the location accuracy will be maintained in the next film the driver has started to drive multiple requests we will take a look at how to do it

---

<a id="q-809" name="q-809"></a>
### Question 809: How does Google Maps find a petrol pump near you in milliseconds?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1107634715445205/)* · [⬆ Top](#top)

- Scanning billions of locations won’t scale.
- That’s where Geohashing comes in — helping us quickly narrow down the search area.
- But what happens when nearby locations fall into different Geohash cells? 👀
- CAll may be limitedimelyHeart Insight can be found in Information That asshole OK OK OK OK OK OK OK OK OK Good OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK OK 1 1 1ley geografically close their geohash is generally some starting characters share meaning a common prefix so now in database each petrol pump has a latitude longitude along with its geohash and when the user search then the location of its geohash will calculate now the entire database will scan on the geohash indexed search and only relevant geographical cells will retrieve then the actual distance calculate exactly 2km radius of petrol pumps but the interesting problem is now your petrol pump and your location has two other geohash quadrants despite being just a few meters apart how will the boundary solve this problem?
- we will see in the next part

---

<a id="q-810" name="q-810"></a>
### Question 810: Manage Shop , where only one car is a cutting chair and waiting room has limited chairs Now if a shop has n...

> *Source: [DietCokeCode](https://www.facebook.com/reel/952227837616081/)* · [⬆ Top](#top)

**Full Question:** Manage Shop , where only one car is a cutting chair and waiting room has limited chairs Now if a shop has no customer then it is free to sleep on its chair As someone comes to a customer, he gives the car to the car and the car starts cutting If the car is already busy then the customer is waiting in the waiting area and waiting for his car But if all the waiting chairs are full then the new customer is not cutting it back Listen, this is just a strange story But in the operating system's interview, this is a very famous problem which we call the sleeping barber problem And the interesting thing is that techs have exactly the same situations Here your CPU, server thread, customer sign incoming network requests and waiting chairs are waiting for your buffer memory where the request temporarily waits But the real problem starts when multiple requests come at once If there are no proper coordination between the threads then the two threads can simultaneously modify the two threads It can be consistent with the data and we call it race condition And one more interesting situation The customer has come to the barber for the first time But at the same time the barber has also gone away If the second signal of the two is waiting for the second signal and no one can move forward then the system can be stuck We call this situation a deadlock So the question is how do we handle the operating system's situation?

- One barber. Limited chairs. And a problem that explains Race Conditions and Deadlocks.
- Understand the Sleeping Barber Problem and how Semaphores and Mutexes help manage concurrency in Operating Systems.
- How do we ensure CMF Force and mutex, synchronization mechanisms like synchronization mechanisms that request safely process and the system is unnecessarily waiting This we will understand in the next part

---

<a id="q-811" name="q-811"></a>
### Question 811: How does BookMyShow handle flash-sale seat locking without double-booking?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1424026099928547/)* · [⬆ Top](#top)

- My vector search: 5 milliseconds.
- Same 100M documents. Same embeddings. Different index.
- Most candidates hear “search similar documents” and immediately:
- Compute cosine similarity against every vector
- Sort and return top-k
- Wrong. That’s O(n*d) — 100M docs with 768-dim embeddings = 76.8 billion multiply-adds per query. 30 seconds. The interviewer asked for 100ms.
- The Solution — approximate nearest neighbor search:
- Step 1: Build an ANN index (HNSW or IVF-PQ). HNSW builds a navigable small-world graph — search time drops to O(log n). You trade 1-2% recall for 6000x speed.
- Step 2: Product quantization. Compress each vector from 3KB to 64 bytes (48x compression). Now 100M vectors fit in ~6GB RAM instead of 300GB.
- Step 3: Shard + re-rank. Distribute across machines for throughput. Run exact cosine on just the top-100 ANN results for final precision.
- Think of it like finding a book in a library. Brute force = reading every spine in every aisle. ANN = checking the catalog, walking to the right shelf, scanning 10 books. Same result, 6000x faster.
- 🧠 Brute force: 30s/query. HNSW: 5ms/query. 98% recall. Every production vector DB (Pinecone, Weaviate, FAISS) uses ANN.
- The Answer That Gets You Hired:
- “I’d build an HNSW index with product quantization — compresses vectors 48x so 100M fit in memory, searches in O(log n) at 98% recall. Shard for throughput, re-rank top-100 with exact cosine for precision.
- That gets 100M docs under 10ms per query.”
- (Interviews, Vector Search, ML System Design)
- Friday morning at 10.5 pm, the biggest movie of the year is open right now. There are thousands of people in a few seconds. The engineering dashboard was open, everything was green.
- The server was sold, CPU was around 40%. But some users were crying. Some were coming to the error, some were paying payment, some were selecting, some were missing. The dashboard was saying that everything was fine.
- But the app was understated. How did it happen? Imagine a bank. This bank has only 10 ATM machines. There is a guard on the gate. The guard said that you should only go inside the bank. So that's it.
- The card is sold inside. There is no problem on the normal day. Employees come out at 1000 rupees for 30 seconds. The machine is free. The next person is at the salary day. All the employees come together.
- There are so many mistakes in the machines. The machines that were going out at 3000 rupees for 30 seconds. Now they are looking at them for 3 minutes. What will happen now? The machines are getting late.
- The guard is looking for the inside line. And the guard is just checking the ID. He doesn't know that the inside machine is full. He is going to send it, sending it.
- He is looking for the manager and thinking that he is going to send more guards. The guards are coming in. Now people are looking for the inside line. But the ATM machines are the same. Neither.
- Nobody can get the money out of the gate. Now this is the app. The ATM machines are database connections. They are limited. The guards are your servers. And the Garam machine has slow database query. The guard is free.
- So the dashboard is green. But the real work. It means that the database doesn't reach. There is no problem. The database connection is full exhaustion. The biggest problem is that the manager is not going to manage.
- The problem is that the servers are not going to reach. The guards are not going to reach the ATM. The only problem is that the guards are not going to reach. So what is the fix? Three things. First, use this database.
- How many connections can you get? The only thing you can do is to get the servers connection. The only thing you can do is to get the machines out of the gate. Secondly, get the machines out of the gate.
- That is, fast the queries. You can get the right index. If you get the right index, you can get the line out of the gate. Third, keep standing in line for a minute. The machine is not free. So tell us quickly.
- Don't try right now. Use it for 5 seconds. Be clear. Remember. The servers are not always in a solution. Sometimes there are real problems in the machines.
- In Part 2, you will see how the entire system runs a slow service. Follow.

---

<a id="q-812" name="q-812"></a>
### Question 812: You have a table with 1 million+ records, and a new record is inserted every 10 seconds. How would you add ...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1487612516908847/)* · [⬆ Top](#top)

**Full Question:** You have a table with 1 million+ records, and a new record is inserted every 10 seconds. How would you add a new column without any downtime?

- Interviewer: “You have a table with 1 million+ records, and a new record is inserted every 10 seconds. How would you add a new column without any downtime?”
- This is one of those Senior Backend/System Design interview questions that tests whether you understand how databases behave in production.
- In this reel, I explain the 3-stage zero-downtime migration strategy:
- Add the column with NULL values
- Deploy code changes for new records
- Backfill existing data in batches without impacting live users
- If you want to crack Backend or System Design interviews, this is a concept you should know.
- Interviewer, you can say that there is a table in which there are about a million records and every second there is a new record inside it. Now we have to add a new column in this table without any downtime.
- So how will you do it? If you say that I will run the altar table and then I will run the update in a single transaction then your interview can end there.
- Because whenever you do this then the database will acquire all the logs for every day and then the live users can impact it. So we will solve this in three stages.
- So first of all we will run the altar command with null value. Now as soon as we insert a table with null value then the database will treat it as a table's metadata value without any value.
- So that millions of records will not be updated. And this query will be executed within a second. Now our column is added.
- Now we have to make sure that all the new records are coming and if that value is already populate then we will need to change the code.
- Now finally in the third stage you will make a background job which will work as much as our backlog grows. You have to update all of them. You have to update all the data. So we will do this in batches.
- So you will create batches so that you have created 5,000 batches. So in batches all this data will be updated. At the same time, you will make sure that our load is not coming in our database.
- If our load is increasing then you can use the size of the batch so that our live user will impact now. Now we have to update all the data.

---

<a id="q-813" name="q-813"></a>
### Question 813: What is the Dining Philosophers Problem and how does it apply to real-world concurrency?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1150346324226127/)* · [⬆ Top](#top)

- Lekin ye actually Operating System ka ek classic synchronization problem hai jo deadlock aur semaphores ko samajhne ka best example hai
- Agar tumhe Deadlock Semaphore Wait Signal aur Synchronization ko simple language me samajhna hai to ye video miss mat karna
- Part 1, we have understood that Dining Philosopher is a problem. Now, let's see how to solve the operating system. First of all, we have considered a binary semaphore. Binary semaphore is only two values, 0 or 1.
- 1 means that the chopstick is available and 0 means that it is already using it. Now every philosopher is a thread. When he is hungry, first of all, he calls on his left chopstick on the semaphore. The weight is simple.
- If the source is available, then require it. And if it is not available, then stop here. After that, philosopher calls on his right chopstick on the same weight.
- If both the chopsticks are available, then he will have to eat it. The food is finished, philosopher signals both the chopsticks. The signal means to release the resource so that the other philosopher can use it.
- The advantage of this approach is that one chopstick can never be used with two philosophers. But the problem is that it is not finished.
- Think that if the exact same second, five philosophers picked up their left chopstick. Now there is only one chopstick. But the right chopstick is not available. Because they are with the neighbor.
- That means they are waiting and nobody will be able to eat it. That's why we call it a deadlock. So to avoid this deadlock, there are three common approaches.
- First, just pick up the end-minus one philosopher with one chopstick. If there is a five philosopher, then only four will try on one time. This will never become a circular weight.
- Second, philosopher takes the right chopstick when both the left and the right are available. If both are not available, then wait. And third, my favorite.
- Even the number of philosophers picked up the left chopstick first and the odd number of philosophers picked up the right chopstick first. Everyone will not follow the same order.
- That's why the circular weight will break. And the deadlock will never be taken. And now, in the operating system, CMF4 and synchronization techniques will solve the dining philosopher problem.

---

<a id="q-814" name="q-814"></a>
### Question 814: And the most interesting thing about this question Is that only after understanding this example You can un...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1654291929454303/)* · [⬆ Top](#top)

**Full Question:** And the most interesting thing about this question Is that only after understanding this example You can understand 3 very important concept?

- Most people think Operating Systems are difficult until they understand the Dining Philosophers Problem
- Ek simple example se Deadlock Starvation aur Concurrency Control jaise important concepts ko easily samajh sakte ho
- Part 2 chahiye toh comments mein Part 2 likho
- Imagine crore a dining table, where 5 philosophers are sitting Each of them has a chopstick between 2 philosophers A problem is that every philosopher has to eat 2 chopsticks One left and one right I think this is a bit strange Because obviously, there is no real life in this But this is actually an operating system A very famous interview question And the most interesting thing about this question Is that only after understanding this example You can understand 3 very important concepts of operating system First is deadlock Meaning, if all philosophers take their left chopstick with them And wait for the right one Then nobody will ever be able to eat it That's why they call it deadlock Second concept is starvation I mean, you know Other philosophers are eating it again and again But one philosopher never gets two chopsticks He is just waiting That's what we call starvation Third concept is the concurrency control The system has to ensure that Two neighboring philosophers Don't use one chopstick with one hand Because the resource share is being shared So, the same concept is called concurrency control Only one philosopher can cover an important concept like deadlock starvation and concurrency control In Part 2, we will see how to solve this problem in the operating system If you want Part 2, then write Part 2 in the comments And follow us for more such content

---

<a id="q-815" name="q-815"></a>
### Question 815: What happens when Kafka receives an event, but the producer loses the acknowledgement?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2108267439773453/)* · [⬆ Top](#top)

- Kafka Retries Can Create Duplicate Events 🚨
- The producer retries and now the same event can be processed twice.
- That’s where Idempotent Consumers come in: unique event IDs, atomic processing, and database transactions help prevent duplicate business operations.
- But there’s still one killer edge case... 👀
- Can you spot it?
- The interviewer asked if you have published an order-created event in Khafka. Khafka received an event, but before the announcement, it was networked. Now, what will the producer do? Obviously, he will retry.
- But the problem is, if Khafka had already already stored an event in Khafka, then the same event can be repeated twice in Khafka.
- Now think, the customer had ordered a phone, and the inventory service has processed the event twice. So, the customer can get two phones. So, with the interviewer, you have to clear the first thing.
- That the producer's retry is not a wrong behavior. The producer has no way to know whether Khafka had actually arrived or not. So, the safest option is retry. The actual problem is not retry.
- The problem is that after retry, the duplicate business operation should not be done. And this is where the item potent consumer comes. With every business event, send a unique event ID.
- Manlo event ID is equal to EVT123. Now, the consumer will check before processing the event. This event ID has not been processed before. If not, then process it. And store the event ID.
- And if it exists first, then ignore it. But here is a catch. If the logic is something like check, process, mark and process, then what happens? If the consumer receives the same event almost simultaneously.
- They will check, the process is not there. And they will execute both the business logic. Inventory is twice the degree. That is why you have to make an atomic de-duplication.
- For example, you can put a unique constraint on event ID in database. And ideally, the business update and process event entry should be in one database transaction.
- That means both will commit or both will be rolled back. But an interviewer can ask another question. That if the inventory is updated. And before the event ID is saved, the consumer crashes.
- So, Khafka will deliver the event twice. The consumer will think, this is the first time. And the inventory will be decreased. So, we will solve this problem completely. We will see in part 2.
- So, comment part 2 and we will cover it.

---

<a id="q-816" name="q-816"></a>
### Question 816: Ever wondered how a simple findAll can trigger 101 database queries?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1637524534636340/)* · [⬆ Top](#top)

- That’s the N+1 Query Problem.
- It can quietly kill your API performance with:
- ⚠️ More DB load
- ⚠️ More network round trips
- ⚠️ Higher latency
- Know your ORM. Fetch related data smartly. 🚀
- suspect is that only a database query will go but actually database application has 101 queries and this is called n-plus1 and this is shit nolaughing java is not a problem he can add in some other answer note has two entities user and order multiple of them are now now we are there to use these what will happen in first look 1 find all , so 1 key database query but here twist , hyponet first this query will fire select star from users i know 100 users are here now in loop we call user dot get orders if the orders are lazy loaded then hyponet can fire every user's orders for separate query so user 1 for query, user 2 for query and so on 1 query plus 100 queries is equals to 101 queries that's the n plus 1 problem now in production if 10,000 users are here i think i'm just using it but database is potentially processing 10,000 and 1 queries and every extra query means more network roundtraps, more database load higher APL latency so how will solve this problem?
- simple, don't worry about related data just talk about ORM that required related data efficiently fetch in batch usually join or batch query if you are using spring boot plus hyponet then you can use entity graph, fetch, join or batch fetching something like this and if you are using python then select related or pre-fetch related like approaches can be used basically ORM is also the same n plus 1 individual query efficiently fetch related data and every relationship is not a solution because it is necessary load as a practical backend system design or AI concept to understand in simple follow

---

<a id="q-817" name="q-817"></a>
### Question 817: Can a data structure tell you that a record is definitely NOT in your database without actually querying th...

> *Source: [DietCokeCode](https://www.facebook.com/reel/1115396541044344/)* · [⬆ Top](#top)

**Full Question:** Can a data structure tell you that a record is definitely NOT in your database without actually querying the database?

- That’s exactly where Bloom Filter comes in.
- In this reel, we break down:
- → How Bloom Filter uses a bit array
- → How multiple hash functions work
- → Why one 0 means definitely not present
- → Why all 1s only mean maybe present
- → How hash collisions create false positives
- → And the interesting challenge of handling 10 billion records 🤯
- The real question is: how do we keep the bit array small while maintaining a low false-positive rate?
- How Bloom filter works?
- Bloom filter concept actually is very interesting Imagine, you have a huge database And you have to check if this record database exists or not Every time you query it, it can be expensive But what if I tell you that this is a mechanism that you can't even query it 100% sure that this record database doesn't exist Magic is lagging, this is basically where Bloom filter comes in First of all, we keep a bit error, the size of the coin is n And initially, all the bits are 0 Now a word came, we are Rn We have done this word with three different hash functions Every hash function will give us a number And we should be in the middle of n-1 So, the hash value will be moded by the size of the coin Imagine, we get 2, 7 and 13 Now Bloom filter will go in 3 positions and we will do 0 Now another word came, we hashed it with the same 3 hash functions And we get 3 positions Now if we get 3 positions, 1 is 0 This means that we can confidently say that this record database doesn't exist Because if this word had been added in Bloom filter, then its corresponding bits would be 1 And we are 100% sure 1 is 0, definitely not present But now Bloom filter comes in interesting part If there are 3 bits 1, what does it mean?
- This record definitely exists in this database?
- No It can happen, the record actually came in first But this is possible that some other word came in And the hash function has selected any positions Basically, the hash collision has gone So 1 is 0, definitely not present But all 1 means maybe present And that's why Bloom filter is so useful We can first filter out the unnecessary database queries Now an interesting question If there are 10 billion records in your database So how much is the size of this biter?
- 10,000, 10 lakh, 1 million And if we don't want to keep this huge biter, then how will solve this problem? Comment what you think

---

<a id="q-818" name="q-818"></a>
### Question 818: How do you know if an API is actually fast?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1092529143494709/)* · [⬆ Top](#top)

- Don’t look at latency alone.
- Focus on Latency, Throughput, Error Rate & Resource Utilization.
- API fast or slow, this is just a response time to see how it will work If you ask in the interview, how do you measure API performance?
- So just don't say latency, I only see 4 metrics First latency, API response seems to be in a lot of time But only average latency is not enough, so P50, P95 and P99 are very important For example, if P95 latency is 200 MSI, this means 95% request 200 MSI or less latency is completed Second throughput, system 1.
- How many requests are being processed?
- This means RPS requests per second or RPM requests per minute For example, 2000 RPS means system 2,000 requests per second is being processed Third error rate, how many requests are being failed?
- Here, 4XX or 5XX error is important to monitor separately Because both different types of problems can indicate And fourth is resource utilization CPU, memory, database connection, thread, poles, connection, poles All this is how much utilized or saturated Because API is slow, the reason is not only your code Database network or downstream service can also be bought So in summary, latency, throughput, error rate and resource utilization These are 4 important metrics that we should measure for API performance The comment part 2, if you want to know in the next Reel That in production, these metrics actually measure and debug

---

<a id="q-819" name="q-819"></a>
### Question 819: How should you recover from an accidental production SQL DELETE without overwriting newer writes?

> *Source: [Latentism](https://www.facebook.com/reel/1835169687806056/)* · [⬆ Top](#top)

- Here's what you should think about 👇🏻
- ▪️ Stop further writes: Prevent additional changes from making recovery harder.
- ▪️ Point-in-Time Recovery (PITR): Can you restore the database to a moment just before the DELETE query?
- ▪️ Transaction Logs: Can WAL or binary logs help recover the deleted records?
- ▪️ Backup & Restore: Restore to a separate database first, then recover only the missing records.
- ▪️ Data Validation: Verify record counts, relationships and transactions before bringing the recovered data back.
- The real challenge is recovering the deleted data without overwriting legitimate changes made after the incident.
- #SQL #Database #BackendDevelopment #SystemDesign #SoftwareEngineering MySQL PostgreSQL

---

<a id="q-820" name="q-820"></a>
### Question 820: What are the core System Design fundamentals every backend engineer should learn?

> *Source: [Latentism](https://www.facebook.com/reel/2008774096487920/)* · [⬆ Top](#top)

- Client-server architecture
- HTTP, DNS, REST APIs
- Latency vs. throughput
- Horizontal vs. vertical scaling
- Weeks 3–4: Databases
- SQL vs. NoSQL
- Indexing and transactions
- Replication and partitioning
- Weeks 5–6: Caching & Traffic Management
- Redis and cache invalidation
- CDN and edge caching
- Load balancing
- Rate limiting
- Weeks 7–8: Distributed Systems
- Kafka and message queues
- Eventual consistency
- Retries, idempotency and circuit breakers
- Weeks 9–10: Architecture & Reliability
- Microservices
- Event-driven architecture
- Fault tolerance
- Logging, metrics and distributed tracing
- Disaster recovery
- Weeks 11–12: Design Real-World Systems
- URL Shortener
- Payment System
- Notification System
- For every system, practice requirements, capacity estimation, API design, database selection, architecture, bottlenecks, scaling and trade-offs.
- Olha só, minha boto filha, tu nunca presta atenção O lúbico, tu fosse eu, pedou uma sonra de a dão

---

<a id="q-821" name="q-821"></a>
### Question 821: Chamanever API is slow, how will you invest in it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1151682857420434/)* · [⬆ Top](#top)

- How to investigate slow API
- system design, slow API, API latency, backend engineering, distributed tracing, database connection pool, connection pool exhaustion, performance debugging, P99 latency, microservices, Java Spring Boot, backend development, API optimization
- Mr. So first I'll check P50p90, P90p99 latencies. After that I'll check for the traffic specs and the error rate. Also are you facing this issue with all the APIs for only few? The issue is which checkout API?
- The P90 latency of this API is in really 200 milliseconds but it is not taking 3 seconds. The CPU utilization is normal.
- The database query takes around 40 milliseconds and the external API call it is taking 50 milliseconds. So for each API we are spending 2.9 seconds more.
- I will use distributed racing to find out where the request is when we get smooth line. The traces shows usually before the database query starts.
- So first I'll check if it is taking too long for the request to get the database connection.
- Then I'll check if all my threads are busy from the thread pool and finally I'll check if it is taking too long for the threads to acquire the log.
- So we found out that database connections are taking 2.8 seconds, how will you fix this? So first we need to identify what connections are taking too long.
- It can be connection leak or some long running transaction or some recent deployment.

---

<a id="q-822" name="q-822"></a>
### Question 822: Is this like a system design interview or a fantasy round?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1408658128051978/)* · [⬆ Top](#top)

- Imagine you just got a match with your crush on your robot, sir. You both swipe right, you request it's different server. How will you prevent duplicate matches?
- Sir, it is simple, you will store all the swipes in our database and check if they are mutual. And if you both like each other, create a match.
- Both server sees mutual matches, both servers tries to create a match now or not. Create a unique ID using both user ID in a sorted order. Why sorted? Whether I swiped first or she does the pair ID remains the same.
- Then with database unique constraint, there can be only one match. And if there is a second button, we can simply return that it is existing. Okay, match is safe, but your notification service flashes before telling you.
- Sir, even infrise hiding match, you will use transactional outbox pattern. We will store matches and notification even in the same database transaction. Now worker reads the event and sends out the notification.
- If it fails, it retries. And what if she unmatches? Sir, that's not a system failure.

---

<a id="q-823" name="q-823"></a>
### Question 823: One ₹500 order. Three items. SQL says ₹1,500. 🥲 — Did you catch it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1772037414117944/)* · [⬆ Top](#top)

- The JOIN repeats the order total for each item, so SUM counts it three times.
- Fix: fetch that order’s stored total directly.
- SELECT id AS order_id, total
- WHERE id = 101;
- SQL, SQL joins, SQL bugs, find the bug, SQL aggregation, SUM function, GROUP BY, one-to-many join, duplicate rows, double counting, SQL debugging, SQL interview questions, database queries, backend development, backend engineering

---

<a id="q-824" name="q-824"></a>
### Question 824: The Round Robin logic looks correct, but currentIndex is shared between multiple threads. — Did you find th...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1056456997373800/)* · [⬆ Top](#top)

**Full Question:** The Round Robin logic looks correct, but currentIndex is shared between multiple threads. — Did you find the bug?

- If two requests call getNextServer() at the same time, both can read the same index before it gets updated.
- That creates a race condition and both requests may get the same server.
- One fix is to use AtomicInteger:
- private final AtomicInteger currentIndex = new AtomicInteger(0);
- public Server getNextServer() {
- int index = currentIndex.getAndUpdate(
- i -> (i + 1) % servers.size()
- return servers.get(index);
- Now reading and updating the index happens atomically, so concurrent requests can’t interfere with each other.
- Would you use AtomicInteger or synchronized here?
- ound robin load balancer, load balancing, concurrency, race condition, thread safety, Java, AtomicInteger, backend engineering, system design, distributed systems, multithreading, shared state, server assignment, SDE interview, coding interview, backend interview, software engineering, synchronization

---

<a id="q-825" name="q-825"></a>
### Question 825: Two transactions. Two locks. Neither can move. 🔒 — The simplest prevention?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1096352439540103/)* · [⬆ Top](#top)

- That’s a deadlock.
- The simplest prevention? Acquire locks in a consistent order.
- deadlock, database deadlock, transactions, database locks, concurrency, backend engineering, system design, SQL, database transactions

---

<a id="q-826" name="q-826"></a>
### Question 826: What if one server says I am then and other server fails?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1594486062067673/)* · [⬆ Top](#top)

- Two servers said yes. Neither has committed yet. That’s the whole point of Two-Phase Commit.
- Prepare first. Everyone votes yes → commit. Anyone votes no → abort.
- two phase commit, 2PC, distributed transactions, distributed systems, system design, backend development, software engineering, database transactions, transaction coordinator, prepare phase, commit phase, rollback, atomicity, database consistency, transaction management, system design interview, backend engineering, programming memes, tech explained, ymantriitalks
- See this video once. This is exactly how distributed transaction works. Let's see who wants to make a transaction and two different server needs to be updated. Your transaction would be stuck right?
- So instead of a coordinator asks everyone are you ready to commit? And server A says yes I am ready. And seeing this server B says oh you are ready then I am also ready to commit. This is phase 1 of 2 phase commit.
- They just prepare and confirm that they can commit. And if everyone sees yes then the coordinator says to everyone okay commit. And after that only the changes are made permanent.
- But even if one of the participants tells to coordinator that I am not ready to commit, then the coordinator tells everyone to abort the transaction. So distributed system before confirming any transaction are like.
- So you are confirming the transaction then I am also confirming the transaction. And if you want to learn more about distributed system follow my monthly talks.

---

<a id="q-827" name="q-827"></a>
### Question 827: What happens when an async function in JavaScript/Node.js misses error handling or await?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1784093802782343/)* · [⬆ Top](#top)

- Found the bug? 👀
- In databases like PostgreSQL, if salary is an integer, both SUM(salary) and COUNT(*) can be integers.
- instead of 10.25 because integer division drops the decimal part.
- Fix it by using:
- or casting one operand to a decimal.
- sql, integer division, avg salary, sql interview, database interview, sql bugs, backend engineering, coding interview, postgresql

---

<a id="q-828" name="q-828"></a>
### Question 828: How do you prevent race conditions when two users book the last seat simultaneously?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/946228101870049/)* · [⬆ Top](#top)

- Two users. One last seat. Both hit “Book” at the same time.
- The fix is to make the booking operation atomic.
- One common approach is to lock the seat row while booking it, so only one transaction can update it at a time.
- Another option is optimistic locking, where both requests try to update the seat, but only the one with the expected version succeeds.
- So even if multiple servers receive the request, the database becomes the final authority and prevents double booking.
- distributed systems, race condition, optimistic locking, database locking, booking system, concurrency control, backend interview

---

<a id="q-829" name="q-829"></a>
### Question 829: How do apps find restaurants within 100m without scanning the whole city?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4448194692164011/)* · [⬆ Top](#top)

- Geohashing narrows the search to nearby map cells, then a distance check filters the final results.
- geohashing, geospatial indexing, nearby search, location-based services, latitude longitude, radius search, spatial indexing, system design, backend engineering, distributed systems, map indexing, distance calculation, tech education

---

<a id="q-830" name="q-830"></a>
### Question 830: How do optimistic/pessimistic locks prevent double-booking when two users click Book at the same time?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/4119576525001053/)* · [⬆ Top](#top)

- 2 users click book at same time but only one ticket is left so only one ticket gets books that because of pessimistic locking
- pessimistic locking, database locking, race condition, distributed systems, system design, select for update, database transaction, concurrency control, backend engineering, ticket booking system, concurrent requests, database locks, software engineering
- Only one ticket left, let's use, let's go, yes, yes, yes, this is classic distributed system browser, two requests land on different server at the same time but there is only one ticket left, one way to prevent this is using pessimistic lock, the request which lands on the database first adds a pessimistic lock to that row, no request b lands on the same row and sees that there is a lock so it needs to wait, no request a updates the status of the ticket to pro, commits a transaction and indices the lock, now the second request continues and it sees that the ticket status is already booked, that's why it feels, that's why even if two users click on the book button at the same time only one ticket is getting booked, so that was pessimistic locking, lock first and then update, if you want to learn more about distributed system follow one of three docs,

---

<a id="q-831" name="q-831"></a>
### Question 831: What happens when database replicas have different values?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1061031313136745/)* · [⬆ Top](#top)

- A quorum ensures that reads and writes overlap:
- [database quorum, quorum explained, distributed databases, database replication, read quorum, write quorum, R plus W greater than N, system design]

---

<a id="q-832" name="q-832"></a>
### Question 832: 70 mobile logins + 50 web logins should equal 120. — So why does SQL return only 85?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1494276545838495/)* · [⬆ Top](#top)

- UNION removes duplicates. UNION ALL preserves every row.
- Did you find the bug?
- SQL UNION, UNION ALL, SQL bug, SQL interview question, database interview, backend development, find the bug, SQL challenge, duplicate rows, SQL query, MySQL, PostgreSQL, software engineering, coding interview, developer tips, database fundamentals, data engineering, ymantriitalks

---

<a id="q-833" name="q-833"></a>
### Question 833: Calling a transactional method from the same class bypasses the Spring proxy — Can you find bug in this code?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1365557048434429/)* · [⬆ Top](#top)

- Fix: annotate the outer method or move the transactional method into another service.
- Java Transactional, Spring Boot, Spring transaction management, self invocation, proxy pattern, transactional proxy, transaction rollback, Java interview, backend interview, Spring interview questions
- Your payment fill, exception was thrown in, the order got saved in the DB. The problem is how save order is getting called.
- Spring boot activates at the transaction's pro-approxy, but here save order is getting called inside the same class of create order, which essentially means this dot save order.
- This call bypasses the process one on transaction is created and order can be saved. The fix is simple.
- You can add at the transaction a notation to create order class or you can move save order to a different spring service. The notation was there, but the transaction was there. Save this before your next interview.

---

<a id="q-834" name="q-834"></a>
### Question 834: How do B-Tree database indexes work internally to speed up queries?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1015911114778793/)* · [⬆ Top](#top)

- B-Tree, database index, indexing explained, backend development, database performance, SQL optimization, page reads, query optimization, backend interview, system design, exact search
- If you don't know this, then you suck at backend. Imagine searching one user in the table of 1 million users. Without index, the database would need to scan all the users and Beatry avoids this.
- Beatry stores the data across multiple levels in the sorted manner and he should not divide the data into ranges. Let's see your searching for an email of your share at the redgmail.com.
- So Beatry will skip the rows from A to S and it will directly jump into rows from T to Z and it will keep narrowing further until and unless it finds that user.
- So instead of searching through millions of records, you only add to search through few records. And as the data grows, Beatry keeps itself as balanced so that your search is still fast.

---

<a id="q-835" name="q-835"></a>
### Question 835: Offset Pagination vs Cursor Pagination — How do they compare at scale?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1052917100826072/)* · [⬆ Top](#top)

- offset pagination, cursor pagination, database pagination, backend development, system design, SQL optimization, database performance, infinite scrolling
- But if you don't know the difference, then you suck at backhand. Imagine you're scrolling your Instagram and on each page Instagram loads 10 posts. Fetching first page with offset presentation would be very easy.
- You just need to write offset 0 limit 10. But as you go on page 10,000, the database would need to skip first 99,999 and 90 posts. Just to get the next 10 posts. And as you go deeper, the more work database has to do.
- Cresor pagination works differently. It does not say give me the post for page 10,000. It says give me the next 10 posts from the last post which I saw.
- And with the right ID and timestamp of the last post and right index on your DB, database directly can get next 10 posts. Use offset pagination for small database and use cresor pagination for infinite scrolling.
- Now let me know in the comments which of this would be used for the Instagram feed.

---

<a id="q-836" name="q-836"></a>
### Question 836: SQL, query, injection, developer, dev, startup, hacking — This query looks simple, right?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1519817296005296/)* · [⬆ Top](#top)

- A start-up bot hack because of this SQL query. Take the user name and password entered by the user, search the database, and if there is a record matching it, then let the user lock in.
- But that's the issue, because we are directly taking the user input and pasting it into our SQL query. Because our attacker can give user names, admins, single, put space, iphone, and your SQL query will look like this.
- And in SQL, everything after iphone is commented out, so your SQL query is essentially ignoring the password. And if the admin user exists in the database, then the attacker would be able to lock in.
- Let me know in the comments how will you fix this.

---

<a id="q-837" name="q-837"></a>
### Question 837: What is the CAP Theorem and how do you choose between CP and AP systems?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2505350969965827/)* · [⬆ Top](#top)

- CAP theorem, consistency, availability, partition tolerance, distributed systems, system design, CP systems, AP systems
- Consistency, Availability, or Partition Tolerance, which drove this three-value plate, let me make it simple for you.
- Partition Tolerance means your system keeps working even if some server goes down or they cannot communicate with each other.
- And since network failures are common, so Partition Tolerance is something which is unavoidable. Now the choice remains between Availability and Consistence. Let's take an example of Banking Application.
- If some server shows your old balance, this system will reject your transaction because it cannot raise having incorrect data. So Banking Application chooses consistency over Availability.
- Now let's take an example of Instagram likes. If one server has like count as 9998, and other server has like count of 10,000, it is generally acceptable because app can keep working and seeing the correct count later.
- So social media website generally chooses Availability over Consistency. So Banking needs correct data, so it is CT and social media website

---

<a id="q-838" name="q-838"></a>
### Question 838: Chairman, what is SQL amplification problem?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1700308231232923/)* · [⬆ Top](#top)

- Your API handles 100 requests.
- Your database handles 5,000 queries.
- That is SQL amplification.
- SQL amplification, SQL performance, database queries, backend engineering, API performance, N+1 query problem
- So, Mr. It happens when one single API request is generating multiple SQL query behind the scene. Let's see, user open order dashboard.
- Now, first backend runs query to fetch all the orders, then for each of this order, backend runs query to fetch payment details, orders, status and addresses.
- But if each query takes only few milliseconds, then what is the problem?
- Because the query multiplies, if one single API request requires 50 SQL queries, then if your service is serving 100 requests per second, then it will require approximately 5,000 requests per second.
- So, this is just n plus 1 query problem. n plus 1 query problem is common force, but unnecessary low-cups nested data loading and multiple services trying to fetch same data can also cause SQL amplification problem.
- So, should we simply scale the database? Not before fixing your backend, batch-related queries, use, join, cache, repeated data and monitor how many queries are generated per request.

---

<a id="q-839" name="q-839"></a>
### Question 839: Why can putting a filter on the right table in WHERE turn a LEFT JOIN into an INNER JOIN?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1351062073884101/)* · [⬆ Top](#top)

- This query looks like a LEFT JOIN, but it does not behave like one. A LEFT JOIN should keep every user, even when they have no order.
- But users without an order get: o.status = NULL
- Then this condition runs:
- WHERE o.status = ‘COMPLETED’
- Since NULL is not equal to COMPLETED, those users are removed. So the query ends up returning only users with completed orders, almost like an INNER JOIN.
- Move the condition inside the ON clause:
- LEFT JOIN orders o
- ON u.id = o.user_id
- AND o.status = ‘COMPLETED’
- Now all users remain, and completed order details are added only when available.
- [SQL LEFT JOIN, SQL INNER JOIN, SQL joins explained, SQL bug challenge, SQL interview questions, SQL query debugging, SQL WHERE clause, JOIN ON condition, SQL NULL values, database interview questions]

---

<a id="q-840" name="q-840"></a>
### Question 840: Why select start considered as bad practice?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/2236432330425526/)* · [⬆ Top](#top)

- SELECT * works, but it quietly makes your API do extra work.
- Fetch only what you actually need.
- SELECT star, SQL query, SQL performance, database optimization, backend development, API performance, query optimization, database queries, software engineering, SQL best practices, backend engineering
- Because it is fetching every column, while your API might need only few of the attributes like name or email. But can few extra column really hurt performance?
- Yes, it is bad because now your database reads more data, transfers more data over network and your application needs more memory, and it gets worse as you use larger js and not text. So what should we write instead?
- Use query like select name and email from user db if you only require this error. This makes your query cleaner faster and less likely to break if the number of column increases.

---

<a id="q-841" name="q-841"></a>
### Question 841: Why can subtle SQL filtering or NULL logic produce unexpected query results?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1405300244793660/)* · [⬆ Top](#top)

- created_at DESC, id DESC makes the ordering stable, especially when multiple posts have the same timestamp.
- But the real issue is still OFFSET.
- Imagine you load the first 10 posts.
- Before you load the next 10, someone creates a new post.
- Now the list shifts.
- So OFFSET 10 may skip a post you never saw, or show a duplicate post again.
- That is why infinite scroll feeds usually use cursor pagination instead.
- WHERE (created_at, id) < (:last_seen_created_at, :last_seen_id)
- ORDER BY created_at DESC, id DESC
- Instead of saying “skip 10 posts”, this says:
- “Give me posts older than the last post I already saw.”
- That small change makes pagination much safer for real-time feeds.
- SQL, pagination, cursor pagination, offset pagination, backend engineering, database, system design, infinite scroll, Instagram feed, SQL bug, query optimization, database indexing, backend developer, software engineering, production bug, feed design, database performance, API design

---

<a id="q-842" name="q-842"></a>
### Question 842: Chairman, can you find bug in this ethical query?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1815679919398665/)* · [⬆ Top](#top)

- This SQL query runs successfully but can still return wrong data.
- The bug is not syntax. It is comparing employees.id with departments.id, even though both IDs mean different things.
- Always compare the actual relationship:
- employees.department_id = departments.id
- SQL bug, SQL interview question, database query, backend engineering, software engineering, SQL joins, SQL subquery, database design, foreign key, primary key, silent bug, coding interview, system design, backend developer, tech interview, SQL mistakes, debugging SQL, developer tips
- Mr. Sir, this query is trying to find all the employers in New York City, but we are comparing employee ID with the department ID which is wrong. So will this query fail or throw an error?
- No sir, this query won't fail or throw an error. It will just return all the employees to Central ID, happens to match with department ID. And how do you fix it?
- Sir, we can fix this by comparing the employee's department ID with the actual department ID or we can use it. Sir, the bug is simple, same column name, but totally different willing.
- That's why Elias and Join saved you from the silent school house.

---

<a id="q-843" name="q-843"></a>
### Question 843: Your database is not always slow. Sometimes your query is just searching without an index. — So what does i...

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1339685034963130/)* · [⬆ Top](#top)

**Full Question:** Your database is not always slow. Sometimes your query is just searching without an index. — So what does index do?

- Indexing helps the database find rows faster, but adding too many indexes can slow down writes.
- database indexing, SQL indexing, backend engineering, system design, database performance, SQL queries, query optimization, software engineering, backend developer, database design, indexes in SQL, SQL performance, coding interview, tech interview, DBMS, data structures, B tree index, engineering concepts
- Mr. Chaman can explain what is database indexing. Sir, now imagine you need to find a topic in a book and if there is no index, you would need to go through page by page to find that topic.
- This is exactly like database scanning every rule. Index creates a separate look-up structure for a given column like email ID or user ID.
- So now instead of scanning every rule, you can directly jump to the record matching. Then should we index every column?
- No, because index makes you read faster, but there also comes with extra storage and miss load on your rights. Also now with every update, insert really too many top data indexes. So when should we use index?
- There is some column where you feed a sort search frequency, for example, if you run queries like 12, user ID equal to 123, then indexing on user ID will make you very much faster.

---

<a id="q-844" name="q-844"></a>
### Question 844: Why does comparing with NULL = NULL instead of IS NULL in SQL return zero rows?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1652023692542531/)* · [⬆ Top](#top)

- FROM employees
- WHERE department_id = NULL;
- Bug: = NULL does not work in SQL because NULL means unknown.
- Correct query:
- WHERE department_id IS NULL;
- Tiny SQL bugs like this silently break your logic.
- [SQL, SQL bug, SQL interview, database query, backend engineering, software engineering, NULL in SQL, SQL NULL, database mistakes, coding interview, backend developer, tech reel, SQL basics, query optimization, debugging SQL, developer mistakes, programming tips]

---

<a id="q-845" name="q-845"></a>
### Question 845: How do you identify and fix N+1 or slow-query database bottlenecks?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1536016654738124/)* · [⬆ Top](#top)

- You’re comparing employees.id with departments.id.
- SQL won’t throw an error because the data types match, but these IDs represent completely different entities.
- Correct Fix (most common schema):
- SELECT e.name
- FROM employees e
- JOIN departments d
- ON e.department_id = d.id
- WHERE d.location = ‘NYC’;
- FROM employees
- WHERE department_id IN (
- FROM departments
- WHERE location = ‘NYC’
- ⚠️ Some people suggest using departments.employee_id instead of departments.id, but that’s only correct if your schema actually contains an employee_id foreign key.
- The real lesson:
- Don’t guess the fix. Understand the relationship between tables first.
- Silent bugs happen when the query is syntactically correct but logically wrong.
- SQL, subquery, foreign key, silent bug, backend, data integrity, SQL joins, wrong column, database design, query optimization, debugging, coding mistakes, clean code, developer tips, SQL errors

---

<a id="q-846" name="q-846"></a>
### Question 846: What is the difference between COUNT , COUNT column , and COUNT DISTINCT in SQL?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1294471649105813/)* · [⬆ Top](#top)

- Most developers think this returns the total number of employees. It doesn’t. 👀
- SELECT COUNT(bonus) FROM employees;
- COUNT(column) only counts rows where that column is NOT NULL.
- So if you have 100 employees and only 70 have a bonus assigned, the result will be 70, not 100.
- To count all employees:
- SELECT COUNT(*) FROM employees;
- One small detail. One very common production bug.
- sql, sql tutorial, sql interview, database interview, sql bugs, count function, count star, count column, null values, backend engineering, software engineering, database concepts, mysql, postgresql, coding interview

---

<a id="q-847" name="q-847"></a>
### Question 847: What is N+1 query problem and how do you fix it?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/977411798392037/)* · [⬆ Top](#top)

- [n+1 query problem, database optimization, sql performance, backend engineering, system design, database queries, sql joins, batch loading, hibernate, jpa, software engineering, coding interview, scalable systems, backend developer, performance tuning]

---

<a id="q-848" name="q-848"></a>
### Question 848: Which one would you choose for booking the last seat on a flight?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/890384574088846/)* · [⬆ Top](#top)

- Optimistic Locking vs Pessimistic Locking 👇
- One says, “Let’s handle conflicts if they happen.”
- The other says, “Let’s make sure they never happen.”
- Simple concept, but it shows up everywhere from social media apps to flight booking systems.
- [optimistic locking, pessimistic locking, database locking, concurrency, concurrent updates, system design, backend engineering, software engineering, distributed systems, transactions, row locking, versioning, sql interview, tech interview, scalability, database design, coding interview, backend developer, software architecture, production systems]

---

<a id="q-849" name="q-849"></a>
### Question 849: Have you ever felt stuck at the junior level, wondering what actually separates a junior developer from a s...

> *Source: [TechWorld with Nana](https://www.facebook.com/reel/1540976651376056/)* · [⬆ Top](#top)

**Full Question:** Have you ever felt stuck at the junior level, wondering what actually separates a junior developer from a senior engineer?

- Writing code that works in isolation is relatively easy. But what happens when your query runs slow in production, or an API call fails silently across component boundaries?
- Many developers stay stuck in junior positions for years because nobody taught them the overarching software development life cycle.
- Senior engineers excel because they see the whole picture—from HTTP protocols and database drivers to version control and deployment pipelines.
- Moving into a senior role isn't just about years on the job; it's about shifting to a senior engineer mindset and understanding how systems connect end-to-end.
- Three years as a junior developer, same title, same salary. This is more common than you think. The problem is not being able to connect the dots. Here's what I mean. A junior writes a function that queries a database.
- It works, which is great. But then someone asks, why is this slow in production? Blank stare, they don't know what happens between their code and the database.
- They don't know there is driver specific to their programming language. They don't know the query uses a database protocol to communicate.
- They don't understand how the database actually receives and processes their request. They learned to write the code. Nobody taught them the big picture of how it works beyond just the code. And this happens everywhere.
- They can build a React form, but don't understand the HTTP request it sends. They can write an API endpoint, but they don't know how authentication flow works. They can push code to git, but have no idea what happens.
- After the code gets pushed to the git repository, senior engineers are senior because they see the complete flow. So if database is slow, they know to check the query structure, the database connection, the network.
- API failing, they trace from the front end request through the back end database response as well as the underlying networking. So they know every piece of the lifecycle. Juniors only know their specific piece.
- So when problems cross boundaries, they're stuck, they're paralyzed. And this is not about years of experience.
- It's about just understanding the big picture, how front end talks to the back end using HTTP, how back end connects database using database protocols, how different components just work together, why certain things are complex.
- Understanding protocols, database communication, version control, and deployment gives you the complete view across the software development lifecycle.

---

<a id="q-850" name="q-850"></a>
### Question 850: Why Can't AI Replace System-Level Debugging for Slow Database Architecture?

> *Source: [TechWorld with Nana](https://www.facebook.com/reel/1012253411696259/)* · [⬆ Top](#top)

- 🤖 Will AI replace developers? Short answer: No.
- Here’s why: AI can write code in 10 seconds, but it solves the wrong problems. It doesn't understand your architecture, database bottlenecks, or your entire system context. 🧠💡
- Writing code isn't where your true value lies anymore—system-level thinking is.
- The software engineers who master system design, software development life cycle (SDLC), and full-stack flow are the ones who will thrive in the AI era.
- Chat GPT just wrote a Python script in 10 seconds. It would have taken you an hour to do the same. So should you be worried? No, because AI solves the wrong problem. Here's what I mean.
- A manager says, our checkout process is slow. Junior developer goes to AI and asks, write me a code to optimize checkout feature so that it's not slow anymore. AI generates code.
- They deploy it, maybe a little bit faster, but still slow. Why? Because the bottleneck was not the code. Maybe it was a database design, like too many queries per transaction.
- Or an inefficient query that was just slow, but junior developer did not know how to check that. They just asked AI to optimize what they could see, which was the code.
- But the developer who understands systems, instead of just focusing on one piece of the puzzle, what do they do? They go and trace the entire flow first. User clicks checkout, what happens?
- Well, frontend sends data to backend. Backend validates payment, queries user database, queries inventory database, shipping database, updates order database. So five separate database calls for one checkout.
- So they realized the problem is not the code optimization. It's the architecture, how the queries are designed.
- So they combine those queries in one, cache the inventory data, batch the updates, checkout, latency is fixed. AI cannot do this.
- Because AI does not understand your specific system or the entire context of your application, unless you provide it to it. It doesn't know your database structure, unless again, you give that input.
- It doesn't know which services talk to which, and it doesn't trace problems across your entire stack. You need to know to think about giving that input to AI.
- So what this means is that the value is not writing code anymore. Because AI can do that now.
- It's understanding where the code fits, why a feature is complex, what the actual bottleneck is, how different parts of your system connect. So AI is a tool, just like a calculator.
- Calculators are faster and math than you are. But you still need to know which calculation solves your problem and same with AI and code. Do you know which engineers will thrive in the AI age?
- The ones who understand the complete system, because they will use AI to write code faster, but they know what to build and why.

---

<a id="q-851" name="q-851"></a>
### Question 851: Why Use Keyset/Cursor Pagination Instead of OFFSET for Deep Pages?

> *Source: [Amigoscode](https://www.facebook.com/reel/1408936937148651/)* · [⬆ Top](#top)

- Page 500 is way slower than page 1. Use keyset/cursor pagination instead: WHERE created_at > last_seen_date ORDER BY created_at LIMIT 20. Constant performance regardless of page number.

---

<a id="q-852" name="q-852"></a>
### Question 852: How Do You Prevent Disasters When Running SQL UPDATE Without a WHERE Clause?

> *Source: [Amigoscode](https://www.facebook.com/reel/2108643499970429/)* · [⬆ Top](#top)

- This is the UPDATE equivalent of DELETE without WHERE. Always run a SELECT first with your WHERE clause to verify affected rows. In production, wrap risky UPDATEs in a transaction so you can ROLLBACK.

---

<a id="q-853" name="q-853"></a>
### Question 853: Why Must SQL Check NULL Values With IS NULL Instead of = or !=?

> *Source: [Amigoscode](https://www.facebook.com/reel/1183992313600605/)* · [⬆ Top](#top)

- You cannot compare with = or !=. Use IS NULL or IS NOT NULL. This query returns zero rows even if there are NULL ages. Every SQL developer makes this mistake at least once. NULL = NULL is also not true — it’s NULL.

---

<a id="q-854" name="q-854"></a>
### Question 854: CDC Change Data Capture is a technique used to capture database changes INSERT — How does it work and what ...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1695817075543658/)* · [⬆ Top](#top)

**Full Question:** CDC (Change Data Capture) is a technique used to capture database changes (INSERT — How does it work and what are the key takeaways?

- CDC (Change Data Capture) is a technique used to capture database changes (INSERT, UPDATE, DELETE) in real time and stream them to other systems without repeatedly querying the database.
- How it works:
- Database → WAL/Binlog → Debezium → Kafka → Consumers
- Common use cases:
- Real-time data synchronization
- Updating Elasticsearch search indexes
- Cache invalidation
- Data replication and analytics
- Event-driven microservices
- Example: When an order status changes in MySQL, CDC captures the update from the binlog and publishes it to Kafka, allowing downstream services to react automatically.
- Key benefit: Near-real-time synchronization with minimal additional load on the source database.
- Interviewer's favourite question is, what is the change data capture, what is the fundamental problem we are solving, I will explain it in a minute First of all, let us understand the fundamental problem Firstly, you have the order of service, which is the data base in which you have some transaction, some data is saved Now, this data base has a lot of dependency, search index is also on the deep Cash is also updated, even in the message broker, even in events This is the responsibility of your application that you have to tell everyone that there is a change in the database This is not the asynchronous, this is the dependency of this service This is the fundamental problem, the application is doing too much and writes only not reliably propagated This problem is solved by the change data capture The responsibility of the application should not be the same, it should be able to tell everyone that there is a change The application works on its own, it has saved the database, it has kept its business logic Now, the committed logs are your right and the logs are there Here, you do a CDC mount, a change data capture, a change data capture of the database is used Read committed changes from the DB log and the connectors that are there, the changes that are there They stream it inside the Kafka and the data that you want from the Kafka should be received The service is updated, Cash is also updated, the analytics is also available, the notification is also available And all this work runs asynchronously, your data is updated, all the data that you have to know is updated As soon as you have updated, a CDC event is generated, the table is there, the operation is there And you read it from DB logs, bin logs or wells, usually asynchronous The consumer should be an idempotent, handle ordering and scheme There is a lot of interesting concept in the CDC By the way, in such interesting concepts, I cover in live classes, you can join live HLD cohort In this case, let's do the preparation of the interview And comment, HLD will be in your DM in a detailed roadmap

---

<a id="q-855" name="q-855"></a>
### Question 855: And if the leader crashes, Who will become a new leader?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/4918664155033678/)* · [⬆ Top](#top)

- How Raft works
- Leader Election: Servers start as followers. If a follower stops receiving heartbeats, it starts an election and requests votes.
- Leader Selection: A candidate receiving votes from a majority becomes the leader.
- Log Replication: The leader receives writes and replicates log entries to followers.
- Commit: Once a majority acknowledges an entry, the leader can commit it.
- Failure Recovery: If the leader crashes, remaining servers elect a new leader.
- In a 5-node cluster:
- Majority (quorum) = 3 nodes.
- Up to 2 nodes can fail while the cluster can still make progress.
- Only one leader can be elected per term.
- Kafka use case: Kafka’s KRaft controller quorum uses a Raft-based consensus protocol to maintain consistent cluster metadata, including broker registrations and partition leadership.
- Key idea: Raft provides consistent, fault-tolerant coordination through leader election, replicated logs and majority agreement.
- The interviewer asked, You have 5 database servers. This is the work of the leader election. There are many servers in distributed systems. But for some work, a leader is chosen. Like, to coordinate database rights.
- Now, there are 5 servers. And the server is a leader. The server is a crash. The other server will be closed to the heartbeat. Now, there will be elections. In the draft algorithm, One server will consider the candidate.
- It will increase its term. And the other servers will ask votes. The majority votes will get, i.e. from 5 to less than less, It will become a new leader. The new leader will start sending the heartbeat.
- And the system will start working again.
- But the real question in the interview is, If two servers are trying to become a leader together, That is why the term numbers, Majority voting and randomized election timeouts are used. This is the leader election.
- A very important concept of distributed systems.

---

<a id="q-856" name="q-856"></a>
### Question 856: But what if you're getting thousands of requests per second?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1169941962041366/)* · [⬆ Top](#top)

- Bloom Filter is a space-efficient, probabilistic data structure used to quickly check whether an element might exist in a set.
- It uses a bit array and multiple hash functions to perform fast lookups.
- Definitely Not Present: 100% accurate.
- Might Be Present: Could be a false positive.
- Time Complexity: O(k), where k is the number of hash functions.
- Space Complexity: O(m), where m is the bit array size.
- Real-world use cases: Redis, database query optimization, cache penetration prevention, duplicate detection, and web crawlers.
- Imagine you're building an application with millions of users. Every time someone signs up, you need to check whether their username already exists. Now, you could query your database every single time.
- That's where Bloomfilters come in. A Bloomfilter is a memory-efficient data structure that quickly tells us whether an item might exist. But here's the interesting part. It gives us only two possible answers.
- Definitely not present, or possibly present. Let's understand how it works. Imagine we have an array of 10 bits, initially all set to 0. Now, we want to add a username, Rahul.
- We pass Rahul through three different hash functions. Suppose they return positions 2, 5, and 8. We simply set those bits to 1. Now, let's check whether Priya exists. We pass Priya through the same hash functions.
- If even one of the resulting positions contain 0, Priya is definitely not present. But if all positions contain 1, Priya might exist. Why only might? Because different usernames can set overlapping bits.
- This is called a false positive. A standard Bloomfilter can produce false positives, but not false negatives. Now, where is this useful? Imagine a user requests a product that doesn't exist.
- Instead of repeatedly hitting the database, we first check the Bloomfilter. If it says the product is absent, we skip the database look up entirely.
- This helps prevent cache penetration and reduces unnecessary database load. Bloomfilters are also used in databases, storage systems, and distributed applications. So remember this one rule.
- Definitely not present, or possibly present. That's Bloomfilter. Explain simply.

---

<a id="q-857" name="q-857"></a>
### Question 857: Interviewer's favourite question, CDC, Change Data Capture What's the problem of Fundamental?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1850086639315005/)* · [⬆ Top](#top)

- Change Data Capture (CDC) captures database changes (INSERT, UPDATE, DELETE) and streams them to other systems in near real time.
- Top 5 Use Cases
- Database → Elasticsearch: Automatically update search indexes when product data changes.
- Database → Kafka: Publish database changes as events for other microservices.
- Database → Data Warehouse: Sync transactional data to analytics systems.
- Cache Synchronization: Update or invalidate Redis cache when database records change.
- Database Migration: Replicate changes from an old database to a new one with minimal downtime.
- Example (E-commerce):
- Order DB → CDC (Debezium) → Kafka → Inventory Service / Analytics Service
- Key benefit: No need for application-level event publishing or continuous database polling.
- I'll explain it in a minute First of all, let's understand Fundamental Problem Take the order of service In which he has transacted something in database He saved some data Now, this database has a lot of dependency Search index is also on dp Cash is also updated Message broker also goes to events Some of your application's responsibility That they have to tell everyone That there is a change in database here That is not asynchronous This is a service dependency This is a fundamental problem The application is doing too much And writes only not reliably propagated This problem is solved Change Data Capture That the responsibility of the application should not be there To tell everyone that there is a change The application works He saved the database He kept his business logic Now, the committed logs Your right and your logs On the other hand, you mount a CDC Change Data Capture Debacy of Red Hat A change Data Capture You use it Read committed changes From the db log And the connector The changes They stream it In the Kafka And in the Kafka All the services that need that data They are all available Service updates Cash updates Analytics are also available Notification is also available And all this work is synchronously running Your data is updated All the services are found As soon as you have updated A CDC event is generated That there is a table There is an operation And you read it With db logs Bin logs or wells Usually asynchronous Tonsumer should be Item put and handle ordering And scheme A lot of interesting concept It is a CDC I cover such interesting concept In live classes I cover it You can join You can join live And in this In interviewee And comment And in detail I will be in your DM

---

<a id="q-858" name="q-858"></a>
### Question 858: How do you solve the outbox design pattern?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2521122695078708/)* · [⬆ Top](#top)

- The interviewer asked how to solve the outbox design pattern and how to solve the fundamental problem. If you don't know the answer, then I will explain it in a minute. Manli ji, you have an order service.
- It is working for two days. Some are saving in the database and some are publishing an event. These are two separate things. This is a part of a transition and you are publishing an event.
- Manli ji, your database has been saved in the order. But this order service got crashed in the time of the event. So, first of all, you have saved an order and you have been crashed in the time of the event.
- So, what is the problem? Your right is successful in the database. It is not an event published, due to which there is a dual right problem and the database is entry. But the event has not come.
- These two parts are saved in a database and you will publish an event. This is the part of a transition. You also have to update your order table. You will publish an event instead of publishing an outbox table.
- What is your event, what is the payload, and all that. And you will work out the outbox, which we also call Relay. You will try to send the time to the event and try to send it.
- And at least once the delivery will guarantee that you should go to the event. The same thing is happening here. You have opened the transaction. You have saved the order and published an event.
- This is the part of the transaction. The atomic statement has been made. So the fact is that we will never lose our things here. The order will also be saved in the event. This is the part of the outbox design pattern.
- I cover the same concepts in detail. I read all the concepts of the system design in my life code. You can join us from the beginning to the end of the 14th. Many people have joined us. Comment in the next road.
- All the details will be in your DM.

---

<a id="q-859" name="q-859"></a>
### Question 859: hayagar thumare micro service ke fundamental v kye hai to thumare har jaga yushu ho gha sistan design to......

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1690304832435431/)* · [⬆ Top](#top)

**Full Question:** hayagar thumare micro service ke fundamental v kye hai to thumare har jaga yushu ho gha sistan design to... — How does it work and what are the key takeaways?

- hayagar thumare micro service ke fundamental v kye hai to thumare har jaga yushu ho gha sistan design to khafi door ki baathe uske interviews karek karna micro service ko master karena bhaathe asaan hai ye ek menne free resorts sum sabki liye bhanadia hai jis ke andar thum skrat se fard parsakhto micro service kye sa ek mono lit ko micro service me karnvart kareta hai kye hake hafamus pattern sotin saga pattern kye haaut hai change data capture kye haaut hai kye sa kye bhai DB separation kareta hai sharding kye sa use kareta hai outbox pattern kye sa use kareta hai sari information is resorts ke andar hai free me available hai sotum read karsakhto is me illustrations bhanadia hai jis kha use karek thum batter tali ke samasakhto micro service ka architecture comment kadoo micro service sari detail tumare dm me ajan ki follow jaarur kare le na ye resorts kafi important hai read karene ka bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe bhaathe

---

<a id="q-860" name="q-860"></a>
### Question 860: datea-based Shardeng & Partitioning interviewee question is very fundamental if you don't find out or do no...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2504987329983565/)* · [⬆ Top](#top)

**Full Question:** datea-based Shardeng & Partitioning interviewee question is very fundamental if you don't find out or do not I've not come to tell you what does partitioning means partitioning means that your database is a table in which a lot of queries are being made It's down from the database with the performance what do you do?

- Partitioning vs sharding difference
- Break that table in different tables and save it in that database with which your search speed increases and manageability is increasing Now what is the sharding?
- Sharding is on the database level that one database is not able to handle your load then you have to use multiple database So your load is the database You are sharing different databases that by database 1 you can store the database of users database 2 you can store the database of users So you are actually partitioning the database level you are dividing the database level multiple databases are horizontally scale This is called sharding Partitioning at a 1db level Sharding is at a multiple db level So if you have understood then comment and like the video Share it with your friends

---

<a id="q-861" name="q-861"></a>
### Question 861: First of all, let's understand, what is the number of cases?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2011889859526859/)* · [⬆ Top](#top)

- Kafka Consumer rebalancing ✅🚀
- There are a lot of topics for you. What is the topic? The logical grouping of partitions. Okay, what is the partitions? There is a story on the disk that your messages are stored. Now, Mr.
- Manli, you have a topic, the payment event name, which is three partitions. And one is a consumer. This is a notification worker, which is one consumer. So, the three partitions will be consumed again and again.
- Because your messages are stored here. So, one by one, your one consumer will basically consume it. Now, Mr. Manli, you have seen that there are a lot of loads of loads. We need two consumers.
- As we add a new consumer here, then we call it Rebalancing. Rebalancing is not necessary. Because your partitions, the mapping that was used with the consumer, the mapping should be changed.
- So, it is now the new consumer's new worker. Since you have added the new worker, then these two partitions will be used with the consumer. The remaining partitions are used with the consumer too.
- So, first of all, there were three loads here. Now, this load is a little distributed. If you add one more consumer, then it will be rebalancing again. The mapping is the change of the partitions.
- Partition 0 is here, Partition 1 is Partition 2. Partition 1 can be consumed by one consumer. In the group of consumer, multiple consumer groups can be formed. But in one consumer group, one consumer can consume it.
- Partition 0 is consumed by this Partition 1. This is not possible. Partition 0 is consumed by this as well as this. This is a problem because the order of the order is ensured at the partition level.
- So, the mapping is done here. The rest of the consumers will keep it empty because one to one mapping is already done. Now, if you start leaving the consumer, then the rebalancing will be done again.
- Suppose you have three consumers. Now, this consumer is down. So, again, it will be rebalancing because there is nothing for the partition. So, if you want to assign this to anyone, then the process is rebalancing.
- The rebalancing of the consumer is the coordinated process of redistributing topic partitions. Topic partitions among the active consumers. Among the active consumers.
- The trigger is how the rebalancing start when a consumer joins or leaves or group crashes. So, for such interesting videos, follow me. I will put such a system design interview specific content.
- If there are live cohorts, you will get all the details here. Follow, do it.

---

<a id="q-862" name="q-862"></a>
### Question 862: Consumer Rebalancing : — Rebalancing, why is it important?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1066416039548520/)* · [⬆ Top](#top)

- Kafka consumer rebalancing is the process of redistributing topic partitions among consumers in the same consumer group when consumers join, leave, crash, or partitions change.
- During rebalancing, Kafka reassigns partitions so the workload remains balanced across active consumers.
- Consumers Rebalancing is a very important topic, I will explain it in a minute. First of all, let's understand what is the broker. The broker is very busy with topics.
- What is a topic is the logical grouping of partitions. The partitions are on the top of the list, where your messages are stored. Now, you have a topic, the payment event name, where there are three partitions.
- And one is the consumer. This is the notification worker, which is the one consumer. So, the three partitions will be consumed again and again. Because your messages are stored here.
- So, one by one, your one consumer will basically consume it. Now, you have seen that there are a lot of loads of loads, we need two consumers. As soon as a new consumer is added here, this is called Rebalancing.
- Because your partitions, previously, the mapping was with the consumer, the mapping should be changed. So, now, it is a new consumer to bring a worker.
- Since you have added a worker, then these two partitions will be with the consumer. The remaining partitions are with the consumer. So, first there were three loads. Now, this load is a little distributed.
- If you add a consumer, then it will be rebalancing again. The mapping is the change of the partitions. Partition 0 here is Partition 1 and Partition 2. A partition can be consumed by one consumer.
- It can be a group of consumers. Multiple consumer groups can be grouped. But one consumer group can be consumed by one consumer. Partition 0 is consumed by this Partition 1. This is not possible.
- Partition 0 is consumed by this as well as this. This is a problem because the order of the kaf is ensuring the partition level. So, the mapping has been made here. The rest of the consumers will remain empty.
- Because one to one mapping has already been made. Now, if the consumer starts leaving the mapping, then the rebalancing will be done again. Suppose you have three consumers. This consumer is now down.
- So, again, it will be rebalancing because this is nothing for the partition. So, if you want to assign this to anyone, then the processing process will be rebalancing.
- The rebalancing of the consumer is the coordinated process of redistributing topic partitions. Among the active consumers. Among the active consumers.
- The trigger is rebalancing start when a consumer joins or leaves or group crashes. So, for such interesting videos, follow me. I will add such a system design interview specific content.
- All the details will be included in the live co-head. Follow.

---

<a id="q-863" name="q-863"></a>
### Question 863: Partitioning and sharding difference is not known to many people Let me explain it in a minute Partitioning...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1659562375585375/)* · [⬆ Top](#top)

**Full Question:** Partitioning and sharding difference is not known to many people Let me explain it in a minute Partitioning means You have a database Let's say you have a year's full database You have divided those database in small sections You have divided in small parts Like January's data, FAB's data, March's data Let's talk about this process partitioning So splitting a large table data set into smaller parts inside the same database After splitting, you have to save the same data inside the same DB Let's talk about partitioning What happens in the sharding is that you have to divide the database The division of the database will be stored in multiple DB You have stored the data for a year, two months, two months, two months So you have divided the data You have stored it in different DBs What is the difference?

- You have a limitation Suppose you have 50 GB You have to store the data in FAB's data So that you can expand it Okay, splitting data across multiple database server nodes As you have a lot of users First, a million users in this DB Now your database is increasing So you have bought the other database Then you have bought the third Let's talk about the horizontal scaling of the DB Let's use the partition Because our query performance is good There was a lag here I divided it in small rows So your search is increasing Easier data management is easy And I save a lot of large database So that you can store a lot of large tables The advantage of the sharing is the horizontal scaling Now you have the infinite amount of capacity To store your data Distributed load handle can be handled Handle massive traffic load Now infinite amount of data can be stored Sharding across multiple DBs You division within a single DB Follow the interesting videos And do like Comment and tell us which topic you want the videos

---

<a id="q-864" name="q-864"></a>
### Question 864: What is Hands-on Exercises in the HLD Cohort, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2566851413760517/)* · [⬆ Top](#top)

- Put system design concepts into practice with hands-on exercises on:
- Elasticsearch
- Database sharding
- Load balancing
- Consistent hashing
- Database replication
- And more, throughout the live HLD cohort.
- In the design of the system, if you exercise hands on it, you will get a better understanding of it. As you can do the implementation of the Redis, which can run all the commands of the Redis in the Docker.
- You can see the implementation of the law, how the consumer is partitioning, how the consumer is balancing, how all the things are managed.
- You can see the exercise of the elastic search, how the elastic search handles the fuzzy search. You can exercise the DB Sharding, which you will be able to understand about DB Sharding.
- You are distributing the load on three postgres equal instance. I do all the practical exercises in my life. You can join my course with practical approach in the live system design design.
- There are a lot of limited speeds in it. The weekend batch has been launched, so you can master the system design in your free time. All the details are available in the bio and the system design will be in your Dm.

---

<a id="q-865" name="q-865"></a>
### Question 865: What is check bio for details, and how does it work?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2562109980896214/)* · [⬆ Top](#top)

- If you exercise in the system design, you can practice more and get the information like you can do the implementation of the redis which can run all the commands in the Docker You can see the implementation of the Kafka How the Kafka has a consumer partitioning How the consumer is balancing How all the things are managed You can see the exercise of the elastic search How the elastic search handles the fuzzy search And you can exercise the DB Sharding By which you can understand the DB Sharding You are distributing the load on the three postgres equal instance I do all the practical exercises in my life So you are in the interest of live system design From practical approach So you can join my course There are a lot of limited streets in it We can't batch launch So you can master the system in your free time And from practical approach all the things are learned All the details are available in the bio And the command and the system design All the things will be in your Dm

---

<a id="q-866" name="q-866"></a>
### Question 866: Live Demo of database sharding — Like why some concept is used?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1560586252752432/)* · [⬆ Top](#top)

- I have implemented the database sharding in my local host. I have spin up three postgres SQL on Docker and running a script, which is pushing like 20 to 30 records and based on those records key value.
- The value is routed towards the correct shard. So this is a live demo of sharding which I've done in my recent HLD live cohort.
- So you can join these live cohort where I do these things implementations so that you understand things in a really actual level. Why this concept is needed? All those fundamentals we will be discussing.

---

<a id="q-867" name="q-867"></a>
### Question 867: Thundering Herd is a system design problem where many requests/processes simultaneously try to access the.....

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2835871343456856/)* · [⬆ Top](#top)

**Full Question:** Thundering Herd is a system design problem where many requests/processes simultaneously try to access the... — How does it work and what are the key takeaways?

- Thundering Herd is a system design problem where many requests/processes simultaneously try to access the same resource when it becomes available, causing a sudden traffic spike and potentially overloading the system
- Cash expires Rs. 1000 and requests are directly coming to your DB for the same query. This problem can slow down your DB and crash sometimes. According to Man, it is a popular product.
- In Cash, you have stored it in a 5-minute TTL and put it in a store.
- As it is going to be a 5-minute TTL expire, since it is very popular and if it expires at the same time, you will be able to access all the requests that you have received from Cash.
- This problem is called Thundering Heart. You can attack all the requests on your DB and you can be overwhelmed by your DB. This problem can be solved in three ways. The first is request qualsing.
- You can send all the requests on the DB for all the requests. You can send all the requests on the DB for all the requests that you have received from Cash. And the remaining remaining requests will be asked for Cash.
- The second is the early or probabilistic expire. As you are going to be an expire, you will predict that you will re-fresh it because its demand is higher. So, you will be running like an expire, let's say 55 seconds.
- Then you will re-fresh your query and generate a query. So, by such an interesting topic, we cover all the slabs in the live co-hut of the system design.
- You can join live co-hut which we read in detail and prepare for the interview. The batches will start on this month-hand.

---

<a id="q-868" name="q-868"></a>
### Question 868: 1,000 people are trying to book a seat in the same second What will be done in this situation in database?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1614820290264615/)* · [⬆ Top](#top)

- This is a fundamental problem of concurrency There are two ways to handle this Optimistic locking and pessimistic locking Pesimistic locking means The first is the conflict of the mind Whenever a user reads a word, he reads it The database locks that word The second user will wait till the first user finishes Optimistic locking means The conflict of the mind will be rarely So don't lock the lock When the final work will be done, we will check because there is no problem So what is Optimistic locking?
- Let's keep the version number in the row When you update it, check the version When we read the version And the version of now is the same Because if it is different, it means that someone else has updated Then we try again and try again So when should we use it?
- Optimistic or optimistic? Optimistic or optimistic?
- It is a rare chance for a lot of people to fight for it Like your profile is updated Basic, basic, editing, crud operations is kind of things But when the booking system is the type of thing We will use the pessimistic locking Because you can make the conflict of the mind So I cover all these things You can join in your life in your life That is the start of the rest month and per day

---

<a id="q-869" name="q-869"></a>
### Question 869: The connection is down here, what will we do in servers?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1319471233458791/)* · [⬆ Top](#top)

- Foundation of System Design
- The system design is the foundation of the cap theorem. The cap theorem says that in case of network partition, network partition is the same. We have to choose between either consistency or availability.
- We do not choose both. The logic database is A, the database is B, the database is C, in different zones. The head is down here, the server is down.
- As soon as there is a connection failure, the bomb is killed, the Iran net is gone. The thing is that the 100 is updated here, 50 is still data. The 100 is also 50. If we do 100 data, the consistency will break.
- The system will not be consistent. If you do not do the service, you will say that the Iran net is killed. Availability is compromised. This is the problem.
- Consistency, availability and partition tolerance are only available here. You will be able to choose between consistency and partition tolerance. Availability is not available here. This is the cap theorem.
- If you liked the video, then like it. Comment it. I will send free resources. Awesome resources will help you in your preparation. See you in the next video.

---

<a id="q-870" name="q-870"></a>
### Question 870: What is the system where eventual consistency is important?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/859060309817736/)* · [⬆ Top](#top)

- People My Age Are Doing Backflips... I'm Just Trying Not to Pass Out Getting Up 😂💀
- If you are looking for a job or are doing a switch, then this subject will never leave you behind. This is the name of the subject, the system design. There are 10 such concepts, if you master them, then you understand.
- Your 80% concept is ready. Save the video, I will explain it in 30 seconds. First of all, you read the cap, you understand the trade-off, consistency, availability and partition tolerance.
- After that, you understand what is consistency, what is strong consistency and eventual consistency. First of all, how to do distributed transactions? What is the concept of algorithms?
- You understand what are the applications, what are the master slave architecture? Then you find the idea, what is the rate limiting? What is the rate limiting? How to use token bucket, how to use algorithms?
- What is the leak bucket algorithm? Then you understand what is the scale ability? What is the horizontal scaling, vertical scaling? What is the carding and partitioning?
- What is the difference between reverse, proxy and proxy? Then you understand what is the difference between the database, design and SQL, no skill. When you want to use SQL, when do you want to use it?
- Then you come to use your topic message cube, producer and consumer to separate it, decable it So that they both then can work in its scale, use a half-time, use it in the rabbit time, What is the model of Pub?
- What is the message used? What are the arsonities or the intervals of the fax? What are the offset?
- All these things come within the very exciting subject of the system line of the system, If you want to master this subject, then it needs bakstery and structure, and it needs a detailed resource, where do i design it?
- For that, comment that why you are learning system design. I will send it to you. Don't forget to follow the resource. Your DM will come. I also need some benefit to help you. I will meet you in the next video.
- Bye bye, take care.

---

<a id="q-871" name="q-871"></a>
### Question 871: How will you handle the conference?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1419716693527570/)* · [⬆ Top](#top)

- Amazon's HZ2 interview experience was written. The first question was asked from DSA. The first question was the top frequent elements. The second question was the longest sub-string without repeating characters.
- HLD has been asked that by designing e-commerce product search system. e-commerce product search system is to be created. You should have an inverted index idea. You should have a caching layer.
- You should have a latency layer. You should have a data by sharding for product category. Paisination handling. Handling type of suggestion. All these things you have to mention. You should have an LLD round.
- You should have a card system in which you should have an inventory management. You should have an add, remove operations. You should have a stock validation. How will you solve the conflict?
- Shashan Persistence, card expiry. You should have a cross-course question. How will you oversell? How will you use the design and patterns? If you are struggling, I can help you. My life is going on.
- You should have a join. You should have a join. Check out the link in the description. Comment on this interview. I will send it to you in the interview.

---

<a id="q-872" name="q-872"></a>
### Question 872: How to beat 99% of cyber job applicants — What is availability?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1717090175921172/)* · [⬆ Top](#top)

- Most people apply the same way and get the same result. Here’s what to do differently.
- The design concept of this system is very important. If we make any distributed system, then we need this concept. I am talking about the cap theorem.
- If we have to understand the cap theorem, then there are three things. Consistency, availability and partition tolerance. First of all, we talk about consistency.
- Consistency means all nodes will see the latest, right or an error. Suppose you have multiple databases, which have 50 value. Does everyone see the same value, read, read, read, all 50.
- Let's say some node has decided that I will update it on 100. So, as soon as the update is successful, the node should also see 100. They should not see the latest or previous value.
- This is possible when you have multiple databases and replications everywhere. Okay, in replication, there seems to be time. That time, it was said that the data is consistent.
- If the update is 100 to command is successful, then all the node B, C, D, which should see the updated right. They should not see 50, they should see the updated. All nodes see the same data at the same time.
- After a right, every read should be the same data. Like bank operations, inventory system, scoreboard, all kinds of consistent systems. Let's talk about availability.
- The meaning of availability means that no node is requesting it. It will get a response. The response is wrong, how is it? It should not be like that, that the server is down. This is the foundation of availability.
- The meaning of availability is that every request gets a response. Either correct data or slightly older data. But it should not be like that, in response, you have an error. Brother, you can't talk to your server.
- This is not possible, availability means that I have seen it. Brother, Instagram is running. My likes are not getting updated, but I have seen Instagram running. Now let's talk about partition tolerance.
- You have a cluster of nodes. 1 and 2 are your servers. This is zone 1, let's say this is in India. This is your US server.
- Partition tolerance says that brother, as a reason, if there is a disconnect, then your system should not work. It should not be like that, that the entire system is covered.
- One place, server is closed, the entire system is down. It should not be like that. In the distributed system, there are thousands of servers. There will be some mistakes, there will be a cable card.
- Now let's talk about the cap theorem. The cap theorem says that in case of network partition, network partition will be there. We have to choose between either consistency or availability. We do not choose both.
- The logic database is A, database is B, database is C, Different in different zones, you have connected it. From here, your server is down. Like there is some connection failure. Brother, you have killed the Iran net.
- Is it in sync here, here is 100, here is 100, The update is 50, here is 50. So, there is still data, there is still data, there is 100. Here is 50. But here is connection down. What will you do in servers?
- We serve 100 data, then consistency will break. The system will not be consistent. If you do not serve, you say brother, the error is down. Iran has killed it. So, availability will be compromised.
- So, this is the problem. Consistency, availability, and partition tolerance only. So, you will only choose between consistency and partition tolerance. Or availability. You cannot choose both. This is the gap theorem.
- If you liked the video, then like it. Comment it. Give free resources. I will send awesome resources in your preparation. I will get a lot of help. See you in the next video. Bye.

---

<a id="q-873" name="q-873"></a>
### Question 873: Double booking problem in the design of the system is very important and it asks you in the interview I wil...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2500294760479137/)* · [⬆ Top](#top)

**Full Question:** Double booking problem in the design of the system is very important and it asks you in the interview I will explain in 30 seconds what are the problems and what are the solutions So, let's book a movie ticket Multi-pal user book the same seat if you book it with the same A1 So, if you don't use the locking mechanism, then the same seat will be booked And in the hall, I will go and lie down So, what is the flow of this?

- First of all, when you have a seat, a seat is a state of the seat It can be available, this seat So, first of all, if you book the three-know-how, then first of all, they read that the seat is available or not Okay, they read the three-know-how They update the three-know-how, and the system has no proper locking So, the issue will be checked, and the update is not atomic You checked and the update is not atomic It has become a race condition Two prevent double locking We must ensure the check and update happens automatically So, there are two types of locks First of all, pessimistic locking Negative human, what if a zoom conflict will happen This lock will be considered as a conflict Whenever I do something, I will acquire the lock first After that, I will do something That is pessimistic behavior So, before updating, what do we do?
- Select start from seat, where seat ID is a one, then update it, then lock it and then it will be What happens in this situation?
- The other people who are trying, the user, the user, the user, the three who are trying They will see the database lock, which is a particular row The whole row will be locked Okay, what are the pros and cons?
- Very safe, retry not needed What do we have to wait for?
- Lock is an expensive task, it can reduce performance and deadlock Now, let's talk about the optimistic locking The meaning of the optimistic is positive human It is thought that the world is very beautiful And there will be no conflict here What if a zoom conflict is rare?
- When the conflict will be handled, when the conflict will be, then it will be seen Okay, let's do what our database is In our columns, we add a version name This version is very useful Let's use it and decide whether the data is done Single SQL statement is available in your atomic Update seats are set, the version is going to increase And the version you checked When you read the version 5, when you update it, then it should be the version 5 If it is like this, then your locking will be, your booking will be, There is also corrupt thing So this version will be used for updates, and it will be designed here User 1, read version 5 User 2 also read the same User 1 update, update atomic statement, version 6 User 2 tries update version 5 fail The optimistic locking, it is seen in the update time That brother, there is no data, he has not read the book There is a airline that works on optimistic locking, bank that works on pessimistic One more problem comes, when you book a hotel, then it is waiting time of 5 minutes How to implement it?
- I will tell you in the next video If you want the full resource, then follow me Then comment, and think about your thoughts I will send you free resources and LLD road

---

<a id="q-874" name="q-874"></a>
### Question 874: It is tightly coupled with MySQL database class What is the purpose of tight coupling?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1209336228046506/)* · [⬆ Top](#top)

- Trust the process your parents only want the best for you 🫶🏼
- Now let's talk about the last solid principle which is the dependency inversion principle You have a MySQL database which is made of which has a function called save name You have a user service which is using MySQL database Now in this particular code, what is your user class?
- You have to use the second database of MySQL You have to use PostgreSQL, Sandra, or any other database You have to modify this class which will be the first principle of your own The user service will have to change it here So this is the reason why you do this The classes that you are using are not dependent on concrete implementation Classes should depend on abstraction So what will you do if I have to convert it?
- I will make a database interface, I will make a general database, save function Now I have to make mySQL database, it will implement the database If I have a new database and postgreSQL, it will implement the database So look what I have written here in the user service I have written a database, I have not made a hard code, I have not made a tight coupling with PostgreSQL I have made a tight coupling with MySQL I have written a database which is an interface So in this code, you will need to change any database based on a new type of database What will you do?
- You will implement this database And here, as a dependency, you will pass it in this constructor So how will you use this code?
- You will make a instance of your database Which is the MySQL you will pass in Now when you pass it in the user service database You can pass the object creator on this type of database So you have injected your dependency on runtime behavior So this is a very good example of runtime polymorphism So let's look at the form of dependency inversion Business logic which is high level code should not be tightly coupled to implement low level code It is a very easy and extendable app OCP plus DIP is a clean design So as you know, LLD is very important to be an SD2 And double your package So it is not without LLD If you want to master it, I have made a solid resource Comment it, follow LLD I will send you the resource and help you in your SD2 journey I will see you in the next video, bye bye, take care, Namaskar

---

<a id="q-875" name="q-875"></a>
### Question 875: What is the gap in the system design?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1617857135874130/)* · [⬆ Top](#top)

- Before understanding, why is gap in the system? Is gap in the system distributed underlabel? Network partition is always underlabel.
- Network partition means that the nodes between them will always be a combination of the nodes. Network partition is very important. What is partition tolerance?
- The distributed system is very underlabel in terms of network connection. There will be a lot of nodes between them. Network disruption will be there.
- The partition tolerance ensures that in case of network drop, your system continuously works. What is availability? What is availability? What is availability? What is the availability?
- What is the situation with the system? The system is responding. What is the response? Why is the response still? Why is the response not old? Why is the answer not old? But I am getting the answer.
- That is the property of a system which is availability. Consistency means that the person has updated something here. The person should also see the same thing at the same time.
- Two nodes trying to interact with your data should see the same value. If the same value is being seen at the same time, then your system is consistent. These three properties are established between them.
- The network partition is not played with it. Network partition will be within the system. Your system will need network tolerance. If network partition is there, then we are not able to talk about these two nodes.
- We can guarantee this in two instances. Let us understand the example. Let us understand the network partition. Network partition is not able to talk about the node. The data will not be updated right.
- If I want to guarantee the availability, then the person will read it. He will get the data A. But the person will read it here. He will get the same data. Because between these two nodes, the data exchange is not there.
- If you want to guarantee the availability, then we will be able to say that the availability is guaranteed. But the consistent data is not there. The network partition is now in the same condition.
- The server is not able to talk about the server. So in that case, your bank will be closed. In that case, there is no response. In this case, the consistency is followed. So he will return the error. The server is down.
- So these two things. So let us see the bank servers are down. They are working on a consistent system. The ticketing system is very big for which the system is very big. The ticketing system is not double booking.
- E-commerce platform is not open for one thing. Financial system, bank system, and the transaction of money is going on. Consistency is very important. Availability by social media.
- One person is watching a second person for 10 minutes. Two minutes after watching. So there is no problem. It is fine. Okay. Social media is running. There is no consistency there. Availability is not there.
- I will not be able to say that I have closed the Instagram for 10 minutes. If you want to know about the cap, then comment on the design design design design. I will send you the detailed road in detail. And follow me.
- I will meet you next time. Bye bye.

---

<a id="q-876" name="q-876"></a>
### Question 876: What happens to single-tone design pattern?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/892087806661036/)* · [⬆ Top](#top)

- Singleton design pattern
- The first design pattern we are going to study is the single-tone design pattern. I have to understand that what is the need for it.
- So, there are some applications like your thread pool, your caches, logers, configuration management, your database. There is a need for it to be used as an instance.
- If multiple instances are used, then there are some problems. Problems can be that your inconsistent behavior can be overused. Your program will run into issues. Problem is, how should I avoid it?
- I am sure that I should only have one object in the whole program. How should I ensure it? The solution of the same problem is your single-tone design pattern. Single-tone design pattern is a creational design pattern.
- That guarantee is that class has only one instance and provide a global point of access to it. As soon as the requirement of their system is centralized, where they can manage that same single-tone design pattern.
- There are many ways to implement single-tone. The first way is to initialize the lazy initialization. In the initialization, we have first created an instance. Our constructor has marked the private.
- We checked the first instance variable null. If null means it is not created, then create it. Next time, if someone calls it, then the instance will not be null. Your existing object will be written only.
- We have ensured that no one will be able to use the same object. This is lazy initialization. Because this thread is not safe. Multiple threads can be created by using one. Multiple objects can be created.
- The next implementation is thread safe. If multiple threads are also here, then there will be no issue. Because we have used synchronized keyword. Synchronized keyword can be created in one block.
- Whenever any function calls this gate instance, then it will lock. What will happen to our performance will be slow. Now, the best way to implement single-tone is to double locking algorithm.
- We have to check whether the synchronized keyword is costly. We checked the first instance null. If the instance is not null, then we will talk about synchronized.
- If the instance is already created, then there is no need to lock it. We should simply return it. We have synchronized it a little. So, we will double check it.
- Because there are instances, it is not null, it is not null. That's why it is called double check. If you are doing SG2 preparation, then you cannot miss this resource. You will ask questions in your interviews.

---

<a id="q-877" name="q-877"></a>
### Question 877: What is the point of tight coupling?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1744975352842321/)* · [⬆ Top](#top)

- Now let's talk about the last solid principle, which is the dependency inversion principle. You have a MySQL database which you have created which has a function called save name.
- You have to use the second database of MySQL or PostgreSQL or sender or use something else. You have to modify this class which will be the first principle of your own. The user service will have to change it here.
- So this is the reason why you have to do this. The classes that you have are not dependent on concrete implementation. Classes should depend on abstraction. So what will you do if I have to convert this?
- I will make a database interface, simple, and I will keep the standard database. I have created a save function. Now I have to make mySQL database. If you have a new database, then you have PostgreSQL.
- You have to implement it. So look at the user service. I have written a database. I have not made a hard code. I have not made a tight coupling with PostgreSQL. I have written a database which is an interface.
- So you have to change any code from a new database. What will you do? You will implement this database. And here, as a dependency, you will pass it in this constructor. How will you use this code?
- Simple, you have made a database instance of this database. Now if you pass it in the database, then the user service is going to the database. You can pass the object creator here. So you have injected your dependency.
- You have changed the behavior of runtime. So this is a very good example of runtime polymorphism. So let's look at the formal definition of dependency inversion.
- Business logic, which is high level code, should not be tightly coupled to implement low level code. It is easily extendable. OCP plus DIP is clean design.
- So as you know, LLD is very important to build an SD2 or a package. If you want to build an SD2, then it is not without LLD. If you want to master it, then I have made a solid resource. Comment, follow LLD.
- I will send you the resources and help you in your SD2 journey. See you in the next video. Bye-bye. Take care.

---

<a id="q-878" name="q-878"></a>
### Question 878: And Raju, who are the questions in the interview?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1366058257789862/)* · [⬆ Top](#top)

- ACID Properties
- Raju, I asked you about the asset properties in the interview and I didn't tell you. So you rejected me. Brother, don't worry. I'll remember them in a simple way. Look, brother.
- The asset properties ensure that transactions are safe and reliable in database. That means, the amount of the asset is not that good. The amount of the transaction is not that good.
- Or, the amount of the bank transfer is not that good. So, the amount of the debt will be rolled back. After the transaction, the database should remain in a valid state.
- If the account is paid, then the other account should be added. The money should not be paid. Three, isolation. Multiple transactions should be running together. So, one should not affect the other.
- The transaction should be like this. The transaction is independent. Four, after the transaction, the data is permanent. The power cut or the crash will also be safe. Raju, now you understand.
- Comment, interview and brother will send a list of common interview questions which are frequently asked in the back-end and system design interviews.

---

<a id="q-879" name="q-879"></a>
### Question 879: So this is the answer to the user's microsecond?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/734134285842912/)* · [⬆ Top](#top)

- Elasticsearch’s distributed architecture enables it to scale horizontally and handle large amounts of data efficiently.
- It achieves this through a cluster of interconnected nodes, data organization using indices and documents, and data distribution through sharding and replication
- Raju, what is the elastic search? Brother, this is a lot of search engines. Like find a product on Amazon or filter a movie on Netflix. All of them are on it. Is it database? No, but Json stores data in format.
- And the main task is text search. That too real time. How fast? Because he uses inverted index. Every word's position is mapped first. So search is a single test. How is the query? Not SQL.
- Match term filters aggregation is in all of them. It can handle a big system. It is distributed, it can be distributed, it can be distributed with a sharp and replicated scalability. Yes brother.
- The elastic search means speed, scale and smart search. If you are the first to find the biggest guidance, then where will you get the biggest guidance? Follow the brother and follow it. Thank you very much.

---

[⬅ Prev: Page 8](02-databases-sql-nosql-query-optimization-p3.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 10 ➡](03-caching-redis-high-performance-storage-p1.md)
