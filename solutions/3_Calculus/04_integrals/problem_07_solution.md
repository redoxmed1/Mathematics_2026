# Problem 7. Integration by Parts as Reversing the Product Rule

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ xeˣ dx</div>

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

> **Why this problem:** it connects a new technique with the familiar product rule.

---

## Solution

### 1. Start from the product rule

For differentiable functions u and v,

<div align="center" style="font-size:1.12em; margin:16px 0;">(uv)′ = u′v + uv′</div>

Rearranging and integrating gives the integration-by-parts formula:

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ u dv = uv − ∫ v du</div>

### 2. Choose the factors

Let u = x and dv = eˣ dx. Then du = dx and v = eˣ. This choice is convenient because differentiating x gives 1, while eˣ is straightforward to integrate.

### 3. Apply the formula

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ xeˣ dx = xeˣ − ∫ eˣ dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = xeˣ − eˣ + C = eˣ(x − 1) + C</div>

### 4. Verify 

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = eˣ(x − 1) + eˣ = xeˣ</div>

The derivative is the original integrand.

