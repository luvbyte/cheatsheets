# 🐳 Docker Cheatsheet

Docker is a containerization platform that packages applications and their dependencies into standardized containers, ensuring consistency across different environments.

---

## 🚀 Quick Start

Run your first Docker container:

```bash
# Pull and run an Nginx container
docker run -d -p 8080:80 --name my-nginx nginx

# Access http://localhost:8080 in your browser

# List running containers
docker ps

# Stop the container
docker stop my-nginx

# Remove the container
docker rm my-nginx
```

---

## 📋 Essential Commands

| Command | Description | Example |
|---------|-------------|---------|
| `docker run` | Create and run a container | `docker run -it ubuntu bash` |
| `docker ps` | List running containers | `docker ps` |
| `docker ps -a` | List all containers (including stopped) | `docker ps -a` |
| `docker stop <container>` | Stop a running container | `docker stop my-container` |
| `docker start <container>` | Start a stopped container | `docker start my-container` |
| `docker restart <container>` | Restart a container | `docker restart my-container` |
| `docker rm <container>` | Remove a container | `docker rm my-container` |
| `docker logs <container>` | View container logs | `docker logs my-container` |
| `docker exec -it <container> <command>` | Execute command in running container | `docker exec -it my-container bash` |
| `docker inspect <container>` | Inspect container details | `docker inspect my-container` |

---

## 📝 Dockerfile

### Basic Dockerfile Example

```dockerfile
# Use official Python runtime as parent image
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy the requirements file
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application code
COPY . .

# Expose port
EXPOSE 8000

# Define environment variable
ENV NAME World

# Run the application when the container launches
CMD ["python", "app.py"]
```

### Common Dockerfile Instructions

| Instruction | Description | Example |
|-------------|-------------|---------|
| `FROM` | Base image to use | `FROM node:16-alpine` |
| `WORKDIR` | Set working directory | `WORKDIR /app` |
| `COPY` | Copy files from host to container | `COPY . .` |
| `ADD` | Copy files (supports URLs and archives) | `ADD app.tar.gz /app/` |
| `RUN` | Execute commands during build | `RUN npm install` |
| `CMD` | Default command to execute | `CMD ["npm", "start"]` |
| `ENTRYPOINT` | Configure container to run as executable | `ENTRYPOINT ["python"]` |
| `EXPOSE` | Document container's network ports | `EXPOSE 3000` |
| `ENV` | Set environment variable | `ENV NODE_ENV=production` |
| `VOLUME` | Create volume mount point | `VOLUME /app/data` |
| `USER` | Set user name for subsequent commands | `USER node` |

---

## 🏗️ Docker Compose

### docker-compose.yml Example

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/app
    environment:
      - FLASK_ENV=development
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=app
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### Docker Compose Commands

| Command | Description | Example |
|---------|-------------|---------|
| `docker-compose up` | Create and start services | `docker-compose up -d` |
| `docker-compose down` | Stop and remove services | `docker-compose down` |
| `docker-compose build` | Build or rebuild services | `docker-compose build web` |
| `docker-compose ps` | List running services | `docker-compose ps` |
| `docker-compose logs` | View service logs | `docker-compose logs web` |
| `docker-compose exec` | Execute command in service | `docker-compose exec web bash` |
| `docker-compose pull` | Pull service images | `docker-compose pull` |
| `docker-compose restart` | Restart services | `docker-compose restart web` |

---

## 📦 Images & Registries

### Image Management Commands

| Command | Description | Example |
|---------|-------------|---------|
| `docker images` | List local images | `docker images` |
| `docker pull <image>` | Pull image from registry | `docker pull ubuntu:20.04` |
| `docker push <image>` | Push image to registry | `docker push username/myapp:latest` |
| `docker build -t <name>` | Build image from Dockerfile | `docker build -t myapp .` |
| `docker rmi <image>` | Remove image | `docker rmi myapp` |
| `docker tag <source> <target>` | Tag an image | `docker tag myapp:latest username/myapp:v1.0` |

### Building and Pushing Images

```bash
# Build an image with a tag
docker build -t username/myapp:v1.0 .

# Tag for multiple registries
docker tag username/myapp:v1.0 username/myapp:latest

# Log in to Docker Hub
docker login

# Push to registry
docker push username/myapp:v1.0
```

---

## 🔧 Configuration

### Volumes

| Command | Description | Example |
|---------|-------------|---------|
| `-v <host>:<container>` | Bind mount host directory | `docker run -v /host/data:/container/data nginx` |
| `-v <volume>` | Named volume | `docker run -v mydata:/data nginx` |
| `--volumes-from <container>` | Mount volumes from another container | `docker run --volumes-from data-container nginx` |

### Networking

| Command | Description | Example |
|---------|-------------|---------|
| `docker network create` | Create a network | `docker network create mynet` |
| `--network <network>` | Connect container to network | `docker run --network mynet nginx` |
| `--network host` | Use host network | `docker run --network host nginx` |
| `-p <host>:<container>` | Port mapping | `docker run -p 8080:80 nginx` |
| `-P` | Publish all exposed ports | `docker run -P nginx` |

### Environment Variables

| Method | Description | Example |
|--------|-------------|---------|
| `-e KEY=VALUE` | Set environment variable | `docker run -e NODE_ENV=production node` |
| `--env-file <file>` | Load from file | `docker run --env-file .env node` |
| `ARG` in Dockerfile | Build-time variable | `ARG VERSION=latest` |
| `ENV` in Dockerfile | Runtime variable | `ENV PATH=/usr/local/bin:$PATH` |

---

## 💡 Advanced Topics

### Multi-stage Builds

```dockerfile
# Build stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### Health Checks

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

### Dockerfile Best Practices

- Use specific version tags instead of `latest`
- Use `.dockerignore` to exclude unnecessary files
- Combine `RUN` commands to reduce layers
- Use multi-stage builds for smaller production images
- Run containers as non-root users

---

## 📚 Resources

| Resource | Description |
|----------|-------------|
| [Docker in 100 Seconds – Fireship](https://www.youtube.com/watch?v=Gjnup-PuquQ) | Quick Docker introduction by Fireship |
| [Docker Official Documentation](https://docs.docker.com/) | Comprehensive Docker documentation |
| [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/) | Complete Dockerfile instruction reference |
| [Docker Compose Reference](https://docs.docker.com/compose/) | Docker Compose documentation |
| [Docker Hub](https://hub.docker.com/) | Official Docker image registry |
| [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/) | Official best practices guide |
| [Play with Docker](https://labs.play-with-docker.com/) | Online Docker playground |
| [Docker Curriculum](https://github.com/docker/labs/blob/master/beginner/chapters/README.md) | Free Docker training course |
| [Awesome Docker](https://github.com/veggiemonk/awesome-docker) | Curated list of Docker resources |

---