# Finding 1 — Exposed Oracle WebLogic Administration Console & Version Disclosure — Live U.S. Federal (.gov) Server

<div align="center">

![Report ID](https://img.shields.io/badge/Report--ID-FND--2026--001-181717?style=for-the-badge)
![Severity](https://img.shields.io/badge/Severity-Critical%20CVSS%209.8%20chain-FF0000?style=for-the-badge)
![Target](https://img.shields.io/badge/Target-itims.bia.gov-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![Status](https://img.shields.io/badge/Status-Remediated-00C853?style=for-the-badge)

</div>

---

## Report Metadata

| Field | Value |
|:------|:------|
| **Report ID** | FND-2026-001 (upstream IDs: BIA-VDP-2026-001 → 006) |
| **Title** | Exposed Oracle WebLogic Administration Console & Version Disclosure |
| **Target** | `itims.bia.gov` — Bureau of Indian Affairs, U.S. Department of the Interior |
| **Programme** | BIA Vulnerability Disclosure Program (**Bugcrowd VDP**) |
| **Researcher** | Gurpreet Singh — Offensive Security |
| **Report Date** | May 23, 2026 (Bugcrowd platform timestamp: May 24, 2026) |
| **Severity** | **HIGH / CRITICAL** — CVSS v3.1 chain estimated **9.1 – 9.8** |
| **Attack Vector** | Network (internet-accessible) · Complexity: Low · Privileges: None · User Interaction: None |
| **CWE** | [CWE-284](https://cwe.mitre.org/data/definitions/284.html) Improper Access Control · [CWE-200](https://cwe.mitre.org/data/definitions/200.html) Information Exposure · [CWE-285](https://cwe.mitre.org/data/definitions/285.html) Improper Authorization · [CWE-497](https://cwe.mitre.org/data/definitions/497.html) System Information Exposure |
| **Status** | **Not exploited — responsibly disclosed.** Endpoint removed after submission; closed as *"not reproducible"* |
| **Findings in report** | 6 (2 Critical/High chain, 3 High, 2 Medium — see §4) |

> **No authentication was attempted. No CVE was exploited. No data was accessed.** All testing was passive reconnaissance and non-destructive HTTP requests; activity stopped immediately upon confirming version disclosure.

---

## 1. Executive Summary

During an authorized vulnerability research engagement against the Bureau of Indian Affairs (BIA) web infrastructure, a series of **chained security misconfigurations on `itims.bia.gov`** were identified that expose critical Oracle middleware administration interfaces directly to the public internet — **with no authentication required to access them.**

Confirmed through passive reconnaissance and non-destructive HTTP interaction only:

- **Oracle WebLogic Server Administration Console (12.2.1.3.0) accessible without authentication** at `/console/login/LoginForm.jsp` from the public internet.
- **Oracle Enterprise Manager Fusion Middleware Control 12c login interface exposed** at `/em/faces/targetauth/emasLogin`.
- **Exact software version disclosed** in the HTTP response body, enabling targeted exploitation of known CVEs.
- **`ADMINCONSOLESESSION` cookie set and transmitted** to unauthenticated visitors — requests are served directly from the WebLogic administrative backend, not a reverse proxy or restricted staging environment.
- **HTTP path manipulation accepted** — alternate admin paths (`/em/faces/targetauth/admin`, `/em/faces/targetauth/console`) returned `HTTP 200 OK`, indicating insufficient access control at the routing layer.
- **Underlying OS and UI framework disclosed** (Linux x86_64, Oracle ADF Alta Desktop theme) via response headers and HTML source.

WebLogic Server **12.2.1.3.0 is end-of-life** with multiple publicly documented critical CVEs, including unauthenticated remote code execution. Public exposure of the administration console for this version — combined with **no WAF blocking observed during testing** — represents a critical risk to the confidentiality, integrity, and availability of BIA systems.

> A public-facing WebLogic admin console on an EOL version with weaponised public RCE exploits. On a `.gov`. No WAF. No IP restriction. No VPN.

---

## 2. Target Information

| Field | Value |
|:------|:------|
| **Organization** | Bureau of Indian Affairs (BIA), U.S. Department of the Interior |
| **Primary domain** | `bia.gov` |
| **Affected subdomain** | `itims.bia.gov` (ITIMS — IT Information Management System) |
| **Identified via** | Public subdomain enumeration (`subfinder`) |
| **Technology stack** | Oracle HTTP Server · Oracle WebLogic Server 12.2.1.3.0 · Oracle ADF (Alta Desktop) · Linux x86_64 |
| **Affected URLs** | `/console/login/LoginForm.jsp` · `/em/faces/targetauth/emasLogin` · `/em/faces/targetauth/admin` · `/em/faces/targetauth/console` |
| **Platform** | Bugcrowd VDP — Bureau of Indian Affairs |

---

## 3. Testing Methodology

All testing was conducted **passively and non-destructively**. No exploitation was attempted. Tools and techniques were used in sequence:

### 3.1 Subdomain Enumeration — subfinder

Fully passive OSINT against the root domain `bia.gov` — public DNS records, certificate transparency logs, and open sources. **No traffic is sent to the target during this phase.**

```
subfinder -d bia.gov -o subdomains.txt
```

**Figure 1** — subfinder enumerating `bia.gov` subdomains:

![subfinder subdomain enumeration against bia.gov revealing itims.bia.gov](./bia-subfinder-subdomains.png)

**Result:** **34 subdomains discovered.** Of particular interest:

- `itims.bia.gov` — live application server **[TARGET]**
- `itimstest.bia.gov` — test/staging variant also present

### 3.2 Live Host Probing — httpx

All discovered subdomains probed for live HTTP/HTTPS responses to identify active web applications and fingerprint technologies:

```
~/go/bin/httpx -l subdomains.txt -sc -td -title -o live_hosts.txt
```

**Figure 2** — httpx live-host probing and technology fingerprinting:

![httpx probing discovered subdomains identifying itims.bia.gov as HTTP 200 Oracle HTTP Server](./bia-httpx-probing.png)

**Result for `itims.bia.gov`:** `HTTP 200 OK` — server fingerprint returned **Oracle HTTP Server** with jQuery / jQuery UI. Title identified it as running **ITIMS** (IT Information Management System). HSTS confirmed active.

### 3.3 Directory and Endpoint Enumeration — gobuster

Directory brute-force against `itims.bia.gov` using the standard Dirbuster medium wordlist with extensions relevant to Java EE / Oracle middleware:

```
gobuster dir -u https://itims.bia.gov -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 30 -x jsp,bak,txt
```

**Figure 3** — gobuster directory enumeration in progress:

![gobuster directory brute-force against itims.bia.gov](./bia-gobuster-directories-1.png)

**Figure 4** — key results: `/console` and `/em` redirects discovered while the exposed EM login sits open in Firefox:

![gobuster discovering /console and /em redirects alongside the exposed Oracle Enterprise Manager login in Firefox](./bia-gobuster-directories-2.png)

**Key results (non-exhaustive):**

| Path | Status | Notes |
|:-----|:------:|:------|
| `/console` | 302 → `/console/home` | **WebLogic Admin Console** |
| `/em` | 302 → `/em/console/home` | **Oracle Enterprise Manager** |
| `/reports`, `/forms` | 302 | Redirects observed |
| `robots.txt` | 200 OK | 26 bytes — present |

### 3.4 Application Fingerprinting — Browser DevTools

The `/em/faces/targetauth/emasLogin` endpoint was loaded in Firefox and analyzed with browser developer tools:

**Figure 5** — the exposed EM login page under DevTools analysis:

![Firefox Developer Tools analyzing the exposed emasLogin endpoint](./bia-devtools-emlogin-1.png)

**Figure 6** — response inspection of the emasLogin endpoint:

![DevTools response inspection of the Oracle Enterprise Manager login](./bia-devtools-emlogin-2.png)

Findings from the analysis:

- **Inspector Tab (Figure 7):** HTML source confirmed **Oracle ADF (Application Development Framework)**. The stylesheet path `em-alta-desktop-m50ps3--linux-gecko-22.0p-d-ltr-d--s-n-c.css` positively identifies the **Alta Desktop theme** used in Oracle Fusion Middleware 12c deployments on a **Linux x86_64** host running Gecko (Firefox-compatible) 22.0.
- **Network Tab — Cookies:** the **`ADMINCONSOLESESSION` cookie was observed being set in browser requests** — a strong indicator requests are served directly from the WebLogic / Oracle Enterprise Manager administrative backend. A properly secured deployment would not expose this cookie to unauthenticated end users.
- The **Oracle Enterprise Manager Fusion Middleware Control 12c login page loaded completely and rendered with no authentication gate, IP restriction, or challenge mechanism.**

**Figure 7** — Inspector Tab: HTML source confirming the Oracle ADF Alta Desktop theme (Linux x86_64, Gecko 22.0):

![Browser Inspector showing the ADF stylesheet path that identifies Linux x86_64 and the Alta Desktop theme](./bia-devtools-inspector-adf.png)

### 3.5 Request Interception and Manipulation — Burp Suite Professional

The intercepted request was imported into Burp Suite Professional Repeater (*Paste cURL to Repeater* extension). Four tests were conducted:

#### 3.5.1 Baseline Request — `/em/faces/targetauth/emasLogin`

**Figure 8** — baseline GET request to the EM login in Burp Repeater:

![Burp Suite baseline request to /em/faces/targetauth/emasLogin returning HTTP 200](./bia-burp-baseline-request.png)

`HTTP 200 OK` with response headers:

```
Server: Oracle-HTTP-Server
X-Frame-Options: SAMEORIGIN
Strict-Transport-Security: max-age=63072000; preload; includeSubDomains
X-XSS-Protection: 1; mode=block          (legacy — not a substitute for modern controls)
Set-Cookie: ADMINCONSOLESESSION=<token>; path=/; HttpOnly
Content-Security-Policy: default-src 'self' 'unsafe-inline'   (weak — allows inline scripts)
```

#### 3.5.2 Path Manipulation — `/em/faces/targetauth/admin`

Path modified from `emasLogin` to `admin` and resent. **`HTTP 200 OK` returned** — the server accepts and serves content from arbitrary sub-paths under `/em/faces/targetauth/`, indicating either insufficient input validation on admin interface routing, or ADF framework normalization routing unmatched paths to a permissive default handler.

**Figure 9** — arbitrary sub-path `/em/faces/targetauth/admin` returning HTTP 200:

![Path manipulation: /em/faces/targetauth/admin returning HTTP 200 OK](./bia-path-manipulation-admin.png)

#### 3.5.3 Path Manipulation — `/em/faces/targetauth/console`

Same test repeated with the path segment `console` — **again `HTTP 200 OK`**, confirming consistent permissive behavior across alternate path values.

**Figure 10** — `/em/faces/targetauth/console` also returning HTTP 200:

![Path manipulation: /em/faces/targetauth/console returning HTTP 200 OK](./bia-path-manipulation-console.png)

#### 3.5.4 Direct WebLogic Admin Console Access — `/console/login/LoginForm.jsp`

A direct unauthenticated GET to the canonical WebLogic Administration Console endpoint:

```
GET /console/login/LoginForm.jsp HTTP/1.1
Host: itims.bia.gov
```

**Figure 11** — the full WebLogic Administration Console 12c loading unauthenticated (Burp response body + Firefox rendering):

![Direct unauthenticated request to /console/login/LoginForm.jsp returning the WebLogic Server Administration Console 12c](./bia-weblogic-console-direct.png)

The server returned `HTTP 200 OK` with a complete HTML response rendering the console login page, including the version disclosure footer:

```html
<p id="footerVersion">WebLogic Server Version: 12.2.1.3.0</p>
```

Confirmed both in the Burp Suite response body (highlighted by the Inspector panel) and visually in Firefox. **No authentication, IP allowlisting, VPN requirement, or any other access control mechanism was present.**

---

## 4. Detailed Findings

Six distinct findings were identified and documented under the BIA VDP:

### Finding 1 — Oracle WebLogic Administration Console Publicly Accessible (Unauthenticated)

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-001 |
| **Severity** | **CRITICAL** |
| **Affected URL** | `https://itims.bia.gov/console/login/LoginForm.jsp` |
| **Authentication required** | **None** — publicly accessible from the internet |
| **HTTP response** | 200 OK |
| **CWE** | CWE-284: Improper Access Control |

**Description:** The WebLogic Server Administration Console — the primary management interface for a WebLogic domain, providing full control over deployed applications, data sources, server configuration, user management, JVM settings, and file system access — is directly accessible from the public internet without authentication, IP restriction, or network-level access control. Oracle's own hardening documentation explicitly states the admin console should never be reachable from untrusted networks; it should exist only on trusted internal networks or via VPN.

**Evidence:**
- `GET /console/login/LoginForm.jsp` → `HTTP 200 OK`, complete admin console login page rendered
- Page title: *Oracle WebLogic Server Administration Console 12c*
- Footer confirmed: `WebLogic Server Version: 12.2.1.3.0`
- No authentication challenge, CAPTCHA, IP block, or redirect to VPN observed

**Impact:** An attacker can attempt credential brute-force against the console (no lockout observed), exploit known pre-auth CVEs (Finding 3) with zero credentials, and upon success achieve **full control of the WebLogic domain** — deploying malicious applications, reading sensitive configuration, extracting credentials, and achieving **remote code execution on the underlying Linux server**.

**Figure 12** — the exposed console login page in the browser:

![Oracle WebLogic Server Administration Console 12c login page exposed unauthenticated at itims.bia.gov](./weblogic-console-unauthenticated.jpg)

---

### Finding 2 — Oracle Enterprise Manager Fusion Middleware Control 12c Publicly Accessible

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-002 |
| **Severity** | **HIGH** |
| **Affected URL** | `https://itims.bia.gov/em/faces/targetauth/emasLogin` |
| **Authentication required** | **None** — publicly accessible from the internet |
| **HTTP response** | 200 OK |
| **CWE** | CWE-284: Improper Access Control |

**Description:** Oracle Enterprise Manager Fusion Middleware Control — the web-based monitoring and administration console for the entire Fusion Middleware deployment (component visibility, system health, configuration management, administrative operations) — is fully accessible from the public internet. While the login form itself requires credentials, the exposure is a significant risk: it **confirms the target runs Oracle Fusion Middleware 12c**, it is directly reachable for credential-based attacks, and it may be subject to pre-authentication vulnerabilities.

**Evidence:**
- `GET /em/faces/targetauth/emasLogin` → `HTTP 200 OK`, complete EM login page
- `ADMINCONSOLESESSION` cookie set in response — confirms requests are served from the administrative backend
- HTML source confirmed Oracle ADF Alta Desktop theme (Linux x86_64 build, Gecko 22.0)
- Page title: *Sign In — Oracle Enterprise Manager Fusion Middleware Control 12c*

**Figure 13** — the exposed Enterprise Manager sign-in page:

![Oracle Enterprise Manager Fusion Middleware Control 12c login page publicly accessible at itims.bia.gov/em](./oracle-em-login-exposed.jpg)

---

### Finding 3 — Exact Software Version Disclosed (WebLogic 12.2.1.3.0 — End of Life with Critical CVEs)

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-003 |
| **Severity** | **HIGH** (compound with Finding 1 = **CRITICAL**) |
| **Disclosed version** | Oracle WebLogic Server 12.2.1.3.0 |
| **Disclosure location** | HTTP response body — HTML footer element |
| **CWE** | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor |

**Description:** The exact WebLogic version is disclosed in the response body of the publicly accessible console login page. This version is end-of-life and affected by multiple critical/high CVEs — several allowing **unauthenticated RCE** via the T3 protocol and HTTP deserialization.

**Known Critical CVEs Affecting WebLogic 12.2.1.3.0 (non-exhaustive):**

| CVE | CVSS | Description |
|:----|:----:|:------------|
| [CVE-2019-2725](https://nvd.nist.gov/vuln/detail/CVE-2019-2725) | **9.8** CRITICAL | Unauthenticated RCE via HTTP deserialization — no credentials required |
| [CVE-2020-14882](https://nvd.nist.gov/vuln/detail/CVE-2020-14882) | **9.8** CRITICAL | Unauthenticated admin console bypass — authentication entirely circumvented via URL manipulation |
| [CVE-2020-14883](https://nvd.nist.gov/vuln/detail/CVE-2020-14883) | **7.2** HIGH | Post-authentication RCE via admin console — chained with CVE-2020-14882 for **full unauthenticated RCE** |
| [CVE-2021-2109](https://nvd.nist.gov/vuln/detail/CVE-2021-2109) | **7.2** HIGH | Server-side request forgery (SSRF) via JNDI — high-privileged exploitation path |
| [CVE-2022-21350](https://nvd.nist.gov/vuln/detail/CVE-2022-21350) | **7.5** HIGH | Information disclosure — unauthenticated access to sensitive data |

> Version 12.2.1.3.0 reached end of Premier Support; Patch Set Updates for this branch have not been issued since 2022. The list above is representative — numerous additional CVEs affect this version.

---

### Finding 4 — `ADMINCONSOLESESSION` Cookie Exposed / Admin Backend Directly Serving Requests

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-004 |
| **Severity** | **HIGH** |
| **Cookie observed** | `ADMINCONSOLESESSION` (HttpOnly, but served from admin context to the public) |
| **CWE** | CWE-497: Exposure of Sensitive System Information to an Unauthorized Control Sphere |

**Description:** The `ADMINCONSOLESESSION` cookie — associated specifically with Oracle Enterprise Manager / WebLogic administrative console sessions — is being set in HTTP responses returned to **unauthenticated public users**. This confirms:

- The application serves requests **directly from the Oracle administrative console backend**, not through a front-end proxy or application tier that strips administrative artifacts.
- **No intermediary layer** (reverse proxy, WAF, or DMZ application server) filters administrative cookies before they reach untrusted clients.
- Session tokens from the administrative context are created and exposed for every public visitor — potentially assisting **session fixation or token analysis attacks**.

---

### Finding 5 — HTTP Path Manipulation Accepted on Admin Interface

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-005 |
| **Severity** | **MEDIUM** |
| **Affected URLs** | `/em/faces/targetauth/admin` · `/em/faces/targetauth/console` |
| **HTTP response** | **200 OK (both paths, 7,444-byte bodies)** |
| **CWE** | CWE-285: Improper Authorization |

**Description:** When the final path segment of the EM authentication URL was modified from `emasLogin` to arbitrary values, the server returned `200 OK` in both cases with a **7,444-byte response body**. Notable because:

- A properly configured server or WAF should reject undefined/unauthorized administrative path segments with `404` or `403`.
- Returning `200 OK` for arbitrary sub-paths suggests the ADF framework routes unmatched paths to a **default permissive handler**, or access controls are not enforced at the routing layer.
- This behavior — combined with **CVE-2020-14882**, which relies on authentication bypass via URL manipulation on WebLogic admin consoles — **warrants urgent investigation**.

---

### Finding 6 — Operating System and Framework Version Disclosure via HTTP Responses

| Field | Value |
|:------|:------|
| **Finding ID** | BIA-VDP-2026-006 |
| **Severity** | **MEDIUM** (informational in isolation, **HIGH** in context of Findings 1 and 3) |
| **Disclosure locations** | HTML source (stylesheet path), `Server` header |
| **Disclosed information** | Linux x86_64 · Gecko 22.0 · Oracle ADF Alta Desktop theme · Oracle HTTP Server |
| **CWE** | CWE-200: Exposure of Sensitive Information |

**Description:** Multiple pieces of sensitive system information are disclosed without authentication:

- The ADF stylesheet path `em-alta-desktop-m50ps3--linux-gecko-22.0p-d-ltr-d--s-n-c.css` reveals: **OS = Linux**, browser engine target = Gecko 22.0, theme = Alta Desktop (Fusion Middleware 12c standard), text direction = LTR, platform = desktop.
- The `Server: Oracle-HTTP-Server` header identifies the specific web server product.
- Combined with the WebLogic version disclosure, an attacker has a **complete fingerprint of the technology stack — precise CVE targeting with no guesswork required**.

---

## 5. Risk Assessment

| Field | Detail |
|:------|:------|
| **Overall severity** | HIGH / CRITICAL |
| **CVSS v3.1 (estimated)** | **7.5 – 9.1** base; **9.1 – 9.8** for the chain when CVE applicability (CVE-2020-14882 + CVE-2020-14883) is considered |
| **Attack vector** | Network (internet-accessible) |
| **Attack complexity** | Low |
| **Privileges required** | None |
| **User interaction** | None |
| **Scope** | Changed |
| **Confidentiality / Integrity / Availability** | High / High / High |

The combination of a publicly accessible, unauthenticated administrative console running an end-of-life WebLogic with known critical unauthenticated RCE CVEs constitutes a **critical risk**. Even without active CVE exploitation, unauthenticated exposure of a WebLogic admin console to the internet is treated as a **standalone critical finding** by NIST SP 800-53, CIS Controls, the DISA STIG for Oracle WebLogic, and Oracle's own product security hardening guides.

---

## 6. Business and Security Impact

### 6.1 Immediate risk
An unauthenticated attacker who discovers this endpoint can attempt known exploits against WebLogic 12.2.1.3.0 — particularly **CVE-2020-14882 / CVE-2020-14883**, which allow complete authentication bypass and RCE. No exploitation was performed during this research; however, **the risk of exploitation by a malicious actor is real and active.**

### 6.2 Data and system confidentiality
ITIMS appears to be the BIA's IT Information Management System. Compromise of the hosting WebLogic server could expose **sensitive government IT inventory data, user data, and internal system configuration**. The `/em` endpoint manages the entire middleware stack — compromise here could **cascade to all applications managed under this Oracle domain**.

### 6.3 Integrity and availability
An attacker with console access can deploy arbitrary WAR/EAR packages — **replacing or backdooring the running application** — and perform JVM shutdowns, domain restarts, and configuration deletion, all constituting denial-of-service risk.

### 6.4 Regulatory and compliance
As a U.S. federal system, `itims.bia.gov` is subject to **FISMA, NIST SP 800-53, and FedRAMP** where applicable. Publicly accessible administrative consoles on systems containing government data directly violate:

- **NIST SP 800-53 AC-3** (Access Enforcement), **AC-17** (Remote Access), **SC-7** (Boundary Protection)
- **CISA BOD 22-01** and the **Known Exploited Vulnerabilities (KEV)** catalog requirements for end-of-life software with known critical CVEs on federal networks

---

## 7. Remediation Recommendations

### 7.1 Immediate (within 24–48 hours)
- **Restrict `/console` and `/em` at the network perimeter** — these paths must never be reachable from the public internet. IP allowlisting at firewall/load balancer level to trusted internal ranges or VPN addresses only.
- If the console does not need internet access, **disable it entirely** (`weblogic.management.disableAdminConsoleSecurity=true` or remove the console deployment from the domain).

### 7.2 Short-term (within 1–2 weeks)
- **Patch or upgrade** WebLogic from 12.2.1.3.0 to a supported release (WebLogic 14c / 14.1.1.0). At minimum, apply all available Critical Patch Updates for the 12.2.1.x branch.
- **Audit the `ADMINCONSOLESESSION` cookie exposure** — administrative session management must not leak tokens to unauthenticated visitors; implement session isolation between admin and user-facing tiers.
- **Review the path-manipulation behavior** under `/em/faces/targetauth/` — strict allowlisting of accepted path segments at the ADF routing layer or via WAF rule.

### 7.3 Medium-term (within 30 days)
- **Deploy a WAF** in front of `itims.bia.gov` with rules targeting Oracle WebLogic/ADF exploitation patterns — T3 protocol abuse, deserialization payloads, admin console bypass attempts.
- **Suppress version strings** — remove the WebLogic version footer, the Oracle HTTP Server version header, and the detailed stylesheet paths that disclose OS/engine information.
- **Conduct a full penetration test** of `itims.bia.gov` and related Fusion Middleware components to surface any further vulnerabilities introduced by this misconfiguration.

### 7.4 Long-term / strategic
- **Formal patch management** for all Oracle middleware with SLA timelines tied to CVSS severity (CVSS 9.0+ patched within 72 hours; 7.0+ within 30 days).
- Enroll in **CISA's Continuous Diagnostics and Mitigation (CDM)** program if not already enrolled; cross-reference the **KEV catalog** against all running software versions monthly.
- **Zero-trust principles for administrative interfaces** — no admin console reachable from the public internet without MFA and VPN at minimum.

---

## 8. Proof of Concept (Non-Exploitative)

Standard HTTP GET requests only — the same requests any browser or scanner would send. **No exploitation was performed.**

### 8.1 WebLogic Admin Console — version disclosure

```
GET /console/login/LoginForm.jsp HTTP/1.1
Host: itims.bia.gov
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0
```

```
HTTP/1.1 200 OK
Server: Oracle-HTTP-Server
[...HTML body truncated...]
<p id="footerVersion">WebLogic Server Version: 12.2.1.3.0</p>
Copyright (c) 1996,2017, Oracle and/or its affiliates. All rights reserved.
```

### 8.2 Oracle Enterprise Manager login — `ADMINCONSOLESESSION` cookie exposure

```
GET /em/faces/targetauth/emasLogin?target=%2FDomain_base_domain%2Fbase_domain&type=weblogic_domain HTTP/1.1
Host: itims.bia.gov
```

```
HTTP/1.1 200 OK
Set-Cookie: ADMINCONSOLESESSION=<token>; path=/; HttpOnly
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self' 'unsafe-inline'
```

### 8.3 Path manipulation — arbitrary sub-paths return 200 OK

```
GET /em/faces/targetauth/admin    -> HTTP 200 OK (7,444 bytes)
GET /em/faces/targetauth/console  -> HTTP 200 OK (7,444 bytes)
```

---

## 9. Evidence Inventory

All figures are embedded directly in the analysis above:

| Figure | Section | Evidence |
|:------:|:--------|:---------|
| 1 | §3.1 | subfinder subdomain enumeration — 34 subdomains, target identified — [view image](./bia-subfinder-subdomains.png) |
| 2 | §3.2 | httpx live-host probing — HTTP 200, Oracle HTTP Server fingerprint — [view image](./bia-httpx-probing.png) |
| 3 | §3.3 | gobuster directory enumeration in progress — [view image](./bia-gobuster-directories-1.png) |
| 4 | §3.3 | `/console` and `/em` redirects discovered — [view image](./bia-gobuster-directories-2.png) |
| 5 | §3.4 | EM login under DevTools analysis — [view image](./bia-devtools-emlogin-1.png) |
| 6 | §3.4 | Response inspection of emasLogin — [view image](./bia-devtools-emlogin-2.png) |
| 7 | §3.4 | Inspector — ADF stylesheet path: Linux x86_64 / Gecko 22.0 — [view image](./bia-devtools-inspector-adf.png) |
| 8 | §3.5.1 | Burp baseline request to emasLogin — [view image](./bia-burp-baseline-request.png) |
| 9 | §3.5.2 | Path manipulation `/em/faces/targetauth/admin` → 200 — [view image](./bia-path-manipulation-admin.png) |
| 10 | §3.5.3 | Path manipulation `/em/faces/targetauth/console` → 200 — [view image](./bia-path-manipulation-console.png) |
| 11 | §3.5.4 | Direct console access — version footer confirmed — [view image](./bia-weblogic-console-direct.png) |
| 12 | §4 Finding 1 | WebLogic Administration Console 12c exposed unauthenticated — [view image](./weblogic-console-unauthenticated.jpg) |
| 13 | §4 Finding 2 | Oracle Enterprise Manager Fusion Middleware Control 12c exposed — [view image](./oracle-em-login-exposed.jpg) |

---

## 10. Researcher Ethics — Responsible Disclosure Statement

This research was conducted solely to improve the security posture of Bureau of Indian Affairs systems and to responsibly disclose identified vulnerabilities through the BIA/Bugcrowd VDP program. Confirmed:

- **No authentication was attempted** against any login interface.
- **No exploitation of any CVE or vulnerability was performed.**
- **No data was accessed, extracted, modified, or deleted.**
- **No denial-of-service or disruptive actions were taken.**
- All testing was limited to **passive reconnaissance** (subfinder, httpx) and **non-destructive HTTP requests** (gobuster enumeration, Burp Suite request replay).
- Testing was **stopped immediately** upon confirming version disclosure from the console footer.
- No tools or techniques were used that could cause damage to the target system.

The BIA security team was asked to acknowledge receipt and provide a remediation timeline, with an offer to reproduce findings under their supervision or assist validating the fix.

---

## 11. Disclosure Timeline

| Date | Event |
|:-----|:------|
| **May 23, 2026** | Full technical report completed and submitted via the **BIA VDP on Bugcrowd** — 6 findings, CVSS analysis, HTTP evidence, non-exploitative PoC (platform timestamp: May 24, 2026) |
| **Shortly after** | The admin console endpoint was **taken down** |
| **Subsequently** | Report closed as *"not reproducible"* — the endpoint was fixed, but the finding was never formally acknowledged |

The Bugcrowd timestamp is May 24, 2026. The endpoint went down shortly after. Draw your own conclusions.

---

## 12. Appendix — Reconnaissance Summary

**A. Subdomain enumeration results (partial — target highlighted):**

```
ns2.bia.gov          taamsgw.bia.gov       trustportal.bia.gov
iiaabqops404.bia.gov itims.bia.gov   [TARGET — HTTP 200, Oracle HTTP Server, ITIMS]
ftp.bia.gov          img.bia.gov           ftmgw.bia.gov
itimstest.bia.gov    [staging/test variant also live]
…and 25 additional subdomains
```

**B. Gobuster results — key directories discovered:** see the table in §3.3.

**C. Tools used:**

| Tool | Version | Purpose |
|:-----|:--------|:--------|
| subfinder | v2.14.0 (ProjectDiscovery) | Passive subdomain enumeration |
| httpx | v1.9.0 (ProjectDiscovery) | HTTP live host probing and fingerprinting |
| gobuster | v3.8.2 | Directory and endpoint brute-force enumeration |
| Firefox + DevTools | 140.0 | Application inspection, source review, cookie analysis |
| Burp Suite Professional | v2025.10.5 | HTTP request interception, replay, response analysis |
| Burp extension | Paste cURL to Repeater | cURL command import into Repeater |

---

## 13. References

- [NVD — CVE-2020-14882](https://nvd.nist.gov/vuln/detail/CVE-2020-14882) · [CVE-2020-14883](https://nvd.nist.gov/vuln/detail/CVE-2020-14883) · [CVE-2019-2725](https://nvd.nist.gov/vuln/detail/CVE-2019-2725) · [CVE-2021-2109](https://nvd.nist.gov/vuln/detail/CVE-2021-2109) · [CVE-2022-21350](https://nvd.nist.gov/vuln/detail/CVE-2022-21350)
- [MITRE CWE-284 — Improper Access Control](https://cwe.mitre.org/data/definitions/284.html)
- [NIST SP 800-53 — AC-3, AC-17, SC-7](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [CISA BOD 22-01 — Mitigating Known Exploited Vulnerabilities](https://www.cisa.gov/directive/bod-22-01)
- [Oracle WebLogic Server — Security Hardening](https://www.oracle.com/security-alerts/)

---

<div align="center">

**Gurpreet Singh** — Offensive Security

*Submitted via Bugcrowd VDP · May 23, 2026 · Published as part of a responsible disclosure record.*

#BugBounty #ResponsibleDisclosure #OffensiveSecurity #PenetrationTesting #WebAppSec #CyberSecurity #OracleWebLogic #CVE #RedTeam #InfoSec

</div>
