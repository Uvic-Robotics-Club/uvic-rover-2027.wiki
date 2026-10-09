This subsystem covers the robotic arm's mechanical and electrical hardware, low level actuator control, communication interfaces, and high-level robotics software.

The arm uses integrated joint actuators containing the motor, gearbox, encoder, and driver in a single unit. A Raspberry Pi is responsible for low-level actuator communication and control, while the Jetson provides the higher-level ROS interface and robotics functionality.


# Hardware

The arm is 6 DOF meaning 6 points of rotation. The following image is a CAD model that showcases the arm and it's motors:

<img width="596" height="792" alt="image" src="https://github.com/user-attachments/assets/c16745df-a751-4fff-9bf2-f7be1ca6ccd1" />

> Note: All joints rotate along the x-axis.

Based on the URDF and code for the arm system, I have settled on the following names for each joint:

| Joint Name | Index |
| ---------- | ----- |
| turret_joint | 0 |
| shoulder_joint | 1 |
| elbow_joint | 2 |
| wrist_pitch_joint | 3 |
| wrist_roll_joint | 4 |
| hand_joint | 5 |

### Motor Specifications

The following table includes Node ID (CAN ID), Joint Name, Motor Model, and Gear Ratio:

| Node ID | Joint | Model | Gear Ratio |
| ------- | ----- | ----- | ---------- |
| 1 | Turret | M5730 | 100:1 |
| 4 | Wrist Roll | M4210 | 50:1 |
| 5 | Wrist Pitch | M4210 | 50:1 |
| 6 | Hand/Gripper Roll | M4210 | 50:1 |

For more information on motors in general, refer [here](motors).

# Communication & CAN

The arm uses two different kinds of motors. The 4 older motors from Avatar Robotics have a CANopen driver while the Cube Mars Motors have their own built in CAN driver. What that means for communication is that at the software level, there needs to be two different motor communication interfaces that support the CANopen Driver and the CubeMars Driver. 

However fortunately, both motors have the same CAN bus bit rate (1Mbps) which means they can both use the same CAN interface / Bus. 

For more detailed information, refer to the following pages:
- [CAN Bus & Interface](CAN-bus-and-interface) 
- [CANopen Fundamentals](CAN-open-fundamentals)
- [Avatar] [Actuator Communication Configuration & CAN Message References](avatar-actuator-comm-conf-and-can-message-refs)
- [CubeMars] [Actuator Communication Configuration & CAN Message References](cubemars-actuator-comm-conf-and-can-message-refs)

# Raspberry Pi Controller

Since the Raspberry Pi is acting as the CAN interface with the Motors, it is a controller that enables the actuators, monitors the CAN nodes, has a low level watchdog, synchronizes multiple joints in motion and 

# Jetson & ROS

# Motion Planning and Kinematics

# Setup, Testing & Troubleshooting

# Engineering Notes & Decisions