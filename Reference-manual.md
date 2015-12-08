# The CAFER framework

The DREAM project aims to enable robots to gain an open-ended understanding of the world over long periods of time, with alternating periods of experience and sleep, based on a cognitive architecture that exploits sleep.

CAFER (Cognitive Architecture Framework based on Evolutionary Robotics) is a robust and light-weight framework to communicate different robotic functionalities, and to share information between different experiments. CAFER runs on top of a standard robotics middleware called ROS (Robotics Operating System). CAFER is composed of nodes, topics and services. Regarding the DREAM project, CAFER integrates the different components implemented by the project parters.

The main element provided by CAFER is called _component_. A component is part of a node, allowing the node to communicate with other nodes within the same namespace. Each component has a unique identifier. The communication among the nodes is based on a message exchange using a topic called _/management_topic_. This topic is initialized by the same node that generates the namespace.

### Component functionality

Using a component a node can:

* Discover new nodes on the same namespace
* Know the status (alive or dead) of other node within the same namespace
* Launch a node within the same namespace
* Kill a node within the same namespace

### Message exchange

The message exchange is performed using a topic called _/management_topic_. This topic uses a type of message called [Management.msg](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/msg/Management.msg). Each component publishes its status to the _/management_topic_, and its subscribed to the same topic to receive the messages published by the other nodes. Each component defined the exchange rate with the management topic.

### Component specification

The class Component is implemented in the files [component.hpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.hpp) and [component.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.cpp)

The component descriptor is composed by a _namespace_, an _identifier_ and a _type_:

`
class ClientDescriptor{
   std::string ns;
   long int id;
   std::string type;
};
`
