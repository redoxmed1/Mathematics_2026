# Problem 9. Minimizing the Material Used for a Can

## Problem

A closed cylinder has a fixed volume V.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius r.
4. Find the relation between the height h and the radius r that minimizes the amount of material used.

Interpret the relation geometrically.

---

## Solution

### 1. Write the volume constraint

For a cylinder,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V = πr²h</strong></div>

The volume V is fixed and r and h are positive.

### 2. Eliminate the height

Solve the volume constraint for h:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>h = V / (πr²)</strong></div>

### 3. Express the surface area using r

A closed cylinder has two circular ends and one curved side. Its total surface area is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>S = 2πr² + 2πrh</strong></div>

Substitute the expression for h:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>S(r) = 2πr² + 2V/r</strong></div>

The domain is r > 0.

![Closed cylinder with radius and height labelled](problem_09_cylinder_diagram.png)

### 4. Minimize the surface area 

Differentiate:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>S′(r) = 4πr − 2V/r²</strong></div>

Set the derivative equal to zero:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>4πr − 2V/r² = 0</strong></div>

Multiply by r² and rearrange:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>4πr³ = 2V     ⇒     V = 2πr³</strong></div>

Use the volume constraint V = πr²h:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>πr²h = 2πr³</strong></div>

Since r > 0, divide by πr²:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>h = 2r</strong></div>

### 5. Verify that this is a minimum

The second derivative is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>S″(r) = 4π + 4V/r³</strong></div>

For r > 0 and V > 0, S″(r) is positive. Thus, the critical point gives a minimum.

### Final result and interpretation 

The least material is used when **the height equals the diameter**, meaning **h = 2r**. The cylinder is as tall as it is wide.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
