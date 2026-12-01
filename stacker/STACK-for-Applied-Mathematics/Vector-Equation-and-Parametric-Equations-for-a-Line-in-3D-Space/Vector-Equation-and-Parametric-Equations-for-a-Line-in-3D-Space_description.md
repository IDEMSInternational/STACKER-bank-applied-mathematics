GOAL: The student writes the vector equation and the parametric equations of a 3D line through a point with a given direction, then produces points on it from given parameter values.
DESCRIPTION: A point and a direction vector a i + b j + c k are given. Part a: the student types r in i, j, k form using t (the syntax hint is (?)*i+(?)*j+(?)*k), then x, y and z as functions of t. Part b: the points for two given values of t, each entered as a 3×1 matrix. Six boxes, no decimals.
STRUCTURE: All parts are shown together, one tree per box. The points in part b are marked against the key, not against the student's own equation.
RANDOMIZATION: The point's coordinates are integers in -5..5, -3..6 and -4..5. The direction components are non-zero integers in -5..5, -7..8 and -6..6. The first t is from 0 to 3 and the second from 0 to -3.
ANSWER TESTS: Every box is AlgEquiv against its key: (a t + x0) i + (b t + y0) j + (c t + z0) k, its three components, and the two column vectors.
FEEDBACK: A wrong vector equation shows the correct answer straight away. The other boxes have no messages. The worked solution writes r = r0 + v t, the components, and the two points. Penalty 0.1.
KEYWORDS: lines in space, position vector plus parameter times direction vector, parametric equations, i j k component notation, column vectors, line in 3D, vector equation, parametric equations, direction vector, point on a line, parameter t, i j k

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
