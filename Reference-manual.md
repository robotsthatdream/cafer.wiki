# The CAFER framework

The DREAM project aims to enable robots to gain an open-ended understanding of the world over long periods of time, with alternating periods of experience and sleep, based on a cognitive architecture that exploits sleep.

CAFER (Cognitive Architecture Framework based on Evolutionary Robotics) is a robust and light-weight framework aimed at facilitating the implementation of DREAM cognitive architecture. CAFER runs on top of a standard robotics middleware called ROS (Robotics Operating System). CAFER is composed of nodes, topics and services. Regarding the DREAM project, CAFER aims at helping the integration of the different components implemented by the project parters.

The main element provided by CAFER is called _component_. A component is part of a node, allowing the node to communicate with other nodes within the same namespace. Using a component a node can (within the same namespace):

* Discover active nodes 
* Know the status (alive or dead) of other nodes (_watchdog_)
* Launch a node 
* Change the update rate of other nodes
* Kill a node using two ways : (a) orders a node to kill itself, or (b) directly killing the node

#### Message exchange

The communication between the nodes is based on the exchange of messages using a topic called _/management_topic_. This topic is initialized by the same node that generates the namespace. This topic uses a type of message called [Management.msg](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/msg/Management.msg). Each component publishes its status to the _/management_topic_, and it subscribes to the same topic to receive the messages published by the other nodes connected to the same topic. Each component defines its own exchange rate with the management topic.

#### CAFER common services

When CAFER is initialed a service is available:

* /cafer/get_id : returns a unique ID for each node

## Component specification

The class Component is implemented in the files [component.hpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.hpp) and [component.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.cpp)

#### Component configuration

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

Self-management:

* update : take into account what has been received through the subscribers (typically update parameter values by taking into account received values)
* get_terminate : check if the component has to be killed
* disconnect_from_ros : cut all ROS communication services (subscribers and publishers)
* get_namespace : return the name of the namespace in which is included

Communication with other nodes:

* wait_for_client : waits until the client is up (it needs to be on the same management topic) 
* wait_for_init : waits for the initialization from the client specific side
* is_client_up : check whether a client is up or not
* is_it_recent_enough : check if a given time is "recent" or not with respect to the node client frequency
* call_launch_file : call a launch file. Corresponding nodes are to be launched in a namespace with a unique id (provided by the getid service)
* how_many_client_from_type : check the number of client nodes that have been observed up to now (watchdog) and return their number
* get_connected_client_with_type : get the ClientDescriptors of all clients connected to the same management topic and of a certain type
* management_cb : it is a callback related to what to do when a management message is received
* update_watchdog : update the corresponding time in the watchdog map when a new message is received
* get_watchdog : get the time of the last watchdog message for a particular component
* watchdog_cb : send a watchdog message telling that the component is alive
* send_complete_node_death : directly killing the node
* send_local_node_death : order a node to kill itself

## Workflow example

TBD