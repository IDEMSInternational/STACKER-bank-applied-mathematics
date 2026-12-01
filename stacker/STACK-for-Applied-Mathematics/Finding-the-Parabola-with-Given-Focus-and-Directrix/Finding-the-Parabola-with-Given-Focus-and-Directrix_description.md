GOAL: The student finds the equation of a parabola from its focus and a horizontal directrix, using (x-x0)^2 = 4p(y-y0).
DESCRIPTION: The student is given a focus F(Fx, Fy) and a directrix y = d, and types the parabola's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box (`ans5`), marked by `prt5`.
RANDOMIZATION: `Focus_x` and `Focus_y` are integers from -5 to 5. The directrix is 2j - Focus_y with j from 1 to 5, so y0 = j and p = Focus_y - j.
ANSWER TESTS: The key `ta5` is the expanded form of (x-Fx)^2 - 4p(y-y0) = 0. Any algebraically equivalent equation is accepted (AlgEquiv).
FEEDBACK: Three mistakes, each scoring 0 with a message that restates the general formula: the 4 left out; the p left out; x and y swapped. The worked solution derives (x-x0)^2 = 4p(y-y0) from equal distances to the focus and the directrix, solves y0 + p = Fy and y0 - p = d, and substitutes.
KEYWORDS: parabola as the locus equidistant from focus and directrix; vertex form (x-x0)^2 = 4p(y-y0); solving two linear equations, parabola, focus, directrix, conic, vertex form, locus, equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
