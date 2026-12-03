# Problem 8. Choosing the Factors in Integration by Parts

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ x cos x dx</div>

Before calculating, justify why it is convenient to differentiate x and integrate cos x, rather than the other way around.

> **Why this problem:** it teaches that integration by parts requires a deliberate choice of factors.

---

## Solution

### 1. Choose u and dv

Choose u = x and dv = cos x dx. Then du = dx and v = sin x.

This is convenient because differentiating x simplifies it to 1, while cos x has the simple antiderivative sin x. Reversing these roles would require integrating x cos x, which is the original problem and would not simplify it.

### 2. Apply integration by parts

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ u dv = uv − ∫ v du</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">∫ x cos x dx = x sin x − ∫ sin x dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = x sin x + cos x + C</div>

### 3. Verify 

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = sin x + x cos x − sin x = x cos x</div>

The result is verified.

