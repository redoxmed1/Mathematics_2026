# Problem 14. A Piecewise-Defined Function

## Problem

Let

<div align="center" style="margin:14px 0;">
<table style="border-collapse:collapse; margin:auto;">
<tr><td rowspan="2" style="padding-right:10px;">f(x) =</td><td style="border-bottom:1px solid; padding:3px 12px;">x + 1,</td><td style="padding-left:10px;">−1 ≤ x &lt; 1,</td></tr>
<tr><td style="padding:3px 12px;">2,</td><td style="padding-left:10px;">1 ≤ x ≤ 3.</td></tr>
</table>
</div>

Sketch the graph, decide where to split the integral, compute ∫ from −1 to 3 of f(x) dx, and verify the result geometrically.

> **Why this problem:** it requires understanding the definition of the function before carrying out the calculation.

---

## Solution

### 1. Understand and sketch the function

The function has two pieces:

- From x = −1 up to but not including x = 1, the graph is the line y = x + 1.
- From x = 1 through x = 3, the graph is the horizontal line y = 2.

At x = 1, the first expression approaches 2 and the second expression equals 2, so the graph joins at (1, 2).

![Graph of the piecewise-defined function](images/problem_14_piecewise_graph.png)

### 2. Split the integral at the point where the formula changes

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₋₁³ f(x) dx = ∫₋₁¹ (x + 1) dx + ∫₁³ 2 dx</div>

### 3. Evaluate the first part

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₋₁¹ (x + 1) dx = [<span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x²</span><span style="display:block; padding:0.06em 0.18em 0;">2</span></span> + x]₋₁¹</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">= (1/2 + 1) − (1/2 − 1) = 2</div>

### 4. Evaluate the second part

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₁³ 2 dx = [2x]₁³ = 6 − 2 = 4</div>

### 5. Add the results

<div align="center" style="font-size:1.12em; margin:16px 0;">∫₋₁³ f(x) dx = 2 + 4 = 6</div>

### 6. Verify geometrically

The first region is a triangle with base 2 and height 2, so its area is <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">(1)</span><span style="display:block; padding:0.06em 0.18em 0;">(2)</span></span> × 2 × 2 = 2. The second region is a rectangle with width 2 and height 2, so its area is 2 × 2 = 4. Their total area is 2 + 4 = 6, agreeing with the integral.

