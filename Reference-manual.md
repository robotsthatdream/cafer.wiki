# The CAFER framework

The DREAM project aims to enable robots to gain an open-ended understanding of the world over long periods of time, with alternating periods of experience and sleep, based on a cognitive architecture that exploits sleep.

CAFER (Cognitive Architecture Framework based on Evolutionary Robotics) is a robust and light-weight framework to communicate different robotic functionalities, and to share information between different experiments. CAFER runs on top of a standard robotics middleware called ROS (Robotics Operating System). CAFER is composed of nodes, topics and services. Regarding the DREAM project, CAFER integrates the different components implemented by the project parters.

The main element provided by CAFER is called _component_. A component is part of a node, allowing the node to communicate with other nodes within the same namespace. Using a component a node can (within the same namespace):

* Discover new nodes 
* Know the status (alive or dead) of other node (_watchdog_)
* Launch a node 
* Change the rate exchange of other node
* Kill a node using two ways : (a) telling a node to kill itself, or (b) directly killing the node

#### Message exchange

The communication among the nodes is based on a message exchange using a topic called _/management_topic_. This topic is initialized by the same node that generates the namespace. This topic uses a type of message called [Management.msg](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/msg/Management.msg). Each component publishes its status to the _/management_topic_, and its subscribed to the same topic to receive the messages published by the other nodes. Each component defines its own exchange rate with the management topic.

#### CAFER common services

When CAFER is initialed several services are available:

* /cafer/get_id : returns a unique ID for each node
* ???

## Component specification

The class Component is implemented in the files [component.hpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.hpp) and [component.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.cpp)

#### Component composition

The component descriptor is composed by a _namespace_, an unique _identifier_ and a _type_ of component :

```cpp
class ClientDescriptor{
   std::string ns;
   long int id;
   std::string type;
};
```

A component has a publisher and a subscriber connected to the topic _/management_topic_, using a specific rate for the exchange:

```cpp
boost::shared_ptr<ros::Rate> rate;
boost::shared_ptr<ros::Subscriber> management_s;
boost::shared_ptr<ros::Publisher> management_p;
```

A component stores the messages received by the subscriber into a map, including the timestamp of the message:

```cpp

typedef boost::unordered_map<ClientDescriptor, ros::Time, ClientDescriptorHasher> MapWatchDog_t;
MapWatchDog_t map_watchdog;

```

#### Component functionality

* disconnect_from_ros
* call_launch_file
* how_many_client_from_type
* get_connected_client_with_type
* is_it_recent_enough
* is_client_up
* wait_for_client
* wait_for_init
* update
* get_namespace 
* management_cb
* update_watchdog
* get_watchdog
* watchdog_cb
* send_complete_node_death
* send_local_node_death