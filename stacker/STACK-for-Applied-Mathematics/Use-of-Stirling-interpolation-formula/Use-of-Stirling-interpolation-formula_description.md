GOAL: The student uses Stirling's central-difference interpolation on four equally spaced data points to estimate y between the first two interior points, rounded to a whole number.
DESCRIPTION: The student is given a table of x = 20, 24, 28, 32 (shifted by a random whole number) and matching y values, and finds y at x_1 + 1 by Stirling's formula, rounding to the nearest integer. One algebraic box. Decimals are refused.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `xx` is a whole number from 0 to 10 that shifts the x values. `yy` is from 0 to 357 in steps of 3 and shifts every y value. The differences, and so the increment, never change: the answer is always y_1 + 89.
ANSWER TESTS: `ans1` is tested for algebraic equivalence with the rounded value `round_ta` for 1 mark. If that fails, it is tested for algebraic equivalence with the unrounded value `ta` (an exact fraction ending in 9/16) for 0.5.
FEEDBACK: There are no messages. Penalty 0.1. The worked solution takes the origin at x_1 with p = 1/4, builds the difference table, and applies Stirling's formula up to the second difference.
KEYWORDS: finite differences, central difference table, Stirling interpolation formula, the variable p = (x - x0)/h, rounding to the nearest integer, Stirling formula, interpolation, central differences, difference table, numerical methods, tabulated data, estimate y

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
