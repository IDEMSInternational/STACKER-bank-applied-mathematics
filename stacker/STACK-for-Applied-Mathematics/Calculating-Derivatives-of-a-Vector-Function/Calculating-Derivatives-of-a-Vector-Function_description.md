GOAL: Differentiate a vector function of t once and twice and give the magnitude of each derivative.
DESCRIPTION: The student is given F = sin(aa t) i + cos(bb t) j + cc t k with integer coefficients and enters two algebraic expressions in t: (i) the magnitude of dF/dt, (ii) the magnitude of d²F/dt². Each box takes an expression such as sqrt(9*cos(3*t)^2+16*sin(4*t)^2+4).
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`); neither is marked from the other.
RANDOMIZATION: `aa` is an integer from -4 to 4, `bb` from -6 to 6, `cc` from -4 to 4, none of them 0.
ANSWER TESTS: (i) `ta2` = sqrt(aa² cos²(aa t) + bb² sin²(bb t) + cc²); (ii) `ta4` = sqrt(aa⁴ sin²(aa t) + bb⁴ cos²(bb t)). Both accept any algebraically equivalent form; decimals are refused.
FEEDBACK: Right or wrong only, one mark per part, penalty 0.1. The worked solution shows dF/dt and d²F/dt² as vectors in i, j, k, then the two magnitudes.
KEYWORDS: derivative of a vector-valued function; chain rule for sine and cosine; magnitude of a vector, vector function, derivative, second derivative, magnitude, norm, vector calculus, velocity, acceleration

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
