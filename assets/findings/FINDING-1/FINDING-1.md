# Finding 1 — Unauthenticated Access to Oracle WebLogic Server Administration Console

<div align="center">

![Report ID](https://img.shields.io/badge/Report--ID-FND--2026--001-181717?style=for-the-badge)
![Severity](https://img.shields.io/badge/Severity-Critical%20CVSS%203.1%209.8-FF0000?style=for-the-badge)
![Target](https://img.shields.io/badge/Target-itims.bia.gov-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![Status](https://img.shields.io/badge/Status-Remediated-00C853?style=for-the-badge)

</div>

---

## Report Metadata

| Field | Value |
|:------|:------|
| **Report ID** | FND-2026-001 |
| **Title** | Unauthenticated Access to Oracle WebLogic Server Administration Console |
| **Target** | `itims.bia.gov` |
| **Asset Owner** | U.S. Bureau of Indian Affairs (`.gov` federal infrastructure) |
| **Severity** | **Critical** — CVSS 3.1 **9.8** |
| **CWE** | [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html) |
| **OWASP** | A01:2021 — Broken Access Control |
| **Discovery** | May 2026 — independent security research |
| **Reported** | May 24, 2026 — Bugcrowd VDP |
| **Status** | **Remediated** — admin console endpoint removed |
| **Author** | Gurpreet Singh — Offensive Security |

---

## 1. Executive Summary

During independent security research, a critical vulnerability chain was identified on [**itims.bia.gov**](http://itims.bia.gov), a live U.S. Bureau of Indian Affairs federal government server. The chain allowed an **unauthenticated remote attacker to reach the Oracle WebLogic Server Administration Console 12c** — the full administrative backend of the application server — with zero authentication.

The underlying platform, **Oracle WebLogic Server 12.2.1.3.0, is end-of-life** and carries multiple publicly weaponised critical vulnerabilities, including two CVSS 9.8 issues that together yield **full unauthenticated remote code execution** (CVE-2020-14882 + CVE-2020-14883) and an additional unauthenticated deserialization RCE (CVE-2019-2725).

The exposure existed on a public-facing `.gov` asset with **no WAF, no IP restriction, and no VPN requirement**. Research stopped at version disclosure — **no exploitation was performed, and no data was accessed.**

---

## 2. Scope & Target

| Attribute | Value |
|:----------|:------|
| **In-scope asset** | `itims.bia.gov` (HTTPS) |
| **Technology stack observed** | Oracle Enterprise Manager Fusion Middleware Control 12c, Oracle WebLogic Server 12.2.1.3.0, Oracle ADF Alta Desktop theme |
| **Platform fingerprint** | Linux x86_64 |
| **Out of scope** | Any form of exploitation, data retrieval, persistence, or lateral movement — deliberately excluded |

Assessment performed passively and semi-intrusively (enumeration and path manipulation only). No payloads were executed against the target.

---

## 3. Methodology

| # | Phase | Action | Result |
|:-:|:------|:-------|:-------|
| 1 | **Passive reconnaissance** | Subdomain enumeration against the `bia.gov` domain space | Identified `itims.bia.gov` as a live Oracle HTTPS Server target |
| 2 | **Directory enumeration** | Content discovery against the host | Discovered the `/em` endpoint publicly accessible |
| 3 | **Manual analysis (DevTools)** | Browser inspection of the served application | Confirmed Oracle ADF Alta Desktop theme, Linux x86_64 fingerprint, and an `ADMINCONSOLESESSION` cookie issued to **unauthenticated** visitors — an admin backend serving requests directly to the public |
| 4 | **Path manipulation (Burp Suite)** | Manipulated sub-paths under `/em/faces/targetauth/` | Arbitrary sub-paths returned `HTTP 200 OK` — **no access control at the routing layer** |
| 5 | **Direct console access** | Requested `/console/login/LoginForm.jsp` directly | Oracle WebLogic Administration Console 12c loaded publicly with **zero authentication** |

---

## 4. Technical Analysis

### 4.1 Exposed administrative entry points

Two distinct administrative interfaces were reachable without credentials:

1. **Oracle Enterprise Manager — Fusion Middleware Control 12c**

   ```
   https://itims.bia.gov/em/faces/targetauth/emasLogin?target=%2FDomain_base_domain%2Fbase_domain&type=weblogic_domain
   ```

   The sign-in page for `Domain_base_domain` was served directly to the public internet. The presence of a live `ADMINCONSOLESESSION` cookie for anonymous visitors confirms the backend was issuing administrative session state before authentication.

   **Figure 1** — the exposed EM sign-in page:

   ![Oracle Enterprise Manager Fusion Middleware Control 12c login page publicly accessible at itims.bia.gov/em](./oracle-em-login-exposed.jpg)

2. **Oracle WebLogic Server Administration Console 12c**

   ```
   GET /console/login/LoginForm.jsp HTTP/1.1
   Host: itims.bia.gov
   User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:148.0) Gecko/20100101 Firefox/148.0
   Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
   Accept-Language: en-US,en;q=0.5
   Connection: keep-alive
   Upgrade-Insecure-Requests: 1
   ```

   The response returned the full console login application, disclosing the exact platform version in the page footer:

   ```html
   <div id="footerVersion">
       WebLogic Server Version: 12.2.1.3.0
   </div>
   ```

   **Figure 2** — the console loading unauthenticated (Burp request + browser):

   ![Burp Suite request to /console/login/LoginForm.jsp returning the WebLogic Server Administration Console 12c unauthenticated](./weblogic-console-unauthenticated.jpg)

### 4.2 Access control failure

The routing layer accepted arbitrary sub-paths under `/em/faces/targetauth/` with `HTTP 200 OK` responses, indicating that authorization was not enforced at the request-routing tier. Combined with the directly reachable `/console` path, this produced a complete bypass of the intended administrative network boundary: **the management plane of the application server was colocated with, and reachable from, the public attack surface.**

### 4.3 Platform risk — end-of-life software

WebLogic Server **12.2.1.3.0 is end-of-life**: no security patches are issued for this release, and public exploit code exists for multiple critical issues affecting it.

| CVE | CVSS 3.1 | Vector | Description |
|:----|:--------:|:-------|:------------|
| [CVE-2020-14882](https://nvd.nist.gov/vuln/detail/CVE-2020-14882) | **9.8** Critical | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | Unauthenticated authentication bypass in the WebLogic console |
| [CVE-2020-14883](https://nvd.nist.gov/vuln/detail/CVE-2020-14883) | **7.2** High | — | Remote code execution chained with CVE-2020-14882 → **full unauthenticated RCE** |
| [CVE-2019-2725](https://nvd.nist.gov/vuln/detail/CVE-2019-2725) | **9.8** Critical | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | Unauthenticated remote code execution via XML decoder deserialization |

**Attack potential:** an unauthenticated attacker on the public internet, in possession of publicly available exploit code, could have escalated from "no credentials" to **code execution as the WebLogic service account** on a U.S. federal government application server.

---

## 5. Impact Analysis

| Dimension | Assessment |
|:----------|:-----------|
| **Confidentiality** | Critical — full admin console access exposes configuration, datasources, credential stores, and deployment controls |
| **Integrity** | Critical — unauthenticated RCE allows arbitrary modification of application and server state |
| **Availability** | Critical — service disruption or destruction of the hosted application is trivially achievable |
| **Asset criticality** | High — live `.gov` infrastructure operated by a U.S. federal agency |
| **Exploit maturity** | High — weaponised public exploits exist for the identified CVE chain |
| **Compensating controls** | **None observed** — no WAF, no IP allowlist, no VPN gate, no authentication on the routing layer |

A public-facing WebLogic admin console on an EOL version with weaponised public RCE exploits. On a `.gov`. No WAF. No IP restriction. No VPN.

---

## 6. Evidence

The primary evidence is embedded directly in the analysis above:

- **Figure 1** (Section 4.1) — Oracle Enterprise Manager sign-in page publicly reachable at `itims.bia.gov/em/faces/targetauth/emasLogin` — [view full image](./oracle-em-login-exposed.jpg)
- **Figure 2** (Section 4.1) — direct request to `/console/login/LoginForm.jsp` returning `WebLogic Server Version: 12.2.1.3.0`, with the Administration Console 12c loading unauthenticated — [view full image](./weblogic-console-unauthenticated.jpg)

Supporting evidence included in the original disclosure: raw HTTP request/response pairs, the `ADMINCONSOLESESSION` cookie observation, and proof-of-concept screenshots.

---

## 7. Researcher Ethics — Non-Exploitation Statement

**What I did:** stopped at version disclosure. **No exploitation. No data accessed.**

No proof-of-concept exploit was executed, no configuration was read beyond the publicly served login pages and version footer, no credentials were attempted or brute-forced, and no persistence of any kind was established. The finding was documented with HTTP evidence and screenshots only.

---

## 8. Disclosure Timeline

| Date | Event |
|:-----|:------|
| **May 24, 2026** | Full technical report submitted via **Bugcrowd VDP** — included CVE analysis, HTTP evidence, and proof-of-concept screenshots |
| **Shortly after** | The admin console endpoint was **taken down** |
| **Subsequently** | Report closed as *"not reproducible"* — the endpoint was fixed, but the finding was never formally acknowledged |

The Bugcrowd timestamp is May 24, 2026. The endpoint went down shortly after. Draw your own conclusions.

---

## 9. Remediation Recommendations

| # | Recommendation | Priority |
|:-:|:---------------|:--------:|
| 1 | **Remove `/console` and `/em` from public exposure** — bind administrative interfaces to `localhost` or a dedicated, ACL-protected management network | Critical |
| 2 | **Upgrade WebLogic Server** to a currently supported, actively patched release — 12.2.1.3.0 is end-of-life and will never receive fixes for the CVEs above | Critical |
| 3 | **Enforce authentication at the routing layer** — reverse proxy / SSO in front of all administrative paths, deny by default | Critical |
| 4 | **Network controls** — IP allowlisting, VPN-only access, and firewall rules restricting management ports to known administration hosts | High |
| 5 | **WAF / edge rules** — block or challenge external requests to `/console/*` and `/em/*` | High |
| 6 | **Session hygiene** — stop issuing `ADMINCONSOLESESSION` cookies to unauthenticated visitors; invalidate pre-auth sessions | High |
| 7 | **Monitoring** — alert on external access attempts to console paths and on version-string disclosure patterns | Medium |
| 8 | **Defense in depth** — review access logs for the reporting window; rotate any credentials stored in the domain, given the severity of what was exposed | Medium |

---

## 10. References

- [NVD — CVE-2020-14882](https://nvd.nist.gov/vuln/detail/CVE-2020-14882)
- [NVD — CVE-2020-14883](https://nvd.nist.gov/vuln/detail/CVE-2020-14883)
- [NVD — CVE-2019-2725](https://nvd.nist.gov/vuln/detail/CVE-2019-2725)
- [MITRE CWE-284 — Improper Access Control](https://cwe.mitre.org/data/definitions/284.html)
- [OWASP Top 10 (2021) — A01: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---

## 11. Tools & Recon Stack

![subfinder](https://img.shields.io/badge/subfinder-333333?style=flat-square&logo=go&logoColor=00ADD8)
![httpx](https://img.shields.io/badge/httpx-333333?style=flat-square&logo=go&logoColor=00ADD8)
![gobuster](https://img.shields.io/badge/gobuster-333333?style=flat-square&logo=go&logoColor=00ADD8)
![Burp Suite Professional](https://img.shields.io/badge/Burp_Suite_Professional-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Firefox DevTools](https://img.shields.io/badge/Firefox_DevTools-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white)

---

<div align="center">

**Gurpreet Singh** — Offensive Security

*Published as part of a responsible disclosure record. Reproduced for educational and portfolio purposes only.*

#BugBounty #ResponsibleDisclosure #OffensiveSecurity #PenetrationTesting #WebAppSec #CyberSecurity #OracleWebLogic #CVE #RedTeam #InfoSec

</div>
