# SQL Injection Attack – OWASP Juice Shop

## 📌 Project Overview

This project demonstrates a practical SQL Injection attack on **OWASP Juice Shop**, an intentionally vulnerable web application designed for cybersecurity education and security testing.

The objective is to understand how SQL Injection vulnerabilities can compromise authentication mechanisms and how developers can prevent them.

## 🎯 Objectives

- Understand the fundamentals of SQL Injection.
- Set up a vulnerable web application using Docker.
- Analyze HTTP requests and responses.
- Exploit an SQL Injection vulnerability in the login form.
- Bypass administrator authentication in a controlled environment.
- Identify security weaknesses and propose remediation techniques.

## 🛠️ Technologies & Tools

- Ubuntu (Virtual Machine)
- Docker
- OWASP Juice Shop
- Firefox
- cURL
- SQL

## 🔍 Practical Demonstration

The project focuses on the **Login Admin** challenge.

An SQL Injection payload was submitted through the email field:

```sql
' OR 1=1--
```

This manipulates the SQL query logic by introducing an always-true condition and commenting out the remaining part of the query.

**Result:** Successful administrator authentication without knowing the actual administrator password.

## 🔐 Vulnerability Analysis & Prevention

The vulnerability originates from unsafe SQL query construction using direct string concatenation.

Recommended security measures:

- Use prepared statements (parameterized queries).
- Validate and sanitize user inputs.
- Apply the principle of least privilege.
- Use secure database access practices.
- Monitor suspicious authentication attempts.
- Consider Web Application Firewalls (WAF).

## 📁 Project Contents

- `report/` – Detailed project report (PDF).
- `demo/` – Practical demonstration files and video.
- `screenshots/` – Screenshots documenting the attack and results.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Web application security.
- SQL Injection exploitation.
- HTTP request analysis.
- Docker-based laboratory environments.
- Vulnerability analysis and remediation.

## ⚠️ Disclaimer

This project was conducted strictly for educational purposes using OWASP Juice Shop, an intentionally vulnerable application, in an isolated and controlled environment.

No real-world systems were targeted.

---

**Project type:** Academic Cybersecurity Project  
**Topic:** Web Application Security – SQL Injection  
