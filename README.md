# E-Commerce Backend Application

A backend application built using Java and Spring Boot, focused on developing REST APIs and implementing a layered architecture with Spring Data JPA and Hibernate.

The project is currently under development, with User Management and the initial Product Management module forming the current foundation.

## Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.1.2
- **Backend:** Spring MVC, REST APIs
- **Persistence:** Spring Data JPA, Hibernate
- **Database:** H2 (in-memory)
- **Build Tool:** Maven
- **Libraries:** Lombok
- **API Testing:** Postman
- **Version Control:** Git and GitHub

## Implemented Modules

### 1. User Management

- User entity and persistence layer
- User creation and retrieval API foundation
- Request and response DTOs
- User role enum
- Address entity and relationship
- Controller, Service, and Repository separation

### 2. Product Management — Initial Implementation

- Product entity
- Product Repository
- Product Service
- Product Controller foundation
- Product request and response DTOs
- Product attributes including name, description, price, category, stock quantity, and image URL
- Hibernate creation and update timestamps

*Product API functionality is still being developed and requires endpoint-level testing.*

## Project Architecture

The application follows a layered architecture:

```text
Client / Postman
       |
       v
Controller Layer
       |
       v
Service Layer
       |
       v
Repository Layer
       |
       v
Spring Data JPA / Hibernate
       |
       v
H2 Database
```

### Package Structure

```text
src/main/java/com/app/ecom/
│
├── controller/
│   ├── UserController.java
│   └── ProductController.java
│
├── service/
│   ├── UserService.java
│   └── ProductService.java
│
├── repository/
│   ├── UserRepository.java
│   └── ProductRepository.java
│
├── model/
│   ├── User.java
│   ├── Product.java
│   ├── Address.java
│   └── UserRole.java
│
├── dto/
│   ├── UserRequest.java
│   ├── UserResponse.java
│   ├── ProductRequest.java
│   ├── ProductResponse.java
│   └── AddressDTO.java
│
└── EcomApplication.java
```

## Testing and Verification

The project has been compiled and tested using Maven.

Verified so far:

- Maven build completed successfully.
- Spring Boot application context started successfully during testing.
- H2 database initialized.
- Hibernate generated the User, Product, and Address tables.
- Two JPA repository interfaces were detected.
- One test executed successfully with no failures.

These results verify the current build and application-context test. Individual API endpoints still need further testing.

## Getting Started

### Prerequisites

- Java 21
- Maven
- IntelliJ IDEA (recommended)
- Postman

### Clone the Repository

```bash
git clone https://github.com/imayeshakhatoon/E-Commerce_application.git
```

### Navigate to the Project

```bash
cd E-Commerce_application
```

### Run Tests

On Windows:

```powershell
.\mvnw.cmd test
```

### Run the Application

```powershell
.\mvnw.cmd spring-boot:run
```

## Database

The project currently uses an H2 in-memory database.

Database tables are generated through Hibernate based on the JPA entity mappings. Since the database is in-memory, its data is reset when the application restarts.

## Project Roadmap

- [x] Spring Boot project setup
- [x] User entity and repository foundation
- [x] User Management API foundation
- [x] H2 database integration
- [x] JPA and Hibernate integration
- [x] Layered package structure
- [x] Request and response DTOs
- [x] Initial Product Management implementation
- [x] Successful Maven test execution
- [ ] Complete and test Product APIs
- [ ] Shopping Cart module
- [ ] Order Management module
- [ ] PostgreSQL integration
- [ ] Exception handling and validation
- [ ] Spring Boot Actuator and monitoring
- [ ] Docker integration
- [ ] Microservices architecture

## Current Status

**In Progress**

This project is being developed incrementally to strengthen practical understanding of Java backend development, REST API design, Spring Boot, JPA, Hibernate, and database integration.

## Author

**Ayesha Khatoon**

GitHub: https://github.com/imayeshakhatoon
