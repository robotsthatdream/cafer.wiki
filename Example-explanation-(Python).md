# Example explanation (Python)

Creating and deleting nodes
--------------------------------

A simple example has been created to better explain CAFER's functionality using Python. This example shows how to define a simple CAFER node creating and deleting another 2 CAFER nodes. 

First, the basic services of CAFER are launched, and then, a CAFER node and its correspodant component are created using the [basic_example_launch_set_nodes.cpp](https://github.com/robotsthatdream/cafer/blob/python_wrapper/example_python/basic_example_launch_set_nodes.py) file, executed by a launch file [basic_example_launch_set_nodes_python.launch](https://github.com/robotsthatdream/cafer/blob/python_wrapper/launch/basic_example_launch_set_nodes_python.launch). Let's take a look to the launcher code:

```cpp
<launch>
  <node name="getid" pkg="cafer_core" type="getid" ns="/cafer_core" />

  <arg name="ns" default="basic_example_ns"/>
  <arg name="management_topic" default="/basic_topic_mgmt"/>
  <arg name="frequency" default="10"/>
  <arg name="creator_ns" default="unset"/>
  <arg name="creator_id" default="-1"/>
  <arg name="nb_nodes" default="2"/>
  <arg name="type_value" default="basic_example_launch_set_nodes"/>
  <node name="basic_example_launch_set_nodes" pkg="cafer_core" type="basic_example_launch_set_nodes.py" ns="$(arg ns)" output="screen">
      <param name="frequency" type="double" value="$(arg frequency)" />
      <param name="management_topic" type="string" value="$(arg management_topic)" />
      <param name="creator_ns" type="string" value="$(arg creator_ns)"/>
      <param name="creator_id" type="int" value="$(arg creator_id)"/>
      <param name="created_ns" type="string" value="$(arg ns)"/>
      <param name="nb_nodes" type="int" value="$(arg nb_nodes)"/>
      <param name="type_value" type="string" value="$(arg type_value)"/>
  </node>
</launch>
```

This launch file defines first creates a CAFER node generating a unique ID each time is called, calling to the  [getid.cpp](https://github.com/robotsthatdream/cafer/blob/master/src/getid.cpp) file. Then, it defines a set of parameters, and executes the Python file where the functionality of the node is contained. The parameters defined are the _namespace_ to add the node, a _management topic_ to share information between the different nodes of the exercise, the message exchange _frecuency_, and the _type_ of nodes to be used. These parameters are global for all the nodes of the example, and any of them can get them. It's revelevant to mention the _output="screen"_ option of the node. If this option is provided the node will be able to print in the stardard output (usually a terminal). The launch file is executed as:

_roslaunch cafer_core basic_example_launch_set_nodes_python.launch_

Now, let's take a look to the functionality of the node [basic_example_launch_set_nodes.py](https://github.com/robotsthatdream/cafer/blob/python_wrapper/example_python/basic_example_launch_set_nodes.py). This file has to be set as executable, both adding _#!/usr/bin/python_ at the beginning of the .py file, and providing the right permissions:

_chmod +x basic_example_launch_set_nodes.py_

 First a dummy client is defined inheritating from the cafer_core::Component class, overriding its virtual methods:

```python
#!/usr/bin/python

import rospy
from cafer_core.msg import *
from std_msgs.msg import String
import sys
import rospkg

import component

class DummyClient (component.Component) :
	# def __init__(self,*args, **kwargs):
	# 	super(DummyClient, self ).__init__(*args, **kwargs)

	def client_connect_to_ros(self):
		pass

	def client_disconnect_from_ros(self):
		pass

	def update (self):
		pass

	def init (self):
		pass

	def is_initialized (self):
		return True
```

The _init_ method is called during the execution of the Component constructor. This method calls to the Component's method _connect_to_ros_ method, which uses the overriden method _client_connect_to_ros_ of the dummy client to create a topic to publish the counter on it. The overriden _publish_ method is in charge of the publication. The destructor of the dummy client calls to the Component method _shutdown_, which deletes the previously generated topic using the overriden method _client_disconnect_from_ros_.

A _main_ method executes the functionality of the CAFER node:

```python
def set_nodes_function():

	## Parameters
	nb_nodes = 2;

	''' New node '''
	component.python_init('basic_example_launch_set_nodes')

	name_tmp = rospy.search_param('management_topic')
	param_dict = rospy.get_param(name_tmp)['basic_example_launch_set_nodes']
	management_topic = param_dict['management_topic']
	type_value = param_dict['type_value']
	nb_nodes = param_dict['nb_nodes']
	freq = param_dict['frequency']
	ns = component.python_get_node_name()
	# ns = rospy.get_namespace()
	# print("Launching "+str(nb_nodes)+")  new nodes (name="+rospy.get_name()+")")	
	print("Launching "+str(nb_nodes)+" new nodes (name="+ns+")")

	''' Create the component in charge of calling the launch file for creating the new nodes '''
	cc = DummyClient(management_topic, type_value, int(freq), False)
	cc.wait_for_init()	

	''' Finding the path towards the launch_file to call '''
	rospack = rospkg.RosPack()
	basic_example_new_node_launch = rospack.get_path('cafer_core') + '/launch/basic_example_new_node.launch'

	''' Creation of the new nodes '''
	created_namespaces = []
	for i in range(0,nb_nodes):
		print("Params : " + " " + ns + " " + management_topic + " " + type_value + " " + str(nb_nodes) + " " + str(freq))
		created_namespaces.append(cc.call_launch_file(basic_example_new_node_launch, ns+'/basic_node', management_topic))
		cc.sleep()

	''' Checking that they are up '''
	nb_tries=10
	count = -1
	while nb_tries > 0 :
		count=20
		# while (count>0) and len(cc.python_get_created_nodes_id) != nb_nodes :
		print ('cc.python_get_created_nodes_number() : ', cc.python_get_created_nodes_number())
		while (count>0) and cc.python_get_created_nodes_number() != nb_nodes :		
			cc.spin()
			cc.update()
			cc.sleep()
			count = count - 1

		if count == 0 :
			print("PROBLEM: we haven't received the ack from some nodes. We ask for a new ack.")
			print("============= Ack received from "+cc.get_created_nodes().size()+" components: ")
			# node_id_vector = cc.python_get_created_nodes_id()

			# for node_id in node_id_vector:
			# 	print("Component: id="+cd.id)

			cc.python_print_created_nodes_id()

			print("=========== End ack received")
			print("")

			cc.ask_new_ack()
			cc.spin()
			cc.update()
			cc.sleep()

		else :
			break    

		nb_tries = nb_tries -1

	if nb_tries  == 0:
		print("PROBLEM: the nodes haven't been all launched.")
		while not rospy.is_shutdown() and not cc.get_terminate() :
			cc.spin()
			cc.update()
			cc.sleep()
		sys.exit()

	''' At this point at least one node from each call to call_launch_file has answered. 
	As there is only one node in the launch file, it should be fine, but just to be sure 
	(and to show how to check it) we verify that all of those nodes are up. '''
	all_up = cc.python_clients_status("up")

	if not all_up :
		print("PROBLEM: the nodes aren't up.")
		sys.exit()

	''' We kill all created_nodes '''
	cc.kill_created_nodes()

	''' We check that they are down '''
	count = 100*nb_nodes
	all_down = False
	while (count>0) and not all_down :
		all_down = cc.python_clients_status("down")
		cc.spin()
		cc.update()
		cc.sleep()
		count = count -1

	if not all_down :
		print("PROBLEM: the nodes aren't down after a kill.")
		sys.exit()
	else :
		print("GREAT ! All nodes were created and killed as expected (count=" + str(count) + ")")

	''' The roslaunch may need to be stopped with a ctrl-c as the getid node will go on working after this node exits. '''

	print('Done.')

if __name__ == '__main__':
	try:
		set_nodes_function()
	except rospy.ROSInterruptException:
		pass
}
```

The parameters defined in the launch file are read, the dummy client is created, and the counter is published in a loop until the node receives a signal from the management topic to be killed, handled by the _get_terminate_ Component method. The _ros::ok_ method checks if the ROS' core is running. Within the loop, _spin_ is called to check the management topic, a value is published (initially 0), _sleep_ is called to respect the frecuency defined for the counter publisher, and the previous value is increased.

Change frequency
----------------
At this point the CAFER node is created, linked to the management topic. Some actions can be executed on this environment. For example, changing the frecuency of the message exchanges, [basic_example_change_frequency](https://github.com/robotsthatdream/cafer/blob/master/example/basic_example_change_frequency.cpp):

_rosrun cafer_core basic_example_change_frequency /basic_mgmt 40_

Let's take a look to its code:

```cpp
int main(int argc, char **argv)
{

    int freq_value = 10;
    if (argc != 3) {
        ROS_INFO_STREAM(
                "Correct use : rosrun  cafer_core  basic_example_change_frequency  management_topic freq_value");
        return 0;
    }
    else {
        std::stringstream ss(argv[2]);
        ss >> freq_value;
    }

    ros::init(argc, argv, "change_freq_node");
    ros::NodeHandle nh;
    std::string management_topic = argv[1];
    ROS_INFO_STREAM("management_topic" << management_topic);
    ros::Publisher p = nh.advertise<cafer_core::Management>(management_topic, freq_value);

    sleep(1);

    cafer_core::Management msg;
    msg.type = cafer_core::CHG_FREQ;
    msg.src_node = "";
    msg.src_id = -1;
    msg.dest_node = "all";
    msg.dest_id = -1;
    msg.data_int = 0;
    msg.data_flt = freq_value;
    msg.data_str = "";

    ROS_INFO_STREAM("Publishing the message to change frequency");
    p.publish(msg);

    return 0;
}
```

This node receives as input the _management topic_ name to send the change message, and the desired _frequency_ value. It creates the correspondant message and publish it to the topic. The already existing nodes will receive this message and will update their frecuency rate value.

Kill node topic type
--------------------
It is also possible to kill all the nodes linked to a management topic, [basic_example_kill_node_topic_type](https://github.com/robotsthatdream/cafer/blob/master/example/basic_example_kill_node_topic_type.cpp). 

_rosrun cafer_core basic_example_kill_node_topic_type /basic_mgmt basic_example_new_node_

In its code, an empty dummy client is created to inherit the functionalities of the Component class to the CAFER node:

```cpp
class DummyClient : public cafer_core::Component {
    using cafer_core::Component::Component; // To inherit Component's constructor

    long int n;
public:
    void client_disconnect_from_ros(void)
    { }

    void client_connect_to_ros(void)
    { }

    void init(void)
    { }

    void update(void)
    { }
};
```

Then the node functionalities are executed:

```cpp
int main(int argc, char **argv)
{

    /** Parameters */
    std::string management_topic, type;

    if (argc != 3) {
        ROS_INFO_STREAM("Correct use : rosrun  cafer_core  basic_example_kill_node_topic_type  topic  type  ");
        return 0;
    }
    else {
        management_topic = argv[1];
        type = argv[2];
    }

    /**  New node */
    cafer_core::init(argc, argv, "basic_example_kill_node_topic_type");

    // cafer_core::ros_nh->getParam("/basic_example_ns/basic_example_new_node/management_topic",management_topic);
    // cafer_core::ros_nh->getParam("/basic_example_ns/basic_example_new_node/type",type);
    ROS_INFO_STREAM("Killing nodes from topic " << management_topic << " and type " << type);

    /** Create component, in charge of calling the nodes to kill themself*/
    DummyClient cc(management_topic, type);
    cc.wait_for_init();


    /** Check the number of current nodes */
    int nb_nodes_to_kill = cc.how_many_client_from_type(type);
    std::vector<cafer_core::ClientDescriptor> ntk;
    if (nb_nodes_to_kill > 0) {
        ROS_INFO_STREAM(nb_nodes_to_kill << " nodes of type " << type << " to be killed");
        cc.get_connected_client_with_type(type, ntk);
    }

    /** Kill the nodes */
    for (int i = 0; i < nb_nodes_to_kill; i++) {
        cc.send_local_node_death(ntk[i].ns, ntk[i].id);
        int cpt = 10;
        while (cc.is_client_up(ntk[i].ns, ntk[i].id) && (cpt > 0)) {
            ROS_INFO_STREAM("The node " << ntk[i].id << " is still up.");
            cc.spin();
            cc.sleep();
            sleep(1);
            cpt--;
        }
        ROS_INFO_STREAM("The node " << ntk[i].id << " is down.");

    }

    /** Check the number of nodes killed */
    ROS_INFO_STREAM(cc.how_many_client_from_type(type) << " nodes available of type " << type);

    return 0;
}
```

It checks the number of nodes available with the provided type, and the component sends them an order to be killed. Finally, It's checked if any node with the same type is still alive.