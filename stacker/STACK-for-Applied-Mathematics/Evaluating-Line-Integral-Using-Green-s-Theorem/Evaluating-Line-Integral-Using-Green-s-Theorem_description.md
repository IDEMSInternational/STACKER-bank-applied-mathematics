GOAL: Turn a line integral around a circle into a double integral with Green's theorem and evaluate it.
DESCRIPTION: The student evaluates the line integral of a*y^3 dx - a*x^3 dy around the circle of radius d centred at the origin. One box takes the integrand of the double integral, the other the value of the integral.
STRUCTURE: One tree, `prt1`, marks both boxes together.
RANDOMIZATION: a is an integer from 3 to 7 and d from 1 to 8. Variables `b`, `c`, `l` and `k` are drawn but not used.
ANSWER TESTS: The integrand key is -3*a*d^2, a constant; the value key is -3*a*%pi*d^4/2. Any equivalent form is accepted in each.
FEEDBACK: A wrong integrand shows "Check the formula for Green's theorem" and goes to a node meant to give credit for a correct value with a wrong integrand. A right integrand scores 1 and the value box adds nothing. The worked solution computes the partial derivatives, then integrates the constant -3*a*d^2 for x from 0 to d.
KEYWORDS: Green's theorem; partial derivatives; double integrals over a disc, Green's theorem, line integral, double integral, circle, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
