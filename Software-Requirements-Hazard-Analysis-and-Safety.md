# 6. Hazard Analysis and Safety Requirements
 
## 6.1 Objectives
- Stop all rover motion quickly and reliably from the base station, the controller, or the rover itself.
- Keep the arm within its mechanical limits and the drive within safe speeds at all times.
- Fail safe: any loss of communication, input, or software health results in a stopped rover, never continued motion.
- Validate all safety behaviour in simulation before hardware (see Simulation Readiness Gates in FR-1.1.3 and FR-2.1.3).
## 6.2 Hazard Analysis
 
Severity: **High** = injury risk or major hardware damage; **Medium** = minor damage or failed task; **Low** = degraded performance.
 
| ID   | Hazard                                   | Possible Cause                                                   | Effect                                              | Severity | Mitigation          |
|------|------------------------------------------|------------------------------------------------------------------|-----------------------------------------------------|----------|---------------------|
| HZ-1 | Rover cannot be stopped                  | Software E-Stop fails, node crash, radio link lost               | Uncontrolled motion; collision or injury            | High     | SR-1, SR-2          |
| HZ-2 | Unintended motion on startup or reset    | Stale commands, non-zero default values, E-Stop cleared remotely | Rover or arm moves without operator intent          | High     | SR-2, SR-6          |
| HZ-3 | Arm exceeds joint limits                 | Bad IK solution, operator input, encoder fault                   | Self-collision, gearbox/structure damage, pinching  | High     | SR-3                |
| HZ-4 | Excessive drive speed or acceleration    | Full-stick input, wrong scaling in `drive.yaml`, software bug    | Tip-over, collision, drivetrain damage              | High     | SR-4                |
| HZ-5 | Loss of base station communication       | Antenna range, interference, network failure                     | Rover continues last command                        | High     | SR-5                |
| HZ-6 | Controller disconnect                    | Wireless receiver dropout, unplugged controller                  | Last input held; uncontrolled motion                | High     | SR-5                |
| HZ-7 | Software hang or node crash              | Deadlock, unhandled exception, CPU overload                      | Commands frozen; motors hold last value             | High     | SR-5, SR-1          |
| HZ-8 | High-current electrical fault            | Motor stall, short circuit, wiring damage                        | Overheating, fire, component damage                 | High     | SR-1 (kill switch)  |
| HZ-9 | Operator mode confusion                  | Unclear UI, wrong mode active (arm vs drive, IK vs joint)        | Unexpected motion                                   | Medium   | SR-7                |
 
## 6.3 Safety Requirements
 
### SR-1 Emergency Stop (E-Stop)
- **SR-1.1** The rover shall support three independent E-Stop sources:
  1. **Controller:** a dedicated button on the Xbox controller.
  2. **Base station:** a terminal command and/or UI button that publishes to `/system/estop`.
  3. **Physical kill switch:** a button mounted on the rover that cuts main power (see SR-1.5).
- **SR-1.2** A software E-Stop (controller or base station) shall zero all drive and arm commands within ≤ 0.5 s.
- **SR-1.3** E-Stop shall apply to all subsystems at once (drive, arm, and autonomous navigation); there is no per-subsystem E-Stop.
- **SR-1.4** E-Stop status shall be published to `/diagnostics` and clearly displayed on the base station UI.
- **SR-1.5** **Physical kill switch (hardware):**
  - Built around an 80 A relay with two electrically isolated circuits:
    - **Control circuit (low current):** energizes the relay coil (inductor) through the kill switch button.
    - **Main circuit (high current):** the relay contacts carry power from the battery to the motors and electronics. Current flows only while the coil is energized.
  - Pressing the kill switch de-energizes the coil, opening the main circuit and removing power from the motors.
  - The kill switch shall work independently of all software and the onboard computer.
  - The kill switch shall be clearly labelled, easily reachable on the rover, and not blocked by the arm in any pose.
- **SR-1.6** Loss of power to the relay control circuit shall open the main circuit (fail-safe).
### SR-2 E-Stop Latching & Recovery
- **SR-2.1** Software E-Stop is latched: the rover stays stopped until explicitly cleared with `~/clear_estop`.
- **SR-2.2** Clearing E-Stop shall not resume motion by itself. All commands must return to neutral (zero) before new motion is accepted.
- **SR-2.3** Clearing E-Stop shall require a deliberate operator action (e.g., confirmation in the UI or a button combination), not a single accidental press.
- **SR-2.4** After the physical kill switch is reset, the rover shall start in the E-Stop state (see SR-6).
### SR-3 Arm Joint Limits
- **SR-3.1** Each joint shall have:
  - **Hard limits:** the physical/mechanical range of the joint.
  - **Soft limits:** a configurable range inside the hard limits, with a safety margin.
- **SR-3.2** Commands that would move a joint past its soft limit shall be clamped at the limit. Motion back toward the safe range shall still be allowed.
- **SR-3.3** Velocity and acceleration caps shall be enforced on every joint in both Joint mode and End-Effector (IK) mode.
- **SR-3.4** IK solutions that violate joint limits or cause self-collision shall be rejected with an operator message (see FR-1.3.3).
- **SR-3.5** All limits shall be defined in `arm.yaml` and checked when the arm node starts. Missing or invalid limits shall prevent the arm from enabling.
- **SR-3.6** Hitting a soft limit shall publish a warning to `/diagnostics`.
### SR-4 Drive Speed Limits
- **SR-4.1** Maximum linear and angular speeds shall be defined in `drive.yaml` and enforced in software regardless of input source (teleoperation or autonomous).
- **SR-4.2** Acceleration shall be rate-limited to prevent sudden starts, stops, and tip-over on slopes.
- **SR-4.3** Motor power shall be clamped within motor and motor-controller ratings (see FR-2.4.2).
- **SR-4.4** A reduced-speed mode shall be available for testing, tight spaces, and new operators.
- **SR-4.5** Speed limits shall not be changeable while the rover is moving.
### SR-5 Watchdog & Communication Loss
- **SR-5.1** If no `/drive/cmd_vel` or `/arm/cmd_*` command is received for ≥ 0.2 s, the affected subsystem shall stop and publish a warning.
- **SR-5.2** On controller disconnect, all commands shall go to neutral within ≤ 100 ms. Last-value hold is not allowed (see FR-1.2.4, FR-2.3.3).
- **SR-5.3** On loss of base station communication, the rover shall stop all teleoperated motion. Autonomous behaviour on link loss shall be defined in the Autonomous System section.
- **SR-5.4** Microcontrollers driving motors shall have a hardware watchdog that stops motors if they stop receiving heartbeats from the onboard computer.
### SR-6 Safe Startup & Shutdown
- **SR-6.1** On power-up or software restart, the rover shall start in the E-Stop (stopped) state with all commands at zero.
- **SR-6.2** The arm shall not move on startup until the operator enables it.
- **SR-6.3** Nodes shall publish zero commands before shutting down.
### SR-7 Operator Awareness & Logging
- **SR-7.1** The base station UI shall always show: E-Stop state, active mode (drive/arm, IK/joint), connection status, and active speed limit.
- **SR-7.2** All E-Stop events, watchdog triggers, and limit violations shall be logged with timestamps for post-test review.
## 6.4 Topics & Configuration
 
| Function            | Topic / File        | Message Type (suggestion)           | Dir |
|---------------------|---------------------|-------------------------------------|-----|
| Emergency Stop      | `/system/estop`     | `std_msgs/Bool`                     | In  |
| Clear E-Stop        | `~/clear_estop`     | `std_srvs/Trigger` (service)        | In  |
| Safety Diagnostics  | `/diagnostics`      | `diagnostic_msgs/DiagnosticArray`   | Out |
| Arm Limits          | `arm.yaml`          | —                                   | —   |
| Drive Limits        | `drive.yaml`        | —                                   | —   |
 
## 6.5 Non-Functional Requirements
 
| ID      | Type          | Requirement                                                                              |
|---------|---------------|------------------------------------------------------------------------------------------|
| NFR-6.1 | Performance   | Software E-Stop response ≤ 0.5 s; controller disconnect to neutral ≤ 100 ms.             |
| NFR-6.2 | Reliability   | Physical kill switch functions with the onboard computer powered off or crashed.         |
| NFR-6.3 | Usability     | Any team member can locate and trigger every E-Stop source within 5 s of being shown.    |
| NFR-6.4 | Testability   | Automated tests verify E-Stop, watchdog, joint limits, and speed limits; CI fails if any check fails. |
| NFR-6.5 | Maintainability | All safety limits live in version-controlled config files, not hard-coded.             |
 
## 6.6 Verification Criteria
 
| Test                         | Condition                                              | Pass Criteria                                                              |
|------------------------------|--------------------------------------------------------|----------------------------------------------------------------------------|
| Controller E-Stop            | Press E-Stop button during drive and arm motion        | All motion zero ≤ 0.5 s; stays stopped until `~/clear_estop`.               |
| Base Station E-Stop          | Publish to `/system/estop` during motion               | All motion zero ≤ 0.5 s; latched.                                           |
| Physical Kill Switch         | Press button during motion                             | Main circuit opens; motors unpowered immediately.                           |
| Kill Switch Independence     | Onboard computer off or software frozen                | Kill switch still cuts motor power.                                         |
| E-Stop Clear                 | Clear E-Stop with non-zero stick input held            | No motion until inputs return to neutral.                                   |
| Arm Soft Limit               | Command each joint past its soft limit                 | Joint stops at limit; warning published; motion away from limit allowed.   |
| Invalid IK Target            | Request pose that violates limits                      | Request rejected with operator message; no arm motion.                      |
| Drive Speed Limit            | Full-stick input for 5 s                               | No sample exceeds configured max speed or acceleration.                     |
| Watchdog                     | Stop command topics ≥ 0.2 s                            | Subsystem zeroes and publishes WARN.                                        |
| Controller Disconnect        | Unplug receiver during motion                          | Commands zero ≤ 100 ms; no residual motion.                                 |
| Link Loss                    | Disable base station antenna during teleoperation      | Rover stops; status shown on UI after reconnect.                            |
| Safe Startup                 | Power cycle rover                                      | Starts in E-Stop state; no motion until operator clears and enables.        |
 
_Test all software safety behaviour in simulation first (Simulation Readiness Gate), then on hardware with the rover on blocks (wheels off the ground) before ground testing. Run each test twice; both must pass._