# Problem 10. Complete Function Analysis

## Problem

Perform a complete analysis of

**f(x) = x / (x² + 1)**

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

---

## Solution

### 1. Domain and symmetry

Since x² + 1 is always positive, the domain is **(−∞, ∞)**.

f(−x) = −x/(x² + 1) = −f(x). Therefore, the function is odd and symmetric about the origin.

### 2. Zero and intercept

The numerator is zero at x = 0. The only zero is **(0, 0)**.

### 3. Limits and asymptote

As x approaches positive or negative infinity, x/(x² + 1) approaches zero.

The horizontal asymptote is **y = 0**.

### 4. First derivative and monotonicity

Using the quotient rule:

f′(x) = [(x² + 1) − 2x²] / (x² + 1)²

**f′(x) = (1 − x²)/(x² + 1)²**.

The denominator is always positive. The numerator is positive for −1 < x < 1 and negative for x < −1 or x > 1.

Therefore:
- Decreasing on (−∞, −1).
- Increasing on (−1, 1).
- Decreasing on (1, ∞).

At x = −1, there is a minimum:

f(−1) = −1/2.

At x = 1, there is a maximum:

f(1) = 1/2.

### 5. Second derivative and convexity

Differentiate f′:

**f″(x) = 2x(x² − 3)/(x² + 1)³**.

The denominator is always positive. The possible changes in sign occur at x = −√3, 0, √3.

Sign analysis gives:
- Concave downward on (−∞, −√3).
- Convex on (−√3, 0).
- Concave downward on (0, √3).
- Convex on (√3, ∞).

Here, convex means f″ is positive; concave downward means f″ is negative.

Inflection points:
- At x = −√3, f(x) = −√3/4.
- At x = 0, f(x) = 0.
- At x = √3, f(x) = √3/4.

### 6. Graph

![Graph for Problem 10](images/problem_10_graph.png)

### Final result 

- Domain: all real numbers.
- Odd function; origin symmetry.
- Zero: x = 0.
- Horizontal asymptote: y = 0.
- Minimum: (−1, −1/2).
- Maximum: (1, 1/2).
- Decreasing on (−∞, −1) and (1, ∞); increasing on (−1, 1).
- Inflection points: **(−√3, −√3/4)**, **(0, 0)**, **(√3, √3/4)**.
