### Docker Cheatsheet 🐳

A practical Docker command reference covering images, containers, volumes, networks, Dockerfiles, Compose, debugging, and cleanup.

### 1\. Docker installation & version

```bash
# Check Docker version
docker --version

# Docker system information
docker info

# Check Docker daemon status (Fedora)
sudo systemctl status docker

# Start Docker
sudo systemctl start docker

# Enable Docker at boot
sudo systemctl enable docker

# Restart Docker
sudo systemctl restart docker

# Check Docker Compose
docker compose version
```

### 2\. Docker images

```bash
# Download image
docker pull nginx

# Download specific version
docker pull nginx:latest

# List images
docker images

# Search images
docker search nginx

# Build image
docker build -t myapp:1.0 .

# Build without cache
docker build --no-cache -t myapp:1.0 .

# Delete image
docker rmi nginx

# Delete unused images
docker image prune

# Delete all unused images
docker image prune -a

# Inspect image
docker image inspect nginx

# Tag image
docker tag myapp:1.0 username/myapp:1.0

# Push image to Docker Hub
docker push username/myapp:1.0

# Save image to tar
docker save -o myapp.tar myapp:1.0

# Load image from tar
docker load -i myapp.tar
```

### 3\. Docker containers

```bash
# Run container
docker run nginx

# Run in background
docker run -d nginx

# Run with custom name
docker run -d --name web nginx

# Port mapping
docker run -d -p 8080:80 nginx

# Environment variables
docker run -e APP_ENV=production myapp

# Interactive terminal
docker run -it ubuntu bash

# Run and automatically remove container
docker run --rm ubuntu

# List running containers
docker ps

# List all containers
docker ps -a

# Stop container
docker stop web

# Start container
docker start web

# Restart container
docker restart web

# Pause container
docker pause web

# Unpause container
docker unpause web

# Remove container
docker rm web

# Force remove container
docker rm -f web

# Remove all stopped containers
docker container prune
```

### 4\. Container debugging

```bash
# View logs
docker logs web

# Follow live logs
docker logs -f web

# Last 100 lines
docker logs --tail 100 web

# Execute command inside container
docker exec web ls

# Open shell inside container
docker exec -it web bash

# Alpine container shell
docker exec -it web sh

# Inspect container
docker inspect web

# Container resource usage
docker stats

# Container processes
docker top web

# Show port mappings
docker port web

# Copy file from host to container
docker cp file.txt web:/app/

# Copy file from container to host
docker cp web:/app/file.txt .
```

### 5\. Dockerfile cheatsheet

A Dockerfile defines how to build a Docker image.

```dockerfile
# Base image
FROM eclipse-temurin:17-jre

# Set working directory
WORKDIR /app

# Copy application JAR
COPY target/app.jar app.jar

# Expose application port
EXPOSE 8080

# Environment variable
ENV SPRING_PROFILES_ACTIVE=prod

# Run application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

| Instruction | Purpose                 |
| ----------- | ----------------------- |
| FROM        | Base image              |
| WORKDIR     | Working directory       |
| COPY        | Copy files              |
| ADD         | Copy/extract files      |
| RUN         | Execute build command   |
| CMD         | Default command         |
| ENTRYPOINT  | Main executable         |
| EXPOSE      | Document container port |
| ENV         | Environment variable    |
| ARG         | Build-time variable     |
| VOLUME      | Declare mount point     |
| USER        | Set execution user      |
| LABEL       | Add metadata            |

Build and run:

```bash
docker build -t spring-app:1.0 .

docker run -d \
  --name spring-app \
  -p 8080:8080 \
  spring-app:1.0
```

### 6\. Docker Compose

Docker Compose runs multiple containers using a YAML configuration.

docker-compose.yml

```yaml
services:

  backend:
    build: .
    container_name: backend
    ports:
      - "8080:8080"
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
    depends_on:
      - postgres

  postgres:
    image: postgres:17
    container_name: postgres
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Compose commands

```bash
# Start services
docker compose up

# Start in background
docker compose up -d

# Build and start
docker compose up --build -d

# Stop services
docker compose stop

# Stop and remove containers/networks
docker compose down

# Remove containers and volumes
docker compose down -v

# List services
docker compose ps

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# Logs for specific service
docker compose logs -f backend

# Rebuild services
docker compose build

# Restart service
docker compose restart backend

# Execute command
docker compose exec backend sh

# Scale service
docker compose up -d --scale backend=3

# Validate configuration
docker compose config
```

Note: The example password is for demonstration only. Use secrets or environment configuration for real deployments.

### 7\. Docker volumes

Volumes persist data even after containers are removed.

```bash
# List volumes
docker volume ls

# Create volume
docker volume create mydata

# Inspect volume
docker volume inspect mydata

# Remove volume
docker volume rm mydata

# Remove unused volumes
docker volume prune

# Attach volume
docker run -d \
  --name db \
  -v mydata:/var/lib/postgresql/data \
  postgres:17
```

Volume vs bind mount

```bash
# Named volume
docker run -v mydata:/app/data nginx

# Bind mount (host directory)
docker run -v $(pwd)/data:/app/data nginx

# Read-only bind mount
docker run -v $(pwd)/config:/app/config:ro nginx
```

### 8\. Docker networking

```bash
# List networks
docker network ls

# Create network
docker network create mynetwork

# Inspect network
docker network inspect mynetwork

# Connect container
docker network connect mynetwork web

# Disconnect container
docker network disconnect mynetwork web

# Remove network
docker network rm mynetwork

# Run container on network
docker run -d \
  --name backend \
  --network mynetwork \
  nginx
```

Important networking concepts:

| Concept      | Meaning                     |
| ------------ | --------------------------- |
| Bridge       | Default container network   |
| Host         | Shares host network         |
| None         | No network                  |
| Overlay      | Multi-host networking       |
| Port mapping | Exposes container port      |
| DNS          | Container service discovery |

Example: If two containers share a Docker network, the backend can connect to PostgreSQL using `postgres:5432` rather than manually configuring its IP.

### 9\. Docker system management

```bash
# Show disk usage
docker system df

# Remove unused containers, networks, images
docker system prune

# Remove everything unused, including images
docker system prune -a

# Include unused volumes
docker system prune -a --volumes

# Check events
docker events

# Display Docker information
docker info

# Check running processes
docker ps
```

`docker system prune -a --volumes` can delete data you may need. Check volumes before running it.

### 10\. Docker Registry & Docker Hub

```bash
# Login
docker login

# Logout
docker logout

# Tag image
docker tag myapp username/myapp:v1

# Push image
docker push username/myapp:v1

# Pull image
docker pull username/myapp:v1
```

### 11\. Docker environment variables

```bash
# Pass single variable
docker run -e DB_HOST=localhost myapp

# Load variables from file
docker run --env-file .env myapp
```

`.env`:

```env
DB_HOST=postgres
DB_PORT=5432
DB_USERNAME=admin
DB_PASSWORD=secret
```

### 12\. Multi-stage Docker build

Useful for Java Spring Boot and production deployments.

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Benefits:

* Smaller production image.

* Build dependencies aren't included in runtime image.

* Better separation between build and deployment.

### 13\. Docker commands quick reference

| Task              | Command                |
| ----------------- | ---------------------- |
| Pull image        | docker pull nginx      |
| Build image       | docker build -t app .  |
| Run container     | docker run -d app      |
| List containers   | docker ps -a           |
| List images       | docker images          |
| Stop container    | docker stop app        |
| Remove container  | docker rm app          |
| Remove image      | docker rmi app         |
| View logs         | docker logs app        |
| Enter container   | docker exec -it app sh |
| Inspect container | docker inspect app     |
| Resource usage    | docker stats           |
| Compose start     | docker compose up -d   |
| Compose stop      | docker compose down    |

### 14\. Important Docker interview concepts

| Question                      | Key answer                                 |
| ----------------------------- | ------------------------------------------ |
| What is Docker?               | Containerization platform                  |
| What is an image?             | Read-only template                         |
| What is a container?          | Running instance of an image               |
| Image vs container?           | Blueprint vs running instance              |
| What is Dockerfile?           | Instructions to build image                |
| What is Docker Compose?       | Multi-container management                 |
| What is volume?               | Persistent storage                         |
| What is bind mount?           | Maps host directory into container         |
| What is Docker Hub?           | Container image registry                   |
| What is a multi-stage build?  | Multiple build stages for optimized images |
| What is port mapping?         | Host-to-container port forwarding          |
| What is container networking? | Communication between containers           |
