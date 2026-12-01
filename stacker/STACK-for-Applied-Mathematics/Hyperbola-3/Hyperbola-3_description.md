GOAL: Rewrite an expanded equation of a left-right hyperbola in standard form and give its foci, vertices and asymptotes.
DESCRIPTION: The student is given an expanded equation such as b^2(x - h)^2 - a^2(y - k)^2 - a^2 b^2 = 0 multiplied out, and a hint to write points as column vectors matrix([a],[b]). Six boxes: the two foci and the two vertices as 2 by 1 matrices, and the two asymptotes as equations.
STRUCTURE: Three parts shown together, each pair marked by its own tree: `prtA` foci, `prtB` vertices, `prtC` asymptotes. Each pair is accepted in either order.
RANDOMIZATION: h and k are integers -5 to 5, not 0; a^2 is one of 2, 4, 6, 8 and b^2 one of 1, 3, 5, 7, so a, b and c = sqrt(a^2 + b^2) are often surds.
ANSWER TESTS: Foci (h ∓ c, k), vertices (h ± a, k), asymptotes (y - k) ∓ (b/a)(x - h) = 0 expanded. Each pair scores 1 only if both boxes are identical (Maxima's is(=), not algebraic equivalence) to the key, in either order; otherwise 0.
FEEDBACK: Right or wrong only per pair. The worked solution goes from the expanded equation to standard form and lists c, foci, vertices and asymptotes.
KEYWORDS: conic sections; standard form of a hyperbola; completing the square; c^2 = a^2 + b^2; asymptotes of a hyperbola; points written as column vectors, hyperbola, foci, focus, vertices, asymptotes, centre, standard form, completing the square, conic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
