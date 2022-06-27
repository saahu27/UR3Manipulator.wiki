# Installing Docker and Portainer

The following instructions are for a Linux system. For other systems, refer [the official Docker installation page](https://docs.docker.com/engine/install/). Docker can be installed in Windows, macOS and Linux. Linux is preferred and recommended as we interact with real systems.

## Uninstall old versions
Run the following command to ensure that any older version of docker installed in your system is uninstalled.
```console
sudo apt-get remove docker docker-engine docker.io containerd runc
```
It's OK if `apt-get` reports that none of these packages are installed.

## Set up the repository
1. Update the `apt` package index and install packages to allow `apt` to use a repository over HTTPS:
```console
sudo apt-get update
sudo apt-get install \
     apt-transport-https \
     ca-certificates \
     curl \
     gnupg \
     lsb-release
```
2. Add docker's official GPG key:
```console
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
3. Use the following command to set up the repository:
```console
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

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
