# Move Group C++ Interface

In Moveit, the simplest user interface is through the [MoveGroupInterface](http://docs.ros.org/en/noetic/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroupInterface.html) class. It provides easy to use functionality for most operations that a user may want to carry out, specifically setting joint or pose goals, creating motion plans, and moving the robot. The interface communicates over ROS topics, services and actions to the [MoveGroup Node](http://docs.ros.org/en/noetic/api/moveit_ros_move_group/html/annotated.html).

In this tutorial, you will use this interface to achieve three simple tasks:

1. Move the robot to a joint target.
2. Move the robot to a pose target.
3. Move the robot to a pose target in a straight line.

# Getting Started

Before starting the tutorial, make sure that you have cloned this repository and opened a docker container and volume mapped the src folder from this repository to the src folder in the container. Once you are in the container, run the following command to build the packages in the workspace:
```console
catkin build
```
Now, source the setup.bash file so that you can use those packages in this terminal:
```console
source ~/workspace/devel/setup.bash
```

# Running the Code

Now, split the terminal window into four sub terminals using tmux. In one of those terminals, run the following command to start the gazebo simulation environment:
```console
roslaunch ur3e_setup ur3e_gazebo.launch z_height:=0.8
```
In a different terminal, run the following command to start Moveit! and open rviz for visualization:
```console
roslaunch ur3e_setup ur3e_moveit.launch
```
In a different terminal, run the following command to add the collision objects to the environment to avoid collisions:
```console
roslaunch ur3e_setup setup.launch dist:=1.0 wid:=2.0
```
In a different terminal, run the following command to start the tutorial:
```console
rosrun moveit_tutorial tutorial
```
Once you run the command stated above, open gazebo window to see the robot end effector moving to the joint goal first, then move to the pose goal and then move to another pose goal in a straight line.