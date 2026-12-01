GOAL: The student finds the unit normal to a cylinder and evaluates the flux of a vector field through its first-octant part by projecting onto the xz-plane.
DESCRIPTION: The student is given F = b z^ba i + a x y^aa j + c y^aa z k and the cylinder a^2 x^2 + a^2 y^2 = d^2 in the first octant between z = 0 and z = pt. They type the three components of the unit normal n (three algebraic boxes, expressions in x and y), then the value of the flux integral over x from 0 to d/a and z from 0 to pt with dS = dx dz/|n.j| (one algebraic box).
STRUCTURE: Two trees: `prt1` marks the normal as a list; `prt2` marks the flux and, if it is wrong, gives follow-through credit when it equals the flux computed with the student's own normal.
RANDOMIZATION: `b` from -4 to 4, `a` 1 to 5, `ba` 0 to 2, `c` 0 to -5, `d` 1 to 7, `aa` 2 or 4, `pt` 1 to 4.
ANSWER TESTS: Normal: [a x/d, a y/d, 0] by algebraic equivalence of the list. Flux: the exact value of the double integral by algebraic equivalence; decimals forbidden.
FEEDBACK: A wrong normal gets "check your calculations for the unit normal". A flux matching the student's own normal gets full marks for `prt2` with a message saying the normal is wrong; otherwise "check the evaluation of your integral". A worked solution computes the gradient, dS, the integrand and both integrals.
KEYWORDS: surface integrals; flux; unit normal vectors; gradient; projection onto a coordinate plane; double integrals, surface integral, flux, cylinder, unit normal, gradient, projection, xz-plane, vector field, double integral

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
