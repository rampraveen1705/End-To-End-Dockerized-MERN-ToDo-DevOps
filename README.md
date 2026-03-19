# 🚀 End-To-End Dockerized MERN To-Do Application With DevOps Pipeline

## 📌 Project Overview
This project is a full-stack **MERN (MongoDB, Express, React, Node.js)** To-Do application that is fully containerized using Docker.  

It demonstrates how a modern web application can be built, containerized, and prepared for DevOps practices like CI/CD and infrastructure automation.

---

## 🧱 Tech Stack

### Frontend
- React.js
- Axios
- CSS

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)

### DevOps & Tools
- Docker & Docker Compose
- Jenkins (CI/CD pipeline setup)
- Terraform (Infrastructure setup - basic)
- Git & GitHub

---

## 🏗️ Architecture

This is a **three-tier application**:


Frontend (React)
↓
Backend (Node.js + Express)
↓
Database (MongoDB)


- Frontend communicates with backend via REST APIs  
- Backend handles business logic and database operations  
- MongoDB stores application data  

---

## ⚙️ Features

- Add new tasks ✅  
- Mark tasks as completed ✅  
- Delete tasks ✅  
- Persistent storage using MongoDB ✅  
- REST API integration ✅  
- Dockerized services ✅  

---

## 🐳 Docker Setup

### Prerequisites
- Docker installed
- Docker Compose installed

### Run the Application

```bash
docker-compose up --build
Access Application

Frontend → http://localhost:3000

Backend API → http://localhost:3500/api/tasks

📂 Project Structure
Application-Code/
 ├── backend/
 └── frontend/

Jenkins-Pipeline-Code/
Jenkins-Server-TF/
Kubernetes-Manifests-file/ (Future Use)

docker-compose.yaml 
