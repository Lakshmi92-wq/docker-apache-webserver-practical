# Docker Apache Web Server Deployment

## 1. Project Overview

This project demonstrates the deployment of an Apache HTTP Server using Docker on Ubuntu Linux (WSL).

The objective is to containerize a web server, configure port mapping, create a custom HTML webpage, and access the application through a web browser.

## 2. Technologies Used

- Docker
- Apache HTTP Server (httpd:2.4)
- Ubuntu Linux
- Windows Subsystem for Linux (WSL)
- HTML
- GitHub

## 3. Project Architecture

```text
Windows Host (WSL Ubuntu)
          |
          |
     Docker Engine
          |
          |
   Apache Container
      (httpd:2.4)
          |
          |
    Port Mapping
     8081 : 80
          |
          |
    Custom HTML Page
          |
          |
   Browser Access
 http://localhost:8081
```

## 4. Implementation Steps

### Step 1: Pull Apache Docker Image

```bash
docker pull httpd:2.4
```

### Step 2: Create and Run Docker Container

```bash
docker run -dit --name legacy-snap -p 8081:80 httpd:2.4
```

### Step 3: Verify Running Container

```bash
docker ps
```

### Step 4: Create Custom HTML Webpage

Created an `index.html` file containing a customized welcome message.

### Step 5: Copy HTML File into Docker Container

```bash
docker cp index.html legacy-snap:/usr/local/apache2/htdocs/index.html
```

### Step 6: Verify HTML File Inside Container

```bash
docker exec legacy-snap cat /usr/local/apache2/htdocs/index.html
```

### Step 7: Access Application

Opened the application using:

`http://localhost:8081`

Successfully accessed the custom webpage hosted by Apache inside the Docker container.

## 5. Project Screenshots

### Docker Container Running

![Docker Container Running](docker%20ps.png)

### Custom Apache Webpage

![Apache Custom Webpage](webpage%20portal.png)

## 6. Important Docker Commands

| Command | Description |
|---|---|
| `docker images` | List Docker images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs legacy-snap` | View container logs |
| `docker inspect legacy-snap` | Inspect container details |
| `docker stop legacy-snap` | Stop container |
| `docker start legacy-snap` | Start container |
| `docker exec -it legacy-snap bash` | Access container shell |

## 7. Learning Outcomes

- Understanding Docker images and containers.
- Deploying Apache HTTP Server using Docker.
- Configuring Docker port mapping.
- Creating and deploying a custom HTML webpage.
- Copying files between the host and Docker container.
- Verifying container status and application availability.
- Executing commands inside a running container.

## 8. Future Enhancements

- Implement Docker Volumes for persistent storage.
- Explore Docker Networking.
- Create custom Docker images using Dockerfiles.
- Deploy multi-container applications using Docker Compose.
- Integrate Jenkins with Docker for CI/CD automation.
- Deploy containerized applications using Kubernetes.

## Author

**Lakshmi Ganesh**

Linux | DevOps | Docker | Jenkins | Kubernetes

GitHub: https://github.com/Lakshmi92-wq
