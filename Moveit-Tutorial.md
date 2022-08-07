# Move Group C++ Interface

In Moveit, the simplest user interface is through the [MoveGroupInterface](http://docs.ros.org/en/noetic/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroupInterface.html) class. It provides easy to use functionality for most operations that a user may want to carry out, specifically setting joint or pose goals, creating motion plans, and moving the robot. The interface communicates over ROS topics, services and actions to the [MoveGroup Node](http://docs.ros.org/en/noetic/api/moveit_ros_move_group/html/annotated.html).

In this tutorial, you will use this interface to achieve three simple tasks:

1. Move the robot to a joint target.
2. Move the robot to a pose target.
3. Move the robot to a pose target in a straight line.