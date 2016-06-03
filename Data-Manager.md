The [Manager](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html) class handle ROS messages to store  and access them during an experiment. This class can listen to a ROS topic to store the incoming messages. 

There are two version of [Manager](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html), the _ManagerMap_ and the _MangerQueue_. Each version use a different standard C++ library container to store the data. Only the method to access the data are different between the two. 

### Append Data

This paragraph explain how the Manager retrieve the data and append them in its storage. This part is common to _ManagerMap_ and the _ManagerQueue_. To retrieve messages, the Manager subscribe to a topic. For this, you must use the [listen_to](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html#a250b1434f678c691bf06874d217dfb97) method. The [listen_to](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html#a250b1434f678c691bf06874d217dfb97) method connect the manager to a specific topic.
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

The callback function [add_cb](http://robotsthatdream.github.io/classcafer__core_1_1_manager_base.html#a76db79be0caf95f2a46de1fb8a13efa1) call the add method from the _DerivedClass_ which is _ManagerMap_ or _ManagerQueue_.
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


### Access the data

[ManagerMap](http://robotsthatdream.github.io/namespacecafer__core.html#aeeca41b38fe055782dcf37119bf4f44b) and [ManagerQueue](http://robotsthatdream.github.io/namespacecafer__core.html#ad7d7343715407a0e79a165ebd4aa335e) have differents ways to access the stored data.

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
