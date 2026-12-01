GOAL: Find the exact distance between two points in the plane.
DESCRIPTION: Points A(x_1, y_1) and B(x_2, y_2) with integer coordinates are given; the student enters |AB| in exact form, for example sqrt(41).
STRUCTURE: One part, one box, one tree `prt1` with a chain of mistake checks.
RANDOMIZATION: `x_1` is an integer 5 to 9, `x_2` −5 to 5, `y_1` 4 to 6, `y_2` 4 to 7. Coinciding points are possible (x_1 = x_2 = 5 and y_1 = y_2), giving distance 0, and an integer distance occurs whenever one difference is 0.
ANSWER TESTS: `ta1` = sqrt((x_2−x_1)² + (y_2−y_1)²), compared with CasEqual: both sides are simplified Maxima expressions, so an equivalent surd such as sqrt(52) for 2*sqrt(13) is accepted once simplified. Decimals are allowed in the box.
FEEDBACK: Three recognised mistakes score 0, each with a reminder of the formula: the squares subtracted instead of added (`mistake_1`), the coordinates added instead of subtracted (`mistake_2`), and the square root left off (`mistake_3`). A decimal equal to the distance rounded to 0 to 4 decimal places scores 1/2 with a note that the answer is not exact (`node5_test`). Penalty 0.1. The worked solution substitutes into the formula line by line.
KEYWORDS: distance formula in the plane; squaring differences; surds and exact form, distance formula, coordinates, two points, plane geometry, exact form, square root, Pythagoras

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
