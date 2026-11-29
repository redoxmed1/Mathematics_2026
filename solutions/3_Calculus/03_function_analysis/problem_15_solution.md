# Problem 15 – Find the Error in the Monotonicity Analysis

## Problem

For the function

**f(x) = x³ − 3x**

the derivative was correctly computed as

**f′(x) = 3(x − 1)(x + 1).**

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on (−∞, −1) ∪ (1, ∞), increasing on (−1, 1), has a local minimum at x = −1, and a local maximum at x = 1.

Answer all parts:

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for f′(x).
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

---

# Solution

## 1. Identify the error in the student's reasoning

The derivative is

**f′(x) = 3(x − 1)(x + 1).**

Its zeros are found by setting each factor equal to zero:

- x − 1 = 0, so x = 1.
- x + 1 = 0, so x = −1.

These two critical numbers divide the real number line into three intervals:

- (−∞, −1)
- (−1, 1)
- (1, ∞)

However, finding the zeros only tells us where the derivative is zero. It does not, by itself, tell us whether the derivative is positive or negative on each interval. We must determine the sign of the derivative by examining its factors or by testing a point in each interval.

The student's error is that the signs were reversed. Since the constant factor 3 is positive, the sign of f′(x) is determined by the product (x − 1)(x + 1):

- For x < −1, both factors are negative, so their product is positive.
- For −1 < x < 1, one factor is negative and the other is positive, so their product is negative.
- For x > 1, both factors are positive, so their product is positive.

Therefore, the derivative is positive outside the two zeros and negative between them. The student's sign chart is incorrect.

## 2. Correct sign chart for the derivative

The derivative is

**f′(x) = 3(x − 1)(x + 1).**

| Interval or point | Sign of x − 1 | Sign of x + 1 | Sign of f′(x) |
|---|---:|---:|---:|
| x < −1 | − | − | + |
| x = −1 | − | 0 | 0 |
| −1 < x < 1 | − | + | − |
| x = 1 | 0 | + | 0 |
| x > 1 | + | + | + |

The correct sign pattern is:

**Positive → Zero → Negative → Zero → Positive**

## 3. Correct intervals of monotonicity and extrema

The first derivative tells us how the function behaves:

- If f′(x) > 0, the function is increasing.
- If f′(x) < 0, the function is decreasing.

Using the sign chart:

### Increasing interval before x = −1

For every x in (−∞, −1), the derivative is positive.

Therefore, f is increasing on:

**(−∞, −1)**

At x = −1, the derivative changes from positive to negative. This means the function changes from increasing to decreasing, so x = −1 is a local maximum.

Calculate its function value:

f(−1) = (−1)³ − 3(−1)

f(−1) = −1 + 3 = 2

The local maximum point is:

**(−1, 2)**

### Decreasing interval between the critical numbers

For every x in (−1, 1), the derivative is negative.

Therefore, f is decreasing on:

**(−1, 1)**

At x = 1, the derivative changes from negative to positive. This means the function changes from decreasing to increasing, so x = 1 is a local minimum.

Calculate its function value:

f(1) = 1³ − 3(1)

f(1) = 1 − 3 = −2

The local minimum point is:

**(1, −2)**

### Increasing interval after x = 1

For every x in (1, ∞), the derivative is positive.

Therefore, f is increasing on:

**(1, ∞)**

### Monotonicity and extrema summary

| Interval or point | Derivative behavior | Function behavior |
|---|---|---|
| (−∞, −1) | Positive | Increasing |
| x = −1 | Changes from + to − | Local maximum: (−1, 2) |
| (−1, 1) | Negative | Decreasing |
| x = 1 | Changes from − to + | Local minimum: (1, −2) |
| (1, ∞) | Positive | Increasing |

## 4. Verify the signs using test points

We now choose one simple test point from each interval and substitute it into the derivative.

The derivative is:

**f′(x) = 3(x − 1)(x + 1)**

### Interval 1: (−∞, −1)

Choose x = −2.

f′(−2) = 3(−2 − 1)(−2 + 1)

f′(−2) = 3(−3)(−1)

f′(−2) = 9 > 0

The derivative is positive, so the function is increasing on (−∞, −1).

### Interval 2: (−1, 1)

Choose x = 0.

f′(0) = 3(0 − 1)(0 + 1)

f′(0) = 3(−1)(1)

f′(0) = −3 < 0

The derivative is negative, so the function is decreasing on (−1, 1).

### Interval 3: (1, ∞)

Choose x = 2.

f′(2) = 3(2 − 1)(2 + 1)

f′(2) = 3(1)(3)

f′(2) = 9 > 0

The derivative is positive, so the function is increasing on (1, ∞).

The three test points confirm the signs obtained from the factors of the derivative.

## Graphical verification

![Graph of the cubic function showing its local maximum and minimum](problem_15_cubic_graph.png)

The graph agrees with the derivative analysis:

- The function rises until it reaches the local maximum at (−1, 2).
- It then falls until it reaches the local minimum at (1, −2).
- After that, it rises again.

The graph is a visual check of the result. The derivative sign analysis provides the mathematical justification.

## Final Answer

The student's conclusion is incorrect because the signs of the derivative were reversed.

The correct derivative sign pattern is:

**Positive → Zero → Negative → Zero → Positive**

Therefore:

- **Increasing:** (−∞, −1) and (1, ∞)
- **Decreasing:** (−1, 1)
- **Local maximum:** (−1, 2)
- **Local minimum:** (1, −2)

The test points x = −2, x = 0, and x = 2 confirm the derivative signs on the three intervals. The graph is consistent with these conclusions.
