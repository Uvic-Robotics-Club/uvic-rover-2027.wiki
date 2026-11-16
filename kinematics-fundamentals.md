Kinematics in Robotics is vital to understand. The use of kinematics in this club is for the rover arm, where we make use of Inverse Kinematics to solve the movement of individual joints to move the gripper to a specific location in 3D space.

The following image is a great reference for Forward and Inverse Kinematics, which will be discussed further down.

<img width="850" height="400" alt="image" src="https://github.com/user-attachments/assets/6c0193bc-9fc5-4703-9538-348ecad30a56" />
 


But before discussing Inverse Kinematics, there are a few definitions and topics that needed to be covered first.

**Some definitions:**
- DOF: Degrees of Freedom for a given object.
- Reference Frame: Static coordinate system from which translations and rotations are based on.
- Link: Single rigid body.
- Joint: Connection between links.
- Constraints: Limitations on movement.

# Forward Kinematics
In terms of a robotic arm, if given the joint angles, where is the end-effector positioned?

This is the "easy" direction per se because we have a chain of links and joints, where the angles are given (N joints) and when placed in the FK equation, we are solving for a singular position. There is no guessing as the position can only be 1 solution. There is a unique answer.

The math gets dense with vectors, matrices and transformations (since the angles of the robot arm "transform" the coordinate frames of each link). Therefore the math won't be discussed here. Just know that one **set** of joint angles finds **one** end-effector pose (x, y, z).

# Inverse Kinematics
In terms of a robotic arm, given a desired end-effector position/orientation, what joint angles do we need?

Based on the question, it is obvious this is harder to solve. There is no unique solution as the joints could be in a number of configurations to create the desired end-effector position. 

There are several approaches:
- Analytical/closed form: Derive exact equations. Only possible for specific geometrices.
- Numerical/Iterative: Start with a guess, use the Jacobian to step toward the solution. It is slower and CAN fail to converge to the solution.
- Geometric: Use trigonometry and geometry directly. Only applicable to simple arms.

### Multiple Solutions
As mentioned above, there are no unique solutions for IK when only given a desired end-effector position. This could result in thousands of solutions where the IK solver would have to pick one using heuristics like "closest to current pose" or "prefer elbow-up" or some other heuristic. It can be hard to define the more joints you are trying to solve for.

### The Jacobian
