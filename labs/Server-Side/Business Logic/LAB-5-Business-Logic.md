# Lab 5: Business Logic Vulnerabilities — Low Level Logic Flaw

## Executive Summary

This lab demonstrates exploitation of an integer overflow vulnerability in the shopping cart's price calculation logic. The application stores the cart total as a signed 32-bit integer in cents. A signed 32-bit integer has a maximum value of 2,147,483,647 — once the accumulated cart total exceeds this ceiling, the value wraps around to the most negative representable value (-2,147,483,648) and begins counting upward from there. By repeatedly adding the $1,337.00 leather jacket at the maximum permitted quantity of 99 units per request using Burp Intruder with a null payload on infinite repeat, the cart total was driven past the 32-bit ceiling, forced into deeply negative territory, and then carefully brought back to a small positive value through a combination of calculated bulk additions and precise single-unit adjustments using a second lower-cost product. The final cart total of $2.06 — containing 32,123 leather jackets and 98 units of a $12.49 product — was accepted at checkout, and the order was confirmed. This attack requires sustained automated request delivery, precise arithmetic calculation, and fine-grained manual adjustment to land the total in the target range.

## Lab Details

| Attribute              | Value |
|------------------------|-------|
| **Source**             | PortSwigger Web Security Academy |
| **Topic**              | Business Logic Vulnerabilities |
| **Difficulty**         | Practitioner |
| **Vulnerability**      | Low-Level Logic Flaw — Signed 32-Bit Integer Overflow in Cart Total Calculation |
| **Risk**               | Critical - Arbitrary Price Manipulation via Integer Overflow, Unlimited Goods at Minimal Cost |
| **Completion**         | June 17, 2026 |

## Objective

Exploit a signed 32-bit integer overflow in the cart total calculation by adding sufficient units of the $1,337.00 leather jacket to wrap the total past the 32-bit signed integer ceiling, drive it into negative territory, and then precisely adjust it back to a small positive value within the available $100.00 credit using a second lower-cost product as a fine-tuning instrument. Purchase the resulting cart at minimal cost.

## Testing Setup

**Tools Used:**
- Burp Suite Professional (Licensed to Gurpreet Singh)
- Burp Proxy for traffic interception and HTTP history analysis
- Burp Repeater for baseline testing, quantity boundary discovery, and fine-grained manual adjustment
- Burp Intruder with Null Payloads, Sniper mode, and resource pool of 1 concurrent request for controlled bulk addition
- Calculator for overflow boundary and iteration count calculations

**Target:** `quantity` parameter in the POST /cart request — accumulated cart total stored as signed 32-bit integer in cents; integer overflow at 2,147,483,647 causes value to wrap to negative and recount upward

## Exploitation Walkthrough

### 1. Initial Reconnaissance and Account Verification

Accessed the lab environment confirming the challenge title "Low level logic flaw." Logged in with provided credentials and confirmed account state. Performed full application reconnaissance with Burp Proxy active.

<img width="1920" height="982" alt="LAB5_ss1" src="https://github.com/user-attachments/assets/bb5e48b2-fbb5-4291-ad65-ab2be55cae32" />

*Lab 5 Business Logic Vulnerabilities environment — account dashboard showing username `wiener` and $100.00 available store credit (right) | Burp HTTP history showing complete reconnaissance session — product browsing, login, and account access all captured (left)*

**Account State:**
- Username: `wiener`
- Available credit: **$100.00**
- Target product: Lightweight "l33t" Leather Jacket — **$1,337.00**

### 2. Purchase Flow Mapped — Insufficient Funds Baseline

Added the leather jacket to the cart and attempted checkout to map the full purchase flow and capture all relevant requests.

<img width="1920" height="982" alt="LAB5_ss2" src="https://github.com/user-attachments/assets/8b207bb8-ab75-48b0-8fb3-15234232554e" />


*Cart page showing leather jacket at $1,337.00, quantity 1 (right) | Burp HTTP history with three key requests highlighted — POST /cart (jacket added), POST /cart/checkout (failed), GET /cart?err=INSUFFICIENT_FUNDS — documenting the complete failed purchase flow for reference (left)*

**Key Requests Captured and Highlighted:**

| Request | Purpose |
|---------|---------|
| `POST /cart` | Add item to cart — contains productId, quantity, redir parameters |
| `POST /cart/checkout` | Checkout attempt — rejected with insufficient funds |
| `GET /cart?err=INSUFFICIENT_FUNDS` | Error state — confirms credit check enforced at checkout |

**Inferred Cart Data Type:**
The jacket costs $1,337.00 — represented as 133,700 cents in the backend. The available credit is $100.00 — 10,000 cents. To exploit integer overflow, the accumulated total must exceed 2,147,483,647 cents ($21,474,836.47). This requires adding the jacket at maximum allowed quantity per request repeatedly until the ceiling is breached.

### 3. Quantity Boundary Discovery — Maximum 99 Per Request

Forwarded the POST /cart request to Repeater and tested quantity values to identify the server-side validation boundary.


<img width="1920" height="982" alt="LAB5_ss3" src="https://github.com/user-attachments/assets/6337083d-4d37-4862-8501-51e860b8dab1" />

*Quantity set to 199 in Repeater — 400 Bad Request response with "Invalid parameter: quantity" confirms the server enforces a maximum of 99 units per add-to-cart request. Values 1–99 are accepted; 100+ are rejected*

**Boundary Confirmed:**
- Valid range: `quantity=1` through `quantity=99`
- Values ≥ 100: `400 Bad Request — Invalid parameter: quantity`
- Maximum units addable per request: **99**

**Overflow Calculation:**

```
Jacket unit price:          133,700 cents ($1,337.00)
Max quantity per request:   99 units
Cents added per request:    99 × 133,700 = 13,236,300 cents

Signed 32-bit max:          2,147,483,647 cents
Requests to overflow:       ceil(2,147,483,647 / 13,236,300) = 163 requests

After 163 requests:
  163 × 13,236,300 = 2,157,516,900 cents
  2,157,516,900 - 2,147,483,648 = ~10,033,252 cents above ceiling
  Wraps to: 2,147,483,647 - 2,157,516,900 = approximately -2,137,450,396 cents
  Actual wrap value varies by exact overflow boundary
```

### 4. Intruder Configured — Null Payload Infinite Attack

Sent the POST /cart request to Burp Intruder. Cleared the cart first to start from a clean state. Configured the attack to add 99 units of the leather jacket per request continuously until manually stopped.

**Intruder Configuration:**
- **Attack type:** Sniper
- **Payload position:** appended after `quantity=99` — `quantity=99§§`
- **Payload type:** Null payloads
- **Generate:** Continue indefinitely
- **Resource pool:** New pool, maximum concurrent requests = 1

The null payload configuration submits the request exactly as written — `quantity=99` — on every iteration without modifying any parameter. Each request adds 99 units of the jacket to the cart. The resource pool of 1 concurrent request ensures requests are serialized and cart state remains predictable.


<img width="1920" height="982" alt="LAB5_ss4" src="https://github.com/user-attachments/assets/ccb10875-08b5-49af-a659-13a977012a4d" />

*Burp Intruder configured with null payload on the POST /cart request — quantity set to 99, Sniper mode, null payloads set to continue indefinitely, resource pool configured to 1 concurrent request. Cart cleared before starting. Attack launched*

### 5. Overflow Observed — Total Enters Negative Territory

Monitored the attack in Intruder and the cart total in the application simultaneously.

<img width="1920" height="982" alt="LAB5_ss5" src="https://github.com/user-attachments/assets/b1da9b6b-8fab-4a91-8a9a-ed2767beaff9" />

*Intruder attack running — multiple 302 Found responses for null payload requests visible (left) | Application cart showing quantity climbing continuously — 1,980 units at $2,647,260.00 total visible at this point, confirming each request is adding 99 units correctly (right)*

The total climbed steadily. At request 178, the total crossed the 32-bit signed integer ceiling and wrapped to a large negative value.

<img width="1920" height="982" alt="LAB5_ss6" src="https://github.com/user-attachments/assets/f2196082-4412-4901-8846-aa1b727d6d49" />


*Request 178 — integer overflow triggered | Application cart showing total of -$19,256,695.96 with 17,721 total units in cart (right). The signed 32-bit ceiling was breached and the value wrapped to negative, confirming the overflow vulnerability. Intruder attack stopped*

**Overflow Confirmed:**
- Total quantity at overflow: **17,721 units**
- Cart total after overflow: **-$19,256,695.96**
- Integer overflow in signed 32-bit cart total storage: confirmed

### 6. Overflow Landing Point Calculated

Stopped the Intruder attack. With the total at -$19,256,695.96, calculated how many more requests of quantity=99 at $1,337.00 per unit were needed to bring the total back toward a small positive value within the $100.00 credit.


<img width="1920" height="982" alt="LAB5_ss7 1" src="https://github.com/user-attachments/assets/a02f4d8d-8cdf-4a88-9814-fb4613a19486" />

*Calculator open — current negative total $19,256,695.96 divided by jacket unit price $1,337.00 to determine how many more units are needed to drive the total back toward zero (left)*

**Calculation — Units Needed to Approach Zero:**

```
Current total:          -$19,256,695.96  (-1,925,669,596 cents)
Jacket unit price:      $1,337.00        (133,700 cents)
Units needed to zero:   1,925,669,596 / 133,700 = 14,402 units approximately

Requests at quantity=99: 14,402 / 99 = 145.47 → approximately 145 requests
```

<img width="1920" height="982" alt="LAB5_ss7 2" src="https://github.com/user-attachments/assets/a6c5b6f1-bf0c-4842-89ab-151c3362b030" />


*Calculator showing 14,402 units needed, divided by 99 units per request = 145.47 requests. 145 requests selected as the safe target — stopping short of zero to allow fine-grained adjustment*

### 7. Controlled Addition — Approach Zero Safely

Reconfigured Intruder with null payloads set to generate exactly 140 requests (conservative margin below 145) and launched the second attack.

<img width="1920" height="982" alt="LAB5_ss8" src="https://github.com/user-attachments/assets/73ff2f76-c9b7-4c9a-a5cc-272a267e551b" />


*Second Intruder attack — 140 null payload requests delivered (left) | Application cart showing total at -$593,512.96 after 140 requests — negative but significantly closer to zero than the starting point of -$19,256,695.96 (right)*

**Post-140-Request State:**
- Cart total: **-$593,512.96**
- Remaining units needed: approximately $593,512.96 / $1,337.00 = 443.8 more units → approximately 4–5 more requests at quantity=99

Switched to Burp Repeater for manual fine-grained control. Sent 4 individual requests with `quantity=1` to increment precisely.

**Manual Fine-Tuning — 4 Single-Unit Requests:**

After 4 additional single-unit additions in Repeater, the cart total reached:

**Cart total: -$1,221.96**

```
Remaining gap to zero:   $1,221.96
Jacket unit price:       $1,337.00
Next request adds:       $1,337.00

One more jacket unit would produce: -$1,221.96 + $1,337.00 = +$115.04
$115.04 > $100.00 available credit — exceeds budget
```

Adding one more unit of the jacket would bring the total to +$115.04 — above the $100.00 credit limit. A different product with a lower unit price is needed to bring the total from -$1,221.96 to a value between $0.01 and $100.00 with precision.

### 8. Second Product Added for Fine-Tuning

Added a second product — "PooHead" (productId=13, unit price $12.49) — to the cart to use as a fine-tuning instrument. Each unit of this product adds $12.49 to the total, allowing more precise control over the final value than the $1,337.00 jacket.

<img width="1920" height="982" alt="LAB5_ss9 1" src="https://github.com/user-attachments/assets/a7a36f90-38ef-4a6d-947c-31309b57aa7c" />

*"Poo Head" (productId=13, $12.49) added to cart — Burp capturing the POST /cart request showing productId=13 (left) | Application cart showing updated total of -$1,209.47 after adding one unit ($12.49 added to -$1,221.96) (right)*


<img width="1920" height="982" alt="LAB5_ss9 2" src="https://github.com/user-attachments/assets/50555ef8-2d63-4ed6-b3aa-839ce50aaca5" />

<img width="1920" height="982" alt="LAB5_SS10" src="https://github.com/user-attachments/assets/06a346c1-0248-446c-81c7-4aaea394af8b" />

**Cart Total After One PooHead Unit:** -$1,209.47

**Calculation — PooHead Units Needed:**

```
Current total:          -$1,209.47
PooHead unit price:     $12.49
Units to approach zero: 1,209.47 / 12.49 = 96.8 units → 96 units safely below zero
```

Sent 90 bulk requests at `quantity=1` for productId=13, then switched to manual one-by-one addition in Repeater, checking the cart total after each addition until it turned positive within the credit limit.

### 9. Target Total Achieved — $2.06

Continued adding PooHead units one at a time in Repeater until the total crossed zero into a small positive value.

<img width="1920" height="982" alt="LAB5_ss11" src="https://github.com/user-attachments/assets/82fd1602-b691-406b-a977-b1f0cc4a4dec" />


*Final cart state — total of $2.06 achieved (right) | Repeater showing quantity=1 for productId=13 at the final adjustment stage (left) | Cart contains: leather jacket quantity 32,123 at $1,337.00 per unit; PooHead quantity 98 at $12.49 per unit; total $2.06 — within the $100.00 available credit*

**Final Cart State:**

| Product | Quantity | Unit Price | Line Total |
|---------|----------|-----------|------------|
| Leather Jacket (productId=1) | 32,123 | $1,337.00 | Overflowed |
| PooHead (productId=13) | 98 | $12.49 | $1,224.02 |
| **Cart Total (post-overflow)** | | | **$2.06** |

**Total within credit limit ($100.00) and above zero floor — order can be placed.**

### 10. Order Confirmed — Purchased at $2.06

Proceeded to checkout with the $2.06 cart total and placed the order.

<img width="1920" height="982" alt="LAB5_ss12" src="https://github.com/user-attachments/assets/5a46b2ac-0894-4f24-b694-f9a40ad1af1e" />

*Burp HTTP history showing successful checkout — `orderConfirmed=true` in the response (left) | Application displaying order confirmation "Congratulations, you solved the lab! Your order is on its way!" — 32,123 leather jackets and 98 PooHead units purchased for $2.06 (right)*

**Order Result:**
- **Leather jackets purchased:** 32,123 units at nominal $1,337.00 each
- **PooHead units:** 98 at $12.49 each
- **Amount charged:** $2.06
- **Order status:** Confirmed — dispatched

**Lab completion confirmed: "Congratulations, you solved the lab!"**

## Technical Impact

**Severity: Critical (CVSS 9.1)**

```
CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:N/I:H/A:H
```

Note: Attack Complexity is High (AC:H) compared to Labs 1–4 because the exploit requires precise arithmetic calculation, sustained automated request delivery, and careful fine-tuning to land the overflowed total in the target range. The vulnerability itself is a low-level implementation flaw rather than a business rule error.

**Primary Vulnerability:**

**CWE-190: Integer Overflow or Wraparound**
- Cart total stored as a signed 32-bit integer in cents
- No ceiling validation preventing accumulation beyond 2,147,483,647
- Signed integer overflow causes value to wrap from maximum positive to maximum negative and increment from there
- The overflowed negative total satisfies the credit check (negative < $100.00) and the zero-floor guard is not triggered

**CWE-20: Improper Input Validation — No Aggregate Quantity Limit**
- Server validates quantity per request (max 99) but does not validate total accumulated quantity across all requests
- No limit on the total number of units of any product in a cart
- No limit on the total cart value before checkout

**Complete Attack Chain:**

```
Leather Jacket Identified — $1,337.00 (133,700 cents)
        ↓
Quantity Boundary Discovered — Maximum 99 Per Request
        ↓
Overflow Calculation: ~163 Requests to Breach 32-Bit Ceiling
        ↓
Intruder Null Payload Attack — quantity=99, Continuous, 1 Thread
        ↓
Request 178 — Total Overflows to -$19,256,695.96
        ↓
Recovery Calculation: ~145 More Requests to Approach Zero
        ↓
140 Intruder Requests → -$593,512.96
        ↓
4 Manual Repeater Requests → -$1,221.96
        ↓
PooHead ($12.49) Added as Fine-Tuning Instrument
        ↓
96 PooHead Units → Total Crosses Zero to +$2.06
        ↓
$2.06 Within $100.00 Credit — Checkout Submitted
        ↓
orderConfirmed=true — 32,123 Jackets Purchased for $2.06
```

**Signed 32-Bit Integer Overflow — Technical Explanation:**

A signed 32-bit integer stores values in the range -2,147,483,648 to +2,147,483,647. When an arithmetic operation produces a value exceeding +2,147,483,647, most implementations wrap the value around rather than raising an error:

```
Maximum signed 32-bit value:   2,147,483,647
Add 1:                         2,147,483,648
Wrapped value:                 -2,147,483,648  (most negative representable value)

In this lab:
Pre-overflow total:   ~2,147,XXX,XXX cents  (just under ceiling)
Add 99 × 133,700:     +13,236,300 cents
Post-overflow total:  -(2,147,483,648 - overflow_amount)  → large negative value
```

The overflow does not cause an error visible to the user — the server accepts the arithmetic result silently and stores the wrapped negative value as the cart total. The credit check at checkout compares this negative total against the $100.00 credit: a negative value is always less than $100.00, so the check passes. The zero-floor guard from Lab 2 (`NEGATIVE_TOTAL`) is also not triggered here because the server likely only applies that guard at checkout explicitly — the per-request overflow accumulation happens during cart updates, not at the checkout validation step.

**Comparison — Business Logic Lab Series:**

| Lab | Attack Type | Technical Complexity | Automation Required | Result |
|-----|------------|---------------------|--------------------|--------------------|
| Lab 1 | Parameter tampering | Minimal | No | $1,337 → $1.00 |
| Lab 2 | Negative quantity | Low | No | $1,337 → $16.72 |
| Lab 3 | Access control bypass | Low | No | Unauthorized admin |
| Lab 4 | Coupon stacking | Low | No | $1,337 → $0.00 |
| **Lab 5** | **Integer overflow** | **High** | **Yes — Intruder** | **$1,337 → $2.06** |

Lab 5 is the only lab in this series that requires automated request delivery and arithmetic calculation — it cannot be completed manually in a reasonable time frame. The 163+ requests at quantity=99 represent 16,137+ individual jacket units added to the cart as the first phase alone.

**How a Developer Should Fix This Vulnerability:**

**Root Cause Fix 1 — Use an Appropriate Data Type:**

```python
# Vulnerable — signed 32-bit integer overflows at ~$21.4 million cart value
cart_total_cents = 0  # int32 in underlying database schema

# Secure — use 64-bit integer or arbitrary precision decimal
# SQL: BIGINT (signed 64-bit) → max ~$92 billion
# Python: Decimal type — arbitrary precision, no overflow
from decimal import Decimal

cart_total = Decimal("0.00")  # No overflow possible
```

A signed 64-bit integer (BIGINT) supports values up to 9,223,372,036,854,775,807 cents — approximately $92 billion. No realistic cart total approaches this ceiling. Alternatively, using a decimal or numeric type with fixed precision eliminates the overflow entirely.

**Root Cause Fix 2 — Enforce Maximum Cart Value:**

```python
MAX_CART_TOTAL_CENTS = 100_000_000  # $1,000,000 maximum cart value

def add_to_cart(session, product_id, quantity):
    product = db.products.get(product_id)
    cart = db.cart.get(session["user_id"])

    new_total = cart.total_cents + (product.price_cents * quantity)

    # Reject additions that would exceed the maximum cart value
    if new_total > MAX_CART_TOTAL_CENTS:
        return {"error": "Cart maximum value exceeded"}, 400

    if new_total < 0:
        return {"error": "Invalid cart state"}, 400

    cart.total_cents = new_total
    db.cart.save(cart)
```

**Root Cause Fix 3 — Enforce Maximum Aggregate Quantity:**

```python
MAX_CART_QUANTITY = 999  # Maximum total units across all items

def add_to_cart(session, product_id, quantity):
    cart = db.cart.get(session["user_id"])
    current_total_quantity = sum(item.quantity for item in cart.items)

    if current_total_quantity + quantity > MAX_CART_QUANTITY:
        return {"error": "Cart quantity limit exceeded"}, 400
```

**Defense-in-Depth Measures:**

| Control | What It Prevents |
|---------|-----------------|
| 64-bit or decimal cart total type | Integer overflow at any realistic cart value |
| Maximum cart value enforcement | Accumulation beyond business-reasonable limits |
| Maximum aggregate cart quantity | Bulk addition required for overflow |
| Cart total sign validation at each update | Negative total from overflow caught immediately |
| Rate limiting on POST /cart | Automated rapid-fire addition slowed |
| Anomalous cart monitoring | Alert on carts with thousands of units or negative totals |

## Key Takeaways

**Penetration Testing Methodology Applied:**
- Boundary testing first — identifying the maximum quantity per request (99) was the prerequisite for calculating the overflow threshold
- Arithmetic-first approach — calculating the number of requests needed before starting the attack, rather than running indefinitely and observing empirically
- Phased attack execution: bulk overflow via Intruder → controlled approach via second Intruder attack → fine manual adjustment via Repeater → precision tuning via second product
- Two-instrument technique: high-price jacket for bulk overflow mechanics, low-price second product for fine-grained final adjustment
- Calculator use documented as part of methodology — the arithmetic decisions are as important as the technical steps

**Critical Security Insights:**

**1. Integer Overflow Is a Low-Level Flaw With High-Level Business Impact:**
This is not a business rule mistake — it is a data type selection error at the implementation level. The developer who stored cart totals as a signed 32-bit integer likely never considered that a user would add tens of thousands of units to a cart. The business impact — purchasing unlimited goods at negligible cost — is identical in severity to the business rule errors in Labs 1 through 4, but the root cause is a technical implementation detail rather than a logic error.

**2. Per-Request Validation Is Not Aggregate Validation:**
The server correctly validated that no single request could add more than 99 units. This is per-request validation. The vulnerability exists at the aggregate level — there is no limit on how many such requests can be made or what total quantity accumulates. Security validation must cover both individual operations and their cumulative effect.

**3. Data Type Selection Is a Security Decision:**
Choosing `INT` versus `BIGINT` versus `DECIMAL` for a financial value is not purely a database performance decision — it determines the overflow boundary. For any field that accumulates financial value, the appropriate type is either a 64-bit integer (BIGINT) or a fixed-precision decimal. Using signed 32-bit integers for monetary values in cents is a known anti-pattern that introduces overflow risk at cart totals above approximately $21.4 million — a threshold reachable through bulk addition automation.

**4. This Attack Class Requires Combined Automated and Manual Methodology:**
Pure automation cannot land precisely on a target total because the overflow residual and the convergence rate are not perfectly predictable without observing intermediate states. Pure manual execution is impractical given the number of requests required. The correct approach — as demonstrated here — combines bulk automation for the coarse phase with manual fine-tuning for the precision phase. This combined methodology is a transferable skill applicable to any attack requiring both scale and precision.

**5. Negative Cart Totals Should Be Rejected at Every Layer:**
The application had a `NEGATIVE_TOTAL` guard at checkout in Lab 2, but it was not triggered here — suggesting the guard either was not present in this lab or did not cover the overflow scenario. Any cart update operation that produces a negative total should be rejected immediately at the cart-update layer, not only at checkout. Defense at the point of state change is more robust than defense at the point of use.

## References

1. PortSwigger Web Security Academy - Business Logic Vulnerabilities
2. PortSwigger Web Security Academy - Low-Level Logic Flaws
3. OWASP Top 10 (2021) - A04: Insecure Design
4. CWE-190 - Integer Overflow or Wraparound
5. CWE-20 - Improper Input Validation
6. CWE-682 - Incorrect Calculation
7. OWASP Testing Guide - Testing for Business Logic (OTG-BUSLOGIC)
8. OWASP Numeric Data Type Security Reference

---

## Legal Notice

**Copyright © 2026 Gurpreet Singh**
Licensed under CC BY-NC-ND 4.0

**Repository:** https://github.com/Gurpreet-Singh-offensive-Security/Offensive-Security-Labs

**Disclaimer:** This documentation is for authorized security testing and educational purposes only. All techniques were performed in a controlled laboratory environment with explicit permission. Integer overflow exploitation, automated cart manipulation, or any form of price fraud against live e-commerce systems without explicit written authorization constitutes fraud and is illegal under applicable laws worldwide.
