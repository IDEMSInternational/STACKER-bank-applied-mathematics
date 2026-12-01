GOAL: Rewrite a shifted sphere and a cone in spherical coordinates (ρ, φ, θ).
DESCRIPTION: (i) A sphere (x − x0)² + (y − y0)² + (z − z0)² = R²; the student enters it as ρ = (an expression in φ and θ). (ii) A cone z = sqrt(a²x² + a²y²); the student enters φ = (a constant), in terms of π. A hint gives x, y, z in spherical form.
STRUCTURE: Two parts shown together, each with its own tree; (ii) is not marked from (i).
RANDOMIZATION: `x0`, `y0`, `z0` are integers from −5 to 5; R = |x0 + y0 + z0|; `a` is one of sqrt(3)/3, 1, sqrt(3).
ANSWER TESTS: (i) `ta1`: ρ = 2 sin φ (x0 cos θ + y0 sin θ) + 2 z0 cos φ, as an equation under algebraic equivalence. (ii) `ta2`: φ = atan(a), as an equation.
FEEDBACK: (i) Recognised mistakes, all scoring 0 with a short message: φ and θ swapped, the factor 2 lost, a stray ρ in the x-y terms or in the z term, the right side given without "ρ =". (ii) Stopping at cos φ = a sin φ gets 0.25; giving atan(a) without "φ =" gets 0. Penalty 0.1. The worked solution expands, substitutes and simplifies both.
KEYWORDS: spherical coordinates, substitution, expanding squares, dividing by rho, tangent and arctangent, spherical coordinates, rho, phi, theta, sphere, cone, coordinate conversion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
