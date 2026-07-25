# Basic Security Audit of a Sample Website

## Vortex Tech Cyber Security Internship – Week 3 (Intermediate)

This project was completed as part of the **Vortex Tech Cyber Security Internship 2026**. The objective was to perform a structured security audit of the **OWASP Juice Shop** application using **OWASP ZAP** on **Kali Linux**. The assessment focused on identifying common web application vulnerabilities, analyzing their potential impact, and recommending appropriate remediation measures.

---

## Project Objective

- Perform a security audit on OWASP Juice Shop.
- Use OWASP ZAP for automated vulnerability scanning.
- Identify security vulnerabilities and misconfigurations.
- Analyze the impact of discovered issues.
- Provide remediation recommendations.
- Document the complete assessment in a professional report.

---

## Tools Used

- Kali Linux
- OWASP Juice Shop
- OWASP ZAP 2.17.0
- Firefox Browser

---

## Audit Methodology

1. Set up OWASP Juice Shop.
2. Configure the target application in OWASP ZAP.
3. Perform Spider Scan.
4. Perform Active Scan.
5. Review discovered alerts.
6. Analyze vulnerabilities.
7. Prepare the security audit report.

---

## Key Findings

- SQL Injection (High)
- Content Security Policy (CSP) Header Not Set (Medium)
- Private IP Disclosure (Low)
- Information Disclosure – Suspicious Comments (Informational)

---

## Additional Observations

- Missing Anti-Clickjacking Header
- Cross-Domain Misconfiguration
- Session ID in URL Rewrite
- Application Error Disclosure
- Timestamp Disclosure – Unix
- X-Content-Type-Options Header Missing

---

## Repository Structure

```
Basic-Security-Audit-of-a-Sample-Website/
│
├── Report/
│   └── Basic_Security_Audit_Report.pdf
│
├── Screenshots/
│   ├── Screenshot_1.png
│   ├── Screenshot_2.png
│   ├── Screenshot_3.png
│   └── Screenshot_4.png
│
├── README.md
└── LICENSE
```

---

## Screenshots

Store all OWASP ZAP scan screenshots inside the **Screenshots** folder.

---

## Learning Outcomes

- Web Application Security Assessment
- Vulnerability Identification
- OWASP ZAP Spider Scan
- Active Scanning
- Risk Assessment
- Security Misconfiguration Analysis
- SQL Injection Detection
- Security Reporting

---

## Author

**Muhammad Sameer**

- GitHub: https://github.com/MuhammadSameer1-PT
- LinkedIn: https://www.linkedin.com/in/muhammad-sameer-ceh

---

## License

This project is licensed under the MIT License.