# Problem 3. A Box Made from Cardboard

## Problem

From a rectangular sheet of cardboard measuring 30 cm × 40 cm, squares of side length x are cut from the four corners. The remaining sides are folded upward to form an open box.

1. Write the volume as a function of x.
2. Determine the physically meaningful domain.
3. Find the value of x that gives the greatest volume.

---

## Solution

### 1. Build the volume function

Cutting a square of side x from each corner reduces each original side by 2x.

The dimensions of the open box are therefore:

- Height: x
- Length: 40 − 2x
- Width: 30 − 2x

The volume is the product of these three dimensions:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V(x) = x(40 − 2x)(30 − 2x)</strong></div>

Expanding,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V(x) = 4x³ − 140x² + 1200x</strong></div>

![Cardboard sheet and corner cuts](problem_03_box_diagram.png)

### 2. Determine the physical domain 

All three dimensions must be positive:

- x > 0
- 40 − 2x > 0, so x < 20
- 30 − 2x > 0, so x < 15

Combining these conditions gives

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>0 < x < 15 cm</strong></div>

### 3. Find the critical points

Differentiate:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V′(x) = 12x² − 280x + 1200</strong></div>

Set the derivative equal to zero and divide by 4:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>3x² − 70x + 300 = 0</strong></div>

Using the quadratic formula,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x = (35 ± 5√13) / 3</strong></div>

The two roots are approximately:

- x ≈ 5.657 cm
- x ≈ 17.676 cm

Only the first root lies in the physical domain 0 < x < 15.

### 4. Verify the maximum

The second derivative is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V″(x) = 24x − 280</strong></div>

At x ≈ 5.657,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V″(5.657) ≈ −144.23 < 0</strong></div>

Therefore, the volume has a local maximum at this point. Also, the volume approaches zero at both ends of the physical interval, so this interior maximum is the absolute maximum.

The maximum volume is approximately

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>V(5.657) ≈ 3033.1 cm³</strong></div>

### Final result 

Cut squares with side length **x = (35 − 5√13)/3 ≈ 5.657 cm** from each corner. This produces the greatest possible box volume, approximately **3033.1 cm³**.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
