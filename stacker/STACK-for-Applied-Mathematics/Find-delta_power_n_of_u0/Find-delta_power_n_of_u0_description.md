GOAL: State how the forward difference operator and the shift operator are related, then use a vanishing fifth difference to fill a missing value in a table.
DESCRIPTION: First box: the relation between Delta and E as an equation (Delta typed as Delta), i.e. E = 1 + Delta. Then a table gives the population of a city for the years 1941 to 1991 in steps of 10, with one entry replaced by a; second box: the value of a.
STRUCTURE: Two boxes shown together, marked separately by `prt1` and `prt2`, one mark each.
RANDOMIZATION: A shift `coef` (from about -32 to 36) is added to the base values 363, 391, 421, 445, 467, 501; which entry is missing (the first, fourth or last) is chosen at random.
ANSWER TESTS: Box 1: E = 1 + Delta, any equivalent equation. Box 2: the a that makes y5 - 5y4 + 10y3 - 10y2 + 5y1 - y0 = 0, any equivalent form; failing that, a decimal that agrees with it to exactly 2 decimal places (NumDecPlaces) also earns the mark.
FEEDBACK: No mistake is recognised. The decimal-places route shows a stray "]" as its message. A worked solution uses Delta = E - 1, expands (E - 1)^5 binomially and solves for a.
KEYWORDS: finite differences; shift operator E; forward difference operator; binomial expansion; estimating a missing term, finite differences, shift operator, forward difference, missing value, interpolation, population, numerical methods

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
