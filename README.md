# Somisetty Venkata Surendra Kumar

**Cloud & DevOps Engineer** · AWS · CI/CD · Containers · Infrastructure as Code

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/somisetty-venkata-surendra-kumar-48b086320/)
[![GitHub](https://img.shields.io/badge/GitHub-surendra--kumar--07-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/surendra-kumar-07)

---

## Summary

Computer Science graduate (B.Tech, CSE with specialization in Cybersecurity, IoT & Blockchain Technology) with hands-on experience in cloud infrastructure, CI/CD automation, and containerized deployments. My projects focus on practical infrastructure problems: automating releases, securing cluster access, and monitoring cloud and container workloads.

**Target roles:** AWS Cloud Engineer · DevOps Engineer

## Current Focus

| Building | Learning |
|:--|:--|
| Multi-service deployments on AWS | Kubernetes workloads, networking, and autoscaling |
| CI/CD pipelines with containerized stages | AWS Well-Architected best practices |
| Reusable Terraform modules | Observability: metrics, logs, and alerting |
| Prometheus and Grafana dashboards | Ansible configuration management |

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,linux,bash,python,docker,kubernetes,terraform,ansible,jenkins,git,github,githubactions,maven,prometheus,grafana,nginx,postgresql,mysql,flask&perline=10" alt="Tech stack icons"/>
</p>

| Domain | Tools & Services |
|:--|:--|
| **Cloud (AWS)** | EC2, S3, IAM, VPC, EBS, RDS, Lambda, CloudWatch, Route 53, CloudFront |
| **CI/CD** | Jenkins, GitHub Actions, Maven, SonarQube, Nexus, GitHub Webhooks |
| **Containers & Orchestration** | Docker, Docker Compose, Kubernetes (RBAC, CSR, Namespaces) |
| **Infrastructure as Code** | Terraform, Ansible |
| **Linux & Scripting** | Linux Administration, Bash, Python (Boto3, Flask) |
| **Monitoring** | CloudWatch, Prometheus, Grafana |
| **Networking** | DNS, HTTP/HTTPS, TCP/IP, Load Balancing |
| **Databases** | MySQL, PostgreSQL, SQL, Amazon RDS |

---

## DevOps Workflow

The end-to-end workflow my projects follow, from code commit to monitored production.

```mermaid
flowchart LR
    A[Plan & Code] --> B[Git Commit]
    B --> C[GitHub Repository]
    C -->|Webhook| D[CI/CD Pipeline]
    D --> E[Build & Test]
    E --> F[Code Quality Scan]
    F --> G[Package Artifact or Docker Image]
    G --> H[Registry: Nexus / Docker Hub]
    H --> I[Deploy: EC2 / Tomcat / Kubernetes]
    I --> J[Monitor: CloudWatch / Prometheus / Grafana]
    J -.->|Feedback| A
```

| Stage | Tools |
|:--|:--|
| Source control | Git, GitHub |
| Build & test | Jenkins, GitHub Actions, Maven |
| Quality | SonarQube |
| Artifacts & images | Nexus, Docker Hub |
| Infrastructure | Terraform, Ansible, AWS |
| Deployment | Docker, Docker Compose, Kubernetes, Apache Tomcat |
| Monitoring | CloudWatch, Prometheus, Grafana |

---

## Projects

### CloudWatchX: AWS Multi-Region Monitoring Dashboard

A dashboard that collects and visualizes Amazon CloudWatch metrics from multiple AWS regions in a single view.

<p>
  <img src="https://skillicons.dev/icons?i=aws,python,flask,docker,linux" alt="CloudWatchX stack"/>
</p>

```mermaid
flowchart LR
    A[AWS Regions] -->|CloudWatch Metrics| B[Python + Boto3]
    B --> C[Flask Backend]
    C --> D[Web Dashboard]
    subgraph Deployment
    E[Docker Container] --> F[Amazon EC2]
    end
    C -.-> E
```

- Retrieves CloudWatch metrics across regions using Boto3
- Provides a unified Flask-based visualization layer
- Packaged in Docker for portable, repeatable deployments on Amazon EC2

**Repository:** [CloudwatchX_multiregion_AWS_infrasture_monitoring_dashboard](https://github.com/surendra-kumar-07/CloudwatchX_multiregion_AWS_infrasture_monitoring_dashboard)

---

### Docker Container Monitoring Dashboard

A dashboard for monitoring the health and resource usage of Docker containers.

<p>
  <img src="https://skillicons.dev/icons?i=docker,linux,python" alt="Docker monitoring stack"/>
</p>

```mermaid
flowchart LR
    A[Docker Host] --> B[Docker Engine API]
    B -->|Container Stats| C[Metrics Collector]
    C --> D[Dashboard Backend]
    D --> E[Web Dashboard]
    subgraph Deployment
    F[Docker Compose] --> G[Containerized Dashboard]
    end
    D -.-> F
```

<!-- TODO: confirm the workflow diagram, bullets, and icons match the actual tools used -->
- Tracks running containers and their resource usage in one place
- Runs as a containerized application for simple, repeatable setup

**Repository:** [Docker-container-monitoring-dashboard](https://github.com/surendra-kumar-07/Docker-container-monitoring-dashboard/tree/master)

---

### Automated Build-to-Release Pipeline for a Java Web Application

An end-to-end Jenkins pipeline covering source integration, build, code quality analysis, artifact storage, and deployment to Apache Tomcat.

<p>
  <img src="https://skillicons.dev/icons?i=jenkins,git,github,maven,java,linux" alt="CI/CD stack"/>
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube"/>
  <img src="https://img.shields.io/badge/Nexus-1B1C30?style=for-the-badge&logo=sonatype&logoColor=white" alt="Nexus"/>
  <img src="https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black" alt="Apache Tomcat"/>
</p>

```mermaid
flowchart LR
    A[Developer Push] --> B[GitHub]
    B -->|Webhook| C[Jenkins]
    C --> D[Maven Build]
    D --> E[SonarQube Quality Gate]
    E --> F[Nexus Artifact Storage]
    F --> G[WAR Deployment]
    G --> H[Apache Tomcat]
```

- Automated the release workflow from commit to deployment
- Enforced SonarQube quality gates and stored versioned artifacts in Nexus for traceability
- Deployed WAR files to Apache Tomcat through Jenkins for consistent, repeatable releases

**Repository:** [web-app](https://github.com/surendra-kumar-07/web-app)

---

### Kubernetes RBAC: Secure Cluster Access Management

Role-based access control that grants users least-privilege access to namespace resources.

<p>
  <img src="https://skillicons.dev/icons?i=kubernetes,linux,bash" alt="Kubernetes stack"/>
</p>

```mermaid
flowchart LR
    A[User Private Key] --> B[CSR]
    B --> C[Cluster CA Approval]
    C --> D[Signed Certificate]
    D --> E[kubeconfig Context]
    E --> F[Role + RoleBinding]
    F --> G[Namespace Resources]
```

- Certificate-based user authentication using the Kubernetes CSR workflow
- Namespace-scoped Roles and RoleBindings
- Fine-grained control over resource permissions

**Repository:** [View on GitHub](https://github.com/surendra-kumar-07)

---

### Containerized Multi-Service Business Application

A multi-container application orchestrated with Docker Compose, using Nginx as a reverse proxy and PostgreSQL for persistent storage.

<p>
  <img src="https://skillicons.dev/icons?i=docker,nginx,postgresql,linux" alt="Container stack"/>
  <img src="https://img.shields.io/badge/Docker%20Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Hub"/>
</p>

```mermaid
flowchart LR
    U[Client] --> N[Nginx Reverse Proxy]
    N --> A[Application Container]
    A --> DB[(PostgreSQL)]
    A --> V[Persistent Volume]
```

- Containerized the application, reverse proxy, and database with Docker Compose
- Applied multi-stage builds, non-root containers, health checks, and persistent volumes
- Published versioned images to Docker Hub to support deployment and rollback

**Repository:** [Docker-web-app](https://github.com/surendra-kumar-07/Docker-web-app)

---

## Achievements & Experience

| | |
|:--|:--|
| **Best Paper Award** | ICICC 2026 |
| **Internship** | Python Django Intern, Assistive Infotech |
| **Certification** | NPTEL: Operating System Fundamentals |
| **Certification** | HackerRank: SQL (Basic) |
| **Education** | B.Tech, Computer Science & Engineering (Cybersecurity, IoT & Blockchain Technology) |

---

## Learning Roadmap

```mermaid
flowchart LR
    A[Linux & Bash] --> B[AWS Core Services]
    B --> C[Docker]
    C --> D[Jenkins CI/CD]
    D --> E[Kubernetes]
    E --> F[Terraform & Ansible]
    F --> G[Prometheus & Grafana]
    G --> H[AWS Certification]
    style A fill:#075985,color:#fff
    style B fill:#075985,color:#fff
    style C fill:#075985,color:#fff
    style D fill:#075985,color:#fff
    style E fill:#0891B2,color:#fff
    style F fill:#0891B2,color:#fff
    style G fill:#0891B2,color:#fff
    style H fill:#334155,color:#fff
```

<sub>Dark blue: completed · Light blue: in progress · Grey: upcoming</sub>

---

## Contact

Open to internships, junior Cloud/DevOps roles, and collaboration on cloud and automation projects.

- LinkedIn: [somisetty-venkata-surendra-kumar](https://www.linkedin.com/in/somisetty-venkata-surendra-kumar-48b086320/)
- GitHub: [surendra-kumar-07](https://github.com/surendra-kumar-07)
