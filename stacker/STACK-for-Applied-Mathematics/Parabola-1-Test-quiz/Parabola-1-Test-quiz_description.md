GOAL: The student finds the equation of a parabola from its focus and a horizontal directrix.
DESCRIPTION: Given focus F(a, b) and directrix y = d, the student enters the equation of the parabola in one algebraic box, as an equation in x and y. Floats forbidden.
STRUCTURE: One part, marked by `prt5`.
RANDOMIZATION: `Focus_x`, `Focus_y` integers from -5 to 5; `directrix` = 2k - Focus_y with k from 1 to 5, so the vertex height y0 = k and p = Focus_y - k can be positive, negative or 0.
ANSWER TESTS: The expanded equation (x - Focus_x)^2 - 4p(y - y0) = 0, compared as an equation with AlgEquiv, so an equivalent unexpanded arrangement should also pass.
FEEDBACK: Three mistakes recognised, each scored 0 with a message: the 4 missing in 4p, the p missing, and x and y swapped. The worked solution solves y0 + p = Focus_y, y0 - p = directrix and substitutes into (x - x0)^2 = 4p(y - y0). Penalty 0.1.
KEYWORDS: parabola as a locus; focus and directrix; vertex form (x - x0)^2 = 4p(y - y0); solving two linear equations, parabola, focus, directrix, vertex, conic section, equation of a parabola

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
