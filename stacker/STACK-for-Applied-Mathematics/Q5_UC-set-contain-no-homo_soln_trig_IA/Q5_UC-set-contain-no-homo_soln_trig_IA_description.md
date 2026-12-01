GOAL: The student builds the UC set for y'' + m^2 y forced by c1 x^n times a sine (or cosine) of ax plus c2 times the same function of bx, listing sine and cosine of each frequency.
DESCRIPTION: The student is shown y'' + m1^2·y = c1 x^n f(ax) + c2 f(bx), where f is sin or cos, and types the combined UC set in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `m1` a nonzero integer from -4 to 4; `a` from -8 to 8 except m1; `b` from -8 to 8 except m1 and a; `c1`, `c2` from 1 to 20; `n` from 2 to 4; f is sin or cos at random. A zero `b` is handled separately.
ANSWER TESTS: The key is the set of x^k sin(|a|x) and x^k cos(|a|x) for k = 0..n, plus sin(|b|x) and cos(|b|x) (or just 1 when b = 0 with cosine), compared by algebraic equivalence of sets.
FEEDBACK: None: right gets 1, wrong 0. No worked solution. Penalty 0.1.
KEYWORDS: second-order linear constant-coefficient equations; harmonic oscillator homogeneous solutions; method of undetermined coefficients; UC sets for x^n sin(ax), x^n cos(ax), undetermined coefficients, UC set, particular solution, trigonometric forcing, sine, cosine, second order ODE, nonhomogeneous

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
