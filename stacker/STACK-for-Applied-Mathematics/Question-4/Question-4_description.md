GOAL: (none)
Source: applied-mathematics/top/STACK-for-Applied-Mathematics/Question-4.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - aa: integer -5..5, not 0
- y: one of aa, -aa
- z: integer -7..7 step 1

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer 1
Part 2: algebraic answer box; counts as right: any equivalent form; right answer if quad="fourth quadrant" then fourth_quad else (if quad="first quadrant" then first_quad else (if quad="third quadrant" then third_quad else second_quad))
Part 3: algebraic answer box; counts as right: any equivalent form; right answer rand_with_step(-7,7,1)

FEEDBACK: Part 1: mistake `ans2 = if quad="fourth quadrant" then fourth_quad else (if quad="first quadrant" then first_quad else (if quad="third quadrant" then third_quad else second_quad))`, scores 0; mistake `ans3 = rand_with_step(-7,7,1)`, scores 0
Part 2: mistake `if quad="fourth quadrant" then fourth_quad else (if quad="first quadrant" then first_quad else (if quad="third quadrant" then third_quad else second_quad))`, scores 0; mistake `ans3 = rand_with_step(-7,7,1)`, scores 0
Part 3: mistake `ans2 = if quad="fourth quadrant" then fourth_quad else (if quad="first quadrant" then first_quad else (if quad="third quadrant" then third_quad else second_quad))`, scores 0; mistake `rand_with_step(-7,7,1)`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
