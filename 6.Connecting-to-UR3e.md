Follow these instructions to connect your system to UR3e:

- In the Tablet of our manipulator, we need to run the external control program in order to pass commands to the robot. Load the ur caps program on the tablet and run it once our driver establishes the network in the next step.

- Ros Driver launch: 
```console
roslaunch ur_robot_driver ur3e_bringup.launch robot_ip:192.168.77.21 kinematics_config:= /home/user/workspace/src/ur3e2_calib.yaml
```
- For first time setup, we should generate a calibration file of our robot for our drivers to recognize the robot. This can be done by the helper script:
```console
roslaunch ur_calibration calibration_correction.launch robot_ip:=<robot_ip> target_filename:="${HOME}/my_robot_calibration.yaml"
```
- In the above command ur3e2_calib.yaml is the calibration file that is generated, refer [this page](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver) for more information.

- After this step, Terminal should show `Robot connected to reverse interface. Ready to receive control commands`. This will be our ROSCORE. Any other machine in this loop will be connected to this master.

- MoveIt! is a ROS Library which is used for motion planning of manipulators, refer to [this page](https://nu-msr.github.io/me495_site/lecture18_moveit.html#:~:text=Overview-,Overview,a%20single%2C%20unified%20ROS%20interface) for more information on MoveIt!.

- In another instance of terminal launch the MoveIt!: 
```console
roslaunch ur3e_moveit_config ur3e_moveit_planning_execution.launch
```
- After this step, the terminal should show `you can start planning now`.

- In another instance of terminal launch the Rviz: 
```console
roslaunch ur3e_moveit_config moveit_rviz.launch rviz_config:=$(rospack find ur3e_moveit_config)/launch/moveit.rviz
```
- If you are not able to launch rviz due to a display error, run the command on the native terminal and then start the process again:
```console
xhost +local:docker 
```
- Now the manipulator is ready to take commands and execute them.
