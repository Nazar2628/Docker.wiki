## Introduction

Docker volumes are used to persist data generated and used by Docker containers. Unlike bind mounts, volumes are fully managed by Docker, making them a more efficient and portable storage solution. Volumes exist outside the container's filesystem, ensuring that data is retained even when the container stops or is removed.
 
## Creating and Managing Docker Volumes
 
### To create a Docker volume, use the command:

```sh

docker volume create testvol1

```
 
### List all Docker volumes:

```sh

docker volume ls

```

 
### Inspect a specific volume:

```sh

docker volume inspect testvol1

```

 
Here if we observe in image, mountpoint is there which is the default location of volumes
 
## Mounting a Volume Using `-v` or `--mount`
 
### Using `--mount` flag:

```sh

docker run -it --name=srv01 --mount source=testvol1,destination=/data nginx

```

Here we are mounting the existing volume into data folder of srv01 container
 
 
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

 