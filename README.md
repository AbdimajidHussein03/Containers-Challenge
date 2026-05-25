# Containers Challenge

## Overview
This project is a multi-container application built using Docker, Flask, and Redis.

The application contains:
- A Python Flask web application
- A Redis database container

The Flask application communicates with Redis to store and retrieve a visit counter.

This project was built as part of the CoderCo Containers Challenge to practice:
- Docker fundamentals
- Multi-container applications
- Docker Compose
- Container networking
- Redis integration
- Persistent storage using Docker volumes

---

# Technologies Used

- Python 3.8
- Flask
- Redis
- Docker
- Docker Compose

---

# Project Structure

```bash
Containers-Challenge/
│
├── Dockerfile
├── docker-compose.yml
├── count.py
└── README.md
```

---

# Flask Application

The Flask application contains two routes:

## `/`

Displays a welcome message.

Example:

```text
Welcome to the CoderCo Containers Challenge
```

---

## `/count`

Increments and displays a visit counter stored inside Redis.

Example:

```text
This page has been visited 5 times.
```

Each refresh increases the counter.

---

# How Redis Works In This Project

Redis is used as a key-value database.

The Flask application connects to the Redis container using:

```python
redis.Redis(host='redis', port=6379)
```

Docker Compose automatically creates a shared network between containers.

This allows the Flask container to communicate with Redis using the service name:

```text
redis
```

instead of using an IP address.

---

# Dockerfile Explanation

The Dockerfile is used to build the Flask application image.

## Base Image

```dockerfile
FROM python:3.8-slim
```

Uses a lightweight Python image.

---

## Working Directory

```dockerfile
WORKDIR /app
```

Sets the working directory inside the container.

---

## Copy Files

```dockerfile
COPY . .
```

Copies all project files into the container.

---

## Install Dependencies

```dockerfile
RUN pip install flask redis
```

Installs Flask and the Redis Python package.

---

## Expose Port

```dockerfile
EXPOSE 5002
```

Documents that the container uses port 5002.

---

## Start Application

```dockerfile
CMD ["python", "count.py"]
```

Runs the Flask application when the container starts.

---

# Docker Compose Explanation

Docker Compose is used to run multiple containers together.

The project contains:
- Flask web container
- Redis database container

---

## Web Service

```yaml
web:
  build: .
```

Builds the Flask application image from the Dockerfile.

---

## Port Mapping

```yaml
ports:
  - "5002:5002"
```

Maps:
- Local machine port 5002
- To container port 5002

---

## Dependency

```yaml
depends_on:
  - redis
```

Ensures Redis starts before the Flask container.

---

## Redis Service

```yaml
redis:
  image: "redis:latest"
```

Uses the official Redis image from Docker Hub.

---

## Redis Volume

```yaml
volumes:
  - redis-data:/data
```

Creates persistent storage for Redis data.

This prevents data from being lost if the container stops.

---

# Running The Project

## 1. Clone Repository

```bash
git clone git@github.com:AbdimajidHussein03/Containers-Challenge.git
```

---

## 2. Navigate Into Project

```bash
cd Containers-Challenge
```

---

## 3. Build And Start Containers

```bash
docker-compose up --build
```

Or run in detached mode:

```bash
docker-compose up -d --build
```

---

# Access The Application

## Welcome Page

```text
http://localhost:5002
```

---

## Visit Counter

```text
http://localhost:5002/count
```

Refreshing `/count` increases the counter stored in Redis.

---

# Useful Docker Commands

## View Running Containers

```bash
docker ps
```

---

## Stop Containers

```bash
docker-compose down
```

---

## View Logs

```bash
docker-compose logs
```

---

## Rebuild Containers

```bash
docker-compose up --build
```

---

# Key Concepts Learned

## Containers

Containers package:
- application code
- dependencies
- runtime
- libraries

into isolated environments.

---

## Multi-Container Applications

Applications often require multiple services working together.

Example:
- Frontend
- Backend
- Database
- Cache

Docker Compose helps manage them together.

---

## Container Networking

Docker Compose automatically creates a network.

Containers communicate using service names such as:

```text
redis
```

instead of IP addresses.

---

## Volumes

Volumes provide persistent storage.

Without volumes:
- container data is lost when containers are removed

With volumes:
- Redis data remains saved

---

# Challenge Completed

✅ Flask container created  
✅ Redis container created  
✅ Multi-container setup completed  
✅ Docker Compose configured  
✅ Persistent Redis storage configured  
✅ Visit counter working  
✅ GitHub repository connected  
✅ Project pushed to GitHub  

---
