GOAL: The student differentiates F(t) = e^(at) i + sin^b(t) j - cos(ct) k component by component and gives the simplified magnitude of the derivative.
DESCRIPTION: Part a: the student types the three components of dF/dt. Part b: the magnitude of F'(t), simplified as far as possible. Four algebraic boxes, no decimals.
STRUCTURE: `prt1` marks the three components together. `prt2` marks the magnitude against the length of the student's own vector (follow-through).
RANDOMIZATION: `a` is from 1 to 9, `b` from 2 to 10 and `c` from 1 to 5.
ANSWER TESTS: Part a: AlgEquiv of the vector against `ta1` = [a e^(at), b sin^(b-1)(t) cos t, c sin(ct)], all or nothing. Part b: EqualComAss against the student's own length gives 1. Otherwise, AlgEquiv to that length gives 0.5. Otherwise, AlgEquiv to the true magnitude gives 0.
FEEDBACK: If the k component was differentiated as though it were -e^(ct), the student gets 0 and a message saying the k component "is constant". That is false here, since it is -cos(ct). An unsimplified magnitude gets 0.5 with the simplified form shown. A magnitude that is right while the vector is wrong gets 0, with a message promising "half marks". The worked solution shows each derivative and the magnitude. Penalty 0.1.
KEYWORDS: vector-valued functions, componentwise differentiation, chain rule, derivatives of exponential, powers of sine and cosine, magnitude of a vector, simplifying square roots, vector function, derivative, magnitude, norm, velocity, chain rule, i j k components, speed

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
