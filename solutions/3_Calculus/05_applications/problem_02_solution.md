# Problem 2. Maximum Area of a Rectangle

## Problem

A rectangle has perimeter 40 units.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found is actually a maximum.

---

## Solution

### 1. Build the area function

Let one side have length x and the other side have length y. The perimeter condition is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>2x + 2y = 40</strong></div>

Divide by 2 and solve for y:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x + y = 20     ⇒     y = 20 − x</strong></div>

The area is A = xy. Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(x) = x(20 − x) = 20x − x²</strong></div>

### 2. Determine the domain

Both side lengths must be positive:

- x > 0
- 20 − x > 0, which means x < 20.

Thus, the physical domain is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>0 < x < 20</strong></div>

### 3. Find the critical point

Differentiate the area function:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A′(x) = 20 − 2x</strong></div>

Set the derivative equal to zero:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>20 − 2x = 0     ⇒     x = 10</strong></div>

The other side is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>y = 20 − 10 = 10</strong></div>

The corresponding area is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(10) = 10 × 10 = 100 square units</strong></div>

### 4. Verify that it is a maximum

The second derivative is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A″(x) = −2 < 0</strong></div>

Since the second derivative is negative, the area function is concave down. Therefore, its critical point is a maximum.

### Final result 

The rectangle with the greatest area is a square with dimensions **10 units × 10 units**. Its maximum area is **100 square units**.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
