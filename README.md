# 🏦 Goldencat Bank - Dockerized Banking Application

A full-stack banking application built with Spring Boot, MySQL, Thymeleaf, and Docker. This project allows users to register, log in securely, manage their bank accounts, deposit funds, withdraw money, transfer money between users, and view complete transaction history.

---
<img width="1920" height="1020" alt="Screenshot 2026-07-31 154850" src="https://github.com/user-attachments/assets/eba1fc60-9eee-4004-96db-b7fb0ff35f73" />


## 🚀 Features

### Authentication
- User Registration
- Secure Login
- Logout Functionality

### Account Dashboard
- View Current Balance
- View Account Details
- Personalized User Dashboard

### Banking Operations
- Deposit Money
- Withdraw Money
- Transfer Money Between Accounts

### Transaction Management
- Deposit History
- Withdrawal History
- Transfer In Records
- Transfer Out Records
- Timestamped Transactions

### Deployment
- Dockerized Application
- MySQL Database Integration
- Deployable on AWS EC2

---

## 🛠️ Tech Stack

### Backend
- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate

### Frontend
- Thymeleaf
- HTML
- CSS
- JavaScript

### Database
- MySQL

### DevOps
- Docker
- Docker Compose
- AWS EC2
- Maven

---

## 📂 Project Structure

```text
bankapp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   ├── resources/
│   │   │   ├── templates/
│   │   │   ├── static/
│   │   │   └── application.properties
│   └── test/
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

---

## 🔐 User Workflow

### 1. Register
Users can create a new account using the registration page.

### 2. Login
Users authenticate using their username and password.

### 3. Dashboard
After login, users can:
- View account details
- Check account balance
- Perform banking operations

### 4. Deposit Funds
Users can add money to their account.

### 5. Withdraw Funds
Users can withdraw money from their account.

### 6. Transfer Funds
Users can transfer money to another registered account.

### 7. Transaction History
Every transaction is recorded and displayed with:
- Transaction Type
- Amount
- Date & Time

---

## 🖥️ Screenshots

### Login Page

<img width="1920" height="1020" alt="Screenshot 2026-07-31 154715" src="https://github.com/user-attachments/assets/c4b015df-cfce-4896-8088-52a81ed37258" />


---

### Dashboard

<img width="1920" height="1020" alt="Screenshot 2026-07-31 154815" src="https://github.com/user-attachments/assets/b0cee557-acba-40ff-aeb4-e6a4de627998" />



---

### Deposit Money

<img width="1920" height="1020" alt="Screenshot 2026-07-31 154836" src="https://github.com/user-attachments/assets/c2dee004-87e5-4cad-9ac2-49586adc78f9" />

### Withdrawal Money

<img width="1920" height="1020" alt="Screenshot 2026-07-31 163810" src="https://github.com/user-attachments/assets/968d5190-5800-4b4e-a128-ecf204c0469b" />

---
### Transfer Money

<img width="1920" height="1020" alt="Screenshot 2026-07-31 163946" src="https://github.com/user-attachments/assets/91fa5a63-367b-4067-aff8-cd210ec4e042" />

---
### Transaction History

<img width="1920" height="1020" alt="Screenshot 2026-07-31 155059" src="https://github.com/user-attachments/assets/dc28f6ec-3570-45bf-9ad2-7b9666fa79ab" />


---

## 🐳 Docker Setup

### Build Image

```bash
docker build -t goldencat-bank .
```

### Run Container

```bash
docker run -p 8080:8080 goldencat-bank
```

### Access Application

```text
http://localhost:8080
```

---

## ☁️ AWS Deployment

The application can be deployed on an AWS EC2 instance using Docker.

Example:

```text
http://<EC2-PUBLIC-IP>:8080
```

---

## 🎯 Learning Objectives

This project demonstrates:

- Spring Boot Development
- Authentication & Authorization
- Database Integration using JPA/Hibernate
- Transaction Management
- Docker Containerization
- AWS Deployment
- MVC Architecture
- Full Stack Java Development

---

## 📈 Future Improvements

- REST API Support
- JWT Authentication
- Role-Based Access Control
- Email Notifications
- Account Statements (PDF)
- Kubernetes Deployment
- CI/CD Pipeline using GitHub Actions

---

## 👨‍💻 Author

Dinesh Khade

Java | Spring Boot | Docker | AWS | DevOps Enthusiast
