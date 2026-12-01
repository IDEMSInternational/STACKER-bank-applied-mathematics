GOAL: The student forms the combined undetermined-coefficients (UC) set for a second-order ODE whose characteristic equation has a double root that resonates with a polynomial-times-exponential forcing term.
DESCRIPTION: The student is shown y'' - 2m·y' + m^2·y = c1·x^n·e^(mx) + c2·e^(bx), and types the combined UC set into one algebraic box, as a set {u1, u2, ...}.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `m1` is an integer from -8 to 8, not 0. `b` is from -8 to 8, not `m1` (it can be 0). `c1` and `c2` are from 1 to 20, and `n` is from 2 to 4.
ANSWER TESTS: The key `ypset` is {x^2·e^(mx), x^3·e^(mx), ..., x^(n+2)·e^(mx), e^(bx)}. Each family is multiplied by x^2 because m is a double root. Any equivalent set, in any order, is accepted (AlgEquiv).
FEEDBACK: After the main check, a node looks for an unmodified e^(mx) in the answer. If it is there, the student is told that it solves the homogeneous equation and that the set must be multiplied by the lowest power of x. There is no worked solution.
KEYWORDS: method of undetermined coefficients; characteristic equation with a double root; UC sets for x^n times an exponential; multiplying by a power of x when a term solves the homogeneous equation, undetermined coefficients, UC set, differential equation, repeated root, resonance, exponential, particular solution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
