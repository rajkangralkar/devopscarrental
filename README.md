# 🚗 DevOps Car Rental Application

A cloud-native **Car Rental Application** built to demonstrate **DevOps best practices**, including CI/CD pipelines, containerization, orchestration, infrastructure as code, and monitoring.

---

## 📌 Project Overview

The **DevOps Car Rental Application** is a full-stack web application that allows users to:
- Browse available cars
- Book and manage rentals
- View booking history

This project focuses on **automation, scalability, reliability, and security** using modern DevOps tools and workflows.

---

## 🛠️ Tech Stack

### Application
- **Frontend:** React / Angular
- **Backend:** Node.js / Spring Boot / Python Flask
- **Database:** MySQL / PostgreSQL / MongoDB

### DevOps & Cloud
- **Version Control:** Git, GitHub
- **CI/CD:** Jenkins / GitHub Actions
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **Cloud Provider:** AWS / Azure / GCP
- **Infrastructure as Code:** Terraform
- **Configuration Management:** Ansible
- **Monitoring:** Prometheus & Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)

---

## 🏗️ Architecture

```
User
  ↓
Load Balancer
  ↓
Frontend Service (Docker)
  ↓
Backend API Service (Docker)
  ↓
Database
```

---

## ⚙️ Features

- User authentication & authorization
- Car listing and availability check
- Booking & cancellation
- Automated CI/CD pipelines
- Dockerized microservices
- Kubernetes deployment
- Monitoring and logging
- Infrastructure automation

---

## 🚀 CI/CD Pipeline Workflow

1. Code pushed to GitHub
2. Pipeline triggered
3. Build and test execution
4. Docker image creation
5. Push to container registry
6. Kubernetes deployment
7. Monitoring and alerts

---

## 🐳 Docker Usage

```bash
docker build -t car-rental-app .
docker run -p 8080:8080 car-rental-app
```

---

## ☸️ Kubernetes Deployment

```bash
kubectl apply -f k8s/
kubectl get all
```

---

## 📂 Project Structure

```
devops-car-rental/
├── frontend/
├── backend/
├── docker/
├── k8s/
├── terraform/
├── ansible/
├── .github/workflows/
└── README.md
```

---


---

## 📈 Future Enhancements

- Blue-Green deployments
- Canary releases
- Service Mesh (Istio)
- Multi-cloud setup

---

## 📄 License

MIT License
