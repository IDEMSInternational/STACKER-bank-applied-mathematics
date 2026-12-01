GOAL: Find the indefinite integral of a constant times a negative power of (x - 1).
DESCRIPTION: The student integrates a1 (x - 1)^(-a2) with respect to x and types an antiderivative in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: a1 and a2 are integers 1 to 10; a2 = 1 gives a logarithm, the others a power.
ANSWER TESTS: STACK's integration test (Int) in x against int(a1 (x - 1)^(-a2), x) + c: any antiderivative, with STACK's usual demand for a constant of integration; 1 or 0.
FEEDBACK: Only the integration test's own messages; no named mistakes and no worked solution. The question text has no feedback tag for `prt1`.
KEYWORDS: indefinite integration; power rule for integrals; constant of integration; integral of 1/(x - 1) as a logarithm, integration, antiderivative, indefinite integral, power rule, logarithm, constant of integration

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
