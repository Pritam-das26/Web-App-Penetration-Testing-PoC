# Web-App-Penetration-Testing-PoC
Practical web vulnerability testing and manual exploitation lab documenting verified security findings, PoC screenshots, and mitigation strategies.


# Web Application Penetration Testing & Vulnerability Assessment (`demo.testfire.net`)

Practical manual security assessment and Proof-of-Concept (PoC) validation on **demo.testfire.net**, focusing on authentication logic, input handling, client-side script execution, access exposure, and path handling—paired with remediation guidance.

> **Scope & Authorization Note:** Conducted strictly against the authorized practice target `demo.testfire.net` for educational, lab, and portfolio demonstration purposes.

---

## Project Overview

Rather than relying solely on automated scanners, this engagement emphasizes manual verification and step-by-step PoC analysis to confirm real application behavior and reduce false positives across core web vulnerability classes.

### Coverage Summary

| Area | Vulnerability / Finding | Impact Level | PoC Folder |
| :--- | :--- | :--- | :--- |
| Authentication | SQL Injection (Auth Bypass) | Critical | [View Screenshots](./SQL/) |
| Input Reflection | Reflected Cross-Site Scripting (XSS) | High | [View Screenshots](./R%20XSS/) |
| Client-Side / DOM | Advanced XSS (Session & DOM Impact) | High | [View Screenshots](./AD%20XSS/) |
| State-Changing Forms | Cross-Site Request Forgery (CSRF) | High | [View Screenshots](./CSRF/) |
| Endpoints & Exposure | Broken Authentication / Access Control | Medium | [View Screenshots](./Broken%20Authentication/) |
| File / Template Paths | Path / Directory Traversal | Medium | [View Screenshots](./path%20traversal/) |

---

## Key Findings & PoC Walkthroughs

### 1. SQL Injection — Login Bypass (Critical)
* **Issue:** User input in authentication flow is concatenated into database query logic without proper parameterization.
* **Test Input:** `admin' or '1'='1` (with a dummy password on `/login.jsp`)
* **Observation:** Query condition evaluated as true, allowing login bypass without valid credentials.
* **Evidence Folder:** [SQL PoC Screenshots](./SQL/)

### 2. Reflected Cross-Site Scripting (High)
* **Issue:** Search input is reflected directly in the HTTP response without context-aware encoding.
* **Test Input:** `<script>alert("Hacked-by-Me")</script>`
* **Observation:** Script executed in the browser context upon submitting the search query.
* **Evidence Folder:** [R XSS PoC Screenshots](./R%20XSS/)

### 3. Advanced XSS Scenarios — Session & DOM Impact (High)
* **Session / Cookie Access:** Tested `document.cookie` exposure (`JSESSIONID`) within an active session context to demonstrate session risk when cookie flags and output encoding are lacking.
* **DOM Defacement:** Tested overwriting `document.body.innerHTML` via injected script to illustrate how untrusted input can alter page content.
* **Evidence Folder:** [AD XSS PoC Screenshots](./AD%20XSS/)

### 4. Cross-Site Request Forgery — Form Tampering PoC (High)
* **Issue:** Form/transaction handling lacks anti-CSRF token enforcement to verify request origin and intent.
* **Observation:** Demonstrated form submit interception/forgery behavior in a browser test environment to highlight missing request-integrity controls.
* **Evidence Folder:** [CSRF PoC Screenshots](./CSRF/)

### 5. Broken Authentication & Access Control (Medium)
* **Issue:** Unprotected or overly exposed paths/resources revealed internal or API-related details without proper access restrictions.
* **Targets Checked:** Endpoints such as `/swagger/index.html` and `/status_check.jsp`.
* **Evidence Folder:** [Broken Authentication PoC Screenshots](./Broken%20Authentication/)

### 6. Path / Directory Traversal (Medium)
* **Issue:** Traversal sequences in URL parameters (`content` parameter on `/index.jsp`, e.g., `..//` patterns targeting system paths) reached file/template handling logic.
* **Observation:** Triggered unexpected path/template behavior rather than a clean rejection, confirming insufficient path normalization and allowlisting.
* **Evidence Folder:** [Path Traversal PoC Screenshots](./path%20traversal/)

---

## Remediation Recommendations

* **Use Parameterized Queries / Prepared Statements:** Separate SQL code from user-supplied data across all login and database queries.
* **Apply Context-Aware Output Encoding:** Encode untrusted data for HTML body, attribute, and script contexts, and set `HttpOnly` / `Secure` / `SameSite` flags on session cookies where appropriate.
* **Enforce Anti-CSRF Tokens:** Require unpredictable, session-bound tokens (and re-authentication for sensitive actions) on state-changing requests.
* **Restrict Sensitive Endpoints & Validate File Paths:** Enforce server-side authorization checks on all routes and resolve/validate file paths against a strict allowlist/base directory.

---

## Proof of Concept (PoC) Evidence Folders

* [SQL Injection Screenshots](./SQL/)
* [Reflected XSS (R XSS) Screenshots](./R%20XSS/)
* [Advanced DOM XSS (AD XSS) Screenshots](./AD%20XSS/)

* **Author:** PRITAM DAS
* [CSRF Screenshots](./CSRF/)
* [Broken Authentication Screenshots](./Broken%20Authentication/)
* [Path Traversal Screenshots](./path%20traversal/)
