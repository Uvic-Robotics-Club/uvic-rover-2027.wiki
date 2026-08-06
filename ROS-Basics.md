# What are Nodes?
Nodes are responsible for a single, modular purpose. This means that a node should generally avoid sharing responsibilities as that defeats the communicative/network purpose of robotics systems, where different logical, object-oriented programs share information and data with one another. Since robotics systems is compromised of signals, from wheel motors, to embedded system micro-controllers, to a controller — all of these different responsibilities at different structural levels need their own nodes for **maintainability, testability, reusability, and fault isolation**. However there can be situations where nodes can be monolithic (e.g., tightly coupled sensor fusion code that never needs to be reused separately).

A node can hold any number of publishers and subscribers simultaneously, each to different topic. Most nodes are both in practice (e.g., a filter node subscribers to raw sensor data AND publishes filtered output). 

## What are Topics?

A topic acts as a bus between any number of nodes. Basically it’s the middleman between a subscriber and publisher. A publisher releases data via a topic name, and the subscriber, looking for that topic name, can retrieve the information. Basically all publisher’s need to publish their information to a topic, and any subscriber node can connect to that topic to retrieve that information.

A minor concept to understand is that a node can be BOTH a subscriber and a publisher, it just depends on what it’s responsibilities are.

For ROS2 Topics, if you call `-- verbose` (or `-v`) to `ros2 topic info <topic_name>`, it will return additional details like Node names of publishers and subscribers, topic type, and QoS profiles (ROS2 DDS specific).

There is also a way to view the rate at which data is published using: `ros2 topic hz <topic_name>`

There is also a way to view the bandwidth used by the topic: `ros2 topic bw <topic_name>`

### What are Messages?

These are just the specific data object type (a schema/contract/struct definition) that the topic receives and sends. It could be custom messages that can be some string, a vector, coords, etc. It is a verification to ensure correct data is getting sent. 

Message type compatibility is checked at discovery time, so if a publisher and subscriber on the same topic name have different message types, then they won't connect.