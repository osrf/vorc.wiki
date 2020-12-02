# Overview
This guide will walk you through a process of building your Docker image by starting with a base image environment and executing commands to set up your system, just as you would when working directly on a host. You will then save your results by committing these commands back to the image. 

### Notes:
* This method of working may be more intuitive to first-time Docker users who are accustomed to working directly on the host machine.
* The final step of committing back to the image is crucial. If you do not commit your work, it will not be saved to the Docker image.
* If you are comfortable with Docker you may prefer to create the image using a Dockerfile and entrypoint script.

# Development Process
Follow the steps below to build your image:
* [Pull the Base Image](docker_pull_base)
* [Modify the Container Environment](docker_modify_container)
* [Commit Changes](docker_commit_changes)
* [Repeat](docker_repeat)

# Push to Dockerhub
* Completing process above will create a local Docker image on your host machine.
* Before submitting your solution, you will need to push this image to the DockerHub repository you created.
* [Click here to see instructions for pushing your image to your DockerHub repository](docker_push_instructions).