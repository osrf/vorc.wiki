# Pull the Base Image

We begin be acquiring a basic Docker image to use as our initial working environment. Run: 
```
docker run --name my_container -it ros:melodic-ros-base
```
* This will pull the `ros:melodic-ros-base` image from DockerHub and create a container of that image called `my_container`.
* `-it` is added so that when this is complete, it starts an interactive Bash session for you to run commands.
* This may take a few minutes to run while it downloads and extracts the image layers.

| [Up: Manual Image Development Process](docker_image_manual_build#development-process) | [Next: Modify Container Environment] (docker_modify_container)|
|---------------------------------------------------------------------------------------|----------------------------------------|
