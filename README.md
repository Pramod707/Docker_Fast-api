# Docker FastAPI Practice

This repository contains my hands-on practice while learning Docker fundamentals by containerizing a simple FastAPI application.

**Purpose:** Learning Docker basics, understanding containerization, and becoming comfortable with the Docker workflow before moving to multi-container AI applications.

---

# Topics Practiced

* Installing and configuring Docker Desktop
* Understanding Docker Images
* Understanding Docker Containers
* Writing a Dockerfile
* Building Docker Images
* Running Containers
* Port Mapping
* Viewing Container Logs
* Starting and Stopping Containers
* Removing Containers and Images
* Basic Docker Debugging

---

# Practice Files

```text
Docker_Fast-api/
│
├── main.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

# Docker Workflow Learned

```text
Python Application
        │
        ▼
Dockerfile
        │
docker build
        │
        ▼
Docker Image
        │
docker run
        │
        ▼
Docker Container
        │
        ▼
Running FastAPI API
```

---

# Commands Practiced

### Build Image

```bash
docker build -t docker_fastapi .
```

### View Images

```bash
docker images
```

### Run Container

```bash
docker run -d -p 8000:8000 --name my-fastapi docker_fastapi
```

### View Running Containers

```bash
docker ps
```

### View All Containers

```bash
docker ps -a
```

### View Logs

```bash
docker logs my-fastapi
```

### Start Container

```bash
docker start my-fastapi
```

### Stop Container

```bash
docker stop my-fastapi
```

### Remove Container

```bash
docker rm my-fastapi
```

### Remove Image

```bash
docker rmi docker_fastapi
```

### Open Shell Inside Container

```bash
docker exec -it my-fastapi bash
```

If Bash is unavailable:

```bash
docker exec -it my-fastapi sh
```

---

# Key Concepts Learned

## Docker Image

A read-only package containing the application, runtime, dependencies, and required system libraries.

## Docker Container

A running instance of a Docker image.

## Dockerfile

A file containing the instructions used to build a Docker image.

## Port Mapping

Maps a port on the host machine to a port inside the container.

Example:

```text
Host (localhost:8000)
          │
          ▼
Container (8000)
```

## Detached Mode

Using the `-d` flag runs the container in the background, allowing it to continue running even after the terminal is closed.

---

# Troubleshooting Practiced

### Docker Engine Not Running

Error:

```text
failed to connect to the docker API
```

Solution:

* Start Docker Desktop.
* Ensure the Docker Engine is running.

### Container Exited Immediately

Checked container logs using:

```bash
docker logs my-fastapi
```

Identified and fixed an incorrect `CMD` instruction in the Dockerfile, rebuilt the image, and successfully started the container.

---

# Learning Outcome

After completing this practice, I understand:

* Why Docker is used.
* Difference between Images and Containers.
* How Docker builds images.
* How containers are created from images.
* Basic Docker commands.
* How to containerize a FastAPI application.
* How to debug common Docker issues.
* The Docker build → image → container lifecycle.

---

# Next Learning Goals

* Docker Volumes
* Docker Networks
* Docker Compose
* Multi-container Applications
* FastAPI + PostgreSQL
* FastAPI + Redis
* Dockerizing AI/RAG Applications
