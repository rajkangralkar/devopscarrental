# 🚗 DevOps Car Rental Application

A **DevOps-oriented Car Rental Application** deployed using **Amazon EC2** and automated with **Jenkins CI/CD**.  
This project demonstrates real-world DevOps practices such as continuous integration, continuous deployment, automation, and monitoring on AWS infrastructure.

---

## 📌 Project Overview

The **DevOps Car Rental Application** is a web-based application that allows users to:
- View available cars
- Book rental cars
- Manage reservations

The primary focus of this project is implementing a **CI/CD pipeline using Jenkins** and deploying the application on **Amazon EC2**.

---

## 🛠️ Tech Stack

### Application
- **Frontend:** HTML / CSS / JavaScript
- **Backend:** Node.js / Java / Python
- **Database:** MySQL

### DevOps & Cloud
- **Cloud Provider:** Amazon Web Services (AWS)
- **Compute:** Amazon EC2
- **CI/CD Tool:** Jenkins
- **Version Control:** Git, GitHub
- **Build Tool:** Maven / npm
- **Web Server:** Apache / Nginx
- **Monitoring:** CloudWatch

---

## 🏗️ Architecture

```
User
  ↓
Browser
  ↓
EC2 Instance
  ├── Jenkins
  ├── Application Server
  └── Database
```

---

## ⚙️ Features

- Automated CI/CD pipeline using Jenkins
- Code versioning with GitHub
- Application deployment on AWS EC2
- Build and test automation
- Secure access using SSH and security groups
- Scalable cloud infrastructure

---

## 🚀 CI/CD Pipeline (Jenkins)

1. Developer pushes code to GitHub
2. Jenkins job is triggered via webhook
3. Jenkins pulls the latest code
4. Build and tests are executed
5. Application is deployed to EC2
6. Application is verified post-deployment

---

## 🧪 Jenkins Pipeline Stages

- Checkout Source Code
- Build Application
- Run Tests
- Deploy to EC2
- Post-build verification

---

## ☁️ AWS EC2 Setup

- EC2 instance launched using Amazon Linux
- Security group configured for:
  - SSH (22)
  - HTTP (80)
  - Jenkins (8080)
- Jenkins installed and configured
- Application deployed on the same EC2 instance

---

## 📂 Project Structure

```
devops-car-rental/
├── src/
├── scripts/
├── Jenkinsfile
├── README.md
└── pom.xml / package.json
```





---

## 📈 Future Enhancements

- Dockerizing the application
- Blue-Green deployments
- Auto Scaling with Load Balancer
- Migration to Kubernetes

---

## 📄 License

This project is licensed under the **MIT License**.
