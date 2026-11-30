# Problem 12. A Function with an Absolute Value

## Problem

Analyze **f(x) = |x² − 4|**.

First sketch x² − 4, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

---

## Solution

### 1. Start with the function inside the absolute value

Let h(x) = x² − 4. This is an upward-opening parabola with vertex (0, −4) and zeros at x = −2 and x = 2.

Initial sketch of the original function, before applying the absolute value:

![Initial graph of y = x² − 4](problem_12_initial_sketch.png)

### 2. Apply the absolute value 

The absolute value leaves nonnegative parts unchanged and reflects negative parts across the x-axis.

Therefore:

- If x ≤ −2 or x ≥ 2, then x² − 4 ≥ 0, so f(x) = x² − 4.
- If −2 < x < 2, then x² − 4 < 0, so f(x) = 4 − x².

Thus the piecewise expression is:

**f(x) = 4 − x²** for −2 < x < 2,

**f(x) = x² − 4** for x ≤ −2 or x ≥ 2.

### 3. Derivative on each interval

For −2 < x < 2:

f′(x) = −2x.

For x < −2 or x > 2:

f′(x) = 2x.

At x = −2 and x = 2, the derivative does not exist because the left-hand and right-hand slopes are different.

At x = −2:
- Slope from the left: 2(−2) = −4.
- Slope from the right: −2(−2) = 4.

At x = 2:
- Slope from the left: −2(2) = −4.
- Slope from the right: 2(2) = 4.

### 4. Monotonicity and extrema

- Decreasing on (−∞, −2).
- Increasing on (−2, 0).
- Decreasing on (0, 2).
- Increasing on (2, ∞).

The points **(−2, 0)** and **(2, 0)** are sharp local and absolute minima. The point **(0, 4)** is a local maximum.

### 5. Geometric explanation

At x = −2 and x = 2, the graph has sharp corners. The tangent direction changes abruptly, so there is no single derivative at either point. These are cusp-like corners created by reflecting the part of the original parabola that was below the x-axis.

### 6. Final graph after the absolute-value transformation

![Final graph for Problem 12](images/problem_12_graph.png)

### Final result

- Domain: all real numbers.
- Derivative does not exist at **x = −2** and **x = 2**.
- Absolute minima: **(−2, 0)** and **(2, 0)**.
- Local maximum: **(0, 4)**.
