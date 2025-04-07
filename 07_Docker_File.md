A **Dockerfile** is a script-like text document that contains a set of instructions to automate the creation of a Docker image. It defines the base image, dependencies, configurations, and commands that should be executed inside a container.
 
## Basic Docker File Commands
 
**FROM** defines the base image used to start the build process.
 
**ADD** copies the files from a source on the host into the container’s own filesystem at the set destination.
 
**COPY** copies the files from a source on the host into the container’s own filesystem at the set destination.
 
The **ADD** and **COPY** commands perform similar functions, but there are key differences:  
 
1. The **ADD** command can copy data from a URL, whereas the **COPY** command cannot.  

2. When adding a `.zip` or `.tar` file using the **ADD** command, it automatically extracts the contents, whereas the **COPY** command copies the file as is, without extraction.
 
**CMD** can be used for executing a specific command within the container.
 
**ENTRYPOINT** sets a default application to be used every time a container is created with the image.
 
**ENV** sets environment variables.
 
**EXPOSE** associates a specific port to enable networking between the container and the outside.
 
**MAINTAINER** defines a full name and email address of the image creator.
 
**RUN** is the central executing directive for Dockerfiles.
 
**USER** sets the UID (or username) which is to run the container.
 
**VOLUME** is used to enable access from the container to a directory on the host machine.
 
**WORKDIR** sets the path where the command, defined with CMD, is to be executed.
 
**LABEL** allows you to add a label to your Docker image.
 
Now we will create image through a docker file and see the difference between plain and created one
 
First we will pull a plain ubuntu image
 
```

docker pull ubuntu

```

![image](https://github.com/user-attachments/assets/8aaf1d33-97e5-4817-b730-c4c740cb40e4)
 
Create a container using ubuntu plain image
 
```

docker run -dt --name ubuntuplain -p 8080:80 ubuntu

```

![image](https://github.com/user-attachments/assets/b7d18385-17ce-4929-860b-e3f89fe38976)
 
Then try to access from web browser
 
![image](https://github.com/user-attachments/assets/440d8814-612f-4dda-bbc7-d5d28fe9ec53)
 
As there is no any web server which accepts a request, it is giving that response
 
Now we have to create our own image which should contain a web server. For that, we need to write a docker file
 
```

FROM ubuntu
 
LABEL maintainer="thecloudspoc@gmail.com"
 
RUN apt-get update && apt-get -y install apache2
 
EXPOSE 80
 
ENTRYPOINT ["/usr/sbin/apachectl"]
 
CMD ["-D", "FOREGROUND"]
 
``` 

![image](https://github.com/user-attachments/assets/cbb0e7fc-f268-4fcf-9c52-18a52df022f3)
 
![image](https://github.com/user-attachments/assets/a8746be4-e063-406e-acb0-6ecede6d7ae6)
 
Now, we will create a container using our custom image
 
```

docker run -dt --name ubuntuapache -p 8081:80 mani/ubapache

```
 
![image](https://github.com/user-attachments/assets/4e1ba5d5-630d-4cf1-8c26-7355edf08e7f)
 
![image](https://github.com/user-attachments/assets/2a601aa2-8b65-48e5-8120-b85204cbe86d)
 
Now, we can generate image in which we can place html file which serves as an entry point
 
```

FROM ubuntu
 
LABEL maintainer="deep05739@gmail.com"
 
RUN apt-get update && apt-get -y install apache2

EXPOSE 80
 
ENTRYPOINT ["/usr/sbin/apachectl"]

CMD ["-D", "FOREGROUND"]
 
COPY index.html /var/www/html/index.html

VOLUME /var/www/html
 
```

![image](https://github.com/user-attachments/assets/0030822a-3926-46c0-a647-1a887a7a04f3)

![image](https://github.com/user-attachments/assets/cb3dba9f-ab37-49c0-bcb4-9f30f06d6619)
 
Create a container on this image
 
![image](https://github.com/user-attachments/assets/1a5c4da2-566d-4d84-bffb-cd6592ed0d97)

![image](https://github.com/user-attachments/assets/83fae5ba-0096-480f-8321-88af691cfa26)
 
 