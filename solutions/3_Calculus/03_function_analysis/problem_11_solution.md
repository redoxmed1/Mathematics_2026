# Problem 11. A Parameter and the Number of Extrema

## Problem

For **fₐ(x) = x³ − 3ax**, depending on a, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

---

## Solution

### 1. Derivative

Differentiate with respect to x:

**fₐ′(x) = 3x² − 3a = 3(x² − a)**.

Critical points satisfy:

x² − a = 0, so x² = a.

The number and type of critical points depend on the sign of a.

### 2. Case 1: a < 0

If a is negative, x² = a has no real solution because x² cannot be negative.

Also, x² − a = x² + |a| is always positive. Therefore, fₐ′(x) > 0 for every real x.

The function is strictly increasing on the whole real line and has **no critical points and no local extrema**.

### 3. Case 2: a = 0

The function becomes f₀(x) = x³ and its derivative is 3x².

There is one critical point at x = 0. The derivative is nonnegative on both sides and does not change sign. Therefore, x = 0 is not a local maximum or minimum; it is a stationary inflection point.

There are **one critical point and no local extrema**.

### 4. Case 3: a > 0

The critical points are:

**x = −√a** and **x = √a**.

The derivative is positive when |x| > √a and negative when |x| < √a.

Thus:
- Increasing on (−∞, −√a).
- Decreasing on (−√a, √a).
- Increasing on (√a, ∞).

At x = −√a, the derivative changes from positive to negative, so there is a local maximum.

At x = √a, the derivative changes from negative to positive, so there is a local minimum.

Their values are:

fₐ(−√a) = 2a√a = 2a^(3/2).

fₐ(√a) = −2a√a = −2a^(3/2).

### 5. Why the graph structure changes

The equation for critical points is x² = a. For negative a, it has no real solutions; for zero a, it has one repeated solution; and for positive a, it has two distinct solutions. This is why the derivative sign pattern and the number of extrema change at a = 0.

### 6. Graph

The graph shows the representative case a = 1.

![Graph for Problem 11](images/problem_11_graph.png)

### Final result 

- If **a < 0**: no critical points; strictly increasing; no local extrema.
- If **a = 0**: one critical point at 0; stationary inflection; no local extrema.
- If **a > 0**: two critical points; local maximum at **(−√a, 2a^(3/2))** and local minimum at **(√a, −2a^(3/2))**.
