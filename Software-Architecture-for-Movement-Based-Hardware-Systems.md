This guide covers the architectural patterns that matter most when your code is going to move something in the real world. Getting these right early prevents a class of bugs that are difficult to debug and, in worst case, dangerous.

---

# Why Movement Systems are Different
Software that moves physical hardware has a property that most software does not: **failure has real-world consequences**. A bug in a motor controller can damage hardware, break a mechanism, or injure someone nearby.

This changes how you should think about the architecture:
- Safety must be a first-class concern, not an afterthought.
- The system must degrade gracefully. If a node crashes, the robot should stop.
- Simulation is crucial for testing.

# Hardware Abstraction Layer (HAL)
### What is it?
A Hardware Abstraction Layer is an interface that sits between the _robot's logic_ (motion planning, inverse kinematics, high-level commands) and the _physical hardware_ (motor drivers, CAN buses, serial ports, etc).

### Why is it important?
- **Testability:** You can swap between different backends (simulation and hardware) easily which makes testing the robot's logic simple.
- **Hardware Independence:** If you ever change motor drivers, serial communication, or upgrade hardware, only the backend changes.
- **Contract Creation:** Designing the HAL interface forces you to be explicit about what operations your hardware needs to support.
- **Abstract Interface:** A HAL interface is abstract with defined functions. Every backend must implement this interface completely.

