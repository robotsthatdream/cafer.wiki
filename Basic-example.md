# Basic example

As CAFER runs on ROS, any example is composed of nodes, topics and servers. It is contained into .launch, .cpp and .hpp files, and it has to be run using the _roslaunch_ and _rosrun_ commands.

## Running a CAFER example
A simple example has been created to better explain CAFER's functionality. The example files are locates in the folder "src/cafer_core/src/basic_example/". Some nodes are created, and communicate among them using a main manager topic.

First, a node and its component are created in the [basic_example_launch_set_nodes.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/basic_example/basic_example_launch_set_nodes.cpp) file. This component creates the management topic to be used along the example called _/basic_topic_, and another two nodes (and their correspondant components). Afterwards, it dies while the topic and other nodes remain alive. Let's check the code:

```cpp
class DummyClient {
  boost::shared_ptr<ros::Publisher> dummy_p; 
public:
  void connect_to_ros(void) {  }
  void disconnect_from_ros(void) {dummy_p.reset();}
  bool is_initialized(void){return true;}
  void update(void) {  }
};
```

A dummy client is created, with a dummy publisher. A similar client would have the code related to our experiment, but it is not used in this example. We just needed to execute a component.




