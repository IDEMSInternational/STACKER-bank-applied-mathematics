GOAL: The student gives the combined UC set for a second-order constant-coefficient equation with a repeated auxiliary root, where one forcing exponential matches that root and needs a factor x^2.
DESCRIPTION: The student is given y'' - 2 m1 y' + m1^2 y = c1 x^n e^(a x) + c2 e^(m1 x) and types the combined UC set as a set in braces: {e^(ax), x e^(ax), ..., x^n e^(ax), x^2 e^(m1 x)}. One algebraic box.
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `m1` is drawn from -8 to 8 and is the double root. `a` is from -8 to 8, not `m1`. `c1` and `c2` are from 1 to 20. `n` is 2 to 4. `b` = `m1`.
ANSWER TESTS: `ans1` is tested for algebraic equivalence with the set `ypset`, in any order. Scores 1 or 0.
FEEDBACK: If the set contains the unrevised e^(m1 x), a message says to multiply by the lowest power of x (no marks change). A student who multiplies by x only, instead of x^2, gets no specific message. There is no worked solution. Penalty 0.1.
KEYWORDS: linear second-order ODEs with constant coefficients, repeated root of the auxiliary equation, method of undetermined coefficients, UC sets of x^n e^(ax), multiplying by the lowest power of x, sets, undetermined coefficients, UC set, repeated root, double root, trial solution, particular solution, resonance, nonhomogeneous ODE, exponential forcing

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
