GOAL: (the authors' description, for now) This question involves finding the foci of a hyperbola with given vertices and eccentricity. Part (a) asks to determine the foci, and part (b) involves checking if specific points lie on the hyperbola.
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Graph-Analysis-Hyperbola-and-Intersecting-Lines-with-B-0.xml (not stated)

DESCRIPTION: 8 parts: (1) one algebraic box; (2) one dropdown box; (3) 3 algebraic boxes; (4) one algebraic box; (5) 2 boxes (algebraic, dropdown); (6) one algebraic box; (7) one algebraic box; (8) one dropdown box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3)  (answer boxes: ans2, ans3, ans3a) (may use the answer of part 1: follow-through)
(4) 
(5)  (answer boxes: ans5, ans6)
(6)  (may use the answer of part 2: follow-through)
(7) 
(8) 

RANDOMIZATION: - ta_6: random_permutation([["hyperbola", true],["ellipse", false],["circle", false],["two intersecting lines", false]])
- var_B: integer 1..5
- var_F: integer -5..5 step 1
- ta_hyp: random_permutation([["hyperbola", true],["ellipse", false],["circle", false],["two intersecting lines", false]])
- ta_line: random_permutation([["hyperbola", false],["ellipse", false],["circle", false],["two intersecting lines", true]])
- ta_10: random_permutation([["hyperbola", false],["ellipse", false],["circle", false],["two intersecting lines", true]])

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer 1
Part 2: dropdown answer box; counts as right: the right option
Part 3, box ans2: algebraic answer box; counts as right: any equivalent form; right answer B
Part 3, box ans3: algebraic answer box; counts as right: any equivalent form; right answer -F
Part 3, box ans3a: algebraic answer box; counts as right: any equivalent form; right answer 0
Part 4: algebraic answer box; counts as right: any equivalent form; right answer B^2
Part 5, box ans5: algebraic answer box; counts as right: has the property: hyper_cor; right answer (-x/B)+((F/B)/(x))
Part 5, box ans6: dropdown answer box; counts as right: the right option
Part 6: algebraic answer box; counts as right: any equivalent form; right answer 0
Part 7: algebraic answer box; counts as right: any equivalent form; right answer (-1/B)*x
Part 8: dropdown answer box; counts as right: the right option

FEEDBACK: Part 5: box ans5: mistake `(-x/B)+((F/B)/(x))`, scores 0.5; box ans5: mistake `ans6 = mcq_correct(ta_6)[1]`, scores 0.5
Part 6: mistake `ans8 = (-1/B)*x`, scores 0.4; mistake `ans10 = mcq_correct(ta_10)[1]`, scores 0.3
Part 7: mistake `(-1/B)*x`, scores 0.4; mistake `ans10 = mcq_correct(ta_10)[1]`, scores 0.3
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
