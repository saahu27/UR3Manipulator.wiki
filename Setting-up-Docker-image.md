## Running a Docker container

- Docker works by making use of something called containers and images. To know more about this, refer [this page](https://www.docker.com/resources/what-container/). 
- This repository contains a dockerfile named `melodic_dockerfile.Dockerfile`. Run the following command to download it to your system:
```console
git clone https://github.com/saahu27/dockerfile.git
```
- If `git` is not installed in your system, run this command to install it:
```console
sudo apt-get install git
```
- Build an image from the given Dockerfile, Navigate to the directory where dockerfile exists:
```console
DOCKER_BUILDKIT=1 docker build -t ur3e_image -f melodic_dockerfile.Dockerfile .
```
| Name, Shorthand   | Description                                                                         |
| ----------------- | ----------------------------------------------------------------------------------- |
| `DOCKER_BUILDKIT=1` | Improvement in performance, storage management, feature functionality, and security |
| `--tag`, `-t`     | Name and optionally a tag in the 'name:tag' format                                  |
| `--file`, `-f`    | Name of the Dockerfile (Default is 'PATH/Dockerfile')                               |
| `.`               | `PATH` is the current directory                                                     |

- Run the created Docker image:
```console
docker run -it -d --name UR3eContainer -e DISPLAY=:0 -e LOCAL_USER_ID=1000 -v /tmp/.X11-unix:/tmp/.X11-unix:rw --network=host --pid=host --privileged ur3e_image:latest
```
| Name, Shorthand                    | Description                                                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `-it`                              | allows interacting with the container once launched                                                        |
| `-d`                               | detached mode, container exits when the root process used to run the container exits                       |
| `--name`                           | name of the container                                                                                      |
| `-e`                               | allows passing environment variables to the container                                                      |
| `DISPLAY=:0`                       | used to specify the X server port, for graphical applications. Get the correct value using `echo $DISPLAY` |
| `LOCAL_USER_ID=1000`               | used to specify the user ID for the container's user. Get the correct value using `echo ($id -u)`          |
| `-v`                               | allows volume mounting                                                                                     |
| `/tmp/.X11-unix:/tmp/.X11-unix:rw` | used to map the host's `/tmp/.X11-unix` folder to the `/tmp/.X11-unix` folder in the container using the `rw` read/write permission |

- Run the created Docker image in native system:
```console
docker run -it -d --name UR3eContainer -e DISPLAY=:0 -v /home/sahruday/Desktop/ur:/home/user/workspace/src --privileged ur3e_image:latest
```
- To open the terminal of the container created
```console
docker exec -it -u user UR3eContainer /bin/bash
```
- Make sure there are no other containers with the same name that are already created. If they exit, remove them using commands or portainer.

