GOAL: The student rewrites a sphere and a cone given in Cartesian form as equations in spherical coordinates.
DESCRIPTION: A hint gives x = rho sin(phi) cos(theta), y = rho sin(phi) sin(theta), z = rho cos(phi). Part (i) gives the sphere (x-x0)^2+(y-y0)^2+(z-z0)^2 = R^2 and asks for its spherical form solved for rho, in an algebraic box. Part (ii) gives the cone z = sqrt(a^2 x^2 + a^2 y^2) and asks for its spherical form, in an algebraic box.
STRUCTURE: Two independent parts shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: `x0`, `y0` and `z0` are integers from -5 to 5, and R = |x0+y0+z0|. `a` is drawn from sqrt(3)/3, 1 and sqrt(3).
ANSWER TESTS: Part (i) key: rho = 2 sin(phi)(cos(theta) x0 + sin(theta) y0) + 2 cos(phi) z0, checked by algebraic equivalence. Part (ii) key: phi = atan(a), checked by algebraic equivalence.
FEEDBACK: `prt1` recognises five mistakes, each scoring 0 with a message: phi and theta swapped; the factor 2 dropped (written with the angles also swapped); a leftover rho in the x and y terms; a leftover rho in the z term; and the right-hand side given without "rho =". `prt2` gives 1/4 for cos(phi) = a sin(phi) ("you did not complete the question") and 0 for atan(a) written without "phi =". The penalty is 0.1. The worked solution expands, substitutes, divides by rho, and for the cone derives tan(phi) = a.
KEYWORDS: spherical coordinates; substitution for x, y, z in terms of rho, phi, theta; sphere equation; cone through the origin; inverse tangent, spherical coordinates, coordinate conversion, sphere, cone, rho phi theta, polar angle, arctangent

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
