
**To work correctly within Eclipse, even with Lombok in pom.xml, it is required to install Lombok in Eclipse.**
To do that:

1. Exit Eclipse
2. Find lombok jar in ~/.m2/repository/org/projectlombok/lombok/version.x
3. From shell type: java -jar lombok-x.y.z.jar
4. Point it to your Eclipse installation

**When you decide to stop your container:**
```
sudo docker ps
sudo docker stop <CONTAINER_ID>
```

**To publish this image in DockerHub:**
```
Change muhamadsugui by your own DockerID.

sudo docker login --username=muhamadsugui --password=xxxx
sudo docker push muhamadsugui/urlshortener
```

**Docker image of this project in DockerHub**:
```
muhamadsugui/urlshortener
```