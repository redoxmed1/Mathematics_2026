# Problem 1. Motion — From Position to Velocity

## Problem

The position of a point is described by

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>s(t) = t³ − 6t² + 9t + 2,     t ≥ 0</strong></div>

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine the intervals on which the point moves in the positive direction of the axis and the intervals on which it moves in the negative direction.

---

## Solution

### 1. Find velocity and acceleration

Velocity is the derivative of position:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>v(t) = s′(t) = 3t² − 12t + 9</strong></div>

Factor the expression:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>v(t) = 3(t − 1)(t − 3)</strong></div>

Acceleration is the derivative of velocity:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>a(t) = v′(t) = 6t − 12</strong></div>

### 2. Find when the point stops

The point is instantaneously at rest when its velocity is zero:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>3(t − 1)(t − 3) = 0</strong></div>

Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>t = 1 s     or     t = 3 s</strong></div>

Both times belong to the allowed domain t ≥ 0.

### 3. Determine the direction of motion

The sign of v(t) determines the direction of motion.

- For 0 ≤ t < 1, both factors (t − 1) and (t − 3) are negative. Their product is positive, so v(t) > 0.
- For 1 < t < 3, the first factor is positive and the second is negative. Thus v(t) < 0.
- For t > 3, both factors are positive, so v(t) > 0.

At t = 1 and t = 3, the velocity is zero.

### Final result 

- **Velocity:** v(t) = 3t² − 12t + 9.
- **Acceleration:** a(t) = 6t − 12.
- **The point stops:** at t = 1 s and t = 3 s.
- **Positive direction:** 0 ≤ t < 1 and t > 3.
- **Negative direction:** 1 < t < 3.

The direction is determined by the sign of velocity, not by the sign of the position.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
