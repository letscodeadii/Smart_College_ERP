# Smart College ERP 🎓

A full-stack **microservices-based College ERP system** designed to automate and simplify academic and administrative operations of educational institutions.

The system provides separate access for **Administrators, Faculty Members, Students, and Parents**, allowing them to manage students, courses, attendance, marks, notifications, and other academic activities through a centralized platform.

---

# 🚀 Features

## Role-Based Modules

### 👨‍💼 Admin
- Manage students, faculty, courses, and academic data
- Monitor overall college activities
- Manage system users and permissions

### 👨‍🏫 Faculty
- Manage assigned courses
- Mark student attendance
- Upload and manage marks
- View student information

### 👨‍🎓 Student
- View profile details
- Check attendance records
- View marks and academic performance
- Receive notifications

### 👨‍👩‍👦 Parent
- Monitor student's attendance
- View academic performance
- Receive important notifications

---

# 🏗️ System Architecture

The application follows a **Microservices Architecture** with independent backend services communicating through API Gateway and service discovery.

```
                         React Frontend
                              |
                              |
                         API Gateway
                           :8080
                              |
        ------------------------------------------------
        |                    |                         |
 Eureka Server        College ERP Service     Notification Service
    :8761                  :8081                    :8082
                              |
                           MySQL
```

---

# 🛠️ Technology Stack

## Backend

- Java 17
- Spring Boot 3.2.0
- Spring Cloud 2023.0.0
- Spring Data JPA
- Spring Security
- Spring Kafka
- MySQL 8
- Maven Multi Module Project

### Microservices

- **Eureka Server**
  - Service discovery and registration

- **API Gateway**
  - Request routing
  - JWT authentication
  - CORS handling

- **College ERP Service**
  - Core business logic
  - Student, Faculty, Parent, Course, Attendance, Marks management

- **Notification Service**
  - Kafka consumer
  - Email notification handling


## Additional Libraries

- JWT Authentication  
  - jjwt 0.11.5

- Face Recognition Module
  - bytedeco javacv-platform 1.5.9

- API Documentation
  - Springdoc OpenAPI 2.3.0


---

# 💻 Frontend

Built using **React.js** with a responsive user interface.

### Technologies Used

- React 18
- Create React App
- React Router DOM 6
- Axios
- Recharts
- React Hot Toast
- React Webcam
- date-fns
- clsx

> Frontend is developed using JavaScript (No TypeScript).

---

# 📂 Project Structure

```
Smart-College-ERP

│
├── college-erp-backend
│
│   ├── eureka-server
│   │     └── Service Discovery Server
│   │
│   ├── api-gateway
│   │     ├── JWT Authentication
│   │     ├── Routing
│   │     └── CORS Configuration
│   │
│   ├── college-erp-service
│   │     ├── auth
│   │     ├── student
│   │     ├── faculty
│   │     ├── parent
│   │     ├── course
│   │     ├── attendance
│   │     ├── marks
│   │     ├── admin
│   │     ├── face
│   │     └── common
│   │
│   └── notification-service
│         └── Kafka Consumer + Email Service
│
│
└── college-erp-frontend
    │
    └── src
        ├── components
        ├── context
        ├── hooks
        ├── pages
        └── services
```

---

# 🔐 Security Implementation

- JWT-based authentication
- Role-Based Access Control (RBAC)
- Secure API Gateway filtering
- Protected routes using JWT validation

Authentication flow:

```
User Login
    |
    |
JWT Token Generated
    |
    |
API Gateway Validation
    |
    |
Microservice Request Processing
```

---

# 📨 Notification System

The application uses **Apache Kafka** for asynchronous communication.

Example:

```
College ERP Service
          |
          |
       Kafka Topic
          |
          |
Notification Service
          |
          |
        Email
```

Kafka runs using **KRaft mode without Zookeeper**.

---

# 🤖 Face Recognition Attendance

The ERP includes an AI-based face recognition module for automated attendance management.

Technology used:

- JavaCV
- Bytedeco OpenCV Platform

Benefits:

- Reduces manual attendance work
- Improves attendance accuracy
- Provides faster student verification

---

# ⚙️ Running the Project

## Backend

Navigate to backend folder:

```bash
cd college-erp-backend
```

Build the project:

```bash
mvn clean package
```

Run tests:

```bash
mvn test
```

---

## Run Complete Backend Using Docker

Start all services:

```bash
docker-compose up -d
```

Services started:

| Service | Port |
|---|---|
| Eureka Server | 8761 |
| API Gateway | 8080 |
| ERP Service | 8081 |
| Notification Service | 8082 |
| MySQL | 3306 |
| Kafka | 9092 |

Stop containers:

```bash
docker-compose down -v
```

---

# Frontend Setup

Navigate to frontend:

```bash
cd college-erp-frontend
```

Install dependencies:

```bash
npm install
```

Start development server:

```bash
npm start
```

Frontend runs on:

```
http://localhost:3000
```

Build production version:

```bash
npm run build
```

---

# 📌 Development Guidelines

## Backend

- Follow package-by-feature architecture
- Use constructor-based dependency injection
- Avoid field injection
- DTO-based request/response handling
- Validate requests using Jakarta Validation

Example structure:

```
student
 ├── controller
 ├── dto
 ├── entity
 ├── repository
 └── service
```

---

## Frontend

- Functional React components
- React Hooks
- Centralized API services
- Context API for authentication
- Domain-based API modules

Example:

```
services/api.js

studentAPI
authAPI
facultyAPI
```

---

# 🗄️ Database

Database:

```
MySQL 8
```

Schemas:

```
erp_main
erp_notifications
```

Database configuration:

- Hibernate DDL Auto Update
- DataSeeder for initial data

No migration framework is used.

---

# 📖 API Documentation

Swagger documentation is available through:

```
/swagger-ui/index.html
```

---

# 📦 Maven Information

Project:

```
com.erp:college-erp-parent:2.0.0
```

Multi-module Maven structure:

```
college-erp-backend
 |
 ├── eureka-server
 ├── api-gateway
 ├── college-erp-service
 └── notification-service
```

---

# 👨‍💻 Author

**Aditya Singh**

Computer Science Engineer  
Full Stack Developer | Java | Spring Boot | React

---

# ⭐ Future Enhancements

- Mobile application support
- Advanced analytics dashboard
- Cloud deployment
- Real-time chat between faculty and students
- AI-based performance prediction

---

# 📄 License

This project is developed for educational and learning purposes.
