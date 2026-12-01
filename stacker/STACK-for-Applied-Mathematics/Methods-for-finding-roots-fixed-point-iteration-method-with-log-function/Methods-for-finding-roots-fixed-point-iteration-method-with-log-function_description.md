GOAL: For 2x - log10(x) - 7 = 0, the student brackets the root between integers, rewrites it as x = phi(x), tests |phi'| < 1 and iterates seven times from x0 = 1.
DESCRIPTION: The student enters integers a < b around the root and the interval oo(a,b); phi(x) = (log10(x) + 7)/2, with log10 typed as log(x)/log(10); phi'(x); |phi'(a)| and |phi'(b)| as an inequality against 1 (hint "1/3 <1"); then x1 to x7 to 6 decimal places. Fourteen algebraic boxes.
STRUCTURE: Thirteen trees shown together, `prt1` for a and b (0.5 each) and one per other box. All are compared with fixed values.
RANDOMIZATION: None: the values are fixed (`aa` = 2, `bb` = 7).
ANSWER TESTS: a = 3, b = 4, interval oo(3,4); phi(x) and phi'(x) = 1/(2x ln 10) any equivalent form; convergence boxes `ta5`, `ta6` = 1/(6 ln 10) < 1 and 1/(8 ln 10) < 1, AlgEquiv, decimals forbidden; iterates rounded to 6 decimals each from the previous rounded value, AlgEquiv with no tolerance (x1 = 3.5, converging near 3.789).
FEEDBACK: Only `prt5` and `prt6` show "The correct answer is ...". The worked solution shows f(3)*f(4) < 0, the rearrangement, phi', the convergence check and each iterate. Penalty 0.1.
KEYWORDS: fixed-point iteration; convergence test abs(phi'(x)) < 1; base-10 logarithm and its derivative; interval notation; rounding to 6 decimal places, fixed point iteration, logarithm, log base 10, root finding, convergence, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
