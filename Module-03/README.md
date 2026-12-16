# Module 03 – Web Application Security

**Internship:** Codomax Digital Solutions  
**Domain:** Cybersecurity  
**Module:** 03

## 1. Introduction

Web Application Security focuses on protecting websites and web applications from security threats. It helps prevent unauthorized access, data theft, and other vulnerabilities.

## 2. How Web Applications Work

A web application generally works through communication between a client and a server.

- **Client:** The browser or application used by the user.
- **Server:** Receives requests and sends responses.
- **HTTP:** Protocol used for communication between client and server.

### HTTP Request and Response

1. The user enters a URL or performs an action.
2. The browser sends an HTTP request to the server.
3. The server processes the request.
4. The server sends an HTTP response.
5. The browser displays the result.

## 3. Cookies and Sessions

**Cookies:** Small pieces of information stored in the browser.

**Sessions:** Used by web applications to maintain information about a user's activity across requests.

Both help maintain user login status and other application information.

## 4. Authentication and Authorization

**Authentication:** Verifies who the user is.

Example: Login using username and password.

**Authorization:** Determines what an authenticated user is allowed to access.

Example: An administrator can manage users, while a normal user has limited permissions.

## 5. OWASP Top 10

OWASP Top 10 is a widely used awareness document describing important web application security risks.

Some important risks include:

### 1. Broken Access Control
Occurs when users can access resources or perform actions beyond their permissions.

### 2. Cryptographic Failures
Sensitive information is not properly protected through encryption.

### 3. Injection
Untrusted input is interpreted as commands or queries by an application.

### 4. Insecure Design
Security weaknesses arise from missing or inadequate security controls during application design.

### 5. Security Misconfiguration
Applications or servers have insecure settings.

### 6. Vulnerable and Outdated Components
Using software components with known security vulnerabilities.

### 7. Identification and Authentication Failures
Weak authentication mechanisms can allow unauthorized access.

### 8. Software and Data Integrity Failures
Software updates or data are not properly verified for integrity.

### 9. Security Logging and Monitoring Failures
Security events are not adequately recorded or monitored.

### 10. Server-Side Request Forgery (SSRF)
A server is tricked into making requests to unintended locations.

## 6. Cross-Site Scripting (XSS)

XSS is a web security vulnerability in which malicious scripts may execute in another user's browser through an application.

**Prevention:**
- Validate user input.
- Encode output properly.
- Use secure coding practices.
- Apply Content Security Policy where appropriate.

## 7. Secure Coding Practices

Secure coding means writing software in a way that reduces security risks.

Important practices:
- Validate all user inputs.
- Use parameterized database queries.
- Protect sensitive information.
- Apply proper authentication and authorization.
- Keep software components updated.
- Handle errors securely.
- Use HTTPS.

## 8. Secure Web Application Lab

A security assessment can follow these stages:

1. **Identify:** Identify possible security issues.
2. **Test:** Check suspected issues in an authorized test environment.
3. **Fix:** Apply suitable security improvements.
4. **Document:** Record observations and recommendations.

Testing should only be performed on applications or sandbox environments where permission is available.

## 9. OWASP Analysis and Vulnerability Reporting

A vulnerability report generally includes:

- Vulnerability name
- Description
- Affected component
- Risk or severity
- Evidence from authorized testing
- Possible impact
- Recommended remediation

## 10. Remediation Recommendations

| Security Issue | Recommended Fix |
|---|---|
| Broken Access Control | Enforce server-side authorization |
| Injection | Use parameterized queries |
| XSS | Validate input and encode output |
| Weak Authentication | Use strong authentication controls |
| Security Misconfiguration | Apply secure configurations |
| Outdated Components | Update vulnerable dependencies |

## 11. Learning Outcomes

Through this module, I learned about:

- Web application architecture.
- HTTP request and response lifecycle.
- Cookies and sessions.
- Authentication and authorization.
- OWASP Top 10 security risks.
- XSS and injection concepts.
- Secure coding practices.
- Vulnerability reporting and remediation.

## 12. Conclusion

This module introduced important web application security concepts and common vulnerabilities. It helped me understand how security issues can affect web applications and how secure coding practices can reduce these risks.
