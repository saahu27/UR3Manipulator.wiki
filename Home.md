Welcome to the dockerfile wiki!

Install Ros melodic in your ubuntu system along with other dependencies like a gazebo. If there is an ubuntu version higher than 18.04 in your system, we can make use of Docker, which helps in making containerized applications. Essentially what we want to do is, use what we already have in our present OS and only import those dependencies which need to be installed and make use of all the dependencies in one single application.

INSTALLING DOCKER
Native System Dependencies:
Ubuntu 18.04
Docker can be used in windows Linux and mac. 
Linux is Preferred and recommended as we interact with real systems, native OS makes less time spent in debugging.
Run the following commands to install docker in your ubuntu 18.04
‘’’
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
sudo apt install docker-ce
‘’’
To check the status of the Docker:
                                       sudo systemctl status docker 
Once we install docker and we are inside an application, we must give this application the Sudo access each time to run the command given since by default docker commands can only be run by the root user or by the user in the docker group. The following commands add the user to the docker group.
‘’’
sudo usermod -aG docker ${USER}
su - ${USER}
‘’’

After installing Docker, you need to install Portainer,  which is a tool to bypass the use of all the commands of Docker by giving us a user interface.
PORTAINER INSTALLATION
create the volume that Portainer Server will use to store its database
docker volume create portainer_data
download and install the Portainer Server container:
docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    portainer/portainer-ce:2.9.3
log into your Portainer Server instance by opening a web browser and going to:
https://localhost:9443/

Image:
Docker works by making use of something called containers and images. To know more about this, refer: https://www.docker.com/resources/what-container/
We need to create an image containing Ros melodic and all the other dependencies. To create an image we have two ways, one is the docker hub where we can directly pull images that already exists and the other is to create an image specific to our needs.
Download the docker file from this : https://github.com/kanishkaganguly/GettingStarted/blob/main/docker/ros_starter.Dockerfile
If you observe, we first installed an image using From statement and then started building layers on top of it which are our dependencies. This is how docker images are built.
Run the above docker file by using this command:
docker build -t <nameoftheimage> <docker_file - path>
This creates an image that has all the dependencies we require.
all the necessary launch and working files are there in the folder UR3 which is located in the native os.



Volume mapping and launching the container:
we need to do something called volume mapping which lets us work with this folder in the container created from the above image.
To launch the container:
docker run -it --name <ContainerName> -e DISPLAY=:0 -e LOCAL_USER_ID=1000 -v <file path of the src folder in native>:<file path of the src folder in docker image>:rw  -v /tmp/.X11-unix:/tmp/.X11-unix:rw --network=host --pid=cost  --privileged <image_name>:latest
-e = exec command which lets you run commands in the container terminal
DISPLAY=:0 keeps the display in the native system
LOCAL_USER_ID = 1000 : "tmux terminal address"
-v = volume mapping
we run the container using the Unix socket. File-path - Not sure
rw gives read-write access.
--privileged: runs as sudo
Tmux is already on the docker file and would be installed in the image. Tmux lets you run multiple terminals at one instance.
Now, we have everything to launch our simulation. Run the following steps in order:
URCAPS
In the Tablet of our manipulator, we need to run the external control program in order to pass commands to the robot. Load the ur caps program on the tablet and run it once our driver establishes the network in the next step.
Ros Driver launch : roslaunch ur_robot_driver ur3e_bringup.launch robot_ip:192.168.77.21 kinematics_config:= /home/user/workspace/src/ur3e2_calib.yaml
First time setup : Initially we should generate a calibration file of our robot for our drivers to recognize the robot. This can be done by the helper script.
$ roslaunch ur_calibration calibration_correction.launch \
  robot_ip:=<robot_ip> target_filename:="${HOME}/my_robot_calibration.yaml"
In the above command ur3e2_calib.yaml is the calibration file that is generated.
refer : https://github.com/UniversalRobots/Universal_Robots_ROS_Driver for more information.
After this step, Terminal should show 
Robot connected to reverse interface. Ready to receive control commands.
This will be our ROSCORE. Any other machine in this loop will be connected to this master.
Moveit is a ROS Library which is used for motion planning of manipulators. 
Refer for more information on moveit : https://nu-msr.github.io/me495_site/lecture18_moveit.html#:~:text=Overview-,Overview,a%20single%2C%20unified%20ROS%20interface.
In another instance of terminal launch the moveit: roslaunch ur3e_moveit_config ur3e_moveit_planning_execution.launch
After this step, the terminal should show you can start planning now
In another instance of terminal launch the Rviz: roslaunch ur3e_moveit_config moveit_rviz.launch rviz_config:=$(rospack find ur3e_moveit_config)/launch/moveit.rviz
Display Error:
If we are not able to launch rviz due to a display error, run the command on the native terminal and then start the process again.
xhost +local:docker 
add the robot scene and motion planning, In Rviz. Now the manipulator is ready to take commands and execute them.