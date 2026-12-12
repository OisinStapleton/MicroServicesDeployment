# Lab8 - GHCR - Answered Q's & Images

**Question 1 - Why does the workflow run Maven before building the Docker image?**
Maven is used to compile the application and run dependencies/tests. This allows us to make sure everything is built correctly before the image is created.

**Question 2 - Why can the deployment repository run the application without source code?**
Once the Docker images and packages have been built the application can run without source code. Dockers function is to package whatever is needed in our application into a container so it can be used on any PC. 

**Question3 - Why does Order use catalog rather than localhost?**
Localhost can mean the service (order or catalog) would refer to itself. By using catalog order can communicate with the other service without this becoming a problem.

**Image of containers being started in DockerHub from Intellij terminal.**
![Catalog and Order Docker images](images2/docker-images.png.png)

**Image of get product id after container had been stopped in the terminal.**
![Catalog and Order Docker images](images2/get_screenshot.png)

**Images of container commands allowing the terminal to start the order and catalog services.**
![Catalog and Order Docker images](images2/terminal_commands.png)

