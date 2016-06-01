The Developer guide is organize as follow :

* [Component]
* [Data Manager]

You can find the description of all Classes in the [Reference Documentation](http://robotsthatdream.github.io/annotated.html)



##Component Class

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

### Component specification

The class Component is implemented in the files [component.hpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/include/cafer_core/component.hpp) and [component.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/component.cpp)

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

