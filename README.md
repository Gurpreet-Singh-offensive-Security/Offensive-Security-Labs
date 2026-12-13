<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=FFD700&height=200&section=header&text=Offensive%20Security%20Labs&fontSize=38&fontColor=1a1a1a&fontAlignY=40&desc=Gurpreet%20Singh%20%C2%B7%20PortSwigger%20Web%20Security%20Academy&descSize=14&descAlignY=62&descColor=8B0000" width="100%"/>

[![Author](https://img.shields.io/badge/Author-Gurpreet%20Singh-blue?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security)
[![Labs](https://img.shields.io/badge/Labs%20Completed-53%2F278-success?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs)
[![Focus](https://img.shields.io/badge/Current%20Focus-Access%20Control-red?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg?style=for-the-badge)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

[![Email](https://img.shields.io/badge/Email-gskhalsa6245%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gskhalsa6245@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Gurpreet--Singh--offensive--Security-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gurpreet-Singh-offensive-Security)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-gurpreetsingh--security-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gurpreetsingh-security)

</div>

---

*Full documentation of every PortSwigger Web Security Academy lab I've completed.*

Each writeup covers **attack vector identification, payload development, exploitation walkthrough, and remediation**. Written the way a pentest report gets written — not a tutorial, not a walkthrough, not rephrased hints.

**278 labs total.** Working through them in order of complexity.
**Burp Suite Pro · Turbo Intruder · Python · Kali Linux**
  

> © 2026 Gurpreet Singh — [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Feel free to reference for learning; don't submit as your own work.

---

## Progress

| Category | Done | Total | Status |
|:---------|:----:|:-----:|:-------|
| Authentication | 14 | 14 | ✅ Complete |
| Web Cache Deception | 5 | 5 | ✅ Complete |
| SQL Injection | 18 | 18 | ✅ Complete |
| Path Traversal | 6 | 6 | ✅ Complete |
| OS Command Injection | 5 | 5 | ✅ Complete |
| Business Logic | 5 | 12 | 🚧 In Progress |
---

## 🏆 Notable Findings

*Bug bounty and responsible disclosure track record — real targets, verified impact. Newest first.*

### 1. Unauthenticated Oracle WebLogic Admin Console Exposed — Live U.S. Federal (.gov) Server

<div align="center">

![Target](https://img.shields.io/badge/Target-itims.bia.gov-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![Severity](https://img.shields.io/badge/Severity-Critical%20CVSS%209.8-FF0000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Fixed%20after%20disclosure-00C853?style=for-the-badge)
![Reported](https://img.shields.io/badge/Reported-May%2024%2C%202026-0D6EFD?style=for-the-badge)

</div>

Critical, unauthenticated exposure of the Oracle WebLogic Administration Console 12c on [**itims.bia.gov**](http://itims.bia.gov) — a live U.S. Bureau of Indian Affairs `.gov` server. EOL platform, CVSS 9.8 unauthenticated RCE chain (CVE-2020-14882 · CVE-2020-14883 · CVE-2019-2725), no WAF, no IP restriction. Stopped at version disclosure; reported via Bugcrowd VDP — endpoint removed after submission.

**📄 Full report:** [FINDING-1.md — Unauthenticated WebLogic Admin Console Exposure](./assets/findings/FINDING-1.md) · **Recon:** `subfinder` · `httpx` · `gobuster` · `Burp Suite Professional` · `Firefox DevTools`

**📸 Evidence:**

<img src="./assets/findings/oracle-em-login-exposed.jpg" width="700" alt="Oracle Enterprise Manager Fusion Middleware Control 12c login page publicly accessible at itims.bia.gov/em">

<br>

<img src="./assets/findings/weblogic-console-unauthenticated.jpg" width="700" alt="Burp Suite request to /console/login/LoginForm.jsp returning the WebLogic Server Administration Console 12c unauthenticated">

#BugBounty #ResponsibleDisclosure #OffensiveSecurity #PenetrationTesting #WebAppSec #CyberSecurity #OracleWebLogic #CVE #RedTeam #InfoSec

---

### 2. OTP Brute-Force & Race Condition Bypass → Account Takeover — Bose Identity Portal

<div align="center">

![Target](https://img.shields.io/badge/Target-myboseid.bose.com-1A1A1A?style=for-the-badge&logo=bluetooth&logoColor=white)
![Severity](https://img.shields.io/badge/Severity-High%20CVSS%203.1%207.5-FF4444?style=for-the-badge)
![Programme](https://img.shields.io/badge/Programme-HackerOne%20VDP-494649?style=for-the-badge&logo=hackerone&logoColor=white)
![Reported](https://img.shields.io/badge/Reported-Feb%2023%2C%202026-0D6EFD?style=for-the-badge)

</div>

Three stacked flaws in the email OTP verification at [**myboseid.bose.com**](https://myboseid.bose.com) (Azure AD B2C) — IP-only rate limiting, late account lockout, and a non-atomic attempt counter proven by a 50-request Turbo Intruder race — enabling unlimited 6-digit OTP guessing → **account takeover** with zero victim interaction. CVSS 3.1 **7.5** · **CWE-307** · HackerOne triage: *"…we acknowledge the technical validity of your research."*

**📄 Full report:** [FINDING-2.md — OTP Brute-Force Protection Bypass via Race Condition & IP-Based Rate Limit Evasion](./assets/findings/FINDING-2.md)

**📸 Evidence:**

<img src="./assets/findings/hackerone-bose-otp-triage.png" width="700" alt="HackerOne response: we acknowledge the technical validity of your research">

<br>

<img src="./assets/findings/bose-scope-config-1.png" width="700" alt="Burp Suite scope configuration showing all four Bose domains in scope">

<br>

<img src="./assets/findings/bose-scope-config-2.png" width="700" alt="Second view of the Burp scope configuration — Azure B2C tenant and AWS CDN enabled">

<br>

<img src="./assets/findings/bose-attribution-header.png" width="700" alt="Burp Proxy intercept view with X-HackerOne-Research: GURPREET SINGH attribution header">

<br>

<img src="./assets/findings/bose-login-verification-sent.png" width="700" alt="Bose login page with verification code sent, valid for 5 minutes">

<br>

<img src="./assets/findings/bose-repeater-maxretry-lockout.png" width="700" alt="Burp Repeater MaxRetry lockout response with 2,478 bytes reference measurement">

<br>

<img src="./assets/findings/bose-turbointruder-setup.png" width="700" alt="Turbo Intruder race gate setup with Python script">

<br>

<img src="./assets/findings/bose-ti-results-maxretry.png" width="700" alt="Turbo Intruder results — MaxRetryAttempted responses">

<br>

<img src="./assets/findings/bose-ti-results-internal-error.png" width="700" alt="Turbo Intruder results — UserMessageIfInternalError from race condition">

<br>

<img src="./assets/findings/bose-ti-results-invalid-code.png" width="700" alt="Turbo Intruder results — UserMessageIfInvalidCode with zero rate limiting">

#BugBounty #HackerOne #RaceCondition #OTPBruteForce #AccountTakeover #AzureADB2C #RateLimitBypass #WebAppSec

---

## Completed Topics

<details>
<summary><b>Authentication — 14/14</b></summary>
<br>

All 14 labs, Apprentice through Expert. Enumeration, brute force bypass, MFA logic flaws, session cookie attacks, password reset vulnerabilities. The [README](./labs/Server-Side/AUTHENTICATION/) has full technique breakdowns and the attack patterns I kept open while working through the harder ones.

</details>

<details>
<summary><b>Web Cache Deception — 5/5</b></summary>
<br>

1. Path mapping
2. Path delimiters
3. Origin server normalization
4. Cache server normalization
5. Static extension

</details>

<details>
<summary><b>SQL Injection — 18/18</b></summary>
<br>

**Apprentice (2/2)**
1. WHERE clause — hidden data retrieval
2. Login bypass

**Practitioner (10/10)**
3. UNION attack — column count
4. UNION attack — finding text columns
5. UNION attack — data from other tables
6. UNION attack — multiple values in one column
7. Database version — Oracle
8. Database version — MySQL / Microsoft
9. Database contents — non-Oracle
10. Database contents — Oracle
11. Blind SQLi — conditional responses
12. Blind SQLi — conditional errors

**Expert (6/6)**
13. Visible error-based SQLi
14. Blind SQLi — time delays
15. Blind SQLi — time delays + data retrieval
16. Blind SQLi — out-of-band interaction
17. Blind SQLi — out-of-band exfiltration
18. Filter bypass via XML encoding

</details>

<details>
<summary><b>Path Traversal — 6/6</b></summary>
<br>

**Apprentice (1/1)**
1. File path traversal, simple case

**Practitioner (5/5)**
2. Path traversal — traversal sequences blocked with absolute path bypass
3. Path traversal — traversal sequences stripped non-recursively
4. Path traversal — traversal sequences stripped with superfluous URL-decode
5. Path traversal — validation of start of path
6. Path traversal — validation of file extension with null byte bypass

</details>

<details>
<summary><b>OS Command Injection — 5/5</b></summary>
<br>

**Apprentice (1/1)**
1. OS command injection, simple case

**Practitioner (4/4)**
2. Blind OS command injection with time delays
3. Blind OS command injection with output redirection
4. Blind OS command injection with out-of-band interaction
5. Blind OS command injection with out-of-band data exfiltration

</details>

---

## Tools

![Burp Suite](https://img.shields.io/badge/Burp_Suite-Professional-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

<div align="center">

**Gurpreet Singh** | Offensive Security

[![Email](https://img.shields.io/badge/Email-gskhalsa6245%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gskhalsa6245@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Gurpreet--Singh--offensive--Security-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gurpreet-Singh-offensive-Security)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gurpreetsingh-security)

</div>
