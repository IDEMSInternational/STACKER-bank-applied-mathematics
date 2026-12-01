GOAL: Bracket the positive root of a cubic, rewrite the equation as x = phi(x) with a square root, test convergence and run seven fixed-point iterations.
DESCRIPTION: The student is given f(x) = (x^2 - aa)(x - bb) expanded and asked for: positive integers a < b bracketing the positive root; phi(x) with a square root; phi'(x); the convergence checks |phi'(a)| < 1 and |phi'(b)| < 1 typed as inequalities; and iterates x1 to x7 from x0 = 1 to 6 decimal places. Thirteen boxes.
STRUCTURE: One tree per box; `prt1` gives half a mark each for a and b. Nothing is marked from the student's earlier answers.
RANDOMIZATION: aa = n1/d1 and bb = n2/d2 with n1, d1, d2 integers from 5 to 9 and n2 from -9 to -5, so aa lies between 5/9 and 9/5 and bb between -9/5 and -5/9.
ANSWER TESTS: a = aa-1 and b = aa+1 (fractions in general). phi(x) = sqrt((aa+bb)*x^2 - aa*bb); phi'(x) its derivative; the checks phi'(aa-1) < 1 and phi'(aa+1) < 1. The iterates use sqrt((aa+bb)*x_n - aa*bb), rounded to 6 places. All by AlgEquiv.
FEEDBACK: A wrong convergence check shows the expected inequality. Nothing else has feedback. A worked solution goes through the steps.
KEYWORDS: fixed-point iteration; rearranging an equation; convergence test using the derivative of phi; bracketing a root by sign change; rounding to decimal places, fixed point iteration, root finding, numerical methods, convergence, iteration, cubic equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
