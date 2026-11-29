<<<<<<< HEAD:CLAUDE.md
# CLAUDE.md — Smart College ERP v2
=======
# Smart College ERP 🎓
>>>>>>> 56d059f051bdaa7f797ff134a569e6aa866e5f72:README.md

A full-stack **microservices-based College ERP system** developed to automate and simplify academic and administrative operations of educational institutions.

<<<<<<< HEAD:CLAUDE.md
## 1. Tech stack
- **Backend**: Java 17, Spring Boot 3.2.0, Spring Cloud 2023.0.0 (Netflix Eureka + Gateway), Spring Data JPA, Spring Security, Spring Kafka, MySQL 8. Maven multi-module (`com.erp:college-erp-parent:2.0.0`). **No Lombok.**
- Libs: jjwt 0.11.5 (JWT), bytedeco javacv-platform 1.5.9 (face recognition), springdoc-openapi 2.3.0 (Swagger).
- **Frontend**: React 18, Create React App (react-scripts 5), react-router-dom 6, axios, recharts, react-hot-toast, react-webcam, date-fns, clsx. **Plain JS, no TypeScript.**
- Kafka runs in KRaft mode (no Zookeeper). Orchestrated via Docker Compose.

## 2. Folder structure
- `college-erp-backend/` — Maven parent + 4 modules:
  - `eureka-server/` — service discovery (:8761)
  - `api-gateway/` — routing, CORS, JWT validation (:8080); `filter/JwtAuthFilter`, `util/JwtUtil`
  - `college-erp-service/` — all business logic (:8081, db `erp_main`). Package-by-feature under `com.erp.*`: `auth, student, faculty, parent, course, attendance, marks, admin, face`, plus `common` (config, dto, exception, util)
  - `notification-service/` — Kafka consumer + email (:8082, db `erp_notifications`)
- `college-erp-frontend/src/` — `components/` (common, layout), `context/AuthContext.jsx`, `hooks/`, `pages/` (admin, faculty, student, parent), `services/api.js`

## 3. Key commands
- Backend build: from `college-erp-backend/` run `mvn clean package`; tests `mvn test`.
- Run everything: from `college-erp-backend/` run `docker-compose up -d` (MySQL, Kafka, all 4 services). `docker-compose down -v` wipes data.
- Frontend: from `college-erp-frontend/` run `npm install`, `npm start` (dev :3000, proxies to :8080), `npm run build`, `npm test`.
- No linter is configured in this project.

## 4. Hard rules
- **Never add Lombok** — hand-write constructors, getters, and setters (see `ApiResponse.java`).
- RBAC is **not** annotation-based. Enforce it in controllers with `common/util/RoleGuard` (`requireAdmin`, `requireAnyRole`, `requireOwnerOrAdmin`), reading the `X-User-Role` / `X-Reference-Id` headers. `SecurityConfig` permits all — business services trust the gateway's `X-User-*` headers.
- Only `/api/auth/login` and `/api/auth/refresh-token` are public. Everything else goes through `JwtAuthFilter`.
- In `api-gateway/application.yml`, specific routes (e.g. `/api/notifications/**`) **must** be listed before the `/api/**` catch-all, or they hit the wrong service.
- Wrap every controller response in `ApiResponse.success(...)` / `ApiResponse.error(...)`.
- The `jwt.secret` in `api-gateway` and `college-erp-service` application.yml must stay identical.
- DB schema is `ddl-auto: update` (no migration tool); reference data is created by `common/config/DataSeeder`. Don't add Flyway/Liquibase.
- Frontend: call the API only through the domain objects in `services/api.js` (`studentAPI`, `authAPI`, …); never use raw axios in components. Tokens live in `localStorage` (`accessToken`, `refreshToken`, `user`).

## 5. Coding conventions
- Backend package-by-feature, each with `controller / dto / entity / repository / service` sub-packages.
- Constructor injection into `final` fields (no `@Autowired` on fields).
- DTOs are nested static classes per feature: `StudentDto.CreateRequest`, `.Response`, `.Summary`.
- Javadoc on controller methods states the allowed roles.
- Validate request bodies with `@Valid` + `jakarta.validation`.
- Frontend: functional components + hooks; `useAuth()` for auth state; named exports; API modules grouped by domain with arrow-function methods.
- Indentation: 4 spaces (Java), 2 spaces (JS/JSX).
=======
The system provides dedicated modules for **Administrators, Faculty Members, Students, and Parents** to manage student records, courses, attendance, marks, and notifications through a centralized platform.

---

# 🚀 Features

## Role-Based Modules

### 👨‍💼 Admin
- Manage students, faculty members, courses, and academic records
- Manage users and system access
- Monitor overall college activities

### 👨‍🏫 Faculty
- Manage assigned courses
- Mark student attendance
- Upload and manage marks
- View student academic details

### 👨‍🎓 Student
- View profile information
- Check attendance records
- View marks and academic performance
- Receive notifications

### 👨‍👩‍👦 Parent
- Monitor student's attendance
- View academic performance
- Receive important notifications

---

# 🏗️ System Architecture

The project follows a **Microservices Architecture** where different services handle specific responsibilities and communicate through API Gateway and Service Discovery.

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

## Microservices

### Eureka Server
- Service discovery and registration

### API Gateway
- Centralized request routing
- JWT authentication
- CORS handling

### College ERP Service

Handles the main business logic:

- Authentication
- Student management
- Faculty management
- Parent management
- Course management
- Attendance management
- Marks management
- Admin operations

### Notification Service

- Kafka consumer
- Email notification service

---

# 📚 Additional Libraries

- JWT Authentication  
  - jjwt 0.11.5

- API Documentation  
  - Springdoc OpenAPI 2.3.0

---

# 💻 Frontend Technology Stack

The frontend is developed using **React.js**.

### Technologies Used

- React 18
- Create React App
- React Router DOM 6
- Axios
- Recharts
- React Hot Toast
- date-fns
- clsx

> Frontend is developed using JavaScript (No TypeScript).

---

# 📂 Project Structure

```
Smart-College-ERP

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
│   │     └── common
│   │
│   └── notification-service
│         └── Kafka Consumer + Email Service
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

The application uses **JWT Authentication** and **Role-Based Access Control**.

Security Features:

- JWT-based login authentication
- API Gateway token validation
- Protected backend APIs
- Role-based authorization
- Secure communication between services

Authentication Flow:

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
ERP Microservice Request Processing
```

---

# 📨 Notification System

The project uses **Apache Kafka** for asynchronous communication.

Notification Flow:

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

Kafka is configured using **KRaft mode without Zookeeper**.

---

# ⚙️ Project Setup & Execution

## Backend Setup

Navigate to backend directory:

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

# 🐳 Running Using Docker Compose

Start all backend services:

```bash
docker-compose up -d
```

Available Services:

| Service | Port |
|---|---|
| Eureka Server | 8761 |
| API Gateway | 8080 |
| College ERP Service | 8081 |
| Notification Service | 8082 |
| MySQL | 3306 |
| Kafka | 9092 |

Stop services and remove data:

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

Create production build:

```bash
npm run build
```

---

# 📌 Development Guidelines

## Backend

- Follow package-by-feature architecture
- Use constructor injection
- Avoid field injection
- Use DTO-based request and response handling
- Validate requests using Jakarta Validation
- Maintain clean separation between Controller, Service, Repository, and Entity layers

Backend package structure:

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
- Context API for authentication
- Centralized API service handling
- Domain-based API modules

Example:

```
services/api.js

├── authAPI
├── studentAPI
├── facultyAPI
└── parentAPI
```

---

# 🗄️ Database Configuration

Database:

```
MySQL 8
```

Schemas:

```
erp_main
erp_notifications
```

Database Features:

- Hibernate DDL Auto Update
- Initial data creation using DataSeeder
- JPA-based database interaction

---

# 📖 API Documentation

Swagger UI:

```
/swagger-ui/index.html
```

---

# 📦 Maven Project Information

Group:

```
com.erp
```

Version:

```
2.0.0
```

Project Modules:

```
college-erp-backend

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
- Cloud deployment
- Advanced analytics dashboard
- Real-time communication between users
- AI-based academic insights

---

# 📄 License

This project is developed for educational and portfolio purposes.
>>>>>>> 56d059f051bdaa7f797ff134a569e6aa866e5f72:README.md
