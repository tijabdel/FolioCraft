# FolioCraft — DevOps & Infrastructure

A collaborative web platform designed to help students create and showcase their digital portfolios, projects, skills, and experiences.

**Engineering Integration Project | ENSA Tangier | March – June 2026**

> This repository is a portfolio copy of a collaborative academic project originally hosted on GitLab. It highlights my individual contributions as DevOps Lead and Infrastructure Manager while acknowledging the collective work of the entire project team.

## 📌 Overview

FolioCraft is an academic engineering project combining web development, artificial intelligence, and modern DevOps practices.

The infrastructure is designed around isolated services, containerization, automated provisioning, and centralized monitoring, with dedicated development and production environments.

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Terraform | Infrastructure as Code (IaC) |
| Ansible | Configuration management and automation |
| Vagrant | Virtual machine provisioning |
| VirtualBox | Virtualization |
| GitLab | Version control and collaboration |
| Nginx | Web server and reverse proxy |
| PostgreSQL | Database management |
| Prometheus | Metrics collection |
| Grafana | Monitoring and visualization |
| Node Exporter | System metrics |
| cAdvisor | Container metrics |

## 🏗️ Infrastructure Architecture

The project uses a multi-VM infrastructure with dedicated environments for:

- Application services
- Database services
- Monitoring services
- Artificial intelligence services

The architecture emphasizes:

- Service isolation
- Infrastructure automation
- Containerization
- Maintainability
- Centralized monitoring
- Separation of development and production environments

## 👨‍💻 My Role & Contributions

**Tijani Abdelbarie — DevOps Lead / Infrastructure Manager**

My main responsibilities and technical contributions included:

- Designing and deploying a multi-VM infrastructure using Vagrant and VirtualBox.
- Containerizing application services using Docker.
- Designing and configuring infrastructure architecture and communication between services.
- Deploying and configuring application services using Nginx.
- Automating infrastructure provisioning and configuration using Terraform and Ansible.
- Implementing infrastructure monitoring using Prometheus and Grafana.
- Integrating Node Exporter and cAdvisor to collect system and container metrics.
- Configuring communication between application and database services while maintaining network isolation.
- Troubleshooting infrastructure, networking, containerization, and deployment issues.
- Documenting infrastructure architecture and deployment procedures to facilitate team collaboration.

## 📸 Project Screenshots

### Multi-VM Infrastructure Architecture

Dedicated virtual machines for application, database, monitoring and AI services, with network isolation and infrastructure automation.

<img width="1280" height="825" alt="1790255289358" src="https://github.com/user-attachments/assets/3e28c169-6809-4fc4-91d0-73af4cf0ac1d" />

### Infrastructure Monitoring with Prometheus & Grafana

Centralized monitoring of virtual machines and Docker containers using Prometheus, Grafana, Node Exporter and cAdvisor.

<img width="800" height="833" alt="1790255289334" src="https://github.com/user-attachments/assets/6b7976ed-5626-4f88-a5f3-d1442cb38da0" />


### Application Homepage

A collaborative web platform allowing students to create and showcase their digital portfolios.

<img width="1280" height="613" alt="1796379824266" src="https://github.com/user-attachments/assets/ca240463-c602-4b8f-bc72-5bd0947d1601" />


## 🚀 Deployment & Setup

### Prerequisites

- Git
- Docker
- Docker Compose

For virtualized infrastructure provisioning:

- Vagrant
- VirtualBox
- Terraform
- Ansible

### 1. Clone the repository

```bash
git clone https://github.com/tijabdel/FolioCraft.git
cd FolioCraft
```

### 2. Development Environment

For frontend and backend developers:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

### 3. AI Development Environment

For AI development with additional dependencies:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml -f docker-compose.ai.yml up --build
```

### 4. Production Environment

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build
```

### 5. Complete Environment Reset

```bash
docker compose down --remove-orphans -v
```

> Warning: This command removes associated Docker volumes and may permanently delete stored database data.

## 🌐 Services & Ports

| Service | Development | Production |
|---------|-------------|------------|
| Backend | 4001 | 4001 |
| Frontend | 5173 | 80 |
| Database | 5433 | 5432 |
| AI Service | 8000 | 8000 |

## 🤖 AI Service Configuration

### Dependency Management

AI dependencies are separated to avoid installing unnecessary packages in standard development environments.

| File | Content | Intended Users |
|------|---------|----------------|
| `requirements.dev.txt` | Core dependencies | All team members |
| `requirements.ai.txt` | Full AI dependencies | AI Lead |

### Dockerfile Build Stages

| Stage | Dependencies | Environment |
|-------|--------------|-------------|
| `development` | requirements.dev.txt | Standard development |
| `development-ai` | requirements.ai.txt | AI development |
| `production` | requirements.dev.txt | Production |

## 📊 Infrastructure Monitoring

The monitoring stack provides visibility into infrastructure and container performance.

- **Prometheus:** Infrastructure and application metrics collection.
- **Grafana:** Monitoring dashboards and metrics visualization.
- **Node Exporter:** Virtual machine and system metrics.
- **cAdvisor:** Docker container resource metrics.

## 📸 Project Screenshots

### Application Homepage

<!-- Add homepage screenshot here -->

### Multi-VM Infrastructure Architecture

<!-- Add infrastructure architecture diagram here -->

### Infrastructure Monitoring with Prometheus & Grafana

<!-- Add monitoring screenshots here -->

## 🎓 Academic Context

| Information | Details |
|-------------|---------|
| Institution | ENSA Tangier |
| Program | Systems and Networks Engineering |
| Project | Engineering Integration Project |
| Period | March – June 2026 |
| My Role | DevOps Lead / Infrastructure Manager |
| Original Platform | GitLab |

## 🤝 Acknowledgments

This project was developed collaboratively by a multidisciplinary team of engineering students at ENSA Tangier.

Special thanks to our supervisor, tutors, project leader, and all team members for their contributions and collaboration throughout the project.

---

**FolioCraft — Engineering Integration Project, ENSA Tangier, 2026.**
