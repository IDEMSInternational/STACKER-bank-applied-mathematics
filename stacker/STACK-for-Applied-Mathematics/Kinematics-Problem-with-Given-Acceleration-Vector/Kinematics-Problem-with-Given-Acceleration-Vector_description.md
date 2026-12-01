GOAL: Integrate a given acceleration vector twice, with velocity and position zero at t = 0, to find velocity and position at any time.
DESCRIPTION: The student is given a = aa cos(dd t) i + bb sin(dd t) j + cc t k and types v and r, each as one expression in i, j and k with t, in two algebraic boxes.
STRUCTURE: Two parts shown together, each with its own tree (`prt1` for v, `prt2` for r); the second is marked against its own key, not the student's v.
RANDOMIZATION: aa and bb are nonzero integers from -12 to 12, cc a nonzero integer from -16 to 16, dd an integer 2 to 6.
ANSWER TESTS: v = (aa/dd) sin(dd t) i + (bb/dd)(1 - cos(dd t)) j + (cc t^2/2) k; r = (aa/dd^2)(1 - cos(dd t)) i + (bb t/dd - (bb/dd^2) sin(dd t)) j + (cc t^3/6) k; any equivalent form, 1 or 0 each.
FEEDBACK: Right or wrong only. The worked solution integrates each component and fixes the constants from the zero starting values.
KEYWORDS: kinematics in vector form; velocity and position as integrals of acceleration; integrals of sine, cosine and powers of t; constants fixed by initial conditions, kinematics, acceleration vector, velocity, displacement, position, initial conditions, integration, particle motion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
