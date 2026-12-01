GOAL: Use Stokes' theorem to evaluate a line integral around the boundary of the upper hemisphere by projecting onto the xy-plane.
DESCRIPTION: The student is given F = (a*x+b*y) i + b*y^ba*z^aa j + c*y^d*z^ba k and the upper half of the sphere x^2+y^2+z^2 = d^2 with boundary C. One box takes the integrand of the projected double integral (curl F . k at z = 0), the other its value.
STRUCTURE: Two boxes, marked separately by `prt1` and `prt2`, one mark each; the value is not marked from the student's integrand.
RANDOMIZATION: b is one of -2, -1, 1, 2, 3, 4; a from 1 to 5; c from 1 to 6; d (the radius) from 1 to 4; the powers ba from 1 to 2 and aa from 0 to 2. A variable `pt` is drawn but only appears in the question note.
ANSWER TESTS: Integrand: -b (the k-component of the curl), any equivalent form. Value: -b*%pi*d^2, any equivalent exact form.
FEEDBACK: A wrong integrand shows "Check your calculation for CurlF!!"; a wrong value shows a reminder to check the limits. A worked solution computes the curl and integrates over the disc of radius d.
KEYWORDS: Stokes' theorem; curl; surface integrals by projection; double integrals over a disc, Stokes theorem, curl, line integral, surface integral, hemisphere, vector calculus

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
