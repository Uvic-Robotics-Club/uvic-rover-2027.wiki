# 1. Introduction

## 1.1 Purpose
This document outlines guidelines, requirements, and design considerations for developing the Rover software system for CIRC 2027. It is a central reference for software architecture, subsystem responsibilities, assumptions, dependencies, and design constraints. It will evolve with development and testing.

## 1.2 Background
Team experience ranges from beginner to intermediate. The initial framework references Daniel Snider’s ROS Rover architecture as a starting point.

> Reference repo: https://github.com/danielsnider/ros-rover

_As the system matures, a custom software architecture diagram specific to the UVic Rover will be produced._

**A rudimentary, high level diagram is as follows:**
 
<img width="602" height="761" alt="Software-Hardware-Diagram" src="https://github.com/user-attachments/assets/308ba33c-481a-40ce-894c-cc9d01266bde" />


## 1.3 System Overview
Subsystems:
- **Arm Control System** — 6-DOF arm control for manipulation tasks.
- **Drive System** — Movement/maneuverability across terrain.
- **Perception System** — Visual awareness, depth sensing, marker localization.
- **Odometry System** — Pose estimation via fused sensor data.
- **Antenna (Communication System)** — Rover ↔ Base Station connectivity.
- **Autonomous System** — Autonomous navigation/decision-making.
- **User Interface (Base Station)** — Operator control, feedback, situational awareness.

## 1.4 Glossary and Acronyms 

| Term                          | Definition                                                                                                                                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ArUco Marker**              | A printed black-and-white square pattern, similar to a QR code. A camera can recognize each marker's ID and work out how far away it is and which way it's facing. In CIRC, markers show the rover where its targets are during autonomous tasks.      |
| **Autonomous**                | A mode where the rover drives and makes decisions by itself, using its own sensors and software, with no one controlling it live.                                                                                                                      |
| **CAN**                       | Controller Area Network. A type of wired connection that lets many electronic devices (like motor controllers and sensors) share messages over the same pair of wires. It's reliable in noisy environments, which is why cars use it too.              |
| **CIRC**                      | Canadian International Rover Challenge. The yearly university competition our rover is being built for (CIRC 2027).                                                                                                                                    |
| **CI/CD**                     | Continuous Integration / Continuous Delivery. A system that automatically builds and tests our code every time someone makes a change, so problems are caught early and working code is ready to put on the rover.                                     |
| **End-Effector**              | The "hand" at the end of the robotic arm, such as a gripper. It's the part that actually touches and picks up objects.                                                                                                                                 |
| **EKF**                       | Extended Kalman Filter. An algorithm that combines readings from several imperfect sensors (wheels, motion sensors, GPS) to get a better estimate of where the rover is and how fast it's moving than any one sensor could give alone.                 |
| **E-Stop**                    | Emergency Stop. A button or command that immediately stops all of the rover's movement, no matter what else it's doing.                                                                                                                                |
| **Gazebo**                    | A program that simulates the rover in a virtual 3D world, including its sensors, terrain, and physics. Gazebo Harmonic (default version for our ROS distribution) lets us test software on a computer before risking the real rover.                   |
| **IK**                        | Inverse Kinematics. Working backwards from where you want the arm's gripper to be, to figure out how much each arm joint needs to bend to get it there.                                                                                                |
| **Microcontrollers**          | Small, simple computers on a single chip (i.e. Raspberry Pi Pico) that handle low-level hardware jobs, such as spinning motors or reading sensors. They take orders from the rover's main computer.                                                    |
| **Odometry**                  | Estimating how far and in what direction the rover has moved, usually by counting wheel rotations or tracking movement with a camera. Small errors build up over time, so it gets less accurate the longer the rover drives.                           |
| **PWM**                       | Pulse-Width Modulation. A way of controlling a motor by switching power on and off very quickly. The longer it's "on" in each cycle, the faster the motor spins.                                                                                       |
| **ROS**                       | Robot Operating System. Despite the name, it's not an operating system. It's a set of software tools that lets the different programs on a robot talk to each other and share data. This is used in reference to the distribution ROS 2 Jazzy Jalisco. |
| **`rostest`**                 | A ROS tool for automatically testing that several ROS programs work correctly together.                                                                                                                                                                |
| **ROS Service**               | A way for one ROS program to ask another to do something and wait for a reply, like a function call. Used for one-time actions (e.g., "calibrate the arm").                                                                                            |
| **ROS Topic**                 | A named channel that ROS programs use to continuously send and receive data. One program posts messages to the channel and any program listening receives them (e.g., a stream of camera images or drive commands).                                    |
| **RTAB-Map**                  | Software that uses camera data to build a map of the area while also tracking where the rover is on that map.                                                                                                                                          |
| **RViz**                      | A ROS program that shows a live 3D view of what the rover sees and thinks: sensor data, its position, maps, and planned paths. Useful for debugging.                                                                                                   |
| **Simulation Readiness Gate** | A checkpoint where new software must pass tests in simulation before it's allowed to run on the real rover.                                                                                                                                            |
| **Tank-Steering**             | A way of steering where the left and right wheels are controlled separately, like a tank. To turn, one side spins faster than the other, or in the opposite direction.                                                                                 |
| **Teleoperation**             | A mode where a person drives the rover remotely from the base station, like a remote-control car.                                                                                                                                                      |
| **Ubuntu**                    | A version of the Linux operating system. It runs on the rover's main computer and the base station laptop.                                                                                                                                             |
| **Watchdog**                  | A safety check that expects to hear from a part of the system regularly. If that signal stops (e.g., the rover loses connection with the base station), the watchdog puts the rover into a safe state, such as stopping the motors.                    |
| **ZED2i**                     | A camera with two lenses (like human eyes) that can measure how far away things are. It also has a built-in motion sensor, and helps the rover map its surroundings and track its own movement.                                                        |
| **`*.yaml`**                  | Text files (ending in `.yaml`) that store settings, such as motor speeds or sensor options, so they can be changed without editing the code. The `*` means "any file name."                                                                            |
