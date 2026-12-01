GOAL: The student estimates a polynomial's derivative at a point with central differences at two step sizes, then extrapolates, giving 2 decimal places.
DESCRIPTION: The student estimates f'(x0) for f(x) = c1 x^p - c3 x + c4 at x0 = 1, 2 or 3 "using the central difference method with extrapolation to the limit" with a given h, correct to 2 decimal places. One algebraic box, which takes a number.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `c1` is 2 to 7, with `c3` = `c1` + 2. `c4` is 1 to 8, never 5, and h = `c4`/10. `pwr1` is 2 to 5. `xx` is 1 to 3. `c2` and `pwr2` are drawn but unused.
ANSWER TESTS: Node 0 tests algebraic equivalence with `ta`, the key rounded to 2 decimal places. If that fails, the exact derivative gets 0.7. If that fails, a decimal-places test against the key to 2 places gives 1.
FEEDBACK: The exact derivative gets 0.7 with a message. A 2-decimal answer gets a "well done" message. Penalty 0.1. The worked solution computes the two central differences and then (2h·D(h) - D(2h))/(2h - 1).
KEYWORDS: central difference quotient, step size, Richardson-style extrapolation, evaluating polynomials, rounding to 2 decimal places, central difference, numerical differentiation, extrapolation to the limit, Richardson extrapolation, derivative estimate, polynomial, step size

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
