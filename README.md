# 🎓 Smart College ERP

A full-stack, microservices-based College ERP system developed to automate and simplify academic and administrative operations of educational institutions.

The platform provides dedicated modules for Administrators, Faculty Members, Students, and Parents to manage student records, courses, attendance, marks, and notifications through a centralized system.

---

## 🚀 Features

### 👨‍💼 Admin Module
- Manage students and faculty members.
- Manage courses and academic records.
- Manage users and system access.
- Monitor overall college activities.

### 👨‍🏫 Faculty Module
- Manage assigned courses.
- Mark and manage student attendance.
- Upload and manage student marks.
- View student academic details.

### 👨‍🎓 Student Module
- View personal profile information.
- Check attendance records.
- View marks and academic performance.
- Receive important notifications.

### 👨‍👩‍👦 Parent Module
- Monitor student's attendance.
- View academic performance.
- Receive important notifications.

---

## 🏗️ System Architecture

The project follows a **Microservices Architecture**, where independent services handle specific responsibilities and communicate through an API Gateway and Service Discovery.

```text
                       React Frontend
                             |
                             |
                       API Gateway
                          :8080
                             |
       -----------------------------------------------
       |                    |                        |
 Eureka Server       College ERP Service      Notification Service
    :8761                  :8081                     :8082
                             |
                           MySQL
```

### Microservices Overview

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service discovery and registration |
| API Gateway | 8080 | Routing, JWT validation and CORS |
| College ERP Service | 8081 | Core ERP business logic |
| Notification Service | 8082 | Kafka consumer and email notifications |
| MySQL | 3306 | Database |
| Kafka | 9092 | Asynchronous messaging |

---

## 🛠️ Technology Stack

### Backend
- Java 17
- Spring Boot 3.2.0
- Spring Cloud 2023.0.0
- Spring Data JPA
- Spring Security
- Spring Kafka
- Hibernate
- MySQL 8
- Maven Multi-Module Project

### Microservices
- **Netflix Eureka:** Service discovery and registration.
- **Spring Cloud API Gateway:** Centralized request routing.
- **College ERP Service:** Main business logic.
- **Notification Service:** Asynchronous notification processing.

### Additional Libraries

| Library | Version | Purpose |
|---|---|---|
| JJWT | 0.11.5 | JWT authentication |
| Springdoc OpenAPI | 2.3.0 | API documentation |
| JavaCV | 1.5.9 | Face recognition integration |

### Frontend
- React 18
- Create React App
- React Router DOM 6
- Axios
- Recharts
- React Hot Toast
- React Webcam
- date-fns
- clsx

**Frontend Language:** JavaScript (No TypeScript).

---

## 🔐 Security Implementation

The application implements JWT-based authentication and Role-Based Access Control (RBAC).

### Security Features
- JWT-based login authentication.
- API Gateway token validation.
- Protected backend APIs.
- Role-based authorization.
- Secure communication between services.
- Access control for Admin, Faculty, Student, and Parent roles.

### Authentication Flow

```text
       User Login
           |
           v
    JWT Token Generated
           |
           v
   API Gateway Validation
           |
           v
    JWT Authentication
           |
           v
  ERP Microservice Request
           |
           v
    Role-Based Validation
           |
           v
      API Response
```

---

## 📨 Notification System

The project uses **Apache Kafka** for asynchronous communication between the College ERP Service and Notification Service.

### Notification Flow

```text
     College ERP Service
              |
              v
         Kafka Topic
              |
              v
      Notification Service
              |
              v
       Email Notification
```

- Kafka handles asynchronous message processing.
- Notification Service consumes messages from Kafka.
- Spring JavaMailSender handles email delivery.
- Kafka runs in KRaft mode without Zookeeper.

---

## 📂 Project Structure

```text
Smart-College-ERP/
│
├── college-erp-backend/
│   │
│   ├── eureka-server/
│   │   └── Service Discovery Server
│   │
│   ├── api-gateway/
│   │   ├── JWT Authentication
│   │   ├── Routing
│   │   └── CORS Configuration
│   │
│   ├── college-erp-service/
│   │   └── src/main/java/com/erp/
│   │       ├── auth/
│   │       ├── student/
│   │       ├── faculty/
│   │       ├── parent/
│   │       ├── course/
│   │       ├── attendance/
│   │       ├── marks/
│   │       ├── admin/
│   │       ├── face/
│   │       └── common/
│   │           ├── config/
│   │           ├── dto/
│   │           ├── exception/
│   │           └── util/
│   │
│   └── notification-service/
│       └── Kafka Consumer + Email Service
│
└── college-erp-frontend/
    └── src/
        ├── components/
        ├── context/
        ├── hooks/
        ├── pages/
        │   ├── admin/
        │   ├── faculty/
        │   ├── student/
        │   └── parent/
        └── services/
            └── api.js
```

---

## ⚙️ Project Setup & Execution

### Prerequisites

Make sure you have installed:

- Java 17
- Maven
- Node.js and npm
- MySQL 8
- Docker and Docker Compose

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Smart-College-ERP
```

### 2. Backend Setup

Navigate to the backend directory:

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

### 3. Run Using Docker Compose

Start backend services and infrastructure:

```bash
docker-compose up -d
```

Stop services:

```bash
docker-compose down
```

To stop services and remove associated Docker volumes:

```bash
docker-compose down -v
```

**Note:** The `-v` option removes persistent database and service data.

### 4. Frontend Setup

Navigate to the frontend directory:

```bash
cd college-erp-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

Frontend URL:

```text
http://localhost:3000
```

Create a production build:

```bash
npm run build
```

---

## 🗄️ Database Configuration

**Database:** MySQL 8

### Database Schemas

| Database | Purpose |
|---|---|
| `erp_main` | Main College ERP operations |
| `erp_notifications` | Notification service data |

### Database Features
- Hibernate DDL Auto Update.
- Spring Data JPA integration.
- Initial reference data creation using `DataSeeder`.
- Separate databases for core ERP and notifications.

---

## 📖 API Documentation

API documentation is available through Swagger UI.

```text
http://localhost:8081/swagger-ui/index.html
```

---

## 📌 Development Guidelines

### Backend
- Follow package-by-feature architecture.
- Use constructor-based dependency injection.
- Avoid field injection.
- Use DTO-based request and response handling.
- Validate requests using Jakarta Validation.
- Maintain separation between Controller, Service, Repository, and Entity layers.
- Use `RoleGuard` for role-based authorization.
- Wrap controller responses using `ApiResponse`.

### Frontend
- Use functional React components and hooks.
- Manage authentication through React Context API.
- Use centralized API services.
- Organize API methods by domain.
- Use Axios through centralized API modules.

Example:

```text
services/api.js
    ├── authAPI
    ├── studentAPI
    ├── facultyAPI
    └── parentAPI
```

---

## 📦 Maven Project Information

| Property | Value |
|---|---|
| Group ID | `com.erp` |
| Artifact | `college-erp-parent` |
| Version | `2.0.0` |
| Packaging | Maven Multi-Module |
| Language | Java 17 |

### Maven Modules
1. eureka-server
2. api-gateway
3. college-erp-service
4. notification-service

---

## 👨‍💻 Author

**Aditya Singh**

Computer Science Engineer | Full Stack Developer

- Java
- Spring Boot
- Microservices
- React.js
- MySQL

---

## 🔮 Future Enhancements

- Mobile application support.
- Cloud deployment.
- Advanced analytics dashboard.
- Real-time communication between users.
- AI-based academic insights.

---

## 📄 License

This project is developed for educational and portfolio purposes.

---

⭐ If you find this project interesting, consider giving it a star!
