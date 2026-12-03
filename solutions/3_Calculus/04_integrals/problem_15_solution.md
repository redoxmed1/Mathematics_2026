# Problem 15. Recovering a Function from Its Derivative and a Condition

## Problem

The function F satisfies

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = 2xeˣ²</div>

and

<div align="center" style="font-size:1.12em; margin:16px 0;">F(0) = 3</div>

1. Recognize the method needed to find the function F.
2. Determine the entire family of functions with the given derivative.
3. Use the condition F(0) = 3 to determine the correct constant.
4. Verify the final result by differentiation and substitution of x = 0.

> **Why this problem:** it combines recognition of substitution, the meaning of the constant of integration, and an initial condition in one problem.

---

## Solution

### 1. Recognize the method

The derivative is 2x multiplied by e raised to x². The factor 2x is the derivative of the exponent x², so substitution reverses the chain rule.

### 2. Find the entire family

Let u = x², so du = 2x dx.

<div align="center" style="font-size:1.12em; margin:16px 0;">∫ 2xeˣ² dx = ∫ eᵘ du = eᵘ + C</div>

Returning to x,

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = eˣ² + C</div>

### 3. Apply the condition F(0) = 3

<div align="center" style="font-size:1.12em; margin:16px 0;">3 = e⁰ + C = 1 + C</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">C = 2</div>

Therefore, the required function is

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = eˣ² + 2</div>

### 4. Verify the result 

Differentiate:

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = eˣ² · 2x = 2xeˣ²</div>

This matches the given derivative. Now substitute x = 0:

<div align="center" style="font-size:1.12em; margin:16px 0;">F(0) = e⁰ + 2 = 1 + 2 = 3</div>

Both conditions are satisfied.

