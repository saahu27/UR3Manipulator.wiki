- Man has been able to reach space with 32kb of memory and Cobol but has not been able to solve how we implement our own manipulator(Hand) to type like I was doing when this document was typed.
- One can quickly realize that the control problem of the manipulator has been a challenging task due to various reasons like insufficient/unable to modeling of state space representation, solving complex inverse jacobians, and tracking the disturbance among many others.
- In this lab, we use modern libraries to solve the control problem of manipulators for simple tasks using the UR3 manipulator.
- MoveIt is one of the Opensource Libraries which provides the framework for us to solve these complex tasks in real-time.
# Mathematical Modelling of Manipulator
## Manipulator
- Robot manipulators are made up of links, which are connected by joints, to form a kinematic chain. Joints are typically linear or prismatic with a simple end effector for manipulating workpieces. Applications vary from simple tasks such as pick and place operations to navigating complex environments.
## Configuration Space
- The configuration of a manipulator is a complete description of the location of every point on the robot manipulator. When we know the set of all possible configurations, we say we know the configuration space of the robot.
- Ideally, we want to reach every point in this configuration space.
## Control
- The robot control problem is typically decomposed hierarchically into three tasks: path planning, trajectory generation, and trajectory tracking.
- We treat this control problem as an independent joint control model and a feedback control system and perform pick and place trajectories.
- MoveIt and ROS give us an interface to solve forward and inverse kinematic equations and write programs to solve these equations and carry them out on physical robots.



 