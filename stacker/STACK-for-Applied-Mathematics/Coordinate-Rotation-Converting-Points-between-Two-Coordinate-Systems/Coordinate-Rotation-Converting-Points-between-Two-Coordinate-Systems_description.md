GOAL: The student converts four points given in a coordinate system whose axes have been turned counterclockwise by a standard angle back into coordinates in the original xy-system.
DESCRIPTION: The student is told the xy-axes are rotated by an angle (30, 45, 60, 90, 180, 270 or 360 degrees) counterclockwise to give the x'y'-system. Four points (a) to (d) are given in x'y'-coordinates, each coordinate a signed square root of an integer such as -sqrt(7) or 4. For each point the student types the old (x, y) coordinates as a list [x, y] (syntax hint `[ ? , ? ]`), using exact values with surds; decimals are refused.
STRUCTURE: Four independent parts shown together, one box and one tree each (`ans1`/`prt1` to `ans4`/`prt4`). No part depends on another.
RANDOMIZATION: `Angle_of_rot` is drawn from 30, 45, 60, 90, 180, 270, 360. Eight integers `x1`..`y4` are drawn from -16 to 16 and each becomes a signed square root (0 stays 0), giving the four points. No condition: a point can be (0, 0).
ANSWER TESTS: Each part compares the list with `ta1`..`ta4` by algebraic equivalence, so any equivalent exact form is accepted. The key is built as x = x'cos(-θ) - y'sin(-θ), y = x'sin(-θ) + y'cos(-θ).
FEEDBACK: No mistakes are recognised: each tree gives 1 or 0, with penalty 0.1 a try. The worked solution states the rotation formulas, substitutes -θ, lists the four sine and cosine values and works through each point.
KEYWORDS: rotation of axes, rotation formulas, exact sine and cosine of standard angles, degrees to radians, surds, rotation of axes, coordinate rotation, coordinate transformation, rotated frame, cosine, sine, change of coordinates

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
