GOAL: The student finds the unit tangent vector of a space curve at a given value of the parameter.
DESCRIPTION: The student is given r(t) = A t^3 i + B t j + C t ln(t) k and finds T(t0) = r'(t0)/|r'(t0)| at a whole number t0 from 1 to 5. One algebraic box, which takes a vector written with the letters i, j, k (for example (3*i + 2*j + k)/sqrt(14)).
STRUCTURE: A single part with one tree, `prt1`.
RANDOMIZATION: `tt` is an integer from 1 to 5, never 0, because of the ln(t). `aa` is an integer from -4 to 4, `bb` from -6 to 6 and `cc` from -4 to 4, none of them 0.
ANSWER TESTS: `ans1` is tested for algebraic equivalence with `ta`, the velocity (3 aa t^2, bb, cc(ln t + 1)) at `tt` divided by its length, written in i, j, k. Any equivalent exact form is accepted. Decimals are refused. Scores 1 or 0.
FEEDBACK: No mistake is recognised and no hints are given. Penalty 0.1. The worked solution defines T = v/|v|, differentiates r, gives |v| and T(t) symbolically, then substitutes t0.
KEYWORDS: vector-valued functions; differentiating components (product rule with a logarithm); magnitude of a vector; unit tangent vector, unit tangent vector, space curve, velocity vector, vector function, derivative, magnitude, parametric curve

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
