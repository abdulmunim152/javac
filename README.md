(1) Docker (Pull Docker Image & Run Java)
1. Check Docker version:
docker --version
2. Go to Docker Hub -> search oraclejava -> copy the docker pull command/image link.
3. Pull the image:
docker pull tikivn/oraclejava:11.0.16-jdk
4. List available images:
docker images
5. Create and run a container:
docker run -it --name myjav tikivn/oraclejava:11.0.16-jdk bash
6. Check Java version inside the container:
java -version
7. Create the Java file:
cat > hello.java
(Paste code, then press Ctrl + D to save and exit)
8. Compile the program:
javac hello.java
9. Run the program:
java hello
10. Exit the container:
exit

(2) Custom Docker Image
1. Create folder, enter it, and open VS Code (run one line at a time):
mkdir my-docker-app
cd my-docker-app
code .
2. Inside VS Code, create index.html.
3. Create Dockerfile (no extension) with:
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
4. Build the custom image:
docker build -t my-docker-app .
5. Verify the image:
docker images
6. Run the container:
docker run -d -p 8080:80 --name myweb my-docker-app:latest
(Use 8081:80 if port 8080 is already in use)
Bullet To remove a container:
docker rm myweb
Bullet To rebuild & restart after editing index.html:
docker build -t my-docker-app .
docker rm -f myweb
docker run -d -p 8080:80 --name myweb my-docker-app:latest

(3) Push Image to Docker Hub
1. Verify whether the container is running:
docker ps
2. Log in to Docker Hub:
docker login
(Should show: Login Succeeded)
3. Tag the image with your username:
docker tag my-docker-app abdulmunim152/my-docker-app
4. Push the image to Docker Hub:
docker push abdulmunim152/my-docker-app

Cleanup Commands
docker ps -a              (Lists all containers)
docker stop <container-id>
docker rm <container-id>
docker images             (Lists all images)
docker rmi <image-name>

