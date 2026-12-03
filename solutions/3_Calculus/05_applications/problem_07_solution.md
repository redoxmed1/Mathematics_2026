# Problem 7. Exponential Growth

## Problem

Assume that a population is described by

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>N(t) = N₀eᵏᵗ,     k > 0</strong></div>

1. Verify by differentiation that the model satisfies N′(t) = kN(t).
2. Find the population doubling time.
3. Explain why the doubling time does not depend on N₀.

---

## Solution

### 1. Verify the growth equation

Differentiate N(t) using the chain rule:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>N′(t) = N₀ · k eᵏᵗ</strong></div>

Rearranging,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>N′(t) = k(N₀eᵏᵗ) = kN(t)</strong></div>

The model satisfies the given differential relation.

### 2. Find the doubling time

Let T be the time required for the population to double. Then

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>N(T) = 2N₀</strong></div>

Substitute the model:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>N₀eᵏᵀ = 2N₀</strong></div>

For a positive initial population, divide by N₀:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>eᵏᵀ = 2</strong></div>

Take the natural logarithm:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>kT = ln 2</strong></div>

Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>T = ln 2 / k</strong></div>

### 3. Explain the independence from N₀

The initial population N₀ cancels when the doubling condition is applied. The doubling time depends only on the growth constant k, not on the initial population.

### Final result 

The doubling time is **T = ln 2 / k**. A larger value of k gives a shorter doubling time.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
