GOAL: The student recovers the standard form of an ellipse from its expanded equation and finds both foci and the eccentricity.
DESCRIPTION: The student is shown an expanded ellipse equation with integer coefficients (centre (h, k), horizontal major axis). Part (a) asks for the two foci F1 and F2, each typed as a 2x1 column matrix (a hint says to use matrix([a],[b])). Part (b) asks for the eccentricity e in one algebraic box.
STRUCTURE: Two parts shown together: `prtA` marks both foci together, accepting them in either order; `prt3` marks the eccentricity. Neither depends on the other's answer.
RANDOMIZATION: `h` and `k` are integers from -5 to 5, not 0. `aa` (a^2) is 1, 3, 5 or 7; `bb` (b^2) is `aa`/2 or `aa`/3, so a > b always. The equation is multiplied by the denominator of a^2 b^2 to clear fractions.
ANSWER TESTS: Foci: (h - c, k) and (h + c, k) with c = sqrt(a^2 - b^2); `prtA` checks is(ans1 = ta1 and ans2 = ta2) or the swapped pair, a structural comparison after simplification rather than algebraic equivalence. Eccentricity: c/a by algebraic equivalence (it works out to sqrt(1/2) or sqrt(2/3)). Decimals are forbidden.
FEEDBACK: `prt3` recognises a/c (the ratio inverted) and gives 0 with a message. `prtA` gives no feedback text. A worked solution shows the equation brought back to standard form, c^2 = a^2 - b^2, the foci and e.
KEYWORDS: ellipse standard form; completing the square; c^2 = a^2 - b^2; foci at (h - c, k) and (h + c, k); eccentricity c/a, ellipse, foci, eccentricity, standard form, conic, centre

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
