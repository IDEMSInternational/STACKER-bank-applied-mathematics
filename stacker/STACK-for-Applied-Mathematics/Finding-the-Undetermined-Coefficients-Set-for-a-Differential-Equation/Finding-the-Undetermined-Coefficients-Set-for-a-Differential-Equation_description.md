GOAL: The student builds the combined UC set for y'' + m^2·y = F, where F mixes x^n times a sine or cosine at the natural frequency with a second trigonometric term.
DESCRIPTION: The student is shown y'' + m^2·y = c1·x^n·f(mx) + c2·f(bx), with f either sin or cos, and types the combined UC set into one algebraic box, as a set.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `m1` is an integer from -8 to 8, not 0. `b` is from -8 to 8, not `m1`. `c1` and `c2` are from 1 to 20, `n` is from 2 to 4, and `f` is sin or cos at random. Branches handle b = 0 and the case f = sin with |b| = |m|.
ANSWER TESTS: The key `ypset` holds x^(k+1)·sin(|m|x) and x^(k+1)·cos(|m|x) for k = 0..n, plus the set for the second term: {1} for cos with b = 0, nothing for sin with b = 0 or sin with b = -m, and otherwise sin(|b|x) and cos(|b|x). Any equivalent set, in any order, is accepted (AlgEquiv).
FEEDBACK: A wrong answer that contains sin(|m|x) or cos(|m|x) unmodified gets 0 and a message: these solve the homogeneous equation, so multiply by the lowest power of x. There is no worked solution.
KEYWORDS: method of undetermined coefficients; homogeneous solutions sin(mx) and cos(mx); modification by a power of x; UC sets for x^n times sine or cosine, undetermined coefficients, UC set, sine, cosine, resonance, differential equation, oscillator

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
