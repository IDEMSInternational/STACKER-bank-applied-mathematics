GOAL: The student applies Newton's method from a given starting value until two successive iterates agree within a tolerance, and reports the root and the number of iterations.
DESCRIPTION: A function f(x), a tolerance 10^-4 or 10^-5 and a starting value x0 are given; iterates are kept to dp decimal places. The student types the approximate root and the number of iterations, two boxes.
STRUCTURE: One tree `prt2` for both boxes. The iteration count is checked only after the root is accepted.
RANDOMIZATION: f is one of eleven functions (x^2 + 2x - 1, x^3 - 2x - 5, e^x - x^2 + 3x - 2, e^(-x) - tan(x), x^6 - x - 1, ...). dp is 4 to 6. The tolerance exponent is 4 or 5. x0 is a random decimal between 1 and 5, to 2 places.
ANSWER TESTS: Root: accepted when within the tolerance of the teacher's last iterate. Count: equal to the teacher's count n, where the loop stops when |x_k - x_(k-1)| <= tol, with every iterate rounded to dp.
FEEDBACK: 0.8 for the root and 0.2 for the count, with ticks and crosses. A wrong count shows a message giving the expected count and root. Penalty 0.1. No worked solution.
KEYWORDS: Newton-Raphson method; derivative of a function; stopping criterion with a tolerance; rounding iterates, Newton's method, Newton-Raphson, root finding, tolerance, iteration count, nonlinear equation, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
