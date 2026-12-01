# Problem 12. Symmetry, Sign, and Absolute Value

## Problem

Compare

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ from −2 to 2 of x dx</div>

and

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ from −2 to 2 of |x| dx</div>

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

> **Why this problem:** it teaches how to use symmetry and geometry before applying a computational procedure.

---

## Solution

### 1. Predict using symmetry and the sketches

The function y = x is odd: its graph has rotational symmetry about the origin. Over the symmetric interval [−2, 2], the negative and positive signed contributions cancel. Therefore, its integral should be 0.

The function y = |x| is even and is nonnegative. The two triangular regions are equal, so their areas add rather than cancel.

**Graph of y = x:**

![Graph of y = x](images/problem_12_linear_graph.png)

**Graph of y = |x|:**

![Graph of y = |x|](images/problem_12_absolute_graph.png)

### 2. Calculate the first integral

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₋₂² x dx = [<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>]₋₂² = 2 − 2 = 0</div>

### 3. Calculate the second integral

Since |x| = −x for x < 0 and |x| = x for x ≥ 0,

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₋₂² |x| dx = ∫₋₂⁰ (−x) dx + ∫₀² x dx</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">= [−<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>]₋₂⁰ + [<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span>]₀² = 2 + 2 = 4</div>

### 4. Explain the difference

The integral of x is 0 because the equal areas above and below the x-axis cancel as signed contributions. The integral of |x| is 4 because absolute value reflects the negative part above the x-axis, making both triangular areas positive. The sketch predicts the result, while the calculations verify it.

