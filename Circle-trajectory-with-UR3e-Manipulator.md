Follow these steps to perform a circle trajectory with the UR3e Manipulator:

1. Run the docker container following the instructions from [this page](https://github.com/saahu27/UR3Manipulator/wiki/4.-Running-a-Docker-Container). If you are already inside a container, go to step 2.

2. Start a simulation environment and Moveit! following the instructions from [this page](https://github.com/saahu27/UR3Manipulator/wiki/4.-Launching-a-simulation-of-UR3E-with-Moveit!).

3. Set up the collision environment following the steps from [this page](https://github.com/saahu27/UR3Manipulator/wiki/5.-Setting-up-the-environment-in-Rviz).

4. In a new terminal, run the following command to execute a circle trajectory with the robot's end effector:
```console
roslaunch lab_1 circle.launch
```
By default, this command performs a circle trajectory in the xz plane with the center of the circle at the coordinates (0.0,0.3,1.35) m and radius of 0.1 m. For a custom circle trajectory, run the following command:
```console
roslaunch lab_1 circle.launch plane:=xy x_c:=0.25 y_c:=0.2 z_c:=1.1 radius:=0.1
```
The parameters `plane`, `x_c`, `y_c`, `z_c` and `radius` can be replaced with any custom values and the robot will try to follow that trajectory as best as it can.