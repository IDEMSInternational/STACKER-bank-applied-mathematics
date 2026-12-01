GOAL: The student uses Stokes' theorem to evaluate a line integral around the rim of a hemisphere, by integrating the k-component of the curl over the disc below it.
DESCRIPTION: Given F = (a x - y z) i + (b y^ba z^aa - a x y^ba) j + c y^c z^d k, S the upper half of x^2+y^2+z^2 = d^2 and C its boundary, with the hint "use the projection on the xy-plane", the student enters the integrand in dx dy (algebraic) and the value of the integral (algebraic).
STRUCTURE: Two boxes shown together, marked separately by `prt1` and `prt2`. Nothing carries over between them.
RANDOMIZATION: `a` is drawn from 1 to 5; `b` from -2 to 4; `c` from 0 to 5; `d` from 1 to 4; `ba` is 1 or 2; `aa` is 0, 1 or 2.
ANSWER TESTS: The integrand is the k-component of curl F at z = 0, which is -a y^ba. The value is its integral over the disc of radius d: 0 when ba = 1, and -a pi d^4/4 when ba = 2. Both are checked by algebraic equivalence, with floats forbidden.
FEEDBACK: A wrong integrand gets "Check your calculation for CurlF". A wrong value gets a reminder to check the limits. The penalty is 0.1. The worked solution computes the curl, takes n = k and z = 0, and integrates over y and then x.
KEYWORDS: Stokes' theorem; curl of a vector field; projecting the surface onto the xy-plane; double integral over a disc, Stokes theorem, line integral, curl, hemisphere, surface integral, double integral, vector calculus, circulation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
