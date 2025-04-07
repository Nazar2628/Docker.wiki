## Introduction

Docker volumes are used to persist data generated and used by Docker containers. Unlike bind mounts, volumes are fully managed by Docker, making them a more efficient and portable storage solution. Volumes exist outside the container's filesystem, ensuring that data is retained even when the container stops or is removed.
 
## Creating and Managing Docker Volumes
 
### To create a Docker volume, use the command:

```sh

docker volume create testvol1

```

![image](https://github.com/user-attachments/assets/a962b397-5597-4eb4-9874-a84d5c264bb7)
 
### List all Docker volumes:

```sh

docker volume ls

```

![image](https://github.com/user-attachments/assets/de73492d-766f-4bf7-8e0a-e26cd23a985e)
 
### Inspect a specific volume:

```sh

docker volume inspect testvol1

```

![image](https://github.com/user-attachments/assets/74f8e86f-6741-4a02-a170-4812b8ab9560)
 
Here if we observe in image, mountpoint is there which is the default location of volumes
 
## Mounting a Volume Using `-v` or `--mount`
 
### Using `--mount` flag:

```sh

docker run -it --name=srv01 --mount source=testvol1,destination=/data nginx

```

Here we are mounting the existing volume into data folder of srv01 container
 
![image](https://github.com/user-attachments/assets/4d371271-8561-47a1-9960-e28c1af6e145)

![image](https://github.com/user-attachments/assets/9ed97443-963c-41cc-8976-68b82c247050)
 
### Using `-v` flag:

```sh

docker run -it --name srv04 -v testvol1:/data nginx

```

This is another form of above command
 
### Sharing volumes between containers:

```

docker run -it --volumes-from srv01 --name srv02 centos /bin/bash

```

Here we are sharing the volume of already created container

## Mounting a Host Directory as a Data Volume
 
### Create a directory and file on the host system:

```sh

mkdir files

cd files

touch file.txt

```
 
### Mount the host directory inside a container:

```sh

docker run -it --name srv05 -v "$(pwd)":/data1 centos

```

Here we are making our current working directory as volume rather than creating it in default location
 
## Removing a Docker Volume

```sh

docker volume rm [volume_name]

```

 