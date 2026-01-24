# Docker 

## The Problem Docker Solves (Real-World Scenario)

### Shared Development Environment Issues

- Two developers (**Sarah** and **John**) work on the same codebase
- They use shared libraries and dependencies
- John updates a library version on his system
- Sarah pulls the latest code and faces:
  - Dependency conflicts
  - Compatibility issues
  - Application works on John’s machine but fails on hers

### Common Pain Points

- Inconsistent development environments
- Dependency/version conflicts
- Hard-to-reproduce bugs
- Debugging delays
- The classic phrase:
  > **“It works on my machine”**

---

## The Solution: Docker

Sarah decides to **containerize the application using Docker**.

### What Changes?

- Application is packaged into a **container**
- Container includes:
  - Application code
  - Libraries & dependencies
  - Runtime
  - Required environment configuration
- Application runs inside an **isolated environment**

### Benefits

- No dependency conflicts
- No environment inconsistency
- Same behavior across all systems
- Everyone runs the **same container**

> If it works in the container, it works everywhere.

---

## What is Docker?

**Docker** is an **open-source platform** that allows you to:

- Build
- Package
- Deploy
- Run applications using **containerization**

### Containerization

- Lightweight virtualization
- Packages application + dependencies into a **container**
- Containers are:
  - Portable
  - Consistent
  - Isolated
  - Fast

### What a Docker Container Includes

- Application code
- Runtime
- Libraries
- System tools (only what is needed)

### Key Promise of Docker

> The same container runs the same way on every system.

---

## Why Docker is Powerful

- Eliminates environment-specific bugs
- Removes dependency conflicts
- Improves collaboration
- Speeds up development and deployment
- Ends:
  > “It works on my machine” problems

---

## What are Virtual Machines (VMs)?

### Definition

A **Virtual Machine** is an emulation of a physical computer running inside another computer.

### Characteristics

- Runs a **full guest operating system**
- Has its own:
  - CPU
  - Memory
  - Storage
  - OS
- Managed by a **hypervisor**

### Examples of VM Software

- VMware
- VirtualBox

### Use Case Example

- Host OS: Windows
- Guest OS: Linux (Ubuntu)
- Used to run Linux-only applications

---

## Virtual Machine Architecture


Hardware <br>
└── Host OS <br>
└── Hypervisor <br>
├── VM 1 (Guest OS + App + Libraries) <br>
├── VM 2 (Guest OS + App + Libraries) <br>
└── VM 3 (Guest OS + App + Libraries) <br>

### VM Downsides

- Heavyweight
- Slow startup
- High resource usage
- Each VM needs a full OS

---

## Docker Architecture

Hardware <br>
└── Host OS <br>
└── Docker Engine <br>
├── Container 1 (App + Libs) <br>
├── Container 2 (App + Libs) <br>
└── Container 3 (App + Libs) <br>

### Key Difference

- **No guest OS**
- Containers share the **host OS kernel**
- Much lighter and faster

---

## Docker vs Virtual Machines – Comparison

| Feature | Virtual Machines | Docker Containers |
|------|------------------|------------------|
| Size | Large | Lightweight |
| Startup Time | Slow (OS boot required) | Fast (instant) |
| Resource Usage | High | Low |
| OS Requirement | Full guest OS | No guest OS |
| Isolation | Strong (separate OS) | Process-level isolation |
| Portability | Limited | Highly portable |
| Scalability | Heavy | Easy & fast |
| Deployment | Slower | Faster |
| Tooling | VM-specific tools | Docker ecosystem |

---

## Development Workflow Comparison

### Virtual Machines

- Slow setup
- Heavy resource usage
- OS-level configuration needed
- Harder to scale

### Docker

- Fast setup
- Minimal resource usage
- Simple dependency management
- Easy scaling (add containers)

---

## Why Docker is So Popular

- Efficient
- Lightweight
- Fast startup
- Highly portable
- Easy to scale
- Ideal for microservices & cloud-native apps

---

## Final Takeaways

- Docker solves dependency and environment issues
- Containers are lightweight compared to VMs
- Docker enables consistent behavior across systems
- Virtual machines emulate full computers
- Docker containers share the host OS kernel
- Docker is faster, smaller, and more scalable

---

## One-Line Summary

> **Docker packages your application and everything it needs into a portable, lightweight container that runs the same everywhere.**


---

# Docker Architecture – How Docker Works Under the Hood

Understanding Docker architecture helps clearly see **how Docker components interact**, what happens behind the scenes, and how containers are created, managed, and distributed.

---

## High-Level Docker Architecture

At a high level, Docker consists of:

- **Host Operating System**
- **Docker Engine**
- **Docker Images**
- **Docker Containers**
- **Docker Registry**

All these components work together to make containerization possible.

---

## Host Operating System

- The **host OS** is the operating system installed on your machine
- Examples:
  - Windows
  - macOS
  - Linux
- Docker runs **on top of the host OS**

---

## Docker Engine

Docker Engine is the **core of Docker**.  
It is responsible for building images and running containers.

### Docker Engine is made up of:

1. **Docker CLI**
2. **Docker Daemon**
3. **Docker API**

Together, these components form the Docker Engine.

---

## Docker CLI (Command Line Interface)

- CLI = Command Line Interface
- It is the **user-facing tool**
- Allows users to interact with Docker using commands like:
  - `docker build`
  - `docker run`
  - `docker pull`
  - `docker push`

### Example Flow

User → Docker CLI → Docker Daemon


- CLI does **not** do the work itself
- It forwards commands to the Docker daemon

---

## Docker Daemon (`dockerd`)

- Runs in the background on the **host OS**
- Listens to commands sent by Docker CLI
- Responsible for:
  - Building Docker images
  - Creating and managing containers
  - Pulling and pushing images
  - Managing Docker objects

### Key Responsibilities

- Image management
- Container lifecycle
- Communication with Docker Registry
- Interaction via Docker API

---

## Docker API

- Acts as a bridge between:
  - Docker CLI
  - Docker Daemon
- CLI sends requests using Docker API
- Daemon processes those requests

> You usually don’t interact with the API directly unless building custom tools

---

## Docker Images

- **Docker Images are templates**
- Think of an image as a **blueprint**
- Images contain:
  - Application code
  - Runtime
  - Libraries
  - Dependencies
  - Configuration

### Key Points

- Images are **read-only** once built
- One image can create **multiple containers**
- To change a container’s behavior → update the image (rebuild the image by changing image definition)

> Old Image (read-only) <br>
>         ↓ <br>
> Change Dockerfile / source code  <br>
>         ↓ <br>
> docker build  <br>
>         ↓ <br>
> New Image (new version)  <br>
>         ↓  <br>
> Run new containers from it  <br>
>  

---

## Docker Containers

- A **container is a running instance of an image**
- Containers are:
  - Lightweight
  - Isolated
  - Fast to start

### Relationship

Docker Image → Docker Container (Running)


- Multiple containers can be created from the same image
- Each container runs independently

---

## Docker Registry

- A **central storage** for Docker images
- Used to **share and distribute images**

### Types of Registries

- **Public Registry**
  - Example: Docker Hub
  - Images accessible worldwide
- **Private Registry**
  - Restricted access
  - Used by organizations

### Common Operations

- **Pull** → Download image from registry
- **Push** → Upload image to registry


docker pull <image>
docker push <image>


---

## Why Docker Registry Exists

- Enables image sharing across systems
- Supports CI/CD pipelines
- Allows consistent deployment across environments
- Makes images portable

---

## Complete Docker Workflow

1. User runs command using Docker CLI
2. CLI sends request to Docker Daemon
3. Daemon:
   - Builds image
   - Pulls image from registry (if needed)
   - Runs container
4. Container executes application

---

## Visual Architecture Summary


User <br>
↓
Docker CLI <br>
↓
Docker API <br>
↓
Docker Daemon <br>
├── Docker Images <br>
├── Docker Containers <br>
└── Docker Registry <br>



---

## Containers on Host System

- Multiple containers can run on a single host
- Each container:
  - Runs a separate application
  - Has its own libraries and binaries
  - Shares the host OS kernel

---

## Key Takeaways

- Docker Engine = CLI + Daemon + API
- Docker Images are **blueprints**
- Docker Containers are **running instances**
- Docker Registry stores and distributes images
- Docker enables efficient, consistent, and portable deployments

---

## One-Line Summary

> **Docker works by using a client–server architecture where the Docker CLI communicates with the Docker daemon to build images, run containers, and interact with registries.**
---

# Docker Core Concepts – Quick Revision Notes

This section consolidates the **fundamental Docker concepts** that form the backbone of containerization.

---

## 1. Docker Images

* Docker images are **templates / blueprints**
* They define:

  * Application code
  * Runtime
  * Dependencies
  * Required configurations
* Images are **read-only and immutable**
* Images are the **base** from which containers are created

> 🧠 Think of an image as a **blueprint** used to create multiple identical containers.

---

## 2. Docker Containers

* Containers are **runtime instances of Docker images**
* They are:

  * Lightweight
  * Isolated
  * Reproducible
* Provide a consistent execution environment across systems
* Multiple containers can be created from a **single image**
* Containers add a **temporary writable layer** on top of the image

> 🧠 Image = blueprint
> 🧠 Container = running instance of that blueprint

---

## 3. Docker Engine

* Docker Engine is the **runtime** that manages Docker
* Responsible for:

  * Building images
  * Running containers
  * Managing container lifecycle
* Internally consists of:

  * Docker Daemon
  * Docker API
  * Docker CLI

> 🧠 Docker Engine is the **core system** that makes Docker work.

---

## 4. Dockerfile

* A **Dockerfile** contains instructions to build a Docker image
* Defines:

  * Base image
  * Application code
  * Dependencies
  * Environment configuration
* Used by Docker Engine during `docker build`

Example responsibilities of a Dockerfile:

* Choosing the base image
* Copying application files
* Installing dependencies
* Defining startup command

> 🧠 Dockerfile = recipe
> 🧠 Docker image = cooked result

---

## 5. Docker Hub

* Docker Hub is a **cloud-based image registry**
* Used to:

  * Store Docker images
  * Share images publicly or privately
  * Download official and community images
* Supports:

  * Public repositories
  * Private repositories

Common workflow:

* `docker pull` → download image from Docker Hub
* `docker push` → upload image to Docker Hub

> 🧠 Docker Hub = GitHub for Docker images

---

## Concept Relationship Summary

```
Dockerfile → Docker Image → Docker Container
        ↑           ↑
   Instructions   Blueprint
```

---

## Key Takeaways

* Images are **immutable templates**
* Containers are **running, isolated environments**
* Docker Engine manages everything
* Dockerfile defines how images are built
* Docker Hub enables image sharing and distribution

---
# Docker Registry – In Depth

Docker Registry plays a crucial role in storing, versioning, and distributing Docker images across teams and environments.

---

## What Is a Docker Registry?

- A Docker Registry is a storage and distribution system for Docker images
- Similar to:
  - Git → source code
  - Docker Registry → Docker images
- Allows:
  - Storing images
  - Versioning images using tags
  - Pulling and pushing images across systems

Think of Docker Registry as **GitHub for Docker images**.

---

## Why Do We Need a Docker Registry?

### 1. Centralized Image Storage

- Acts as a central location for all Docker images
- Useful when:
  - Working in teams
  - Deploying to multiple servers
  - Sharing images across environments (dev, QA, prod)

---

### 2. Image Versioning

- Docker images can be tagged with versions
- Example:
  - app:1.0
  - app:2.0
- Enables:
  - Easy upgrades
  - Quick rollback to older versions if something breaks

---

### 3. Image Sharing (Public and Private)

- Images can be:
  - Public → accessible by anyone
  - Private → accessible only to your team or organization
- Widely used for:
  - Open-source software
  - Official images (databases, runtimes, tools)

---

## Real-World Power of Docker Registry

- Popular databases like:
  - PostgreSQL
  - MongoDB
  - Redis
- Are available as official Docker images
- You can:
  - Pull the image
  - Run a container
  - Get a running database without installing it locally

No setup pain, no dependency conflicts — just run the container.

---

## Common Docker Registry Operations

- Pull image → download image from registry
- Push image → upload image to registry
- Managed using Docker CLI commands

---

## Popular Docker Registries

### Docker Hub (Most Popular)

- URL: https://hub.docker.com
- Default registry for Docker CLI
- Hosts:
  - Thousands of public images
  - Official images from vendors
- Examples:
  - nginx
  - mongo
  - postgres
  - python
  - node etc

Features:
- Official images
- Versioned tags
- Massive community support

---

### Amazon Elastic Container Registry (ECR)

- Provided by AWS
- Best if you are already using AWS
- Integrates with:
  - ECS
  - EKS
  - EC2
- Supports private repositories

---

### Google Container Registry / Artifact Registry

- Provided by Google Cloud
- Integrated with Google Cloud services
- Commonly used with GKE

---

### Azure Container Registry (ACR)

- Provided by Microsoft Azure
- Ideal for Azure-based infrastructure
- Integrates seamlessly with Azure services

---

### Quay.io (Red Hat)

- One of the earliest container registries
- Enterprise-grade security features
- Popular in enterprise and Red Hat ecosystems

---

## Key Takeaways

- Docker Registry is essential for image storage and distribution
- Enables versioning and rollback
- Simplifies collaboration and deployment
- Docker Hub is the most commonly used registry
- Cloud providers offer native registries for tighter integration

---
Got it 👍
The issue is **any fenced block (``` or ~~~)** or even clean Markdown will get interpreted by the ChatGPT UI.

### ✅ The only reliable way

I’ll give you the content as **plain text with Markdown characters escaped**, so **nothing is rendered**, and you can paste it directly into GitHub where it will work normally after you remove the backslashes (or even keep them if GitHub auto-handles).

Below is **NON-RENDERED plain text** 👇
(Every Markdown symbol is escaped)

---

# Spring Boot with Docker – How It Works

This section explains how Docker integrates with Spring Boot and how Docker images can be created for Spring Boot applications.

---

## What is Required to Dockerize an Application?

To dockerize any application, you generally need:

- A Dockerfile
- Docker installed on your system
- The application packaged (for Spring Boot: a JAR file)

---

## What is a Dockerfile?

A Dockerfile is a text file containing instructions used by Docker to build an image.

It defines:

- Base image
- Files to copy
- Ports to expose
- Startup command
- Environment configuration

---

## Example Dockerfile for Spring Boot

```
FROM openjdk:11
VOLUME /tmp
ADD target/app.jar my-app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "my-app.jar"]
```

---

## Explanation of Dockerfile Instructions

- `FROM openjdk:11`
Uses OpenJDK 11 as the base image.

- `VOLUME /tmp`
Creates a mount point for temporary files.

- `ADD target/app.jar my-app.jar`
Copies the Spring Boot JAR into the image.

- `EXPOSE 8080`
Exposes application port.

- `ENTRYPOINT`
Command executed when container starts.

---

## Spring Boot + Docker (Two Approaches)

### Approach 1 – Using Dockerfile (Manual)

- Create a Dockerfile
- Build the image manually
- Run containers

### Approach 2 – Using Spring Boot Maven Plugin (Automatic)

- No Dockerfile required
- Uses Spring Boot Maven plugin
- Automatically builds Docker image

---

## Spring Boot Maven Plugin

Spring Boot includes a Maven plugin that packages the application and triggers Docker image creation using Buildpacks.

---

## Cloud Native Buildpacks

Spring Boot uses Cloud Native Buildpacks to generate Docker images.

Buildpacks:

- Analyze the project
- Detect language and dependencies
- Select correct JDK version
- Build optimized Docker image
- No Dockerfile required

Created by CNCF (Cloud Native Computing Foundation)

---

## What Buildpacks Do

- Detect runtime (Java)
- Choose JDK version
- Install dependencies
- Package application
- Create Docker layers

---

## Layering in Docker Images

Buildpacks create multiple layers:

- JVM layer
- Dependencies layer
- Application layer

Benefits:

- Faster rebuilds
- Cached layers reused
- Smaller incremental builds

---

## Paketo Buildpacks

Spring Boot uses Paketo Buildpacks.

They provide:

- JVM support
- Spring Boot optimizations
- Cloud Native Buildpack implementation

---

## Final Result

Output is a Docker image containing:

- JVM
- Application dependencies
- Spring Boot JAR

Runs on any Docker-compatible environment.

---

## Benefits of Spring Boot + Buildpacks

- No Dockerfile required
- Automatic configuration
- Secure base images
- Optimized layering
- Faster builds
- Production ready
- Very simple process

---

## Summary

Spring Boot supports Docker in two ways:

|Method | Dockerfile Required | Complexity|
|Dockerfile | Yes | Medium|
|Maven Plugin + Buildpacks | No | Very Easy|

Buildpacks automate everything and are recommended for most Spring Boot projects.

---

## Dockerizing a Spring Boot Application (Step-by-Step)

This section explains how to containerize a Spring Boot application, build a Docker image, and push it to Docker Hub.

---

### Step 1: Open a Terminal

You can use:

- Your local system terminal (Mac / Linux / Windows)
- IntelliJ IDEA’s built-in terminal

Ensure the terminal is opened at the **project root directory**.

To confirm:

PWD
(or equivalent command on Windows)

---

### Step 2: Build a Docker Image Using Spring Boot Maven Plugin

Spring Boot provides a built-in way to create Docker images **without a Dockerfile**.

#### Maven Command (Using Maven Wrapper)

For Mac / Linux:

./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=<docker-username>/<image-name>

For Windows:

mvn spring-boot:build-image -Dspring-boot.build-image.imageName=<docker-username>/<image-name>

---

### Explanation of the Command

- mvn / mvnw
Runs Maven (wrapper ensures correct Maven version)

- spring-boot:build-image
Instructs Spring Boot to build a Docker-compatible image

- -Dspring-boot.build-image.imageName
Sets the Docker image name (Docker Hub username required)

Example:

mogiliaps/ecom-application

---

### Prerequisite: Docker Must Be Running

Before running the command:

- Ensure Docker Desktop is installed
- Ensure Docker Engine is running

Otherwise, the build will fail.

---

### Step 3: Build Process (What Happens Internally)

During execution:

- Spring Boot application starts
- Paketo Buildpacks are pulled
- Layers are created:
1. JVM layer
1. Dependencies layer
1. Application layer
- Docker image is assembled
- Image is stored locally

Successful build output ends with:

Successfully built image
BUILD SUCCESS

---

### Step 4: Verify Image Locally

Open **Docker Desktop** → Images tab.

You should see:

- Your application image
- Paketo buildpack images

This confirms the image exists locally.

---

### Step 5: Create a Docker Hub Account (If Needed)

1. Visit [https://hub.docker.com/](https://hub.docker.com)
2. Click **Sign Up**
3. Create a free account
4. Note your **Docker Hub username**

---

### Step 6: Authenticate Docker CLI

Authenticate Docker CLI with Docker Hub:

docker login

Two options:

- Browser-based authentication (device code)
- CLI-based authentication:
docker login -u <username>

After successful login:

Login Succeeded

---

### Step 7: Push Image to Docker Hub

Use:

docker push <docker-username>/<image-name>

Example:

docker push decode007/ecom-application

Docker uploads image layers to Docker Hub.

---

### Step 8: Verify Image on Docker Hub

1. Open Docker Hub
2. Go to your repositories
3. Refresh page
4. Your image should appear

You can:

- Add description
- Add tags
- Categorize image
- Share publicly

---

### Summary

You have successfully:

- Built a Docker image for Spring Boot
- Used Cloud Native Buildpacks (no Dockerfile)
- Stored image locally
- Pushed image to Docker Hub
---
Got it 👍
I’ll give this as **PLAIN MARKDOWN TEXT (escaped)** so **ChatGPT will NOT render it**, and you can safely paste it into your GitHub repo / wiki.

---

## Docker Image Commands

### Pull an Image from Docker Registry

docker pull <image-name>

Example:

docker pull nginx

- Downloads an image from Docker Hub (or another registry)
- Used when the image does not exist locally

---

### Push an Image to Docker Registry

docker push <username>/<image-name>

Example:

docker push mogiliaps/ecom-application

- Uploads a local image to Docker Hub
- Requires Docker login

---

### List All Images on Host

docker images

- Displays all Docker images available locally
- Shows image name, tag, image ID, size

---

### Remove an Image

docker rmi <image-id>
docker rmi <image-name>

- Deletes an image from local storage
- Useful for freeing disk space

---

## Docker Container Commands

### Run a Container from an Image

docker run -it -d -p <host-port>:<container-port> --name <container-name> <image-name>

Flags explained:

- -i → Interactive mode
- -t → Allocate a terminal
- -d → Detached mode (runs in background)
- -p → Port mapping (host → container)
- --name → Assign a name to the container

Example:

docker run -it -d -p 8080:8080 --name ecom-container mogiliaps/ecom-application

---

### Stop a Running Container

docker stop <container-id>
docker stop <container-name>

- Gracefully stops a running container

---

### Start a Stopped Container

docker start <container-id>
docker start <container-name>

- Restarts a previously stopped container

---

### Remove a Container

docker rm <container-id>
docker rm <container-name>

- Deletes a stopped container
- Container must be stopped before removal

---

### List Running Containers

docker ps

- Shows only **running** containers

---

### List All Containers (Running + Stopped)

docker ps -a

- Shows both running and stopped containers

---

### View Container Logs

docker logs <container-id>
docker logs <container-name>

- Displays application logs from the container
- Very useful for debugging containerized apps

---

### Access a Running Container (Shell Access)

docker exec -it <container-name> bash

Example:

docker exec -it ecom-container bash

- Opens a terminal session inside the container
- Useful for debugging, checking files, or running commands

---

## Docker Build Command (Using Dockerfile)

docker build -t <username>/<image-name> .

- Builds an image using a Dockerfile
- Dot (.) represents current directory
- Dockerfile must exist in that directory

Example:

docker build -t mogiliaps/ecom-application .

---

## Inspect Container Details

docker inspect <container-id>
docker inspect <container-name>

- Provides detailed JSON information
- Includes networking, volumes, environment variables, mounts

---

## Practice Tip

You can safely experiment with these commands in your terminal:

docker images
docker ps
docker ps -a

Exploring output helps you understand Docker better than memorization.

---

## Key Takeaways

- Docker has many commands, but daily usage involves only a few
- Focus on understanding **what** each command does
- Hands-on practice builds confidence over time
- Docker CLI is your primary interaction tool

---

## Running a Spring Boot Application Using Docker

This section explains how to **run a Spring Boot application inside a Docker container** after the Docker image has been created.

---

### Prerequisites

- Docker Desktop must be **installed and running**
- Docker Engine must be active in the background
- Required Docker image should already exist locally

⚠️ Any Docker command will fail if Docker Desktop is **not running**.

---

### Verify Docker Setup

Check Docker images available on your system:

docker images

- Lists all locally available Docker images
- Includes application image and buildpack images

Check running containers:

docker ps

- Shows currently running containers
- Empty output means no containers are running

---

### Running the Application in a Container

Run the application using the Docker image:

docker run -p 8080:8080 <image-name>

Explanation:

- docker run → Runs a container from an image
- -p 8080:8080 → Maps host port 8080 to container port 8080
- <image-name> → Name of the Docker image

📌 If the image is not available locally, pull it first:

docker pull <image-name>

---

### Common Issue: Port Already in Use

If you see an error like:

Port 8080 is already in use

Solution:

- Stop the locally running Spring Boot application
- Ensure port 8080 is free before starting the container
- or change port
---

### Verifying the Running Container

After running the container:

- The Spring Boot application logs appear in the terminal
- The application becomes accessible at:

[http://localhost:8080/](http://localhost:8080)

You can also verify via Docker Desktop:

- Open **Containers** tab
- Check application container status
- View logs, stats, and details

---

### Testing APIs

Once the container is running:

- Use Postman or browser to test APIs
- Create users, products, or other entities
- Logs and SQL queries appear in container logs (if enabled)

---

### Running in Detached Mode

Running in normal mode blocks the terminal.

To run in detached mode:

docker run -d -p 8080:8080 <image-name>

Explanation:

- -d → Detached mode (runs in background)
- Returns a container ID instead of blocking terminal

Check running containers:

docker ps

---

### Viewing Logs of Detached Container

docker logs <container-id>

- Displays logs for the running container
- Useful for debugging without attaching to terminal

---

### Stopping the Container

Stop a running container:

docker stop <container-id>

After stopping:

- docker ps → container no longer appears
- API requests will fail (connection refused)

---

### Cleaning Up 

Remove stopped container:

docker rm <container-id>

Remove image to free disk space:

docker rmi <image-name>

📌 Docker images can consume several GBs of disk space.

---

## Port Mapping Explanation

-p 8080:8080 means:

- Left side → Host machine port
- Right side → Container port

Requests to localhost:8080 → forwarded to container port 8080

---

### Key Takeaways

- Docker Desktop must always be running
- Images must exist locally or be pulled
- Detached mode is preferred for real usage
- Logs can be viewed anytime using docker logs
- Containers can be stopped or removed to save resources

---