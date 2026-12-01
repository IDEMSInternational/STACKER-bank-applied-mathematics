GOAL: The student estimates the cube root of an integer by inverse interpolation, iterating Newton's forward formula on a table of y = x^3.
DESCRIPTION: The student tabulates y = x^3 at x = 2, 3, 4, 5 and computes successive approximations P1 (1 decimal place), P2 (2), P3 (3), P4 (4), then P5 (3 decimals), and finally the cube root of a given integer y to 3 decimal places. Six numeric boxes.
STRUCTURE: Six parts shown together, each with its own tree; each is marked against the teacher's chain of values, not from the student's earlier approximations.
RANDOMIZATION: Only y, an integer from 9 to 20, so it always lies between 8 and 27 and the root is always between 2 and 3. The table is fixed.
ANSWER TESTS: Each box is compared by algebraic equivalence with the teacher's rounded value: P1 = (y - 8)/19 to 1 decimal; each later P uses the previous rounded P in the formula with differences 19, 18, 6; P3 and P4 are rounded to 4 decimals; P5 is P4 to 3 decimals; the root is 2 + P4 to 3 decimals. The student's value must match exactly.
FEEDBACK: No feedback text: 1 or 0 per box, penalty 0.1. The worked solution shows the table, the forward differences, each approximation's formula and value, and the root as x_0 + h P5.
KEYWORDS: forward difference table; Newton forward interpolation; inverse interpolation by iteration; successive approximation; rounding to decimal places, iterative method, inverse interpolation, cube root, forward differences, successive approximation, Newton forward formula, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
