# Problem 1. Antiderivative and Verification

## Problem

Given the function

<div align="center" style="font-size:1.12em; margin:16px 0;">f(x) = 3x² − 4x + 5</div>

find one antiderivative F(x). Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant C.

> **Why this problem:** it introduces integration as the inverse operation to differentiation.

---

## Solution

### 1. Integrate each term

Use linearity and the power rule: the antiderivative of xⁿ is xⁿ⁺¹ divided by n + 1, provided n ≠ −1.

<div align="center" style="font-size:1.12em; margin:16px 0;">∫(3x² − 4x + 5) dx = 3 · <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x³</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span> − 4 · <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span> + 5x + C</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = x³ − 2x² + 5x + C</div>

### 2. Verify by differentiation

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = 3x² − 4x + 5 = f(x)</div>

The derivative of the proposed antiderivative is exactly the original function.

### 3. Meaning of C

The derivative of any constant is zero. Therefore, adding any constant C does not change the derivative. The complete family is all functions of the form x³ − 2x² + 5x + C, where C is any real number.

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = x³ − 2x² + 5x + C</div>

