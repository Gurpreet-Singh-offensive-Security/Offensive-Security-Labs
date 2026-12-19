<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=FFD700&height=200&section=header&text=Offensive%20Security%20Labs&fontSize=38&fontColor=1a1a1a&fontAlignY=40&desc=Gurpreet%20Singh%20%C2%B7%20PortSwigger%20Web%20Security%20Academy&descSize=14&descAlignY=62&descColor=8B0000" width="100%"/>

[![Author](https://img.shields.io/badge/Author-Gurpreet%20Singh-blue?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security)
[![Labs](https://img.shields.io/badge/Labs%20Completed-53%2F278-success?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs)
[![Focus](https://img.shields.io/badge/Current%20Focus-Access%20Control-red?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg?style=for-the-badge)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

[![Email](https://img.shields.io/badge/Email-research.infosec%40proton.me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:research.infosec@proton.me)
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

*Bug bounty and responsible disclosure track record — full methodology, evidence, and remediation live in the reports.*

### 1. Unauthenticated Oracle WebLogic Admin Console Exposed — Live U.S. Federal (.gov) Server

Critical (CVSS 9.8) — `itims.bia.gov` · reported via Bugcrowd VDP · endpoint removed after submission.

**→ [Open full report: FINDING-1.md](./assets/findings/FINDING-1/FINDING-1.md)**

---

### 2. OTP Brute-Force & Race Condition Bypass → Account Takeover — Bose Identity Portal

High (CVSS 7.5) — `myboseid.bose.com` · HackerOne VDP · *"…we acknowledge the technical validity of your research."*

**→ [Open full report: FINDING-2.md](./assets/findings/FINDING-2/FINDING-2.md)**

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

[![Email](https://img.shields.io/badge/Email-research.infosec%40proton.me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:research.infosec@proton.me)
[![GitHub](https://img.shields.io/badge/GitHub-Gurpreet--Singh--offensive--Security-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gurpreet-Singh-offensive-Security)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gurpreetsingh-security)

</div>
