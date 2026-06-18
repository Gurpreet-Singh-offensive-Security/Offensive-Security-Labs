# Lab 3: Business Logic Vulnerabilities — Inconsistent Security Controls

## Executive Summary

This lab demonstrates a business logic vulnerability rooted in inconsistent security control enforcement: the application restricts access to an administrative interface based on the email domain of the registered user, but allows existing authenticated users to update their email address without re-verifying their identity or re-evaluating their privilege level. The admin panel is intended exclusively for employees of DontWannaCry, enforced by checking whether the user's registered email ends with `@dontwannacry.com`. However, because any authenticated user can update their email to any value — including a `@dontwannacry.com` address — through the account settings page, the domain-based access control is completely bypassable. By registering a normal account using an attacker-controlled email, then updating the registered email to an arbitrary `@dontwannacry.com` address, admin panel access was obtained without possessing a legitimate DontWannaCry email account. The admin panel was used to delete the user `carlos`, completing the lab objective. This attack required no injection, no credential theft, and no brute force — only the ability to submit an arbitrary email address in an update form.

## Lab Details

| Attribute              | Value |
|------------------------|-------|
| **Source**             | PortSwigger Web Security Academy |
| **Topic**              | Business Logic Vulnerabilities |
| **Difficulty**         | Apprentice |
| **Vulnerability**      | Inconsistent Security Controls — Email Domain Access Control Bypassed via Post-Registration Email Update |
| **Risk**               | Critical - Unauthorized Administrative Access, Full User Management Compromise |
| **Completion**         | June 17, 2026 |

## Objective

Exploit an inconsistent security control in the email-domain-based admin access mechanism. Register an account using an attacker-controlled email address, update the registered email to an arbitrary `@dontwannacry.com` address through the account settings page, gain access to the admin panel, and delete the user `carlos` to complete the lab.

## Testing Setup

**Tools Used:**
- Burp Suite Professional (Licensed to Gurpreet Singh)
- Burp Proxy for traffic interception and request capture
- Burp Content Discovery tool (Pro feature) for hidden endpoint enumeration via site-level fuzzing
- PortSwigger email client — attacker-controlled email address used for account registration and confirmation link receipt

**Target:** Email update functionality in account settings — accepts arbitrary email addresses without domain restriction or re-verification, allowing post-registration elevation to admin-privileged email domain

## Exploitation Walkthrough

### 1. Initial Reconnaissance

Accessed the lab environment confirming the challenge title "Inconsistent security controls" with Burp Suite Professional configured and actively intercepting traffic in the Proxy Intercept panel.


<img width="1920" height="982" alt="LAB1_ss1" src="https://github.com/user-attachments/assets/5a79cbf9-65f8-45aa-bf47-9a67b96d5272" />


*Lab 3 Business Logic Vulnerabilities environment displaying the inconsistent security controls challenge title (right) | Burp Suite Professional licensed to Gurpreet Singh, configured and intercepting with captured requests visible in the Proxy Intercept panel (left)*

### 2. Hidden Endpoint Discovery — Admin Interface Located

Navigated to the Burp Target tab and opened the site map for the lab application. Right-clicked the site entry and launched the Content Discovery tool — a Burp Suite Professional feature that systematically fuzzes the application for hidden paths, directories, and endpoints not linked from the visible application surface.

<img width="1920" height="982" alt="LAB1_ss2" src="https://github.com/user-attachments/assets/c20596a0-dfe3-4fce-af86-df2de1bb2f0b" />


*Burp Content Discovery tool active in the Target sitemap (left) — tool performed extensive directory and endpoint fuzzing across the application | Discovery results showing `GET /admin` identified as a valid endpoint | Response to `/admin` reveals: "Admin interface only available if logged in as a DontWannaCry user" — confirming the endpoint exists, is access-controlled, and that access is determined by the user's email domain rather than a role assignment or separate credential*

**Discovered Endpoint:**
```
GET /admin
Response: "Admin interface only available if logged in as a DontWannaCry user"
```

**Critical Intelligence Gathered:**
- `/admin` exists and is a functional endpoint
- Access control is based on whether the logged-in user is a "DontWannaCry user"
- The phrasing "DontWannaCry user" strongly implies email domain-based access control — users with a `@dontwannacry.com` email address are granted admin access
- The access control decision is made at login or session level — meaning it evaluates the stored email on the user's account record

**Access Control Model Inferred:**
```python
# Likely server-side check:
if current_user.email.endswith("@dontwannacry.com"):
    show_admin_panel()
else:
    return "Admin interface only available if logged in as a DontWannaCry user"
```

The question now is: when is this email evaluated? If it is evaluated from the current account record at the time of each admin panel request, and if users can update their email freely post-registration, then updating the email to `anything@dontwannacry.com` would satisfy the check without possessing a legitimate DontWannaCry credential.

### 3. Account Registration — Attacker-Controlled Email

Navigated to the account registration page and registered a new account using an attacker-controlled email address from the PortSwigger email client. Registration with an external email is required to receive the confirmation link.

**Registration Details:**
- Username: `test`
- Email: `[attacker-address]@exploit-[lab-id].exploit-server.net` (PortSwigger-provided email client)
- Password: `test`

<img width="1920" height="982" alt="LAB1_ss3 0" src="https://github.com/user-attachments/assets/3fa3a5d5-7b7e-46aa-aaf9-7c1758e8e432" />

*Account registration form submitted with attacker-controlled PortSwigger email address (right) | Burp capturing the POST /register request showing username, email, and password parameters (left) — registration request accepted*

**Step 3.2 — Email Confirmation Link Visited**

The application sent a confirmation email to the registered address. Opened the PortSwigger email client, located the confirmation email, and clicked the registration confirmation link to activate the account.

<img width="1920" height="982" alt="LAB1_ss3 2" src="https://github.com/user-attachments/assets/3dcbbbe5-78a4-4d0a-ae64-b496a98a4bc3" />
*Confirmation email received in the PortSwigger email client — confirmation link clicked to activate the newly registered account. This step is required to complete registration and gain an authenticated session*

**Analysis:** Account registration requires a genuine, reachable email address for the confirmation step — but imposes no restriction on which domain that email belongs to. Any user can register with any email domain. The domain restriction is applied only at the admin panel access check, not at registration. This separation between where users are created and where their privileges are evaluated is the inconsistency being exploited.

### 4. Account Activated — Authenticated Session Established

Logged in with the newly registered credentials and observed the account dashboard.

<img width="1920" height="982" alt="LAB1_ss4" src="https://github.com/user-attachments/assets/8972e162-06fc-45f4-bb26-af3431164954" />

*Account dashboard after login — username `test` confirmed, registered email displayed as the attacker-controlled address | Account settings panel visible showing an "Update Email" option — this is the attack vector: the ability to change the registered email post-registration without domain restriction or re-verification*

**Observed Account State:**
- Username: `test`
- Current email: attacker-controlled address
- Admin panel: not accessible (email domain does not match `@dontwannacry.com`)
- Email update functionality: present and accessible

**Key Observation — Email Update Without Re-Verification:**
The account settings page offers an email update option. If the application allows updating the email to any value — including `@dontwannacry.com` — without verifying that the new address is genuinely owned by the user or belongs to an authorized domain, the entire email-domain-based access control becomes bypassable by any authenticated user.

### 5. Email Updated to DontWannaCry Domain — Admin Access Obtained

Updated the registered email to `test@dontwannacry.com` through the account settings email update form.

**Updated Email Value:**
```
test@dontwannacry.com
```

<img width="1920" height="982" alt="LAB1_ss5" src="https://github.com/user-attachments/assets/fd9f9719-15ce-46ca-b71b-283632f0434d" />

*Email update request captured in Burp — POST request showing new email value `test@dontwannacry.com` submitted (left) | Account settings page after update — email field now showing `test@dontwannacry.com` | Admin panel link appeared in the top-right navigation immediately after the email update, confirming the access control check re-evaluated the updated email and granted admin privileges*

**Request Captured:**
```http
POST /my-account/change-email HTTP/1.1
Host: [lab-id].web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Cookie: session=[SESSION]

email=test%40dontwannacry.com
```

**Response:** 200 OK — email updated successfully. Admin panel link appeared in the navigation immediately.

**Analysis — Why This Worked:**

The email update endpoint:
- Accepted `test@dontwannacry.com` without verifying the address exists or belongs to the submitting user
- Did not check whether the new domain is a restricted or privileged domain
- Did not require re-authentication or secondary verification before applying the change
- Updated the account record immediately

The admin panel access check evaluates the current email stored on the account record. After the update, the stored email is `test@dontwannacry.com`, which satisfies the `endswith("@dontwannacry.com")` check. Admin access was granted without the user ever possessing a genuine DontWannaCry email account.

**The Inconsistency:**

| Control Point | Restriction Applied |
|--------------|---------------------|
| Registration | Any email domain accepted — no restriction |
| Email confirmation | Required — but only proves delivery to the address, not domain authorization |
| Email update | Any email domain accepted — no restriction, no re-verification |
| Admin panel access | Checks current stored email domain — `@dontwannacry.com` required |

The access control check at the admin panel assumes that only legitimate DontWannaCry employees can have a `@dontwannacry.com` email on their account. This assumption is invalidated by the email update functionality, which allows any user to set any email value on their account without restriction.

### 6. Admin Panel Accessed

Clicked the admin panel link that appeared in the navigation after the email update.

 <img width="1920" height="982" alt="LAB1_ss6" src="https://github.com/user-attachments/assets/330e501b-d256-4a7b-b6fd-85cf107a7759" />


*Admin panel accessed — full administrative interface loaded displaying user management functionality. Access granted based on the updated `@dontwannacry.com` email without any legitimate DontWannaCry credential*

**Admin Panel Contents:** Full user management interface accessible — user listing, account details, and delete functionality visible for all registered users.

### 7. Carlos Deleted — Lab Objective Achieved

Located the user `carlos` in the admin panel user list alongside `wiener` and `test`. Used the delete option to remove the `carlos` account.

<img width="1920" height="982" alt="LAB1_ss7" src="https://github.com/user-attachments/assets/768160fb-eb0a-4a2f-840c-55a60d6d7fb2" />


<img width="1920" height="982" alt="LAB1_ss8" src="https://github.com/user-attachments/assets/9c128867-e3e2-4e18-9e08-34eaf382457b" />

*Admin panel showing three users — wiener, test, carlos — each with a delete option (right) | Burp HTTP history capturing the DELETE /admin/delete?username=carlos request (left) | Application displaying "Congratulations, you solved the lab!" confirming successful deletion of carlos via the illegitimately obtained admin access*

**Request Executed:**
```http
GET /admin/delete?username=carlos HTTP/1.1
Host: [lab-id].web-security-academy.net
Cookie: session=[SESSION]
```

**Lab completion confirmed: "Congratulations, you solved the lab!"**

## Technical Impact

**Severity: Critical (CVSS 9.1)**

```
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H
```

**Primary Vulnerabilities:**

**CWE-284: Improper Access Control — Insufficient Authorization Verification**
- Admin panel access determined solely by current stored email domain
- No verification that the stored email address is legitimate, owned, or domain-authorized
- Any authenticated user can satisfy the access control check by updating their email

**CWE-840: Business Logic Errors — Inconsistent Security Control Enforcement**
- Email domain restriction enforced at admin panel access but not at email update
- Security policy (only DontWannaCry employees get admin access) cannot be maintained when any user can freely set their email to any domain
- The control is applied at the wrong enforcement point — access check — rather than the correct point — email update

**CWE-620: Unverified Password Change — Applied to Email Update Context**
- Email update accepted without verifying the new address is owned by the submitting user
- No confirmation email sent to the new address before the update is applied
- No restriction on which domains are permitted for email updates

**Complete Attack Chain:**

```
Content Discovery Reveals /admin Endpoint
        ↓
Admin Access Restricted to @dontwannacry.com Email Domain
        ↓
Account Registered Using Attacker-Controlled Email — Confirmation Completed
        ↓
Login — Authenticated Session Established
        ↓
Email Update Functionality Identified in Account Settings
        ↓
Email Updated to test@dontwannacry.com — No Verification Required
        ↓
Account Record Updated — Stored Email Now @dontwannacry.com
        ↓
Admin Panel Access Check Evaluates Stored Email — Grants Access
        ↓
Admin Panel Loaded — Full User Management Available
        ↓
carlos Deleted — Lab Objective Complete
```

**Why Domain-Based Access Control Fails Without Update Restrictions:**

Email-domain-based access control operates on the assumption that only authorized personnel can possess an email address on the privileged domain. This assumption holds in a system where:
- Users cannot change their email after registration, OR
- Email changes require verification that the new address is owned and domain-authorized, OR
- Privileged domains are blocklisted from self-service email updates

When none of these conditions are enforced, the domain check is trivially bypassable by any authenticated user. The check validates the stored value — it cannot distinguish between an email address that was legitimately issued by DontWannaCry and one that was self-assigned by an attacker.

**Real-World Impact:**

| Consequence | Mechanism |
|-------------|-----------|
| Unauthorized admin access | Any registered user gains admin by updating email |
| Full user account management | Admin panel provides create, read, delete across all users |
| Privilege escalation at scale | Every user account is a potential admin — no additional credential needed |
| Account takeover | Admin can delete or modify any user account |
| Lateral movement | Admin credentials potentially reused across internal systems |
| Data exposure | Admin panel may expose PII, order history, payment data for all users |

**How a Developer Should Fix This Vulnerability:**

**Root Cause Fix 1 — Restrict Email Update to Non-Privileged Domains:**

```python
PRIVILEGED_DOMAINS = ["dontwannacry.com"]

def update_email(session, new_email):
    # Validate email format
    if not is_valid_email(new_email):
        return {"error": "Invalid email format"}, 400

    # Extract domain from new email
    domain = new_email.split("@")[1].lower()

    # Block self-assignment of privileged domains
    if domain in PRIVILEGED_DOMAINS:
        return {"error": "Cannot update to a restricted email domain"}, 403

    # Require confirmation before applying update
    send_confirmation_email(new_email, session["user_id"])
    # Store pending — not applied until link clicked
    db.users.set_pending_email(session["user_id"], new_email)
```

**Root Cause Fix 2 — Separate Privilege from Email Domain:**

```python
# Better architecture — use explicit role assignment, not email domain inference
def is_admin(user):
    # Role is set by an admin at account creation — cannot be self-assigned
    return user.role == "admin"

# Admin panel check
def admin_panel(session):
    user = db.users.get(session["user_id"])
    if not is_admin(user):
        return 403
    return render_admin_panel()
```

Role-based access control with explicit role assignment is fundamentally more secure than domain-inferred access control because roles cannot be manipulated through self-service account features. The email address is a communication detail — it should not be a security credential.

**Root Cause Fix 3 — Require Email Confirmation Before Applying Updates:**

```python
def update_email(session, new_email):
    # Do not apply immediately — send confirmation to NEW address first
    token = generate_confirmation_token(session["user_id"], new_email)
    send_email(new_email, f"Click to confirm email change: /confirm-email?token={token}")
    # Current email remains unchanged until confirmation link is clicked
    # Attacker cannot confirm test@dontwannacry.com — they cannot receive mail at that address
```

Requiring confirmation to the new address before applying the update prevents the bypass entirely — the attacker cannot receive a confirmation email at `test@dontwannacry.com` because they do not control that mailbox.

**Defense-in-Depth Measures:**

| Control | What It Prevents |
|---------|-----------------|
| Block privileged domains in email update | Direct domain self-assignment |
| Confirm new email before applying update | Unowned address assignment |
| Role-based access control (explicit roles) | Domain-inference bypass entirely |
| Admin account provisioning by existing admin only | Self-registration to admin role |
| Audit log on email updates and admin access | Detection of unauthorized privilege escalation |
| Re-authentication before email update | Session hijacking leading to email change |

## Key Takeaways

**Penetration Testing Methodology Applied:**
- Burp Content Discovery used proactively to enumerate hidden endpoints not linked from the visible application — `/admin` would not have been found through manual browsing
- Admin response message analyzed carefully — "DontWannaCry user" is a specific phrase that directly implies email-domain-based access control rather than a role system
- Account settings examined after login for post-registration modification capabilities — the email update option is the specific control that makes the bypass possible
- No verification confirmation required — updating the email applied immediately without any secondary challenge, confirming the control gap
- Full attack chain kept simple: register → update email → access admin → delete user

**Critical Security Insights:**

**1. Access Control Must Be Enforced at the Point Where Credentials Are Established, Not Where They Are Checked:**
The admin panel checks the stored email domain correctly — but the enforcement point is wrong. The correct enforcement point is the email update function, which should prevent users from self-assigning privileged domains. Checking at access time without controlling what values can be stored is access control with a known bypass.

**2. Email Addresses Are Not Security Credentials:**
Using email domain as the sole determinant of administrative privilege is an architectural mistake. Email addresses are communication channels, not identity proofs. A user's email can be changed, compromised, spoofed at the domain level, or in this case self-assigned. Privilege decisions should be based on explicitly assigned and administratively controlled roles — not inferred from a mutable profile attribute.

**3. Content Discovery Is Essential for Business Logic Assessment:**
The `/admin` endpoint was not linked from any visible part of the application — it would not have been found through manual browsing. Content discovery through systematic fuzzing is a required step in any application assessment. Hidden endpoints frequently implement security controls that are inconsistently applied compared to the rest of the application, making them high-value targets once identified.

**4. Inconsistency Is the Vulnerability:**
Neither the registration flow nor the email update flow are individually broken in isolation. Registration requires confirmation — that is correct. The admin panel checks the email domain — that is a reasonable intent. The vulnerability is the gap between them: the email update does not enforce the same domain restrictions that the admin panel relies upon. Security controls that are applied inconsistently across related functions are a class of business logic vulnerability that code review alone often misses — only functional testing of the complete user journey reveals the inconsistency.

**5. Post-Registration Account Modification Functions Are High-Priority Test Targets:**
Profile update functions, email change, username change, and account settings pages are among the most commonly overlooked attack surfaces in web application assessments. They sit behind authentication and appear low-risk — but they directly control the attributes that access control decisions are based on. Every attribute that feeds into an access control check should be tested for whether it can be manipulated post-registration to elevate privileges.

## References

1. PortSwigger Web Security Academy - Business Logic Vulnerabilities
2. PortSwigger Web Security Academy - Inconsistent Security Controls
3. OWASP Top 10 (2021) - A01: Broken Access Control
4. OWASP Top 10 (2021) - A04: Insecure Design
5. CWE-284 - Improper Access Control
6. CWE-840 - Business Logic Errors
7. CWE-620 - Unverified Password Change
8. OWASP Testing Guide - Testing for Business Logic (OTG-BUSLOGIC)
9. OWASP Access Control Cheat Sheet

---

## Legal Notice

**Copyright © 2026 Gurpreet Singh**
Licensed under CC BY-NC-ND 4.0

**Repository:** https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs

**Disclaimer:** This documentation is for authorized security testing and educational purposes only. All techniques were performed in a controlled laboratory environment with explicit permission. Unauthorized privilege escalation, admin panel access, or user account manipulation against live systems without explicit written authorization is illegal under applicable laws worldwide.
