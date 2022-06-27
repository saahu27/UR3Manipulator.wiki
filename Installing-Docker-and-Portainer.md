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
3. Use the following command to set up the repository (replace `$(lsb_release -cs)` with the correct ubuntu codename. For example, ubuntu 18.04 is codenamed `bionic` and ubuntu 20.04 is codenamed `noetic`):
```console
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
## Install Docker Engine
1. Update the `apt` package index, and install the latest version of Docker Engine and containerd:
```console
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
2. Verify the Docker Engine installation by running the `hello-world` image:
```console
sudo docker run hello-world
```
This command downloads a test image and runs it in a container. When the container runs, it prints a message and exits.

## Post-installation steps
You need to use `sudo` to run docker commands. Follow these steps to ensure that you don't need `sudo` to run docker containers.
1. Create the `docker` group:
```console
sudo groupadd docker
``` 
2. Add your user to the `docker` group:
```console
sudo usermod -aG docker $USER
```
3. Log out and log back in to re-evaluate your group membership.
4. Verify that you can run `docker` commands without `sudo`:
```console
docker run hello-world
```
5. If you encounter an error similar to `Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied` then run the following commands:
```console
sudo chmod 666 /var/run/docker.sock
sudo systemctl restart docker
```
## Portainer Installation
Portainer is a lightweight management UI which allows you to easily manage your different Docker environments. Follow these steps to install Portainer.

1. Create a volume:
```console
docker volume create portainer_data
```
2. Launch a new Portainer container:
```console
docker run -d -p 8000:8000 -p 9443:9443 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```
3. Go to [localhost:9443](https://localhost:9443/) on any browser.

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
