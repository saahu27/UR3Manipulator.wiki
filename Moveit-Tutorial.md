# Move Group C++ Interface

In Moveit, the simplest user interface is through the [MoveGroupInterface](http://docs.ros.org/en/noetic/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroupInterface.html) class. It provides easy-to-use functionality for most operations that a user may want to carry out, specifically setting joint or pose goals, creating motion plans, and moving the robot. The interface communicates over ROS topics, services and actions to the [MoveGroup Node](http://docs.ros.org/en/noetic/api/moveit_ros_move_group/html/annotated.html).

In this tutorial, you will use this interface to achieve three simple tasks:

1. Move the robot to a joint target. (Forward kinematics)
2. Move the robot to a pose target. (Inverse kinematics)
3. Move the robot to a pose target in a straight line. (Trajectory generation and tracking)

# Getting Started

Open a terminal using `Ctrl + Alt + T` and run the following command to allow GUIs running in a docker container to be visible on the host pc:
```console
xhost +local:docker
```
Go to Documents folder:
```console
cd Documents
```
Clone this repository there:
```console
git clone https://github.com/saahu27/UR3Manipulator.git
```
Navigate to the `UR3Manipulator/src` directory:
```console
cd UR3Manipulator/src
```
Open the docker container:
```console
docker run -it --rm --name UR3Container -e DISPLAY=:0 -e LOCAL_USER_ID=1000 -v $PWD:/home/user/workspace/src -v /tmp/.X11-unix:/tmp/.X11-unix:rw  --network=host --pid=host --privileged ur3e_image:latest
```
Once you are in the container, run the following command to build the packages in the workspace:
```console
catkin build
```
Now, source the setup.bash file so that you can use those packages in this terminal:
```console
source ~/workspace/devel/setup.bash
```
Split the terminal into four sub-terminals by running the following command:
```console
tmux new-session \; \split-window -v \; \split-window -h \; \select-pane -t 1 \; \split-window -h
```

# Running the Code

Now, split the terminal window into four sub-terminals using tmux. In one of those terminals, run the following command to start the gazebo simulation environment:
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

# Explanation of the Code
The entire code for this tutorial can be found [here](https://github.com/saahu27/UR3Manipulator/blob/Rutvik/src/moveit_tutorial/src/tutorial.cpp).

The first step to write any code for ROS is to initialize a ROS Node and then start that node.
```c++
ros::init(argc, argv, "tutorial");
ros::NodeHandle n;
```
ROS Spinning must be running for the MoveGroupInterface to get information about the robot's state. One way to do this is to start an AsyncSpinner beforehand.
```c++
ros::AsyncSpinner spinner(4);
spinner.start();
```
Next, we define some planning options such as number of attempts, planning time, goal position and orientation tolerance, goal joint tolerance, velocity and acceleration scaling factor.
```c++
MoveitPlanning::PlanningOptions planning_options = MoveitPlanning::PlanningOptions();
planning_options.num_attempts = 10;
planning_options.allow_replanning = true;
planning_options.set_planning_time = 30.0;
planning_options.goal_position_tolerance = 0.01;
planning_options.goal_orientation_tolerance = 0.01;
planning_options.goal_joint_tolerance = 0.01;
planning_options.velocity_scaling_factor = 0.4;
planning_options.acceleration_scaling_factor = 0.4;
```
Next, we create an instance of the MoveGroupInterface class. The MoveGroupInterface class can be easily setup using just the name of the planning group you would like to control and plan for.
```c++
moveit::planning_interface::MoveGroupInterface arm_move_group("manipulator");
```
## Moving to a Joint Goal

Now, we create an instance of the joint target plan.
```c++
moveit::planning_interface::MoveGroupInterface::Plan joint_plan;
```
We now define the joint targets that we want the robot to move to.
```c++
std::map<std::string, double> joint_targets;
joint_targets["elbow_joint"] = 0.94;
joint_targets["shoulder_lift_joint"] = -1.13;
joint_targets["shoulder_pan_joint"] = 1.13;
joint_targets["wrist_1_joint"] = -1.51;
joint_targets["wrist_2_joint"] = 2.51;
joint_targets["wrist_3_joint"] = 3.39;
```
Now, we call the planner to compute the joint target plan. Note that we are just planning, not asking MoveGroupInterface to actually move the robot.
```c++
bool joint_plan_success;
joint_plan_success = ArmController::planToJointTargets(planning_options, arm_move_group, joint_plan, joint_targets);
```
Execute the joint plan if it is successful.
```c++
if(joint_plan_success){
    ROS_INFO("Moving to joint target");
    arm_move_group.execute(joint_plan);
}
```
## Moving to a Pose Goal
Create an instance of pose goal plan
```c++
moveit::planning_interface::MoveGroupInterface::Plan pose_plan;
```
Define the pose goal.
```c++
geometry_msgs::Pose pose_target;
pose_target.position.x = 0.25;
pose_target.position.y = 0.2;
pose_target.position.z = 1.1;
pose_target.orientation.x = -0.707;
pose_target.orientation.y = 0.0;
pose_target.orientation.z = 0.0;
pose_target.orientation.w = 0.707;
```
Call the planner to compute the pose goal plan.
```c++
bool pose_plan_success;
pose_plan_success = ArmController::planToPoseTarget(planning_options, arm_move_group, pose_target, pose_plan);
```
Execute the pose plan if it is successful.
```c++
if(pose_plan_success){
    ROS_INFO("Moving to pose target");
    arm_move_group.execute(pose_plan);
}
```
## Moving to a Pose Goal in a Straight Line
Create an instance of the cartesian plan.
```c++
moveit::planning_interface::MoveGroupInterface::Plan cartesian_plan;
```
Define the start pose of the cartesian path, which is the current pose in this case, and define the waypoints for the path. In this case, we want to follow a straight line, so there will be only one waypoint which will be the end point of the line. For example, if you want to make a polygon, the waypoints will be the vertices of that polygon excluding the start pose.
```c++
geometry_msgs::Pose start_pose = arm_move_group.getCurrentPose().pose;

geometry_msgs::Pose end_pose = start_pose;
end_pose.position.x += 0.1;
end_pose.position.y -= 0.1;
end_pose.position.z -= 0.1;

std::vector<geometry_msgs::Pose> waypoints;
waypoints.push_back(end_pose);
```
Now, plan and execute the cartesian path.
```c++
ArmController::planCartesianPath(start_pose, waypoints, arm_move_group);
```  