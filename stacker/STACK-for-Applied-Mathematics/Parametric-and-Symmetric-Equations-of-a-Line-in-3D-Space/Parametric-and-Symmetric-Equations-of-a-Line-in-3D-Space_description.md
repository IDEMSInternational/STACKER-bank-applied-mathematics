GOAL: The student writes parametric and symmetric equations of the 3D line through two points, then finds where it meets the xy-plane.
DESCRIPTION: Given A and B, the student enters (a) the parametric equations x, y, z through B along vector BA with the named parameter (t or alpha), three boxes; the symmetric equations as three ratios, three boxes; (b) the point where the line meets the xy-plane, in a 3x1 matrix box. Floats forbidden.
STRUCTURE: `prt1`, `prt2`, `prt3` mark the parametric equations, `prtA` the three ratios together, `prt7` the intersection point. Shown together; nothing is marked from an earlier answer.
RANDOMIZATION: A's coordinates are integers in -5..5, -6..5 and -5..5; B's are in the same ranges, each different from A's, so no component of BA is zero. The parameter `par` is t or alpha.
ANSWER TESTS: Parametric: BA*par + B per coordinate, any equivalent form. Symmetric: the set {ans4, ans5, ans6} against {(x - B_x)/BA_x, (y - B_y)/BA_y, (z - B_z)/BA_z}, so in any box order, all or nothing. Intersection: the column (x, y, 0) at z = 0, AlgEquiv; it can be a fraction.
FEEDBACK: No mistakes recognised; each tree gives 1 or 0. The worked solution writes the equations, then sets z = 0 in the symmetric form to find x and y. Penalty 0.1.
KEYWORDS: lines in 3D; direction vector from two points; parametric equations; symmetric equations; intersection with a coordinate plane, line in space, parametric equations, symmetric equations, direction vector, xy-plane, intersection, 3D geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
