This page describes how the arm's inverse kinematics (IK) is implemented in the `rover_arm` ROS 2 package: what it solves, how it uses KDL, how a Cartesian command turns into joint commands, and where its limits are.

For the underlying concepts (forward vs. inverse kinematics, the Jacobian, singularities, multiple solutions), see [Kinematics Fundamentals](kinematics-fundamentals).

# Overview

The IK solver takes a target **position** (XYZ, metres, in `base_link`) for the arm's tool tip and returns the joint angles that put the tool tip there.

| Property | Value |
| -------- | ----- |
| Library | KDL (Orocos Kinematics and Dynamics Library) |
| Solver | Levenberg–Marquardt (`ChainIkSolverPos_LMA`) |
| Chain | `base_link` → `tool_tip` (6 revolute joints) |
| Joints solved | turret, shoulder, elbow (+ wrist pitch as a fallback) |
| Constraint | Position only. Orientation is not enforced. |
| Accept threshold | Solved tool tip must be within 5 mm of the target |
| Rate | 20 Hz (same as the feedback rate of `arm_control_node`) |

The solver is a plain C++ class (`rover_arm::IKSolver`), not a ROS node. It is owned and called by `arm_control_node`.

| File | Purpose |
| ---- | ------- |
| `include/ik_solver.hpp`, `src/ik_solver.cpp` | The `IKSolver` class |
| `src/arm_control_node.cpp` | Receives IK targets, interpolates, calls the solver, sends results to the HAL |
| `scripts/terminal_input_node.py` | Keyboard input for IK mode and jog mode |
| `urdf/rover_arm.urdf` | Defines the kinematic chain, joint limits and the `tool_tip` frame |
| `test/test_ik_solver.cpp` | gtests for the solver |

# The Tool Tip

IK positions a point called `tool_tip`, not the last link of the arm. `tool_tip` is a fixed frame added to the URDF, 0.22 m along the end effector's −x axis, at the fingertips of the gripper:

```xml
<joint name="tool_tip_joint" type="fixed">
  <origin xyz="-0.22 0 0" rpy="0 0 0" />
  <parent link="end_effector" />
  <child link="tool_tip" />
</joint>
```

It sits on the hand roll axis, so rotating `hand_joint` does not move it. It shows up in RViz as a small red sphere. 

# How KDL Is Used

KDL is the kinematics library ROS has used for a long time. Four pieces to it get used:

| KDL component | What we use it for |
| ------------- | ------------------ |
| `kdl_parser::treeFromString` | Convert the URDF (from the `robot_description` parameter) into a `KDL::Tree` |
| `KDL::Tree::getChain` | Extract the serial chain from `base_link` to `tool_tip` |
| `KDL::ChainFkSolverPos_recursive` | Forward kinematics: joint angles → tool tip position |
| `KDL::ChainIkSolverPos_LMA` | Numerical IK: tool tip position → joint angles |

Because everything is built from the URDF at startup, **changing the URDF changes the IK automatically**. No link lengths or offsets are hard-coded in the solver.

LMA is an iterative solver. It starts from an initial guess (it uses the arm's current joint angles) and repeatedly adjusts the joints to reduce the error between the tool tip and the target. It accepts a 6-element weight vector `[x, y, z, rx, ry, rz]`. For our case, we use `[1, 1, 1, 0, 0, 0]`, which tells it to ignore orientation entirely.

Solver settings (in `IKSolver::solveWith`):

| Parameter | Value | Meaning |
| --------- | ----- | ------- |
| Convergence tolerance | 1e-5 m | Stop when the tool tip is this close |
| Max iterations | 500 | A 3–4 joint solve converges in a handful |
| Min joint increment | 1e-15 | Give up if the solver stops making progress |

KDL references:
- [KDL API docs](https://docs.orocos.org/kdl/overview.html)
- [kdl_parser (ROS 2)](https://github.com/ros/kdl_parser)

# Solver Design

## Decoupled IK: only three joints are solved

The arm has 6 joints, but IK only solves for the first three: **turret, shoulder and elbow**. Wrist roll, wrist pitch and hand are held at their current angles and treated as a rigid extension of the forearm.

The operator controls gripper orientation directly with the wrist joints, and IK moves the tool tip to the commanded XYZ.

**How it's implemented:** for each solve, `buildIkChain()` creates a temporary copy of the chain in which every joint that isn't being solved is replaced by a *fixed* segment posed at its current angle. LMA only sees the free joints. This copy is rebuilt every solve, because the locked wrist joints may have moved since the last tick.

## Reach assist

With the wrist held fixed, some targets near the edge of the workspace can't be reached. If the 3-joint solve fails, the solver **retries once with wrist pitch also free**. Near full extension of the arm, this lets it straighten the gripper to reach further.

The wrist pitch stays wherever the assist left it. It doesn't spring back afterwards. That means operators will have to manually adjust the wrist pitch once more when continuing use of IK in a different position.

## Validating a solution

LMA "converging" does not mean the answer is usable. Every result is checked before it is returned:

1. **Position check:** run FK (forward kinematics) on the result. If the tool tip is more than 5 mm from the target, reject it (`OUT_OF_REACH`).
2. **Joint limit check:** if any solved joint is outside its URDF limits, reject it (`OUT_OF_REACH`). Solutions are **rejected, not clamped**, because clamping one joint moves the tool tip somewhere else.

Joint limits come from the URDF via `load_joint_limits()`. If a joint has no limits, the solver falls back to [−π, π] and logs a warning.

## Result codes

`IKSolver::solve()` returns one of:

| Result | Meaning |
| ------ | ------- |
| `SUCCESS` | Solution found. Only the joints IK moved are returned (3, or 4 if reach assist was used). |
| `NOT_READY` | The solver failed to initialize (empty or invalid URDF, or chain not found). |
| `BAD_INPUT` | The current joint state passed in doesn't have 6 entries. |
| `SOLVER_FAILED` | LMA returned an error. Codes −100/−101 usually mean the target is beyond reach; −5 means it hit max iterations. |
| `OUT_OF_REACH` | LMA converged, but the result was too far from the target or violated a joint limit. |

On failure the result list is empty, so no joints are commanded. Failures are logged as warnings, throttled to once per second (a target pushing against a limit can fail every tick).

# How an IK Command Flows

1. An input source publishes a target on `/arm/cmd_ik_pose` (`geometry_msgs/PoseStamped`). Only the position is used.
2. `arm_control_node` stores it as the active goal. A new goal replaces the old one.
3. Every tick (20 Hz), the node:
   - computes the current tool tip position with FK,
   - moves an intermediate target **at most 5 mm** from the current tool tip toward the goal,
   - solves IK for that intermediate target, using the current joint angles as the initial guess.
4. Only the joints IK solved for are sent to the HAL. The wrist and hand stay under operator control and may be mid-motion.
5. The goal ends when:
   - the final target has been solved and commanded (or the tool tip is already within 1 mm),
   - IK fails **5 times in a row**, or
   - any `/arm/cmd_joint` or `/arm/cmd_joint_relative` command arrives (a direct joint command always overrides IK).

**Why interpolate in 5 mm steps?** The solver starts from the current joint angles. Small steps keep each solve close to that guess, so the arm moves in a roughly straight line and stays on the same elbow branch instead of jumping to a different solution.

## Topics

| Topic | Type | Direction | Data |
| ----- | ---- | --------- | ---- |
| `/arm/cmd_ik_pose` | `geometry_msgs/PoseStamped` | in | Tool tip target XYZ (m) in `base_link` |
| `/arm/end_effector_pose` | `geometry_msgs/PoseStamped` | out | Current tool tip XYZ from FK, published at 20 Hz |
| `/arm/ik_status` | `std_msgs/String` | out | `IK OK` or `IK failed: <reason>` after each solve |
| `/arm/joint_states` | `sensor_msgs/JointState` | out | Current joint positions; used as the IK initial guess |

# Using IK

Start the arm and RViz, then the terminal input node in a second terminal:

```bash
ros2 launch rover_arm display.launch.py            # backend:=sim (default)
ros2 run rover_arm terminal_input_node.py
```

In the terminal node:
- `mode ik`, then type an XYZ target in metres. The arm moves the tool tip there.
- `mode jog`, then hold keys to move the tool tip continuously along x, y and z. The jog target starts from the current `/arm/end_effector_pose`, and the step size can be adjusted while jogging. The wrist and hand can also be moved from jog mode. ESC exits.
- `home` moves to the calibrated home pose in `config/config.yaml`. `calibrate` saves the current pose as home.

Start IK and jogging from a **bent** pose like home, not with all joints at zero. With the arm fully upright it is at a singularity, and the solver has trouble choosing a direction.

To see per-solve debug logs:

```bash
ros2 run rover_arm arm_control_node --ros-args --log-level arm_control_node.IKSolver:=debug
```

# Testing

`test/test_ik_solver.cpp` builds the solver from the installed URDF, the same way `arm_control_node` does. It covers:

| Test | Checks |
| ---- | ------ |
| `ChainBuildsWithAllJoints` | The chain parses and has 6 joints |
| `ForwardKinematicsRejectsWrongSize` / `SolveRejectsWrongSizeInitialGuess` | Bad input is rejected |
| `RoundTripFromNearbyGuess` | 200 random poses: FK → perturb guess → IK must succeed within 5 mm, never move `hand_joint`, and not flip elbow branch |
| `JogFromHomeAlongEachAxis` | Stepping 5 mm at a time from home gets at least 100 mm of travel in each of ±x, ±y, ±z |
| `UnreachableTargetFailsWithEmptyResult` | A far-away target fails and commands nothing |

```bash
colcon test --packages-select rover_arm && colcon test-result --verbose
```

# Known Limitations

- **Orientation is not controlled.** IK only positions the tool tip. Gripper orientation comes from wherever the operator put the wrist (and reach assist may change wrist pitch).
- **Joint speed near the edge of reach.** Each tick moves the target a fixed 5 mm in Cartesian space. Near full extension a 5 mm step can need up to ~0.14 rad of joint motion per tick (~2.8 rad/s), more than the 1 rad/s joint speed limit in the simulator, so the arm lags behind the target. A velocity-based control mode is planned.
- **`frame_id` is ignored.** Targets are always treated as being in `base_link`, whatever the message header says.
- **Joint states are matched by order, not by name.** `/arm/joint_states` must list joints in HAL order: turret (0), shoulder (1), elbow (2), wrist roll (3), wrist pitch (4), hand (5).
- **Singularities.** Near the fully upright pose, small target changes can need large joint motions or fail to solve.

# Future Work

- Run IK on the real arm through the CAN backend (see [Hardware Integration](arm-system-hardware-integration)).
- Velocity-based Cartesian control to fix lag near the edge of reach.
- Optional orientation control for tasks that need a specific gripper angle.
- Xbox controller as an input source alongside the terminal node.
- Honour `frame_id` on incoming targets (e.g. targets from perception in a camera frame).
