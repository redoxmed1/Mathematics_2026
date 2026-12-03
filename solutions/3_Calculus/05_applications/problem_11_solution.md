# Problem 11. Volume of a Solid of Revolution

## Problem

The region under the graph

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>y = √x,     0 ≤ x ≤ 4</strong></div>

is rotated about the x-axis.

1. Construct the integral for the volume using the disk method.
2. Compute the volume.
3. Explain the origin of the factor πy² in the integral.

---

## Solution

### 1. Construct the disk-method integral

At each x, rotating the vertical segment from the x-axis to y = √x produces a circular disk. Its radius is y = √x.

The area of a disk is π times the square of its radius:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(x) = πy² = π(√x)² = πx</strong></div>

The volume is the accumulation of these cross-sectional areas from x = 0 to x = 4:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V = π∫₀⁴ (√x)² dx = π∫₀⁴ x dx</strong></div>

![Region rotated about the x-axis] (problem_11_revolution_region.png)

### 2. Compute the volume

An antiderivative of x is x²/2:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V = π[x²/2]₀⁴</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V = π(16/2) = 8π</strong></div>

Numerically,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V ≈ 25.133 cubic units</strong></div>

### 3. Explain the factor πy²

A cross-section perpendicular to the x-axis is a disk. Its radius is the distance from the x-axis to the curve, which is y. The area of this disk is πy². Integrating these disk areas along the x-axis adds the volume of all the thin disks.

### Final result 

The volume of the solid is **8π cubic units**, approximately **25.133 cubic units**.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
