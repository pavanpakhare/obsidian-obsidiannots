### Docker with Docker Hub – Complete Tutorial 🐳

Docker Hub is an online container image registry where you can store, share, download, and distribute Docker images.

Think of it like GitHub, but for Docker images.

![\[Docker Basics\] Docker Hub: How to Store and Manage Docker Images Professionally](https://images.openai.com/static-rsc-4/QkriBDkhg4Ua94yokFmEpCfz8B13KoHEtu2EqYhqe3VRq1lbJB1o0LgLjoUtn7zwjIFjSA0fm6mcQh6kivHDvq6hYc0fp0CRkjF9phtQOgL-MRm2L41NzCe55WiPFPCHxFOML3T4sH6jLzfX2aOUER7DGRnqxZ1wrNTy81TQbHcICBr3qcWHQTjSoEaZxGrH?purpose=fullsize)

### 1\. Understand the workflow

Suppose you have developed a Spring Boot application and want to share it with another developer or deploy it on AWS or Kubernetes.

Your Spring Boot project

Source code + Dockerfile

Docker build

Create Docker image

![Docker: DockerHUB. Simplificando o compartilhamento de… | by Hugo Habbema | Medium](https://images.openai.com/static-rsc-4/2lgskiYAaj4O4X0Hs58_X6BM9oBwq2pTot4ZR48kPJ0TIF5yB6aFXDDgx5l9UwYGFEUGPqNvltLs3gJYlIzM96istL-PeaRSVetfBJSAEeB7Lv7yptlBs_UlJr6Z2Xbg0g4Hit3K0NwZpwBsTLD1g1_E8ZYtD6y7Q-97TqtIdiDOkBrQlm2ilsQYO1gJBksN?purpose=fullsize)

Docker Hub

Push and store image

AWS EC2

Kubernetes

Both can pull and run the image from Docker Hub.

### 2\. Create Docker Hub account

* Open [Docker Hub](https://hub.docker.com/?utm_source=chatgpt.com).

* Create an account.

* Verify your email.

* Find your Docker Hub username.

* Create a repository.

Example:

* Username: `pavan123`

* Repository: `springboot-app`

* Image: `pavan123/springboot-app`

### 3\. Login from Fedora terminal

```bash
docker login
```

Enter your Docker Hub username and authenticate.

You can also use a personal access token instead of your account password.

```bash
docker login -u YOUR_USERNAME
```

### 4\. Build your Docker image

Suppose your project structure is:

```text
springboot-app/
├── Dockerfile
├── pom.xml
└── src/
```

Dockerfile:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

```bash
docker build -t springboot-app .
```

Check:

```bash
docker images
```

### 5\. Tag image for Docker Hub

Docker Hub expects the image name in this format:

```text
USERNAME/REPOSITORY:TAG
```

Example:

```bash
docker tag springboot-app:latest \
  pavan123/springboot-app:v1
```

Your image now has a Docker Hub-compatible name.

### 6\. Push image to Docker Hub

Important command

```bash
docker push pavan123/springboot-app:v1
```

Docker uploads the image layers to Docker Hub.

You can open your repository on Docker Hub and see the uploaded image tag.

### 7\. Pull image from Docker Hub

Now imagine another developer wants to run your application.

They don't need your source code or Dockerfile.

They only need:

```bash
docker pull pavan123/springboot-app:v1
```

Run:

```bash
docker run -d \
  --name springboot-app \
  -p 8080:8080 \
  pavan123/springboot-app:v1
```

Access:

```text
http://localhost:8080
```

### 8\. Complete command sequence

Here is the complete workflow:

```bash
# 1. Login
docker login

# 2. Build image
docker build -t springboot-app .

# 3. Tag image
docker tag springboot-app:latest \
  YOUR_USERNAME/springboot-app:v1

# 4. Push image
docker push YOUR_USERNAME/springboot-app:v1

# 5. Pull image
docker pull YOUR_USERNAME/springboot-app:v1

# 6. Run image
docker run -d \
  -p 8080:8080 \
  YOUR_USERNAME/springboot-app:v1
```

### 9\. Docker Hub repository: Public vs Private

| Feature                | Public | Private          |
| ---------------------- | ------ | ---------------- |
| Anyone can pull        | Yes    | No               |
| Login required to pull | No     | Yes              |
| Share image            | Anyone | Authorized users |
| Source code included   | No     | No               |

Remember: Docker images are not the same as source code. Anyone who can pull an image may be able to inspect its contents.

### 10\. Docker Hub with Docker Compose

You can also use Docker Hub images directly in Compose.

```yaml
services:
  backend:
    image: pavan123/springboot-app:v1
    container_name: backend
    ports:
      - "8080:8080"

  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Run:

```bash
docker compose up -d
```

Docker automatically pulls images that aren't available locally.

### 11\. Docker Hub with Kubernetes

This is particularly important for DevOps interviews.

Instead of building images on every Kubernetes worker node, you can pull the image from Docker Hub.

Deployment YAML:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: springboot-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: springboot

  template:
    metadata:
      labels:
        app: springboot

    spec:
      containers:
        - name: backend
          image: pavan123/springboot-app:v1
          ports:
            - containerPort: 8080
```

Deploy:

```bash
kubectl apply -f deployment.yaml
```

Kubernetes pulls the image and starts the containers inside Pods.

For private repositories, configure an image pull secret using `kubectl create secret docker-registry` and reference it through `imagePullSecrets`.

### 12\. Important Docker Hub commands

| Command               | Purpose             |
| --------------------- | ------------------- |
| docker login          | Login to Docker Hub |
| docker logout         | Logout              |
| docker tag            | Rename/tag image    |
| docker push           | Upload image        |
| docker pull           | Download image      |
| docker search nginx   | Search images       |
| docker images         | List local images   |
| docker image rm IMAGE | Remove local image  |

