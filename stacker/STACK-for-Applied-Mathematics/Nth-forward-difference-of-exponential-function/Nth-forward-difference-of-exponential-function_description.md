GOAL: The student computes the second and third forward differences of an exponential function and generalises to the n-th.
DESCRIPTION: Given f(x) = e^(ax+b), the student enters (a) the second forward difference, (b) the third, and (c) the n-th forward difference, each an algebraic expression in x, h (and n). Floats forbidden.
STRUCTURE: Three parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`); none is marked from another.
RANDOMIZATION: `a` is a nonzero integer from -5 to 5; `b` is an integer from -5 to 5 (may be 0).
ANSWER TESTS: (e^(ah) - 1)^2 * f(x), (e^(ah) - 1)^3 * f(x) and (e^(ah) - 1)^n * f(x), any equivalent form (AlgEquiv).
FEEDBACK: No mistakes recognised; each part gives 1 or 0. The worked solution recalls the difference f(x+h) - f(x), factors out e^(ah) - 1, and repeats to reach the n-th difference. Penalty 0.1.
KEYWORDS: forward difference operator; finite differences; laws of exponents; spotting a pattern, forward difference, finite differences, delta operator, exponential function, numerical analysis, nth difference

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
