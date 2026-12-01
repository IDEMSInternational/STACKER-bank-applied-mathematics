GOAL: Find the exact distance from the origin to a line ax + by + c = 0.
DESCRIPTION: A line such as 7x − 3y − 5 = 0 is given; the student enters its distance from the origin in exact form, for example 5/sqrt(58).
STRUCTURE: One part, one box, one tree `prt1` with two mistake checks.
RANDOMIZATION: `a` is an integer 5 to 14; `b` is minus an integer from 2 to 10 (not equal to `a`); `c` is minus an integer from 2 to 10 (not equal to `a`). The exclusion of `b` from `c` has no effect, since `b` is negative.
ANSWER TESTS: `distance` = |c|/sqrt(a² + b²), any equivalent form; decimals refused.
FEEDBACK: The value without the absolute value (a negative number) scores 0 with a reminder that a distance cannot be negative. |c|/sqrt(a + b), with a and b not squared, scores 0 with the correct formula. Penalty 0.1. The worked solution states the point-to-line formula and substitutes (0, 0).
KEYWORDS: point-to-line distance formula, absolute value, square roots in exact form, distance, point to line, origin, straight line, exact form, coordinate geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
