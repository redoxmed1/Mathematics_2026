# Problem 9. An Oblique Asymptote

## Problem

Analyze the asymptotes of

**f(x) = (x² + 1) / (x − 1)**

Perform polynomial division and explain why the remainder term vanishes for large absolute values of x.

---

## Solution

### 1. Domain and vertical asymptote

The denominator is zero at x = 1, so the domain is **(−∞, 1) ∪ (1, ∞)**.

At x = 1, the numerator approaches 2 while the denominator approaches zero. Therefore, **x = 1** is a vertical asymptote.

### 2. Polynomial division

Divide x² + 1 by x − 1.

The quotient is x + 1 and the remainder is 2. Thus:

**f(x) = x + 1 + 2/(x − 1)**.

### 3. Oblique asymptote

As x approaches positive or negative infinity:

2/(x − 1) approaches 0.

Therefore, the difference between f(x) and x + 1 approaches zero:

f(x) − (x + 1) = 2/(x − 1) → 0.

The oblique asymptote is **y = x + 1**.

### 4. Why the remainder term vanishes

The remainder term is 2/(x − 1). Its numerator is constant, while the absolute value of the denominator grows without bound as the absolute value of x grows. Hence the fraction tends to zero.

### 5. Graph

![Graph for Problem 9](images/problem_09_graph.png)

### Final result 

- Domain: **(−∞, 1) ∪ (1, ∞)**
- Vertical asymptote: **x = 1**
- Oblique asymptote: **y = x + 1**
