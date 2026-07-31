# Practical-implementation-of-penetration-tests-on-web-applications
A web application demonstrating three common web vulnerabilities: SQL Injection (SQLi), Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF). Developed for academic penetration testing to Practice exploitation techniques and recommended security mitigations in a controlled lab or environment.


WEB APPLICATION VULNERABILITY ASSESSMENT REPORT

NAME:MADU GODSWILL CHUKWUEMEKA 

Department: CYBERSECURITY 

REG NUMBER:2024924031

Course: CYB 214


Project Information

Project Title: Practical Implementation of Web Application Vulnerabilities

Project Website (URL):

https://seclabs-interactive-web-security-sandbox-353947781888.europe-west1.run.app/

Project Description

This web application was developed to demonstrate the practical implementation of three common web application vulnerabilities within a single website:

- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)

The website consists of separate modules that demonstrate each vulnerability individually. It was developed strictly for academic purposes to illustrate how these vulnerabilities happen and how they can be mitigated in real-world web applications.

1. SQL Injection (SQLi)

Overview

SQL Injection (SQLi) is a web application vulnerability that allows attackers to manipulate SQL queries by injecting malicious input into database queries.

Practical Implementation

The SQL Injection module demonstrates how a login page that does not properly validate user input can allow an attacker to bypass authentication or manipulate database queries.

Recommended Mitigation

Use prepared statements (parameterized queries).

Validate and sanitize all user input.

Apply the principle of least privilege to database accounts.



2. Cross-Site Scripting (XSS)

Overview

Cross-Site Scripting (XSS) is a vulnerability that allows attackers to inject malicious JavaScript code into web pages viewed by other users.

Practical Implementation

The XSS module demonstrates how unsanitized user input can be executed in a user's browser, potentially allowing attackers to steal cookies, redirect users, or manipulate page content.

Recommended Mitigation

Encode or escape all user-generated output.

Validate and sanitize user input.

Implement a Content Security Policy (CSP).



3. Cross-Site Request Forgery (CSRF)

Overview

Cross-Site Request Forgery (CSRF) is a vulnerability that tricks an authenticated user into performing unintended actions on a trusted web application without their knowledge.

Practical Implementation

The CSRF module demonstrates how an attacker can exploit an authenticated user's session to send unauthorized requests to the application.

Recommended Mitigation

Implement CSRF tokens on all sensitive forms.

Verify the Origin or Referer header where appropriate.

Use SameSite cookie attributes to reduce CSRF attacks.

CONCLUSION 

This project demonstrates the practical implementation of three common web application vulnerabilities: SQL Injection (SQLi), Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF). Through this web application, the vulnerabilities were successfully implemented for educational purposes, while appropriate mitigation techniques were identified to demonstrate secure web application development practices.

Note: The website developed for this project is intended strictly for educational and penetration testing purposes and should not be deployed in a production environment without implementing the recommended security controls.
