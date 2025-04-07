## 1. Checking Docker Version & Logging In

### Check Docker Version  

```

docker --version

```

Displays the installed Docker version.
 
![image](https://github.com/user-attachments/assets/c7305117-db4d-45bc-b7a8-fdd283f098be)
 
### Login to Docker Hub  

```

docker login

```

Prompts for Docker Hub credentials to authenticate.

## 2. Searching and Pulling Images  

### Search for an Image in Docker Hub  

```sh

docker search <image_name>

```

Lists available images related to the specified name.
 
![image](https://github.com/user-attachments/assets/b3bd9b5a-01a6-4bd7-9790-02a9cddc16ab)
 
### Pull an Image from Docker Hub  

```

docker pull <image_name>

```

Downloads the specified image from Docker Hub.
 
![image](https://github.com/user-attachments/assets/4e5b25ab-a2b0-49fc-8a65-e275db84ef5b)
 
## 3. Inspecting and Listing Images  

### Inspect an Image  

```

docker inspect <image_name>

```

Displays detailed information about the image.
 
![image](https://github.com/user-attachments/assets/8df3f1a3-9af9-49e0-995d-bb983a6a817c)
 
### List Downloaded Images  

```sh

docker images

```

Shows all downloaded images on the local system.
 
![image](https://github.com/user-attachments/assets/0c8f770b-9e8c-43fa-b398-0ac2a9608fb6)
 
## 4. Creating and Managing Containers  

### Create a New Container  

```sh

docker create <image_name>

```

Creates a container from the specified image but does not start it.
 
![image](https://github.com/user-attachments/assets/daeeaf7b-179b-4e47-8ecd-d5958d922127)
 
### Start a Stopped Container  

```sh

docker start <container_id>

```

Starts an existing container.
 
![image](https://github.com/user-attachments/assets/d1338ff7-c6fa-4ccb-a2ab-b165c50243e5)
 
### Stop a Running Container  

```sh

docker stop <container_id>

```

Stops a running container gracefully.
 
![image](https://github.com/user-attachments/assets/26af94f8-1110-4bb5-9ade-5acf2c171331)
 
## 5. Running and Managing Containers  

### Run a Container  

```sh

docker run <image_name>

```

Creates and starts a container from the specified image.
 
![image](https://github.com/user-attachments/assets/1233095e-e2d1-41d2-a9bd-582a0d78bd14)
 
### List Running Containers  

```sh

docker ps

```

Displays currently running containers.
 
![image](https://github.com/user-attachments/assets/822fb7e5-2329-48d9-af50-498ba8544900)
 
### List All Containers (Including Stopped Ones)  

```sh

docker ps -a

```

Shows all containers, including stopped ones.
 
![image](https://github.com/user-attachments/assets/03e7163d-bb16-4763-8281-09845fa0ea20)
 
### Kill a Running Container  

```sh

docker kill <container_id>

```

Forcefully stops a running container.
 
![image](https://github.com/user-attachments/assets/1aeca3bc-3aa5-4b9a-a3d2-439baac497f4)
 
### Execute a Command in a Running Container  

```sh

docker exec -it <container_id> <command>

```

Runs a command inside a running container.
 
## 6. Removing Containers  

### Remove a Stopped Container  

```sh

docker rm <container_id>

```

Deletes a stopped container.
 
![image](https://github.com/user-attachments/assets/a052d1fa-304d-439d-9409-025dc716d1a3)
 
### Remove an Image  

```sh

docker rmi <image_name>

```

Deletes a Docker image from the local system.
 
![image](https://github.com/user-attachments/assets/e2d024c2-2e56-4122-a752-370280cec22d)
 
This guide provides a quick reference for essential Docker commands used for managing images and containers.
 
 