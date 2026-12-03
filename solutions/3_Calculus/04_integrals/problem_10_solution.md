# Problem 10. Definite Integral and Checking the Result

## Problem

Before carrying out the exact calculation, estimate the possible range of values of

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ from 0 to 2 of (x² + 1) dx</div>

using 1 ≤ x² + 1 ≤ 5 on [0, 2]. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

> **Why this problem:** it teaches how to predict the possible range of a result and check the calculation.

---

## Solution

### 1. Estimate the range first

On the interval [0, 2], the problem gives

<div align="center" style="font-size:1.12em; margin:16px 0;">1 ≤ x² + 1 ≤ 5</div>

Integrating all three parts over an interval of length 2 gives

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₀² 1 dx ≤ ∫₀² (x² + 1) dx ≤ ∫₀² 5 dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">2 ≤ ∫₀² (x² + 1) dx ≤ 10</div>

So the exact answer must lie between 2 and 10.

### 2. Compute the integral exactly

An antiderivative is <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x³</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span> + x. Therefore,

<div align="center" style="font-size:1.12em; margin:16px 0;">[<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x³</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span> + x]₀² = (8/3 + 2) − 0 = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">14</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span></div>

### 3. Compare with the estimate

<div align="center" style="font-size:1.12em; margin:16px 0;"><span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">14</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span> ≈ 4.667,     and     2 ≤ 4.667 ≤ 10</div>

The exact result is inside the estimated range, so it passes the check.

### 4. What errors can the estimate detect? 

The bounds can reveal a major arithmetic or integration error that produces a result outside [2, 10], such as a wrong sign or an incorrect power. A result inside the interval is not automatically correct; the estimate is a consistency check, not a proof of the exact value.

