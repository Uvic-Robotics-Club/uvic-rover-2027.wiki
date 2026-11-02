# UVic Robotics — Software Requirements Specification (SRS)
**CIRC 2026 • UVic Robotics • Version 1.0 (Oct 8, 2025)**

>Living technical reference for the UVic Robotics Software Team. Centralizes the rover software system overview, development environment, and subsystem responsibilities. It will evolve with implementation and testing. 
> *Note: Work in progress—some sections will be filled before competition.*

---

## Table of Contents

### 1. Introduction
- [1.1 Purpose](Software-Requirements-Introduction#11-purpose)
- [1.2 Background](Software-Requirements-Introduction#12-background)
- [1.3 System Overview](Software-Requirements-Introduction#13-system-overview)
- [1.4 Glossary and Acronyms](Software-Requirements-Introduction#14-glossary-and-acronyms)

### 2. Overall Description
- [2.1 Rover Perspective](Software-Requirements-Overall-Description#21-rover-perspective)
- [2.2 System Functions](Software-Requirements-Overall-Description#22-system-functions)
  - [Arm Control System](Software-Requirements-Arm-Control-System)
  - [Drive System](Software-Requirements-Drive-System)
  - [Perception System](Software-Requirements-Perception-System)
  - [Odometry System](Software-Requirements-Odometry-System)
  - [Communication System (Antenna)](Software-Requirements-Communication-System)
  - [Autonomous System](Software-Requirements-Autonomous-System)
  - [User Interface (Base Station)](Software-Requirements-User-Interface)
- [2.3 Operating Environment](Software-Requirements-Overall-Description#23-operating-environment)
- [2.4 Design and Implementation Constraints](Software-Requirements-Overall-Description#24-design-and-implementation-constraints)
- [2.5 Assumptions and Dependencies](Software-Requirements-Overall-Description#25-assumptions-and-dependencies)

### 3. System Features (by subsystem)
- [Arm Control System](Software-Requirements-Arm-Control-System)
- [Drive System](Software-Requirements-Drive-System)
- [Perception System](Software-Requirements-Perception-System)
- [Odometry System](Software-Requirements-Odometry-System)
- [Communication System (Antenna)](Software-Requirements-Communication-System)
- [Autonomous System](Software-Requirements-Autonomous-System)
- [User Interface (Base Station)](Software-Requirements-User-Interface)

### 4–10. Supporting Sections (sections which might be filled in later)
- [4. External Interfaces](Software-Requirements-External-Interfaces)
- [5. System Architecture and Technology Stack](Software-Requirements-System-Architecture-and-Tech-Stack)
- [6. Hazard Analysis and Safety Requirements](Software-Requirements-Hazard-Analysis-and-Safety)
   - [6.1 Objectives](Software-Requirements-Hazard-Analysis-and-Safety#61-objectives)
   - [6.2 Hazard Analysis](Software-Requirements-Hazard-Analysis-and-Safety#62-hazard-analysis)
   - [6.3 Safety Requirements](Software-Requirements-Hazard-Analysis-and-Safety#63-safety-requirements)
   - [6.4 Topics & Configuration](Software-Requirements-Hazard-Analysis-and-Safety#64-topics--configuration)
   - [6.5 Non-Functional Requirements](Software-Requirements-Hazard-Analysis-and-Safety#65-non-functional-requirements)
   - [6.6 Verification Criteria](Software-Requirements-Hazard-Analysis-and-Safety#66-verification-criteria)
- [7. Research and Documentation](Software-Requirements-Research-and-Documentation)
- [8. Codebase and Maintainability](Software-Requirements-Codebase-and-Maintainability)
- [9. References](Software-Requirements-References)
- [10. Appendix A — Controller Mappings](Appendix-Controller-Mappings)