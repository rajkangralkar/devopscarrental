# 🚗 DevOps Car Rental Application

> A Production-Oriented Car Rental Web Application Built with Modern DevOps Practices on AWS

The **DevOps Car Rental Application** is a cloud-deployed web platform designed to demonstrate real-world DevOps implementation using **Amazon Web Services (AWS)** and **Jenkins CI/CD**.

This project showcases automation, continuous integration, continuous deployment, infrastructure configuration, and cloud-based application management.

---

## 📌 Project Overview

This web-based Car Rental Application allows users to:

- 🚘 Browse available rental vehicles
- 📅 Book cars for selected dates
- 🧾 Manage and track reservations
- 🔐 Securely interact with backend services

Beyond functionality, the core objective of this project is to implement a **robust CI/CD pipeline** and deploy the application on **Amazon EC2 infrastructure** following DevOps best practices.

---

## 🛠️ Tech Stack

### 💻 Application Layer

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js / Java / Python (configurable)
- **Database:** MySQL
- **Web Server:** Nginx

### ⚙️ DevOps & Cloud Infrastructure

- **Cloud Provider:** Amazon Web Services (AWS)
- **Compute Service:** Amazon EC2
- **CI/CD Tool:** Jenkins
- **Version Control:** Git & GitHub
- **Build Tool:** npm
- **Server Access:** SSH
- **Security Configuration:** AWS Security Groups

---

## 🏗️ System Architecture

+--------+
|  User  |
+--------+
     |
     v
+-----------+
|  Browser  |
+-----------+
     |
     v
+---------------------------+
|     AWS EC2 Instance      |
|---------------------------|
|  - Jenkins (CI/CD)        |
|  - Application Server     |
|  - MySQL Database         |
+---------------------------+



### Architecture Highlights:

- Single EC2 instance hosting application and Jenkins
- Automated deployment pipeline
- Secure port configuration via Security Groups
- Version-controlled deployment process

---

## ⚙️ Core Features

- 🔁 Automated CI/CD pipeline using Jenkins
- 🔄 GitHub webhook-based auto-triggered builds
- 🚀 Continuous Deployment to EC2
- 🧪 Automated build and testing
- 🔐 Secure server access via SSH
- ☁️ Cloud-based scalable infrastructure
- 📦 Structured deployment using Jenkinsfile

---

## 🚀 CI/CD Workflow

1. Developer pushes code to GitHub repository
2. GitHub webhook triggers Jenkins pipeline
3. Jenkins pulls latest source code
4. Application build process starts
5. Automated testing is executed
6. Application is deployed to EC2 instance
7. Post-deployment validation is performed

This ensures zero manual deployment intervention and consistent delivery.

---

## 🧪 Jenkins Pipeline Stages

- ✅ Source Code Checkout
- 🔨 Application Build
- 🧪 Test Execution
- 🚀 Deployment to EC2
- 📊 Post-Build Verification

---

## ☁️ AWS EC2 Configuration

- Amazon Linux EC2 Instance
- Configured Security Group Ports:
  - SSH (22)
  - HTTP (80)
  - Jenkins (8080)
- Jenkins installed and configured
- Application deployed and served via Nginx
- Database running on same instance (for demonstration)

---

## 📂 Project Structure

devops-car-rental/

│

├── src/ # Application source code

├── scripts/ # Deployment & automation scripts

├── Jenkinsfile # CI/CD pipeline configuration

├── nginx.conf # Web server configuration

├── package.json # Dependencies

└── README.md


---

## 🔐 Security & DevOps Practices Implemented

- Infrastructure isolation via Security Groups
- SSH key-based authentication
- Git-based version control
- Automated deployment strategy
- CI/CD best practices
- Environment consistency

---

## 📈 Future Enhancements

- 🐳 Containerization using Docker
- 🔵 Blue-Green Deployment Strategy
- ⚖️ AWS Auto Scaling with Load Balancer
- ☸️ Migration to Kubernetes (EKS)
- 📊 Monitoring with Prometheus & Grafana
- 🔐 IAM Role-based secure deployments
- 🌍 Multi-environment (Dev, Stage, Prod) setup

---

## 👨‍💻 Developer

**Raj Y Kangralkar**  
Computer Science & Artificial Intelligence  
KLE Technological University  

---

## ⭐ Contribution & Support

If you found this project helpful:

- ⭐ Star the repository
- 🍴 Fork and enhance it
- 🚀 Implement advanced DevOps improvements

---

## 📌 Summary

This project demonstrates practical implementation of:

- Continuous Integration
- Continuous Deployment
- AWS Cloud Infrastructure
- Automation using Jenkins
- Real-world DevOps pipeline architecture

It reflects hands-on experience with cloud deployment, automation pipelines, and scalable infrastructure design.
