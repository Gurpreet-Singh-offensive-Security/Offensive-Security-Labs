# Lab 4: Business Logic Vulnerabilities — Flawed Enforcement of Business Rules

## Executive Summary

This lab demonstrates a business logic vulnerability where the application offers two promotional discount codes — `NEWCUST5` (5% off for new customers) and `SIGNUP30` (30% off for newsletter sign-ups) — but fails to enforce that each code can only be used once per order. The only validation applied is that the same code cannot be submitted twice consecutively. By alternating between the two codes in sequence — `NEWCUST5`, `SIGNUP30`, `NEWCUST5`, `SIGNUP30` — the consecutive-duplicate check is never triggered, and both discounts are applied repeatedly with each iteration. Continuing this alternating pattern drove the cart total for the $1,337.00 leather jacket from full price down to $0.00, at which point the order was placed and confirmed at no cost. The application enforces the rule "you cannot use the same code twice in a row" rather than the intended rule "you cannot use the same code more than once," leaving unlimited stacking available to any user who discovers the two available codes and alternates between them.

## Lab Details

| Attribute              | Value |
|------------------------|-------|
| **Source**             | PortSwigger Web Security Academy |
| **Topic**              | Business Logic Vulnerabilities |
| **Difficulty**         | Apprentice |
| **Vulnerability**      | Flawed Enforcement of Business Rules — Coupon Reuse via Alternating Application |
| **Risk**               | Critical - Unlimited Discount Stacking, Arbitrary Price Reduction to Zero |
| **Completion**         | June 17, 2026 |

## Objective

Exploit a flawed coupon validation mechanism that prevents consecutive reuse of the same code but permits unlimited alternating reuse across two different codes. Apply the `NEWCUST5` and `SIGNUP30` codes in alternating sequence until the cart total for the $1,337.00 leather jacket is reduced to $0.00, then complete the purchase at no cost.

## Testing Setup

**Tools Used:**
- Burp Suite Professional (Licensed to Gurpreet Singh)
- Burp Proxy for traffic interception, HTTP history capture, and coupon application request observation

**Target:** Coupon application endpoint — consecutive-duplicate validation only, no per-session or per-order usage limit enforced per unique code

## Exploitation Walkthrough

### 1. Initial Reconnaissance

Accessed the lab environment confirming the challenge title "Flawed enforcement of business rules." Logged into the provided account and confirmed the available store credit. Burp Suite Professional was configured and actively intercepting traffic.

<img width="1920" height="982" alt="LAB4_ss1" src="https://github.com/user-attachments/assets/cf303b6e-c66e-4227-9bdb-107f8c45c45e" />

*Lab 4 Business Logic Vulnerabilities environment displaying the flawed enforcement of business rules challenge title | Account dashboard showing $100.00 available credit confirmed (right) | Burp Suite Professional licensed to Gurpreet Singh, configured and intercepting (left)*

### 2. First Promotional Code Identified — NEWCUST5

Examined the application's storefront and identified a promotional banner displayed in the top section of the page advertising a discount code for new customers.

<img width="1920" height="982" alt="LAB4_ss2" src="https://github.com/user-attachments/assets/16825226-dcb7-4398-ba35-dbd8d6988e82" />


*Application storefront displaying the promotional banner — "New customers use code NEWCUST5 at checkout" visible in the top navigation area | Burp capturing associated requests in HTTP history (left)*

**Discount Code 1:**
- **Code:** `NEWCUST5`
- **Offer:** 5% off for new customers
- **Display location:** Storefront banner — visible to all site visitors

### 3. Second Promotional Code Identified — SIGNUP30

Identified a second promotional code available through the newsletter sign-up section displayed at the bottom of the storefront. Signed up for the newsletter to obtain the code and captured the associated request in Burp.

<img width="1920" height="982" alt="LAB4_ss3" src="https://github.com/user-attachments/assets/7f8c2958-09f0-41da-bf1f-825be189d76a" />


*Newsletter sign-up section at the bottom of the storefront — "SIGNUP30" discount code displayed after sign-up (right) | Burp capturing the sign-up request in HTTP history (left) confirming the code was issued in response to the newsletter subscription action*

**Discount Code 2:**
- **Code:** `SIGNUP30`
- **Offer:** 30% off for newsletter sign-ups
- **Display location:** Bottom of storefront — revealed after newsletter sign-up

**Two Codes Available:**

| Code | Discount | Acquisition Method |
|------|----------|--------------------|
| `NEWCUST5` | 5% | Storefront banner — visible to all |
| `SIGNUP30` | 30% | Newsletter sign-up |

With two distinct codes now available, the question is whether the application tracks usage per code per session, or whether any usage restriction exists that can be bypassed by alternating between them.

### 4. Leather Jacket Added to Cart

Added the target leather jacket to the cart and navigated to the checkout page to begin coupon testing.

**Cart State:**
- Leather Jacket: quantity 1, $1,337.00
- Available credit: $100.00
- Shortfall before discounts: $1,237.00

### 5. Alternating Coupon Stacking — Price Driven to Zero

Began applying the two discount codes at checkout. The application rejected a code if it was the same as the most recently applied code — the consecutive-duplicate check. However, switching to the other code immediately reset this check and the next application was accepted.

**Coupon Application Sequence:**

The SS5 display showed each coupon applied with its discount amount visible alongside the running price. `SIGNUP30` reduced the price by $401.10 per application (30% of the current total at each step) and `NEWCUST5` reduced it by a smaller fixed-percentage amount per application. The sequence applied was: `SIGNUP30` first, then `NEWCUST5`, alternating — with `SIGNUP30` applied 4 times and `NEWCUST5` applied 3 times for a total of 7 applications to reach $0.00.

| Application Order | Code Applied | Discount Shown | Cart Total |
|-------------------|-------------|----------------|------------|
| 1 | `SIGNUP30` | -$401.10 | $935.90 |
| 2 | `NEWCUST5` | -$5.00 | $930.90 |
| 3 | `SIGNUP30` | -$401.10 | $529.80 |
| 4 | `NEWCUST5` | -$5.00 | $524.80 |
| 5 | `SIGNUP30` | -$401.10 | $123.70 |
| 6 | `NEWCUST5` | -$5.00 | $118.70 |
| 7 | `SIGNUP30` | -$401.10 | **$0.00** |

**Rejected only when:** Same code submitted twice consecutively — e.g. `SIGNUP30` immediately after `SIGNUP30`. Switching to the other code reset the check and the next application was immediately accepted.


<img width="1920" height="982" alt="LAB4_ss5" src="https://github.com/user-attachments/assets/b258f9de-c03e-4926-81c2-b41cdb1e5a8b" />

*Burp HTTP history showing alternating coupon application requests — NEWCUST5 and SIGNUP30 applied in alternating sequence (left) | Application cart showing total reduced from $1,337.00 to $0.00 through repeated alternating discount application (right)*

**Cart Total:** $0.00 — leather jacket available for purchase at no cost.

### 6. Order Placed — Leather Jacket Purchased at Zero Cost

Proceeded to checkout with the cart total at $0.00 and placed the order.

<img width="1920" height="982" alt="LAB4_ss6" src="https://github.com/user-attachments/assets/f92c9fd7-f348-4a30-abe9-3231eec16197" />

*Burp HTTP history showing the successful checkout response with `orderConfirmed=true` (left) | Application displaying "Congratulations, you solved the lab! Your order is on its way!" — leather jacket purchased at $0.00 (right)*

**Order Result:**
- **Item purchased:** Lightweight "l33t" Leather Jacket
- **Original price:** $1,337.00
- **Final price paid:** $0.00
- **Discounts applied:** 7 total applications — SIGNUP30 × 4, NEWCUST5 × 3
- **Order status:** Confirmed — dispatched

**Lab completion confirmed: "Congratulations, you solved the lab!"**

## Technical Impact

**Severity: Critical (CVSS 9.1)**

```
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H
```

**Primary Vulnerabilities:**

**CWE-840: Business Logic Errors — Incorrect Coupon Usage Constraint**
- Application enforces "cannot use same code consecutively" rather than "cannot use same code more than once"
- Consecutive-duplicate check is a correct implementation of the wrong rule
- The implemented rule does not match the intended business rule

**CWE-20: Improper Input Validation — Missing Per-Session Usage Tracking**
- No tracking of which codes have been applied to the current order
- No enforcement of maximum usage count per unique code per order
- Validation state is reset each time a different code is applied

**Complete Attack Chain:**

```
Two Promotional Codes Identified: NEWCUST5 (5%) and SIGNUP30 (30%)
        ↓
Leather Jacket ($1,337.00) Added to Cart
        ↓
NEWCUST5 Applied — Accepted — $1,269.15
        ↓
SIGNUP30 Applied — Accepted — $888.41
        ↓
NEWCUST5 Applied Again — Consecutive Check Bypassed — Accepted
        ↓
SIGNUP30 Applied Again — Consecutive Check Bypassed — Accepted
        ↓
Alternating Pattern Continued — 58 Total Applications
        ↓
Cart Total Reduced to $0.00
        ↓
Order Placed — orderConfirmed=true
        ↓
$1,337.00 Jacket Purchased at $0.00
```

**Why the Consecutive-Duplicate Check Is the Wrong Control:**

The consecutive-duplicate check (`if last_applied_code == new_code: reject`) was likely implemented to prevent the obvious abuse case of repeatedly submitting the same code in a tight loop. It correctly blocks:

```
NEWCUST5 → NEWCUST5 → NEWCUST5   (rejected at second application)
SIGNUP30 → SIGNUP30 → SIGNUP30   (rejected at second application)
```

But it fails to block:
```
NEWCUST5 → SIGNUP30 → NEWCUST5 → SIGNUP30   (all accepted — different code each time)
```

The validation only looks one step back — "what was the last code" — rather than "what codes have been used this session." This is a stateless check on a stateful problem. Coupon reuse prevention requires tracking all codes applied to the current order, not just the most recent one.

**Combined Discount Effect Per Alternating Pair:**

Each pair of `NEWCUST5` + `SIGNUP30` applications reduces the remaining total by approximately 33.5% (5% off, then 30% off the reduced price):

```
Starting total T:
After NEWCUST5 (5% off):   T × 0.95
After SIGNUP30 (30% off):  T × 0.95 × 0.70 = T × 0.665

Each full alternating pair retains 66.5% of the previous total.
After N pairs: T × 0.665^N

To reach $0.01 from $1,337.00:
0.665^N × 1337 < 0.01
N > log(0.01/1337) / log(0.665)
N > 28.8 pairs → approximately 29 full pairs (58 individual applications)
```

The mathematics confirm that 58 alternating applications are sufficient to drive $1,337.00 to zero under rounding behavior — consistent with the observed result.

**Real-World Business Impact:**

| Impact Category | Consequence |
|----------------|-------------|
| **Direct Revenue Loss** | Products purchased at $0.00 — full inventory cost absorbed by business |
| **Margin Destruction** | Any product reducible to zero through sufficient iterations |
| **Scalability** | Automatable — a script can apply codes in alternating sequence programmatically |
| **Discount Code Value** | Promotional campaigns rendered worthless — codes provide unlimited rather than bounded discount |
| **Inventory Abuse** | High-margin items targeted for zero-cost acquisition at scale |

**How a Developer Should Fix This Vulnerability:**

**Root Cause Fix — Track All Applied Codes Per Order:**

**Vulnerable Pattern:**
```python
def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    # WRONG — only checks the last applied code
    if cart.last_applied_code == code:
        return {"error": "Coupon already applied"}, 400

    discount = get_discount(code)
    cart.total = cart.total * (1 - discount)
    cart.last_applied_code = code   # Only remembers the last one
    db.cart.save(cart)
```

**Secure Pattern — Set-Based Usage Tracking:**
```python
def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    # CORRECT — track ALL codes applied to this order
    if code in cart.applied_codes:
        return {"error": "Coupon already applied to this order"}, 400

    # Validate the code exists and is currently active
    discount = db.coupons.get_active(code)
    if not discount:
        return {"error": "Invalid or expired coupon"}, 400

    # Apply discount and record code as used for this order
    cart.total = cart.total * (1 - discount.rate)
    cart.applied_codes.add(code)    # Set — duplicates automatically prevented
    db.cart.save(cart)
```

**Additional Controls:**

```python
# Optional: limit total number of coupons per order
MAX_COUPONS_PER_ORDER = 1   # Or 2 if stacking is intentionally permitted

def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    if len(cart.applied_codes) >= MAX_COUPONS_PER_ORDER:
        return {"error": "Maximum coupons per order reached"}, 400

    if code in cart.applied_codes:
        return {"error": "Coupon already applied"}, 400

    # ... rest of validation and application
```

**Defense-in-Depth Measures:**

| Control | What It Prevents |
|---------|-----------------|
| Set-based applied_codes tracking | All forms of coupon reuse within an order |
| Maximum coupons per order limit | Stacking beyond the intended number of codes |
| Minimum order total floor (e.g. $1.00) | Discount chains driving total to zero |
| Coupon expiry and single-use-globally flags | Code sharing and large-scale reuse across accounts |
| Order total anomaly alerting | Detect orders with unusually large discount percentages |
| Rate limiting on coupon application endpoint | Automated alternating code application scripts |

## Key Takeaways

**Penetration Testing Methodology Applied:**
- Both promotional codes identified through full application reconnaissance — banner code and newsletter sign-up code collected before testing either
- Consecutive reuse tested first to understand the implemented validation mechanism
- Alternating application tested immediately upon identifying that the consecutive check was the only guard
- Burp HTTP history used to observe the pattern of accepted and rejected requests across the full application sequence
- Continued the alternating pattern to zero rather than stopping at a value within available credit — demonstrating the full impact

**Critical Security Insights:**

**1. The Correct Rule Must Be Implemented, Not Just A Similar Rule:**
"Cannot use the same code twice in a row" and "cannot use the same code more than once" sound similar but are fundamentally different constraints. The first is stateless relative to order history; the second requires tracking the full set of applied codes. Implementing the first when the second is required produces a system that appears to have coupon reuse protection while providing none. Business rules must be translated precisely into technical constraints — approximations leave exploitable gaps.

**2. Coupon Validation Is a Stateful Problem Requiring Stateful Solutions:**
Each coupon application needs to be evaluated against the complete history of what has already been applied to that order. A check that only examines the immediately preceding state ("last applied code") is inherently insufficient for a constraint that spans the entire order lifetime. Any validation that needs to reason about "has this ever happened before in this context" requires storing and querying that full history.

**3. Promotional Code Discovery Is Part of Every Business Logic Assessment:**
Both codes were visible in the application — one in a banner, one through newsletter sign-up. In a real assessment, all promotional materials, sign-up flows, referral programs, and loyalty mechanisms should be enumerated to collect every available code before testing stacking behavior. The vulnerability exists at the intersection of two codes — finding only one would not reveal the bypass.

**4. Apparent Validation Is Not Actual Validation:**
The application visibly rejected consecutive duplicate codes — `SIGNUP30` after `SIGNUP30` returned an error. This rejection might give an assessor the impression that coupon reuse protection is in place. The critical next step is testing whether the restriction is implemented correctly or whether an obvious bypass exists. Any protective mechanism should be tested not just for its success case but for whether straightforward alternatives circumvent it.

**5. Automation Amplifies Flawed Business Logic:**
The 58 manual coupon applications in this lab are tedious but feasible. In a real attack against a production system, a script submitting alternating coupon codes programmatically at high speed could reduce any order to zero cost in seconds. Business logic vulnerabilities that can be automated are significantly more dangerous than those requiring sustained manual effort — the attacker cost approaches zero while the business impact remains constant per order.

## References

1. PortSwigger Web Security Academy - Business Logic Vulnerabilities
2. PortSwigger Web Security Academy - Flawed Enforcement of Business Rules
3. OWASP Top 10 (2021) - A04: Insecure Design
4. CWE-840 - Business Logic Errors
5. CWE-20 - Improper Input Validation
6. OWASP Testing Guide - Testing for Business Logic (OTG-BUSLOGIC)
7. OWASP Business Logic Vulnerability Cheat Sheet

---

## Legal Notice

**Copyright © 2026 Gurpreet Singh**
Licensed under CC BY-NC-ND 4.0

**Repository:** https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs

**Disclaimer:** This documentation is for authorized security testing and educational purposes only. All techniques were performed in a controlled laboratory environment with explicit permission. Coupon stacking, discount manipulation, or any exploitation of business logic vulnerabilities against live e-commerce systems without explicit written authorization constitutes fraud and is illegal under applicable laws worldwide.# Lab 4: Business Logic Vulnerabilities — Flawed Enforcement of Business Rules

## Executive Summary

This lab demonstrates a business logic vulnerability where the application offers two promotional discount codes — `NEWCUST5` (5% off for new customers) and `SIGNUP30` (30% off for newsletter sign-ups) — but fails to enforce that each code can only be used once per order. The only validation applied is that the same code cannot be submitted twice consecutively. By alternating between the two codes in sequence — `NEWCUST5`, `SIGNUP30`, `NEWCUST5`, `SIGNUP30` — the consecutive-duplicate check is never triggered, and both discounts are applied repeatedly with each iteration. Continuing this alternating pattern drove the cart total for the $1,337.00 leather jacket from full price down to $0.00, at which point the order was placed and confirmed at no cost. The application enforces the rule "you cannot use the same code twice in a row" rather than the intended rule "you cannot use the same code more than once," leaving unlimited stacking available to any user who discovers the two available codes and alternates between them.

## Lab Details

| Attribute              | Value |
|------------------------|-------|
| **Source**             | PortSwigger Web Security Academy |
| **Topic**              | Business Logic Vulnerabilities |
| **Difficulty**         | Apprentice |
| **Vulnerability**      | Flawed Enforcement of Business Rules — Coupon Reuse via Alternating Application |
| **Risk**               | Critical - Unlimited Discount Stacking, Arbitrary Price Reduction to Zero |
| **Completion**         | June 17, 2026 |

## Objective

Exploit a flawed coupon validation mechanism that prevents consecutive reuse of the same code but permits unlimited alternating reuse across two different codes. Apply the `NEWCUST5` and `SIGNUP30` codes in alternating sequence until the cart total for the $1,337.00 leather jacket is reduced to $0.00, then complete the purchase at no cost.

## Testing Setup

**Tools Used:**
- Burp Suite Professional (Licensed to Gurpreet Singh)
- Burp Proxy for traffic interception, HTTP history capture, and coupon application request observation

**Target:** Coupon application endpoint — consecutive-duplicate validation only, no per-session or per-order usage limit enforced per unique code

## Exploitation Walkthrough

### 1. Initial Reconnaissance

Accessed the lab environment confirming the challenge title "Flawed enforcement of business rules." Logged into the provided account and confirmed the available store credit. Burp Suite Professional was configured and actively intercepting traffic.

<img width="1920" height="983" alt="BL_LAB4_ss1" src="" />

*Lab 4 Business Logic Vulnerabilities environment displaying the flawed enforcement of business rules challenge title | Account dashboard showing $100.00 available credit confirmed (right) | Burp Suite Professional licensed to Gurpreet Singh, configured and intercepting (left)*

### 2. First Promotional Code Identified — NEWCUST5

Examined the application's storefront and identified a promotional banner displayed in the top section of the page advertising a discount code for new customers.

<img width="1920" height="983" alt="BL_LAB4_ss2" src="" />

*Application storefront displaying the promotional banner — "New customers use code NEWCUST5 at checkout" visible in the top navigation area | Burp capturing associated requests in HTTP history (left)*

**Discount Code 1:**
- **Code:** `NEWCUST5`
- **Offer:** 5% off for new customers
- **Display location:** Storefront banner — visible to all site visitors

### 3. Second Promotional Code Identified — SIGNUP30

Identified a second promotional code available through the newsletter sign-up section displayed at the bottom of the storefront. Signed up for the newsletter to obtain the code and captured the associated request in Burp.

<img width="1920" height="983" alt="BL_LAB4_ss3" src="" />

*Newsletter sign-up section at the bottom of the storefront — "SIGNUP30" discount code displayed after sign-up (right) | Burp capturing the sign-up request in HTTP history (left) confirming the code was issued in response to the newsletter subscription action*

**Discount Code 2:**
- **Code:** `SIGNUP30`
- **Offer:** 30% off for newsletter sign-ups
- **Display location:** Bottom of storefront — revealed after newsletter sign-up

**Two Codes Available:**

| Code | Discount | Acquisition Method |
|------|----------|--------------------|
| `NEWCUST5` | 5% | Storefront banner — visible to all |
| `SIGNUP30` | 30% | Newsletter sign-up |

With two distinct codes now available, the question is whether the application tracks usage per code per session, or whether any usage restriction exists that can be bypassed by alternating between them.

### 4. Leather Jacket Added to Cart

Added the target leather jacket to the cart and navigated to the checkout page to begin coupon testing.

**Cart State:**
- Leather Jacket: quantity 1, $1,337.00
- Available credit: $100.00
- Shortfall before discounts: $1,237.00

### 5. Alternating Coupon Stacking — Price Driven to Zero

Began applying the two discount codes at checkout. The application rejected a code if it was the same as the most recently applied code — the consecutive-duplicate check. However, switching to the other code immediately reset this check and the next application was accepted.

**Coupon Application Sequence:**

The SS5 display showed each coupon applied with its discount amount visible alongside the running price. `SIGNUP30` reduced the price by $401.10 per application (30% of the current total at each step) and `NEWCUST5` reduced it by a smaller fixed-percentage amount per application. The sequence applied was: `SIGNUP30` first, then `NEWCUST5`, alternating — with `SIGNUP30` applied 4 times and `NEWCUST5` applied 3 times for a total of 7 applications to reach $0.00.

| Application Order | Code Applied | Discount Shown | Cart Total |
|-------------------|-------------|----------------|------------|
| 1 | `SIGNUP30` | -$401.10 | $935.90 |
| 2 | `NEWCUST5` | -$5.00 | $930.90 |
| 3 | `SIGNUP30` | -$401.10 | $529.80 |
| 4 | `NEWCUST5` | -$5.00 | $524.80 |
| 5 | `SIGNUP30` | -$401.10 | $123.70 |
| 6 | `NEWCUST5` | -$5.00 | $118.70 |
| 7 | `SIGNUP30` | -$401.10 | **$0.00** |

**Rejected only when:** Same code submitted twice consecutively — e.g. `SIGNUP30` immediately after `SIGNUP30`. Switching to the other code reset the check and the next application was immediately accepted.

<img width="1920" height="983" alt="BL_LAB4_ss5" src="" />

*Burp HTTP history showing alternating coupon application requests — NEWCUST5 and SIGNUP30 applied in alternating sequence (left) | Application cart showing total reduced from $1,337.00 to $0.00 through repeated alternating discount application (right)*

**Cart Total:** $0.00 — leather jacket available for purchase at no cost.

### 6. Order Placed — Leather Jacket Purchased at Zero Cost

Proceeded to checkout with the cart total at $0.00 and placed the order.

<img width="1920" height="983" alt="BL_LAB4_ss6" src="" />

*Burp HTTP history showing the successful checkout response with `orderConfirmed=true` (left) | Application displaying "Congratulations, you solved the lab! Your order is on its way!" — leather jacket purchased at $0.00 (right)*

**Order Result:**
- **Item purchased:** Lightweight "l33t" Leather Jacket
- **Original price:** $1,337.00
- **Final price paid:** $0.00
- **Discounts applied:** 7 total applications — SIGNUP30 × 4, NEWCUST5 × 3
- **Order status:** Confirmed — dispatched

**Lab completion confirmed: "Congratulations, you solved the lab!"**

## Technical Impact

**Severity: Critical (CVSS 9.1)**

```
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H
```

**Primary Vulnerabilities:**

**CWE-840: Business Logic Errors — Incorrect Coupon Usage Constraint**
- Application enforces "cannot use same code consecutively" rather than "cannot use same code more than once"
- Consecutive-duplicate check is a correct implementation of the wrong rule
- The implemented rule does not match the intended business rule

**CWE-20: Improper Input Validation — Missing Per-Session Usage Tracking**
- No tracking of which codes have been applied to the current order
- No enforcement of maximum usage count per unique code per order
- Validation state is reset each time a different code is applied

**Complete Attack Chain:**

```
Two Promotional Codes Identified: NEWCUST5 (5%) and SIGNUP30 (30%)
        ↓
Leather Jacket ($1,337.00) Added to Cart
        ↓
NEWCUST5 Applied — Accepted — $1,269.15
        ↓
SIGNUP30 Applied — Accepted — $888.41
        ↓
NEWCUST5 Applied Again — Consecutive Check Bypassed — Accepted
        ↓
SIGNUP30 Applied Again — Consecutive Check Bypassed — Accepted
        ↓
Alternating Pattern Continued — 58 Total Applications
        ↓
Cart Total Reduced to $0.00
        ↓
Order Placed — orderConfirmed=true
        ↓
$1,337.00 Jacket Purchased at $0.00
```

**Why the Consecutive-Duplicate Check Is the Wrong Control:**

The consecutive-duplicate check (`if last_applied_code == new_code: reject`) was likely implemented to prevent the obvious abuse case of repeatedly submitting the same code in a tight loop. It correctly blocks:

```
NEWCUST5 → NEWCUST5 → NEWCUST5   (rejected at second application)
SIGNUP30 → SIGNUP30 → SIGNUP30   (rejected at second application)
```

But it fails to block:
```
NEWCUST5 → SIGNUP30 → NEWCUST5 → SIGNUP30   (all accepted — different code each time)
```

The validation only looks one step back — "what was the last code" — rather than "what codes have been used this session." This is a stateless check on a stateful problem. Coupon reuse prevention requires tracking all codes applied to the current order, not just the most recent one.

**Combined Discount Effect Per Alternating Pair:**

Each pair of `NEWCUST5` + `SIGNUP30` applications reduces the remaining total by approximately 33.5% (5% off, then 30% off the reduced price):

```
Starting total T:
After NEWCUST5 (5% off):   T × 0.95
After SIGNUP30 (30% off):  T × 0.95 × 0.70 = T × 0.665

Each full alternating pair retains 66.5% of the previous total.
After N pairs: T × 0.665^N

To reach $0.01 from $1,337.00:
0.665^N × 1337 < 0.01
N > log(0.01/1337) / log(0.665)
N > 28.8 pairs → approximately 29 full pairs (58 individual applications)
```

The mathematics confirm that 58 alternating applications are sufficient to drive $1,337.00 to zero under rounding behavior — consistent with the observed result.

**Real-World Business Impact:**

| Impact Category | Consequence |
|----------------|-------------|
| **Direct Revenue Loss** | Products purchased at $0.00 — full inventory cost absorbed by business |
| **Margin Destruction** | Any product reducible to zero through sufficient iterations |
| **Scalability** | Automatable — a script can apply codes in alternating sequence programmatically |
| **Discount Code Value** | Promotional campaigns rendered worthless — codes provide unlimited rather than bounded discount |
| **Inventory Abuse** | High-margin items targeted for zero-cost acquisition at scale |

**How a Developer Should Fix This Vulnerability:**

**Root Cause Fix — Track All Applied Codes Per Order:**

**Vulnerable Pattern:**
```python
def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    # WRONG — only checks the last applied code
    if cart.last_applied_code == code:
        return {"error": "Coupon already applied"}, 400

    discount = get_discount(code)
    cart.total = cart.total * (1 - discount)
    cart.last_applied_code = code   # Only remembers the last one
    db.cart.save(cart)
```

**Secure Pattern — Set-Based Usage Tracking:**
```python
def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    # CORRECT — track ALL codes applied to this order
    if code in cart.applied_codes:
        return {"error": "Coupon already applied to this order"}, 400

    # Validate the code exists and is currently active
    discount = db.coupons.get_active(code)
    if not discount:
        return {"error": "Invalid or expired coupon"}, 400

    # Apply discount and record code as used for this order
    cart.total = cart.total * (1 - discount.rate)
    cart.applied_codes.add(code)    # Set — duplicates automatically prevented
    db.cart.save(cart)
```

**Additional Controls:**

```python
# Optional: limit total number of coupons per order
MAX_COUPONS_PER_ORDER = 1   # Or 2 if stacking is intentionally permitted

def apply_coupon(session, code):
    cart = db.cart.get(session["user_id"])

    if len(cart.applied_codes) >= MAX_COUPONS_PER_ORDER:
        return {"error": "Maximum coupons per order reached"}, 400

    if code in cart.applied_codes:
        return {"error": "Coupon already applied"}, 400

    # ... rest of validation and application
```

**Defense-in-Depth Measures:**

| Control | What It Prevents |
|---------|-----------------|
| Set-based applied_codes tracking | All forms of coupon reuse within an order |
| Maximum coupons per order limit | Stacking beyond the intended number of codes |
| Minimum order total floor (e.g. $1.00) | Discount chains driving total to zero |
| Coupon expiry and single-use-globally flags | Code sharing and large-scale reuse across accounts |
| Order total anomaly alerting | Detect orders with unusually large discount percentages |
| Rate limiting on coupon application endpoint | Automated alternating code application scripts |

## Key Takeaways

**Penetration Testing Methodology Applied:**
- Both promotional codes identified through full application reconnaissance — banner code and newsletter sign-up code collected before testing either
- Consecutive reuse tested first to understand the implemented validation mechanism
- Alternating application tested immediately upon identifying that the consecutive check was the only guard
- Burp HTTP history used to observe the pattern of accepted and rejected requests across the full application sequence
- Continued the alternating pattern to zero rather than stopping at a value within available credit — demonstrating the full impact

**Critical Security Insights:**

**1. The Correct Rule Must Be Implemented, Not Just A Similar Rule:**
"Cannot use the same code twice in a row" and "cannot use the same code more than once" sound similar but are fundamentally different constraints. The first is stateless relative to order history; the second requires tracking the full set of applied codes. Implementing the first when the second is required produces a system that appears to have coupon reuse protection while providing none. Business rules must be translated precisely into technical constraints — approximations leave exploitable gaps.

**2. Coupon Validation Is a Stateful Problem Requiring Stateful Solutions:**
Each coupon application needs to be evaluated against the complete history of what has already been applied to that order. A check that only examines the immediately preceding state ("last applied code") is inherently insufficient for a constraint that spans the entire order lifetime. Any validation that needs to reason about "has this ever happened before in this context" requires storing and querying that full history.

**3. Promotional Code Discovery Is Part of Every Business Logic Assessment:**
Both codes were visible in the application — one in a banner, one through newsletter sign-up. In a real assessment, all promotional materials, sign-up flows, referral programs, and loyalty mechanisms should be enumerated to collect every available code before testing stacking behavior. The vulnerability exists at the intersection of two codes — finding only one would not reveal the bypass.

**4. Apparent Validation Is Not Actual Validation:**
The application visibly rejected consecutive duplicate codes — `SIGNUP30` after `SIGNUP30` returned an error. This rejection might give an assessor the impression that coupon reuse protection is in place. The critical next step is testing whether the restriction is implemented correctly or whether an obvious bypass exists. Any protective mechanism should be tested not just for its success case but for whether straightforward alternatives circumvent it.

**5. Automation Amplifies Flawed Business Logic:**
The 58 manual coupon applications in this lab are tedious but feasible. In a real attack against a production system, a script submitting alternating coupon codes programmatically at high speed could reduce any order to zero cost in seconds. Business logic vulnerabilities that can be automated are significantly more dangerous than those requiring sustained manual effort — the attacker cost approaches zero while the business impact remains constant per order.

## References

1. PortSwigger Web Security Academy - Business Logic Vulnerabilities
2. PortSwigger Web Security Academy - Flawed Enforcement of Business Rules
3. OWASP Top 10 (2021) - A04: Insecure Design
4. CWE-840 - Business Logic Errors
5. CWE-20 - Improper Input Validation
6. OWASP Testing Guide - Testing for Business Logic (OTG-BUSLOGIC)
7. OWASP Business Logic Vulnerability Cheat Sheet

---

## Legal Notice

**Copyright © 2026 Gurpreet Singh**
Licensed under CC BY-NC-ND 4.0

**Repository:** https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs

**Disclaimer:** This documentation is for authorized security testing and educational purposes only. All techniques were performed in a controlled laboratory environment with explicit permission. Coupon stacking, discount manipulation, or any exploitation of business logic vulnerabilities against live e-commerce systems without explicit written authorization constitutes fraud and is illegal under applicable laws worldwide.
