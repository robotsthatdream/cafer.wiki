# The CAFER framework

The core functionalities of CAFER are implemented in C++. Additionally, a wrapper called [component_python.cpp](https://github.com/robotsthatdream/cafer/blob/python_wrapper/src/component_python.cpp) has been created using [Boost.Python](http://www.boost.org/doc/libs/1_54_0/libs/python/doc/) to make its functionalities available in Python.

As CAFER runs on ROS, any example is composed of nodes, topics and services. It is contained into .launch, .cpp and .py files, and it has to be run using the _roslaunch_ and _rosrun_ commands.


* [Compilation](https://github.com/robotsthatdream/cafer/blob/master/README.md)
* [Reference Manual](https://github.com/robotsthatdream/cafer/wiki/Reference-Manual)
* [Example execution (C++)](https://github.com/robotsthatdream/cafer/blob/master/example/README.md)
* [Example explanation (C++)] (https://github.com/robotsthatdream/cafer/wiki/Example-explanation-(CPP))
* [Example execution (Python)](https://github.com/robotsthatdream/cafer/tree/python_wrapper/example_python/README.md)
* [Example explanation (Python)](https://github.com/robotsthatdream/cafer/wiki/Example-explanation-(Python))
* [Data Manager Example (C++)](https://github.com/robotsthatdream/cafer/wiki/Data-Manager-Example)
* [Code Reference](http://robotsthatdream.github.io/namespacecafer__core.html)

IMPORTANT: CAFER is under development and the current version should not be considered as stable.