GOAL: The student approximates a polynomial's derivative at a point by forward differences with steps h and 2h, then combines them by the question's extrapolation formula.
DESCRIPTION: The student estimates f'(x0) for f(x) = c1 x^p + c2 x^q - c3 x + c4 at x0 = c1 "using the forward difference method with extrapolation to the limit" with a given h. One algebraic box, which takes a number. The text states no precision and gives no formula.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `c1` is 2 to 7 (also the point), `c2` is 2 to 11, `c3` is 1 to 4, and `c4` is 1 to 8, with h = `c4`/10. `pwr1` is 2 to 5 and `pwr2` is 1 to 3.
ANSWER TESTS: Node 0 tests algebraic equivalence with the exact value `ta`, a fraction. If that fails, the exact derivative gets 0.7. If that fails, a decimal-places test to 2 places gives 1.
FEEDBACK: The exact derivative gets 0.7 with a message. A 2-decimal answer gets a "well done" message. Penalty 0.1. The worked solution computes D(h), D(2h) and (2h·D(h) - D(2h))/(2h - 1), printed as a full-length decimal.
KEYWORDS: forward difference quotient, step size, Richardson-style extrapolation, evaluating polynomials, decimal approximation, forward difference, numerical differentiation, extrapolation to the limit, Richardson extrapolation, derivative estimate, polynomial, finite differences

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
