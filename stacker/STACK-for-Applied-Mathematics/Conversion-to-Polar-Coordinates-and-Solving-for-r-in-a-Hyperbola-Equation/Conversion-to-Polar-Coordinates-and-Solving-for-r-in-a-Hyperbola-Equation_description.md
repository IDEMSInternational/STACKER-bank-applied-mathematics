GOAL: Rewrite a rectangular hyperbola aa(x² − y²) = aa·bb² in polar form and solve for r using cos 2θ.
DESCRIPTION: Step 1: the student types the hyperbola's equation after substituting x = r cos θ and y = r sin θ (an equation in r and theta). Step 2: the student types r = ±bb·sqrt(sec(2θ)), using +- for ±.
STRUCTURE: Two steps shown together, each with its own tree; step 2 is not marked from step 1.
RANDOMIZATION: `aa` is an integer 2 to 6, `bb` 2 to 12, and `cc` = bb².
ANSWER TESTS: Step 1: `ta_1` = aa r² cos²θ − aa r² sin²θ = aa·cc, as an equation under algebraic equivalence. Step 2: ±sqrt(cc·sec 2θ), matched up to order of terms (EqualComAss); the equivalent ± forms with 1/cos 2θ, 1/(1 − 2 sin²θ) or 1/(2 cos²θ − 1) also get the full mark.
FEEDBACK: In step 2 each accepted form gets a "Well done for giving your answer in terms of ..." message. Only the positive root, or only the negative root, in any of the four forms scores 0.5, with a reminder to include both signs. Penalty 0.1. The worked solution substitutes, uses cos²θ − sin²θ = cos 2θ and solves r² = cc·sec 2θ.
KEYWORDS: polar substitution with x as r times cosine and y as r times sine, cos 2theta identity, secant, square roots with both signs, polar equation, hyperbola, polar coordinates, double angle, secant, solve for r, conic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
