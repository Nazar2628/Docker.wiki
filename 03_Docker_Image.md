A Docker Image is a **lightweight** package that contains everything needed to run a **containerized** environment—not just applications.
 
Next, we will see **where** to find and **how** to pull a Docker image into Docker Desktop, which we have previously installed.
 
If we open our docker desktop and search for images, there will be nothing as we didn't pull any images
 
![image](https://github.com/user-attachments/assets/d27344f7-a26e-4f28-8637-c1a1590ddd55)
 
## Where to Find Docker Images
 
Docker images can be found in **Docker Hub**, the official registry for Docker images, or other private/public container registries like:
**Docker Hub** (https://hub.docker.com/)  
**Amazon Elastic Container Registry (ECR)**  
**Google Container Registry (GCR)**  
**Azure Container Registry (ACR)**  
 
## How to Pull a Docker Image into Docker Desktop  
 
### 1. Open Docker Desktop  
Ensure that Docker Desktop is running on your system.  
 
### 2. Open a Terminal or Command Prompt  
Use **PowerShell, Command Prompt, or a Terminal** to run Docker commands.  
 
### 3. Pull the Docker Image
Use the following command to pull an image:
 
```
docker pull <image_name>:<tag>
```
 
![image](https://github.com/user-attachments/assets/4e5b25ab-a2b0-49fc-8a65-e275db84ef5b)
 
### 4. Verify the Downloaded Image
Check if the image has been pulled successfully:
 
![image](https://github.com/user-attachments/assets/8453bf10-331e-40bb-81bf-7ac494eb2683)
 
## create containers on created images
 
### 1. Run the created image
 
### 2. When we try to run it, Docker will ask us to configure the container, such as setting a name, port, etc. If we don't specify anything, it will randomly assign values and create the container.
 
![image](https://github.com/user-attachments/assets/f83c8325-3d79-4b6a-b84f-7295b2e4c90c)
 
### 3. After creating container, go to containers section and click on open with browser
 
![image](https://github.com/user-attachments/assets/4819b92b-7c31-4c48-a55b-0cc592b37c96)
 
### 4. It will show the following image
 
![image](https://github.com/user-attachments/assets/5073d1ce-f598-48a7-961d-0dd1c83b3d83)
 
When we pull a Docker image, we see multiple components getting downloaded. These components are called **layers**.
 
![image](https://github.com/user-attachments/assets/661d5b77-54ac-4467-b925-2c301825d5ec)  
 
Each **layer** represents a **part of the image's filesystem** and may contain changes from previous versions of the image.  
 
If we download the **latest version** of an image, Docker downloads **only the necessary layers**—if some layers already exist on our system, they won’t be downloaded again, saving time and storage.