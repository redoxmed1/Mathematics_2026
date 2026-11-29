# Problem 4. A Function with Two Vertical Asymptotes

## Problem

Analyze **f(x) = 1 / (x² − 1)**.

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

---

## Solution

### 1. Domain

The denominator must not be zero:

x² − 1 = 0, so x = −1 or x = 1.

Domain: **(−∞, −1) ∪ (−1, 1) ∪ (1, ∞)**.

### 2. Sign of the function

Factor the denominator:

f(x) = 1 / [(x − 1)(x + 1)].

- For x < −1, both factors are negative; their product is positive. Thus f(x) > 0.
- For −1 < x < 1, the factors have opposite signs. Thus f(x) < 0.
- For x > 1, both factors are positive. Thus f(x) > 0.

The function has no zeros because its numerator is always 1.

### 3. Asymptotes

At x = −1 and x = 1, the denominator approaches zero while the numerator remains 1. Therefore, the vertical asymptotes are **x = −1** and **x = 1**.

As x approaches positive or negative infinity, the denominator grows without bound, so f(x) approaches zero. The horizontal asymptote is **y = 0**.

### 4. Monotonicity

Differentiate:

**f′(x) = −2x / (x² − 1)²**

The denominator is positive on the domain. The sign of f′ is therefore opposite to the sign of x.

- On (−∞, −1), x is negative, so f′ is positive: increasing.
- On (−1, 0), x is negative, so f′ is positive: increasing.
- On (0, 1), x is positive, so f′ is negative: decreasing.
- On (1, ∞), x is positive, so f′ is negative: decreasing.

At x = 0, f′(0) = 0 and f(0) = −1. The derivative changes from positive to negative, so **(0, −1)** is a local maximum.

### 5. Why analyze each interval separately?

The function is undefined at −1 and 1. It is not continuous across those points, so an interval of monotonicity cannot pass through either vertical asymptote. We must analyze each connected part of the domain separately.

### 6. Graph

![Graph for Problem 4](images/problem_04_graph.png)

### Final result 

- Domain: **(−∞, −1) ∪ (−1, 1) ∪ (1, ∞)**
- Vertical asymptotes: **x = −1**, **x = 1**
- Horizontal asymptote: **y = 0**
- Sign: positive outside (−1, 1), negative inside.
- Increasing on (−∞, −1) and (−1, 0).
- Decreasing on (0, 1) and (1, ∞).
- Local maximum: **(0, −1)**.
