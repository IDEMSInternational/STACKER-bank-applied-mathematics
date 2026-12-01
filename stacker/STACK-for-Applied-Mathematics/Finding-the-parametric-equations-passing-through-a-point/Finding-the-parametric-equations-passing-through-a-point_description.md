GOAL: The student writes the parametric and symmetric equations of a line in space from a point and a direction vector, then finds where it crosses the yz-plane.
DESCRIPTION: The student is given a point (xx, yy, zz) and a direction (x1, y1, z1). They type x(t), y(t), z(t) (three algebraic boxes), then the three ratios of the symmetric equations (x-xx)/x1 = (y-yy)/y1 = (z-zz)/z1 (three algebraic boxes, hints like "(x+?)/?"), then the point where the line meets x = 0 as a 3x1 column matrix.
STRUCTURE: Seven trees: one each for x(t), y(t), z(t); one for each symmetric ratio (`prt4` to `prt6`); `prt7` for the intersection point. The ratio trees accept the three ratios in any order by looking at what was typed in the other two boxes.
RANDOMIZATION: `xx` is from -5 to 5 in steps of 0.5; `yy` and `zz` from -5.5 to 5.5 in steps of 0.5 (decimals); `x1`, `y1`, `z1` integers 1 to 5.
ANSWER TESTS: Parametric equations x1*t + xx etc. by algebraic equivalence. Each symmetric ratio by algebraic equivalence against the ratio left over once the other two boxes are matched. Intersection point (0, y_val, z_val) found by setting x = 0, by algebraic equivalence on the matrix.
FEEDBACK: No feedback messages. A worked solution gives the parametric and symmetric equations and solves for the intersection.
KEYWORDS: lines in three dimensions; parametric equations; symmetric equations; direction vectors; coordinate planes, parametric equations, symmetric equations, line in 3D, direction vector, yz-plane, intersection point, vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
