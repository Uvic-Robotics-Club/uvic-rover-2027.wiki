## IK: Decoupled 3-Joint Solve

**Decision:** IK solves for only the turret, shoulder and elbow. The wrist and hand stay at their current angles and are treated as a rigid extension of the forearm.

**Why:**
- These three joints set where the tool tip is in space, and the wrist mostly sets the gripper's orientation.
- Three joints for three position constraints (x, y, z) gives one solution per elbow branch. With all six joints free there are infinitely many solutions, and the solver would let the wrist drift unpredictably.
- The operator keeps direct, predictable control of gripper orientation.
- A smaller problem is faster and converges more reliably.

## IK: Levenberg–Marquardt (LMA) Solver

**Decision:** Use KDL's `ChainIkSolverPos_LMA` instead of its Newton–Raphson solvers (`ChainIkSolverPos_NR` / `_NR_JL`).

**Why:**
- LMA takes per-axis weights, so we can solve for position only (`[1,1,1,0,0,0]`). The Newton–Raphson solvers always try to match the full 6D pose, which a 3-joint chain generally can't do.
- LMA's damping keeps it stable near singularities, where Newton–Raphson steps can blow up.
- `_NR_JL` handles joint limits by clamping, which moves the tool tip. We want to reject out-of-limit solutions, so we check limits ourselves after solving.

## IK: KDL over trac_ik or MoveIt

**Decision:** Use KDL directly.

**Why:**
- KDL ships with ROS 2 and builds the kinematic chain straight from the URDF, so nothing is hard-coded and URDF changes carry over automatically.
- **trac_ik** mainly improves success rates on hard, redundant 6+ joint problems by running several solvers in parallel. Our 3-joint, position-only problem already converges reliably with KDL, so it would add a dependency for little gain.
- **MoveIt** is a full motion-planning framework that needs an SRDF, planning configs and controller setup. That's too much for real-time jogging right now. Maybe a future consideration for when we need collision-aware motion planning, full 6-DOF pose control or trajectory execution.
