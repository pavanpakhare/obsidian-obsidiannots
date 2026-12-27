### DevOps Interview Questions and Answers – Complete Guide

This DevOps interview preparation guide covers beginner to intermediate and scenario-based questions, especially for fresher and entry-level DevOps, Cloud Engineer, Platform Engineer and System Engineer roles.

Topics covered:

* DevOps fundamentals

* Linux

* Git and GitHub

* Docker and Docker Hub

* Jenkins and CI/CD

* AWS

* Terraform

* Ansible

* Kubernetes

* Helm

* Networking

* Monitoring and logging

* Scenario-based questions

### 1\. DevOps Fundamentals

### Q1. What is DevOps?

DevOps is a combination of Development and Operations practices that helps teams develop, test, deploy and maintain applications faster and more reliably.

Main goals:

* Faster software delivery.

* Automation.

* Continuous integration and deployment.

* Better collaboration.

* Continuous monitoring.

### Q2. What is the DevOps lifecycle?

The DevOps lifecycle consists of:

Plan

01

Code

02

Build

03

Test

04

Release

05

Deploy

06

Operate

07

Monitor

08

Feedback

↻

Continuous cycle: Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Feedback.

### Q3. What is CI/CD?

* CI (Continuous Integration): Developers frequently merge code into a shared repository, triggering automated builds and tests.

* Continuous Delivery: Code is automatically prepared for release, with production deployment generally requiring approval.

* Continuous Deployment: Every qualifying change automatically goes to production.

### Q4. What is Infrastructure as Code (IaC)?

IaC means managing infrastructure through configuration files instead of manually creating servers and resources.

Examples:

* Terraform

* AWS CloudFormation

* Pulumi

### Q5. What is configuration management?

Configuration management ensures servers maintain the required software, configuration and system state.

Example: Ansible.

### Q6. What is the difference between DevOps and Agile?

| Agile                          | DevOps                                |
| ------------------------------ | ------------------------------------- |
| Focuses on development process | Focuses on development and operations |
| Iterative development          | Continuous delivery                   |
| Sprint-based                   | Continuous workflow                   |
| Team collaboration             | Cross-team collaboration              |

### Q7. What is a DevOps pipeline?

A DevOps pipeline is an automated sequence of steps that moves code from development to production.

Example:

```text
Developer pushes code
        |
        v
      GitHub
        |
        v
      Jenkins
        |
        v
    Build Maven
        |
        v
    Run Tests
        |
        v
   Docker Build
        |
        v
   Docker Hub
        |
        v
   Kubernetes
        |
        v
    Monitoring
```

### 2\. Linux Interview Questions

### Q8. What is Linux?

Linux is an open-source operating system widely used for servers, cloud infrastructure and container environments.

### Q9. How do you check CPU and memory usage?

```bash
top
htop
free -h
lscpu
```

### Q10. How do you check disk space?

```bash
df -h
du -sh /var/log
lsblk
```

* `df`: Available filesystem space.

* `du`: Directory/file disk usage.

* `lsblk`: Block devices.

### Q11. How do you check running processes?

```bash
ps aux
top
pgrep nginx
```

### Q12. How do you kill a process?

```bash
kill PID
kill -9 PID
```

`kill` normally sends SIGTERM. `kill -9` sends SIGKILL and should be used only when necessary.

### Q13. What is the difference between chmod and chown?

* `chmod`: Changes file permissions.

* `chown`: Changes file ownership.

```bash
chmod 755 script.sh
chown user:user file.txt
```

### Q14. What is systemd?

Systemd is a Linux service and system manager.

```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl enable nginx
```

### Q15. How do you check logs in Linux?

```bash
journalctl
journalctl -u nginx
journalctl -f
tail -f /var/log/messages
```

### Q16. What is SSH?

SSH (Secure Shell) provides encrypted remote access to another machine.

```bash
ssh user@192.168.1.10
```

### Q17. What is the difference between hard link and soft link?

| Hard link                             | Soft link                      |
| ------------------------------------- | ------------------------------ |
| References same inode                 | References pathname            |
| Usually cannot cross filesystems      | Can cross filesystems          |
| Works if original filename is deleted | Can break if target is deleted |

```bash
ln file1 hardlink
ln -s file1 softlink
```

### 3\. Git and GitHub

### Q18. What is Git?

Git is a distributed version control system used to track source-code changes.

### Q19. What is GitHub?

GitHub is a platform for hosting Git repositories and collaborating on code.

### Q20. What is the difference between Git and GitHub?

Git is a version control tool; GitHub is an online platform that hosts Git repositories and provides collaboration features.

### Q21. What is a Git branch?

A branch allows developers to work on different features independently.

```bash
git branch
git branch feature-login
git checkout feature-login
git switch main
```

### Q22. What is Git merge?

Merge combines changes from one branch into another.

```bash
git switch main
git merge feature-login
```

### Q23. What is Git rebase?

Rebase moves or reapplies commits onto another base commit, creating a more linear history in many workflows.

```bash
git rebase main
```

### Q24. What is a merge conflict?

A merge conflict happens when Git cannot automatically combine changes, usually because multiple branches modified overlapping parts of a file.

### Q25. Difference between git pull and git fetch?

* `git fetch`: Downloads remote changes without integrating them.

* `git pull`: Fetches and integrates remote changes.

### Q26. What is .gitignore?

It specifies files and directories Git should ignore.

Example:

```gitignore
target/
node_modules/
.env
*.log
```

### Q27. What is a Pull Request?

A Pull Request is a request to review and merge changes from one branch into another.

### 4\. Docker and Docker Hub

### Q28. What is Docker?

Docker is a platform for building, packaging and running applications inside containers.

### Q29. What is a container?

A container is an isolated running environment containing an application and its dependencies.

### Q30. What is a Docker image?

A Docker image is an immutable template used to create containers.

### Q31. Difference between image and container?

| Image                     | Container                   |
| ------------------------- | --------------------------- |
| Template                  | Running or stopped instance |
| Read-only layers          | Writable container layer    |
| Used to create containers | Runs the application        |

### Q32. What is Dockerfile?

A Dockerfile contains instructions to build a Docker image.

Example for Spring Boot:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Q33. What is Docker Compose?

Docker Compose is used to define and manage multiple containers through a YAML file.

Example:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - db

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: demo
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Q34. What is Docker Hub?

Docker Hub is a cloud-based registry for storing and sharing Docker images.

```bash
docker login

docker build -t username/myapp:v1 .

docker push username/myapp:v1
```

Pull an image:

```bash
docker pull nginx:latest
```

### Q35. What is Docker volume?

A volume provides persistent storage for container data.

```bash
docker volume create mydata

docker run -v mydata:/data nginx
```

### Q36. What is the difference between CMD and ENTRYPOINT?

* `CMD`: Provides default command or arguments that can be overridden.

* `ENTRYPOINT`: Defines the main executable for the container.

### Q37. How do containers communicate?

Containers can communicate through Docker networks using container or service names.

Example:

```text
Spring Boot → postgres:5432
```

You don't normally need to hardcode a container's IP address.

### Q38. What is a multi-stage Docker build?

It uses multiple build stages to separate compilation from the final runtime image, reducing image size and unnecessary dependencies.

### 5\. Jenkins and CI/CD

### Q39. What is Jenkins?

Jenkins is an open-source automation server used to implement CI/CD pipelines.

### Q40. What is Jenkins Pipeline?

A Jenkins Pipeline defines automated build, test and deployment stages.

Example Jenkinsfile:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t myapp .'
            }
        }
    }
}
```

### Q41. What is Jenkinsfile?

A Jenkinsfile is a text file containing pipeline definitions, generally stored in the project's Git repository.

### Q42. What is a Jenkins agent?

An agent is a machine or execution environment that runs pipeline jobs.

### Q43. What is a Jenkins controller?

The controller manages Jenkins configuration, scheduling and pipeline execution coordination.

### Q44. What are Jenkins plugins?

Plugins extend Jenkins functionality.

Examples:

* Git plugin

* Docker Pipeline plugin

* Maven Integration plugin

* Kubernetes plugin

### Q45. What happens when a Jenkins build fails?

* Check console output.

* Identify the failing stage.

* Check dependencies and configuration.

* Fix the issue.

* Run the pipeline again.

### 6\. AWS Interview Questions

### Q46. What is AWS?

AWS (Amazon Web Services) is a cloud computing platform offering infrastructure, storage, databases, networking and other services.

### Q47. What is EC2?

EC2 provides virtual servers in the AWS cloud.

### Q48. What is S3?

S3 is an object storage service used to store files, backups, images and application assets.

### Q49. What is IAM?

IAM manages users, roles, permissions and policies for AWS resources.

### Q50. What is an IAM role?

An IAM role provides temporary credentials and permissions to trusted users or AWS services.

### Q51. What is VPC?

A Virtual Private Cloud is an isolated virtual network in AWS.

### Q52. What is a Security Group?

A Security Group is a stateful virtual firewall that controls inbound and outbound traffic for supported AWS resources.

### Q53. What is an Availability Zone?

An Availability Zone is an isolated location within an AWS Region, designed to improve availability and fault tolerance.

### Q54. What is an Auto Scaling Group?

It automatically adjusts the number of EC2 instances according to configured conditions.

### Q55. What is an Application Load Balancer?

An ALB distributes HTTP/HTTPS traffic across multiple targets, such as EC2 instances or containers.

### Q56. What is EKS?

Amazon Elastic Kubernetes Service is AWS's managed Kubernetes service.

### Q57. Difference between ECS and EKS?

| ECS                            | EKS                  |
| ------------------------------ | -------------------- |
| AWS container orchestration    | Managed Kubernetes   |
| AWS-specific                   | Kubernetes-based     |
| Simpler AWS-native integration | Kubernetes ecosystem |
| AWS-defined APIs               | Kubernetes APIs      |

### 7\. Terraform

### Q58. What is Terraform?

Terraform is an Infrastructure as Code tool used to provision and manage infrastructure.

### Q59. What is a Terraform provider?

A provider allows Terraform to interact with a platform or service.

Examples: AWS, Azure, Google Cloud.

### Q60. What is Terraform state?

Terraform state stores information about resources Terraform manages.

Default file:

```text
terraform.tfstate
```

### Q61. What is terraform init?

Initializes a Terraform working directory and downloads required providers and modules.

### Q62. What is terraform plan?

Shows the proposed infrastructure changes before applying them.

### Q63. What is terraform apply?

Applies the proposed changes to create, modify or destroy infrastructure.

### Q64. What is terraform destroy?

Destroys resources managed by the current Terraform configuration and state.

### Q65. What is Terraform module?

A module is a reusable collection of Terraform configuration files.

### Q66. What is remote state?

Remote state stores Terraform state in a remote backend, such as an S3 bucket.

It allows teams to share state and coordinate infrastructure changes.

### Q67. Difference between Terraform and Ansible?

| Terraform                   | Ansible                                 |
| --------------------------- | --------------------------------------- |
| Infrastructure provisioning | Configuration management and automation |
| Declarative                 | Mostly declarative                      |
| Maintains state             | Generally agentless                     |
| Creates cloud resources     | Configures systems and applications     |

### 8\. Ansible

### Q68. What is Ansible?

Ansible is an open-source automation tool used for configuration management, application deployment and infrastructure automation.

### Q69. What is an Ansible playbook?

A playbook is a YAML file defining automation tasks.

Example:

```yaml
---
- name: Install Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

### Q70. What is an Ansible inventory?

An inventory contains the servers Ansible manages.

```ini
[webservers]
192.168.1.10
192.168.1.11

[dbservers]
192.168.1.20
```

### Q71. What is an Ansible role?

A role organizes reusable automation into directories such as tasks, handlers, templates and variables.

### Q72. What is Ansible idempotency?

Idempotency means running the same playbook multiple times should not cause unnecessary changes if the desired state is already achieved.

### Q73. Does Ansible require an agent?

Usually no. Ansible commonly connects to Linux systems through SSH and Windows systems through WinRM.

### Q74. What is an Ansible handler?

A handler is a task triggered by a notification, often used to restart a service only when its configuration changes.

### 9\. Kubernetes

### Q75. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to deploy, scale and manage containerized applications.

### Q76. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage.

### Q77. What is a Node?

A Node is a machine (physical or virtual) that runs Kubernetes workloads.

### Q78. What is a Cluster?

A Kubernetes cluster consists of a control plane and worker nodes.

### Q79. What is the Control Plane?

The control plane manages the Kubernetes cluster.

Important components:

* API Server

* Scheduler

* Controller Manager

* etcd

### Q80. What is a Worker Node?

A worker node is a machine that runs application workloads.

Main components:

* Kubelet

* Container runtime

* kube-proxy (where used)

### Q81. What is a Deployment?

A Deployment manages stateless application Pods and their ReplicaSets.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: username/user-service:v1
          ports:
            - containerPort: 8080
```

### Q82. What is a ReplicaSet?

A ReplicaSet ensures that a specified number of matching Pods are running.

### Q83. What is a Kubernetes Service?

A Service provides a stable network endpoint for accessing a group of Pods.

Types:

* ClusterIP

* NodePort

* LoadBalancer

* ExternalName

### Q84. What is Ingress?

Ingress manages HTTP/HTTPS routing from outside the cluster to services inside the cluster. It requires an Ingress Controller to implement the routing.

### Q85. What is ConfigMap?

ConfigMap stores non-sensitive application configuration.

### Q86. What is Secret?

Secret stores sensitive configuration such as passwords and tokens. Proper encryption and access controls are still necessary.

### Q87. What is a Namespace?

A Namespace logically separates resources inside a Kubernetes cluster.

### Q88. What is a Persistent Volume?

A Persistent Volume (PV) represents storage available to the Kubernetes cluster.

### Q89. What is a Persistent Volume Claim?

A PVC is a request for storage made by an application.

### Q90. What is StatefulSet?

StatefulSet manages stateful applications that require stable identities and persistent storage.

### Q91. What is DaemonSet?

DaemonSet ensures that a Pod runs on each selected node, commonly used for logging and monitoring agents.

### Q92. What is HPA?

Horizontal Pod Autoscaler automatically adjusts the number of Pods based on metrics such as CPU and memory utilization.

### Q93. What is CrashLoopBackOff?

It means a container repeatedly starts and crashes, and Kubernetes is backing off before restarting it.

Troubleshooting:

```bash
kubectl get pods
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
```

### Q94. What is ImagePullBackOff?

Kubernetes cannot successfully pull a container image.

Possible reasons:

* Incorrect image name.

* Incorrect image tag.

* Private registry authentication issue.

* Network connectivity issue.

### Q95. How do you scale an application?

```bash
kubectl scale deployment user-service --replicas=5
```

### Q96. How do you update an application?

```bash
kubectl set image deployment/user-service \
user-service=username/user-service:v2
```

### Q97. How do you check Kubernetes resources?

```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get all
```

### 10\. Helm

### Q98. What is Helm?

Helm is a package manager for Kubernetes that helps install, configure and manage applications using Helm charts.

### Q99. What is a Helm chart?

A Helm chart is a collection of files describing Kubernetes resources and configurable values.

### Q100. What is values.yaml?

It contains default configuration values for a Helm chart.

### Q101. How do you install an application using Helm?

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami

helm repo update

helm install my-nginx bitnami/nginx
```

### Q102. How do you upgrade a Helm release?

```bash
helm upgrade my-nginx bitnami/nginx
```

### Q103. How do you rollback a Helm release?

```bash
helm history my-nginx

helm rollback my-nginx 1
```

### 11\. Networking Interview Questions

### Q104. What is an IP address?

An IP address uniquely identifies a network interface within an IP network.

### Q105. What is DNS?

DNS translates domain names into IP addresses.

Example:

```text
google.com → IP address
```

### Q106. What is a port?

A port identifies a network service or application endpoint.

| Port | Service                     |
| ---- | --------------------------- |
| 22   | SSH                         |
| 80   | HTTP                        |
| 443  | HTTPS                       |
| 3306 | MySQL                       |
| 5432 | PostgreSQL                  |
| 8080 | Common web application port |
| 6443 | Kubernetes API Server       |

### Q107. Difference between TCP and UDP?

| TCP                               | UDP                   |
| --------------------------------- | --------------------- |
| Connection-oriented               | Connectionless        |
| Reliable delivery                 | No delivery guarantee |
| Ordered data                      | No ordering guarantee |
| HTTP/HTTPS over TCP traditionally | DNS often uses UDP    |

### Q108. What is a reverse proxy?

A reverse proxy receives client requests and forwards them to backend servers.

Examples: Nginx, HAProxy.

### Q109. What is a Load Balancer?

A load balancer distributes incoming traffic across multiple backend servers.

### Q110. What is NAT?

Network Address Translation modifies IP address information in network packets, commonly allowing private-network devices to access external networks through a public IP.

### Q111. What is a firewall?

A firewall controls network traffic based on configured security rules.

### 12\. Monitoring and Logging

### Q112. What is monitoring?

Monitoring continuously observes infrastructure and application health and performance.

### Q113. What is Prometheus?

Prometheus is an open-source monitoring and metrics collection system.

### Q114. What is Grafana?

Grafana is a visualization and dashboard platform commonly used with Prometheus.

### Q115. What is the difference between logs and metrics?

| Logs                       | Metrics                |
| -------------------------- | ---------------------- |
| Event records              | Numerical measurements |
| Detailed troubleshooting   | Performance tracking   |
| Example: Application error | Example: CPU usage     |

### Q116. What is ELK Stack?

ELK consists of:

* Elasticsearch

* Logstash

* Kibana

It is used for collecting, processing, searching and visualizing logs.

### Q117. What is an alert?

An alert notifies engineers when a monitored condition crosses a defined threshold or rule.

Example: CPU usage exceeds 90%.

### 13\. Scenario-Based DevOps Interview Questions

These are particularly important because interviewers often check whether you can troubleshoot real problems rather than simply remember definitions.

### Q118. Your Docker container exits immediately. How do you troubleshoot?

Answer:

* Check container status.

* Check container logs.

* Inspect the container.

* Verify the entrypoint and command.

* Check application configuration.

```bash
docker ps -a
docker logs CONTAINER_ID
docker inspect CONTAINER_ID
```

### Q119. Your application works locally but fails in Docker. What could be the reason?

Possible reasons:

* Missing dependencies.

* Incorrect environment variables.

* Wrong application port.

* Incorrect file paths.

* Database connectivity issues.

* Incorrect Dockerfile.

### Q120. Your Kubernetes Pod is in Pending state. What will you do?

```bash
kubectl describe pod POD_NAME
kubectl get events
kubectl get nodes
```

Check:

* Insufficient CPU or memory.

* PVC not bound.

* Node selector or affinity mismatch.

* Scheduling constraints.

### Q121. Your application is running but users cannot access it. How do you troubleshoot?

Check:

* Application logs.

* Container port.

* Kubernetes Service.

* Endpoints or EndpointSlices.

* Ingress configuration.

* DNS.

* Firewall and security groups.

### Q122. How do you deploy an application without downtime?

Possible approach:

* Use multiple replicas.

* Configure readiness and liveness probes.

* Use rolling updates.

* Configure proper graceful shutdown.

* Ensure sufficient capacity during deployment.

### Q123. What happens if a Kubernetes worker node crashes?

The control plane detects the node's unhealthy state. Depending on the workload, controllers can create replacement Pods on healthy nodes, provided sufficient capacity and storage availability exist.

### Q124. Your CI/CD pipeline fails. What will you do?

* Identify the failed stage.

* Inspect pipeline logs.

* Verify dependencies.

* Check credentials and permissions.

* Fix the root cause.

* Rerun the pipeline.

### Q125. How do you secure secrets in a CI/CD pipeline?

* Use Jenkins Credentials or a secrets manager.

* Avoid committing `.env` files.

* Restrict secret access.

* Rotate credentials.

* Never print secrets in build logs.

### Q126. Your EC2 instance is unreachable. How do you troubleshoot?

Check:

* Instance state.

* Security Group rules.

* Network ACLs.

* Route table.

* Internet Gateway or NAT configuration.

* SSH key and username.

* OS firewall and SSH service.

### Q127. How do you manage multiple microservices in Kubernetes?

Use:

* Separate Deployments.

* Services for stable internal networking.

* ConfigMaps and Secrets.

* Ingress or Gateway for external traffic.

* HPA for scaling.

* Monitoring and centralized logging.

### Q128. What happens if Terraform state is deleted?

Terraform loses its record of managed infrastructure. Existing infrastructure may still exist, but Terraform can no longer reliably track it. Restore the state from backup or a remote backend where possible; don't blindly run `apply`.

### 14\. Important Practical Commands for Interviews

| Tool       | Command                   | Purpose         |
| ---------- | ------------------------- | --------------- |
| Linux      | free -h                   | Check memory    |
| Linux      | df -h                     | Check disk      |
| Git        | git status                | Check changes   |
| Git        | git log --oneline         | View commits    |
| Docker     | docker ps -a              | List containers |
| Docker     | docker images             | List images     |
| Docker     | docker logs ID            | View logs       |
| Docker     | docker compose up -d      | Start services  |
| Jenkins    | systemctl status jenkins  | Check service   |
| Terraform  | terraform plan            | Preview changes |
| Ansible    | ansible-playbook site.yml | Run playbook    |
| Kubernetes | kubectl get pods          | List Pods       |
| Kubernetes | kubectl describe pod NAME | Inspect Pod     |
| Kubernetes | kubectl logs NAME         | View Pod logs   |
| Helm       | helm list                 | List releases   |

