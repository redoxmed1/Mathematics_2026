# Problem 5. The Same Substitution in a Different Context

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ xeˣ² dx</div>

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

> **Why this problem:** it shows that the substitution mechanism is recognized by structure, not by the type of function.

---

## Solution

### 1. Compare the structure 

As in Problem 4, the integrand contains an inner expression, x², and a factor proportional to its derivative. Since the derivative of x² is 2x, choose

<div align="center" style="font-size:1.12em; margin:16px 0;">u = x²,     du = 2x dx,     x dx = du/2</div>

### 2. Substitute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ xeˣ² dx = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>∫ eᵘ du = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>eᵘ + C</div>

Returning to x gives

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>eˣ² + C</div>

### 3. Verify by differentiation

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>eˣ² · 2x = xeˣ²</div>

The result is correct. The common feature with Problem 4 is the presence of the derivative of the inner expression, up to a constant factor.

