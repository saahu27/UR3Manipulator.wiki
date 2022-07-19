
# Changing the origin of spawn of UR3
In order to change the position of the arm on top of a table, we need to change the origin of base link. Base Link coordinates are in the URDF file. URDF file is integrated with a XACRO file. change the dummy link cordinates between the base link of arm and the base link inertia. This allows us to spawn the robot in desired location.



# Move_group
 Overview of how MoveIt works: https://moveit.ros.org/documentation/concepts/


# Adding Collision Objects to Robot Environment
1. We have named our move group arm_move_group
```cpp
moveit::planning_interface::MoveGroupInterface arm_move_group("manipulator");
```
2. MoveIt recognizes collision object of type moveit_msgs::CollisionObject with shapes of Box, Cylinder, Cone & Sphere.

```console
moveit_msgs::CollisionObject collision_obj;
```
3. To get the pose of the robot
```console
geometry_msgs::PoseStamped arm_pose_stamped = arm_move_group.getCurrentPose();
```
arm_move_group is the move_group and getCurrentPose() return the joints information of type geometry_msgs::PoseStamped

4. Collision Object Parameters
```console
std::string primitive_id = "box1";
    shape_msgs::SolidPrimitive primitive;
    std::vector<double> primitive_dim = {0.47,0.55,0.80}; 
    std::string primitive_type = "BOX";
    geometry_msgs::Pose obj_pose;
    obj_pose.orientation.w = 1.0;
    obj_pose.position.x = 0.0;
    obj_pose.position.y = -0.18;
    obj_pose.position.z = 0.40;
```
primitive_id is name of object,primitive_type is type of object. Here, we are passing a string of the type hardcoded so for ros to understand it we need to set this type to a datatype used by shape_msgs::SolidPrimitive. To do this we call the createCollisionObject().

5. Movegroup gets information from the planning Scene. we need to add this collision object to the planning interface of our movegroup that is `arm_move_group`. To add we create a message to planning group of type `moveit_msgs::PlanningScene planning_scene_msg`. we call the `addCollisionObjectToScene()` and create this message.

6. Now we need to publish this information to the movegroup.
```console
planning_scene_msg.is_diff = true;
    ros::Rate loop_rate(100);
    while(ROS::OK()){
        planning_scene_diff_publisher.publish(planning_scene_msg);
        ROS_INFO("published");
        count++;
        loop_rate.sleep();
    }
 ```

# Miscellaneous and errors

The cmakelist contains our project folder name as ur3e_examples and executable file name as example. So, to run the main file

```console
rosrun ur3e_examples example
``` 





