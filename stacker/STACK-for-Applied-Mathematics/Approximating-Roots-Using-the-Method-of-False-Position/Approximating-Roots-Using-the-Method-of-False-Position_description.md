GOAL: The student runs five iterations of the method of false position (regula falsi) on a function with a root in a given bracket.
DESCRIPTION: A function f(x) and two points x0 and x1 that enclose a root are given. The student fills a table with the approximations from iterations 1 to 5, one numeric box each, rounding to dp decimal places.
STRUCTURE: Five boxes, each with a tree placed beside it. The trees are cumulative: `prt3` needs iterations 1 to 3 all right, `prt4` 1 to 4, `prt5` 1 to 5. Tree weights are 15, 15, 10, 5, 5.
RANDOMIZATION: dp is 5 to 8. The function and bracket come from a list of about thirty pairs with a sign change (sqrt(x) - cos(x) on [0, 1], x^3 + 3x^2 - 1 on [-3, -2], cos(x)cosh(x) + 1 on [-5, -4], ...), a few of them repeated.
ANSWER TESTS: Each iterate is the false-position point a - (b - a) f(a)/(f(b) - f(a)), rounded to dp places, with the bracket updated by the sign of f. The rounded value is used in the next step. A box is right only if it equals the key exactly (a syntactic test `is(ans=ta)`, or algebraic equivalence in `prt2`).
FEEDBACK: No mistakes are recognised and nothing is followed through: a wrong first iterate loses every tree. `prt2` shows "Something went wrong in iteration 1" when it is false. Penalty 0.1. There is no worked solution.
KEYWORDS: method of false position; intermediate value theorem; bracketing by sign change; secant-line update; rounding, false position, regula falsi, root finding, bracketing method, iteration, nonlinear equation, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
