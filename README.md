# Spring Boot Student CRUD Application

A RESTful CRUD application built using Spring Boot that performs Create, Read, Update, and Delete operations for student records. This project demonstrates the implementation of REST APIs using Spring Boot architecture with layered design including Controller, Service, Repository, and Model layers.

## 🚀 Features

- Add new student records
- View all students
- Get student details by ID
- Update student information
- Delete student records
- RESTful API implementation
- Layered architecture (Controller → Service → Repository)
- Database integration using Spring Data JPA

## 🛠 Tech Stack

- Java
- Spring Boot
- Spring Data JPA
- Maven
- MySQL
- REST API
- Hibernate
- VS Code / IntelliJ IDEA

## 📂 Project Structure

```
Spring-Boot/
│── src/main/java
│   ├── controller
│   │    └── StudentController.java
│   ├── service
│   │    └── StudentService.java
│   ├── repository
│   │    └── StudentRepository.java
│   ├── model
│   │    └── Student.java
│   └── StudentCrudApplication.java
│
│── src/main/resources
│   └── application.properties
│
└── pom.xml
```

## ⚙️ Setup & Installation

### Clone Repository

```bash
git clone https://github.com/lucifer55555555/Spring-Boot.git
cd Spring-Boot
```

### Configure Database

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Run Project

Using Maven:

```bash
mvn spring-boot:run
```

Application runs on:

```bash
http://localhost:8080
```

## API Endpoints

### Get All Students

```http
GET /student
```

### Get Student By ID

```http
GET /student/{id}
```

### Add Student

```http
POST /student
```

Request Body:

```json
{
    "name":"John",
    "email":"john@example.com",
    "course":"CSE"
}
```

### Update Student

```http
PUT /student/{id}
```

### Delete Student

```http
DELETE /student/{id}
```

## Architecture

```text
Client
   ↓
Controller Layer
   ↓
Service Layer
   ↓
Repository Layer
   ↓
MySQL Database
```

## Future Enhancements

- Swagger API documentation
- Validation support
- Exception handling
- Authentication & Authorization
- Docker deployment

## Author

Pratham Chandpurkar
