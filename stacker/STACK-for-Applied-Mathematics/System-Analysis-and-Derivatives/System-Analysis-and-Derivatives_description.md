GOAL: The student inverts the coordinate system x^2+y^2 = aa u2, xy = u1, z = u3 to get x, y, z explicitly, computes all nine partial derivatives, decides whether the system is orthogonal, and finds the Jacobian.
DESCRIPTION: The student enters x, y and z in terms of u1, u2, u3; the nine derivatives dx/du_i, dy/du_i and dz/du_i; "orthogonal" or "not orthogonal" from a dropdown; and the Jacobian determinant. All boxes are algebraic except the dropdown.
STRUCTURE: One-node trees for x, y and z (`prt1`, `prt2`, `prt3`), the dropdown (`prt13`) and the Jacobian (`prt14`). `prtA`, `prtB` and `prtC` each mark a row of three derivatives.
RANDOMIZATION: `aa` is drawn from 2, 4 and 6; the other coefficients are fixed at 1. The dropdown order is shuffled.
ANSWER TESTS: x and y are particular square-root branches found by Maxima's solve (index [2]), and z = u3. The derivatives and the Jacobian come from those branches. The key for orthogonality is "not orthogonal", since dx/du1 dx/du2 + dy/du1 dy/du2 + dz/du1 dz/du2 is not zero. All use algebraic equivalence.
FEEDBACK: The derivative trees show "you failed to find ... which should be ..." with the expected value. The penalty is 0.1. The worked solution squares, substitutes, completes the square, solves, differentiates, applies the orthogonality condition, and expands the Jacobian.
KEYWORDS: curvilinear coordinates; solving simultaneous nonlinear equations; completing the square; partial derivatives; orthogonality condition for coordinate systems; Jacobian determinant, curvilinear coordinates, orthogonal coordinates, Jacobian, partial derivatives, coordinate transformation, explicit relations, determinant

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
