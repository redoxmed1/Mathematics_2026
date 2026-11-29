# Problem 3. A Rational Function

## Problem

Analyze the domain, zeros, asymptotes, and monotonicity of

**f(x) = (x + 1) / (x − 2)**

Finally, sketch a graph consistent with all the information obtained.

---

## Solution

### 1. Domain

The denominator cannot equal zero:

x − 2 ≠ 0, so x ≠ 2.

Domain: **(−∞, 2) ∪ (2, ∞)**.

### 2. Zero and intercept

The function is zero when its numerator is zero:

x + 1 = 0, so x = −1.

The x-intercept is **(−1, 0)**. The y-intercept is f(0) = −1/2, so it is **(0, −1/2)**.

### 3. Vertical asymptote

As x approaches 2, the numerator approaches 3 while the denominator approaches zero. The one-sided behavior is:

- As x approaches 2 from the left, f(x) approaches −∞.
- As x approaches 2 from the right, f(x) approaches +∞.

Therefore, the vertical asymptote is **x = 2**.

### 4. Horizontal asymptote

The numerator and denominator have the same degree. The ratio of their leading coefficients is 1.

Equivalently, rewrite:

f(x) = 1 + 3 / (x − 2).

As x approaches positive or negative infinity, the fraction approaches zero. The horizontal asymptote is **y = 1**.

### 5. Monotonicity

Using the quotient rule:

f′(x) = [(x − 2) − (x + 1)] / (x − 2)²

**f′(x) = −3 / (x − 2)²**

The denominator is positive wherever the function is defined, so f′(x) is always negative.

The function is decreasing on **(−∞, 2)** and **(2, ∞)**. The intervals must be stated separately because the function is not defined at x = 2.

### 6. Graph

![Graph for Problem 3](problem_03_graph.png) 

### Final result 

- Domain: **(−∞, 2) ∪ (2, ∞)**
- Zero: **x = −1**
- Vertical asymptote: **x = 2**
- Horizontal asymptote: **y = 1**
- Decreasing on both domain intervals.
