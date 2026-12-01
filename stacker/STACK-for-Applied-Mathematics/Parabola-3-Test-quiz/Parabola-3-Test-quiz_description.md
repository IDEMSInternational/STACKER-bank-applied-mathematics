GOAL: The student writes the equation of the parabola with a given focus and a vertical directrix.
DESCRIPTION: Given focus F(a, b) and directrix x = d, the student enters the equation of the parabola in one algebraic box. Floats forbidden.
STRUCTURE: One part, marked by `prt5`.
RANDOMIZATION: `Focus_x`, `Focus_y` integers from -5 to 5; `directrix` = 2k - Focus_y with k from 1 to 5, so x0 = (Focus_x + d)/2 and p = (Focus_x - d)/2 can be halves, and p can be 0.
ANSWER TESTS: The expanded (y - Focus_y)^2 - 4p(x - x0) = 0, compared as an equation with AlgEquiv, so an equivalent arrangement should pass.
FEEDBACK: Three mistakes recognised, each scored 0 with a message: the 4 missing, p missing, x and y swapped. The worked solution solves x0 + p = Focus_x, x0 - p = directrix and substitutes into (y - y0)^2 = 4p(x - x0). Penalty 0.1.
KEYWORDS: parabola (y - y0)^2 = 4p(x - x0); focus (x0 + p, y0); directrix x = x0 - p; solving two linear equations, parabola, focus, directrix, vertex, conic section, equation of a parabola

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
