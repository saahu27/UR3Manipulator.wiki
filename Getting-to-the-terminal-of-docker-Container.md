1. Make sure there is no docker container running already by the name UR3container. To verify, open the browser and go to containers. if there is a container named UR3eConatiainer remove it.
2. To volume map our current folder to a new container, run the following command.
```console
docker run -it -d --name UR3eContainer -e DISPLAY=:0 -v /home/wsl/Downloads/src:/home/user/workspace/src -v /tmp/.X11-unix:/tmp/.X11-unix:rw --privileged ur3e_image:latest
``` 
Note that: /home/wsl/Downloads/src is the location of the folder in the local computer where src contains all our required files.
/home/user/workspace/src is the location inside the docker container.

3. To get into the terminal of the container run the following command
```console
docker exec -it -u user UR3eContainer /bin/bash
```
4. Once you get into the terminal, we want to have multiple instances of this terminal. So, we use Tmux. so, inside the container termianal
```console
tmux
'''
5. Use Ctrl+a as a switch and then use the v and b keys to split the terminal vertically and horizontally.
6. Once you split the terminal, you can move onto the setup documentation page.