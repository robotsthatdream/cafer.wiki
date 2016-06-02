The [Manager](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html) class handle ROS msg like a container. The goal here is to provide a memory in the architecture. 


### Append Data

Listen to a topic and store the data :
The listen to method connect the manager to a specific topic.
```cpp
       /**
         * @brief Connects to a specific topic and listen to it.
         * @param The topic to listen to.
         */
        void listen_to(const std::string& topic, io type_io = ADD)
        {
            if (type_io == ADD) {
                _subcriber.reset(new ros::Subscriber(ros_nh->subscribe(topic, 10, &ManagerBase::add_cb, this)));
            }
        }
```
And with the add_cb callback function, the manager store the data.
```cpp    
        /**
         * @brief The callback function used to process messages from the listened topic.
         * @param msg
         */
        void add_cb(const shared_ptr<Msg>& msg)
        {
            static_cast<DerivedClass *>(this)->add(*msg);
        }
```
The add method is specific to the container used.

### The containers and Access the data

Two version of the Manager class is provided to store the data : [ManagerMap](http://robotsthatdream.github.io/namespacecafer__core.html#aeeca41b38fe055782dcf37119bf4f44b) and [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e)

#### ManagerMap
The [ManagerMap](http://robotsthatdream.github.io/namespacecafer__core.html#aeeca41b38fe055782dcf37119bf4f44b) store his data in an [std::unordered_map](http://www.cplusplus.com/reference/unordered_map/unordered_map/). The keys are the header.seq provided in the message ([std_msgs/header](http://docs.ros.org/api/std_msgs/html/msg/Header.html)).

You can access the data in two different ways :
* The method _get_ provide a random access to the data
* The method _search_ provide a access to a specific data with a key  

The [ManagerMap](http://robotsthatdream.github.io/namespacecafer__core.html#aeeca41b38fe055782dcf37119bf4f44b) is a typedef of [Manager\<Msg, std::unordered_map\<u_int32_t, Msg\>\>](http://robotsthatdream.github.io/classcafer__core_1_1_manager_3_01_msg_00_01std_1_1unordered__map_3_01u__int32__t_00_01_msg_01_4_01_4.html). The both semantics are allowed but for a lighter and more readable code it is better to use the [ManagerMap](http://robotsthatdream.github.io/namespacecafer__core.html#aeeca41b38fe055782dcf37119bf4f44b) word.

#### ManagerQueue
The [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e) store his data in a [std::deque](http://www.cplusplus.com/reference/deque/deque/) that is a double ended queue. You can append and access to both ends. But in this case, the [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e) is use as a FIFO (First In First Out) container. So, this Data Manager behave like a buffer where stored the data only to use them in a short time scale. 
You can access the data by the method _get_. _get_ return the first element added.

The [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e) is a typedef of [Manager\<Msg, std::deque\<Msg\>\>](http://robotsthatdream.github.io/classcafer__core_1_1_manager_3_01_msg_00_01std_1_1deque_3_01_msg_01_4_01_4.html). The both semantics are allowed but for a lighter and more readable code it is better to use the [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e) word.
