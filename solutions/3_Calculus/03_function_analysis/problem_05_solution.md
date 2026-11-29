# Problem 5. An Exponential Function with a Maximum

## Problem

Analyze the monotonicity and extrema of

**f(x) = xe⁻ˣ**

Also examine the behavior as x approaches infinity and explain how the limit affects the shape of the graph on the right-hand side.

---

## Solution

### 1. Domain

The exponential function is defined for every real x, so the domain is **(−∞, ∞)**.

### 2. Derivative and critical point

Using the product rule:

f′(x) = e⁻ˣ − xe⁻ˣ

**f′(x) = e⁻ˣ(1 − x)**

Since e⁻ˣ is always positive, the derivative's sign is determined by 1 − x.

- If x < 1, f′(x) > 0.
- If x > 1, f′(x) < 0.

The only critical point is x = 1. The function increases before 1 and decreases after 1, so it has a maximum there.

f(1) = 1/e.

Maximum point: **(1, 1/e)**.

### 3. Behavior at infinity

As x approaches positive infinity:

**lim xe⁻ˣ = 0**.

For example, xe⁻ˣ = x/eˣ, and the exponential in the denominator grows faster than x. The graph therefore approaches the x-axis from above on the right. The horizontal asymptote on the right is **y = 0**.

As x approaches negative infinity, xe⁻ˣ approaches negative infinity.

### 4. Graph

![Graph for Problem 5](images/problem_05_graph.png)

The graph rises to its maximum at (1, 1/e), then decreases and approaches zero from above as x grows.

### Final result 

- Increasing: **(−∞, 1)**
- Decreasing: **(1, ∞)**
- Maximum: **(1, 1/e)**
- Limit as x approaches positive infinity: **0**
- Right-hand horizontal asymptote: **y = 0**
