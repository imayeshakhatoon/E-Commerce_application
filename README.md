# 🛒 E-Commerce Backend Application

A backend application built using **Java and Spring Boot**, focused on developing RESTful APIs, implementing layered architecture, and integrating database operations through hands-on development.

The project is being developed incrementally, starting with User Management APIs and database integration, with plans to expand into a complete E-Commerce backend system.

## 🛠️ Technology Stack

**Currently Used**

- Java 21
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- H2 Database
- REST APIs
- ResponseEntity
- Postman
- Git & GitHub
- Maven

**Planned Technologies**

- PostgreSQL
- Spring Boot Actuator
- Docker
- Docker Compose
- Microservices
- API Gateway

## ✅ Features Implemented

### User Management

- Create a new user
- Retrieve all users
- Retrieve a user by ID
- Update existing user details

### Backend Implementation

- RESTful API development using Spring MVC
- Layered architecture: Controller, Service, and Repository
- Constructor-based dependency injection
- Spring Data JPA and Hibernate integration
- H2 in-memory database configuration
- Repository operations using `JpaRepository`
- Automatic primary key generation
- HTTP response handling using `ResponseEntity`
- API testing using Postman

## 🔗 API Endpoints

**Base URL:** `/api/users`

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | Retrieve all users |
| GET | `/api/users/{id}` | Retrieve a user by ID |
| POST | `/api/users` | Create a new user |
| PUT | `/api/users/{id}` | Update user details |

## 🏗️ Application Architecture

The application follows a layered architecture to separate request handling, business logic, and database operations.

```text
              Client / Postman
                     |
                     v
               UserController
                     |
                     v
                 UserService
                     |
                     v
               UserRepository
                     |
                     v
                H2 Database
```

## 📂 Project Structure

```text
ecom-application/
│
├── src/
│   ├── main/
│   │   ├── java/com/app/ecom/
│   │   │   ├── EcomApplication.java
│   │   │   ├── User.java
│   │   │   ├── UserController.java
│   │   │   ├── UserService.java
│   │   │   └── UserRepository.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- JDK 21
- IntelliJ IDEA
- Maven
- Git

### Clone the Repository

```bash
git clone https://github.com/imayeshakhatoon/E-Commerce_application.git
cd E-Commerce_application
```

### Run the Application

1. Open the project in IntelliJ IDEA.
2. Import it as a Maven project.
3. Run `EcomApplication.java`.

The Spring Boot application will start locally.

## 🧪 API Testing

Postman is used to test the User Management APIs and verify HTTP responses.

The H2 Console is used to inspect database records during development.

## 🗺️ Development Roadmap

- [x] Project setup and configuration
- [x] User Management REST APIs
- [x] Spring Data JPA integration
- [x] H2 database integration
- [ ] Product Management APIs
- [ ] Shopping Cart functionality
- [ ] Order Management
- [ ] PostgreSQL integration
- [ ] Spring Boot Actuator and monitoring
- [ ] Docker and Docker Compose
- [ ] Microservices architecture
- [ ] API Gateway

## 📌 Project Status

**Currently in Development**

User Management APIs and H2 database integration have been implemented and tested. The next development phase will focus on Product Management APIs.

---

**Built with Java and Spring Boot | Learning by building, implementing, and testing.**
