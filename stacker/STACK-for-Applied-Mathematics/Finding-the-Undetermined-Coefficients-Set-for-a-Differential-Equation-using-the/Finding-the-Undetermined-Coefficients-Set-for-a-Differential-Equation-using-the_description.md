GOAL: The student builds the combined UC set for a constant-coefficient second-order ODE with two distinct roots, where a polynomial-times-exponential forcing term resonates with one root.
DESCRIPTION: The student is shown y'' - (m1+m2)·y' + m1·m2·y = c1·x^n·e^(m1 x) + c2·e^(bx), and types the combined UC set into one algebraic box, as a set.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `m1` is an integer from -8 to 8, not 0. `m2` is from -8 to 8, not `m1`. `b` is from -8 to 8, not `m1`. `c1` and `c2` are from 1 to 20, and `n` is from 2 to 4.
ANSWER TESTS: The key `ypset` is {x·e^(m1 x), x^2·e^(m1 x), ..., x^(n+1)·e^(m1 x)}, plus x·e^(bx) if b = m2 and e^(bx) otherwise. Any equivalent set, in any order, is accepted (AlgEquiv).
FEEDBACK: After the main check, a node looks for an unmodified e^(m1 x). If it is there, the student is told that it solves the homogeneous equation and the set must be revised. There is no worked solution.
KEYWORDS: method of undetermined coefficients; characteristic equation with distinct roots; UC sets for x^n times an exponential; modification by a power of x, undetermined coefficients, UC set, differential equation, exponential, resonance, distinct roots, particular solution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
