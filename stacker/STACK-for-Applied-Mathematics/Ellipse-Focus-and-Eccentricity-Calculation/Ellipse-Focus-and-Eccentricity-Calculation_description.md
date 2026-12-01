GOAL: The student puts an expanded ellipse equation back into standard form and finds both foci and the eccentricity.
DESCRIPTION: The student sees an expanded equation of an ellipse with centre (h, k) and a horizontal major axis. a) The student enters the two foci, each in a 2x1 matrix input, in either order. b) The student types the eccentricity e. The values involve square roots.
STRUCTURE: Two parts shown together. `prtA` marks both foci together, accepting either order; `prt3` marks the eccentricity.
RANDOMIZATION: `h` and `k` are nonzero integers -5..5. a^2 = `aa` is 1, 3, 5 or 7 and b^2 = a^2/2 or a^2/3, so c^2 = a^2/2 or 2a^2/3 and e is sqrt(1/2) or sqrt(2/3).
ANSWER TESTS: The foci (h - c, k) and (h + c, k) are checked by exact equality with `ta1` and `ta2` (or swapped), not by algebraic equivalence. The eccentricity is compared with c/a by algebraic equivalence.
FEEDBACK: An eccentricity of a/c (the formula reversed) scores 0 with a message saying so. Otherwise 1 or 0. Penalty 0.1. The worked solution rewrites the equation in standard form, computes c from c^2 = a^2 - b^2 and gives the foci and e.
KEYWORDS: ellipse in standard form; completing the square; foci from c^2=a^2-b^2; eccentricity c/a; surds, ellipse, foci, eccentricity, conic sections, standard form, centre, analytic geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
