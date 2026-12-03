# Problem 4. Area Between Curves

## Problem

Find the area of the region bounded by the graphs

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>y = x     and     y = x²</strong></div>

First find the intersection points and justify which function is greater on the relevant interval.

---

## Solution

### 1. Find the intersection points

At an intersection, the two functions have equal values:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x = x²</strong></div>

Rearrange and factor:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x² − x = 0     ⇒     x(x − 1) = 0</strong></div>

Therefore, the intersection points have x-coordinates

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x = 0     and     x = 1</strong></div>

The corresponding points are (0, 0) and (1, 1).

### 2. Determine which curve is above the other

For 0 < x < 1, we have x > x². Therefore, the upper curve is y = x and the lower curve is y = x².

### 3. Set up and evaluate the area

Area between two curves is the integral of the upper function minus the lower function:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A = ∫₀¹ (x − x²) dx</strong></div>

An antiderivative is x²/2 − x³/3. Hence,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A = [x²/2 − x³/3]₀¹</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A = 1/2 − 1/3 = 1/6</strong></div>

### Final result 

The bounded area is **1/6 square unit**. The order of subtraction is essential: the upper curve must be placed first.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
