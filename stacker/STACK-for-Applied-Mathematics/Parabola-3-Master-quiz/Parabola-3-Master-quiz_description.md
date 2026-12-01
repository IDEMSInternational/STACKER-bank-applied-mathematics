GOAL: The student builds the parabola with a given focus and vertical directrix: the general formula, the values of x0, y0 and p, then the equation.
DESCRIPTION: Given focus F(a, b) and directrix x = d, the student enters (1a) the general formula for focus (x0 + p, y0) and directrix x = x0 - p, in symbols; (1b) y0, x0 and p as numbers; (2) the equation of the parabola. Five algebraic boxes; floats forbidden.
STRUCTURE: `prt1` marks the formula, `prtA` the three values, `prt5` the final equation. Shown together; the final equation is compared with the model, not with the student's values.
RANDOMIZATION: `Focus_x`, `Focus_y` integers from -5 to 5; `directrix` = 2k - Focus_y with k from 1 to 5 (built from the focus's y-coordinate although the directrix is vertical), so x0 and p can be halves and p can be 0.
ANSWER TESTS: (1a) (y - y0)^2 = 4p(x - x0), AlgEquiv; (1b) y0 = Focus_y, x0 = (Focus_x + d)/2, p = (Focus_x - d)/2; (2) the expanded (y - Focus_y)^2 - 4p(x - x0) = 0, AlgEquiv on the equation.
FEEDBACK: `prt1` and `prt5` each recognise three mistakes (4 missing, p missing, x and y swapped), scored 0 with messages. `prtA` shows a hint for a wrong y0, the system to solve for x0, and the value of p. The worked solution solves the system and substitutes. Penalty 0.1.
KEYWORDS: parabola (y - y0)^2 = 4p(x - x0); focus (x0 + p, y0); directrix x = x0 - p; simultaneous linear equations, parabola, focus, directrix, vertex, conic section, standard form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
