GOAL: The student uses Gauss's forward interpolation formula on a four-column table to estimate y at a point and rounds the result.
DESCRIPTION: A table gives four x values and four y values; the student finds y(25 + shift) by Gauss's forward formula and types it, rounded, in one box. The note says only "Round your answer if possible."
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: A shift 0..10 on all x; x_1 is drawn from 21..24 and x_2 from 28..30 (plus the shift), while x_0 = 20 and x_3 = 32. A y shift 0..357 in steps of 3; the y values are otherwise fixed. The step is always taken as h = 4 from origin x_1.
ANSWER TESTS: round(ta), algebraic equivalence; the unrounded exact value ta gets 0.5.
FEEDBACK: No feedback text: 1 for the rounded value, 0.5 for the unrounded, 0 otherwise; penalty 0.1. The worked solution gives the origin, p, the Gauss forward formula, the difference table and the substitution.
KEYWORDS: finite difference table; central differences; Gauss forward interpolation formula; binomial coefficients in p; rounding, Gauss forward interpolation, central differences, difference table, finite differences, numerical interpolation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
