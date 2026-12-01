GOAL: The student finds the area of the surface made by revolving a polar circle about the line theta = pi/2, using the polar surface-of-revolution integral.
DESCRIPTION: Find the area of the surface formed by revolving the circle r = a cos(theta) or r = a sin(theta) about the line theta = pi/2. One box for the exact area.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: a is an integer 1 to 8; the circle uses cos or sin at random. The line is always theta = pi/2.
ANSWER TESTS: The key is 2 pi times the integral of a^2 cos_sin(theta) cos(theta) from 0 to a*pi, compared by algebraic equivalence.
FEEDBACK: Three recognised mistakes, all scoring 0. Limits interchanged: "You interchanged the limits..." (a syntactic test). The 2 pi left out. The answer with a minus sign. Penalty 0.1. The worked solution states the theorem for revolving about the polar axis and about theta = pi/2, plots the circle with JSXGraph, and works the integral to the key.
KEYWORDS: polar curves; derivative of r with respect to theta; arc length element in polar form; surface of revolution formula; integrals of trigonometric products, surface area, surface of revolution, polar coordinates, polar circle, definite integral, calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
