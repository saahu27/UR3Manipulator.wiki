# Running the code

Open two terminals. In the first terminal, launch the robot in the gazebo environment and wait for everything to finish loading:
```console
roslaunch ur3e_examples ur3e_gazebo.launch z_height:=0.8
```

In the second terminal, launch Moveit! and Rviz:
```console
roslaunch ur3e_examples ur3e_moveit.launch 
```

# The Entire Code
Next, we step through the code to explain its functionality.

## Launching the robot in Gazebo
Define the arguments for the robot description files and other parameter files:
```xml
<arg name="robot_description_file" default="$(find ur_gazebo)/launch/inc/load_ur3e.launch.xml" doc="Launch file which populates the 'robot_description' parameter."/>
<arg name="joint_limit_params" default="$(find ur_description)/config/ur3e/joint_limits.yaml"/>
<arg name="kinematics_params" default="$(find ur_description)/config/ur3e/default_kinematics.yaml"/>
<arg name="physical_params" default="$(find ur_description)/config/ur3e/physical_parameters.yaml"/>
<arg name="visual_params" default="$(find ur_description)/config/ur3e/visual_parameters.yaml"/>
```
Define the arguments for controller configuration:
```xml
<arg name="controller_config_file" default="$(find ur_gazebo)/config/ur3e_controllers.yaml" doc="Config file used for defining the ROS-Control controllers."/>
<arg name="controllers" default="joint_state_controller pos_joint_traj_controller" doc="Controllers that are activated by default."/>
<arg name="stopped_controllers" default="joint_group_pos_controller" doc="Controllers that are initally loaded, but not started."/>
```
Define the arguments for robot state publisher configuration:
```xml
<arg name="tf_prefix" default="" doc="tf_prefix used for the robot."/>
<arg name="tf_pub_rate" default="500" doc="Rate at which robot_state_publisher should publish transforms."/>
```
Define the arguments for Gazebo parameters:
```xml
<arg name="paused" default="false" doc="Starts Gazebo in paused mode" />
<arg name="gui" default="true" doc="Starts Gazebo gui" />
<arg name="spawn_z" default="0.0" />
<arg name="z_height" default="0.0" />
```
The argument `z_height` is the height at which the base of the robot is. Now, load the robot description on the parameter server:
```xml
<include file="$(arg robot_description_file)">
 <arg name="joint_limit_params" value="$(arg joint_limit_params)"/>
 <arg name="kinematics_params" value="$(arg kinematics_params)"/>
 <arg name="physical_params" value="$(arg physical_params)"/>
 <arg name="visual_params" value="$(arg visual_params)"/>
 <arg name="z_height" value="$(arg z_height)" />
</include>
```
Launch the robot state publisher node:
```xml
<node pkg="robot_state_publisher" type="robot_state_publisher" name="robot_state_publisher">
 <param name="publish_frequency" type="double" value="$(arg tf_pub_rate)" />
 <param name="tf_prefix" value="$(arg tf_prefix)" />
</node>
```
Launch the robot in gazebo:
```xml
<include file="$(find ur_gazebo)/launch/inc/ur_control.launch.xml">
 <arg name="controller_config_file" value="$(arg controller_config_file)"/>
 <arg name="controllers" value="$(arg controllers)"/>
 <arg name="gui" value="$(arg gui)"/>
 <arg name="paused" value="$(arg paused)"/>
 <arg name="stopped_controllers" value="$(arg stopped_controllers)"/>
 <arg name="spawn_z" value="$(arg spawn_z)"/>
</include>
```
## Launching Rviz and Moveit!
By default, we are not in debug mode:
```xml
<arg name="debug" default="false" />
```
By default, hide joint state publisher's GUI:
```xml
<arg name="use_gui" default="false" />
<arg name="use_rviz" default="true" />
```
Specify the planning pipeline:
```xml
<arg name="pipeline" default="ompl" />
```
By default, we will not load the robot description as it is already loaded while launching the robot in gazebo:
```xml
<arg name="load_robot_description" default="false"/>
```
We have the robot in simulation (gazebo), so publish it's joint states:
```xml
<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
 <param name="use_gui" value="false"/>
 <rosparam param="source_list">[/joint_states]</rosparam>
</node>
```
Run the main Moveit! executable with trajectory execution:
```xml
<include file="$(find ur3e_moveit_config)/launch/move_group.launch">
 <arg name="allow_trajectory_execution" value="true"/>
 <arg name="info" value="true"/>
 <arg name="debug" value="$(arg debug)"/>
 <arg name="pipeline" value="$(arg pipeline)"/>
 <arg name="load_robot_description" value="$(arg load_robot_description)"/>
</include>
```
Run Rviz and load the default config to see the state of the move_group node:
```xml
<include file="$(find ur3e_moveit_config)/launch/moveit_rviz.launch" if="$(arg use_rviz)">
 <arg name="rviz_config" value="$(find ur3e_moveit_config)/launch/moveit.rviz"/>
 <arg name="debug" value="$(arg debug)"/>
</include>
```