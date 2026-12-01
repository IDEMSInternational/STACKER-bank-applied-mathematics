GOAL: The student finds a direction vector, the parametric equations and the symmetric equations of the line through two points in space.
DESCRIPTION: Given P(Px, Py, Pz) and Q(Qx, Qy, Qz), the student works through guided steps: (1) the three components of vector PQ, one number per box; (2) the parametric equations x, y, z in terms of the parameter alpha (typed alpha), using P; (3) the symmetric equations as three expressions (x - Px)/a = (y - Py)/b = (z - Pz)/c, one per box. Nine algebraic boxes in all; floats forbidden.
STRUCTURE: Five trees shown together: `prtA` (the three PQ components), `prt4`, `prt5`, `prt6` (the three parametric equations) and `prtB` (the three ratios). No part is marked from an earlier answer.
RANDOMIZATION: `P_x` from -5 to 5, `P_y` from -6 to 5, `P_z` from -4 to 7; `Q_x` from -7 to 7 not equal to `P_x`, `Q_y` from -5 to 5 not equal to `P_y`, `Q_z` from -4 to 4 not equal to `P_z`, so no component of PQ is zero.
ANSWER TESTS: PQ components `ta_1`, `ta_2`, `ta_3` = Q - P, AlgEquiv. Parametric: `ta_4` = PQ_x*alpha + P_x and the like, any equivalent form. Symmetric: `ta_7` = (x - P_x)/PQ_x and the like, any equivalent form; only ratios built on P and PQ match.
FEEDBACK: The parametric trees give 1 or 0 with no feedback. `prtB` shows "You should get ..." with the expected ratio when a box is wrong. A worked solution derives PQ, the parametric equations from PM = alpha*PQ, and solves each for alpha to get the symmetric form. Penalty 0.1.
KEYWORDS: vector between two points; parametric equations of a line in 3D; symmetric equations of a line, line in space, 3D line, direction vector, parametric equations, symmetric equations, two points

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
