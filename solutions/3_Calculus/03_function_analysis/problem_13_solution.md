# Problem 13. A Logarithm and an Asymptote

## Problem

Perform a complete analysis of

**f(x) = ln(x) / x**, where **x > 0**.

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

---

## Solution

### 1. Domain

The logarithm requires x > 0, and the denominator is nonzero there. The domain is **(0, ∞)**.

### 2. Zero and sign

The function is zero when ln(x) = 0, which gives x = 1.

- For 0 < x < 1, ln(x) is negative, so f(x) < 0.
- For x > 1, ln(x) is positive, so f(x) > 0.

### 3. Limits and asymptotes

As x approaches zero from the right, ln(x)/x approaches negative infinity. Therefore, **x = 0** is a vertical asymptote.

As x approaches positive infinity, ln(x)/x approaches zero. Therefore, **y = 0** is a horizontal asymptote on the right.

### 4. First derivative and maximum

Using the quotient rule:

f′(x) = [1 − ln(x)] / x².

The denominator is positive for x > 0. The derivative is zero when:

1 − ln(x) = 0, so ln(x) = 1 and **x = e**.

- For 0 < x < e, f′(x) > 0.
- For x > e, f′(x) < 0.

Thus the function increases on (0, e), decreases on (e, ∞), and has a global maximum at:

**(e, 1/e)**.

### 5. Information needed for a correct sketch

A reliable sketch should show the domain, the zero at x = 1, the vertical asymptote x = 0, the horizontal asymptote y = 0, the increasing and decreasing intervals, and the maximum at (e, 1/e).

### 6. Graph

![Graph for Problem 13](images/problem_13_graph.png)

### Final result 

- Domain: **(0, ∞)**
- Zero: **x = 1**
- Vertical asymptote: **x = 0**
- Horizontal asymptote: **y = 0**
- Increasing: **(0, e)**
- Decreasing: **(e, ∞)**
- Global maximum: **(e, 1/e)**
