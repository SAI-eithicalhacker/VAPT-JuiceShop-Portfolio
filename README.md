# Web Application Vulnerability Assessment & Remediation

## 📌 Project Overview
This project demonstrates a manual Vulnerability Assessment and Penetration Test (VAPT) conducted on a local, dockerized instance of **OWASP Juice Shop**. The objective was to identify critical vulnerabilities from the OWASP Top 10, document the exploitation process, and provide actionable source-code remediation strategies.

* **Target Application:** OWASP Juice Shop (Node.js, Express, Angular)
* **Environment:** Local Docker Container
* **Tools Used:** Burp Suite Professional, NMAP, FoxyProxy

---

## 🔍 Vulnerability Findings

### 1. SQL Injection (SQLi) - Authentication Bypass
* **Severity:** Critical (CVSS: 9.8)
* **Vulnerability Type:** Injection (CWE-89)
* **Description:** The login portal fails to sanitize user input before querying the database, allowing an attacker to inject SQL commands and bypass authentication entirely.
* **Proof of Concept (PoC):**
    1. Intercepted the login request using Burp Suite.
    2. Injected the payload `' OR 1=1 --` into the email field.
    3. The backend database evaluated `1=1` as true, ignoring the password check and granting access to the first user in the database (admin).
* **Remediation:** * Implement **Parameterized Queries (Prepared Statements)** to ensure the database treats input strictly as data, not executable code.
    * Utilize Object-Relational Mapping (ORM) frameworks to abstract SQL commands securely.

### 2. Broken Object Level Authorization (IDOR)
* **Severity:** High (CVSS: 7.5)
* **Vulnerability Type:** Broken Access Control (CWE-284)
* **Description:** The application exposes direct references to internal objects (like user shopping baskets) without verifying if the user requesting the object is authorized to view it.
* **Proof of Concept (PoC):**
    1. Logged in as a standard user and added an item to the basket.
    2. Intercepted the `GET /rest/basket/` request in Burp Suite.
    3. Modified the `basketId` parameter in the API request from `4` to `1`.
    4. Successfully retrieved the contents of another user's shopping basket.
* **Remediation:**
    * Implement server-side authorization checks for every API request to verify that the logged-in user's session token matches the owner of the requested object.
    * Replace predictable, sequential IDs with unpredictable identifiers (e.g., UUIDs).

### 3. Stored Cross-Site Scripting (XSS)
* **Severity:** High (CVSS: 8.9)
* **Vulnerability Type:** Cross-Site Scripting (CWE-79)
* **Description:** The customer feedback forum accepts raw HTML/JavaScript input without sanitization and renders it directly on the page, allowing attackers to execute malicious scripts in other users' browsers.
* **Proof of Concept (PoC):**
    1. Navigated to the "Customer Feedback" submission page.
    2. Entered the payload: `<iframe src="javascript:alert('XSS-Exploit')">` into the comment field.
    3. When navigating to the public feedback board, the malicious script executed automatically, displaying a browser alert box.
* **Remediation:**
    * Apply strict **Context-Aware Output Encoding** before rendering user-supplied data in the browser.
    * Implement a robust Content Security Policy (CSP) header to restrict the sources from which scripts can be loaded and executed.

---
*Note: This assessment was conducted in a strictly isolated, authorized, and legal laboratory environment.*

