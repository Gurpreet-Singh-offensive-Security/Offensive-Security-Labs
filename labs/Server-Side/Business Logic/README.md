# 📁 Business Logic — Lab Series (In Progress)

<div align="center">

![Category](https://img.shields.io/badge/Category-Business%20Logic-F39C12?style=for-the-badge)
![Labs Completed](https://img.shields.io/badge/Labs%20Completed-5%2F12-00C853?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice%20to%20Practitioner-FF6D00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress%2042%25-F39C12?style=for-the-badge)

**5 of 12 labs done. 7 remaining.**

[![🔗 Main Repository](https://img.shields.io/badge/🔗%20Main%20Repository-black?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs)  [![👤 About Me](https://img.shields.io/badge/👤%20About%20Me-5865F2?style=for-the-badge)](https://github.com/Gurpreet-Singh-offensive-Security)  [![📧 Contact](https://img.shields.io/badge/📧%20Contact-E8562A?style=for-the-badge)](mailto:research.infosec@proton.me)

</div>

---

Five PortSwigger Business Logic labs complete so far — from tampering with client-side price controls through to a signed 32-bit integer overflow that wrapped a cart total into negative territory. Each writeup covers the attack, the payload, and the remediation, written the way a pentest report gets written.

**Tools:** Burp Suite Pro, Burp Intruder
**Core concept:** The application trusts business rules it never re-validates — prices, quantities, coupon state, and totals are all attacker-controlled the moment the server fails to enforce the rule at the point of the transaction.

---

## Labs

| # | Lab | Difficulty | Vulnerability | Completed |
|---|-----|-----------|---------------|-----------|
| 1 | [Excessive Trust in Client-Side Controls](./LAB-1-Business-Logic.md) | Apprentice | Price manipulation via parameter tampering | June 10, 2026 |
| 2 | [High-Level Logic Vulnerability](./LAB-2-Business-Logic.md) | Apprentice | Negative quantity accepted in cart | June 11, 2026 |
| 3 | [Inconsistent Security Controls](./LAB-3-Business-Logic.md) | Apprentice | Email domain access control bypassed via post-registration email update | June 17, 2026 |
| 4 | [Flawed Enforcement of Business Rules](./LAB-4-Business-Logic.md) | Apprentice | Coupon reuse via alternating application | June 17, 2026 |
| 5 | [Low-Level Logic Flaw](./LAB-5-Business-Logic.md) | Practitioner | Signed 32-bit integer overflow in cart total calculation | June 17, 2026 |

---

## What's Left

7 labs remaining in this category — the harder Practitioner and Expert variants that chain logic flaws across multiple requests and states.

---

## Other Series

- [Authentication](../AUTHENTICATION/) — 14 labs done
- [SQL Injection](../SQL%20Injection/) — 18 labs done
- [Path Traversal](../Path%20Traversal/) — 6 labs done
- [OS Command Injection](../OS-Command-Injection/) — 5 labs done
- [Web Cache Deception](../web-cache-deception/) — 5 labs done
