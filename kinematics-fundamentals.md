Kinematics is the study of motion (Physics). In the topic of Robotics, it is the geometry of a mechanical system and how it changes over time without worrying about the forces that cause it.

For the rover arm, kinematics answers two practical questions:
- Given where all the joints are currently pointing, where is the gripper?
- Given where we want the gripper to go, how should each joint move to get there?

These two questions are called Forward Kinematics and Inverse Kinematics. These are the foundation of how the arm is controlled in software.

The image below is a useful reference for the two directions of kinematics, and each is covered further down this page.

<img width="850" height="400" alt="image" src="https://github.com/user-attachments/assets/6c0193bc-9fc5-4703-9538-348ecad30a56" />
 

# Key Definitions

- **Degrees of Freedom (DOF)**: The number of independent ways a body can move. A door hinge has 1 DOF. The rover arm has one DOF per joint (6 DOF).
- **Reference Frame**: A fixed coordinate system (x, y, z axes) from which all positions and orientations are measured. The arm's base sits at the origin of the world frame.
- **Link:** A single rigid body. In our rover arm, it's the physical segments between the joints.
- **Joint**: The connection between two links that allows relative motion.
- **End-Effector**: The tip of the arm. In our case, it's the gripper. 
- **Constraints**: Limitations on movement, such as joint angle limits (a joint cannot rotate past 180°).

# Forward Kinematics
**The question:** Given the joint angles of the arm, where is the end-effector?

This is considered the "easy" direction. Why? You have a chain of links and joints where each joint has a known angle and you work your way from the base to the tip, multiplying coordinate transforms at each step. The result is ALWAYS a single, unique end-effector position and orientation.

**Why it matters?** FK is used in simulation when we want to draw the arm in a 3D space, in collision checks, or just to report where the gripper current is. Additionally, FK is used as a building block inside IK solvers.

FK uses transformation matrices to chain together the effect of each joint angle. The standard method is called Denavit-Hartenberg (DH) convention, which assigns a coordinate frame to each link using four parameters per joint. The math is dense, but for a deep dive into it, just search "forward kinematics transformation matrices".

# Inverse Kinematics
**The question:** Given a desired end-effector position and orientation, what joint angles do we need?

This is the "hard" direction. Why? You are running FK in reverse. The challenge is taht for most robot configurations, there is no single correct answer and the answer could sometimes be out of reach. In other words, there is almost always more then one solution to this question.

**Why it matters?** IK is what makes the rover arm actually useful. When an operator commands "move the gripper to this point in space," (using a joystick) IK is what figures out how to rotate each of the arm's joints to get there. Without it, the operator would have to manually command individual joints which is extremely slow.

#### Solving Approaches
- **Analytical/closed form:** Derives exact algebraic equations for each joint angle. Very fast and exact but only works for specific arm gemetries. 
- **Numerical/Iterative:** Starts from a guess configuration, then uses the Jacobian (see below) to incremently adjust joint angles towards a target. Works for any robot geometry, but is slower and might converge to the wrong solution. This is the most common approach.
- **Geometric:** Solves for angles using trigonometry and geometry directly. Intuitive and fast but only practical for simple arms with few joints.

### Multiple Solutions
For most IK problems, there is more than one valid configuration that places the gripper at the target. For a simple 2-joint arm in 2D, there are typically two solutions: elbow-up and elbow-down. For a full 6-DOF arm, there can be up to 16 valid solutions for the same gripper pose.

**Why this is a problem?** The IK solver must pick one. Without guidance, it may choose a configuration that:
- Requires the arm to sweep through a wide arc, hitting an obstacle on the way
- Flips the arm to an awkward position far from where it currently is
- Exceeds a joint's angle limit at some point mid-motion

How solvers might choose:
- **Closest to current pose:** Choose whichever solution requires the least total joint movement from the current configuration. This is the safest default as it minimizes surprise motion.
- **Preferred configuration:** Define a bias (e.g., always prefer elbow-up) and choose the solution closest to that preference.
- **Weighted cost function:** Score each solution by some combination of distance, joint limits, and obstacle clearance, then pick the lowest-cost one.

The more joints the arm has, the harder it becomes to reason about all possible solutions, which is part of why numerical IK solvers are common since they explore the space incrementally rather than enumerating every possibility.

### The Jacobian
The Jacobian is a matrix that relates joint velocities to end-effector velocity. In other words, if each joint is rotating at some speed right now, how fast and in what direction is the gripper moving?

This is important for two main uses in the rover arm context:
- **Velocity-level IK (jogging):** When an operator uses a joystick to move the gripper incrementally in a straight line, the software needs to continuously compute which joint velocities will produce that straight-line gripper motion. The Jacobian (or its inverse) is applicable since it is computed fresh at every time step.
- **Singularity detection:** The Jacobian also reveals when the arm is approaching a singular configuration (see next section). Numerically, the Jacobian's determinant approaches zero near singularities, which serves as a warning signal.

### Singularities
A singularity is a configuration of the arm where it loses the ability to move the gripper in one or more directions, no matter how the joints move. The arm is not stuck since its joints can still rotate but those rotations can't produce certain end-effector motions. The gripper is momentarily "trapped" from moving in some direction.

**Why singularities are dangerous?** When a numerical IK solver tries to move the gripper through or near a singular configuration, it may command extremely high joint velocities to achieve a tiny gripper movement. This can cause violent, jerky arm motion or cause the solver to fail entirely.

#### Common Types
| Type | What it looks like |
| ---- | ------------------ |
| Boundary singularity | Arm fully extended or fully folded |
| Wrist singularity | Two or more wrist joint axes align |
| Elbow singularity | Upper and lower arm links align (straight line) |

How to handle this?
- **Path planning:** Route the arm's trajectory to avoid singular configurations entirely.
- **Damped Least Squares (DLS):** A modified Jacobian inversion method that gracefully slows down near singularities rather than commanding infinite joint speeds. This is the standard approach.
- **Detection and warning:** Monitor the Jacobian's condition number and alert the operator if the arm enters a near-singular region.

# Resources
- https://www.cs.cmu.edu/~16311/current/schedule/ppp/Lec17-FK.pdf
- https://faculty.cc.gatech.edu/~hic/4632B-07/kinematics-draft.pdf
- https://medium.com/@giulio.sistilli/understanding-forward-and-inverse-kinematics-in-robotics-26cf4e03d6cd
- https://medium.com/unity3danimation/overview-of-jacobian-ik-a33939639ab2
- https://www.cs.cmu.edu/~15464-s13/lectures/lecture6/iksurvey.pdf
- https://arxiv.org/html/2604.13405v1

