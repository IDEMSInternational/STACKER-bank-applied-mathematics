GOAL: The student builds the combined UC set for y'' + m^2·y = F, where a plain trigonometric term resonates at frequency m and a polynomial-times-trigonometric term has another frequency.
DESCRIPTION: The student is shown y'' + m^2·y = c1·x^n·f(ax) + c2·f(mx), with f either sin or cos, and types the combined UC set into one algebraic box, as a set.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: `m1` is an integer from -8 to 8, not 0, and b = m1. `a` is from -8 to 8, meant to avoid `m1` and `m2`. `c1` and `c2` are from 1 to 20, `n` is from 2 to 4, and `f` is sin or cos. Branches handle a = 0.
ANSWER TESTS: The key `ypset` is {x^k·sin(|a|x), x^k·cos(|a|x), k = 0..n}, or {1, x, ..., x^n} when a = 0 and f = cos, or nothing from that term when a = 0 and f = sin. To this it adds x·sin(|m|x) and x·cos(|m|x) for the resonant term. Any equivalent set, in any order, is accepted (AlgEquiv).
FEEDBACK: A wrong answer that contains sin(|m|x) or cos(|m|x) unmodified gets 0 and a message about multiplying by the lowest power of x. There is no worked solution.
KEYWORDS: method of undetermined coefficients; homogeneous solutions sin(mx) and cos(mx); modification by a power of x; UC sets for x^n times sine or cosine, undetermined coefficients, UC set, sine, cosine, resonance, differential equation, oscillator

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
