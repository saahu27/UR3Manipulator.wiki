Follow these steps to perform a square trajectory with the UR3e Manipulator:

1. Run the docker container following the instructions from [this page](https://github.com/saahu27/UR3Manipulator/wiki/4.-Running-a-Docker-Container). If you are already inside a container, go to step 2.

2. Start a simulation environment and Moveit! following the instructions from [this page](https://github.com/saahu27/UR3Manipulator/wiki/4.-Launching-a-simulation-of-UR3E-with-Moveit!).

3. Set up the collision environment following the steps from [this page](https://github.com/saahu27/UR3Manipulator/wiki/5.-Setting-up-the-environment-in-Rviz).

4. In a new terminal, run the following command to execute a square trajectory with the robot's end effector:
```console
roslaunch lab_1 square.launch
```
By default, this command performs a square trajectory in the xy plane with the center of the square at the coordinates (0.25,0.2,1.1) m and side length of 0.2 m. For a custom square trajectory, run the following command:
```console
roslaunch lab_1 square.launch plane:=xz x_c:=0.2 y_c:=0.3 z_c:=1.2 side:=0.2
```
The parameters `plane`, `x_c`, `y_c`, `z_c` and `side` can be replaced with any custom values and the robot will try to follow that trajectory as best as it can.