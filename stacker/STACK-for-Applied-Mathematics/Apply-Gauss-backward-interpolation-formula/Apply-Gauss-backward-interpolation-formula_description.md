GOAL: The student uses Gauss's backward interpolation formula on four equally spaced data points to estimate y at an interior point, rounded to the nearest integer.
DESCRIPTION: A table gives x = 20, 24, 28, 32 (all shifted by the same integer) and four y values; the student finds y(25 + shift) by Gauss's backward formula and types the result rounded to the nearest integer in one box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: A shift 0..10 is added to every x, and a shift 0..357 in steps of 3 to every y. The y values are otherwise fixed (2854, 3162, 3544, 3992), so the differences and p = -3/4 are the same in every variant and the answer is always 3250 plus the y shift.
ANSWER TESTS: The rounded value round(ta), algebraic equivalence. A second node accepts the unrounded exact value ta for 0.5.
FEEDBACK: No feedback text: 1 for the rounded value, 0.5 for the unrounded value, 0 otherwise; penalty 0.1. The worked solution takes the origin at x_2, computes p, gives the formula, the central difference table and the substitution step by step, then the decimal and rounded results.
KEYWORDS: finite difference table; central differences; Gauss backward interpolation formula; binomial coefficients in p; rounding, Gauss backward interpolation, central differences, difference table, finite differences, numerical interpolation, equally spaced data

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
