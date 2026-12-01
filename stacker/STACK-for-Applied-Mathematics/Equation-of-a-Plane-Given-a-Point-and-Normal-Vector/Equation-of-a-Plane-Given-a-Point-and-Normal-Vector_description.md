GOAL: Write the equation of a plane in space from one point on it and a normal vector.
DESCRIPTION: The student is given a point (pt_x, pt_y, pt_z) and a normal vector (vec_x, vec_y, vec_z) and types one equation of the plane in a single algebraic box, for example 2*(x-1)+3*(y+4)-z=0 or its expanded form.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: The point's x and y are integers from -5 to 5; its z is an integer from -5 to 5 that is neither 0 nor equal to the point's x. The normal's x is a non-zero integer from -5 to 5, its y any integer from -5 to 5 (so it can be 0), its z a non-zero integer from -6 to 8.
ANSWER TESTS: The key is the expanded equation vec_x*(x-pt_x)+vec_y*(y-pt_y)+vec_z*(z-pt_z)=0; any algebraically equivalent equation is accepted (AlgEquiv). Decimals are refused in the box.
FEEDBACK: One mistake is recognised: swapping the roles of point and normal (pt_x*(x-vec_x)+...=0), which scores 0 with a message saying so. Every other wrong answer scores 0 with no message. A worked solution states the point-normal formula a(x-x0)+b(y-y0)+c(z-z0)=0, substitutes the values and expands.
KEYWORDS: point-normal form of a plane; expanding linear expressions, plane equation, normal vector, point-normal form, 3D geometry, analytic geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
