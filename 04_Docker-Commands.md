## 1. Checking Docker Version & Logging In

### Check Docker Version  

```

docker --version

```

Displays the installed Docker version.
 
![image](https://github.com/user-attachments/assets/79ec62dc-a407-47ba-9f90-f2382b27d39c)
 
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
 
![image](https://github.com/user-attachments/assets/3c5c4b77-47b9-413b-b07d-0c259286858c) 
### Pull an Image from Docker Hub  

```

docker pull <image_name>

```

Downloads the specified image from Docker Hub.
 
![image](https://github.com/user-attachments/assets/f0668b5b-d92b-464e-80f5-3e02ae4446d1)
 
## 3. Inspecting and Listing Images  

### Inspect an Image  

```

docker inspect <image_name>

```

Displays detailed information about the image.
 
![image](https://github.com/user-attachments/assets/157de5d5-0503-4743-8e84-087610bb9560)
 
### List Downloaded Images  

```sh

docker images

```

Shows all downloaded images on the local system.
 
![image](https://github.com/user-attachments/assets/d82279bf-3bde-4639-818a-34caf04067e5)
 
## 4. Creating and Managing Containers  

### Create a New Container  

```sh

docker create <image_name>

```

Creates a container from the specified image but does not start it.
 
![image](https://github.com/user-attachments/assets/902dcf15-ab8b-41a4-9676-892c90caa88b)
 
### Start a Stopped Container  

```sh

docker start <container_id>

```

Starts an existing container.
 
![image](https://github.com/user-attachments/assets/65b4279b-0261-4d18-8f18-943888a890f5) 
### Stop a Running Container  

```sh

docker stop <container_id>

```

Stops a running container gracefully.
 
![image](https://github.com/user-attachments/assets/eb86d952-6ef2-4f93-853e-50b29f84d075)
 
## 5. Running and Managing Containers  

### Run a Container  

```sh

docker run <image_name>

```

Creates and starts a container from the specified image.
 
![image](https://github.com/user-attachments/assets/f9b843c9-3745-4052-bb18-f7cff139617a)
 
### List Running Containers  

```sh

docker ps

```

Displays currently running containers.
 
![image](https://github.com/user-attachments/assets/3f936f0f-a54b-4a90-9774-7e2930468ded)
 
### List All Containers (Including Stopped Ones)  

```sh

docker ps -a

```

Shows all containers, including stopped ones.
 
![image](https://github.com/user-attachments/assets/a42b489a-1875-4c2a-97a6-1afdf93b0e7d)
 
### Kill a Running Container  

```sh

docker kill <container_id>

```

Forcefully stops a running container.
 
![image](https://github.com/user-attachments/assets/b96c6c52-6c15-4f77-b94e-f0b871478980)
 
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
![image](https://github.com/user-attachments/assets/c70e159e-34db-4cb8-a0f6-0ac20fd5b35d)
 
### Remove an Image  

```sh

docker rmi <image_name>

```

Deletes a Docker image from the local system.
 
![image](https://github.com/user-attachments/assets/6052aec8-b555-475c-ab2a-b2eb277384fd)
 
This guide provides a quick reference for essential Docker commands used for managing images and containers.
 
 