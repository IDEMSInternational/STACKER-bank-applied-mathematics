GOAL: The student writes the combined undetermined-coefficients set for a constant-coefficient second-order equation whose forcing mixes a polynomial times an exponential with an exponential that already solves the homogeneous equation.
DESCRIPTION: The student is given y'' - (m1+m2) y' + m1 m2 y = c1 x^n e^(a x) + c2 e^(m1 x) and types the combined UC set as a set in braces (the syntax hint shows {u1, u2, u3,...}). The answer is {e^(ax), x e^(ax), ..., x^n e^(ax), x e^(m1 x)}. One algebraic box.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `m1` is drawn from -8 to 8. `m2` is from -8 to 8, not `m1`. `a` is from -8 to 8, not `m1`. `c1` and `c2` are from 1 to 20. `n` is 2 to 4. The resonant exponent `b` equals `m1`.
ANSWER TESTS: `ans1` is tested for algebraic equivalence with the set `ypset`, so the elements may come in any order. Scores 1 or 0.
FEEDBACK: If the set contains the unrevised e^(m1 x), a message says it solves the homogeneous equation and must be multiplied by the lowest power of x (0 marks). No other mistake is recognised. There is no worked solution. Penalty 0.1.
KEYWORDS: linear second-order ODEs with constant coefficients, auxiliary equation with distinct real roots, method of undetermined coefficients, UC sets of x^n e^(ax), resonance and multiplying by x, sets, undetermined coefficients, UC set, particular solution, trial solution, nonhomogeneous ODE, resonance, auxiliary equation, distinct roots, exponential forcing

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
