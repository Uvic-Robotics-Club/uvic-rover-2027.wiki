
# 3 Joint Solver
The IK solver solves for only 3 joints (turret, shoulder, elbow). The main reason is that these joints control the vast majority of movement in 3D space. By limiting the joints, it also makes the solver faster and more reliable.

Why:
- Three joints for three position constraints (x, y, z) means the solution is **unique for a given elbow branch**. With all six joints free, there are infinitely many solutions and the solver would let the wrist drift around unpredictably.
- The operator keeps direct, predictable control of the gripper's orientation.
- Solving for fewer joints is faster and more reliable.