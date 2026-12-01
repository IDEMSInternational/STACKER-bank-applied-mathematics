GOAL: The student finds an ellipse's equation from its two foci and its eccentricity, taking c from the foci, a = c/e and b from a^2 = b^2 + c^2.
DESCRIPTION: The student is given foci F1 and F2 and a rational eccentricity e, and types the ellipse's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `focus1_x` and `focus1_y` are integers from -5 to 5, not 0. F2 is F1 shifted by 2(rand(5)+1) in x and separately by 2(rand(5)+1) in y. c is half the x-gap. b is 2·sqrt(j(c+j)) with j from 1 to 3, and a = c + 2j, so e = c/a is rational.
ANSWER TESTS: The key `ta1` is the expanded equation b^2(x-h)^2 + a^2(y-k)^2 - a^2b^2 = 0, with the centre (h, k) at the midpoint of the foci. Any algebraically equivalent equation is accepted (AlgEquiv).
FEEDBACK: Four mistakes, each scoring 0 with a message: h and k swapped; a and b swapped; both swapped; a minus instead of a plus between the terms (the message recalls the standard form). The worked solution assumes the foci lie along the x-axis, works out c, a, b, h and k, and gives the standard and expanded forms.
KEYWORDS: ellipse in standard form; centre as midpoint of the foci; a^2 = b^2 + c^2; eccentricity as the ratio c over a, ellipse, foci, eccentricity, conic, centre, standard form, major axis

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
