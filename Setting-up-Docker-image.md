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