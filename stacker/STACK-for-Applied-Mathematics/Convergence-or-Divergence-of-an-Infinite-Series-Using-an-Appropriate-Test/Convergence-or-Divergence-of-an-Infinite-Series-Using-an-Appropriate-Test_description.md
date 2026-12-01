GOAL: Decide whether a series of factorials over powers converges, by choosing the ratio test and carrying it through.
DESCRIPTION: The series Σ (cc n + dd)!/aa^(bb n) from n = 1 is shown. The student picks a test from a drop-down, types the expression whose limit is taken, types what it simplifies to, gives the limit's value, and picks a conclusion from a drop-down. That makes five boxes in a table.
STRUCTURE: One tree `prt1` marks all five boxes in sequence, 0.2 each. The chain stops at the first wrong answer in box 1, 2 or 4, so the later boxes are then not marked.
RANDOMIZATION: `aa` is an integer 2 to 6, `bb` 1 to 5, `cc` 1 to 3, `dd` 1 to 5. The order of the seven test options and of the five conclusion options is shuffled.
ANSWER TESTS: Test: "Ratio test" only. Limit expression: `limexp` = a[n+1]/a[n], a literal symbolic ratio. Simplified ratio: `rattexpsimp`, the product of the cc factors after the factorial cancels, over aa^bb, any equivalent form. Value: inf. Conclusion: "diverges". The series always diverges.
FEEDBACK: Ticks and crosses only, with the student's entry echoed; 0.2 per correct box. There is no worked solution. Penalty 0.1.
KEYWORDS: infinite series, ratio test, factorials, limits at infinity, convergence and divergence, series, convergence, divergence, ratio test, factorial, limit, infinite sum

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
