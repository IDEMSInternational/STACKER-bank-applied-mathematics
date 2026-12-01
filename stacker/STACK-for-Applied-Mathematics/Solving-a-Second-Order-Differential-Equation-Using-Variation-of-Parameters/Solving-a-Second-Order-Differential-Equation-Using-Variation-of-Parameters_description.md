GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Solving-a-Second-Order-Differential-Equation-Using-Variation-of-Parameters.xml (not stated)

DESCRIPTION: 5 parts: (1) 2 algebraic boxes; (2) one algebraic box; (3) 2 algebraic boxes; (4) one algebraic box; (5) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans1, ans2)
(2) 
(3)  (answer boxes: ans4, ans5)
(4) 
(5) 

RANDOMIZATION: - a: rand_with_prohib(-2*rv,2*rv,[0])/rand_with_prohib(-2*rv,2*rv,[0])
- n: one of 3, 4, 5

ANSWER TESTS: Part 1, box ans1: algebraic answer box; counts as right: has the property: sa[1]; right answer y = y1
Part 1, box ans2: algebraic answer box; counts as right: has the property: sa[1]; right answer y = y2
Part 2: algebraic answer box; counts as right: has the property: sa[1]; right answer a0
Part 3, box ans4: algebraic answer box; counts as right: has the property: sa[1]; right answer expand(-integrate(comfac*y2,x))
Part 3, box ans5: algebraic answer box; counts as right: has the property: sa[1]; right answer expand(integrate(comfac*y1,x))
Part 4: algebraic answer box; counts as right: any equivalent form; right answer y_p=yp
Part 5: algebraic answer box; counts as right: any equivalent form; right answer y=yh+yp

FEEDBACK: Part 4: mistake `SubstEquiv(sa, k_1*y1+k_2*y2), where sa: ev(rhs(ans7)-yp,simp:true)`, scores 0.3
Part 5: mistake `SubstEquiv(sa, k_1*y1+k_2*y2), where sa: ev(rhs(ans7)-yp,simp:true)`, scores 0.3
Marking: penalty 0.1; partial credit for named mistakes
