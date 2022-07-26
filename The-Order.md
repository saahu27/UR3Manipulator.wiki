1.  [Installation of Docker](https://github.com/saahu27/UR3Manipulator/wiki/2.-Installing-Docker-and-Portainer)                                                  
This is to be done only once. You can check the status of docker by the following command.                                                                  
```console
sudo systemctl status docker
```
Docker is kind of a virtual machine but more efficient. to learn more you can use this -> https://docs.docker.com/get-started/                               

2. [Building Docker image](https://github.com/saahu27/UR3Manipulator/wiki/3.-Building-a-Docker-Image)

- You need to build the image only once. Using this image we create containers.                                                                                      
- These instructions are to be repeated only once.

3.  [Running a docker container](https://github.com/saahu27/UR3Manipulator/wiki/4.-Running-a-Docker-Container)                                                
- Keep in mind these are the instructions that you have to repeatedly run to get to the Docker terminal.
- In Order to be unambiguous on the run command here is an example.                                                                                         
```console
docker run -it -d --name UR3eContainer -e DISPLAY=:0 -e LOCAL_USER_ID=1000 -v /tmp/.X11-unix:/tmp/.X11-unix:rw -v <file path of src folder in native system>:/home/user/workspace/src:rw --network=host --pid=host --privileged ur3e_image:latest
```                                                                                                                                                      
In the above command, **file path of src folder in native system** is to be replaced with the file path of your src folder. let's say i cloned my repository to downloads folder, the file path could be like this : \home\downloads\UR3manipulator\src To know your file path, navigate to your repository in terminal and use 
```console 
pwd
```                                                                                       
4. [Launching the simulations](https://github.com/saahu27/UR3Manipulator/wiki/4.-Launching-a-simulation-of-UR3E-with-Moveit!)                   
- Here, we launch our UR3 manipulator in a simulation using a gazebo and Rviz.\

5. [Adding Collision Objects](https://github.com/saahu27/UR3Manipulator/wiki/MoveIt) 
- In this, we discuss how we can add collision objects to our environment.

6. [Setting up the Environment](https://github.com/saahu27/UR3Manipulator/wiki/5.-Setting-up-the-environment-in-Rviz)
- In this, we run the launch file, to see our setup in rviz.                                                                                              

7. [Square trajectory](https://github.com/saahu27/UR3Manipulator/wiki/Square-trajectory-with-UR3e-Manipulator)

8. [Circle trajectory](https://github.com/saahu27/UR3Manipulator/wiki/Circle-trajectory-with-UR3e-Manipulator)
9. [Connecting to UR3](https://github.com/saahu27/UR3Manipulator/wiki/6.Connecting-to-UR3e)
- These are set of commands that are needed to connect to the real UR3 manipulator robot.