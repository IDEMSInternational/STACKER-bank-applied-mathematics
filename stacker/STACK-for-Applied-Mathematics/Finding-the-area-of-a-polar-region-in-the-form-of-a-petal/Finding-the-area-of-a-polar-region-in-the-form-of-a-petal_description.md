GOAL: The student computes the area of one petal of the rose r = a·cos(aθ), integrating (1/2)r^2 between consecutive zeros of r.
DESCRIPTION: The student is given r = a·cos(aθ) and a hint to use cos 2x = 2cos^2 x - 1, and types the area of one petal into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `a` is an integer from 1 to 5. When a = 1 the curve is a single circle.
ANSWER TESTS: The key `ta` is (1/2)∫ from -π/(2a) to π/(2a) of r^2 dθ = aπ/4, in any equivalent exact form (AlgEquiv).
FEEDBACK: Five mistakes, each scoring 0 with a message: reversed limits (a negative area); r^2 differentiated instead of integrated (which gives 0); half the area; twice the area; a times the area, said to come from integrating from 0 to 2π. The worked solution shows a JSXGraph sketch of the rose, finds the zeros ±π/(2a), and integrates.
KEYWORDS: polar area as half the integral of r^2; zeros of r as petal limits; double-angle identity for cos^2, polar, rose curve, petal, area, integral, cosine

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
