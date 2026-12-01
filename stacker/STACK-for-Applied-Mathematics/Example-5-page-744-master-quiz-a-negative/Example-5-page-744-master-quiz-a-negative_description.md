GOAL: Find the area of the surface formed by revolving a polar circle through the origin about the line theta = pi/2.
DESCRIPTION: The student is given the circle r = a*cos(theta) or r = a*sin(theta) with a negative, and types the area of the surface formed by revolving it about the line theta = pi/2, in one box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: a is a negative integer from -1 to -5; the curve uses cos(theta) or sin(theta), chosen at random.
ANSWER TESTS: The key is 2*pi times the integral of a^2*cos_sin*cos(theta) from 0 to |a|*pi; any equivalent form is accepted.
FEEDBACK: Three mistakes score 0 with a message: the limits swapped (an exact match), the factor 2*pi forgotten, and a minus sign. A worked solution states the polar surface-area formulas, draws the circle with JSXGraph and evaluates the integral.
KEYWORDS: polar curves; surface area of revolution in polar form; derivatives; definite integrals of trigonometric products, surface area, revolution, polar coordinates, polar circle, integral, calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
