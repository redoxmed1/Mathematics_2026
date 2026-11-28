# Exercise 15 – Observation Versus Proof

## Problem

Choose one sequence and one function from this set.

- For the sequence, compute several values for increasingly large n.
- For the function, prepare a table of values with arguments approaching the limit point from the left and right.
- Sketch the behavior of both objects.
- Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that either limit exists.

For this solution, we choose the sequence from Exercise 5 and the function from Exercise 7.

**Sequence:**

$$
a_n=\left(1+\frac{1}{n}\right)^n
$$

**Function:**

$$
f(x)=\frac{x^2-4x+3}{x-3},\qquad x\ne3
$$

---

# Solution

## Part A – Sequence

### 1. Numerical observation

We calculate several terms for increasingly large values of n.

| n | aₙ |
|---:|---:|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 20 | 2.653298 |
| 50 | 2.691588 |
| 100 | 2.704814 |
| 500 | 2.715569 |
| 1000 | 2.716924 |

The values increase and appear to approach 2.71828.

### 2. Graphical observation

![Sequence approaching e](exercise_15_sequence.png)

The plotted sequence consists of discrete points because n takes only positive integer values. The connecting line is only a visual guide. The points appear to approach the horizontal level y = e, where e ≈ 2.718281828.

### 3. Analytical proof

Start with

$$
a_n=\left(1+\frac{1}{n}\right)^n.
$$

Taking natural logarithms gives

$$
\ln(a_n)=n\ln\left(1+\frac{1}{n}\right).
$$

For every t > 0, we know that

$$
\frac{t}{1+t}<\ln(1+t)<t.
$$

Set t = 1/n:

$$
\frac{1}{n+1}<\ln\left(1+\frac{1}{n}\right)<\frac{1}{n}.
$$

Multiplying by n:

$$
\frac{n}{n+1}<n\ln\left(1+\frac{1}{n}\right)<1.
$$

Both outer expressions tend to 1:

$$
\lim_{n\to\infty}\frac{n}{n+1}=1,
\qquad
\lim_{n\to\infty}1=1.
$$

By the Squeeze Theorem,

$$
\lim_{n\to\infty}n\ln\left(1+\frac{1}{n}\right)=1.
$$

Therefore,

$$
\lim_{n\to\infty}\ln(a_n)=1.
$$

By continuity of the exponential function,

$$
\boxed{\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e}.
$$

The analytical proof confirms the numerical and graphical observation.

### 4. Why finitely many values and a sketch cannot prove the sequence limit

A table checks only finitely many terms. Even if the first 1000 terms are close to e, those calculations alone say nothing certain about every term after n = 1000.

For any finite cutoff N, another sequence could agree with the chosen sequence for all n ≤ N and then alternate between 0 and 1 for n > N. It would have exactly the same displayed finite data but would not converge.

A graph has the same limitation: it displays only a finite number of points or a finite visual resolution. It cannot verify every term for all sufficiently large n.

The Squeeze Theorem overcomes this limitation because the inequality used in the proof holds for every positive integer n, not just the terms in the table.

---

## Part B – Function

We study

$$
f(x)=\frac{x^2-4x+3}{x-3},\qquad x\ne3
$$

and determine the limit as x approaches 3.

### 1. Algebraic simplification

Factor the numerator:

$$
x^2-4x+3=(x-1)(x-3).
$$

For x ≠ 3, cancel the common factor:

$$
f(x)=\frac{(x-1)(x-3)}{x-3}=x-1.
$$

The original function is undefined at x = 3, but this simplification is valid at every other point in its domain.

### 2. Numerical observation from both sides

| x approaching 3 from the left | f(x) |
|---:|---:|
| 2.9 | 1.9 |
| 2.99 | 1.99 |
| 2.999 | 1.999 |

| x approaching 3 from the right | f(x) |
|---:|---:|
| 3.1 | 2.1 |
| 3.01 | 2.01 |
| 3.001 | 2.001 |

The values from both sides appear to approach 2.

### 3. Graphical observation

![Function approaching 2 with a removable hole](exercise_15_function.png)

The graph is the line y = x − 1 with an open circle at (3, 2), because the original function is not defined at x = 3. The graph suggests that the function approaches 2 from both sides.

### 4. Analytical proof using one-sided limits

For every x ≠ 3, f(x) = x − 1.

The left-hand limit is

$$
\lim_{x\to3^-}f(x)=\lim_{x\to3^-}(x-1)=2.
$$

The right-hand limit is

$$
\lim_{x\to3^+}f(x)=\lim_{x\to3^+}(x-1)=2.
$$

Since both one-sided limits exist and are equal, the two-sided limit exists:

$$
\boxed{\lim_{x\to3}f(x)=2}.
$$

The value f(3) is undefined, but that does not prevent the limit from existing. A limit describes nearby behavior, not necessarily the value at the point.

### 5. Why finitely many values and a sketch cannot prove the function limit

The table checks only six selected inputs. It does not check every real number near 3. Infinitely many other inputs lie between the listed values.

A function can agree with every point in a finite table and still behave differently arbitrarily close to 3. To see why, let the sampled inputs be x₁, x₂, ..., xₖ, none equal to 3, and define

$$
g(x)=x-1+
\left(\prod_{i=1}^{k}(x-x_i)\right)
\sin\left(\frac{1}{x-3}\right),\qquad x\ne3.
$$

At every sampled input xᵢ, the product is zero, so g(xᵢ) = xᵢ − 1. Thus, g gives exactly the same values as f at all points in the finite table.

However, as x approaches 3, the product approaches a nonzero constant, while the sine term oscillates. Therefore, g has no limit at 3. This shows that finitely many matching values cannot establish a limit.

A sketch also cannot prove the limit because it has limited scale and resolution and may hide oscillations or other behavior in a very small neighborhood.

The algebraic simplification and the one-sided limit calculations solve this problem: they establish the behavior for all x sufficiently close to 3 from both sides, rather than only at selected points.

---

## Final Comparison

| Object | Numerical observation | Graphical observation | Analytical result |
|---|---|---|---|
| Sequence | Terms approach 2.71828 | Discrete points approach e | Limit exists and equals e |
| Function | Values approach 2 from both sides | Graph approaches the open point (3, 2) | Two-sided limit exists and equals 2 |

## Overall Conclusion

Numerical tables and sketches are useful for forming a conjecture and checking whether a result is reasonable. However, a finite table checks only selected values, and a sketch has limited visual resolution. Neither can establish behavior for every sufficiently large sequence index or every sufficiently close function input.

The analytical proof provides that guarantee. For the sequence, the Squeeze Theorem proves that the limit is e. For the function, algebraic simplification and equality of the two one-sided limits prove that the limit is 2. Thus, the observations support the results, while the proofs establish them.
