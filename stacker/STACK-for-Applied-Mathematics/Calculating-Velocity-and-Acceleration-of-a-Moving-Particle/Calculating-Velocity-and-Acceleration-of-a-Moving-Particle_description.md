GOAL: From a particle's position (an exponential, a cosine and a sine in t), find its velocity, acceleration, their magnitudes, and those magnitudes at a given time.
DESCRIPTION: Given x = e^(aa t), y = bb cos(aa t), z = bb sin(aa t), the student enters (i) the vectors v and a in i, j, k; (ii) |v| and |a| as functions of t; (iii) |v| and |a| at t = tt. That makes six boxes, all algebraic.
STRUCTURE: Three parts shown together with six one-node trees, one per box; nothing is marked from an earlier answer.
RANDOMIZATION: `aa` is an integer from −3 to 3, not 0; `bb` from −6 to 6, not 0; `tt` is an integer 0 to 4.
ANSWER TESTS: Each box under algebraic equivalence, decimals refused: v and a as vectors in i, j, k; |v| = sqrt(aa² e^(2aa t) + aa² bb²) and |a| = sqrt(aa⁴ e^(2aa t) + aa⁴ bb²), the model answers keeping sin² + cos² unsimplified; the values at tt in exact form.
FEEDBACK: Right or wrong only, penalty 0.1. The worked solution gives each derivative, each magnitude before and after using sin² + cos² = 1, and the values at tt with units.
KEYWORDS: differentiation of vector functions, velocity and acceleration as derivatives, magnitude of a vector, chain rule with exponentials and trig, velocity, acceleration, particle motion, parametric curve, speed, magnitude, kinematics, vector function

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
