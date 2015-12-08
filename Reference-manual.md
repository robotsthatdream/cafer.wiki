# The CAFER framework

The DREAM project aims to enable robots to gain an open-ended understanding of the world over long periods of time, with alternating periods of experience and sleep, based on a cognitive architecture that exploits sleep.

CAFER (Cognitive Architecture Framework based on Evolutionary Robotics) is a robust and light-weight framework to communicate different robotic functionalities, and to share information between different experiments. CAFER runs on top of a standard robotics middleware called ROS (Robotics Operating System). CAFER is composed of nodes, topics and services. Regarding the DREAM project, CAFER integrates the different components implemented by the project parters.

The main element provided by CAFER is called _component_. A component is part of a node, allowing the node to connect to other nodes within the same namespace. The communication among the nodes is based on a message exchange using a topic called _management_topic_. This topic is initialized by the same node that generates the namespace.

Component class specification


