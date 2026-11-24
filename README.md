# DockerNotes
# Day 1
## Container vs Image
- A container is a running environment for an image
- `docker pull imagename`
- `docker images` - see which images you have
- `docker run imagename` - starts the image in a container
- `docker ps` - all the running containers
- `docker run -d imagename` - runs in the background
- `docker stop containerid` - stops the container; also works with start
- `docker ps -a` - will show you all the running and stopped containers
## Ports
- Container Ports can be the same, but your host ports must be different. 8080, then 8081, then 8082, etc
- `docker run -phostport#:containerport#` - bind ports

#### Day 1 questions
- What is the difference between and image and a container?
    - An image is a read only template that holds the software or the website, and a container is the environment that the image runs in.
- In -p 8080:80, which number is the host port and which is the container port?
  - Port 8080 is the host port, and port 80 is the container port
- If you run docker run -d --name web ... twice, what error do you get, and why does your refresh script need to stop and remove the old container first?
    - Since both have the same name, it will cause a conflict, you must stop the first one or rename. 
