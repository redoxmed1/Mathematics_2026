# Problem 11. Choose the Method First

## Problem

For each integral, first write which method you choose and how you recognize it, and then compute:

1. ∫ sin(3x) dx
2. ∫ x ln x dx
3. ∫ <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x</span><span style="display:block; padding:0.06em 0.18em 0;">√(x² + 1)</span></span> dx

> **Why this problem:** it tests the choice of method based on the structure of the problem.

---

## Solution

### 1. Integral of sin(3x)

**Method: substitution.** The inner function is 3x, whose derivative is the constant 3.

Let u = 3x, so dx = du/3.

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ sin(3x) dx = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(3)</span></span>∫ sin u du = −<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(3)</span></span>cos u + C</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">Answer: −<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(3)</span></span>cos(3x) + C</div>

### 2. Integral of x ln x

**Method: integration by parts.** The product contains ln x, which becomes simpler when differentiated, and x, which is easy to integrate.

Let u = ln x and dv = x dx. Then du = 1/x dx and v = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>. The domain is x > 0.

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ x ln x dx = (<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>)ln x − ∫ (<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>)(1/x) dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">= (<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>)ln x − <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>∫ x dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">Answer: (<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>)ln x − <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">4</span></span> + C,     x > 0</div>

### 3. Integral of <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x</span><span style="display:block; padding:0.06em 0.18em 0;">√(x² + 1)</span></span>

**Method: substitution.** The expression inside the square root is x² + 1, and its derivative 2x is proportional to the numerator.

Let u = x² + 1, so du = 2x dx.

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x</span><span style="display:block; padding:0.06em 0.18em 0;">√(x² + 1)</span></span> dx = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span>∫ u⁻¹ᐟ² du</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">= <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span> · 2u¹ᐟ² + C</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">Answer: √(x² + 1) + C</div>

### Summary of method selection 

- Integral 1: substitution, because the derivative of the inner linear expression is a constant.
- Integral 2: integration by parts, because differentiating ln x simplifies the product.
- Integral 3: substitution, because the numerator is proportional to the derivative of the expression under the square root.

