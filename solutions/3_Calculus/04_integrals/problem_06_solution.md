# Problem 6. When Does a Logarithm Appear from an Integral?

## Problem

Compute

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2x/(x² + 5) dx</div>

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

> **Why this problem:** it teaches how to recognize the structure derivative of the denominator over the denominator.

---

## Solution

### 1. Choose the substitution

The denominator is x² + 5, and its derivative is 2x, which is exactly the numerator. Set

<div align="center" style="font-size:1.12em; margin:16px 0;">u = x² + 5,     du = 2x dx</div>

### 2. Integrate

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2x/(x² + 5) dx = ∫ 1/u du = ln|u| + C</div>

Since x² + 5 is always positive, the absolute value can be removed:

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = ln(x² + 5) + C</div>

### 3. Verify 

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = 2x/(x² + 5)</div>

The logarithm appears because the substituted integral has the form ∫ 1/u du.

