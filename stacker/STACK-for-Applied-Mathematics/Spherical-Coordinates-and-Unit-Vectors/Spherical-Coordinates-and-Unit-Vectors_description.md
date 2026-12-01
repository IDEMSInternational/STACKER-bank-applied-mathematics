GOAL: The student derives the spherical unit vectors in terms of i, j, k and resolves a given vector field into spherical components.
DESCRIPTION: With x = r sin(Theta) cos(Phi), y = r sin(Theta) sin(Phi), z = r cos(Theta), the student enters e_r, e_Theta and e_Phi in terms of i, j, k. Then, for A = a y i + b z j + c x k, they enter the coefficients of e_r, e_Theta and e_Phi, and again A_r, A_Theta and A_Phi. All nine boxes are algebraic.
STRUCTURE: Each unit vector has its own one-node tree (`prt1`, `prt2`, `prt3`). `prtA` marks the three coefficient boxes 0.3/0.3/0.4 and stops at the first wrong one. `prt7`, `prt8` and `prt9` mark A_r, A_Theta and A_Phi separately. The coefficient boxes and the component boxes expect the same values.
RANDOMIZATION: `a`, `b` and `c` are nonzero integers from -5 to 5.
ANSWER TESTS: e_r = sin(Theta) cos(Phi) i + sin(Theta) sin(Phi) j + cos(Theta) k. e_Theta = cos(Theta) cos(Phi) i + cos(Theta) sin(Phi) j - sin(Theta) k. e_Phi = -sin(Phi) i + cos(Phi) j. The components are A·e_r, A_Theta and A·e_Phi after substituting x, y, z. All are checked by algebraic equivalence.
FEEDBACK: No feedback beyond right or wrong. The penalty is 0.1. The worked solution differentiates the position vector, normalises it, writes i, j and k in the spherical basis, and states the components.
KEYWORDS: spherical coordinates; position vector and its partial derivatives; normalising tangent vectors; change of basis between i, j, k and the spherical unit vectors; vector fields, spherical coordinates, unit vectors, e_r, e_theta, e_phi, change of basis, vector components, vector field

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
