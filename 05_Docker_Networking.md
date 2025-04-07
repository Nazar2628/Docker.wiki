**Docker networking enables communication between containers and the external world.**
 
There are three types of networking in Docker:  
 
1. Bridge  

1. Host  

1. None
 

 
### Bridge
 
The Bridge driver creates an internal network within a single docker host. Containers placed within this network can communicate with each other.
 
Bridge is default networking option when creating a container.
 
Creating a container
 
```

docker run -d --name nginx01 -p 8081:80 nginx

```

![image](https://github.com/user-attachments/assets/886c78e3-b763-4dec-adef-34e32c42fe5f)
 
when we access the container we have to access with docker host ip address and it's port number
 
![image](https://github.com/user-attachments/assets/9fdba9a7-8367-42b6-9e72-a6374b0f87ba)
 
when we inspect bridge networking, we can find containers in that
 
![image](https://github.com/user-attachments/assets/3609b742-7de9-47ac-a779-e66686b6484d)

![image](https://github.com/user-attachments/assets/b6c00a69-a72b-4c8f-9fb7-63b4242c6ee3)
 
### Host
 
When using the host driver, the container shares the network stack of the Docker host – appearing as if the container is the host itself, from a networking perspective.
 
To create a container on this type of network
 
```

docker run -d --name nginx02 --net host nginx

```
 
### None
 
The none driver simply disables networking for a container, making it isolated from other containers.
 
To create a container on this type of network
 
```

docker run -d --name nginx03 --net none nginx

```


 