GOAL: The student approximates f'(x) by backward differences with steps h and 2h, then combines the two with the question's extrapolation formula.
DESCRIPTION: The student estimates f'(x0) for f = e^(kx), cos(kx), sin(kx), tan(kx) or sec(kx) at x0 = 0 or pi, "using the backward difference method with extrapolation to the limit" with a given h (0.1 to 0.8). One algebraic box, which takes a number. The text states no precision and does not give the combining formula.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `aa` is 1 to 10. `func` is one of the five functions above. `xx` is 0 or pi. `c4` is 1 to 8, never 5, which keeps the denominator 2h - 1 from being zero, and h = `c4`/10.
ANSWER TESTS: Node 0 tests algebraic equivalence with the exact value `ta`. If that fails, node 1 tests for the exact derivative f'(x0), worth 0.7. If that fails, node 2 accepts the key correct to 2 decimal places for 1 mark.
FEEDBACK: The exact derivative gets 0.7 with a message that it is not what was asked. A 2-decimal answer gets "Well done for giving your answer correct to 2 decimal places". Penalty 0.1. The worked solution computes D(h), D(2h) and then (2h·D(h) - D(2h))/(2h - 1).
KEYWORDS: backward difference quotient, step size, Richardson-style extrapolation, evaluating exponential and trig functions, decimal approximation, backward difference, numerical differentiation, extrapolation to the limit, Richardson extrapolation, derivative approximation, step size, finite differences

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
