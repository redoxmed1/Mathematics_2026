# Problem 14. Reconstructing Information from the Derivative

## Problem

It is known that

**f′(x) = (x − 1)(x + 2)**.

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

**g(x) = x³/3 + x²/2 − 2x**

verify that g′(x) = (x − 1)(x + 2), and compare the specific graph with the earlier qualitative sketch.

---

## Solution

### 1. Analyze the sign of the given derivative

The derivative is zero at:

x − 1 = 0, giving x = 1;

x + 2 = 0, giving x = −2.

These values divide the real line into three intervals.

- If x < −2, both factors are negative, so f′(x) is positive.
- If −2 < x < 1, the factors have opposite signs, so f′(x) is negative.
- If x > 1, both factors are positive, so f′(x) is positive.

### 2. Monotonicity and extrema

The function is:
- Increasing on (−∞, −2).
- Decreasing on (−2, 1).
- Increasing on (1, ∞).

At x = −2, the derivative changes from positive to negative, so there is a local maximum.

At x = 1, the derivative changes from negative to positive, so there is a local minimum.

The derivative alone does not determine the actual y-coordinates of these extrema, because adding a constant to a function does not change its derivative.

### 3. Verify the derivative of g

Given:

g(x) = x³/3 + x²/2 − 2x.

Differentiate each term:

g′(x) = x² + x − 2.

Factor:

**g′(x) = (x − 1)(x + 2)**.

This matches the given derivative.

### 4. Find the specific extrema of g

At x = −2:

g(−2) = −8/3 + 2 + 4 = 10/3.

So the local maximum is **(−2, 10/3)**.

At x = 1:

g(1) = 1/3 + 1/2 − 2 = −7/6.

So the local minimum is **(1, −7/6)**.

### 5. Compare the qualitative and specific graphs

The qualitative analysis determines the same increasing and decreasing intervals and the x-coordinates of the extrema. The specific formula for g supplies the y-coordinates.

Any function whose derivative is (x − 1)(x + 2) differs from g by an additive constant. Such a constant shifts the graph vertically but does not change its monotonicity or the x-coordinates of its extrema.

### 6. Graph

![Graph for Problem 14](images/problem_14_graph.png)

### Final result 

- Increasing: **(−∞, −2)** and **(1, ∞)**
- Decreasing: **(−2, 1)**
- Local maximum occurs at x = −2.
- Local minimum occurs at x = 1.
- For g, the extrema are **(−2, 10/3)** and **(1, −7/6)**.
