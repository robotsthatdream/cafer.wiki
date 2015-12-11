# Basic example

As CAFER runs on ROS, any example is composed of nodes, topics and servers. It is contained into .launch, .cpp and .hpp files, and it has to be run using the _roslaunch_ and _rosrun_ commands.

## Running a CAFER example
A simple example has been created to better explain CAFER's functionality. The example files are locates in the folder "src/cafer_core/src/basic_example/". Some nodes are created, and communicate among them using a main manager topic.

First, a node and its component are created in the [basic_example_launch_set_nodes.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/src/basic_example/basic_example_launch_set_nodes.cpp) file, and executed by the (basic_example_launch_set_nodes.launch)[https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/launch/basic_example_launch_set_nodes.launch] file. The component creates the management topic to be used along the example called _/basic_topic_, and another two nodes (and their correspondant components). Afterwards, it dies while the topic and other nodes remain alive. Let's check the launch code (basic_example_launch_set_nodes.launch):

```cpp
<launch>
  <node name="getid" pkg="cafer_core" type="getid" ns="/cafer_core" />

  <arg name="ns" default="basic_example_ns"/>
  <arg name="management_topic" default="/basic_topic"/>
  <arg name="frequency" default="10"/>
  <arg name="type" default="basic_type"/>
  <node name="basic_example_launch_set_nodes" pkg="cafer_core" type="basic_example_launch_set_nodes" ns="$(arg ns)" output="screen">
      <param name="frequency" type="double" value="$(arg frequency)" />
      <param name="management_topic" type="string" value="$(arg management_topic)" />
      <param name="type" type="string" value="$(arg type)" />
  </node>
</launch>
```

This launch file executes the cafer_core service named _getid_ (which provides a unique ID for each node); defines a set of parameters, and executes the CPP file where the functionality of the node is contained. The parameters defined are the _namespace_ to add the node, a _management topic_ to share information between the different nodes of the exercise, the message exchange _frecuency_, and the _type_ of nodes to be used.

Now, let's take a look to the funcitonality of the node (basic_example_launch_set_nodes.cpp):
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

```cpp
int main(int argc, char **argv){
  
  /** Parameters */
  std::string management_topic, type, ns;  
  int nb_nodes = 2;
  double freq;

  /**  New node */
  cafer_core::init(argc, argv, "basic_example_launch_set_nodes");	
     
  cafer_core::ros_nh->getParam(ros::this_node::getName()+"/management_topic",management_topic);  
  cafer_core::ros_nh->getParam(ros::this_node::getName()+"/type",type); 
  cafer_core::ros_nh->getParam(ros::this_node::getName()+"/frequency",freq);
  ns = cafer_core::ros_nh->getNamespace();
  ROS_INFO_STREAM("Launching "<<nb_nodes<<" new nodes (name="<<ros::this_node::getName()<<")");
```



