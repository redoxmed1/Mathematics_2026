# Problem 6. A Logarithmic Function

## Problem

Analyze the domain, zero, and monotonicity of

**f(x) = ln(x) − x + 1**

Explain why the analysis must begin with the domain.

---

## Solution

### 1. Domain

The natural logarithm ln(x) is defined only for x > 0. Therefore, the domain is **(0, ∞)**.

The domain must be identified first because derivative and monotonicity conclusions apply only where the function exists.

### 2. Zero

Set f(x) = 0:

ln(x) − x + 1 = 0.

At x = 1:

ln(1) − 1 + 1 = 0.

Thus x = 1 is a zero.

### 3. Derivative and monotonicity

Differentiate:

**f′(x) = 1/x − 1 = (1 − x)/x**.

On the domain x > 0, the denominator is positive.

- For 0 < x < 1, f′(x) > 0, so the function is increasing.
- For x > 1, f′(x) < 0, so the function is decreasing.

The derivative changes from positive to negative at x = 1. Thus the function has a maximum at **(1, 0)**.

### 4. Limits at the ends of the domain

As x approaches zero from the right, ln(x) approaches negative infinity, so f(x) approaches negative infinity.

As x approaches positive infinity, ln(x) − x + 1 approaches negative infinity because the linear term x grows faster than ln(x).

### 5. Graph

![Graph for Problem 6](images/problem_06_graph.png)

### Final result 

- Domain: **(0, ∞)**
- Zero: **x = 1**
- Increasing: **(0, 1)**
- Decreasing: **(1, ∞)**
- Global maximum: **(1, 0)**
