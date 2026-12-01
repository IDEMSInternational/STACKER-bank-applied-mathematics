GOAL: The student finds the equation of a hyperbola opening left and right from its foci and vertices: a from the vertex gap, c from the focal gap, b from c^2 = a^2 + b^2.
DESCRIPTION: The student is given foci F1 and F2 and vertices A1 and A2, and types the hyperbola's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `coef` is an integer from 1 to 5. `focus2_x` is from -7 to 7, not 0, and focus1_x = focus2_x + 2(coef+1), so c = coef + 1. `focus1_y` is from -5 to 5. `focus2_y` is from -7 to 7, not 0 and never equal to `focus1_y`. `ver1_x` is from -5 to 5, not 0, and ver2_x = ver1_x + 2·coef, so a = coef. Both vertices sit at the mean of the foci's y-coordinates. b = sqrt(2·coef + 1).
ANSWER TESTS: The key `ta1` is the expanded equation b^2(x-h)^2 - a^2(y-k)^2 - a^2b^2 = 0, with (h, k) the midpoint of the foci. Any algebraically equivalent equation is accepted (AlgEquiv). A second node also accepts the standard form.
FEEDBACK: Swapping the centre's coordinates scores 0 with a message, and so does swapping a and b. The worked solution finds a, c, b, h and k and gives the standard and expanded equations.
KEYWORDS: hyperbola in standard form; distances between vertices and between foci; c^2 = a^2 + b^2; centre as midpoint, hyperbola, foci, vertices, conic, centre, standard form

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
