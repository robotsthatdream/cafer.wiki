# Example explanation (C++)

As CAFER runs on ROS, any example is composed of nodes, topics and services. It is contained into .launch, .cpp and .hpp files, and it has to be run using the _roslaunch_ and _rosrun_ commands.

A simple example has been created to better explain CAFER's functionality. In this example some nodes are created, and communicate among them using a main manager topic. 
First, the basic services of CAFER are launched:

roslaunch cafer_core cafer.launch

Then, a CAFER node and its correspodant component are created using the [basic_example_new_node.cpp](https://github.com/robotsthatdream/cafer/tree/master/example/basic_example_new_node.cpp) file, executed by a launch file [basic_example_new_node.launch](https://github.com/robotsthatdream/cafer/tree/master/launch/basic_example_new_node.launch):

```cpp
<launch>
  <arg name="ns" default="basic_ns"/>
  <arg name="name" default="basic_example_new_node"/>
  <arg name="management_topic" default="basic_mgmt" />
  <arg name="frequency" default="30"/>
  <arg name="creator_ns" default="unset"/>
  <arg name="creator_id" default="-1"/>
  <node name="$(arg name)" pkg="cafer_core" type="basic_example_new_node" ns="$(arg ns)" output="screen" >
      <param name="frequency" type="double" value="$(arg frequency)" />
      <param name="management_topic" type="string" value="$(arg management_topic)" />
      <param name="creator_ns" type="string" value="$(arg creator_ns)"/>
      <param name="creator_id" type="int" value="$(arg creator_id)"/>
      <param name="created_ns" type="string" value="$(arg ns)"/>
  </node>
</launch>
```

This launch file defines a set of parameters, and executes the CPP file where the functionality of the node is contained. The parameters defined are the _namespace_ to add the node, a _management topic_ to share information between the different nodes of the exercise, the message exchange _frecuency_, and the _type_ of nodes to be used. These parameters are global for all the nodes of the example, and any of them can get them. It's revelevant to mention the _output="screen"_ option of the node. If this option is provided the node will be able to print in the stardard output (usually a terminal). These paremeters values can be modified through the command line:

roslaunch cafer_core basic_example_new_node.launch ns:=basic0 management_topic:=/basic_mgmt

The component creates the CAFER node called /basic_ns/basic_example_new_node, and the management topic to be used along the example, _/basic_mgmt.

Now, let's take a look to the functionality of the node [basic_example_new_node.cpp](https://github.com/robotsthatdream/cafer/tree/master/example/basic_example_new_node.cpp):

```cpp
class DummyClient : public cafer_core::Component {
    using cafer_core::Component::Component; // To inherit Component's constructor

    cafer_core::shared_ptr<ros::Publisher> dummy_p;
    long int n;
public:
    ~DummyClient()
    { shutdown(); }

    void client_connect_to_ros(void)
    {
        ROS_INFO_STREAM("DummyClient type=" << get_type() << " id=" << get_id() << " connecting to ROS");
        dummy_p.reset(new ros::Publisher(my_ros_nh->advertise<std_msgs::Int64>("basic_example_topic", 10)));
        _is_init = true;
    }

    void client_disconnect_from_ros(void)
    {
        ROS_INFO_STREAM("DummyClient type=" << get_type() << " id=" << get_id() << " disconnecting from ROS");
        dummy_p.reset();
    }

    void update(void)
    { }

    void init()
    { connect_to_ros(); }

    void publish(int n)
    {
        if (is_connected_to_ros()) {
            std_msgs::Int64 mi;
            mi.data = n;
            dummy_p->publish(mi);
        }
    }
};
```

A dummy client is created, with a dummy publisher. A similar class would make the link to the code of our experiment, but it is not used in this example (so the _dummy_ name). 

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

The number of nodes _nb_nodes_ to be created is defined, and the previously defined parameters are read. 

```cpp

 /** Create component, in charge of calling the launch file creating the new nodes */
  cafer_core::Component<DummyClient> cc(management_topic, type);
  cc.wait_for_init();
  sleep(3);
  std::string basic_example_new_node_launch =  ros::package::getPath("cafer_core")+"/launch/basic_example_new_node.launch";

```

The node component is created using the parameter values, and a launch file which creates new nodes is identified.

```cpp
  /** New nodes to be created */
  for(int i=0; i < nb_nodes; i++){
    ROS_INFO_STREAM("Params : " << " " << ns << " " << management_topic << " " << type << " " << nb_nodes << " " << freq);
    cc.call_launch_file(basic_example_new_node_launch,ns + "/basic_node");
  }

  cc.spin();
  return 0;
```

This component calls the previous launch file as many time as defined in _nb_nodes_. Finally, the node spins (unnecesary for this example) and exits. Let's check the code on this launch file, [basic_example_new_node_launch.launch](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/launch/basic_example_new_node.launch):

```cpp
<launch>
  <node name="basic_example_new_node" pkg="cafer_core" type="basic_example_new_node" ns="$(arg ns)" output="screen" />
</launch>
```

A simple code just executing the _basic_example_new_node_. Let's check now the functionality of the node [basic_example_new_node](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/example/basic_example_new_node.cpp):

```cpp
int main(int argc, char **argv){

  cafer_core::init(argc,argv,"basic_example_new_node");

  std::string management_topic,type;
  double freq;
  cafer_core::ros_nh->getParam("/basic_example_ns/basic_example_launch_set_nodes/management_topic",management_topic);  
  cafer_core::ros_nh->getParam("/basic_example_ns/basic_example_launch_set_nodes/type",type); 
  cafer_core::ros_nh->getParam("/basic_example_ns/basic_example_launch_set_nodes/frequency",freq);
  ROS_INFO_STREAM("Management topic for new node: "<<management_topic<< " ; Namespace: "<<cafer_core::ros_nh->getNamespace());

  cafer_core::Component<DummyClient> cc(management_topic,type,freq);
  cc.wait_for_init();

  while(ros::ok()&&(!cc.get_terminate())) {
    cc.spin();
    cc.update();
    cc.sleep();
  }

  return 0;
}
```

The DummyClient is omitted because it is exactly the same one than before. This code is very simple, and it just creates a node and its component, and it iterates until the node is killed.

At this point two nodes are created, linked to the same management topic. Some actions can be executed on this environment. For example, changing the frecuency of the message exchanges, [basic_example_change_frequency](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/example/basic_example_change_frequency.cpp):


```cpp
int main(int argc, char **argv){

  int freq_value;
  if (argc != 3){
    ROS_INFO_STREAM("Correct use : rosrun  cafer_core  basic_example_change_frequency  management_topic freq_value");
    return 0;
  } else {
    std::stringstream ss (argv[2]);    
    ss >> freq_value;    
  }

  ros::init(argc, argv, "change_freq_node");		
  ros::NodeHandle nh;
  std::string management_topic = argv[1];
  ROS_INFO_STREAM("management_topic" << management_topic);
  ros::Publisher p=nh.advertise<cafer_core::Management>(management_topic,freq_value);

  sleep(1);  

  cafer_core::Management msg;
  msg.type=cafer_core::CHG_FREQ;
  msg.src_node="";
  msg.src_id=-1;
  msg.dest_node="all";
  msg.dest_id=-1;
  msg.data_int=0;
  msg.data_flt=freq_value;
  msg.data_str="";

  ROS_INFO_STREAM("Publishing the message to change frequency");
  p.publish(msg);

  return 0;
}
```

This node receives as inputs the _management topic_ name to send the change message, and the desired _frequency_ value. It creates the correspondant message and sends it to the topic. The already existing nodes will receive this message and will update their frecuency rate value.

It is also possible to kill all the nodes linked to a management topic, [basic_example_kill_node_topic_type](https://github.com/robotsthatdream/cafer/blob/master/src/cafer_core/example/basic_example_kill_node_topic_type.cpp):

```cpp
/** Create component, in charge of calling the nodes to kill themself*/
  cafer_core::Component<DummyClient> cc(management_topic, type);
  cc.wait_for_init();
  sleep(3);

  cc.spin();
  }
```

Once the node and its component are created, this component is spinned to communicate with the other nodes using the same topic. If the node does not spin it will not be able to identify the other existing nodes.

```cpp
  /** Check the number of current nodes */
  int nb_nodes_to_kill = cc.how_many_client_from_type(type);
  std::vector<cafer_core::ClientDescriptor> ntk;
  if (nb_nodes_to_kill > 0){
    ROS_INFO_STREAM(nb_nodes_to_kill <<" nodes of type " << type << " to be killed");
    cc.get_connected_client_with_type(type, ntk);

  /** Kill the nodes */
  for (int i=0; i < nb_nodes_to_kill; i++){
    cc.send_local_node_death(ntk[i].ns, ntk[i].id);
    int cpt=10;
    while (cc.is_client_up(ntk[0].ns, ntk[0].id) && (cpt>0)) {
      ROS_INFO_STREAM("The node " << ntk[0].id << " is up.");      
      cc.spin();
      cc.sleep();
      sleep(1);
      cpt--;
    }
  }

  /** Check the number of nodes killed */
  ROS_INFO_STREAM(cc.how_many_client_from_type(type) <<" nodes available of type " << type);

  return 0;
```
It checks the number of nodes available with the same type, and the component sends them an order to be killed. Finally, It's checked if any node with the same type is still alive.

## Running the CAFER example

To create the nodes:

_roslaunch cafer_core basic_example_launch_set_nodes.launch_

To check if the nodes and the topic have been correctly created:

_rostopic list & rosnode list_

To change the frecuency value :

_rosrun cafer_core basic_example_change_frequency /basic_topic 50_

To kill the created nodes :

_rosrun cafer_core basic_example_kill_node_topic_type /basic_topic basic_type_
