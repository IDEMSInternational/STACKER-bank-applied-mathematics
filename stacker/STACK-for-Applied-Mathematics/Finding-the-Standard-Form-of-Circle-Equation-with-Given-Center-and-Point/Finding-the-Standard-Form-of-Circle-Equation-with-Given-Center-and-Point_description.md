GOAL: The student writes a circle's standard-form equation from its centre and one point on it, taking r^2 as the squared distance.
DESCRIPTION: The student is given the centre C and a point P, and types the circle's equation into one algebraic box. Floats are not allowed.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `c_x_coord` is an integer from -3 to 10, not 0. `c_y_coord` is from -3 to 10, not 0 and not equal to `c_x_coord`. `p_x_coord` is from -3 to 6. `p_y_coord` is from -3 to 10, not equal to `p_x_coord`.
ANSWER TESTS: The key `ta` is (x-cx)^2 + (y-cy)^2 = r^2 with r^2 an integer. Any algebraically equivalent equation is accepted (AlgEquiv).
FEEDBACK: Using P as the centre with the correct r^2 earns 0.5 with a message. Using P's coordinates in swapped places with the correct r^2 also earns 0.5. A third mistake (coordinates mixed when finding r^2) is meant to score 0 with a message. The worked solution substitutes the centre, finds r^2 from P, and writes the equation.
KEYWORDS: circle equation (x-x0)^2 + (y-y0)^2 = r^2; distance formula, circle, equation, standard form, centre, radius, point

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
