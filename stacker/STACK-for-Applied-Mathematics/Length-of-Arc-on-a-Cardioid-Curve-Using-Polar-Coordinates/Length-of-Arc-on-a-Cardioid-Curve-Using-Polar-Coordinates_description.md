GOAL: Differentiate the polar equation of a cardioid and use the polar arc-length formula to find its length from 0 to a given angle.
DESCRIPTION: The student is given r = a - a cos(theta), the polar arc-length formula, and a hint to use sin^2(x) = (1 - cos 2x)/2 and sqrt(x^2) = |x|. Two algebraic boxes: f'(theta), then the arc length s from 0 to pi/2 or 2 pi.
STRUCTURE: Two parts shown together, each with its own tree (`prt1`, `prt2`); the length is marked against its own key.
RANDOMIZATION: a is an integer 1 to 5; the end angle is pi/2 or 2 pi.
ANSWER TESTS: f'(theta) = a sin(theta), any equivalent form. s = the integral of 2a sin(theta/2) from 0 to the end angle, that is 8a for 2 pi and 4a - 2 sqrt(2) a for pi/2, any equivalent form. 1 or 0 each.
FEEDBACK: For f', an antiderivative of r instead of the derivative scores 0 with a message. The worked solution simplifies the integrand with the half-angle identity and integrates.
KEYWORDS: polar curves; cardioids; derivative of cosine; arc length in polar coordinates; half-angle identity; absolute value of a square root; integrating sin(theta/2), cardioid, arc length, polar coordinates, polar curve length, half-angle formula, integration

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
