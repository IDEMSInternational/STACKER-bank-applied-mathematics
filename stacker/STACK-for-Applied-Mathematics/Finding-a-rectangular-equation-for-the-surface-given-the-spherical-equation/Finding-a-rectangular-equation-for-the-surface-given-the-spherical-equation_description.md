GOAL: The student converts an equation in spherical coordinates to Cartesian form and recognises it as a sphere.
DESCRIPTION: The student is given an equation in rho, phi, theta such as rho = sqrt(2 rho sin(phi) cos(theta) x0 + ... + R^2), with a hint recalling x = rho sin(phi) cos(theta), y = rho sin(phi) sin(theta), z = rho cos(phi) and rho = sqrt(x^2 + y^2 + z^2). They enter the rectangular equation in an algebraic box and choose the nature of the surface from a dropdown of spheres and circles with given centres.
STRUCTURE: Two parts shown together with their own trees (`prt1`, `prt2`); they are independent.
RANDOMIZATION: The centre coordinates x0 and y0 are integers from -3 to 3, and R is an integer from 1 to 5. When x0 or y0 is 0 the equation is shown in a second form (rho = (...)/rho, to be multiplied by rho) instead of the square-root form. The four dropdown options are shuffled.
ANSWER TESTS: (x - x0)^2 + (y - y0)^2 + z^2 = R^2, any equivalent equation; "Sphere centered at (x0, y0, 0)".
FEEDBACK: Three mistakes get a message and no marks: x0 and y0 swapped; R not squared; no term squared. The worked solution squares (or multiplies by rho), substitutes and completes the square to the sphere's equation.
KEYWORDS: spherical coordinates; conversion to Cartesian coordinates; completing the square; equation of a sphere, spherical coordinates, rectangular equation, Cartesian form, sphere, rho, phi, theta, coordinate conversion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
