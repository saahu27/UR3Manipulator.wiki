
# Environment Setup
To recreate the environment of our manipulator, we need to add collision objects which are in our manipulator environment to our move group explained earlier. The collision objects are already of known dimensions so the dimensions have been hard coded while creating the object. But, what if we want take the dimensions from the user? 
# Getting user arguments using the launch file
Here, we get the dimensions of the walls(length and width) around the manipulator from the user as arguments in the launch file and use them in our ros node to create the environment. we take these arguments in the launch file. scene_setup is the name of our cpp executable node initlaized by using       `ros::init(argc, argv, "scene_setup")`
```xml
<launch>
    <arg name="dist" default="0.5"/>
    <arg name="wid" default="1.05"/>

    <node name="scene_setup" pkg="ur3e_examples" type="scene_setup" output="screen">
        <param name="distance" value="$(arg dist)"/>
        <param name="width" value="$(arg wid)"/>
    </node>
</launch>
```
In our ros node, we get these arguments by using:
```python
ros::NodeHandle n;
n.getParam("/scene_setup/distance", distance);
n.getParam("/scene_setup/width", width);
```

#launching the launch file
```console
roslaunch ur3e_examples setup.launch dist:=1.0 wid:=2.0
```
# adding collision objects 
This has been explained here:
https://github.com/saahu27/UR3Manipulator/wiki/MoveIt



