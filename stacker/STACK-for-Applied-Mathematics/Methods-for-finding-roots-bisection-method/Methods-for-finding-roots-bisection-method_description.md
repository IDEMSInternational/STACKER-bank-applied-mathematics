GOAL: The student runs the bisection method on x^3 - x - 1 = 0 from the interval (1, 2), giving the midpoints and the subinterval that holds the root at several steps.
DESCRIPTION: The student computes f(1) and f(2), gives the starting interval holding the root, then for x0, x1, x5 and x7 enters the midpoint and the open interval that holds the root after it. Intervals are typed as oo(a,b) (the text shows oo and cc). Eleven algebraic boxes; decimals and fractions allowed.
STRUCTURE: Six trees shown together: `prtA` (f(1), f(2)), `prtB` (first interval), and `prtC`, `prtD`, `prtE`, `prtF` (midpoint and interval at x0, x1, x5, x7). The skipped iterates x2, x3, x4, x6 must be worked out to reach x5 and x7, but are not entered. Each box is compared with a fixed value, not with the student's earlier answers.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: f(1) = -1, f(2) = 5; interval oo(1,2); x0 = 3/2 with oo(1, 3/2); x1 = 5/4 with oo(5/4, 3/2); x5 = 1.328125 with oo(1.3125, 1.328125); x7 = 1.32421875 with oo(1.32421875, 1.328125). All AlgEquiv, so an exact decimal or fraction is accepted.
FEEDBACK: No feedback text; each two-box tree gives 0.5 per right box. The worked solution lists every iterate x0 to x7, f at each, the sign tests and the resulting interval. Penalty 0.1.
KEYWORDS: bisection method; intermediate value theorem; sign changes of a function; open interval notation, bisection method, root finding, numerical methods, interval halving, sign change, cubic equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
