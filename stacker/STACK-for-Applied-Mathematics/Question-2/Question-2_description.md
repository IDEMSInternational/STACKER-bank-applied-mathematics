GOAL: The student converts a quadric ax^2 + by^2 + cz^2 = d to spherical coordinates by substituting for x, y and z and factoring out rho^2.
DESCRIPTION: The student is given "the hyperboloid of two sheets" aa·x^2 + bb·y^2 + cc·z^2 = dd and the spherical coordinate formulas, and types the equation in rho, phi, theta in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `aa` from {1, 2, -1, 3}, `bb` from {1, 2, -1, 3, -4}, `cc` from {1, 2, -1, 3, 4}, `dd` from {1, 2, -1, 3, 6}, independently.
ANSWER TESTS: The key is rho^2(sin(phi)^2(aa cos(theta)^2 + bb sin(theta)^2) + cc cos(phi)^2) = dd, simplified to rho^2 = dd/aa when all three coefficients are equal and to rho^2(aa sin(phi)^2 + cc cos(phi)^2) = dd when aa = bb; compared by algebraic equivalence.
FEEDBACK: None in the tree. The worked solution substitutes, factors and states the result. Penalty 0.1.
KEYWORDS: spherical coordinates rho, phi, theta; substitution into an equation; factoring; quadric surfaces, spherical coordinates, hyperboloid, quadric surface, coordinate conversion, rho, phi, theta, multivariable

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
