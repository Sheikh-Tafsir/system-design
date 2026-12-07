<a id="top"></a>
# 6. Authentication, Authorization & Cybersecurity (Part 2 of 3)

[⬅ Prev: Page 16](06-authentication-authorization-cybersecurity-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 18 ➡](06-authentication-authorization-cybersecurity-p3.md)

- **Page:** 17 of 33 | **Questions:** `Q1365–Q1464` (100 Q&As)
- **Topic Parts:** [Part 1 (`Q1265–1364`)](06-authentication-authorization-cybersecurity-p1.md) · **Part 2 (`Q1365–1464`)** · [Part 3 (`Q1465–1466`)](06-authentication-authorization-cybersecurity-p3.md)

<details>
<summary><strong>📑 Questions on This Page (Q1365–Q1464)</strong> — click to expand jump links</summary>

1365. [Question 1365: Answer Simple + Powerful — Problem at Scale?](#q-1365)
1366. [Question 1366: Secrets Management and Automated Dual-Key API Rotation](#q-1366)
1367. [Question 1367: What happens when you click "Login"?](#q-1367)
1368. [Question 1368: Securing Exposed Admin Dashboards with Auth, Non-Guessable Paths, and Audit Logs](#q-1368)
1369. [Question 1369: Securing Firebase Cloud Functions That Use the Admin SDK](#q-1369)
1370. [Question 1370: Securing Mobile App API Transport, Payloads, and Local Token Storage](#q-1370)
1371. [Question 1371: Securing OAuth Redirect URIs, State Parameters, and Token Scopes](#q-1371)
1372. [Question 1372: Securing Password Reset Tokens with Expiry, Single-Use Invalidation, and Rate Limits](#q-1372)
1373. [Question 1373: Securing Stripe Webhooks Against Spoofing and Replay Attacks](#q-1373)
1374. [Question 1374: Securing tRPC Routers with Protected Base Procedures and Ownership Checks](#q-1374)
1375. [Question 1375: Hardening Upstash Redis Sessions with ACLs, Command Limits, and IP Binding](#q-1375)
1376. [Question 1376: Securing Vercel Cron Job Routes with Authorization Secrets and Rate Limits](#q-1376)
1377. [Question 1377: Securing Your Application's Dependency Supply Chain](#q-1377)
1378. [Question 1378: Securing Legacy Systems Against AI-Speed Vulnerability Discovery](#q-1378)
1379. [Question 1379: Securing Service-to-Service Authentication: Secrets Rotation and mTLS](#q-1379)
1380. [Question 1380: Session Security: Token Expiration, Refresh Rotation, and Server-Side Logout](#q-1380)
1381. [Question 1381: Common Security Vulnerabilities and Supply-Chain Risks in AI-Generated Code](#q-1381)
1382. [Question 1382: Self-Hosted vs. Managed Auth: When Should You Choose Better Auth?](#q-1382)
1383. [Question 1383: 30-Minute Self-Service Security Audit for Web Applications](#q-1383)
1384. [Question 1384: Auth Failures at Scale: Token Collisions and Non-Expiring JWTs](#q-1384)
1385. [Question 1385: If you’re still opening a browser every time you need to configure a tool... — Want to add Google Login?](#q-1385)
1386. [Question 1386: SOC 2 Readiness: Building Security Controls and Evidence Trails Early](#q-1386)
1387. [Question 1387: Securing Auth Tokens with HttpOnly Cookies, Refresh Rotation, and Revocation](#q-1387)
1388. [Question 1388: AI App Vulnerabilities: Disabled Supabase RLS and Fake Packages](#q-1388)
1389. [Question 1389: Third-Party AI Vendor Supply Chain Risks and Vetting Questions](#q-1389)
1390. [Question 1390: Verifying JWT Signatures, Expiration, Issuer, and Using Clerk's Server-Side SDK](#q-1390)
1391. [Question 1391: Is JWKS the common convention for using JWT tokens?](#q-1391)
1392. [Question 1392: This is the one of the worst thing you can do, right?](#q-1392)
1393. [Question 1393: One of the beautiful question asked during interviews, what is encryption?](#q-1393)
1394. [Question 1394: Are you talking about the Access Token or the Refresh Token?](#q-1394)
1395. [Question 1395: Why Is Google Sign-In Not Enterprise SSO, and What Should You Build Instead?](#q-1395)
1396. [Question 1396: Why OAuth State Needs PKCE to Prevent Authorization Code Interception](#q-1396)
1397. [Question 1397: shouldn’t the same password always produce the same hash?](#q-1397)
1398. [Question 1398: why is sending passwords via GET a bad idea?](#q-1398)
1399. [Question 1399: Why does Uber generate a NEW OTP every ride, while Rapido sometimes reuses the SAME OTP?](#q-1399)
1400. [Question 1400: Why Shouldn't You Build Authentication From Scratch?](#q-1400)
1401. [Question 1401: so why do we still use salting and peppering?](#q-1401)
1402. [Question 1402: Why User Location Drives GDPR and EU AI Act Compliance for Web Apps](#q-1402)
1403. [Question 1403: Zero-Trust Internal Networking: Segmentation, mTLS, and Least Privilege](#q-1403)
1404. [Question 1404: Okay, what if you want to play with people outside of your home network?](#q-1404)
1405. [Question 1405: What type of vulnerabilities could be in my database?](#q-1405)
1406. [Question 1406: What is Vercel got hacked, and how does it work?](#q-1406)
1407. [Question 1407: Bro, is there anything I should double check before I launch my new website?](#q-1407)
1408. [Question 1408: How can I let other people access my local host without having to deploy?](#q-1408)
1409. [Question 1409: And why is this better than session auth?](#q-1409)
1410. [Question 1410: Does the same piece of data always get hashed to the same value?](#q-1410)
1411. [Question 1411: Okay, but how does it actually work?](#q-1411)
1412. [Question 1412: What is System Design: VPN, and how does it work?](#q-1412)
1413. [Question 1413: How can we prevent people from just authorizing that once and then having permanent access to the account?](#q-1413)
1414. [Question 1414: I know I have the authentication on API keys set up correctly, so do you have any idea what might be up?](#q-1414)
1415. [Question 1415: Look solid, can you be more specific about how it actually works?](#q-1415)
1416. [Question 1416: Yes its digital signature make it secure but there is more into it — How does it work and what are the key ...](#q-1416)
1417. [Question 1417: Baby car, you are so pretty, pretty you are so pretty, pretty Where did you start?](#q-1417)
1418. [Question 1418: Tech: Use OAuth 2.0 or JSON Web Token — How does it work and what are the key takeaways?](#q-1418)
1419. [Question 1419: What is To prevent unauthorized access, and how does it work?](#q-1419)
1420. [Question 1420: Your password is NEVER stored as plain text — How does it work and what are the key takeaways?](#q-1420)
1421. [Question 1421: What is Single entry point for all services, and how does it work?](#q-1421)
1422. [Question 1422: Why is HTTPS safe even on public WiFi, when the hacker can see every packet?](#q-1422)
1423. [Question 1423: Ask: "Do I ever need the original data back?](#q-1423)
1424. [Question 1424: Passwords have worked for decades — why switch to passkeys?](#q-1424)
1425. [Question 1425: 4 servers, userId % 4. Add a 5th server → almost ALL user-to-server mappings change — How does it work and ...](#q-1425)
1426. [Question 1426: Encryption vs Hashing 🔐 — Why Hash Passwords?](#q-1426)
1427. [Question 1427: You get OTP 🔢 — it's still valid?](#q-1427)
1428. [Question 1428: The secret is that both your account and the authenticator app share the same secret key when you enable 2F...](#q-1428)
1429. [Question 1429: What is Why This is Hard, and how does it work?](#q-1429)
1430. [Question 1430: What is Network Connectivity, and how does it work?](#q-1430)
1431. [Question 1431: What is Authentication – Verify Application Identity, and how does it work?](#q-1431)
1432. [Question 1432: What is Verify the JWT exp claim, and how does it work?](#q-1432)
1433. [Question 1433: What is Centralize Security Configuration, and how does it work?](#q-1433)
1434. [Question 1434: How do you use a Centralized Secrets Management System?](#q-1434)
1435. [Question 1435: What is Tenant Isolation & Data Management, and how does it work?](#q-1435)
1436. [Question 1436: If you can explain this architecture, you're already thinking like a backend engineer — How does it work an...](#q-1436)
1437. [Question 1437: Here's a caption optimized for an Instagram Reel: — Want to build APIs like a pro?](#q-1437)
1438. [Question 1438: What is Introduce an API Gateway, and how does it work?](#q-1438)
1439. [Question 1439: What is End-to-End Encryption, and how does it work?](#q-1439)
1440. [Question 1440: How do you use Network Segmentation & Private Networking?](#q-1440)
1441. [Question 1441: What is JWT Authentication in 60 seconds, and how does it work?](#q-1441)
1442. [Question 1442: Choosing the right API isn’t about hype—it’s about fit. ⚙️ — The real skill?](#q-1442)
1443. [Question 1443: What is User Authentication Step 1 – Username/Password , and how does it work?](#q-1443)
1444. [Question 1444: How do you use an Identity Provider Auth Server ?](#q-1444)
1445. [Question 1445: API Gateway = Brain of Microservices — 🔐 Why it matters?](#q-1445)
1446. [Question 1446: Who owns the outcome when AI is wrong?](#q-1446)
1447. [Question 1447: What is Cyber attacks come in many forms, and how does it work?](#q-1447)
1448. [Question 1448: End-to-End Encryption E2EE ensures that data is encrypted on the sender’s device and decrypted only on... —...](#q-1448)
1449. [Question 1449: How do you design the core entities and HLD for a ride-sharing app like Uber?](#q-1449)
1450. [Question 1450: Why can anyone decode a JWT payload in Base64, and why shouldn't you store secrets in it?](#q-1450)
1451. [Question 1451: 2 out of 10 Bina login, Bina password Hacker can be found on your server In America, NSN said to patch and ...](#q-1451)
1452. [Question 1452: How would you design this to handle 40,000 RPS ?](#q-1452)
1453. [Question 1453: PHP developers were mocked for years for using “one of the worst programming languages.” 💀 — How does it wo...](#q-1453)
1454. [Question 1454: What caused the critical PHP vulnerability, and how do you patch and prevent RCE flaws?](#q-1454)
1455. [Question 1455: How do proper authentication protocols JWT / OAuth / HMAC replace insecure trust assumptions?](#q-1455)
1456. [Question 1456: What is the difference between Access token vs refresh token explained, and when should you use each?](#q-1456)
1457. [Question 1457: What is OAuth 3...2...1, and how does it work?](#q-1457)
1458. [Question 1458: Ever wondered why senior engineers often write fewer lines of code to solve complex problems compared to ju...](#q-1458)
1459. [Question 1459: Why Must Passwords Be Hashed With bcrypt, scrypt, or Argon2 Instead of Plain Text?](#q-1459)
1460. [Question 1460: The fastest way to get hired as a backend developer is to stop building tutorial projects and start... — Ho...](#q-1460)
1461. [Question 1461: If JWT is stateless, how does the server know who you are?](#q-1461)
1462. [Question 1462: Microsoft Outlook recently faced a major outage — How does it work and what are the key takeaways?](#q-1462)
1463. [Question 1463: If you are exposing your servers directly on the internet then you are doing a very bad mistake and you are...](#q-1463)
1464. [Question 1464: Forward Proxy Proxy : — What is the proxy?](#q-1464)

</details>

---

<a id="q-1365" name="q-1365"></a>
### Question 1365: Answer Simple + Powerful — Problem at Scale?

> *Source: [Techgrowthpath](https://www.facebook.com/reel/1485809149656219/)* · [⬆ Top](#top)

🔥 Answer (Simple + Powerful)
Let’s break this like a system designer 👇
🧠 1️⃣ Session-Based Authentication (Old School)
Server creates a session
Session data stored in server memory / Redis / DB
Client gets a session ID in cookie
Every request → server checks session store
Problem at Scale?
Not stateless ❌
Hard to scale horizontally
Needs sticky sessions or centralized session store
Memory heavy under high traffic
Good for: Small apps, monoliths.
🚀 2️⃣ Token-Based Authentication (JWT)
After login → server generates a JWT
Token contains encoded user data + signature
Stored on client side (local storage / cookie)
Every request → client sends token
Server only verifies signature (no DB lookup required)
Why Tech Giants Love It?
Stateless ✅
Microservices friendly ✅
Horizontally scalable ✅
No session memory overhead ✅
Works perfectly for APIs & mobile apps ✅
Perfect for: Distributed systems, cloud-native apps, microservices.
💡 One-Line Interview Mic Drop:
“Sessions store state on the server. JWT moves state to the client, enabling true stateless, horizontally scalable architectures.”
⚡ Real System Design Insight:
If you’re building:
Netflix-style microservices
Payment APIs
High traffic SaaS
Mobile backend systems
👉 JWT wins.
But remember:
JWT cannot be easily invalidated unless using blacklist/short expiry
Security must be handled carefully
🔥

---

<a id="q-1366" name="q-1366"></a>
### Question 1366: Secrets Management and Automated Dual-Key API Rotation

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/27211794388510360/)* · [⬆ Top](#top)

**The Problem / Risk:**
Hardcoding a static API key in a `.env` file for months creates an infinite blast radius if leaked, and rotating it manually causes application downtime.

**Solution / Hardening Steps:**
1. **Use a Dedicated Secrets Manager:** Move secrets out of `.env` files and hosting dashboards into a secrets manager such as **Doppler**, **Infisical**, or **AWS Secrets Manager** for versioning, audit logs, and rotation APIs. Fetch secrets at runtime rather than bundling them at deploy time so a single command can update keys across all environments.
2. **Implement Dual-Key Rotation:** Keep two keys active simultaneously during the transition window for zero downtime:
   - Generate a new key while the old key remains valid.
   - Deploy the new key to your application and verify traffic flows on it.
   - Revoke the old key.
3. **Automate Rotation on a 30-Day Schedule:** Use a cron job or scheduled function every 30 days to generate a new key, update the secrets manager, trigger redeployment, verify a health check, and revoke the old key.

**Key Takeaway:** Runtime secrets management combined with automated 30-day dual-key rotation eliminates rotation downtime and limits any key leak to a 30-day blast radius.

---

<a id="q-1367" name="q-1367"></a>
### Question 1367: What happens when you click "Login"?

> *Source: [Cake Port](https://www.facebook.com/reel/1292896165549913/)* · [⬆ Top](#top)

Day 29 / 365 – Backend Interview🚀
Q: What happens when you click "Login"?
.
👉 Most developers think:
Send username + password → server checks → done 🤔
.
💀 That’s NOT secure login
👉 Password is NEVER stored or checked in plain text
.
🔁 Complete Secure Flow
.
1️⃣ HTTPS Request
👉 You enter email + password
👉 Browser sends request over HTTPS
✔ Data is encrypted (no one can read it)
💀 HTTP = anyone can see your password
.
2️⃣ API Gateway
👉 First layer of system
✔ Checks request is valid
✔ Limits too many attempts (prevents hacking)
.
3️⃣ Get User from DB
👉 Server finds user using email
👉 Gets stored hashed password
✔ Real password is never stored
.
4️⃣ Password Check
👉 Your password is converted to hash (bcrypt)
👉 Compared with stored hash
✔ bcrypt adds random salt → extra security
✔ Same password → different hash every time
.
5️⃣ Authentication
✔ If both match → login success
❌ If not → reject
👉 Same error for all cases (security reason)
.
6️⃣ Token Generation
👉 Server creates 2 tokens:
• Access Token (valid ~15 mins)
• Refresh Token (valid longer)
.
7️⃣ Response
👉 Access token → sent in response
👉 Refresh token → stored in HttpOnly cookie
.
⚠️ Important
👉 Don’t store token in localStorage
💀 Hackers can steal it via XSS
✔ HttpOnly cookie = safer
.
8️⃣ Future Requests
👉 Client sends token in header
Authorization: Bearer
✔ No need to send password again
.
9️⃣ Token Expiry
👉 Access token expires
👉 Refresh token gives new access token
✔ User stays logged in
.
⚠️ Senior Insight
👉 Security works in layers:
• HTTPS → hides data
• Hashing → protects password
• Token → avoids sending password again
• Expiry → limits damage
.
👉 Miss one layer → system becomes unsafe 💀
.
🎯 Key Point
👉 Login is NOT simple
👉 It’s: Secure request → verify → generate token → safe access

---

<a id="q-1368" name="q-1368"></a>
### Question 1368: Securing Exposed Admin Dashboards with Auth, Non-Guessable Paths, and Audit Logs

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1823395089530746/)* · [⬆ Top](#top)

**The Problem / Risk:**
Deploying an admin panel at predictable public routes (such as `/admin`, `/dashboard`, `/manage`, or `/backend`) without authentication assumes security by obscurity. Automated internet scanners routinely discover these paths, exposing all user records, orders, transactions, and modifiable settings to anyone.

**Solution / Hardening Steps:**
1. **Enforce role-based admin authentication on every route:** Require a verified session with explicit role-based admin privileges—never an unauthenticated page or a regular user session—before rendering any admin route.
2. **Move to a non-guessable path and add rate limiting:** Relocate admin routes off standard paths to a non-guessable URL and rate-limit login attempts to block brute-force attacks.
3. **Implement an audit log:** Record every login attempt, admin access, and data modification with timestamps and user identification so access and changes are traceable.

**Key Takeaway:**
Never rely on hidden URLs for admin security—require role-based authentication, rate-limited non-guessable paths, and full audit logging.

---

<a id="q-1369" name="q-1369"></a>
### Question 1369: Securing Firebase Cloud Functions That Use the Admin SDK

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/898221866438953/)* · [⬆ Top](#top)

The **Firebase Admin SDK** executes with full administrative privileges and **bypasses every database security rule**. While your security rules protect client-side access, a Cloud Function that builds Admin SDK queries directly from request parameters (such as a user-supplied collection name or document ID) allows users to read or modify any record in the database.

**Remediation steps:**
1. **Validate every input parameter before querying:** Never pass raw user input into a database query. Check parameter types, enforce allowed values, and reject requests containing unexpected fields or values before executing any query.
2. **Scope every query to the authenticated user:** Even though the Admin SDK can read anything, filter every database operation by the authenticated user's ID so functions never return or modify another user's records.
3. **Audit function access vs. authorization boundaries:** List every Firebase Cloud Function, document which collections, documents, and fields it accesses, and flag or restrict any function reaching beyond what the requesting user is authorized to see.

---

<a id="q-1370" name="q-1370"></a>
### Question 1370: Securing Mobile App API Transport, Payloads, and Local Token Storage

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2601163750355147/)* · [⬆ Top](#top)

**The Problem / Risk:**
Mobile apps that send unpinned or plaintext API requests over untrusted networks (such as public Wi-Fi) allow attackers on the same network to intercept login credentials, session tokens, and personal data. Storing authentication tokens in plaintext local storage also exposes them to other apps or anyone with physical access to the device.

**Solution / Hardening Steps:**
1. **Implement certificate pinning:** Configure the mobile client to pin the server's certificate and reject any connection where the certificate does not match, blocking network interception.
2. **Encrypt sensitive payload fields:** Encrypt sensitive tokens and credentials inside API request bodies independently of the transport layer so data stays protected even if the connection is compromised or misconfigured.
3. **Use platform secure storage:** Move all tokens and credentials out of plaintext local storage into the OS platform's secure storage so they are encrypted at rest and inaccessible to other apps.

**Key Takeaway:**
Protect mobile user credentials across both network and device with certificate pinning, payload-level encryption, and platform secure storage.

---

<a id="q-1371" name="q-1371"></a>
### Question 1371: Securing OAuth Redirect URIs, State Parameters, and Token Scopes

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2313395599446596/)* · [⬆ Top](#top)

**The Problem / Risk:**
When an OAuth flow (such as Sign in with Google) leaves its redirect URL unlocked to your domain, an attacker can craft a convincing login link that redirects the user's access token to an attacker-controlled server instead of your application.

**Solution / Hardening Steps:**
1. **Lock redirect URIs to exact registered URLs:** Audit every OAuth integration and restrict redirect URLs to exact, hardcoded callback URLs registered in each provider's allowlist—never use wildcards, pattern matching, or open redirects.
2. **Enforce a `state` parameter on every OAuth request:** Generate a unique, cryptographically random `state` value tied to the user's session for each login request, and reject any callback whose `state` does not match to prevent forged callbacks.
3. **Scope token permissions to the minimum needed:** Audit every OAuth scope and reduce each request to only what the feature requires (for example, requesting only an email address rather than full profile access).

**Key Takeaway:**
Exact redirect URI allowlisting, `state` verification, and least-privilege scopes ensure OAuth tokens are delivered only to your app with minimal exposure.

---

<a id="q-1372" name="q-1372"></a>
### Question 1372: Securing Password Reset Tokens with Expiry, Single-Use Invalidation, and Rate Limits

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1647704473579794/)* · [⬆ Top](#top)

**The Problem / Risk:**
Password reset tokens without expiration or single-use enforcement act as permanent account backdoors. An attacker who accesses an old email, forwarded message, or breached inbox can use a months-old reset link even after the user has changed their password or enabled two-factor authentication. Reusable tokens also let attackers reset a password again after the legitimate user has already completed the reset, and unthrottled endpoints allow attackers to flood inboxes with thousands of valid reset tokens.

**Solution / Hardening Steps:**
1. **Expire reset tokens in 15 minutes:** Enforce a short 15-minute TTL on every generated password reset token.
2. **Invalidate tokens after first use:** Immediately mark or delete the reset token as invalid once it is used once.
3. **Rate-limit reset requests:** Restrict the password reset endpoint to a maximum of 3 requests per email address per hour.

**Key Takeaway:**
Every password reset flow requires three locks: a 15-minute expiration timer, single-use token invalidation, and per-email rate limiting.

---

<a id="q-1373" name="q-1373"></a>
### Question 1373: Securing Stripe Webhooks Against Spoofing and Replay Attacks

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/940563205038762/)* · [⬆ Top](#top)

**The Problem / Risk:**
Accepting Stripe webhooks without verifying their signatures lets anyone who discovers your endpoint URL send forged payment confirmation payloads, triggering free product fulfillment, unauthorized subscriptions, and fake dashboard revenue. Accepting duplicate events also enables replay attacks.

**Solution / Hardening Steps:**
1. **Verify webhook signatures on every request:** Use the official Stripe SDK method to validate the incoming signature header against your endpoint's webhook signing secret before processing any event, and reject mismatches immediately.
2. **Enforce event idempotency against replay attacks:** Log processed Stripe event IDs and reject any event ID that has already been handled to prevent duplicate fulfillment, credits, or access.
3. **Protect the endpoint URL and allowlist IPs:** Avoid predictable paths like `/webhooks/stripe`; use a randomized path or token in the URL and, where possible, restrict incoming requests to Stripe's published IP ranges.

**Key Takeaway:**
Validate Stripe webhook signatures, deduplicate by event ID, and obscure and IP-restrict your webhook endpoint before fulfilling orders.

---

<a id="q-1374" name="q-1374"></a>
### Question 1374: Securing tRPC Routers with Protected Base Procedures and Ownership Checks

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1578665984057361/)* · [⬆ Top](#top)

**The Problem / Risk:**
Although tRPC makes backend calls look like local TypeScript function calls, every procedure is still an HTTP endpoint. When public and private procedures live in the same router, any new procedure added without explicit middleware has no authentication by default and can be called directly over HTTP to retrieve user records, billing data, or admin settings. Furthermore, procedures that check only for a valid session (authentication) without verifying resource ownership allow one logged-in user to pass another user's ID and read their data.

**Solution / Hardening Steps:**
1. **Audit every router procedure:** List every procedure in your tRPC router and confirm each private endpoint applies authorization middleware.
2. **Derive from a protected base procedure:** Create a protected base procedure with auth middleware attached and build all private procedures from it so authentication is the default rather than opt-in.
3. **Enforce resource ownership checks:** Verify not only that the caller has a valid session, but that the authenticated user owns the requested resource ID.

**Key Takeaway:**
Never rely on client-side calling conventions for tRPC security—default every private route to a protected base procedure and validate ownership on the server.

---

<a id="q-1375" name="q-1375"></a>
### Question 1375: Hardening Upstash Redis Sessions with ACLs, Command Limits, and IP Binding

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1094012279680098/)* · [⬆ Top](#top)

**The Problem / Risk:**
A default Upstash Redis configuration accepts any command from any client holding the connection string. Because Redis stores active session tokens (mapping to user identities, permissions, and auth state), cache records, and rate-limit counters, an attacker who gains access via a leaked environment variable, compromised dependency, or misconfigured deployment can copy session tokens to impersonate any user, inspect all keys (`KEYS`), wipe data (`FLUSHALL`), or alter server configuration (`CONFIG`).

**Solution / Hardening Steps:**
1. **Enable Upstash ACLs:** Create a dedicated, restricted user instead of relying on the open default connection.
2. **Restrict allowed Redis commands:** Permit only the specific commands your application requires (such as `GET`, `SET`, and `DEL`) and deny dangerous administrative commands like `FLUSHALL`, `KEYS`, and `CONFIG`.
3. **Bind to your deployment IP range:** Configure Redis to accept connections only from your application's deployment IP range and reject traffic from all other networks.

**Key Takeaway:**
Your cache holds session tokens and authorization state—treat Redis with the same access controls as your primary database.

---

<a id="q-1376" name="q-1376"></a>
### Question 1376: Securing Vercel Cron Job Routes with Authorization Secrets and Rate Limits

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/968377782974939/)* · [⬆ Top](#top)

**The Problem / Risk:**
A Vercel cron job is a regular API route invoked on a schedule. If the handler does not authenticate incoming requests, anyone who guesses the endpoint URL can trigger sensitive background operations—such as database cleanups, batch email sends, or subscription renewals—on demand.

**Solution / Hardening Steps:**
1. **Verify the authorization secret in the handler:** Vercel automatically sends an authorization token with each scheduled invocation; check this token at the start of the cron handler and reject requests if it is missing or invalid.
2. **Store the secret in environment variables:** Configure the expected authorization secret in your Vercel project's environment variables so only the receiving check needs to be maintained.
3. **Enforce schedule-matched rate limiting:** Protect against repeated triggers if a secret is compromised by rate-limiting the route to match its schedule (for example, rejecting a second call within the same hour for an hourly job, or rejecting calls outside the scheduled window for a daily job).

**Key Takeaway:**
Treat every scheduled cron route as a public HTTP endpoint—authenticate it with Vercel's authorization secret and enforce schedule-window rate limits.

---

<a id="q-1377" name="q-1377"></a>
### Question 1377: Securing Your Application's Dependency Supply Chain

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1039967015358558/)* · [⬆ Top](#top)

**The Problem / Risk:**
Installing hundreds of third-party packages means running stranger-written code with full access to your environment variables, file system, and network. High download counts are not a security audit.

**Hardening Steps:**
1. **Understand Supply Chain Risk:** Treat every external package you install as untrusted code operating inside your application's runtime boundary.
2. **Audit and Pin Dependencies:** Scan your dependency tree for known vulnerabilities using tools such as `npm audit`, Snyk, and Dependabot. Pin dependency versions and commit your lockfile so a compromised update cannot automatically deploy to production.
3. **Reduce Your Attack Surface:** Every dependency is an entry point. Before installing a package, ask if you can write it yourself in ~20 lines—a small utility you control is safer than pulling in a package with 40 unexamined transitive dependencies.

**Key Takeaway:** Own what runs in your application by committing lockfiles, auditing dependencies, and avoiding unnecessary packages.

---

<a id="q-1378" name="q-1378"></a>
### Question 1378: Securing Legacy Systems Against AI-Speed Vulnerability Discovery

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1798237511220294/)* · [⬆ Top](#top)

**The Problem / Risk:** AI agents are not creating new software vulnerabilities—they are finding existing ones at machine speed. In a production audit slice of 29 human-built and AI-built apps over three months, 26 came back red with security issues, 3 came back yellow, and 0 passed green. While human attackers used to take weeks or months to locate unpatched software, forgotten duplicate files, or unlocked endpoints, AI attack tools crawl networks and discover those same holes in minutes.

**Why Reactive Patching Fails:** Legacy ("V1") systems built for human speed—with 20 years of bolted-on integrations and ad-hoc fixes that introduce new issues—cannot be patched fast enough, echoing Sam Altman's warning that teams will no longer be able to just patch all the bugs. Simply letting AI vibe-code a copy of a legacy app only creates a new V1 with the same vulnerabilities.

**Architectural Prescription:**
- Rebuild as an engineered, AI-native system ("V2") with security scaffolding designed in from the very first line of code.
- Enforce strict SDLC controls: AI drafts code, humans commit it, and every feature is audited on the way in and audited on the way out.

**Key Takeaway:** Automated attacker AI will scan and probe legacy applications regardless of whether you audit them first; long-term resilience requires engineering secure-by-design systems rather than endlessly patching legacy technical debt.

---

<a id="q-1379" name="q-1379"></a>
### Question 1379: Securing Service-to-Service Authentication: Secrets Rotation and mTLS

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1021588243598723/)* · [⬆ Top](#top)

**The Problem / Risk:**
When an API communicates with multiple backend services, each boundary is a separate trust boundary. Service-to-service auth has higher stakes than user auth because a compromised service token affects *all* accounts rather than one user—and static API keys in environment variables can leak through logs, error messages, and stack traces.

**Solution / Hardening Steps:**
1. **Design specifically for service-to-service auth:** Unlike user auth (login screens, session cookies, password resets), one service must cryptographically or explicitly prove to another that it is authorized to make a request.
2. **Rotate shared secrets on a schedule:** Treat API keys in environment variables only as a starting point, and establish a scheduled rotation plan *before* a breach occurs.
3. **Use mutual TLS (mTLS) for high-trust internal traffic:** With mTLS, both client and server verify each other's identity via certificates—removing bearer tokens to steal and shared secrets to rotate.

**Key Takeaway:**
Internal services should prove their identity across every trust boundary using scheduled credential rotation or certificate-based mTLS.

---

<a id="q-1380" name="q-1380"></a>
### Question 1380: Session Security: Token Expiration, Refresh Rotation, and Server-Side Logout

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2083808739180782/)* · [⬆ Top](#top)

**The Problem / Risk:**
Issuing non-expiring session tokens (JWTs or session cookies) means anyone who steals a token gains permanent account access—neither changing a password nor logging out stops it. Similarly, a logout flow that only deletes the frontend cookie leaves captured tokens valid on the backend.

**Hardening Steps:**
1. **Use Short-Lived Access Tokens:** Set short lifetimes for access tokens—15 to 30 minutes rather than 30 days.
2. **Implement Refresh Token Rotation:** Use refresh tokens to obtain new access tokens without re-prompting users to log in, and rotate the refresh token on every use so the old token is immediately invalidated when a new one is issued. (Managed providers like Clerk and Supabase handle this automatically; custom auth requires implementing it yourself.)
3. **Invalidate Sessions Server-Side on Logout:** True logout must revoke the session on the server completely so any captured token can no longer authenticate requests.

**Key Takeaway:** Keep access tokens short-lived, rotate refresh tokens on each use, and always enforce server-side session invalidation on logout.

---

<a id="q-1381" name="q-1381"></a>
### Question 1381: Common Security Vulnerabilities and Supply-Chain Risks in AI-Generated Code

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1581230643361548/)* · [⬆ Top](#top)

**The Problem / Risk:**
Rapidly shipping AI-generated ("vibe-coded") applications without security auditing introduces severe application security vulnerabilities and technical debt (projected by Gartner to reach $1.5T by 2027).

**Observed Vulnerability & Leak Patterns:**
- **Cross-Site Scripting (XSS):** In Veracode testing across over 100 LLMs, **86%** generated code that failed to defend against basic XSS attacks.
- **Log Injection:** **88%** of tested LLMs produced code vulnerable to log injection.
- **Slopsquatting (Phantom Packages):** **20%** of tested LLMs referenced software packages that do not exist; attackers pre-register these hallucinated package names as malware before developers install them.
- **Secret Leakage:** AI-assisted commits leak secrets at **2x** the baseline rate of regular coded applications.
- **Exposed Secrets & PII in Production:** In an Escape.tech scan of 1,400 production apps, over **400** had exposed secrets and **175** had exposed PII, including bank account data in live production environments.

**Key Takeaway:**
Teams shipping AI-generated code should audit it for security vulnerabilities and invest in a dedicated "finishing engineering" layer before deploying to production.

---

<a id="q-1382" name="q-1382"></a>
### Question 1382: Self-Hosted vs. Managed Auth: When Should You Choose Better Auth?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1723970511988369/)* · [⬆ Top](#top)

Self-hosted authentication libraries like **Better Auth** are gaining traction as risk management rather than just a technical preference, but they come with clear trade-offs against managed platforms like **Clerk** and **Auth0**:

1. **Data Ownership & Vendor Risk:** With self-hosted auth, your users, sessions, and auth data live in your own database rather than a third-party cloud. This protects teams from managed providers changing pricing (e.g., Auth0) or introducing unexpected usage limits (e.g., Clerk).
2. **The Operational Trade-Off:** Clerk gives you a polished UI in 10 minutes, and Auth0 provides enterprise compliance out of the box. Better Auth gives you neither—you build the UI and own the uptime. More control means more responsibility; if your team cannot maintain it, you risk outages and slower product launches.
3. **Choose Deliberately:** Managed auth fits builders optimizing for speed; self-hosted auth fits teams that want full ownership.

**Key Takeaway:** Neither option is universally right, but migrating auth providers after launch is one of the most painful migrations in software—pick deliberately upfront and own the decision.

---

<a id="q-1383" name="q-1383"></a>
### Question 1383: 30-Minute Self-Service Security Audit for Web Applications

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/942493952122406/)* · [⬆ Top](#top)

**The Problem / Risk:**
Even before pursuing formal compliance like SOC 2, shipping an application without a security baseline leaves critical vulnerabilities—such as vulnerable packages, broken authorization, and exposed secrets—unchecked.

**Solution / Hardening Steps:**
1. **Audit Dependencies (`npm audit`):** Run `npm audit` and review your lockfile to see how many dependencies you have, which are outdated, and which contain critical CVEs. Fix critical (red) issues, update moderate (yellow) ones, and evaluate whether remaining alerts apply to your use case.
2. **Test Auth Boundaries:** Log in as User A and try accessing User B's data by changing IDs in URLs and API calls. If you can view another user's records, your authorization is broken.
3. **Review Environment Variables and Secrets:** Check that no secrets exist in source code, in a `.env` file committed to Git, or in frontend/browser code. Keep all secrets strictly in server-side environment variables, and immediately rotate any key that was ever exposed on the frontend.

**Key Takeaway:**
Spending 30 minutes checking dependencies, authorization boundaries, and secret hygiene catches the most common production security holes early.

---

<a id="q-1384" name="q-1384"></a>
### Question 1384: Auth Failures at Scale: Token Collisions and Non-Expiring JWTs

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1385264393365084/)* · [⬆ Top](#top)

**The Problem / Risk:**
An authentication flow that appears to work for 1 or 10 users can fail catastrophically at 1,000 concurrent users. Failure modes include:
- **Session token collisions:** Concurrent users colliding on session tokens.
- **Non-expiring tokens:** `JWT`s configured without expiration.
- **Cross-user data exposure:** User A logging in and seeing User B's dashboard, creating a data breach and legal liability.

**Solution / Hardening Steps:**
- Prioritize authentication architecture and test session isolation, token collision resistance, and `JWT` expiration under concurrency before shipping other features.

**Key Takeaway:**
You can recover from a slow application, but you cannot recover from a data breach—get authentication right before anything else.

---

<a id="q-1385" name="q-1385"></a>
### Question 1385: If you’re still opening a browser every time you need to configure a tool... — Want to add Google Login?

> *Source: [Roadside Coder](https://www.facebook.com/reel/958497467212209/)* · [⬆ Top](#top)

If you’re still opening a browser every time you need to configure a tool...

You’re probably wasting time.

Modern developer tools are moving to CLIs because they’re faster, scriptable, and AI-friendly.

Clerk CLI is a great example, you can set up authentication, manage configs, and deploy without leaving your terminal.

Comment ”CLI” and I’ll send you the complete setup

[Audio Transcript]
Your coding agent can build entire features, but the moment it needs to set up a third party tool, it stops and asks you to go to the dashboard and manually click through settings. Want to add Google Login? Open the dashboard. Want to add an API key? Again open the dashboard. Plus, a lot of copy pasting in the LLM chat. This is exactly why CLI exists. With CLI, your agent handles the entire setup end to end. No browser, no dashboard, no manual clicking. Like take clerk for example. With their new CLI, your agent logs in with just one command. Initializes and links your project. Runs a health check to make sure everything is wired up correctly. So come in below CLI and I will send you the complete instructions on how you can set it up.

---

<a id="q-1386" name="q-1386"></a>
### Question 1386: SOC 2 Readiness: Building Security Controls and Evidence Trails Early

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1899215130747540/)* · [⬆ Top](#top)

**The Problem / Risk:**
When an enterprise prospect requests a SOC 2 report, deals stall if you do not have one. While the formal audit takes 3 to 6 months, building the required security controls cannot be bolted on right before an auditor arrives.

**Engineering & Compliance Controls:**
- **Purpose of SOC 2:** It serves as a trust document confirming an independent auditor reviewed your security controls and found them sufficient.
- **Architect controls early:** Core areas such as **access controls**, **logging**, **incident response procedures**, and **vendor management** are architectural decisions that compound over time.
- **Build an evidence trail from day one:** If you are targeting enterprise customers, establish control enforcement and evidence collection early rather than retrofitting them later.

**Key Takeaway:**
SOC 2 readiness starts in system architecture—design access controls, audit logging, incident response, and vendor governance early to avoid enterprise sales blockers.

---

<a id="q-1387" name="q-1387"></a>
### Question 1387: Securing Auth Tokens with HttpOnly Cookies, Refresh Rotation, and Revocation

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1679814123086008/)* · [⬆ Top](#top)

Storing JWT authentication tokens in browser `localStorage` exposes them to **every script running on the page**—meaning third-party scripts such as an embedded chat widget can read the token and impersonate the user.

**Remediation steps:**
1. **Move tokens to `httpOnly` cookies:** Refactor the auth flow to store the JWT in a `Secure`, `httpOnly`, `SameSite` cookie. `httpOnly` cookies cannot be read by JavaScript, are sent automatically with requests, and remain invisible to page scripts.
2. **Use short-lived access tokens with refresh token rotation:** Replace long-lived tokens (e.g., 30 days) with short-lived access tokens (e.g., **15-minute** expiration) paired with secure refresh token rotation that issues a fresh token pair on every refresh, shrinking the compromise window.
3. **Implement token revocation:** Maintain a token revocation list or per-user token version so all active tokens for a user are immediately invalidated whenever they change their password or report a compromised account.

---

<a id="q-1388" name="q-1388"></a>
### Question 1388: AI App Vulnerabilities: Disabled Supabase RLS and Fake Packages

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/2216767089061874/)* · [⬆ Top](#top)

**The Problem / Risk:**
AI-generated apps deployed without a security review frequently ship with critical database and dependency flaws:
- **Disabled Row-Level Security (RLS):** 70% of apps built on Lovable shipped with Supabase RLS disabled, allowing any logged-in user to read or delete any other user's records.
- **Hallucinated package attacks:** 20% of AI-generated code references packages that do not exist, which attackers can register as malware.

**Solution / Hardening Steps:**
- Enable and properly configure Row-Level Security (`RLS`) policies in Supabase so authenticated users can only read or modify authorized records.
- Audit the authentication layer and verify every referenced package before deploying.

**Key Takeaway:**
Shipping an AI-generated frontend without securing its database RLS policies, authentication layer, and package dependencies creates immediate breach liability.

---

<a id="q-1389" name="q-1389"></a>
### Question 1389: Third-Party AI Vendor Supply Chain Risks and Vetting Questions

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1518901206969033/)* · [⬆ Top](#top)

**The Problem / Risk:**
Integrating external AI features introduces multi-hop supply chain exposure across your direct vendor, their AI model provider, and that provider's underlying cloud infrastructure:
- **AI model host compromise:** In a security bulletin updated Nov 17, Fireworks AI reported unauthorized access to account and billing information for all accounts created before Oct 30, as well as datasets, models, and secrets for a small number of customers. A second incident involved attackers entering through development machines at a third-party cloud provider.
- **Downstream SaaS exposure:** A workspace tool used by millions of teams disclosed in a Nov 9 advisory that AI chat transcripts from fewer than 1% of its workspaces were exposed.

**Vendor Vetting Questions:**
Before adopting any AI feature, ask three foundational questions:
1. **Which model:** Identify which model processes your data.
2. **Whose machine:** Identify whose infrastructure and machines run the workload.
3. **Retention duration:** Establish how long the vendor keeps your data.

**Key Takeaway:**
When you rent your intelligence layer, you sign with one vendor but inherit exposure across their AI vendor and their vendor's cloud.

---

<a id="q-1390" name="q-1390"></a>
### Question 1390: Verifying JWT Signatures, Expiration, Issuer, and Using Clerk's Server-Side SDK

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1589567452713736/)* · [⬆ Top](#top)

If your backend integrates Clerk and parses JWT claims (such as `role`) without verifying the token signature or expiration, it reads the payload without checking whether the envelope was sealed. A user can decode their JWT, change `role` from `member` to `admin`, re-encode it, and gain full admin access to protected routes with no alert or log entry.

**Remediation steps:**
1. **Verify the signature on every request:** Clerk signs every JWT with a cryptographic key pair; your server must validate that signature before trusting any claim.
2. **Validate expiration and issuer:** Reject expired tokens so stolen tokens cannot work indefinitely, and reject tokens issued by a different Clerk instance or application.
3. **Use Clerk's server-side SDK instead of manual JWT parsing:** Manual JWT implementations frequently omit validation checks because they appear to work for honest users while failing against tampered tokens. Clerk's server-side SDK automatically handles signature verification, claim validation, and key rotation.

---

<a id="q-1391" name="q-1391"></a>
### Question 1391: Is JWKS the common convention for using JWT tokens?

> *Source: [Himanshu Raj Singour](https://www.facebook.com/reel/1397686362110735/)* · [⬆ Top](#top)

[Audio Transcript]
Interview question in micro services. How does every service verify your JWT with JWKS with one shared secret every service that can verify tokens can also create them? One leak and an attacker can mint any token. So we use asymmetric keys like RSA the odd server science tokens with the private key that never leaves it services verify with the public key a public key can only verify It cannot sign, but how do 50 services get the public key and how do you rotate it? That is JWKS JWKS means Jason Web Keyset the odd server publishes its public keys as Jason at a well-known URL every token header carries a key ID called kid It says which key sign this token a service leads the kid fetish the key set once caches it and picks the matching key to verify No cord to the odd server on each request verification happens locally and fast key rotation becomes easy Publish the new key next to the old one start signing with the new key then remove the old one later if a service sees an unknown kid It simply fetish the key set again. So the answer is JWKS lets the odd server publish its public keys so every micro service verify tokens on its own with smooth key rotation save this for your next interview

---

<a id="q-1392" name="q-1392"></a>
### Question 1392: This is the one of the worst thing you can do, right?

> *Source: [Hey Danish](https://www.facebook.com/reel/1401383724787767/)* · [⬆ Top](#top)

WTF is BCRYPT????

[Audio Transcript]
What the fuck is big crypt? Let's understand this in next 60 seconds. So let's assume you are creating any kind of application. So whenever you have the user, you will get the user email and we have the user password. One thing you can do that, you can store that user password directly to the database. This is the one of the worst thing you can do, right? Suppose your database git hacked. Now the hacker have access to all the past user password, right? They have the access of all the user password. So to solve this problem, we use big crypt. Big crypt help us to has this password password. We can store into the databases. Now if the user can hack that database, still they will not able to crack this password. What is this? Right? We will not able to understand this. This is what we do. And there is two terms you need to understand. One is hasing and one is encryption. So when you do hasing, you can't get back the original value. For example, we have this. For example, let's assume we have this password. And by hasing, you will get this. You can't go back from this to original value. This is what we call hasing. Then we have the encryption. So if you have the password, you have encrypted that. So by using some key or anything, you can decrypt this encrypted value to the original value. This is what we call encryption. So hasing, you can't get the original value. You can't in encryption, you can easily get the original value. So follow for more.

---

<a id="q-1393" name="q-1393"></a>
### Question 1393: One of the beautiful question asked during interviews, what is encryption?

> *Source: [Hey Danish](https://www.facebook.com/reel/1461015369292141/)* · [⬆ Top](#top)

Most asked interview questions let’s matter this

[Audio Transcript]
One of the beautiful question asked during interviews, what is encryption? Let's understand this in next 60 seconds. Suppose you texted your friend, hey, mehra password here. If someone can intercept this message, they will able to know your password. That's problematic. So encryption is a process of converting some readable data into something. Anyone unauthorized person can't read that data. So the encryption is a process of converting some readable data into something unreadable data. Data so that unauthorized person can't have the access of that data, right? So we, this is what we call encryption. Now the interviewer can again ask you what is the different kind of encryption. So first type of encryption we have is symmetric and another is asymmetric. Let's understand this in symmetric encryption. You take the plain text and you have something called private key. Through which that you can encrypt that data. So whenever you want to decrypt that data, you have to use the same private key to decrypt that data as well. This is what we call symmetric encryption. But when we talk about asymmetric encryption, we have something called plain text. Now you have the public key through which you just encrypt that data. But for decrypting that data, you need something another key which is called private key. Only using that key will able to decrypt that data. This is what we call asymmetric encryption. So if you are able to understand and want to be a top-tier engineer, follow for more.

---

<a id="q-1394" name="q-1394"></a>
### Question 1394: Are you talking about the Access Token or the Refresh Token?

> *Source: [Backend with Sushil](https://www.facebook.com/reel/1123338157244500/)* · [⬆ Top](#top)

Where should you store your JWT? 🤔

Most developers immediately answer LocalStorage or Cookies.

But that’s actually the wrong question.

The real question is:
👉 Are you talking about the Access Token or the Refresh Token?

In Episode 33 of my System Design Series, you’ll learn:
✅ Why LocalStorage has XSS risk
✅ Why Cookies have CSRF risk
✅ Why many production applications store tokens differently
✅ The JWT storage strategy interviewers expect you to know

Keywords: JWT, JWT Storage, Access Token, Refresh Token, LocalStorage, Cookies, HttpOnly Cookie, XSS, CSRF, Authentication, Authorization, API Security, Web Security, Backend Development, Node.js, System Design, OAuth, Production Authentication, Software Engineering, Interview Preparation

---

<a id="q-1395" name="q-1395"></a>
### Question 1395: Why Is Google Sign-In Not Enterprise SSO, and What Should You Build Instead?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1052196023970495/)* · [⬆ Top](#top)

Consumer social login (such as Google Sign-In) does not satisfy enterprise Single Sign-On (SSO) procurement requirements because enterprise customers require centralized identity control across their organization.

**What to Build for Enterprise SSO:**
- **Implement SAML:** Add support for SAML-based authentication rather than relying solely on consumer social sign-in.
- **Support Tenant-Specific Configuration:** Build per-tenant SSO configuration so each enterprise customer can connect and manage their own identity settings independently.

**Key Takeaway:**
Enterprise readiness often starts with true multi-tenant SAML SSO rather than consumer OAuth buttons like Google Sign-In.

---

<a id="q-1396" name="q-1396"></a>
### Question 1396: Why OAuth State Needs PKCE to Prevent Authorization Code Interception

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1055631623841013/)* · [⬆ Top](#top)

Locking the OAuth redirect URL and adding a `state` parameter prevents request forgery (CSRF), but it does not stop authorization code interception on mobile networks or compromised browsers because the authorization code still travels in the URL. **PKCE** (Proof Key for Code Exchange) closes that gap in three steps:

1. **Generate a `code_verifier` before the login redirect:** Create a random string stored server-side that never appears in a URL or leaves your server. This proves the app requesting the token is the same app that initiated the login.
2. **Hash the verifier as the `code_challenge`:** Send the hashed value to Google during authorization. An attacker who intercepts the authorization code over the network lacks the original verifier and cannot complete the token exchange.
3. **Send the original `code_verifier` with the token request:** Google hashes/compares it against the `code_challenge`. If they match, the token is issued; if not, the exchange fails and the account stays protected.

**Key Takeaway:**
`state` stops forgery while PKCE stops authorization code interception—implement both layers, especially for mobile and shared-network users.

---

<a id="q-1397" name="q-1397"></a>
### Question 1397: shouldn’t the same password always produce the same hash?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1253254846237502/)* · [⬆ Top](#top)

🔥If hashing is deterministic... shouldn’t the same password always produce the same hash?
Ah let's decode it.. 😈

🧠 BEGINNER EXPLANATION
Imagine two people using the same lock.
Before locking,
each person secretly adds a different random sticker to the key.
Now even if the base key is same,
the final lock shape becomes different.
That random sticker is called a salt.
Password + random salt → hash.
Same password.
Different salt.
Different hash.

⚙️ TECHNICAL BREAKDOWN
Modern systems never store:
hash(password)
They store:
hash(password + unique_salt)
For each user:
• A random salt is generated
• Salt is stored alongside the hash
• During login, same salt is reused
Why?
Without salt:
Two users with same password
→ same hash
Attackers can detect patterns.
With salt:
• Prevents rainbow table attacks
• Makes precomputed attacks useless
• Forces brute-force per user
Even identical passwords look unrelated in DB.

🚀 SYSTEM LEVEL INSIGHT
Secure systems use:
• bcrypt
• scrypt
• Argon2
These:
• Automatically generate salt
• Are computationally expensive
• Slow down attackers intentionally
Security here is not about hiding the hash.
It’s about making guessing expensive.

🎯 INTERVIEW FLEX
Modern password hashing incorporates a unique random salt per user, ensuring identical passwords generate distinct hashes and mitigating rainbow table and precomputation attacks.

🔥 FINAL TRUTH
Hashing hides the password.
Salting hides the similarity.
That’s why identical passwords don’t look identical.

Share with someone who thinks hashing alone is enough.

---

<a id="q-1398" name="q-1398"></a>
### Question 1398: why is sending passwords via GET a bad idea?

> *Source: [DarpanSharma](https://www.facebook.com/reel/1894751194480200/)* · [⬆ Top](#top)

🔥 INTERVIEWER:
“If both GET and POST send data to a server... why is sending passwords via GET a bad idea?"

🧠 BEGINNER EXPLANATION
Imagine writing your password:
• On a postcard (visible to everyone on the way)
• Or inside a sealed envelope
GET is like a postcard.
Data is attached directly in the URL.
POST is like an envelope.
Data goes inside the request body.
The difference isn’t just visibility in the browser.
It’s where the data travels.

⚙️ TECHNICAL BREAKDOWN
🔹 GET
• Data is sent in the URL
• Visible in browser history
• Stored in server logs
• Can be cached
• Has length limits
Used for: Fetching data only.
🔹 POST
• Data is sent in request body
• Not visible in URL
• Not cached by default
• No strict size limit
Used for: Creating or modifying data.
Important concept:
GET is idempotent
→ Repeating it should not change data.
POST is not idempotent
→ Repeating it may create duplicate actions.
Sending sensitive data via GET is risky because:
• URLs can be logged
• URLs can be cached
• URLs can be bookmarked
• URLs can leak through referer headers
Even over HTTPS.

🚀 SYSTEM LEVEL INSIGHT
Security doesn’t come from POST.
Security comes from HTTPS.
But protocol design matters:
GET = safe, read-only, cacheable
POST = state-changing, not cache-friendly
Wrong method choice can:
• Break caching
• Cause duplicate actions
• Leak sensitive info
It’s not about “form submission.”
It’s about semantics.

🎯 INTERVIEW FLEX
GET transmits parameters in the URL and is designed to be safe and idempotent, while POST sends data in the request body and is intended for state-changing operations.
Sensitive data should avoid GET due to logging and caching exposure risks.

🔥 FINAL TRUTH
GET asks.
POST acts.
Choose wisely.

---

<a id="q-1399" name="q-1399"></a>
### Question 1399: Why does Uber generate a NEW OTP every ride, while Rapido sometimes reuses the SAME OTP?

> *Source: [Cake Port](https://www.facebook.com/reel/3884300388540054/)* · [⬆ Top](#top)

Day 51 / 365 – Backend Interview🚀
Q: Why does Uber generate a NEW OTP every ride, while Rapido sometimes reuses the SAME OTP?
.
👉 Most developers say:
“Uber has better security” 🤔
.
💀 Real answer = security vs scalability vs user experience trade-off
.
----

🔁 What Actually Happens
👉 OTP systems are usually of TWO types:
.
1️⃣ Random OTP
2️⃣ Deterministic OTP
.
----
1️⃣ Uber → Random OTP 🔐
.
👉 Every ride generates a completely new OTP
Example:
Ride 1 → 4821
Ride 2 → 9134
Ride 3 → 2758
.
✔ Stored temporarily in Redis/DB
✔ Expires after ride ends
✔ More secure ✅
.
👉 Even if attacker knows old OTP
→ useless for next ride
.
⚠️ Downside:
✔ Extra DB/storage operations
✔ OTP generation + validation overhead
✔ Higher infrastructure cost at massive scale
.
----
2️⃣ Rapido → Deterministic OTP ⚡
.
👉 OTP may be generated using:
✔ User ID
✔ Driver ID
✔ Time window
✔ Hash function
.
Example idea: OTP = hash(userId + 5-minute-window) % 10000
.
👉 Same inputs during short duration→ same OTP may repeat
.
✔ No DB storage needed
✔ Extremely fast
✔ Cheaper at scale ✅
.
⚠️ Downside:
✔ Lower randomness
✔ OTP repetition possible
✔ Slightly weaker security model
.
----
🔥 Why Companies Choose Differently
👉 Uber prioritizes:
✔ Maximum security
✔ Fraud prevention
✔ Global scale compliance
.
👉 Rapido may optimize for:
✔ Lower infrastructure cost
✔ Faster OTP generation
✔ Simpler architecture
.
----
⚠️ Senior Insight
👉 OTP systems are NOT just security problems
👉 They are scalability problems too 💀
.
Millions of rides/day means:
✔ Millions of OTP generations
✔ Millions of validations
✔ Millions of cache/database operations
.
👉 Even a tiny optimization saves huge infrastructure cost at scale ✅
.
----

🎯 Key Point
.
✔ Random OTP = more secure, more storage
✔ Deterministic OTP = cheaper, faster, reusable patterns possible
✔ Real systems balance security vs scalability vs cost

---

<a id="q-1400" name="q-1400"></a>
### Question 1400: Why Shouldn't You Build Authentication From Scratch?

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1915862982465254/)* · [⬆ Top](#top)

Authentication is core infrastructure rather than a product feature, and implementing it in-house introduces significant engineering overhead and security risk.

1. **Avoid Reinventing Complex Infrastructure:** Production authentication requires far more than a login form—it includes login pages, password resets, email verification, session management, token rotation, two-factor authentication (2FA), and account recovery. Time spent maintaining auth is time taken away from building revenue-generating product features.
2. **Minimize a High-Risk Security Surface:** Auth has little margin for error. A single flaw in password storage, session handling, or token validation can compromise all accounts or leave APIs exposed. Managed providers—such as Clerk, Auth0, Supabase, Better Auth, and Firebase—dedicate full-time teams to maintaining these security controls.
3. **Ship Faster by Integrating a Provider:** Teams that ship fastest choose a dedicated auth provider, configure it, and move directly to building their core product.

**Key Takeaway:** Treat authentication as foundational infrastructure by plugging in a proven provider rather than building it from scratch.

---

<a id="q-1401" name="q-1401"></a>
### Question 1401: so why do we still use salting and peppering?

> *Source: [DarpanSharma](https://www.facebook.com/reel/2086827181879635/)* · [⬆ Top](#top)

Hashing makes passwords secure...

❌ WHAT MOST PEOPLE THINK
“Just hash the password and store it”
Done. Secure.
Not really.

🧠 WHAT’S THE PROBLEM?
If two users have the same password:
👉 they get the same hash
Attackers can use:
• precomputed tables (rainbow tables)
• pattern matching
👉 to crack passwords faster

🔐 SALTING (SIMPLE)
Add a random value to each password before hashing
Example:
password + random_salt → hash
👉 same password → different hashes
Even:
User A = “123456”
User B = “123456”
👉 hashes will be completely different

🌶️ PEPPERING (EXTRA SECURITY)
Add a secret value (stored separately, not in DB)
password + salt + secret pepper → hash
👉 even if DB is leaked:
attacker still can’t recreate hashes easily

⚙️ WHY THIS IS HARD TO CRACK
Because attacker now needs:
• correct password
• correct salt
• secret pepper
👉 brute force becomes extremely slow

🚀 REAL SYSTEMS DO MORE
They also use:
• bcrypt / argon2
• slow hashing (intentionally)
👉 to make cracking even harder

🎯 INTERVIEW FLEX
Salting ensures unique hashes for identical passwords, while peppering adds an extra secret layer, making it significantly harder to crack stored hashes even if the database is compromised.

🔥 FINAL TRUTH
Hashing hides your password.
Salting and peppering...
👉 make it nearly impossible to guess.

⚔️ CAN YOU ANSWER THIS? 🏆
If an attacker gets access to your database but not your server...
which one protects you more — salt or pepper, and why

---

<a id="q-1402" name="q-1402"></a>
### Question 1402: Why User Location Drives GDPR and EU AI Act Compliance for Web Apps

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1761420834865743/)* · [⬆ Top](#top)

**The Problem / Risk:**
For internet-facing applications, regulatory compliance obligations are determined by where your **users** live—not where your company is based or where the app was built. A single user in the UK, Germany, France, or another EU member state creating an account or consuming AI-generated content brings your system under **GDPR** (in force since 2018) and **EU AI Act** transparency, labeling, and disclosure obligations.

**Why Naive Regional Blocks Fail:**
- **Geofencing and IP Filtering:** Easily bypassed by VPNs.
- **Country Dropdowns:** Frequently ignored or falsified by users.
- **Terms of Service Exclusions:** Unenforceable if your application still collects user data and serves content to residents in those jurisdictions.

**Key Takeaway:** Because web applications lack hard geographic borders, track and account for user locations and implement compliance controls rather than relying on fragile IP blocks or Terms of Service clauses.

---

<a id="q-1403" name="q-1403"></a>
### Question 1403: Zero-Trust Internal Networking: Segmentation, mTLS, and Least Privilege

> *Source: [The Faction Group LLC](https://www.facebook.com/reel/1570642284318450/)* · [⬆ Top](#top)

**The Problem / Risk:**
Deploying all services (such as a marketing dashboard, admin API, and production database) on a flat, shared network without authentication between internal calls lets a single vulnerability escalate into a full breach. If an attacker gets a shell on a compromised marketing container, they can reach the admin API and read production database credentials from environment variables.

**Hardening Steps:**
1. **Segment the Network:** Isolate services so each component can only reach the exact dependencies it requires (for example, the marketing tool cannot reach the database, and the admin API cannot reach marketing).
2. **Authenticate Internal Calls:** Require **mutual TLS (mTLS)** or service tokens for every service-to-service API call instead of trusting traffic based on network location.
3. **Apply Least Privilege:** Restrict every container, service account, and network rule to minimum required access—block outbound internet access for services that do not need it, and issue read-only database credentials where write access is unnecessary.

**Key Takeaway:** Zero-trust internal networking ensures that compromising one service gives an attacker access to only that service, not your entire infrastructure.

---

---

<a id="q-1404" name="q-1404"></a>
### Question 1404: Okay, what if you want to play with people outside of your home network?

> *Source: [Arjaythedev](https://www.facebook.com/reel/2445815335888306/)* · [⬆ Top](#top)

- For today's software engineering interview, explain how to host a Minecraft server. Sure, hosting a Minecraft server is just like running any other program.
- You just download the server.jar, start it up on your laptop or PC, and then people will be able to connect directly to your computer from your local network.
- If you want people outside of your home network to be able to access the server, you need to do something called port forwarding. It's quite simple.
- We basically just create a rule in our router that says when traffic comes in on this port, send it to this device and this port within our private network. Are there any downsides to this approach?
- Yeah, there's quite a few. First of all, if you shut off your PC or your home internet goes down, now nobody can play on your server.
- Second of all, now you're allowing traffic from all over the internet to come join your private network. This can be risky if you don't set things up carefully.
- Third of all, people have to memorize some IP address just to be able to connect. It's kind of a pain. Is there a better version of this? What do big servers do? Most major servers do something like this.
- Instead of just running everything on your own PC, instead you can rent a virtual machine or a server from a provider.
- So now your security issues are mitigated because it's not within your home network and it's always running. So anyone can play at any time.
- Another cool thing we can do is use DNS to get a more recognizable domain name for people to connect to. Now they don't have to recognize some IP.
- They just type this in and get forwarded to that IP and then they connect directly to your server.

---

<a id="q-1405" name="q-1405"></a>
### Question 1405: What type of vulnerabilities could be in my database?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1942749519701967/)* · [⬆ Top](#top)

- follow karo yrr, 500k bus hone hi wale hai🙂🙂
- Michael Jackson podcast, Michael Jackson alive, bakchod podcast
- sarcasm podcast, podcast clip, most Viral podcast, Fake Podcast, podcast fake , podcast reel , fake podcast expose, Abhishek kar podcast, instagrammeme viral bakch*d podcast part-15
- Disclaimer: This video is made for entertainment purposes only and has no connection to real events, people, or situations. It is purely fictional and should not be taken as reality. Viewer discretion is advised.
- #podcast #funny #fakepodcast podcast #viralvideo #podcaster #bakchodi fake podcast
- I'm honestly embarrassed to admit this, but my app got hacked this week. Someone found a security vulnerability that could have been corrupted me. Here's what happened. My app uses AI, and it's super expensive.
- So I added limits on how much of it each user could use. Someone found a way to remove those limits. And in theory, they could have racked up a $10,000 bill if they wanted to.
- This is one of the most common vulnerabilities I see. Imagine you're building a 2DList app with multiple users. Well, your 2DList table stores data for all of your users. But people don't have security for this.
- So then when somebody runs a query from the client side, likes like star from to do, your server passes that to your database, and now one person can see the data for all of your customers, not just themselves.
- Okay, that seems bad. How do I prevent it? Easiest fix is something called RLS or row level security. Here's how it works.
- You create some policy like this, which specifies what users can see or not see on certain tables.
- But this policy in place, when a user runs select star from to do's, instead of that command just running and then getting all the user data, this is now implicitly added under the hood by your database.
- So now they only see their own data in any case, much more secure.

---

<a id="q-1406" name="q-1406"></a>
### Question 1406: What is Vercel got hacked, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/3919136921725480/)* · [⬆ Top](#top)

- Secure your systems and data yourself.
- Versel got breached yesterday, and this isn't the first or last time that a major provider has been hacked. And I think this is only going to get more and more common as AI gets better.
- Whether or not you believe what Anthropic is saying about mythos being able to hack pretty much everything in the world, it is absolutely clear to me that now, the average hacker has access to much more powerful tools than they've ever had.
- While at the same time, a ton of companies are prioritizing shipping faster over things like security and reliability.
- So here are some basic things you should be doing to protect yourself, regardless of what provider you're on. First, rotate your keys.
- Now, of course you should do this after breach, but it should also be something you do almost every month.
- This way, if something gets exposed later, like old logs or old data, you don't have to be worried about those keys, they're no longer valid. Second, make sure you have audit logs in place.
- This lets you see exactly who's accessing your system and what they did. If you ever see something weird or unusual, you can catch it early, rotate your keys, and block the user.
- Third, always follow the principle of least privilege. Your services and keys should be limited to exactly what they need to do and no more.
- If something only needs to read data, well, the key should not allow it to call right endpoints. This way, when that key gets compromised, the danger is as small as possible. And lastly, always have a plan.
- Know what you're going to do when your data does get exposed. I know these companies are doing their best, but that shouldn't stop you from doing your best as well.
- And of course, if you want to stay up to date on software engineering best practices,

---

<a id="q-1407" name="q-1407"></a>
### Question 1407: Bro, is there anything I should double check before I launch my new website?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1851707842187036/)* · [⬆ Top](#top)

- Pre-deployment checklist for your web app: auth/authorization so users only access what they’re supposed to, input validation and sanitization so bad data and attacks do not slip through, CORS so only approved origins can talk to your API, rate limiting so spam does not crush your backend, expiring password reset links so old emails cannot become account takeovers, frontend error handling so users see clean fallback states instead of crashes, database indexes so your key queries stay fast, logging so you can see what broke in production, alerts so you hear about issues before your users do, and rollback so one bad deploy does not turn into a full incident.
- Ofc there is more but that is a good place to start!
- Yeah, I have a quick checklist for you. First, authorization. When a user's logged in, can they only access their own data and nothing else? Yeah, we have this in place.
- Once a user's logged in, they're only able to access resources that they're authorized to access. Anything else will fail. Second, are you validating and sanitizing all user inputs?
- Yes, I know about SQL injection and cross-site scripting. All forms and user input are sanitized and validated before making any kind of query to our database or being executed in any capacity.
- Is your course policy configured? Yes, we have course set up. Only request from Ardomain will be served by our API. Great, do you have rate limiting on all your API endpoints? Of course, we have rate limiting.
- The last thing I want is an unexpected bill from one of my users sending a million requests per minute. Will your password reset links expire? Of course, password reset links expire after 30 minutes.
- Nice, do you catch any unexpected errors in the front end? Yep, we have different screens for different types of errors and one catch all to make sure that the users never see a raw stack trace.
- We have indexing set up on your most common database operations. We have indexing on our most commonly queried fields, but nothing else. We don't want to increase right overhead if we don't have to.
- We do have logging so you can debug stuff and prod. We have some basic logging, but not too much. It gets expensive really quickly. Do you have alerts so you can be immediately notified of something breaks?
- Yes, we built alerts. I can't believe I have to go on call for my own personal project. Are you able to roll back if a deployment goes wrong?
- Yeah, we're following a blue green deployment strategy so we can quickly roll back to a prior version if needed. Nice man, just follow me for more tips and you should be good to go.

---

<a id="q-1408" name="q-1408"></a>
### Question 1408: How can I let other people access my local host without having to deploy?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1525223715208731/)* · [⬆ Top](#top)

- Hosting your own website
- Okay, here's the easiest possible way. You spend up a simple node server with something like NPM run dev. Now it's running on localhost 3000. This is where you are. Then just use NGROC.
- You can run a command like NGROC HTTP 3000. That'll expose port 3000 on your computer to some random URL NGROC gives you with the free tier.
- Then a user on another network can go to that URL and access whatever's running on your localhost. Wow, so that's like prod ready? Definitely not.
- But it is perfect for showing a website you're running on local to one of your friends or your mom and it gives you a really easy way to debug on localhost 4040.
- Or you can see requests coming in and what's going on with them. Okay, I have an old computer. What if I wanted to run a permanent server on that?
- If you want to self-host a more permanent solution like a dedicated server running in your house, a lot of people will use something like ZRock or a Cloudflare tunnel, which works in a very similar way.
- But it provides you a little bit more security at the cost of a little bit more complexity.

---

<a id="q-1409" name="q-1409"></a>
### Question 1409: And why is this better than session auth?

> *Source: [Arjaythedev](https://www.facebook.com/reel/845584738243769/)* · [⬆ Top](#top)

- Software Engineering: Authentication
- Authentication is one of the most annoying but also critical skills to have as a software engineer. Quick explanation of 3 different types: basic auth, session auth, and jwt auth.
- If you want a video on JWTs and how they work, I have another one on my page.
- For today's software engineering interview, explain how you'd handle authentication for a website. I would just use basic auth.
- On every single request from the client to the server will include this header with a base64 encoded version of their username and password, which the server can validate against our username and password in the database.
- Okay, so we have to share unencrypted credentials on every single request with this method. Can you do it another way? That's a good point. Instead, let's use session auth.
- A user will make one request with their username and password. We can validate it on the server side and issue them a session key via cookie, which is stored in memory on the server side.
- Any subsequent request from the client will include that session ID which we can validate against what we have in server memory so they don't have to send their username and password every time.
- Better, but this won't work in a distributed environment unless we're using a shared state with something like Redis. Okay, in that case, we can use JWT auth.
- The user will make a login request and the server will use a secret key to generate a JWT that they can pass back to validate themselves on every single request.
- This is better because we're not depending on server memory to store a session ID. Any server on the backend which has access to this secret key and the JWT pass from the client can validate that user.
- So no matter how many servers we have on the backend, if they have this secret key, they can validate that request.

---

<a id="q-1410" name="q-1410"></a>
### Question 1410: Does the same piece of data always get hashed to the same value?

> *Source: [Arjaythedev](https://www.facebook.com/reel/778607278131779/)* · [⬆ Top](#top)

- Small caveats: collisions are possible, but should be extremely rare with a strong hash function. When you salt, you usually hash the combined password + random string, ex hash(password + salt).
- There are many existing hash functions out there of varying strength. Some common ones are SHA-256, MD5, bcrypt & Argon2.
- For today's software engineering interview, please explain hashing.
- Hashing is the process of taking some data, running it through a hash function, which turns it into some data, which represents the original data, but it's completely different.
- Hashing functions have a few key properties. The output is always the same length. No matter how long this is, this output would be a certain number of bits. Secondly, hash functions are not reversible.
- Let's say I have a password, I run it through a hash function and it turns into this.
- I cannot take this output, run it through the hash function, and get my original password back, which is great for things like security.
- Yeah, while this value might look completely random, it is not the same input with the same hash function, will always produce the same output. This is super useful for things like storing hashed passwords.
- Okay, can you walk me through how you might use hashing to store passwords? Sure, let's say you're building a simple web application and you need to store user passwords.
- Well, instead of storing their passwords as plain text where any developer or you could look at them, you can store a hash instead. Here's how it works.
- When a user creates an account, you get their password, but instead of storing that in your database, we first run a hash function through it and add a random string called a salt.
- Then, we store this hashed value in our database instead of the string. When they go to log in, we can run the same hash function with the same salt, which will give us the same hashed value.
- So when we compare this to our database, we know it's the correct password, and they can log in. If our database ever was leaked, well, all the hackers would get is a bunch of random data and no passwords for our users.
- Much more secure.

---

<a id="q-1411" name="q-1411"></a>
### Question 1411: Okay, but how does it actually work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/672996008704425/)* · [⬆ Top](#top)

- oftware Engineering Interview: SSH
- SSH is one of the most fundamental tools you’ll use as a software developer. I use it all the time for logging onto remote servers for development and debugging production issues.
- For today's software engineering interview, please explain SSH. SSH or Secure Shell is a protocol that you can use to log in to a remote server and make secure communications over a potentially insecure network.
- It starts off with the standard TCP connection, usually on port 22, and then the client and the server attempts to agree on an SSH version for the communication to proceed. It makes sense, what's next?
- Next they agree on algorithms for things like the key exchange and further encryption once the connection has been made. Then do they generate keys with those algorithms?
- Exactly, we exchange the keys based on the agreed upon cryptography here, and those keys are used for the remainder of the session for the encryption. But when do we log in to the machine?
- All this is done before any authentication takes place, and we actually tell the server who we are. Now we can log in with something like a username and password, or a private and public key pair. Is that it?
- Pretty much, now you can do things like run commands, copy files, move things around on their remote server, and know that all your traffic is encrypted and secure.

---

<a id="q-1412" name="q-1412"></a>
### Question 1412: What is System Design: VPN, and how does it work?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1671050703564185/)* · [⬆ Top](#top)

- Super simple design for a vpn. Some client encrypts traffic, we send it out and back through a VPN tunnel.
- For today's software engineering interview, we'd like you to design a VPN. Okay, our VPN is basically just a proxy server.
- When a user makes any request over the network, instead of coming directly from their IP, we first forward it to our VPN server, which has its own IP, and then we send that traffic out over the internet, and the end users will never see where that request is coming from.
- Okay, so we've hidden their IP, but anybody can still see what requests are making over the network.
- Okay, when the users download our VPN, all their device will encrypt all their traffic before it ever leaves their device to be transferred over the network. It'll be transferred over the network as encrypted data.
- So basically gibberish. If you're on a public internet or somebody tries to snoop what you're doing, they won't see anything useful.
- Once that traffic actually gets to our VPN server, we'll decrypt it, send it out over the internet. As usual, when we get a response back, we'll encrypt it again, and send it back to the users for perfect security.
- And we only have one VPN server. We'll have VPN servers in different countries all over the world. This way, our users can pretend to be from whatever country they want without actually physically being in that country.

---

<a id="q-1413" name="q-1413"></a>
### Question 1413: How can we prevent people from just authorizing that once and then having permanent access to the account?

> *Source: [Arjaythedev](https://www.facebook.com/reel/1125805329436578/)* · [⬆ Top](#top)

- Software Engineering Interview: Stop Password Sharing
- This video was inspired by the amazing @tiffintech go check her out if you haven’t already.
- This is a classic case where the simple solution is also very effective, but not viable because it would destroy the UX. A very interesting engineering problem that could come up on an interview.
- For today's software engineering interview, we'd like you to explain how you'd prevent paying customers from sharing accounts.
- When a user signs up for an account, we'll force them to register exactly one device with two-factor authentication, maybe something like their phone or laptop.
- Then whenever anybody wants to log into that account, they have to present a two-factor authentication code in real time. But users don't actually log into Netflix that often.
- They just log in on their device once and then they're logged in.
- To stop that, every couple of days, we can randomly prompt people who are watching shows for whatever two-factor authentication code is currently on this device.
- If they don't have that device with them at the time, they're going to be logged out of that account. That sounds like a painful user experience. Can you think of another way to do this altogether?
- Instead of that, we can put together a suite of devices that we think are part of the user's household based on some anomaly detection and a couple of algorithms.
- We can use their public IP address plus a unique ID assigned to all devices in their network as their common devices.
- If we detect another household or another public IP with a router and a bunch of other devices that's commonly accessing that account, we can prompt the user and ask them if they're sharing their password.
- Now, what if the owner of the main account decides to go traveling and logs in from a hotel TV for a day or two?
- For one-off cases like this, we could either do the two-factor authentication for additional security or we could just let it go unless it becomes a pattern that this router is also repeatedly logging into this account, which would indicate long-term password sharing.

---

<a id="q-1414" name="q-1414"></a>
### Question 1414: I know I have the authentication on API keys set up correctly, so do you have any idea what might be up?

> *Source: [Arjaythedev](https://www.facebook.com/reel/757059720032730/)* · [⬆ Top](#top)

- pov: bros doesn’t know about CORS 💀
- Alright soooo this was actually me this week debugging this lol. Figured I can’t be the only person who didn’t know about it / how to navigate so I figured I’d make a quick video on it.
- CORS = cross origin resource sharing, security feature built into browsers to make sure you stay within intended domains on the web.
- Hey bro, for some reason the front end of the food ordering website can't access our backend APIs. Yeah, I know exactly what's wrong. Come sit down and I'll explain. Alright dude, here's what's happening.
- When your front end makes a request to your backend APIs, the browser is actually going to add a header to your call, specifying the origin of that request. Alright, that's fine at all.
- I mean, I saw successful requests in the logs of my backend services.
- That's right, your backend doesn't actually care about this, it's going to succeed because you have proper authentication setup and it's going to give back a proper response code with real data.
- Okay, but then why is it failing? Now, for additional security, your browser is looking for a certain header with that API response to make sure that that is an allowed domain that your website is intending to access.
- So I have to add that on the backend.
- Right, so your backend needs to return a successful response code with a 200 plus a header like this, access control, allow origin plus the specific domain name that we're intending to return to.
- And what if I want any website to be able to use my APIs? Well, you could return to access control allow origin star, but good luck getting that through InfoSec.

---

<a id="q-1415" name="q-1415"></a>
### Question 1415: Look solid, can you be more specific about how it actually works?

> *Source: [Arjaythedev](https://www.facebook.com/reel/3796815183796006/)* · [⬆ Top](#top)

- System Design: Encryption
- This is a simple explanation of how encryption works in some cases. The main goal is to make sure only the sender and receiver can read any message.
- For today's software engineering interview, we'd like you to explain how you'd handle end-to-end encryption for an app like Snapchat.
- Okay, let's say we have two users and one of them wants to send a message to the other user.
- A user will type up a message on their device, but before that's ever sent over the network, it'll be scrambled and turned into some unreadable string.
- This way, if we have developers debugging something or our app gets hacked, all they'll be able to get is a bunch of these useless strings.
- Now, when somebody wants to receive that message, the intended receiver will be able to decrypt it into the same message that was originally sent.
- When a user downloads the app, we'll generate a unique private key for them, which never, ever leaves their device.
- Now, each user will also have one public key that's stored in our server that other users of the app can access when needed.
- When a user wants to send a message, they'll encrypt it using a key, which is a combination of their own private key and the receiver's public key that we store in our key server.
- If the sender has to use their private key to encrypt the message, how does the receiver decrypt it?
- Using X3DH, the receiver will be able to get the same key that was used to encrypt the message with their own private key plus the public key of the sender of the message.
- Okay, so even with different private keys, they both end up with the same key that was used for encryption.
- Exactly, so now they can view the original message without anybody in the development or over the network being able to read that message.

---

<a id="q-1416" name="q-1416"></a>
### Question 1416: Yes its digital signature make it secure but there is more into it — How does it work and what are the key ...

> *Source: [BlackCask](https://www.facebook.com/reel/2472582926524333/)* · [⬆ Top](#top)

**Full Question:** Yes its digital signature make it secure but there is more into it — How does it work and what are the key takeaways?

- Yes its digital signature make it secure but there is more into it.
- Sensitive data should never be stored inside the token as
- JWT is not encrypted.
- It’s only encoded + signed.
- Anyone can decode the payload.
- If stored in localStorage, JavaScript can read it.
- Any XSS attack can steal it.
- Stolen token = attacker can impersonate user until expiry.
- So storage choice is critical.
- Safer option: HttpOnly cookies.
- JavaScript cannot access them → strong XSS protection.
- Cookies add risk: CSRF attacks.
- Mitigation: SameSite flag + CSRF tokens + short expiry + refresh rotation.
- JWT security depends on:
- Attack prevention
- Most breaches = JWT being readable in the browser does not automatically make it safe or unsafe.
- Itsweak implementation, not weak JWT.
- Save for future interviews

---

<a id="q-1417" name="q-1417"></a>
### Question 1417: Baby car, you are so pretty, pretty you are so pretty, pretty Where did you start?

> *Source: [BlackCask](https://www.facebook.com/reel/1298032582533859/)* · [⬆ Top](#top)

- In a real-world e-commerce system like Amazon, OOP concepts is used while designing modules like Product, Order, and Payment.
- 🔹 Encapsulation
- I kept sensitive data like price and user details private and exposed them via methods.
- Product class has private fields (price, stock) and public getters/setters with validation.
- ✔ Prevents invalid updates and improves data security
- I created a base Product class and extended it for different categories.
- Electronics, Clothing extend Product
- ✔ Reuse common fields like name, price, ID
- 🔹 Polymorphism
- Used method overriding for different behaviors.
- calculateDiscount() works differently for Electronics vs Clothing
- ✔ Same method → different business logic
- Used interfaces to define common behaviors.
- Payment interface → implemented by CreditCardPayment, UPIPayment
- ✔ Hides implementation, makes system flexible
- OOP helped me design a loosely coupled, scalable system where new product types or payment methods can be added with minimal code changes.

---

<a id="q-1418" name="q-1418"></a>
### Question 1418: Tech: Use OAuth 2.0 or JSON Web Token — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/1212921810618256/)* · [⬆ Top](#top)

- Authentication
- Tech: Use OAuth 2.0 or JSON Web Token.
- Layman: Only authenticated users or systems can access the API.
- Authorization
- Tech: Implement Role-Based Access Control (RBAC) or scope-based access.
- Layman: Even after login, users can only access APIs they are allowed to use.
- Admin → create/delete
- User → read only
- HTTPS Encryption
- Tech: Use HTTPS with TLS encryption.
- Layman: Data between client and server is encrypted so hackers cannot read it.
- Input Validation
- Tech: Validate request payloads and sanitize inputs to prevent attacks like SQL Injection.
- Layman: Check user inputs so malicious data cannot break the system.
- Rate Limiting
- Tech: Implement API throttling using API Gateway or middleware.
- Layman: Limit number of requests so attackers cannot overload the system.
- 100 requests per minute per user.
- API Gateway Security
- Layman: One centralized layer controls who can access backend services.
- Logging & Monitoring
- Tech: Track API calls using tools like Zipkin or Dynatrace.
- Layman: Monitor suspicious activity and detect security issues early.
- Token Expiry & Refresh
- Tech: Short-lived JWT tokens with refresh tokens.
- Layman: If a token gets stolen, it stops working quickly.
- Short Interview Answer:-

---

<a id="q-1419" name="q-1419"></a>
### Question 1419: What is To prevent unauthorized access, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/926856189679154/)* · [⬆ Top](#top)

- 1. Authentication – Use API keys, OAuth 2.0, JWT, or mTLS
- 2. Authorization – Role-based access (RBAC), scope-based permissions
- 3. HTTPS/TLS – Encrypt all API traffic
- 4. IP allowlisting / denylisting – Restrict trusted sources
- 5. API Gateway – Central security, validation, and policy enforcement
- To prevent overuse & abuse: 6. Rate limiting – Limit requests per user/IP 7. Throttling – Slow down excessive requests instead of failing 8. Quota limits – Daily/monthly usage caps 9.
- Caching – Reduce repeated API calls 10. Monitoring & alerts – Detect abnormal traffic and block attackers
- Extra best practices:
- Input validation
- WAF (Web Application Firewall)
- Logging & audit trails

---

<a id="q-1420" name="q-1420"></a>
### Question 1420: Your password is NEVER stored as plain text — How does it work and what are the key takeaways?

> *Source: [BlackCask](https://www.facebook.com/reel/2165325137630180/)* · [⬆ Top](#top)

- Instead, apps store a hashed version of your password.
- Here’s what happens: 1️⃣ You type your password 2️⃣ The app runs it through a cryptographic hash function (like bcrypt / Argon2) 3️⃣ The output is a random-looking hash 4️⃣ Only this hash is saved in the database
- Hashing is one-way (cannot be reversed)
- Even developers cannot see your password
- If the database is hacked, attackers get useless hashes
- 🧂 Salted passwords
- A unique random salt is added before hashing
- Prevents rainbow table & brute-force attacks
- Same password ≠ same hash
- 🧪 During login
- Entered password → hashed again
- Compared with stored hash
- Match = login success ✅
- Passwords are NOT:
- Encrypted and stored
- Saved in plain text
- Reversible by admins
- That’s how apps protect millions of passwords safely.

---

<a id="q-1421" name="q-1421"></a>
### Question 1421: What is Single entry point for all services, and how does it work?

> *Source: [BlackCask](https://www.facebook.com/reel/915374847653569/)* · [⬆ Top](#top)

- Single entry point for all services
- Centralized auth & security
- Rate limiting & DDoS protection
- Load balancing & fault tolerance
- API versioning without breaking clients
- Faster responses (request aggregation)
- Central logging & monitoring
- Hide internal services from public access
- API Gateway = control, security, simplicity at scale.

---

<a id="q-1422" name="q-1422"></a>
### Question 1422: Why is HTTPS safe even on public WiFi, when the hacker can see every packet?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1429534742223068/)* · [⬆ Top](#top)

- Interviewer: Why is HTTPS safe even on public WiFi, when the hacker can see every packet?
- Here’s the answer 👇
- HTTP sends data as plain text. Anyone on the same WiFi can read passwords and cookies.
- HTTPS = HTTP + TLS. TLS runs a handshake before any data is sent.
- Client Hello: browser sends supported TLS versions, cipher suites and a random value.
- Server Hello: server picks the cipher suite and sends its certificate.
- Browser verifies the certificate chain (a trusted CA signed it, domain matches, not expired).
- Key exchange (ECDHE): both sides create a shared secret without ever sending it. The hacker sees only public values, which are useless alone.
- Both derive session keys. All data is now encrypted with fast symmetric encryption (AES).

---

<a id="q-1423" name="q-1423"></a>
### Question 1423: Ask: "Do I ever need the original data back?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/3160324840829020/)* · [⬆ Top](#top)

- Hashing vs Encryption: the difference interviewers actually want 🤔
- 🔒 Hashing: one-way. No key. Same input → same fixed-size output. A tiny change → a totally different hash. You can't "decrypt" it.
- Encryption: two-way. Uses a key. The right key gets the original data back.
- No → hash it (passwords, integrity checks)
- Yes → encrypt it (cards, messages, files)
- Passwords: hash with a salt and a slow algorithm (bcrypt, Argon2). Never encrypt them
- Fast hashes like plain SHA-256 are poor for passwords
- MD5 / SHA-1 are broken for security
- Base64 is encoding, NOT encryption

---

<a id="q-1424" name="q-1424"></a>
### Question 1424: Passwords have worked for decades — why switch to passkeys?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1735193835274737/)* · [⬆ Top](#top)

- "Passwords have worked for decades — why switch to passkeys?" Here's what's actually broken ⚡
- Passwords have a fundamental design flaw: the SAME secret is typed by the user, sent over the network, and stored by the server — every single time. Each of those points is a place it can be stolen.
- Three real problems with passwords:
- A fake login page can trick you into typing your real password directly into an attacker's hands. The password itself doesn't know or care WHERE it's being entered.
- Server-side breaches
- Even "hashed" passwords stored on a server can be cracked if the hash is weak or the breach is large enough. One breached company can expose millions of reused passwords across OTHER sites too.
- Reuse across sites
- Most people reuse passwords. If one low-security site gets breached, attackers try that same password on your email, bank, etc. ("credential stuffing").
- The fix — Passkeys (public-key cryptography)
- Instead of one shared secret, your device generates a PAIR of mathematically linked keys:
- → A PRIVATE key that NEVER leaves your device (phone, laptop, security key)
- → A PUBLIC key that's sent to and stored by the website
- How login works:
- Website sends a random "challenge" to your device
- Your device signs that challenge using the PRIVATE key (unlocked by your fingerprint/face/PIN, locally — never sent anywhere)
- The signed response is sent back; the website verifies it using the PUBLIC key it already has
- Why this fixes all three problems:
- → Phishing-resistant: passkeys are cryptographically tied to the REAL website's domain — they simply won't work on a fake lookalike site, even if you're fooled into visiting it
- → No reuse risk: each website gets its own unique key pair, so a breach on one site can't be replayed on another
- Key principle: passkeys don't just make the secret harder to guess — they eliminate the shared secret entirely, so there's nothing valuable to phish or steal from a server breach.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1425" name="q-1425"></a>
### Question 1425: 4 servers, userId % 4. Add a 5th server → almost ALL user-to-server mappings change — How does it work and ...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/972234522556568/)* · [⬆ Top](#top)

**Full Question:** 4 servers, userId % 4. Add a 5th server → almost ALL user-to-server mappings change — How does it work and what are the key takeaways?

- 4 servers, userId % 4. Add a 5th server → almost ALL user-to-server mappings change. That's the modulo hashing trap ⚡
- Brute force: userId % number_of_shards → O(n) data movement on every scale change
- Optimal: Consistent Hashing → only a small fraction of data moves
- How it works:
- Draw a circle (hash ring) with values 0 to a large number
- Hash each SERVER onto a point on the ring
- Hash each USER onto a point on the ring
- Each user is served by the FIRST server found moving clockwise from their position
- Why adding/removing a server is cheap now:
- Only the users between the failed/new server and the NEXT server on the ring are affected — everyone else's mapping stays exactly the same.
- Node 2 fails → only Node 2's users move to Node 5 (the next node clockwise). Node 1's and Node 3's users are untouched.
- Bonus: Virtual Nodes (Vnodes) spread each physical server across 100-200 points on the ring, so failures distribute load evenly instead of dumping it all on one neighbor.
- Used by: DynamoDB, Cassandra, Discord, Akamai CDN.
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1426" name="q-1426"></a>
### Question 1426: Encryption vs Hashing 🔐 — Why Hash Passwords?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1050423567381933/)* · [⬆ Top](#top)

- Both scramble data
- But very different purpose
- Here's the answer 👇
- Encryption — Two Way 🔄
- Scrambles + can DECRYPT back ✅
- encrypt → "x7k9p2m4"
- decrypt → "password123" ✅
- Use for → credit cards 💳
- messages 💬 files 📁
- Hashing — One Way ➡️
- Scrambles data ✅
- CANNOT be reversed ❌
- No key. No decryption. Ever.
- hash → "ef92b778..."
- Cannot reverse 💀
- Same input → same hash ✅
- Encrypt passwords? 👇
- Attacker steals DB + key 💀
- Decrypts everything 😱
- Hash passwords? 👇
- Attacker steals DB 💀
- Gets only hashes ✅
- How Login Works
- Registration →
- Hash stored. Never password ✅
- Hash your input
- Compare with stored hash
- Match → logged in ✅
- Attacker pre-computes
- common password hashes
- Rainbow Table attack 💀
- Fix → add random SALT
- before hashing ✅
- "password123" + "x7k9" →
- unique hash every time
- Rainbow tables useless 🎯
- Best Algorithms
- bcrypt → best for passwords ✅
- argon2 → recommended 2024 ✅
- Hashing · Encryption · Salt ·
- bcrypt · argon2 · SHA256 ·
- Rainbow Table · One Way Function ·
- AES · Key Management · OWASP
- Encrypt = can decrypt 🔄
- Hash = cannot reverse ➡️
- Passwords → always hash 🔐
- Salt → rainbow tables dead 🧂
- 💬 Comment 'PDF' below 👇
- I'll DM complete security guide 📩
- 📸 instagram.com/codenexuswithashish

---

<a id="q-1427" name="q-1427"></a>
### Question 1427: You get OTP 🔢 — it's still valid?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/973800002130096/)* · [⬆ Top](#top)

- 30 seconds to use it ⏳
- Enter at 29 seconds ✅
- How does server know
- 🔴 What Most Think
- Server stores OTP in DB
- Starts 30 sec timer ⏳
- Checks your input
- Timer hits 0 → deletes ❌
- Completely wrong 😲
- What Actually Happens
- (TOTP Algorithm)
- TOTP = Time Based One Time Password
- Server NEVER stores OTP 😲
- No timer. No DB lookup. Ever.
- OTP = HMAC(secret_key + time_window)
- secret_key → shared once at setup
- time_window → current time
- split into 30 sec slots
- 10:00:14? → slot = 10:00:00
- Server computes OTP for that slot
- Your phone computes SAME OTP
- They match = valid ✅
- 10:00:31? New slot = new OTP
- Old OTP dead forever 💀
- Why 30 Seconds?
- RFC 6238 global standard 📋
- Too short → can't type fast 😤
- Too long → attacker has time 💀
- 30 sec = security + usability 🎯
- SMS OTP vs TOTP
- Server generates random number
- Stored in Redis (TTL 30 sec) ⚡
- Sent via Twilio/MSG91 📱
- You enter → Redis checks ✅
- TTL expires → dead 💀
- TOTP (Google Authenticator) 👇
- No SMS. No network needed 📵
- Pure math both sides 🧮
- No storage. No expiry job.
- Time window IS the expiry ✅
- More secure. Zero SMS cost 💰
- 🧠 Concepts used:
- TOTP · HOTP · HMAC · RFC 6238 ·
- Redis · TTL · SMS Gateway ·
- Twilio · MSG91 · Secret Key ·
- Time Window · Hash Function ·
- Rate Limiting · Brute Force Protection ·
- 2FA · Authentication Systems
- Server never stored
- Same second. Same answer 🧮

---

<a id="q-1428" name="q-1428"></a>
### Question 1428: The secret is that both your account and the authenticator app share the same secret key when you enable 2F...

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1760890408615704/)* · [⬆ Top](#top)

**Full Question:** The secret is that both your account and the authenticator app share the same secret key when you enable 2FA — How does it work and what are the key takeaways?

- Here’s what happens:
- 1. During setup, the server gives your app a unique secret key (usually through a QR code).
- 2. Both the server and your phone store this key securely.
- 3. Every 30 seconds, they combine this secret key with the current timestamp.
- 4. They run it through a cryptographic algorithm called TOTP (Time-based One-Time Password) using HMAC-SHA1.
- 5. The result is converted into a 6-digit code.
- Since both devices have:
- The same current time
- They independently generate the exact same code without communicating with each other.
- That’s why the app works completely offline.
- When you enter the code, the server performs the same calculation. If both values match (with a small time tolerance), you’re authenticated.
- No internet is required to generate the code—only to verify it.
- That’s the beauty of TOTP: simple, secure, and synchronized by time instead of network.
- 💬 Comment 'PDF' below 👇
- I'll DM you complete system
- design architecture for this 📩
- For 1:1 guidance & system
- design notes 👇

---

<a id="q-1429" name="q-1429"></a>
### Question 1429: What is Why This is Hard, and how does it work?

> *Source: [Codenexuswithashish](https://www.facebook.com/reel/1006137905333308/)* · [⬆ Top](#top)

- Humans authenticate with
- passwords + OTP 👤
- AI agents have no hands
- No eyes. No phone. 🤖
- They run 24/7 autonomously
- Talking to 100s of other
- agents simultaneously 🌍
- You can't give them a
- password to type every time ❌
- Solution → cryptographic identity 🔐
- Method 1 — API Keys
- Each agent gets a unique key 🔑
- Sends it with every request
- Other agent verifies it ✅
- Agent A → Agent B 👇
- "Here is my key: sk-agent-a-xxxx"
- Agent B checks → valid ✅
- Request processed
- Key gets stolen → attacker
- impersonates agent forever 💀
- No expiry. No rotation. Weak 🔓
- Best for → internal low risk only
- Method 2 — JWT + Private Key
- Agent A has a private key 🔏
- Kept secret. Never shared. Ever.
- Agent A also has a public key 🔓
- Shared openly with everyone ✅
- Authentication flow 👇
- Agent A creates a JWT token
- Signs it with private key 🔏
- Sends signed JWT to Agent B
- Agent B verifies signature
- using Agent A's public key 🔓
- Signature valid → Agent A is real ✅
- Signature invalid → impostor 💀
- Secret never travels
- over network ✅
- Even if JWT is stolen →
- expires in 60–300 seconds ⚡
- Useless after that 🎯
- Method 3 — mTLS
- Standard TLS → only server
- shows certificate to client
- One way trust 🤝
- Mutual TLS (mTLS) →
- BOTH agents show certificates
- to each other simultaneously 🪪🪪
- Like two spies meeting 👇
- Both show ID cards
- Both verify each other
- Before sharing ANY information
- Neither trusts the other blindly ✅
- Private key never leaves the agent — there is no credential to steal or replay.
- Used by → banking, healthcare,
- high security AI systems 🏦
- 🧠 Concepts used:
- API Keys · JWT · Private Key ·
- Public Key · mTLS · OAuth 2.0 ·
- Client Credentials Flow · DPoP ·
- Zero Trust Architecture ·
- Least Privilege · Short lived Tokens ·
- Certificate Authority · X.509 ·
- Token Expiry · Cryptographic Identity ·
- Agent Identity · Non Human Auth
- Humans use passwords 👤
- AI agents use math 🤖
- That's the difference 🔐
- 💬 Comment 'PDF' below 👇
- I'll DM you complete system
- design architecture 📩
- For 1:1 guidance and notes 👇

---

<a id="q-1430" name="q-1430"></a>
### Question 1430: What is Network Connectivity, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2602930206837311/)* · [⬆ Top](#top)

- Network Connectivity: Verify whether the producer application can establish a stable connection with Kafka brokers.
- Check broker ports (9092/9093), firewall rules, security groups, network policies, and connection timeouts. Use telnet or nc to validate connectivity.
- DNS Resolution: Check whether Kafka broker hostnames are resolving to the correct IP addresses. Use nslookup or dig to identify DNS issues, stale records, or inconsistent IP resolution that could cause intermittent connection failures.
- Advertised Listeners: Verify the Kafka broker's advertised.listeners configuration. Ensure brokers advertise the correct hostname and port that are accessible from the producer application.
- Incorrect advertised addresses can cause bootstrap connections to succeed but subsequent broker connections to fail.
- TLS/SSL Configuration: Validate secure communication between producers and brokers. Check certificate validity, truststore, keystore, hostname verification, and TLS protocol compatibility.
- SSL handshake failures can prevent successful broker connections.
- Broker Availability: Check Kafka broker health, CPU, memory, disk utilization, and network usage. Review broker logs for frequent restarts, connection failures, and resource exhaustion.
- Also verify cluster health and broker availability.
- Producer Logs & Retry Configuration: Analyze producer logs for errors such as TimeoutException, NetworkException, and DisconnectException. Monitor retry counts, request latency, and failed requests.
- Review configurations like retries, retry.backoff.ms, and request.timeout.ms to identify and handle transient failures.

---

<a id="q-1431" name="q-1431"></a>
### Question 1431: What is Authentication – Verify Application Identity, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1463388129195068/)* · [⬆ Top](#top)

- Enable SASL (Simple Authentication and Security Layer) to authenticate applications connecting to Kafka.
- Use SASL/SCRAM or SASL/OAUTHBEARER to verify the identity of producers and consumers.
- Each application should have its own credentials.
- This ensures that only authenticated applications can connect to the Kafka cluster.
- Authorization – Control Access to Kafka Resources
- Enable Kafka's ACL (Access Control List) authorization mechanism.
- Define which applications can read, write, or manage Kafka resources.
- For example, an Order Service consumer can read order-related events but should not access payment or customer-sensitive topics.
- Follow the Principle of Least Privilege.
- TLS Encryption – Secure Data in Transit
- Enable TLS/SSL encryption for communication between Kafka brokers, producers, and consumers.
- Use SSL certificates to establish secure connections.
- TLS prevents unauthorized parties from intercepting or reading sensitive customer information while it travels across the network.
- Use mutual TLS (mTLS) when certificate-based client authentication is required.
- Topic-Level Permissions – Restrict Sensitive Topics
- Configure ACLs at the individual topic level.
- Grant READ permission only to applications that genuinely require access to a particular topic.
- customer-events → Only Customer Service can consume.
- payment-events → Only Payment Service can consume.
- order-events → Only Order Management Service can consume.
- Avoid granting wildcard access to all topics.
- Consumer Group Permissions – Restrict Consumer Access
- Configure appropriate ACLs for Kafka consumer groups.
- Allow applications to access only their designated consumer groups.
- Prevent unauthorized applications from joining legitimate consumer groups or accessing their offsets.
- This helps maintain isolation between different microservices.

---

<a id="q-1432" name="q-1432"></a>
### Question 1432: What is Verify the JWT exp claim, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1432381205376479/)* · [⬆ Top](#top)

- First, decode the problematic token and check whether it actually contains an exp (expiration) claim and whether the timestamp is correct. Also verify that the token is expired according to the server's current time.
- Check JWT validation configuration
- Ensure the JWT library is configured to validate expiration automatically. Some implementations may validate the signature but not enforce exp unless expiration validation is explicitly enabled.
- Make sure the application rejects tokens when exp < currentTime.
- Check custom authentication/filter logic
- In Spring Boot, inspect the OncePerRequestFilter or custom JWT authentication filter.
- A common bug is catching ExpiredJwtException or another validation exception and continuing the request instead of returning 401 Unauthorized.
- Claims claims = jwtService.validateToken(token);
- // authenticate user
- } catch (ExpiredJwtException e) {
- response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
- Compare security configuration across APIs
- If only some APIs accept expired tokens, check whether those endpoints are using a different SecurityFilterChain, authentication filter, gateway, or authorization configuration.
- Make sure every protected endpoint goes through the same JWT validation mechanism.
- Check API Gateway / cached authentication
- If a gateway or service mesh is involved, verify that authentication isn't being cached beyond the token's lifetime.
- Also check whether downstream services trust headers such as X-User, Authorization, or previously generated authentication information without independently validating the JWT.
- Add negative tests and verify clock synchronization
- Create integration tests using tokens that are already expired and confirm every protected API returns 401.
- Also verify server/container clocks are synchronized because incorrect system time or timezone handling can cause expiration checks to behave unexpectedly.

---

<a id="q-1433" name="q-1433"></a>
### Question 1433: What is Centralize Security Configuration, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1059939320263520/)* · [⬆ Top](#top)

- Create a common SecurityConfig class using Spring Security’s SecurityFilterChain. Define which endpoints are public and which require authentication or specific roles/authorities.
- This ensures all APIs follow the same security rules.
- Use a Common Authentication Mechanism
- Use a standard mechanism such as JWT (JSON Web Token) or OAuth2 for authenticating users.
- A custom security filter, such as a JWT authentication filter, can validate the token once for incoming requests and populate the Spring Security context.
- Implement Role-Based Authorization
- Define roles or authorities such as ROLE_ADMIN, ROLE_USER, etc. Then apply authorization rules centrally using methods such as hasRole(), hasAuthority(), or annotations like @PreAuthorize.
- This avoids duplicating authorization logic across APIs.
- Use Spring Security Filters
- Security filters run before the request reaches the controller. A custom filter can extract the JWT/token from the request, validate it, identify the user, and set the Authentication object in SecurityContextHolder.
- Therefore, every protected API automatically gets the same authentication behavior.
- Keep Controllers Focused on Business Logic
- Controllers should not manually validate tokens, passwords, or roles. They can simply assume that Spring Security has already authenticated the request and use the authenticated user's details when required.
- This makes the code cleaner and easier to maintain.
- Handle Security Errors Centrally
- Configure AuthenticationEntryPoint for unauthenticated requests and AccessDeniedHandler for authenticated users who do not have sufficient permissions.
- This provides consistent 401 Unauthorized and 403 Forbidden responses across all APIs.

---

<a id="q-1434" name="q-1434"></a>
### Question 1434: How do you use a Centralized Secrets Management System?

> *Source: [Codewithsushant](https://www.facebook.com/reel/2144135229468307/)* · [⬆ Top](#top)

- Store all sensitive information in a dedicated secrets manager such as HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, or Google Secret Manager instead of hardcoding them in the application.
- This provides centralized control, auditing, and secure access.
- Implement Role-Based Access Control (RBAC)
- Grant each microservice access only to the secrets it actually needs by following the principle of least privilege.
- This minimizes the impact if a service is compromised and prevents unauthorized access to sensitive data.
- Encrypt Secrets at Rest and in Transit
- Ensure secrets are encrypted while stored using strong encryption standards (e.g., AES-256) and while being transmitted using TLS/HTTPS. This protects sensitive data from interception and unauthorized access.
- Enable Automatic Secret Rotation
- Regularly rotate API keys, database passwords, and other credentials automatically.
- Automated rotation reduces the risk of long-lived credentials being exploited and helps maintain compliance with security best practices.
- Inject Secrets Securely at Runtime
- Provide secrets to applications through environment variables, mounted secret volumes, or sidecar containers at runtime rather than storing them in source code, configuration files, or container images.
- This keeps secrets out of version control and build artifacts.
- Monitor, Audit, and Log Secret Access
- Maintain audit logs for every secret access, modification, and rotation.
- Continuously monitor these logs for unusual activity and integrate them with security monitoring tools to quickly detect and respond to potential security incidents.

---

<a id="q-1435" name="q-1435"></a>
### Question 1435: What is Tenant Isolation & Data Management, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1999600654016495/)* · [⬆ Top](#top)

- Design the system so that each tenant's data is securely isolated.
- This can be achieved using separate databases, separate schemas, or a shared database with tenant-specific identifiers, depending on scalability, security, and cost requirements.
- Independent Microservices
- Break the application into small, independent services such as Authentication, User Management, Billing, Notifications, and Reporting.
- Each service should own its data and business logic, allowing independent development, deployment, and scaling.
- API Gateway & Tenant Identification
- Use an API Gateway as the single entry point for all client requests.
- The gateway authenticates users, identifies the tenant from JWT tokens, headers, or subdomains, and routes requests to the appropriate microservices while enforcing security and rate limiting.
- Scalability & Performance
- Deploy microservices using containers (Docker) and orchestrate them with Kubernetes or similar platforms.
- Enable auto-scaling, load balancing, and caching (e.g., Redis) so that high-demand tenants do not affect the performance of others.
- Security & Access Control
- Implement strong authentication and authorization using OAuth 2.0 or JWT.
- Apply Role-Based Access Control (RBAC), encrypt sensitive data both in transit and at rest, and ensure that every service validates tenant identity before processing requests.
- Monitoring, Logging & Fault Tolerance
- Use centralized logging (ELK Stack), monitoring (Prometheus & Grafana), and distributed tracing (Jaeger or Zipkin) to track requests across services.
- Implement circuit breakers, retries, and message queues (Kafka or RabbitMQ) to improve reliability and handle service failures gracefully.

---

<a id="q-1436" name="q-1436"></a>
### Question 1436: If you can explain this architecture, you're already thinking like a backend engineer — How does it work an...

> *Source: [Codewithsushant](https://www.facebook.com/reel/1576427537447269/)* · [⬆ Top](#top)

**Full Question:** If you can explain this architecture, you're already thinking like a backend engineer — How does it work and what are the key takeaways?

- WhatsApp at scale: 📩 Billions of users ⚡ Millions of messages per second 🔒 End-to-end encryption 🌍 Global availability.

---

<a id="q-1437" name="q-1437"></a>
### Question 1437: Here's a caption optimized for an Instagram Reel: — Want to build APIs like a pro?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1530986311596513/)* · [⬆ Top](#top)

- A great API isn't just about making requests work—it's about creating a clean, secure, and scalable experience for developers.
- In this reel, you'll learn the 10 API Design Best Practices every backend developer should follow: ✅ RESTful resource naming
- Proper HTTP methods
- Path & query parameters
- Standardized responses
- Error handling
- Authentication & Authorization
- API Versioning
- Documentation & more!

---

<a id="q-1438" name="q-1438"></a>
### Question 1438: What is Introduce an API Gateway, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1017116237791922/)* · [⬆ Top](#top)

- Place an API Gateway between external clients and microservices.
- Expose only public APIs while blocking direct access to internal services.
- The gateway can handle routing, authentication, rate limiting, and request validation.
- Separate Public and Internal APIs
- Clearly distinguish between external-facing APIs and internal service APIs.
- Keep internal APIs accessible only within the private network or service mesh.
- This ensures sensitive endpoints cannot be accessed directly by external users.
- Implement Strong Authentication and Authorization
- Use secure authentication mechanisms such as OAuth 2.0 or JWT.
- Apply Role-Based Access Control (RBAC) or Attribute-Based Access Control (ABAC) to ensure only authorized users and services can access sensitive APIs.
- Follow the principle of least privilege.
- Use Network Segmentation and Service Mesh
- Deploy microservices in private subnets and restrict communication through firewall rules or security groups.
- Use a service mesh (e.g., Istio or Linkerd) to enforce mutual TLS (mTLS) and service-to-service authorization.
- This prevents unauthorized internal and external access.
- Enable Continuous Security Monitoring
- Implement API logging, monitoring, and auditing to detect suspicious access attempts.
- Use intrusion detection, anomaly detection, and real-time alerts to identify exposed or misused APIs quickly.
- egularly review logs for security incidents.
- Adopt Secure API Lifecycle Practices
- Maintain an API inventory and classify APIs as public or internal.
- Perform regular security testing, vulnerability scanning, and API reviews before deployment.
- Automate security checks in the CI/CD pipeline to prevent accidental exposure of sensitive endpoints.
- #code #java #tech systemdesign #Microservices

---

<a id="q-1439" name="q-1439"></a>
### Question 1439: What is End-to-End Encryption, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1467044588078678/)* · [⬆ Top](#top)

- Encrypt banking events both in transit (TLS/SSL between producers, brokers, and consumers) and at rest (encrypted Kafka topics/disks).
- This ensures sensitive customer and transaction data remains protected from unauthorized access.
- Strong Authentication & Authorization
- Use SASL/OAuth2, Kerberos, or mTLS for authentication and implement Role-Based Access Control (RBAC) or Kafka ACLs. This guarantees that only authorized applications and users can publish or consume sensitive events.
- Data Masking & Tokenization
- Avoid sending raw account numbers, card details, or PII through Kafka. Apply tokenization, masking, or field-level encryption to sensitive fields so that even if data is exposed, critical information remains protected.
- Audit Logging & Monitoring
- Enable comprehensive audit logs for producer, consumer, and broker activities. Integrate with SIEM tools to continuously monitor access patterns, detect anomalies, and support regulatory compliance requirements.
- Secure Topic & Network Configuration
- Isolate Kafka clusters within private networks, restrict access through firewalls/security groups, and enforce topic-level permissions.
- Separate environments (development, testing, production) to reduce the risk of unauthorized data exposure.
- Compliance, Retention & Disaster Recovery
- Configure retention policies carefully to avoid storing sensitive data longer than necessary.
- Implement secure backups, replication, and disaster recovery processes while ensuring compliance with regulations such as PCI-DSS, GDPR, and banking security standards.

---

<a id="q-1440" name="q-1440"></a>
### Question 1440: How do you use Network Segmentation & Private Networking?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1721432919035800/)* · [⬆ Top](#top)

- Restrict the microservice so it is accessible only inside the internal network. Deploy it in a private subnet/VPC and block all public internet access using firewalls, security groups, or Kubernetes Network Policies.
- This ensures only trusted internal services can reach it.
- Implement Mutual TLS (mTLS)
- Use mTLS for service-to-service authentication. In mTLS, both client and server verify each other’s certificates before communication happens.
- This prevents unauthorized services from connecting and encrypts traffic between microservices.
- Apply Strong Authentication & Authorization
- Every internal request should be authenticated using mechanisms like JWT tokens, OAuth2, or service identities.
- Also enforce role-based or policy-based authorization so each service can only access what it truly needs (Principle of Least Privilege).
- Use an API Gateway or Service Mesh
- Introduce tools like Istio, Linkerd, or an API Gateway to centrally manage internal communication security.
- These tools help enforce authentication, traffic encryption, rate limiting, and access control policies consistently across all services.
- Enable Firewall Rules & Zero Trust Policies
- Adopt a Zero Trust model where no service is trusted by default, even inside the network. Configure strict ingress and egress firewall rules so only approved services and ports can communicate with the microservice.
- Monitor, Log, and Audit Internal Traffic
- Enable centralized logging and monitoring for all service-to-service communication.
- Use tools like Prometheus, Grafana, ELK Stack, or SIEM solutions to detect suspicious activity, unauthorized access attempts, or abnormal traffic patterns in real time.

---

<a id="q-1441" name="q-1441"></a>
### Question 1441: What is JWT Authentication in 60 seconds, and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/970961972342119/)* · [⬆ Top](#top)

- From login to secure data access — here’s how tokens keep your apps fast, stateless, and protected. ⚡
- No sessions. No fuss. Just clean, scalable auth.
- Build smarter APIs
- 🛡️ Secure every request
- Ship production-ready systems

---

<a id="q-1442" name="q-1442"></a>
### Question 1442: Choosing the right API isn’t about hype—it’s about fit. ⚙️ — The real skill?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1009598608415595/)* · [⬆ Top](#top)

- REST for simplicity & speed 🚀
- SOAP for security & reliability 🔐
- GraphQL for flexibility & precision 🎯
- Each has its place. The real skill? Knowing when to use what.

---

<a id="q-1443" name="q-1443"></a>
### Question 1443: What is User Authentication Step 1 – Username/Password , and how does it work?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1243252447973403/)* · [⬆ Top](#top)

- User sends login request to Auth Service (API Gateway → Auth Service)
- Validate credentials using User Service / DB
- If valid → move to OTP verification stage (don’t issue JWT yet)
- Generate OTP (Step 2)
- Auth Service calls OTP Service (separate microservice)
- Generates secure random OTP (6 digits)
- Stores OTP in Redis (with expiry, e.g., 2–5 mins)
- Associates OTP with userId/sessionId
- Send OTP (Step 3)
- OTP Service triggers Notification Service
- Email (SendGrid)
- OTP is sent to registered mobile/email
- OTP Verification (Step 4)
- User submits OTP → API Gateway → Auth Service
- Auth Service calls OTP Service to validate:
- Check expiry
- Retry attempts (prevent brute force)
- Generate JWT Token (Step 5)
- If OTP is valid:
- Issue JWT / Access Token
- Optionally generate Refresh Token
- Now user is fully authenticated
- Security Best Practices
- Store OTP in Redis (not DB) for fast expiry
- Encrypt sensitive data
- Limit OTP attempts (e.g., max 3 tries)
- Add rate limiting (API Gateway level)
- Use HTTPS + secure headers

---

<a id="q-1444" name="q-1444"></a>
### Question 1444: How do you use an Identity Provider Auth Server ?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1479769770181958/)* · [⬆ Top](#top)

- Implement a centralized authentication server like OAuth2 / OpenID Connect (e.g., Keycloak, Auth0).
- Handles login, token generation (JWT)
- Avoids duplicating auth logic in every microservice.
- JWT-Based Authentication
- After login, the client receives a JWT token
- Each microservice validates the token instead of calling auth service repeatedly
- Stateless & scalable.
- API Gateway as Security Entry Point
- Route all requests through API Gateway
- Perform authentication & basic authorization here
- Reject invalid requests before hitting microservices.
- Centralized Authorization (RBAC)
- Use Role-Based Access Control (RBAC)
- Store roles/permissions in Auth Server
- Microservices enforce authorization based on token claims.
- Token Validation in Each Service
- Each microservice independently validates JWT signature
- No need to call auth server every time → improves performance.
- Secure Communication Between Services
- Use mTLS (Mutual TLS) or service-to-service tokens
- Ensures internal communication is also secure.

---

<a id="q-1445" name="q-1445"></a>
### Question 1445: API Gateway = Brain of Microservices — 🔐 Why it matters?

> *Source: [Codewithsushant](https://www.facebook.com/reel/1427098635864858/)* · [⬆ Top](#top)

- Without it ❌ Chaos & security risks
- With it ✅ Control, security & scalability
- 🔐 Why it matters?
- Auth & security
- Rate limiting 🚫
- Smart routing
- Monitoring & logs
- Like a security guard + traffic controller 🎯
- Use it in: Microservices, Banking, E-commerce
- Save for System Design prep.
- #SystemDesign #APIGateway #Microservices #JavaDeveloper #BackendDevelopment SpringBoot ScalableSystems InterviewPrep

---

<a id="q-1446" name="q-1446"></a>
### Question 1446: Who owns the outcome when AI is wrong?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/2627687727648010/)* · [⬆ Top](#top)

- Data Governance vs AI Governance
- Data governance and AI governance are connected, but they do not protect the same thing.
- Data governance asks:
- Can we trust this data?
- AI governance asks:
- Data governance protects the inputs, quality, privacy, lineage, and consistency of data before it is used.
- AI governance protects the outputs, decisions, fairness, explainability, performance, and accountability of AI systems after they are used.
- Both are needed.
- Bad data can lead to bad AI.
- Poor AI governance can turn even good data into risky decisions.
- To build trustworthy AI, organisations need strong foundations on both sides:
- Reliable data
- Clear ownership
- Security controls
- Audit trails
- Bias monitoring
- Human oversight
- Explainable decisions
- Accountability for outcomes
- AI governance does not replace data governance.
- It builds on top of it.

---

<a id="q-1447" name="q-1447"></a>
### Question 1447: What is Cyber attacks come in many forms, and how does it work?

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/885631671264577/)* · [⬆ Top](#top)

- Understanding the basic types helps you stay safer online and recognise common risks before they become serious.
- Simple security habits matter:
- Use strong, unique passwords
- Enable multi-factor authentication
- Keep software updated
- Be careful with unknown links and attachments
- Never share sensitive information without checking the source
- Cybersecurity is not only for IT teams. Every internet user should know the basics.

---

<a id="q-1448" name="q-1448"></a>
### Question 1448: End-to-End Encryption E2EE ensures that data is encrypted on the sender’s device and decrypted only on... —...

> *Source: [DataDrivenInsights](https://www.facebook.com/reel/902201242342299/)* · [⬆ Top](#top)

**Full Question:** End-to-End Encryption (E2EE) ensures that data is encrypted on the sender’s device and decrypted only on... — How does it work and what are the key takeaways?

- End-to-End Encryption (E2EE) ensures that data is encrypted on the sender’s device and decrypted only on the recipient’s device.
- No intermediaries—including servers, service providers, or network operators—can read or modify the content in transit.
- In an E2EE model, encryption keys are generated and stored at the endpoints. Even if data passes through multiple servers, it remains unreadable without the recipient’s private key.
- This design protects against data breaches, man-in-the-middle attacks, and unauthorized access.
- Why it matters:
- Guarantees message confidentiality
- Prevents server-side data exposure
- Strengthens user privacy and trust
- Critical for messaging, payments, and sensitive communications
- Key takeaway:
- With end-to-end encryption, security is enforced by design—not by trust in intermediaries. Only the intended sender and receiver can access the data.

---

<a id="q-1449" name="q-1449"></a>
### Question 1449: How do you design the core entities and HLD for a ride-sharing app like Uber?

> *Source: [DietCokeCode](https://www.facebook.com/reel/2658217164640670/)* · [⬆ Top](#top)

- You have opened the app and the destination is working for 5 entities Quarantities are driver, rider, fare, ride and location In sub entities, some information will be stored Like driver details, vehicle, model, ear and availability status Riders will include name, contact and payment method In fare and destination, pick up destination, estimated fare and ETA You can get requests from ride to ride, like rider, driver, status, route, final fare and time stamps Last is location, driver's real-time latitude, longitude and last update time stamp Because it is important to match the driver with riders Now let's define the app according to our requirement To calculate the fare, post-slash fare, pick up location and destination Which will return the fare Second, to request the rights, post-slash rights, fare ID Which will return the ride The location of the driver will change again and again So for that, update driver location is API Post-slash driver, slash location, latitude and longitude will go to the body Finally, to reject the ride except for the patch, slash rights, slash ride ID One important thing is that the driver's ID is not in the body It comes from the cookie or JWT You can trust the user ID session or JWT by coming from time to time Use the ID session or JWT Time stamp, service, generate and fare estimate, like the value of the data is fetched Now let's explain in next deal, high level design

---

<a id="q-1450" name="q-1450"></a>
### Question 1450: Why can anyone decode a JWT payload in Base64, and why shouldn't you store secrets in it?

> *Source: [DietCokeCode](https://www.facebook.com/reel/1465673015709845/)* · [⬆ Top](#top)

- This is the exact guide that helped 7 clients land tech roles. It includes:
- 1. The exact resume + email template that helped land interviews 📝
- 2. The exact interview prep that helped land offers 🤝
- All of this material for $19.99 USD. I also added free cyber, cloud, and IT support projects.
- Interview is a common question. Interview gives you a JWT token. It puts it in an online base 64 decoder. And within seconds, all the information is decoded within it.
- And honestly, for the first time, it seems very tricky to listen to it. But to understand its answer, we have to understand the three parts of JWT. Header, payload and signature. First of all, we clear a misconception.
- Encoding is not encryption. Encoding is simple. It converts a data format into another format. Like a base 64 encoding. It can easily decode any JWT's first two parts. Header and payload are basic 64 URL encoded.
- Header tells us that which signing algorithm is using it. There are claims in payload, like user ID, role and token expiry. So yes, anyone can decode these two and read. But now it comes to the real story, the signature.
- Server encoded header and payload is taken. And a cryptographic algorithm is generated by the signature of the signature. Now when you send this JWT with any request, the server verifies its signature by itself.
- If the verification is successful, then the server gets to know that the token's content is not tampering with it. And the token trusted issue is signed. Then the server expires and the permission is also checked.
- So remember, the security mechanism of the JWT is not to hide the payload. Instead, it is to verify its authenticity and integrity. That's JWT.

---

<a id="q-1451" name="q-1451"></a>
### Question 1451: 2 out of 10 Bina login, Bina password Hacker can be found on your server In America, NSN said to patch and ...

> *Source: [DietCokeCode](https://www.facebook.com/reel/2190135405049968/)* · [⬆ Top](#top)

**Full Question:** 2 out of 10 Bina login, Bina password Hacker can be found on your server In America, NSN said to patch and offline the website But how?

- AI is now finding critical vulnerabilities in the code that powers the internet. 🚨
- PHP2Shell is a reminder that keeping your systems patched is no longer optional.
- Is your PHP version updated?
- 21st October, UK, France, Germany, Netherlands, Belgium In sub countries, to put its government websites down Vaja, 2 vulnerabilities In a such language, 20% websites are found in internet PHP PHP 2 Shell 2 critical bugs are found PHP core with CVT score 9.2 out of 10 Bina login, Bina password Hacker can be found on your server In America, NSN said to patch and offline the website But how?
- PHP memory is over So, a break is applied Request is done But, the internal data is initialized before And some internal data references are kept after the memory is free Point is, the address of the memory Like someone's house The house is broken But, it is written in the register Hacker first takes the memory in the state Then, the memory can be overridden from its data And when PHP goes back to the old address Then, it can be found there Hacker's data And, in a vulnerable situation, PHP can execute it The most dangerous thing is, This is the first trigger of the application code of the request processing And, even if it is interesting, who found this bug?
- AI model and security researchers Open AI, Waze and Google, like this player, were aware of this discovery But, before patch, it was leaked And, AWS researchers detected a 17-october possible exploitation attempt From the complete disclosure, it was 4 days before And, the most important thing is, if you have a PHP website, then check it out Your version is not patched or not And, you can migrate it Because, now, the bug is not only found in hackers And, AI is also found And, the race has begun

---

<a id="q-1452" name="q-1452"></a>
### Question 1452: How would you design this to handle 40,000 RPS ?

> *Source: [Latentism](https://www.facebook.com/reel/1429376465944714/)* · [⬆ Top](#top)

- Hints ⚡➡️ The challenge is to stop the traffic before it overwhelms your backend.
- Think about: • WAF and CDN-level filtering • Distributed rate limiting • Per-account and per-device limits • CAPTCHA based verification • Protecting email/SMS services from request spikes • Keeping legitimate users
- The tricky part? Every extra security layer must work without becoming another bottleneck.
- #SystemDesign #BackendEngineering #CyberSecurity #RateLimiting #WebSecurity SoftwareEngineering EngineerBeatsAI

---

<a id="q-1453" name="q-1453"></a>
### Question 1453: PHP developers were mocked for years for using “one of the worst programming languages.” 💀 — How does it wo...

> *Source: [Latentism](https://www.facebook.com/reel/29531191613234902/)* · [⬆ Top](#top)

**Full Question:** PHP developers were mocked for years for using “one of the worst programming languages.” 💀 — How does it work and what are the key takeaways?

- But PHP never disappeared. It kept powering websites, platforms, and businesses while its developers continued building and maintaining real-world software.
- Now, security research and ongoing patches are reminding everyone how much engineering work goes into maintaining a language used across the web.
- PHP continues to evolve.
- Its ecosystem still matters.
- Security improvements require serious engineering.
- Social media popularity doesn't determine a language's real-world value.
- Maybe PHP developers deserve more respect than the memes ever gave them. 👀🔥
- #PHP #Programming #WebDevelopment #SoftwareEngineering #CyberSecurity TechNews OpenSource EngineerBeatsAI

---

<a id="q-1454" name="q-1454"></a>
### Question 1454: What caused the critical PHP vulnerability, and how do you patch and prevent RCE flaws?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1359610952768702/)* · [⬆ Top](#top)

- PHP2Shell, PHP vulnerability, PHP security, CVE 2026, remote code execution, RCE attack, OpenAI GPT 5.6 Sol, cybersecurity news, website security, PHP exploit, server security, backend development, memory corruption, critical vulnerabilities, government websites, security patches, web development, software engineering
- Dunea bHB curve & government website john & win UA php Dunea bHB php Dunea bHB php php php RCD.
- And success carry part, this exploit can make a proof of concept already publicly available and don't know one ability's score 9.2 out of 10.
- So PHP has released security patches from Turan emergency security and if you are also using PHP in your production environment, then update Turan. Follow this video.

---

<a id="q-1455" name="q-1455"></a>
### Question 1455: How do proper authentication protocols JWT / OAuth / HMAC replace insecure trust assumptions?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/1808560913843972/)* · [⬆ Top](#top)

- Here’s how mTLS lets backend services verify each other.
- [mtls, mutual tls, tls explained, mutual authentication, service to service authentication, backend security, system design]
- See this video once. This is exactly how back in service communicate, let's say, want some user data from service B.
- But service B cannot trust service A directly, so it asks service A, first certificate to be shown and this is where MPLS come in, which is mutual TLS.
- In normal TLS clients verify the server identity, but in MPLS both verify each other.
- So service A will present sit certificate to service B and service B will check if the certificate are valid and from that trusted domain.
- And service B will also give it certificate to service A and service A will verify it. And after this verification is done then only the secure connection is formed between these two services.
- So now our random service cannot enter the network and pretend to be either service A or service B. So this was MPLS and follow via monthly talks for more system design concept

---

<a id="q-1456" name="q-1456"></a>
### Question 1456: What is the difference between Access token vs refresh token explained, and when should you use each?

> *Source: [Ymantriitalks](https://www.facebook.com/reel/27014738384867469/)* · [⬆ Top](#top)

- access token, refresh token, token authentication, authentication flow, authorization server, API security, backend development, token expiration, session management, protected APIs, login flow, backend interview, system design, OAuth 2.0, JWT authentication, REST API, secure authentication, software engineering

---

<a id="q-1457" name="q-1457"></a>
### Question 1457: What is OAuth 3...2...1, and how does it work?

> *Source: [ByteByteGo](https://www.facebook.com/reel/669079131811527/)* · [⬆ Top](#top)

- OAuth lets you log into apps without sharing passwords. Let's figure out how it works. When you try to use an app, it will direct you to log in at an identity provider.
- This site gives the app a special ticket called an access token to access your data instead of asking for your password. So OAuth is users, servers, and identity providers working together.
- The flow goes, you try to use an app. The app redirects you to login at the identity provider. The identity provider sends an authorization token to the app.
- The app shows the token to the server and the server grants access. There are other types of flows like for apps that own your data or for server to server communication.
- But in the end, OAuth enables secure access without sharing passwords across all your apps.

---

<a id="q-1458" name="q-1458"></a>
### Question 1458: Ever wondered why senior engineers often write fewer lines of code to solve complex problems compared to ju...

> *Source: [TechWorld with Nana](https://www.facebook.com/reel/2412938286179176/)* · [⬆ Top](#top)

**Full Question:** Ever wondered why senior engineers often write fewer lines of code to solve complex problems compared to junior developers?

- It all comes down to a shift in mindset. When a performance bottleneck happens, a junior dev often tries to optimize individual code snippets.
- A senior engineer traces the entire request—checking HTTP formats, database query efficiencies, and payload sizes across the complete software development life cycle.
- Moving past basic syntax and building a strong foundation in IT fundamentals is what truly drives long-term tech career progression.
- Understanding system architecture helps you design scalable applications instead of just patching code.
- Junior writes 100 lines of code. Senior writes 20. Both solve the same problem. What's the difference? It's not about coding skills. It's about understanding the system.
- A junior engineer gets a task, add user authentication. They Google authentication tutorial, copy the code. It works. Senior engineer gets the same task before writing any code.
- They first ask, where are we storing user data? What database are we using? Are we doing session-based or token-based authentication? How does the front-end send credentials to the backend? How do we secure it?
- What protocol do we use? How do we handle password security? They're thinking about the complete flow, not just writing code that just works, but understanding how it fits into the entire system. Here's another example.
- Let's say application is slow. A junior engineer looks at their code, tries to optimize it, make the code execute faster. A senior engineer traces the entire request. So front-end sends an HTTP request.
- They check, is it the right format? Back-end receives it, is authentication slowing it down? Back-end queries database is the query inefficient? Database returns the data, is it too much data?
- Are we retrieving more than we need? Response goes back to the front-end, is the payload too large? So they see the big picture.
- They understand how components communicate, what protocols they use, where bottlenecks actually happen, and why certain approaches are complex.
- And this is why seniors get asked, how would you design this system in interviews? Not how would you code this feature? Because they are evaluating whether you understand architecture, not just the syntax.
- So you don't become senior just by writing more and better code.
- You become senior by understanding how the entire software development lifecycle works, how front-end and back-end communicate, how databases fit into your application, how you deploy your application to the end environment, why certain technical decisions matter,

---

<a id="q-1459" name="q-1459"></a>
### Question 1459: Why Must Passwords Be Hashed With bcrypt, scrypt, or Argon2 Instead of Plain Text?

> *Source: [Amigoscode](https://www.facebook.com/reel/1940495503215721/)* · [⬆ Top](#top)

- One data breach exposes every user's password. Use bcrypt, scrypt, or Argon2 to hash passwords with a unique salt per user. Never store, log, or display raw passwords.

---

<a id="q-1460" name="q-1460"></a>
### Question 1460: The fastest way to get hired as a backend developer is to stop building tutorial projects and start... — Ho...

> *Source: [Amigoscode](https://www.facebook.com/reel/1668544577641040/)* · [⬆ Top](#top)

**Full Question:** The fastest way to get hired as a backend developer is to stop building tutorial projects and start... — How does it work and what are the key takeaways?

- The fastest way to get hired as a backend developer is to stop building tutorial projects and start building things that solve real problems.
- Todo apps teach you CRUD. That is it. Interviewers have seen hundreds of them. They do not differentiate you from anyone else.
- Here are 7 Spring Boot projects that actually teach you what production systems require:
- Auth system with JWT, refresh tokens, and role based access. This is the foundation of every real application. If you cannot build auth from scratch you will struggle in any backend role.
- Payment integration with Stripe webhooks. Money flowing through your system changes everything. Error handling, idempotency, and retry logic become critical.
- Real time chat with WebSockets. Most developers only know request response. Building real time features teaches you connection management and scaling challenges.
- Job scheduler with async processing and retries. Every production system has background work. Learning to handle failures gracefully is what separates junior from mid level.
- URL shortener with analytics. Simple concept but it forces you to think about database indexing, redirect performance, and data aggregation.
- File upload service with S3 and presigned URLs. File handling is messy. Learning to do it properly with cloud storage is a skill you will use in every job.
- REST API with rate limiting, pagination, and caching. This is not one feature. It is three production concerns that most tutorials skip entirely.
- Each project teaches concepts that come up in real interviews and real jobs.
- Pick one. Build it this weekend. Push it to GitHub with a clean README.

---

<a id="q-1461" name="q-1461"></a>
### Question 1461: If JWT is stateless, how does the server know who you are?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1464298365045349/)* · [⬆ Top](#top)

- JWT token explained 🚀
- Imagine you're sitting in a backend developer interview. The interviewer asks you one simple question. And what happens if someone steals your token? Sound simple? Well, this is where many developers get confused.
- Let's understand JWT in the simplest way possible. JWT stands for JSON web token. It's a compact token format commonly used to authenticate users in modern applications. Let's take an example.
- You open an e-commerce application and log in using your email and password. The server verifies your credentials. If everything is correct, it generates a JWT and sends it back to your application.
- Now whenever you access a protected API, your application sends this token in the authorization header, usually as bearer, followed by the token.
- The server validates the JWT and identifies the user without necessarily looking up a stored session. But how does this actually work?
- A typical signed JWT contains three parts separated by dots, header, payload, and signature. The header contains information about the token such as its signing algorithm.
- The payload contains claims like your user ID, role, and expiration time. And the signature ensures that the token hasn't been modified. Now here's an interesting interview question.
- What if someone changes their role from user to admin inside the JWT? Well, modifying the payload invalidates the signature. So if the server correctly verifies the signature, it rejects the modified token.
- But there's an important catch. JWT payloads are normally encoded, not encrypted. Anyone holding the token can decode the payload and read its contents. So never put passwords or sensitive secrets inside a JWT.
- Now why do companies use JWT? One major reason is scalability. Imagine your application has 10 backend servers.
- With JWT-based, stateless authentication, each server can verify a token using the appropriate verification key. You don't necessarily need a centralized session store for every request.
- But JWT also introduces an interesting challenge. What happens if someone steals your JWT? If the token is still valid, an attacker may be able to impersonate the user.
- That's why production systems use HTTPS, short-lived access tokens, secure storage, and often refresh tokens. And here's another tricky question. What happens when a user logs out?
- Deleting the token from the client prevents that client from using it again. But the JWT itself may remain valid until expiration.
- For immediate invalidation, you may need a revocation list or another server-side mechanism. And remember, a valid JWT doesn't automatically mean a user has permission to access everything.
- The backend must still enforce authorization. So let's quickly summarize. JWT contains three parts, header, payload, and signature. It helps build scalable authentication systems.
- But token expiration, secure storage, and revocation need careful attention. And here's the golden rule for interviews. JWT is signed, not encrypted by default. The signature protects the token from tampering.
- But it doesn't hide the information inside. And that's JWT. Explain simply.

---

<a id="q-1462" name="q-1462"></a>
### Question 1462: Microsoft Outlook recently faced a major outage — How does it work and what are the key takeaways?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/3354256188117928/)* · [⬆ Top](#top)

- Microsoft was upgrading its network capacity, but something went wrong during the process.
- This overloaded the servers responsible for TLS handshakes, the secure connections established whenever you open Outlook.
- Each handshake consumes CPU resources. As requests increased, servers struggled to handle new connections.
- Things got worse when millions of users repeatedly retried failed connections, creating even more traffic.
- This triggered a cascading failure, making Outlook inaccessible to many users.
- Microsoft sell outage dentist Microsoft has reset's his server affected Champion PLS process quit slope PLS quit TRS trained clientsに很多年比较努力 retries fear współbot so ast..
- retries so effectua, and all the servers are down.

---

<a id="q-1463" name="q-1463"></a>
### Question 1463: If you are exposing your servers directly on the internet then you are doing a very bad mistake and you are...

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/1577803350731144/)* · [⬆ Top](#top)

**Full Question:** If you are exposing your servers directly on the internet then you are doing a very bad mistake and you are doing a very important concept of the system design I am talking about proxy I explain proxy in 30 seconds The proxy is in two ways Forward proxy, reverse proxy What is proxy?

- proxy design pattern
- It is the same as the common acting on behalf Your behalf is doing a different act It is like a client and a server The proxy is like a server which interfaces the client If someone requests, the procs will be from forward proxy Like a client If someone requests, the servers will receive and the server will receive the reverse proxy So in the middle of the interface it is very useful Let's discuss Like the forward proxy The client is doing a different act The request will be from the client and the server will receive from the forward proxy Similarly, the servers will receive any request and the entire request will be received The user has requested and the server will capture the required request and the server will be on the internet The client is not on the internet The client is safe from the client What can you do?
- Inhance, security and content filtering If someone requests, you can filter it out The company has a lot of users Now there are lots of sites block due to this reason Inbrewed performance and gassing This is the forward proxy server It also has cash which is recently accessed and the cash is being served You don't have to go to the internet In a graphical restriction, there are many restrictions in some content So you can access the internet from that forward proxy What is the reverse proxy?
- The client is doing the same thing to do the same server side The users are requesting a lot If we expose our servers directly then there are many risks DDoS attacks Security risks All these problems can be solved So the reverse proxy server which sits before your web server which is being requested from the internet will be your proxy The proxy will be forwarded and will balance the load The reverse proxy is like a gate keeper Like a gate keeper First, they talk to them It hides the server from the client Allowing direct access to the server can pose security risks exposing them to threat like hacker DDoS If I expose my servers directly then it's a bad thing You have done a lot of crap Security is increasing You can load balancing You can use the load balancing approach You can cache You can use the application firewall You can use the firewall You can accept the request You can do rate limiting You can do a lot of advantages It is a very interesting service Cloud Flare It is very easy to use 70% of companies use it as a reverse proxy It protects you Your business logic is here Cloud Flare is located in the middle and protects you It blocks malicious bots It blocks attackers I will make videos on interesting topics You can help me in the interview Follow and comment on this Design and Awesome resource All your thoughts on this topic are written on it Be curious about what you have just learned Tell me some questions I will try to help Let's meet in the library Hello

---

<a id="q-1464" name="q-1464"></a>
### Question 1464: Forward Proxy Proxy : — What is the proxy?

> *Source: [Pradeep Chaudhary](https://www.facebook.com/reel/2040479203562196/)* · [⬆ Top](#top)

- Sits between client and internet (Client → Proxy → Server)
- Hides client identity (IP masking)
- Used for accessing restricted content, filtering, anonymity
- Common in corporate networks and VPNs
- Reverse Proxy:
- Hides backend servers
- Handles load balancing, SSL termination, caching, security
- Improves scalability and reliability of systems
- Key Difference:
- If you are exposing your servers directly on the internet, then you are doing a very wrong mistake, a very important concept of the system design. I am talking about the proxy. I explain the proxy in 30 seconds.
- So, in the middle of the interface layer, we discuss this a lot. Like the proxy that is working towards the client, the request that will go from the client will be able to come from the forward proxy.
- Similarly, the server that you receive will be able to come from the request. It will be able to come from the request. The user has requested that the server is able to capture that request.
- And it is able to come from the server on the internet. The client is not able to know about the internet. So, the client is safe here. What can you do? They can do security and content filtering.
- If someone requests, you can filter it out first. Companies use it a lot. Now, there are a lot of sites blocked due to this reason. Inbrewed performance and caching, this is the forward proxy server.
- It also has a cache that has recently access pages. The cache is being served properly. You don't have to go to the internet. The logical restriction is in a lot of places. What are the restrictions?
- It hides the server from the client. Allowing direct access to the server, can pose security risks, exposing them to threat like hacker DDoS. If I expose my servers directly, then it is a very bad thing.
- You have done it wrongly. The security is increasing. You can load balancing. You can load balancing approaches. You can caching, application firewall. You can use firewalls. You can accept the request.
- Your business logic is here. There is a cloud flare in the middle and it protects you. It blocks malicious bots. It blocks attackers. I make videos on interesting topics. You can help me in the interview.
- Follow and comment on this video. I will send you awesome resources. You can write all your thoughts on this topic. Be curious about what you have just learned. Tell me some questions. I will try to help you.
- Let's meet again. Take care.

---

[⬅ Prev: Page 16](06-authentication-authorization-cybersecurity-p1.md) | [📂 Part 3 Index](README.md) | [🏠 Master Home](../README.md) | [Next: Page 18 ➡](06-authentication-authorization-cybersecurity-p3.md)
