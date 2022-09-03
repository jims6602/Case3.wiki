Welcome to the Case3 wiki!

***

#  Use Case 3: Docker-Git integration and creating a custom UBUNTU image

Use case 3: Run a simple java Hello World Program


## Setup 1: the Eclipse IDE and building Maven Project    

Setup workspace was the GitHub repository is located.   

![Setup Workspace](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/Eclipse_workspace.png)

Create a new Maven Project     

![Create Maven Project](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/Eclipse_create_maven.png)   

Click Next  

![Maven Setttings](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/Eclipse_maven_setting.png)   

Select maven-archetype-quickstart 1.1   

![Maven Achetype](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/Eclispe_maven_achetype.png)    

Select the following Maven Archetype Parameters    

![Maven Achetype Parameter](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/Eclipse_maven_archetype_para.png)

## Setup 2: Build images using the Dockerfile

**Sytax:** 
```
docker build -t <image-name> <location of dockerfile>
```
**Example:**

```
Johns-MacBook-Pro:Case3 johnjims6602$ cd /Users/johnjims6602/OneDrive/Documents/GitHub/Case3/docker-git-hello-world

Johns-MacBook-Pro:Case3 johnjims6602$ docker build -t my-java-docker  .

```   

## Step 3: List all the images
**Syntax:**   

```
docker images
```
**Example**   

```
Johns-MacBook-Pro:Case3 johnjims6602$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-java-docker      latest              fe8d5fee0fa4        24 seconds ago      1.06GB
ubuntu              16.04               4a689991aa24        13 days ago         116MB
```  

## Step 4: Running a container from the image. 

**Syntax:**

```
docker run -itd <container-name> 
```
**Example**  

```
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker run -itd  my-java-docker
fd99b105d27508e40a936066a666a3173bec235de1faaf63e9d72548bad77a7c
```   


## Step 5: Look at the log files 

**Syntax:**

```
docker logs -ft  <container-id> 
```
**Example**  

```
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
fd99b105d275        my-java-docker      "java -cp /usr/local…"   43 seconds ago      Up 41 seconds                           affectionate_keldysh
Johns-MacBook-Pro:Case2 johnjims6602$ docker logs -ft  fd99b105d275
2018-11-01T21:51:06.342503900Z Hello World Ping 0
2018-11-01T21:51:07.344042100Z Hello World Ping 1
2018-11-01T21:51:08.345261400Z Hello World Ping 2
2018-11-01T21:51:09.345808100Z Hello World Ping 3
2018-11-01T21:51:10.349051200Z Hello World Ping 4
2018-11-01T21:51:11.349997800Z Hello World Ping 5
2018-11-01T21:51:12.350460400Z Hello World Ping 6
2018-11-01T21:51:13.351539800Z Hello World Ping 7
2018-11-01T21:51:14.352122000Z Hello World Ping 8
2018-11-01T21:51:15.353218400Z Hello World Ping 9
2018-11-01T21:51:16.354056900Z Hello World Ping 10
```

## Step 6: Login into the container to see the file structure   

**Syntax:**   

```
docker exec -it  <container-id> /bin/bash
```
**Example**  

Run the following commands before the for in the HelloWorldPing class stops running

```
Johns-MacBook-Pro:Case3 johnjims6602$ docker exec -it  fd99b105d275 /bin/bash

root@fd99b105d275:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

root@fd99b105d275:/# cd /usr/local/docker-git-hello-world
Dockerfile  pom.xml  src  target

root@fd99b105d275:/# cd /usr/local/docker-git-hello-world/target 
root@fd99b105d275:/# ls
archive-tmp  classes  docker-git-hello-world-0.0.1-SNAPSHOT-jar-with-dependencies.jar  docker-git-hello-world-0.0.1-SNAPSHOT.jar  maven-archiver  maven-status
#exit
```    

### Step 7: Link your DockerHub with your GitHub repository   

![Link to Github](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_link_github.png)

### Select Create Automated Build   

![Create Automated Build ](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_auto_build.png)  

### Select the Github repository   

![Github repository](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_select_repository.png)

### Create Automated Build   

![create_automated_build](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_create_automated_build.png)   

### Trigger Build by clicking the trigger button   

![Trigger Build](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_trigger_build.png)   

### See Build Details by clicking the success    

![Build Details](https://github.com/jims6602/ImageForWiki/blob/master/DockerExamples/Case3/DockerHub_build_details.png) 

## Step 8: Remove all the containers and images

Stop container   
```   
docker stop <container-id>
``` 

Note: To remove an image the corresponding container built from that image will need to be removed.

Remove a specific container   
```   
docker rm <container-id>
```   

Remove all containers    
```
docker rm $(docker ps -a -q)
```

remove image (note: no containers for this image should be running)    
```
docker rmi <image-id>
```

remove all images
```
docker rmi $(docker images -q)
```  

## Step 9: Pull the image from DockerHub and started a container  
(I changed the code on GitHub. DockerHub startup a build when I commited the code.)

### Pulling image from DockerHub   

```
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker pull johnjims6602/case3
```   

### Looking at the images   

```
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
johnjims6602/case3     latest              b175518ca61c        2 hours ago         1.06GB
```    
 

### Running a container from the image

```  
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker run -itd b175518c
a61c1db589ce811a88066fea5b415ab00ae01b8fb2c2300a393d9972807e4ec3b4e0 
```   

## Step 10: Looking at the logs file  

### Get container id

```   
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
1db589ce811a        b175518ca61c        "java -cp /usr/local…"   5 minutes ago       Up 5 minutes                            sleepy_feynman
```   

### Looking at the log file 

``` 
Johns-MacBook-Pro:docker-git-hello-world johnjims6602$ docker logs -ft 1db589ce811a
2018-11-03T22:43:29.156196000Z Hi Ping 0
2018-11-03T22:43:30.156979600Z Hi Ping 1
2018-11-03T22:43:31.121866900Z Hi Ping 2
```   



