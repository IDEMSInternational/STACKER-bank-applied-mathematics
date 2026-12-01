GOAL: The student finds the coefficient d that makes a vector field's divergence zero.
DESCRIPTION: The student is reminded that a field is solenoidal when its divergence vanishes, sees a field such as F = (3x^2 + 2xz) i + (3xy - z^2) j + (d z + 2xy^3) k, and types d in one box.
STRUCTURE: A single box marked by `prt1`.
RANDOMIZATION: `a` is drawn from -2, -1, 1, 2, 3, `b` is an integer 1..5 and `c` is 1 or 2 (the power of x and z).
ANSWER TESTS: `ans1` is compared with `ta` = -(∂Fx/∂x + ∂Fy/∂y) = -(b c x^(c-1) + a z + b x) by algebraic equivalence, so the expected d is an expression in x and z.
FEEDBACK: 1 or 0, no specific messages. Penalty 0.1. The worked solution computes the three partial derivatives (the z one taken as just d), sets the sum to zero and solves for d.
KEYWORDS: divergence; partial derivatives; solenoidal fields, divergence, solenoidal, vector field, partial derivatives, vector calculus, unknown coefficient

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
