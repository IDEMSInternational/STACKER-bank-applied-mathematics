GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Power-Series-Solution-for-a-Given-Differential-Equation.xml (not stated)

DESCRIPTION: 13 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box; (6) one algebraic box; (7) one algebraic box; (8) one algebraic box; (9) one algebraic box; (10) one algebraic box; (11) one algebraic box; (12) one algebraic box; (13) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 
(9) 
(10) 
(11) 
(12) 
(13) 

RANDOMIZATION: - A: integer -4..4, not 0
- B: integer -4..4, not 0, A
- C: integer -4..4, not 0, A, B
- D: integer -4..4, not 0, A, B, C

ANSWER TESTS: Part 1: algebraic answer box; counts as right: has the property: sa1; right answer y = sum(a[n]*x^n,n,0,inf)
Part 2: algebraic answer box; counts as right: has the property: sa1; right answer n>=2
Part 3: algebraic answer box; counts as right: has the property: sa1; right answer setify(tacoeffvals)
Part 4: algebraic answer box; counts as right: has the property: sa1; right answer expand(ev(gs,coeffvals))
Part 5: algebraic answer box; counts as right: has the property: sa1; right answer y = C_1*y11 + C_2*y22
Part 6: algebraic answer box; counts as right: has the property: sa1; right answer 'diff(y,x) = sum(n*a[n]*x^(n-1),n,1,inf)
Part 7: algebraic answer box; counts as right: has the property: sa1; right answer 'diff(y,x,2) = sum(n*(n-1)*a[n]*x^(n-2),n,2,inf)
Part 8: algebraic answer box; counts as right: has the property: sa1; right answer ev(de,ys,y1,y2)
Part 9: algebraic answer box; counts as right: has the property: sa1; right answer t1+t2+t3+newt4 = 0
Part 10: algebraic answer box; counts as right: has the property: sa1; right answer lhs(cfx0) + lhs(cfx1)*x + cfxn0 = 0
Part 11: algebraic answer box; counts as right: has the property: sa1; right answer setify([cfx0,cfx1])
Part 12: algebraic answer box; counts as right: has the property: sa1; right answer setify([coeffsolx0,coeffsolx1])
Part 13: algebraic answer box; counts as right: has the property: sa1; right answer solve(cfxn = 0,a[n+2])[1]

FEEDBACK: Part 1: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 2: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `n>=2`, scores 0.025
Part 3: mistake `setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 4: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `expand(ev(gs,coeffvals))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 5: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `y = C_1*y11 + C_2*y22`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 6: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 7: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 8: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 9: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 10: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 11: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 12: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `ans9 = solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Part 13: mistake `ans11 = setify(tacoeffvals)`, scores 0.1; mistake `SubstEquiv(ans12, expand(ev(gs,coeffvals)))`, scores 0.1; mistake `SubstEquiv(ans13, y = C_1*y11 + C_2*y22)`, scores 0.05; mistake `ans7 = setify([cfx0,cfx1])`, scores 0.1; mistake `ans8 = setify([coeffsolx0,coeffsolx1])`, scores 0.1; mistake `solve(cfxn = 0,a[n+2])[1]`, scores 0.075; mistake `ans10 = n>=2`, scores 0.025
Marking: penalty 0.1; partial credit for named mistakes
