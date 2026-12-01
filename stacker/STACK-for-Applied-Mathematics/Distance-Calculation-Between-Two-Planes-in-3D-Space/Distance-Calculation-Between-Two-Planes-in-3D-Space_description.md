GOAL: The student recognises two planes with proportional normals as parallel, picks a point on each and computes the distance between them.
DESCRIPTION: Two planes a x + b y + c z = d1 and t(a x + b y + c z) = d2 are given. 1. The student picks whether they are parallel, perpendicular or secant. 2. The student gives any point on each plane in a 3x1 matrix input. 3. The student types the distance D, an exact value that may contain a square root.
STRUCTURE: Four boxes shown together, each with its own tree. The points are checked by whether they satisfy their plane, so any valid point is accepted. The distance is not marked from the student's points.
RANDOMIZATION: `a1` is a nonzero integer -5..5, `b1` -4..4, `c1` -6..4, `d1` and `d2` integers -10..10, and the multiplier `tt` a nonzero integer -3..3. Nothing stops the two planes from coinciding (distance 0).
ANSWER TESTS: The right option is "Parallel". `prt2` and `prt3` substitute the student's point into the plane's equation and check it gives 0. The distance is compared with `ta_4` = |f(d1/a1, 0, 0)| / sqrt(a2^2 + b2^2 + c2^2) by algebraic equivalence.
FEEDBACK: For each point the student is told whether it satisfies its plane, with the point shown. Otherwise 1 or 0. Penalty 0.1. The worked solution explains why the planes are parallel, gives a point (d1/a1, 0, 0) on each plane and applies the point-to-plane distance formula.
KEYWORDS: equation of a plane; normal vectors; parallel planes; point-to-plane distance formula, distance between planes, parallel planes, normal vector, point to plane distance, 3D geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
