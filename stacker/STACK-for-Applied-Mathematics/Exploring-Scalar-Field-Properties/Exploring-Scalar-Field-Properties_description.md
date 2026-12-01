GOAL: For a monomial scalar field, compute its gradient, the divergence of that gradient and the curl of the gradient.
DESCRIPTION: The student is given f = c*x^b*y^a*z^c. (a) Type the three components of grad f; (b) type div(grad f); (c) type the three components of curl(grad f), which is the zero vector. Seven boxes.
STRUCTURE: Three parts shown together, marked by `prt1`, `prt2`, `prt3`, one mark each. Parts (b) and (c) are marked first from the student's own gradient, then from the teacher's.
RANDOMIZATION: a is one of -1, 0, 1, 2, 3; b an integer from 1 to 5; c from 1 to 10.
ANSWER TESTS: (a) the three partial derivatives, compared as a list, any equivalent form, all three needed for the mark. (b) the divergence of the student's gradient, or else the factored Laplacian of f, any equivalent form. (c) the curl of the student's gradient, or else the zero vector.
FEEDBACK: No mistake is recognised. When (b) does not match the student's own gradient, the feedback prints the student's answer and the expected divergence of their gradient, then still accepts the teacher's answer. A worked solution computes the gradient, the divergence and states the curl is 0.
KEYWORDS: gradient; divergence; curl; Laplacian; partial derivatives; curl of a gradient is zero, gradient, divergence, curl, Laplacian, scalar field, vector calculus, partial derivatives

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
