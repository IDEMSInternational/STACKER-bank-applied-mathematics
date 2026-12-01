GOAL: The student parametrises a Cartesian curve y = d(ax)^2 and a polar curve r = b·cos(c·theta)^n (or sine) in Cartesian coordinates.
DESCRIPTION: Part (i) gives y = dd·(aa·x)^2 and asks for x(t) and y(t) in two algebraic boxes (expected x = t/aa, y = dd·t^2). Part (ii) gives r = bb·cos(cc·theta)^nn or r = bb·sin(cc·theta)^nn, with the hint x = r cos(theta), y = r sin(theta), and asks for x(theta) and y(theta) in two algebraic boxes.
STRUCTURE: Four independent trees, `prt1` to `prt4`, one per box, shown together.
RANDOMIZATION: `aa` a nonzero integer from -7 to 7, `dd` from 1 to 5, `bb` from 1 to 7, `cc` from 1 to 5, `nn` from 1 to 3; cosine or sine is chosen at random for the polar curve.
ANSWER TESTS: Each box by algebraic equivalence: x(t) = t/aa, y(t) = dd·t^2; for (ii), when the curve uses cosine, x(theta) = bb·cos(theta)^(nn+1) and y(theta) = 0; when it uses sine, x(theta) = 0 and y(theta) = bb·sin(theta)^(nn+1).
FEEDBACK: Wrong x(t) or y(t) shows the expected expression and points to the worked solution; the polar boxes have no feedback. The worked solution substitutes t = aa·x for (i) and, for (ii), says to use x = r cos(theta) if r depends on cosine, otherwise y = r sin(theta). Penalty 0.1.
KEYWORDS: parametrising a curve; substitution t = ax; polar to Cartesian conversion x = r cos theta, y = r sin theta, parametrisation, parametric equations, polar curve, polar to Cartesian, parabola, plane curve

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
