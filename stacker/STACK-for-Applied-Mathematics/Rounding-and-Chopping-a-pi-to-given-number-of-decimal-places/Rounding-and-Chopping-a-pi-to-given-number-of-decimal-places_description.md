GOAL: The student approximates a multiple of pi to a given number of decimal places, once by chopping (truncating) and once by rounding.
DESCRIPTION: The student is asked to give k*pi to dp decimals, (a) by chopping and (b) by rounding. Each part has an algebraic box for a decimal number.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `k` is drawn from the half-integers and integers 3/2, 2, 5/2, ..., 19/2. `dp` is drawn from 3 to 8.
ANSWER TESTS: (b) k*pi rounded to dp places. (a) the same value, lowered by one unit in the last place when rounding went up. Both are tested with NumDecPlaces at dp places, so the answer must be written with exactly dp decimals and must match the key at that precision.
FEEDBACK: A wrong chop gets the reminder "take the first dp places after the point". A wrong rounding gets a reminder about adjusting the last digit when the next one is 5 or more. The penalty is 0.1. The worked solution shows the float value of k*pi and both answers.
KEYWORDS: decimal approximation; chopping (truncation); rounding; decimal places, rounding, chopping, truncation, decimal places, pi, approximation, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
