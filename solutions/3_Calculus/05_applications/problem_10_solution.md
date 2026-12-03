# Problem 10. A Cable Through Water and Land

## Problem

Point A lies on one bank of a straight river. The river is 100 m wide. Point B lies on the opposite bank, 500 m along that bank from the point directly opposite A.

A cable must run from A underwater to a point C on the opposite bank, and then along the bank to B. The cost per metre of underwater cable is twice the cost per metre of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine its domain, and find the route that minimizes the cost.

---

## Solution

### 1. Define a variable and the geometry

Let x be the distance along the opposite bank from the point directly opposite A to the cable exit point C, measured toward B.

Then:

- River width = 100 m.
- Distance along the opposite bank from the point opposite A to B = 500 m.
- Underwater cable length = √(100² + x²).
- Land cable length = 500 − x.

![River cable route geometry](problem_10_cable_diagram.png)

### 2. Determine the domain

The exit point C is on the bank between the point directly opposite A and B. Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>0 ≤ x ≤ 500</strong></div>

### 3. Build the cost function

Let c be the cost per metre of cable on land. The underwater cable costs 2c per metre.

Total cost:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>C(x) = 2c√(10000 + x²) + c(500 − x)</strong></div>

Since c is a positive constant, minimizing C(x) is equivalent to minimizing

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>g(x) = 2√(10000 + x²) + 500 − x</strong></div>

### 4. Find the critical point

Differentiate:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>g′(x) = 2x / √(10000 + x²) − 1</strong></div>

Set the derivative equal to zero:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>2x / √(10000 + x²) = 1</strong></div>

For x ≥ 0, both sides are nonnegative, so squaring is valid:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>4x² = 10000 + x²</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>3x² = 10000</strong></div> 

Thus,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x = 100/√3 ≈ 57.735 m</strong></div>

The negative root is excluded because x is a distance.

### 5. Verify that the route minimizes cost

The second derivative is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>g″(x) = 20000 / (10000 + x²)³ᐟ²</strong></div>

This is positive throughout the domain. Therefore, the critical point is a minimum. It also lies inside [0, 500].

### Final result 

The cable should emerge from the water approximately **57.7 m from the point directly opposite A, toward B**. The remaining land distance is approximately **442.3 m**. This route minimizes the total cost.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
