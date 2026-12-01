GOAL: From a particle's parametric position, the student finds its velocity and acceleration vectors and their magnitudes at t = 0.
DESCRIPTION: Given x = e^(aa*t), y = A sin(bb*t), z = B cos(bb*t), the student enters (a) v(t) as three components and a(t) as three components; (b) |v(0)| and |a(0)|, exact values. Eight algebraic boxes; floats forbidden.
STRUCTURE: `prt1` marks the velocity components together; `prt2` marks the acceleration against the derivative of the student's own velocity first, then against the right answer; `prt3` and `prt4` mark the magnitudes against the student's own v(0) and a(0) first, then against the right values. So later parts follow through from earlier answers.
RANDOMIZATION: `aa` from -1 to -5; `bb` from 1 to 3; the amplitudes A and B each from 1 to 3.
ANSWER TESTS: v = (aa e^(aa t), A bb cos(bb t), -B bb sin(bb t)) and a its derivative, compared as lists with AlgEquiv; |v(0)| = sqrt(aa^2 + A^2 bb^2) and |a(0)| = sqrt(aa^4 + B^2 bb^4), exact, AlgEquiv; each also accepted when consistent with the student's earlier answers.
FEEDBACK: No mistake messages; marks follow through (a right derivative of a wrong velocity, or a right magnitude of a wrong vector, scores full). The worked solution differentiates twice, evaluates at t = 0 and takes the magnitudes. Penalty 0.1.
KEYWORDS: position vector; velocity as first derivative; acceleration as second derivative; derivatives of exp, sin, cos; vector magnitude, particle motion, velocity, acceleration, parametric curve, speed, magnitude, kinematics, vector function

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
