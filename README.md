🚀 Employee Management Backend
Spring Boot + Maven + Eclipse Project

This repository contains the backend service for the Employee Management System, built using Spring Boot, Maven, Hibernate, and MySQL.
The project is fully compatible with Eclipse IDE and follows a clean, modular architecture.

⭐ Features

✔ CRUD operations for employees

✔ REST APIs with Spring Boot

✔ Integrated with MySQL using Hibernate

✔ Global CORS enabled for frontend communication

✔ Layered architecture (Controller → Service → Repository)

✔ Fully runnable inside Eclipse as a Maven project

🛠️ Technologies Used
Layer	Technology
IDE	Eclipse
Backend	Spring Boot
ORM	Hibernate / JPA
Database	MySQL
Build Tool	Maven
Language	Java (17 recommended)
📁 Project Structure
Employee-Mangement-Backend
│── src/main/java
│    └── com.spec
│         ├── controller
│         ├── service
│         ├── repository
│         ├── entities
│         └── EmployeeManagementBackendApplication.java
│
│── src/main/resources
│    └── application.properties
│
│── pom.xml

🗄️ Database Setup (MySQL)
1. Create the database:
CREATE DATABASE employee_db;

2. Configure application.properties:
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

▶️ Import & Run in Eclipse (IMPORTANT)
Step 1: Open Eclipse

Go to:

File → Import → Maven → Existing Maven Project

Step 2: Select the backend project folder:
Employee-Mangement-Backend

Step 3: Let Maven download all dependencies
Step 4: Run the application

Right-click:

EmployeeManagementBackendApplication → Run As → Java Application


If you have Spring Tools, choose:

Run As → Spring Boot App

🌐 API Endpoints
Base URL
http://localhost:8080/employee

📌 Get All Employees
GET /employee

📌 Get Employee by ID
GET /employee/{id}

📌 Add Employee
POST /employee

📌 Update Employee
PUT /employee/{id}

📌 Delete Employee
DELETE /employee/{id}

⚙️ CORS

Frontend can connect because of:

@CrossOrigin(origins = "*")

🛠️ Build & Run Using Maven (Optional)
Build project:
mvn clean install

Run project:
mvn spring-boot:run
