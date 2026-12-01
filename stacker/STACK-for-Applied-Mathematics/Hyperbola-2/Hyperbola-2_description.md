GOAL: Find the equation of a left-right hyperbola from its two foci and two vertices, through its centre and a, b, c with a^2 + b^2 = c^2.
DESCRIPTION: The student is given two foci and two vertices (both labelled F1 in the text) and types the equation of the hyperbola in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: coef is an integer 1 to 5; focus2_x an integer -7 to 7, not 0, and focus1_x = focus2_x + 2(coef + 1); focus1_y is an integer -5 to 5 and focus2_y an integer -7 to 7, not 0 and not focus1_y; ver1_x an integer -5 to 5, not 0, and ver2_x = ver1_x + 2 coef; both vertices at the height (focus1_y + focus2_y)/2. So c = coef + 1, a = coef and b = sqrt(2 coef + 1).
ANSWER TESTS: Any equation equivalent to the expanded form b^2(x - h)^2 - a^2(y - k)^2 - a^2 b^2 = 0, where (h, k) is the midpoint of the foci; or else equivalent to the standard form (x - h)^2/a^2 - (y - k)^2/b^2 = 1. Either scores 1.
FEEDBACK: Two recognised mistakes, each 0 with a message: the centre's coordinates swapped, and a^2 and b^2 swapped. The worked solution finds a, c, b and the centre, and writes the equation in standard and expanded form.
KEYWORDS: conic sections; hyperbola; foci and vertices; centre of a conic; relation a^2 + b^2 = c^2, hyperbola, foci, vertices, conic sections, standard form, centre, analytic geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
