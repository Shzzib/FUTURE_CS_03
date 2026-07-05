# API Security Risk Analysis Report

A cyber security internship project performing a structured security analysis of a public API to identify common vulnerabilities, understand their real-world impact, and provide practical remediation recommendations.

**Internship Program:** Future Interns – Cyber Security Task 3 (2026)
**Domain:** Cyber Security

---

## 📋 Introduction

APIs (Application Programming Interfaces) are critical to modern digital systems, enabling communication between mobile apps, SaaS platforms, web applications, and cloud services for functions like authentication, data retrieval, payment processing, and third-party integrations.

However, insecure APIs can become a major security risk — exposing sensitive data and allowing attackers to exploit weak authentication, improper access controls, or excessive data exposure. Because APIs aren't directly visible to end users, vulnerabilities often go unnoticed, making them an attractive target. Common issues include lack of authentication/authorization, exposure of unnecessary data in responses, absence of rate limiting, and weak input validation — all of which can lead to data breaches, unauthorized access, or full system compromise.

This report analyzes a public API in a safe, controlled manner to identify potential security risks and suggest practical improvements.

---

## 🎯 Objective

- Identify common API security risks and vulnerabilities
- Analyze API behavior, request handling, and response structure
- Understand the real-world impact of identified security issues
- Evaluate authentication and access control mechanisms
- Provide simple, clear, and actionable security recommendations

---

## 🔎 Scope & Methodology

**Scope**
- Limited strictly to testing publicly available, authorized demo/open APIs intended for learning purposes
- All testing is **read-only**, using safe HTTP methods (GET requests only)
- No data manipulation, authentication bypass, or denial-of-service testing performed

**Methodology**
1. Selected a suitable demo API and reviewed its documentation (endpoints, request formats, expected responses)
2. Tested endpoints using Postman to observe behavior under normal conditions — examining headers, parameters, authentication requirements, and response structures
3. Analyzed responses for security issues: excessive data exposure, missing authentication, improper error handling, lack of security headers
4. Categorized identified risks by severity and evaluated each from both a technical and business perspective
5. Suggested mitigation strategies based on industry best practices

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Postman** | Send API requests, test endpoints, and analyze request/response data (headers, parameters, bodies) |
| **Insomnia** | Alternative API testing tool used to validate responses and ensure consistency |
| **Browser DevTools** | Inspect network requests, headers, and real-time API calls made by web applications |

---

## 🌐 API Overview

- **API Used:** JSONPlaceholder
- **Base URL:** https://jsonplaceholder.typicode.com

JSONPlaceholder is a free, publicly available fake API used for testing and prototyping. It provides structured sample data (users, posts, comments, albums, todos) and returns JSON-formatted responses over standard HTTP methods. Since it requires no authentication, it's well-suited for identifying common API security risks like lack of access control and excessive data exposure in a safe environment.

---

## 🧪 API Testing

**Example Endpoint Tested:** `GET /users`

```
GET https://jsonplaceholder.typicode.com/users
```

This is a read-only request requiring no authentication — useful for testing how the API exposes user-related data.

**Response:** `200 OK` — returns a JSON array of user objects, each including:
- Name, Username, Email
- Address (street, city, zipcode)
- Phone number, Website
- Company details

The response structure shows the API returns detailed user information with no access restrictions — fine for a testing sandbox, but a red flag in a production system.

---

## 🔍 Findings

### Finding #1 — No Authentication
**Risk Level: Medium**

The `/users` endpoint is publicly accessible with no authentication or authorization required — the API responds successfully even without credentials or auth headers.

**Impact (in a real-world system):**
- Unauthorized access to data without login
- Data scraping by automated bots
- Exposure of user information (emails, addresses)
- Increased risk of downstream attacks

**Recommendation:**
- Use API keys to restrict access to authorized users
- Implement token-based authentication (e.g., JWT)
- Enforce OAuth 2.0 for production access control
- Validate incoming requests against trusted sources
- Apply role-based access control (RBAC) and the principle of least privilege

---

### Finding #2 — Excessive Data Exposure
**Risk Level: Medium to High**

The `/users` endpoint returns the entire user dataset (full name, email, phone, complete address, company details) rather than filtering the response to what's actually needed.

**Impact:**
- Sensitive data leakage
- User profiling by attackers
- Increased risk of social engineering / phishing
- Privacy violations and a larger attack surface

**Recommendation:**
- Return only required fields per request
- Use data filtering (e.g., `?fields=name,email` query parameters)
- Apply data masking for sensitive fields (phone, email)
- Implement RBAC so different users see different data
- Follow least-privilege principles in API design

---

### Finding #3 — No Rate Limiting
**Risk Level: Low to Medium**

Multiple repeated requests were processed successfully with no delay, blocking, or `429 Too Many Requests` response — indicating the absence of rate limiting or throttling.

**Impact:**
- API abuse via automated request floods
- Increased risk of denial-of-service or server overload
- Enables rapid data scraping
- Higher infrastructure costs and degraded performance for legitimate users
- Could facilitate brute-force attacks if authentication is added later

**Recommendation:**
- Implement rate limiting (e.g., 100 requests/minute per user or IP)
- Add throttling as limits are approached
- Return proper `HTTP 429` responses when limits are exceeded
- Use API gateways or a Web Application Firewall (WAF)
- Apply stricter limits for unauthenticated users
- Monitor traffic and alert on unusual spikes

---

## ✅ Conclusion

APIs are central to modern digital systems but become a significant attack target when not properly secured. This analysis of a public API showed how even simple, commonly used APIs can expose real weaknesses — lack of authentication, excessive data exposure, and absent rate limiting — that can lead to unauthorized data access, privacy violations, and system abuse in production environments.

Strong API security requires ensuring only authorized users can access endpoints, sensitive data is properly filtered, and usage limits are enforced — even for publicly accessible APIs, since attackers often exploit small weaknesses to launch larger attacks. API security is an ongoing process, not a one-time task.

**Final Note:** By implementing proper authentication, minimizing data exposure, and enforcing rate limiting, organizations can significantly reduce the risk of attacks and build more secure, resilient applications.

---

## 👤 Author

**Mohammed Wajihuddin (Shzzib)**
Cyber Security Intern | B.Tech CSE (Cyber Security)
[GitHub](https://github.com/Shzzib)
