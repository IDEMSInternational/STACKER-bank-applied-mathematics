GOAL: The student finds the tangent line to a polynomial at a point, by taking the slope as the limit of the difference quotient and then writing the line.
DESCRIPTION: The student is given f(x) = aa·x^n + bb (n = 2 or 3) and a point x = x0. In step 1 the student enters x0, f(x0), f(x0+h), f(x0+h) - f(x0) and the slope m. In step 2 the student enters the tangent line as y = .... There are six algebraic boxes, and floats are not allowed.
STRUCTURE: Six boxes shown together, each with its own one-node tree (`prt1` to `prt6`). Each box is compared with its own key, so a slip early on is not carried forward.
RANDOMIZATION: `abcissa` is an integer from -5 to 5, not ±1. `aa` is from -5 to 5, not 0. `bb` is from -5 to 5. `nn` is 2 or 3.
ANSWER TESTS: The keys are x0, f(x0), the expanded f(x0+h), the difference, m = f'(x0), and y = m(x - x0) + f(x0) expanded. Each is accepted in any equivalent form (AlgEquiv).
FEEDBACK: Only the line box has a message on a wrong answer: it gives the formula as "y - x0 = m(x - x0)". The worked solution lists each value, the simplified difference quotient and its limit, and the line, using the same formula.
KEYWORDS: difference quotient; derivative as a limit; equation of a tangent line; expanding powers of a binomial, tangent line, derivative, limit, difference quotient, slope, first principles

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
