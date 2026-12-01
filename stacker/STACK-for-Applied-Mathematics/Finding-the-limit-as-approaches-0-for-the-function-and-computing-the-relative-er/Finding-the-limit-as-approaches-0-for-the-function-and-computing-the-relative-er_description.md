GOAL: The student finds the limit of x^2/sin(x) at 0, evaluates f at an integer with rounding, and finds the relative error of that rounded value.
DESCRIPTION: Given f(x) = x^2/sin(x), the student (a) types the limit as x tends to 0, (b) uses n-decimal-place rounding to evaluate f(x0), and (c) given the actual value of f(x0), types the relative error of part (b)'s value to 6 decimal places. Three algebraic boxes, each a number.
STRUCTURE: Three parts shown together, each with its own tree; part (c)'s key is built from the key of part (b), not from the student's answer.
RANDOMIZATION: `n` (decimal places) is 2 to 5; `x0` is an integer from 1 to 9. The function is fixed.
ANSWER TESTS: (a) 0 by algebraic equivalence. (b) f(x0) evaluated exactly and rounded to `n` decimal places, by algebraic equivalence, so the digits must match exactly. (c) |estimate - actual|/|actual| rounded to 6 decimal places, by algebraic equivalence.
FEEDBACK: A wrong limit gets a reminder of L'Hopital's rule; a wrong relative error gets the formula |x - x*|/|x|. A worked solution applies L'Hopital once, shows the evaluation and the relative error.
KEYWORDS: limits; indeterminate forms; L'Hopital's rule; rounding arithmetic; relative error, limit, L'Hopital, indeterminate form, rounding, decimal places, relative error, approximation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
