# Backend Architecture
Our backend system follows a layered architecture inspired by the principles of MVC.
This structure separates responsibilities into clear layers, making the system easier to maintain, scale, and test.

*****Controller Layer*****

Handles incoming HTTP requests and prepares responses.
Controllers receive data from clients, call the appropriate logic, and return structured JSON outputs.
This layer keeps endpoints organized and free from heavy processing.

**Routes Layer**

Defines the REST API endpoints and maps each route to its corresponding controller.
The routes layer organizes the API into clear modules, ensuring a consistent and clean URL structure.
It also attaches middleware for authentication or validation when needed.

**Middleware Layer**

Executes logic before the request reaches the controller.
This includes authentication using JWT, authorization (checking user roles), data validation, and other cross-cutting concerns.
Middleware ensures that protected routes remain secure and that only authorized users can access specific resources.

**Database Layer**

Responsible for connecting the system to the MySQL database.
This layer manages database configuration, establishes the connection pool, and ensures efficient communication between the backend and the stored data.
It acts as the foundation for all data-related operations.

**Utilities Layer (Utils)**

Contains helper functions and shared utilities that support different parts of the backend.
This layer improves reusability and keeps code clean by avoiding repetition across controllers and services.

**Environment Configuration**

Sensitive configuration values such as the database connection, server port, and JWT secret keys are stored in the .env file.
This allows for flexible and secure environment-based settings.

**Server Initialization**

The backend is initialized through a central server file.
This file sets up the Express application, registers middleware, loads routes, connects to the database, and starts listening for incoming requests.
It acts as the entry point for the entire backend system.

**⭐ Additional Architectural Concepts Used**

* JWT-based authentication for secure user sessions

* RESTful API design for clean and predictable endpoints

* Modular feature-based structure (authentication, routes, middleware, utilities)

* Database connection pooling for efficient performance

* Separation of concerns to keep each part of the system isolated and easy to maintain

# Project Folder Structure
<img width="376" height="437" alt="لقطة شاشة 2025-12-09 235020" src="https://github.com/user-attachments/assets/207ebd53-f1f2-4f7c-8220-e432fbe1f11a" />

