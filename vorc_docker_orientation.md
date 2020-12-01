# Docker Orientation for VORC

## Docker Basics

* A Docker image is an executable package that includes everything needed to run an application—the code, a runtime, libraries, environment variables, and configuration files. 
* A Docker container is a runtime instance of an image. 

To learn more about Docker images and containers, refer to Docker's has excellent [tutorials and explanations](https://docs.docker.com/get-started/).

## Docker and VORC

The VORC relies on Docker as a component of its automated evaluation system. After we receive submissions, we simulate the competition by running each submitted container concurrently with a separate container that simulates the task environments. Using Docker creates an abstraction layer between submitted solutions and the host system where they will be evaluated. This approach has a number of advantages:
* Teams have control over their execution environment.
* Teams don't have to know the details of the host system to ensure their software runs correctly.
* Likewise, the organizers don't have to know the details of each team's container environment.

Next: [Installing Docker](installing_docker)