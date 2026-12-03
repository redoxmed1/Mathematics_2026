# Problem 13. An Integral Depending on the Upper Limit

## Problem

Let

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = ∫ from 0 to x of (t² + 1) dt</div>

Determine F(x), compute F′(x), and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

> **Why this problem:** it connects differentiation and integration through the idea of accumulation.

---

## Solution

### 1. Determine F(x) 

Treat t as the integration variable and x as the upper limit. An antiderivative of t² + 1 is t³/3 + t.

<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = [t³/3 + t]₀ˣ</div>
<div align="center" style="font-size:1.12em; margin:16px 0;">F(x) = <span style="display:inline-block; vertical-align:middle; text-align:center; white-space:nowrap; line-height:1.1;"><span style="display:block; padding:0 0.18em 0.06em; border-bottom:1px solid currentColor;">x³</span><span style="display:block; padding:0.06em 0.18em 0;">3</span></span> + x</div>

### 2. Differentiate F(x)

<div align="center" style="font-size:1.12em; margin:16px 0;">F′(x) = x² + 1</div>

### 3. Compare with the integrand

The integrand is t² + 1. After replacing the dummy variable t by x, it is x² + 1, exactly the derivative F′(x).

### 4. Interpret the result

F(x) represents the accumulated signed area under the curve y = t² + 1 from 0 to x. If the upper limit increases by a small amount, the added area is approximately a thin rectangle. Its width is the small change in x, and its height is approximately x² + 1. Therefore, the rate at which the accumulated area changes is the current height of the integrand.

