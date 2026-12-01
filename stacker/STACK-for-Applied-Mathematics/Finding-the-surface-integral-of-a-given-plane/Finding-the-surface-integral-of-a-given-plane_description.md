GOAL: The student finds the unit normal to a plane and evaluates the flux of a vector field over part of it by projecting onto the xy-plane.
DESCRIPTION: The student is given F = cb z i + ca x j + a y k and the plane a x + b y + c z = const, described as its part in the first octant. They type the three components of the unit normal (three algebraic boxes, numbers) and the flux integral over x from 0 to const/a and y from 0 to (const - a x)/b with dS = dx dy/|n.k| (one algebraic box).
STRUCTURE: One tree `prt1`: it checks the normal, then the flux; if the normal is wrong it gives credit to a flux that matches the student's own normal.
RANDOMIZATION: `a` 3 to 7, `b` one of -4..4 except 0, `c` from -1 to -6, `const` 2 to 8; `d` is drawn but not used.
ANSWER TESTS: Normal: (a, b, c)/sqrt(a^2 + b^2 + c^2) by algebraic equivalence of the list. Flux: the double integral with dS = 1/n_z by algebraic equivalence; decimals forbidden.
FEEDBACK: A wrong normal gets "check your calculations for the unit normal"; a flux matching the student's normal gets a message saying the normal is wrong but "you still get some points"; otherwise "check the evaluation of your integral". A worked solution shows the gradient, dS, the limits and the integrals.
KEYWORDS: surface integrals; flux; unit normal vectors; gradient; projection onto a coordinate plane; double integrals, surface integral, flux, plane, unit normal, gradient, projection, xy-plane, vector field, double integral

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
