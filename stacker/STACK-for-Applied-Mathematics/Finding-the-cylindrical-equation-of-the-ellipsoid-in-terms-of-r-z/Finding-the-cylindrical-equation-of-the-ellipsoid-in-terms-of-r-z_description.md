GOAL: The student rewrites an ellipsoid of revolution given in x, y and z as a cylindrical equation in r and z, using r^2 = x^2 + y^2.
DESCRIPTION: The student is given aa·x^2 + aa·y^2 + z^2 = 1 and types the equation in r and z into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `aa` is an integer from 1 to 5. When aa = 1 the surface is a sphere.
ANSWER TESTS: The key `ta1` is aa·r^2 + z^2 = 1. Any algebraically equivalent equation is accepted (AlgEquiv).
FEEDBACK: Dropping the coefficient aa (r^2 + z^2 = 1) scores 0 with a message, and so does writing r instead of r^2. The worked solution factors x^2 + y^2 and substitutes r^2.
KEYWORDS: cylindrical coordinates; r^2 = x^2 + y^2; quadric surfaces, cylindrical coordinates, ellipsoid, conversion, quadric, r, z

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
