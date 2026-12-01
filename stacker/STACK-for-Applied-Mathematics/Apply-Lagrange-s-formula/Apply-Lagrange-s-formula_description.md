GOAL: The student builds the cubic Lagrange interpolating polynomial through four data points and evaluates it at a given x.
DESCRIPTION: A table gives x = 0, 1, 3, 4 and y = -12, 0, 6, 12 (both shifted). The student types the polynomial y(x) in one box and its value at x = 2 + shift in another.
STRUCTURE: Two parts shown together, `prt1` and `prt2`; the value is marked against the teacher's value, not from the student's polynomial.
RANDOMIZATION: A shift 0..10 is added to all x, and a shift 0..35 in steps of 3 to all y; the shape of the data is fixed.
ANSWER TESTS: (1) the expanded Lagrange polynomial, algebraic equivalence, so any form (factored, unexpanded, Lagrange form) is accepted. (2) its value at x = 2 + shift, algebraic equivalence (floats forbidden).
FEEDBACK: Right (1) or wrong (0) for each box, penalty 0.1. The worked solution writes Lagrange's formula, substitutes the data and gives the expanded polynomial and its value.
KEYWORDS: Lagrange basis polynomials; polynomial interpolation; expanding products; evaluating a polynomial, Lagrange interpolation, interpolating polynomial, Lagrange formula, cubic polynomial, numerical interpolation, data table

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
