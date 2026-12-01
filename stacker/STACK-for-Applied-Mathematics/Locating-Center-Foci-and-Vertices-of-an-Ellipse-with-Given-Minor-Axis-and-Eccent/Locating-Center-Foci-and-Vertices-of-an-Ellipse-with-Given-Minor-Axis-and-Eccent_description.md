GOAL: The student uses the endpoints of an ellipse's minor axis and its eccentricity to locate its centre, foci and vertices.
DESCRIPTION: The minor axis has endpoints (x0, ±b) and the eccentricity is 0.8. The student enters (a) the centre, (b) the two foci and (c) the two vertices, each as a list [x, y] (syntax hint [?,?]). Five algebraic boxes.
STRUCTURE: Three parts shown together: `prt1` (centre), `prt2` (both foci), `prt3` (both vertices). No part is marked from an earlier answer.
RANDOMIZATION: `x_cord` is an integer from 1 to 5 and `y_cord` (b) from 3 to 9; the eccentricity is fixed at 0.8 (`nn` = 8). So a = 5b/3 and c = 4b/3, exact rationals; whole numbers when b is 3, 6 or 9.
ANSWER TESTS: Centre `center` = [x_cord, 0], AlgEquiv. Foci: the set {ans2, ans3} against {[x0 + c, 0], [x0 - c, 0]}, so in either order. Vertices: likewise {[x0 + a, 0], [x0 - a, 0]} in either order. Values are exact.
FEEDBACK: No mistakes are recognised; `prt2` and `prt3` are quiet, so a student sees only right or wrong. The worked solution states the standard form, finds the centre as the midpoint, a = b/sqrt(1 - e^2), c = ae, and the foci and vertices at x0 ± c and x0 ± a. Penalty 0.1.
KEYWORDS: ellipse in standard form; semi-major and semi-minor axes; eccentricity e = c/a; a = b/sqrt(1 - e^2), ellipse, eccentricity, minor axis, major axis, foci, vertices, centre, conic section

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
