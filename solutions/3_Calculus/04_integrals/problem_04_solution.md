# Problem 4. Substitution as Reversing the Chain Rule

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2x(x² + 1)⁴ dx</div>

Before calculating, identify a candidate for the new variable u and show that its derivative appears in the integral. Finally, verify the result by differentiation.

> **Why this problem:** it teaches how to recognize substitution as reversing the chain rule.

---

## Solution

### 1. Recognize the substitution

The expression inside the fourth power is x² + 1, whose derivative is 2x. This factor is present in the integrand, so choose

<div align="center" style="font-size:1.12em; margin:16px 0;">u = x² + 1,     du = 2x dx</div>

### 2. Substitute and integrate

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2x(x² + 1)⁴ dx = ∫ u⁴ du = u⁵/5 + C</div>

Return to x:

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = (x² + 1)⁵/5 + C</div>

### 3. Verify by differentiation 

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = (1/5) · 5(x² + 1)⁴ · 2x = 2x(x² + 1)⁴</div>

This is the original integrand.

