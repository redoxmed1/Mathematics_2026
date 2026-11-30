# Problem 8. The Second Derivative

## Problem

For **f(x) = x⁴ − 4x²**, find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

---

## Solution

### 1. First derivative and critical points

f′(x) = 4x³ − 8x

**f′(x) = 4x(x² − 2)**.

The critical numbers are **x = −√2, 0, √2**.

The derivative signs show:
- Increasing on (−√2, 0) and (√2, ∞).
- Decreasing on (−∞, −√2) and (0, √2).

Therefore:
- At x = −√2, there is a local minimum.
- At x = 0, there is a local maximum.
- At x = √2, there is a local minimum.

Function values:

f(−√2) = 4 − 8 = −4.

f(0) = 0.

f(√2) = 4 − 8 = −4.

### 2. Second derivative and curvature

f″(x) = 12x² − 8.

Set f″(x) = 0:

12x² − 8 = 0

x² = 2/3

x = ±√(2/3).

- If |x| > √(2/3), then f″(x) > 0: the graph is convex (concave upward).
- If |x| < √(2/3), then f″(x) < 0: the graph is concave downward.

Thus:
- Convex on (−∞, −√(2/3)) and (√(2/3), ∞).
- Concave downward on (−√(2/3), √(2/3)).

### 3. Inflection points

The second derivative changes sign at both x-values. Their y-coordinate is:

For x² = 2/3, x⁴ = 4/9.

f(x) = 4/9 − 4(2/3) = 4/9 − 8/3 = −20/9.

Inflection points:

**(−√(2/3), −20/9)** and **(√(2/3), −20/9)**.

### 4. Graph

![Graph for Problem 8](images/problem_08_graph.png)

### Final result   

- Local minima: **(−√2, −4)** and **(√2, −4)**
- Local maximum: **(0, 0)**
- Convex: **(−∞, −√(2/3))** and **(√(2/3), ∞)**
- Concave downward: **(−√(2/3), √(2/3))**
- Inflection points: **(±√(2/3), −20/9)**
