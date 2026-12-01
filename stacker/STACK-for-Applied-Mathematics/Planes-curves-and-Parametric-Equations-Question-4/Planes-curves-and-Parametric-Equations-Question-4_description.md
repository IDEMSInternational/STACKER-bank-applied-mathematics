GOAL: The student writes the tangent line to the parabola a·y = b·x^2 at a given point, using the derivative as slope.
DESCRIPTION: The student is given the curve aa·y = bb·x^2 and a point P(pt_x, pt_y), and types the tangent line as an equation in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `aa` and `bb` nonzero integers from -5 to 5; `pt_x` and `pt_y` integers from -5 to 5, drawn independently of each other and of the curve.
ANSWER TESTS: The expected line is y = m·(x - pt_x) + pt_y expanded, with m = 2·(bb/aa)·pt_x; any algebraically equivalent equation is accepted.
FEEDBACK: A wrong answer gets 0, a reminder of y - y1 = a(x - x1) with the slope taken at x = pt_x, and the expected line. The worked solution differentiates y = (bb/aa)x^2, evaluates at pt_x, and builds the line through P. Penalty 0.1.
KEYWORDS: implicit to explicit y = f(x); derivative as slope; point-slope form of a line, tangent line, slope, derivative, parabola, point-slope form, equation of a line

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
