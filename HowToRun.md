This is a Spring Boot application intended to shorten a given url.

To compile and package this application you will need at least a Java JDK1.8 or higher.

**To package it run:**
```
./mvnw package
```

**Now, you have two ways to run this application:**
1. Directly from terminal, as a Java Application:
```
java -jar target/urlshortener-1.0.0.jar  (check the target folder to see what is the current version)
```
And the application should run gracefully.

2. Run in a Docker Container:
```
sudo ./mvnw install dockerfile:build (use sudo only if your need sudo to run docker in your computer)
sudo docker run -p 8080:8080 -t muhamadsugui/urlshortener
```
And the Docker container should start gracefully.





