GOAL: The student computes the dot product of two 3D vectors given by their components.
DESCRIPTION: The student sees u = [a, 1, b] and v = [1, 0, c] and types u · v as a single integer.
STRUCTURE: One box marked by `prt1`.
RANDOMIZATION: `avar` is an integer 2..6, `bvar` is -1, -3 or -5, `cvar` an integer 1..7.
ANSWER TESTS: A numerical input that refuses + and *, so the student must give the final number. It is compared with `ta` = a + b c by algebraic equivalence.
FEEDBACK: 1 or 0, no specific messages. Penalty 0.5. The worked solution multiplies corresponding entries and adds them.
KEYWORDS: dot product of vectors; integer arithmetic, dot product, scalar product, vectors, components, vector algebra

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
