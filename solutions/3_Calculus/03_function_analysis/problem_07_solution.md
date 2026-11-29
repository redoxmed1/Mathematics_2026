# Problem 7. A Trigonometric Function

## Problem

On **[0, 2π]**, find the intervals of monotonicity and the extrema of

**f(x) = sin(x) + cos(x)**

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

---

## Solution

### 1. Derivative and critical points

Differentiate:

**f′(x) = cos(x) − sin(x)**.

Set f′(x) = 0:

cos(x) = sin(x), so tan(x) = 1.

Within [0, 2π], the critical points are:

**x = π/4** and **x = 5π/4**.

### 2. Monotonicity

- On (0, π/4), f′ is positive, so the function increases.
- On (π/4, 5π/4), f′ is negative, so the function decreases.
- On (5π/4, 2π), f′ is positive, so the function increases.

### 3. Values at critical points and endpoints

At x = 0:

f(0) = 0 + 1 = 1.

At x = π/4:

f(π/4) = √2/2 + √2/2 = √2.

At x = 5π/4:

f(5π/4) = −√2/2 − √2/2 = −√2.

At x = 2π:

f(2π) = 0 + 1 = 1.

Comparing these values, the absolute maximum on the interval is **√2 at x = π/4**, and the absolute minimum is **−√2 at x = 5π/4**.

### 4. Graph

![Graph for Problem 7](images/problem_07_graph.png)

### Final result 

- Increasing: **(0, π/4)** and **(5π/4, 2π)**
- Decreasing: **(π/4, 5π/4)**
- Absolute maximum: **√2 at x = π/4**
- Absolute minimum: **−√2 at x = 5π/4**
- Endpoint values: **f(0) = f(2π) = 1**
