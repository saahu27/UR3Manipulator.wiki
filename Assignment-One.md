- In the previous tutorial, we generated trajectories for the arm to move in a straight line. Now, we extend the arm to perform a trajectory to draw a square.
- Programs you develop will be ROS nodes. Every Node must be included as executables in the Cmakelists.txt file. Observe in the package.
```
# Tactile Controller
add_executable(square src/square.cpp)
target_link_libraries(square ${catkin_LIBRARIES})
```
Here, the square is the filename of our CPP file. we prefer all ros nodes to be placed inside the src folder of the package. for ref, see the package provided and observe the directory structure. (UR3manipulator -> src -> lab_1 -> src -> sqaure.cpp)

- Observe the package.xml file. Every ros package must have the package xml file which contains all the dependencies that the package has.
Firstly, the name of the package. (lab_1 is the package name.)
```console
<?xml version="1.0"?>
<package format="2">
    <name>lab_1</name>
    <version>0.0.0</version>
    <description>Lab 1 to perform a square</description>
```
Build and executables dependencies. 
```console
<buildtool_depend>catkin</buildtool_depend>

    <build_depend>roscpp</build_depend>
    <build_depend>rospy</build_depend>
    <build_depend>moveit_wrapper</build_depend>    

    <exec_depend>roscpp</exec_depend>
    <exec_depend>rospy</exec_depend>
    <exec_depend>moveit_wrapper</exec_depend>
```
you can use the provided package xml file as ref for all the packages you develop during the course by changing the package name.

## Header Files
- Package has a moveit wrapper that has the required header files. you need to include this file to access all/any of the moveit plugins. This is included for you in the package as a starter code.
```cpp
#include <moveit_wrapper/arm_controller.hpp>
```
## Trajectory generation 
- The square is a 4-sided polygon. Planning for a square requires you to generate trajectories from four corners of a square. If we know the center of a square and the length of a side we could plan for a trajectory.
- The configuration space of a manipulator is limited by its joint limits and type of joints. the length of the side should be within the range of reachable workspace.
- It is best if you take these arguments as the user input from the terminal so that it is easier to experiment. You can do these by adding arguments to your launch file. navigate to sqaure.launch inside the package and observe the arguments.
- Now, to perform the trajectory there are two parts to the planning problem. first is, moving our end-effector to one of the corners of our square to start the trajectory.
- This can be done as explained in the previous tutorial to move to a pose goal where the desired pose target is one of the corners of square. 
- To communicate over ROS msgs to specify our Pose target we use the msg type:
```cpp
geometry_msgs::Pose pose1;
```
- Now, we can specify our pose by,
```cpp
pose1.position.x = x_c - side/2;
pose1.position.y = y_c + side/2;
pose1.position.z = z_c;
pose1.orientation.x = 0.707;
pose1.orientation.y = 0.707;
pose1.orientation.z = 0.0;
pose1.orientation.w = 0.0;
```
```cpp
bool pose_plan_success;
pose_plan_success = ArmController::planToPoseTarget(planning_options, arm_move_group, pose_target, pose_plan);
```
- The second part is to plan a cartesian path from corner to corner. Just like above. we recommend using planning options and setting the velocity scaling to be slow to increase the accuracy at first and then experiment with velocity and acceleration scaling.


