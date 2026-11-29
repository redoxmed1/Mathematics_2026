# Exercise 1 – Recognizing Curves from Canonical Form

## Problem

Recognize the following curves:

1. $$x^2+y^2=9$$
2. $$\frac{x^2}{16}+\frac{y^2}{9}=1$$
3. $$y^2=8x$$
4. $$\frac{x^2}{9}-\frac{y^2}{4}=1$$

For each equation, identify the type of curve, its important geometric features, and provide a sketch. Explain which parts of each equation determine the type of curve.

---

# Solution

## 1. Circle

Given: 

$$x^2+y^2=9$$

The standard equation of a circle centered at the origin is:

$$x^2+y^2=r^2$$

Comparing the equations gives:

$$r^2=9\quad\Longrightarrow\quad r=3$$

Therefore:
- Center: $C=(0,0)$
- Radius: $r=3$

**Find the x-intercepts:** Set $y=0$.

$$x^2=9\quad\Longrightarrow\quad x=\pm3$$

The x-intercepts are $(3,0)$ and $(-3,0)$.

**Find the y-intercepts:** Set $x=0$.

$$y^2=9\quad\Longrightarrow\quad y=\pm3$$

The y-intercepts are $(0,3)$ and $(0,-3)$.

### Sketch

![Circle graph](exercise_01_circle.png)
**Conclusion:** The equation represents a circle centered at the origin with radius $3$. Equal positive coefficients of $x^2$ and $y^2$ identify a circle.

---

## 2. Ellipse

Given:

$$\frac{x^2}{16}+\frac{y^2}{9}=1$$

The standard equation of an ellipse centered at the origin is:

$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$$

Comparing gives:

$$a^2=16\quad\Longrightarrow\quad a=4$$

$$b^2=9\quad\Longrightarrow\quad b=3$$

Therefore:
- Center: $C=(0,0)$
- Horizontal semiaxis: $a=4$
- Vertical semiaxis: $b=3$
- Major axis: horizontal, because $a>b$

The vertices on the major axis are:

$$(-4,0)\quad\text{and}\quad(4,0)$$

The endpoints of the minor axis are:

$$(0,-3)\quad\text{and}\quad(0,3)$$

### Sketch

![Ellipse graph](exercise_01_ellipse.png)
**Conclusion:** The equation represents an ellipse centered at the origin, with semiaxes $4$ and $3$. Both squared terms are positive, but their denominators differ, so it is not a circle.

---

## 3. Parabola

Given:

$$y^2=8x$$

The standard equation of a parabola opening to the right is:

$$y^2=4px$$

Comparing gives:

$$4p=8\quad\Longrightarrow\quad p=2$$

Therefore:
- Vertex: $V=(0,0)$
- Axis of symmetry: x-axis
- Opening direction: right
- Focus: $F=(2,0)$
- Directrix: $x=-2$

The parabola opens to the right because $y^2$ is equal to a positive multiple of $x$.

### Sketch

![Parabola graph](exercise_01_parabola.png)

**Conclusion:** The equation represents a parabola with vertex at the origin, focus $(2,0)$, and directrix $x=-2$.

---

## 4. Hyperbola

Given:

$$\frac{x^2}{9}-\frac{y^2}{4}=1$$

The standard equation of a horizontal hyperbola centered at the origin is:

$$\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$$

Comparing gives:

$$a^2=9\quad\Longrightarrow\quad a=3$$

$$b^2=4\quad\Longrightarrow\quad b=2$$

Therefore:
- Center: $C=(0,0)$
- $a=3$
- $b=2$
- The branches open to the left and right.

The vertices are:

$$(-3,0)\quad\text{and}\quad(3,0)$$

For a horizontal hyperbola, the asymptotes are:

$$y=\pm\frac{b}{a}x$$

Substitute $a=3$ and $b=2$:

$$\boxed{y=\frac{2}{3}x\quad\text{and}\quad y=-\frac{2}{3}x}$$

The branches approach these lines as they extend farther from the center, but they do not intersect them.

### Sketch

![Hyperbola graph](exercise_01_hyperbola.png)
**Conclusion:** The equation represents a horizontal hyperbola centered at the origin, with vertices $(\pm3,0)$ and asymptotes $y=\pm\frac{2}{3}x$.

---

## Final Summary

| Equation | Curve | Center / Vertex | Main features |
|---|---|---|---|
| $x^2+y^2=9$ | Circle | $(0,0)$ | Radius $3$ |
| $\frac{x^2}{16}+\frac{y^2}{9}=1$ | Ellipse | $(0,0)$ | Semiaxes $4$ and $3$ |
| $y^2=8x$ | Parabola | $(0,0)$ | Opens right; focus $(2,0)$ |
| $\frac{x^2}{9}-\frac{y^2}{4}=1$ | Hyperbola | $(0,0)$ | Vertices $(\pm3,0)$; asymptotes $y=\pm\frac{2}{3}x$ |

## How to Recognize Each Curve

- **Circle:** both squared variables have equal positive coefficients.
- **Ellipse:** both squared variables have positive coefficients, but the denominators are different.
- **Parabola:** only one variable is squared.
- **Hyperbola:** the squared terms have opposite signs.
