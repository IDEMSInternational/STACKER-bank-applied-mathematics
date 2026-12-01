GOAL: The student estimates y near the start of a four-point equally spaced table with Newton's forward difference formula.
DESCRIPTION: Four values y(75), y(80), y(85), y(90) are given (x and y shifted); the student finds y(79 + shift) with Newton's forward formula and types it in one box. No rounding instruction is given.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: A shift 0..10 on x and 0..32 in steps of 3 on y; the y values are otherwise fixed (246, 202, 118, 40), so p = 4/5 and the answer is 215.472 plus the y shift in every variant.
ANSWER TESTS: The exact value (a fraction) by algebraic equivalence for 1; the decimal float(ta) for 0.5. Floats are allowed.
FEEDBACK: No feedback text: 1, 0.5 for the decimal form, 0 otherwise; penalty 0.1. The worked solution gives h = 5, p, the formula, the forward difference table, the substitution with p as a decimal, and the result as a fraction and a decimal.
KEYWORDS: forward difference table; Newton forward interpolation formula; step size and p; exact fractions, Newton forward interpolation, forward differences, difference table, numerical interpolation, equally spaced data

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
