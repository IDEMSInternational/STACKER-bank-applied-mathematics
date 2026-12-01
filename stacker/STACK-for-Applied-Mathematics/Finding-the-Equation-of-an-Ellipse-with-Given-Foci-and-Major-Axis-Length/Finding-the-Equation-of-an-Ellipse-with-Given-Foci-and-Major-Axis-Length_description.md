GOAL: The student finds the equation of an ellipse whose foci lie one above the other, given the length of the major axis.
DESCRIPTION: The student is given foci F1 and F2 with the same x-coordinate and a major axis AA' (an even number from 2 to 20), and types the ellipse's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `focus1_x` and `focus1_y` are integers from -5 to 5, not 0. F2 has the same x and lies 2 to 10 units higher. `AA` is an even number from 2 to 20.
ANSWER TESTS: The key is (x-h)^2/a^2 + (y-k)^2/b^2 = 1, with a = AA/2, b = sqrt(a^2 + c^2) and the centre at the midpoint of the foci. Any algebraically equivalent equation is accepted (AlgEquiv).
FEEDBACK: Four mistakes, each scoring 0 with a message: h and k swapped; a and b swapped; both swapped; a minus sign instead of a plus. The worked solution sets 2a = AA' and b^2 = a^2 + c^2, with a < b.
KEYWORDS: ellipse in standard form; centre as midpoint of the foci; focal distance 2c; relation between the semi-axes and c, ellipse, foci, major axis, vertical, conic, centre, standard form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
