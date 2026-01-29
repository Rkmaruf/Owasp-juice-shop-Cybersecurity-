# OWASP Juice Shop – Penetration Testing Report

## 📌 Overview

This repository contains a penetration testing report on **OWASP Juice Shop**, a deliberately vulnerable web application designed for security training, Capture The Flag (CTF) challenges, and security tool testing.

OWASP Juice Shop showcases vulnerabilities from the **OWASP Top 10**, making it an excellent platform for hands-on practice in web application security.  
The application is built using **Node.js**, **Express**, and **Angular**.

---

## 🧪 Testing Environment

- **Target Application:** OWASP Juice Shop (Demo Instance)
- **Operating System:** Kali Linux
- **Tools Used:**
  - Burp Suite
  - Browser Developer Tools
  - XAMPP (for log analysis)

---

## 🔍 Identified Vulnerabilities & Findings

### 1. Zero Stars Feedback Manipulation
- Intercepted the feedback submission request using **Burp Suite**.
- Modified the star rating value in the intercepted request.
- Successfully bypassed client-side restrictions and completed the **Zero Stars** challenge.

---

### 2. Sensitive Data Exposure

#### 🔹 DOM-Based XSS
- Injected a malicious payload into the search bar.
- JavaScript executed directly in the browser, triggering a popup.

#### 🔹 Reflected XSS
- Payload used:
  ```html
  <img src=/ onerror=alert(1)>
