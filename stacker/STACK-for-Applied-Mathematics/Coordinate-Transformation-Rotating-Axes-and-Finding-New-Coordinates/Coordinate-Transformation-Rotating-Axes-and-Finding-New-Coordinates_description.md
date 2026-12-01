GOAL: The student applies given 2D rotation formulas to find the coordinates of five points after the axes are turned counterclockwise by a multiple of 30 degrees.
DESCRIPTION: The axes are rotated by a given angle counterclockwise, and a note gives x' = x cosθ - y sinθ, y' = x sinθ + y cosθ. Five points are listed (integers, zeros, one with fractional coordinates, one with negative entries). For each the student fills a 2x1 matrix input (a column of two cells) with x' and y' as exact values.
STRUCTURE: Five independent parts shown together, `ans1`..`ans5` each with its own tree `prt1`..`prt5`.
RANDOMIZATION: `angle` is a multiple of 30 from 30 to 1500 degrees, so it can be more than a full turn. `points_xy` draws five points: (5..9, 0..4), (1..9, 0..3), (0..9, 1..4), a negative fraction with a positive fraction, and (one of 1, 0, -1, -2, a negative integer -1..-8).
ANSWER TESTS: Each column matrix is compared with `ta1`..`ta5` (from the stated formula) by algebraic equivalence, so any equivalent exact form is accepted. `ans4` refuses decimals; the other four do not, although a decimal would not match an exact surd.
FEEDBACK: `prt1` has a second node meant to catch a sign error in the rotation matrix (score 0, with a reminder of the standard matrix). The other trees give 1 or 0. Penalty 0.1. The worked solution shows the rotation matrix with its numeric values and the product for each point.
KEYWORDS: rotation matrix, matrix-vector multiplication, exact trig values for multiples of 30 degrees, fractions, rotation matrix, rotation of axes, coordinate transformation, matrix multiplication, column vector, trigonometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
