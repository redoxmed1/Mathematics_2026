# Problem 12. Complete Model and Computer Verification

## Problem

A museum wants to build a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built.

The remaining three sides have different construction costs:

- Each of the two sides perpendicular to the wall costs 300 PLN per metre.
- The side parallel to the wall costs 500 PLN per metre.

The total budget is 30,000 PLN.

Build a mathematical model that maximizes the area of the room. Include:

1. Definition of variables and units.
2. Mathematical model.
3. Domain resulting from the problem.
4. Derivative calculation.
5. Determination and verification of the optimum.
6. Interpretation of the result.
7. A graph of the objective function.
8. Numerical verification of several values near the optimum.

Finally, identify which part of the solution required modelling and which part was the execution of the calculation. Produce the graph and numerical checks only after completing the mathematical solution, and treat them as verification.

---

## Solution

### 1. Define the variables

Let:

- x = distance perpendicular to the wall, in metres.
- y = length of the side parallel to the wall, in metres.
- A = area of the room, in square metres.

The room has two sides of length x and one side of length y to construct.

### 2. Build the cost constraint

The two perpendicular sides cost 300 PLN per metre each. The remaining parallel side costs 500 PLN per metre.

The total construction cost is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>300x + 300x + 500y = 30000</strong></div>

Simplifying,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>600x + 500y = 30000</strong></div>

Solve for y:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>y = 60 − 1.2x</strong></div>

The area is A = xy, so

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(x) = x(60 − 1.2x)</strong></div>

Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(x) = 60x − 1.2x²</strong></div>

### 3. Determine the domain

Both dimensions must be positive:

- x > 0
- 60 − 1.2x > 0, so x < 50.

Thus, the physical domain is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>0 < x < 50</strong></div>

### 4. Differentiate and find the critical point

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A′(x) = 60 − 2.4x</strong></div>

Set the derivative equal to zero:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>60 − 2.4x = 0</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>x = 25 m</strong></div>

Find the corresponding length:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>y = 60 − 1.2(25) = 30 m</strong></div>

The area is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A(25) = 25 × 30 = 750 m²</strong></div>

### 5. Verify that the optimum is a maximum

The second derivative is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>A″(x) = −2.4 < 0</strong></div>

Therefore, the objective function is concave down and the critical point is a maximum. The area also approaches zero at the two boundary limits x = 0 and x = 50, confirming that this is the global maximum on the feasible interval.

### 6. Interpret the result

The optimal room dimensions are:

- 25 m perpendicular to the wall.
- 30 m parallel to the wall.

The three constructed sides use the entire budget:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>2(25)(300) + 30(500) = 15000 + 15000 = 30000 PLN</strong></div>

The maximum floor area is 750 m².

### 7. Graph of the objective function

The graph below shows the area as a function of x over the feasible interval. The marked point is the maximum.

![Objective function and maximum area] (problem_12_objective_graph.png)

### 8. Numerical verification near the optimum

Use A(x) = 60x − 1.2x².

| x (m) | y = 60 − 1.2x (m) | Area A(x) (m²) |
|---:|---:|---:|
| 20 | 36 | 720 |
| 24 | 31.2 | 748.8 |
| 25 | 30 | 750 |
| 26 | 28.8 | 748.8 |
| 30 | 24 | 720 |

The values increase as x approaches 25 from the left and decrease after x = 25. This agrees with the derivative analysis.

The graph and numerical table support the analytical result, but they do not replace the proof using the derivative and second derivative.

### 9. Modelling versus calculation

**Modelling:** The real-world description had to be translated into variables, a construction-cost equation, a feasible domain, and an area function. This is the part that required understanding the situation and deciding how to represent it mathematically.

**Calculation:** Once the area function was obtained, differentiation, solving A′(x) = 0, checking A″(x), and evaluating the area were standard calculus operations.

### Final result 

The room should be **25 m deep and 30 m long**. These dimensions use the full budget of 30,000 PLN and produce the maximum possible area of **750 m²**.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
