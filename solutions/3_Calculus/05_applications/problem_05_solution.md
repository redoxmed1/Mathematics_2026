# Problem 5. Distance from Velocity

## Problem

The velocity of a car during the first five seconds is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>v(t) = 4t + 2     metres per second</strong></div>

1. Compute the distance travelled.
2. Explain why the integral of velocity gives the change in position.
3. Explain what must be changed if the velocity also takes negative values.

---

## Solution

### 1. Determine the sign of velocity

For 0 ≤ t ≤ 5,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>v(t) = 4t + 2 ≥ 2 > 0</strong></div>

The velocity is positive throughout the interval. Therefore, the car never reverses direction during these five seconds, and distance travelled equals displacement.

### 2. Integrate the velocity

The displacement is the integral of velocity:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>Δs = ∫₀⁵ (4t + 2) dt</strong></div>

An antiderivative is 2t² + 2t. Thus,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>Δs = [2t² + 2t]₀⁵</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>Δs = (50 + 10) − 0 = 60 m</strong></div>

Since velocity is always positive, the distance travelled is also 60 m.

### 3. Explain the meaning of the integral

Velocity is the rate of change of position. Adding velocity over small time intervals gives the total change in position. In the limit, this accumulation is represented by the definite integral of velocity.

### 4. What if velocity can be negative?

If velocity changes sign, the integral of velocity still gives **displacement**, because motion in the negative direction contributes negatively.

To calculate total distance travelled, integrate the absolute value of velocity:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>Distance = ∫ₐᵇ |v(t)| dt</strong></div>

The interval should be split at any times when velocity changes sign, so that each part of the distance is counted positively.

### Final result 

The car travels **60 metres** in the first five seconds. The integral of velocity gives displacement; the integral of speed, which is the absolute value of velocity, gives total distance.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
