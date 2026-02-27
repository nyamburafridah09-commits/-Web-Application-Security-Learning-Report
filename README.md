# -Web-Application-Security-Learning-Report
📌 Overview

This repository documents my learning journey in Web Application Security as part of my Cybersecurity Engineering path.

The focus of this study includes:

Understanding how web applications work

Identifying common vulnerabilities

Exploiting vulnerabilities in controlled lab environments

Learning mitigation and secure coding principles

🧠 1. Understanding Web Applications

A web application is software that runs on a server and is accessed through a web browser.

🔁 How Web Applications Work

User sends an HTTP request via browser

Server processes request

Backend logic executes

Database is queried (if necessary)

Server returns HTTP response

🏗 Core Components

Frontend – HTML, CSS, JavaScript (client-side)

Backend – Server-side logic (PHP, Python, Node.js, Java)

Database – Stores structured data (users, products, transactions)

🌍 2. HTTP & Web Fundamentals

I studied and practiced:

HTTP methods: GET, POST, PUT, DELETE

Status codes: 200, 301, 403, 404, 500

Headers and cookies

Sessions and session IDs

HTTPS and TLS encryption

Request–Response lifecycle

Understanding HTTP is foundational to web penetration testing.

🔐 3. Authentication vs Authorization
Authentication

Verifies identity (login process).

Authorization

Determines what a user is allowed to access.

Many web vulnerabilities occur due to poor authorization checks.

🚨 4. OWASP Top 10 Vulnerabilities

I studied vulnerabilities based on the framework from
OWASP.

🔥 1. Broken Access Control

Insecure Direct Object References (IDOR)

Accessing other users’ data

Privilege escalation

🔥 2. SQL Injection (SQLi)

Injecting SQL queries into input fields

Bypassing login authentication

Extracting database contents

🔥 3. Cross-Site Scripting (XSS)

Injecting malicious JavaScript

Stored XSS

Reflected XSS

DOM-based XSS

🔥 4. Cross-Site Request Forgery (CSRF)

Forcing authenticated users to perform unintended actions

🔥 5. File Upload Vulnerabilities

Uploading malicious scripts

Remote code execution risks

🧪 5. Practical Labs & Hands-On Experience

I practiced web exploitation in controlled lab environments including:

TryHackMe

Hack The Box

PortSwigger Web Security Academy

Example Lab Topics Completed

Exploiting IDOR vulnerabilities

Manipulating URL parameters

Enumerating user IDs

Fixing insecure access controls

Testing authentication weaknesses

🛠 Tools Used
🔍 Browser Tools

Browser Developer Tools

Network tab analysis

Cookie inspection

🧰 Security Tools

Burp Suite

OWASP ZAP

SQLMap

Gobuster

FFUF

🛡 Defensive Knowledge Gained

Understanding vulnerabilities also helped me learn how to prevent them:

Implementing proper access control checks

Server-side validation

Parameterized queries to prevent SQL injection

Secure session handling

Principle of least privilege

Input sanitization and output encoding

📈 Skills Developed

Reading and manipulating HTTP requests

Identifying insecure direct object references

Understanding backend logic flaws

Recognizing authentication weaknesses

Writing technical vulnerability reports

Thinking like an attacker while applying defensive principles

🎯 Career Alignment

This learning directly supports roles such as:

Web Application Penetration Tester

Application Security Analyst

Security Engineer

Bug Bounty Hunter

Red Team Member

🚀 Ongoing Goals

Deep dive into API security

Learn JWT exploitation

Practice advanced XSS techniques

Study secure coding principles

Contribute to open-source security projects

📚 Continuous Improvement

Web application security is an evolving field. I am committed to:

Practicing consistently

Documenting findings

Improving reporting skills

Studying real-world vulnerability disclosures

Staying aligned with updated security standards
