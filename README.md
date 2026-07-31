# 🏦 Goldencat Bank - Dockerized Banking Application

A full-stack banking application built with Spring Boot, MySQL, Thymeleaf, and Docker. This project allows users to register, log in securely, manage their bank accounts, deposit funds, withdraw money, transfer money between users, and view complete transaction history.

---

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

<img width="100%" alt="Login Page" src="screenshots/login.png">

---

### Dashboard

<img width="100%" alt="Dashboard" src="screenshots/dashboard.png">

---

### Deposit Money

<img width="100%" alt="Deposit" src="screenshots/deposit.png">

---

### Transaction History

<img width="100%" alt="Transactions" src="screenshots/transactions.png">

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
