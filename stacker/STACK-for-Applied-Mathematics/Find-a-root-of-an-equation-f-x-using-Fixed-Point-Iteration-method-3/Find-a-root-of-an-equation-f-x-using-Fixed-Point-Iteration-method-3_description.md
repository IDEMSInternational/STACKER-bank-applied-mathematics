GOAL: Rearrange a polynomial equation into x = phi(x) using an nth root and run seven fixed-point iterations from x0 = 1.
DESCRIPTION: The student is given f(x) = aa*x^power - aa*x + const and types x isolated as a function of x, then phi(x) again in a second box, then iterates x1 to x7 from x0 = 1 rounded to 6 decimal places. Nine boxes.
STRUCTURE: One tree per box, one mark each; the iterates are compared with the teacher's values, not with values computed from the student's phi.
RANDOMIZATION: aa is an integer from 2 to 4, power from 3 to 7, const from -7 to -5.
ANSWER TESTS: phi(x) = (x - const/aa)^(1/power), any equivalent form, in both boxes. Each iterate is phi of the previous rounded iterate, rounded to 6 places, compared by AlgEquiv with the decimal key.
FEEDBACK: In the first box, typing x - const/aa (the value of x^power, without taking the root) scores 0.5 with a message that calls it x^3. Nothing else has feedback. A worked solution rearranges the equation and computes each iterate.
KEYWORDS: fixed-point iteration; rearranging equations; nth roots; rounding to 6 decimal places, fixed point iteration, root finding, numerical methods, iteration, nth root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
