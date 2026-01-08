# XSS Testing Checklist

This document contains notes and a checklist for testing **Cross-Site Scripting (XSS)** vulnerabilities in web applications.

---

## 1. Types of XSS
- **Stored XSS** – Malicious script stored on the server (e.g., in a database) and executed when a user loads the page.
- **Reflected XSS** – Script reflected in the response (e.g., URL parameter).
- **DOM-based XSS** – Script executed through client-side JavaScript manipulation.

---

## 2. Common Testing Steps
1. Identify input fields and URL parameters.
2. Try simple payloads:
   ```html
   <script>alert('XSS')</script>
