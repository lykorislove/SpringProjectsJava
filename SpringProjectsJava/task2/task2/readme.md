Task 2 – Spring Boot REST API

This project was developed as part of Task 2.
It is a RESTful API built with Spring Boot, designed to perform basic CRUD operations for product management.

Technologies

Java

Spring Boot

Spring Web

Spring Data JPA

H2 Database

Swagger / OpenAPI

Application startup

The application is launched by running the Task2Application class.
After startup, Spring Boot automatically runs an embedded web server on port 8080.

Swagger UI

Swagger UI is used for API documentation and for testing the available endpoints.

Swagger UI can be accessed at:
http://localhost:8080/swagger-ui/index.html

API endpoints

The following REST endpoints are available in the application:

POST /api/v1/products – create a product

GET /api/v1/products – retrieve all products

GET /api/v1/products/{id} – retrieve a product by ID

PUT /api/v1/products/{id} – update a product

DELETE /api/v1/products/{id} – remove a product by ID

Exception handling

When a product with the specified ID is not found, the application responds with HTTP 404 Not Found along with an error message.

Database

The application uses an H2 in-memory database, which is initialized automatically when the application starts.

H2 console is available at:
http://localhost:8080/console

Database configuration:

JDBC URL: jdbc:h2:mem:testdb

Screenshots

The repository contains screenshots demonstrating:

project structure

application startup

Swagger UI usage

execution of CRUD operations

database records displayed in the H2 console