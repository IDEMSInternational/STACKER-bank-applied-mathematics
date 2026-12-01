GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Method-of-Order-Reduction-to-Find-Second-Solution-and-General-Solution-of-a-Seco.xml (not stated)

DESCRIPTION: 9 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box; (6) 2 algebraic boxes; (7) one algebraic box; (8) one algebraic box; (9) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 
(6)  (answer boxes: ans5, ans6) (may use the answer of part 2: follow-through)
(7) 
(8) 
(9) 

RANDOMIZATION: - a: integer 1..9
- b: integer -20..20, not -a, 0

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer y = v*rhs(y1)
Part 2: algebraic answer box; counts as right: has the property: sa0[1]; right answer y = ev(C_1*rhs(y1)+C_2*y22,simp)
Part 3: algebraic answer box; counts as right: any equivalent form; right answer 'diff(y,x)=2*x*v+x^2*'diff(v,x)
Part 4: algebraic answer box; counts as right: any equivalent form; right answer 'diff(y,x,2)=x^2*'diff(v,x,2)+4*x*'diff(v,x)+2*v
Part 5: algebraic answer box; counts as right: any equivalent form; right answer a*x^6*'diff(v,x,2)+(4*a+b)*x^5*'diff(v,x)=0
Part 6, box ans5: algebraic answer box; counts as right: has the property: sa0[1]; right answer w = 'diff(v,x)
Part 6, box ans6: algebraic answer box; counts as right: has the property: sa0[1]; right answer 'diff(v,x,2)='diff(w,x)
Part 7: algebraic answer box; counts as right: has the property: sa0[1]; right answer a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0
Part 8: algebraic answer box; counts as right: has the property: sa0[1]; right answer w = x^pw
Part 9: algebraic answer box; counts as right: has the property: sa0[1]; right answer y = rhs(y1)*vx

FEEDBACK: Part 1: mistake `ans4 = a*x^6*'diff(v,x,2)+(4*a+b)*x^5*'diff(v,x)=0`, scores 0.25
Part 2: mistake `ans7 = a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; mistake `y = ev(C_1*rhs(y1)+C_2*y22,simp)`, scores 0.2; mistake `y = ev(C_1*rhs(y1)+C_2*y22,simp)`, scores 0
Part 3: mistake `ans4 = a*x^6*'diff(v,x,2)+(4*a+b)*x^5*'diff(v,x)=0`, scores 0.25
Part 4: mistake `ans4 = a*x^6*'diff(v,x,2)+(4*a+b)*x^5*'diff(v,x)=0`, scores 0.25
Part 5: mistake `a*x^6*'diff(v,x,2)+(4*a+b)*x^5*'diff(v,x)=0`, scores 0.25
Part 6: box ans5: mistake `ans7 = a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; box ans5: mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0.2; box ans5: mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0; box ans6: mistake `ans7 = a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; box ans6: mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0.2; box ans6: mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0
Part 7: mistake `a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0
Part 8: mistake `ans7 = a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0
Part 9: mistake `ans7 = a*x^6*'diff(w,x)+(4*a+b)*x^5*w=0`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0.2; mistake `SubstEquiv(ans10, y = ev(C_1*rhs(y1)+C_2*y22,simp))`, scores 0
Marking: penalty 0.1; partial credit for named mistakes; follow-through
