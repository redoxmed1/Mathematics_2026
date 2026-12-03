# Problem 2. Powers, Roots, and the Domain

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ (2√x + <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">3</span><span style="display:block; padding:0.06em 0.18em 0;">x²</span></span> − x¹ᐟ³) dx</div>

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

> **Why this problem:** it reinforces the power rule and reminds the student to keep track of the domain.

---

## Solution

### 1. Determine the domain

The square root requires x ≥ 0. The denominator x² must not be zero, so x ≠ 0. The cube root is defined for every real number. Therefore, the domain of the complete integrand is

<div align="center" style="font-size:1.12em; margin:16px 0;">x > 0</div>

### 2. Rewrite using powers

<div align="center" style="font-size:1.12em; margin:16px 0;">2x¹ᐟ² + 3x⁻² − x¹ᐟ³</div>

### 3. Integrate term by term

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2x¹ᐟ² dx = 2 · <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x³ᐟ²</span><span style="display:block; padding:0.06em 0.18em 0;">3/2</span></span> = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">4</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span>x³ᐟ²</div>

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 3x⁻² dx = 3 · x⁻¹/(−1) = −3x⁻¹</div>

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ −x⁻¹ᐟ³ dx = −<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x⁴ᐟ³</span><span style="display:block; padding:0.06em 0.18em 0;">4/3</span></span> = −<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">3</span><span style="display:block; padding:0.06em 0.18em 0;">4</span></span>x⁴ᐟ³</div>

Combining the three antiderivatives gives

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">4</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span>x³ᐟ² − 3x⁻¹ − <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">3</span><span style="display:block; padding:0.06em 0.18em 0;">4</span></span>x⁴ᐟ³ + C</div>

### 4. Verify by differentiation

Differentiate each term:

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = 2x¹ᐟ² + 3x⁻² − x¹ᐟ³</div>

This is exactly the original integrand. The antiderivative is therefore correct on the domain x > 0.

---

**Conclusion:** The complete family of antiderivatives is shown in the final equation above.
