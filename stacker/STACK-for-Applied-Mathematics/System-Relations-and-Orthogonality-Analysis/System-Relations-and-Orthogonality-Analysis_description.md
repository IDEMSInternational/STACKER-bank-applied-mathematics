GOAL: The student solves the coordinate system x^2 - y^2 = 2 u1 cos(u2), xy = u1 sin(u2), z = u3 for x, y, z, differentiates them with respect to u1, u2, u3, and decides whether the system is orthogonal.
DESCRIPTION: The student enters x, y and z in terms of u1, u2, u3; the nine partial derivatives; and "orthogonal" or "not orthogonal" from a dropdown. All boxes are algebraic except the dropdown.
STRUCTURE: One-node trees for x, y, z and the dropdown. `prtA`, `prtB` and `prtC` each mark a row of three derivatives, with the same node layout as in the related System Analysis question.
RANDOMIZATION: None: the values are fixed. Only the dropdown order is shuffled.
ANSWER TESTS: x and y are the square-root branches picked by Maxima's solve (index [2]), and z = u3. The derivatives are differentiated from those branches. The orthogonality key comes from testing whether the unsimplified sum dx/du1 dx/du2 + dy/du1 dy/du2 + dz/du1 dz/du2 is syntactically 0. All boxes use algebraic equivalence.
FEEDBACK: "You failed to find ... which should be ..." messages. The penalty is 0.1. The worked solution follows the same steps as the related question, using sin^2 + cos^2 = 1 once to simplify.
KEYWORDS: curvilinear coordinates; solving simultaneous nonlinear equations; completing the square; sin^2+cos^2=1; partial derivatives; orthogonality condition for coordinate systems, curvilinear coordinates, orthogonal coordinates, partial derivatives, coordinate transformation, explicit relations, orthogonality test

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
