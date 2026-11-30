# DockerNotes
## Day 1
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
- What is the difference between an image and a container?
    - An image is a read-only template that holds the software or the website, and a container is the environment that the image runs in.
- In -p 8080:80, which number is the host port and which is the container port?
  - Port 8080 is the host port, and port 80 is the container port
- If you run docker run -d --name web ... twice, what error do you get, and why does your refresh script need to stop and remove the old container first?
    - Since both have the same name, it will cause a conflict, you must stop the first one or rename. 

## Day 2
## What is GitHub Actions?
- Automate workflows > Test, Build, & Deploy
- CI/CD Pipeline
  - Integration with other softwares
```
name: ci # Name of workflow

on: # Names of GitHub events that trigger the workflow
  push: # Pushes with a version tag
    tags:
      - 'v*'

jobs: # This is the part that gets executed when the event happens. 
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Login to Docker Hub # Docker Hub Login, GitHub secrets, added with Docker username and password. 
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Docker meta
        id: meta
        uses: docker/metadata-action@v5 
        with:
          images: apatel1406/aws-lb
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=semver,pattern={{major}}

      - name: Build and push # Builds and pushes to Docker 
        uses: docker/build-push-action@v7
        with:
          context: ./Project6
          push: true
          tags: ${{ steps.meta.outputs.tags }}
```
