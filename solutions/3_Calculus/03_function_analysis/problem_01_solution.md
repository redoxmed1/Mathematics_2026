# Problem 1. A Cubic Polynomial

## Problem

Analyze the monotonicity and extrema of

**f(x) = x³ − 3x² + 2**

Sketch the graph based on the results and mark the critical points.

---

## Solution

### 1. Domain

A polynomial is defined for every real number. Therefore, the domain is **(−∞, ∞)**.

### 2. First derivative and critical points

Differentiate:

**f′(x) = 3x² − 6x = 3x(x − 2)**

Set the derivative equal to zero:

3x(x − 2) = 0

The critical numbers are **x = 0** and **x = 2**.

### 3. Sign of the derivative

- If x < 0, both x and x − 2 are negative, so f′(x) is positive.
- If 0 < x < 2, the factors have opposite signs, so f′(x) is negative.
- If x > 2, both factors are positive, so f′(x) is positive.

Therefore, the function is increasing on **(−∞, 0)** and **(2, ∞)**, and decreasing on **(0, 2)**.

### 4. Local extrema

At x = 0, the derivative changes from positive to negative. Thus there is a local maximum:

f(0) = 2

Maximum point: **(0, 2)**.

At x = 2, the derivative changes from negative to positive. Thus there is a local minimum:

f(2) = 8 − 12 + 2 = −2

Minimum point: **(2, −2)**.

### 5. Graph

![Graph for Problem 1](problem_01_graph.png)

The graph rises to (0, 2), falls to (2, −2), and then rises again.

### Final result 

- Increasing: **(−∞, 0)** and **(2, ∞)**
- Decreasing: **(0, 2)**
- Local maximum: **(0, 2)**
- Local minimum: **(2, −2)**