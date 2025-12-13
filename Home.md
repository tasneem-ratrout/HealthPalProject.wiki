# Welcome to HealthPal Project Wiki 🩺

<img src="https://github.com/user-attachments/assets/24cdc815-6c41-40ba-88cf-9b50d7901755" width="350" />

# Overview
HealthPal is a RESTful API platform designed to support the Palestinian healthcare ecosystem.  
The system provides secure and efficient management for patient cases, medical appointments, medical missions, medical aid, donations, support groups, workshops, and NGO operations.

It connects patients, doctors, NGOs, donors, and admins through one unified backend system to improve coordination, transparency, and access to healthcare services.

# Project Architecture – Layered Structure

HealthPal follows a layered architecture for clear separation of concerns:

 0️⃣Routing Layer (Routes):

Organizes all API endpoints and connects them to the appropriate controllers.  
**Technologies:** Express.js Router, Middleware (auth.js, authorizeRole.js).


 1️⃣Presentation Layer (Controllers):

Manages user requests and responses using REST API endpoints.  
**Technologies:** Express.js Controllers.


 2️⃣Business Logic Layer (Services & Utilities):

Handles the main logic of the system (appointments workflow, medical cases, missions, donations, notifications, etc.).  
**Technologies:** Node.js modules, Cron Jobs, Socket real-time services, Custom utility functions.


 3️⃣Data Access Layer (MySQL):

Handles all interactions with the database, including CRUD operations for users, patient cases, donations, missions, and inventory.  
**Technologies:** MySQL, mysql2 package, SQL queries.


 4️⃣Security Layer (Authentication & Authorization):

Ensures secure access to the system using JWT-based authentication and role-based authorization.  
**Technologies:** JWT, bcrypt password hashing, Express middleware (auth.js, authorizeRole.js).


# Why Node.js?

Node.js was chosen for the HealthPal backend due to its speed, scalability, and flexibility, which are essential for building a large healthcare management system that serves patients, doctors, NGOs, donors, and admins in real time.


 ⚡ 1. High Performance & Fast Response

Node.js uses a non-blocking, event-driven architecture, which makes it ideal for handling many requests at the same time—perfect for a healthcare platform with continuous appointments, donations, and mission updates.


 🔄 2. Real-Time Communication Support

HealthPal includes real-time features such as:
- Live notifications  
- Chat/messages  
- Updates for missions, alerts, and support groups  

Node.js works seamlessly with WebSockets, making real-time interactions smooth and efficient.


 🛠️ 3. Easy to Build Modular and Scalable Systems

Node.js allows clean separation of features (appointments, donations, missions, workshops, alerts...).  
Each module can grow independently without affecting the rest of the system—great for future expansions.


 🔐 4. Strong Security Integration

Node.js supports secure authentication methods such as:
- JWT (JSON Web Tokens)
- Password hashing using bcrypt
- Role-based access controls

Perfect for protecting sensitive healthcare data.


 🧩 5. Rich Ecosystem of Packages

With npm, developers can easily integrate libraries such as:
- **mysql2** (database connections)  
- **jsonwebtoken** (security)  
- **bcrypt** (password hashing)  
- **express** (API routing)  

This speeds up development and reduces complexity.


 🚀 6. Excellent for RESTful API Development

Express.js makes it simple to:
- Structure routes  
- Build controllers  
- Handle middleware  
- Manage a clean API architecture  

Exactly what HealthPal needs.


 👨‍💻 7. Easy Team Collaboration & Rapid Development

Because Node.js uses JavaScript, the team can:
- Develop faster  
- Understand each other's code easily  
- Maintain the system with less complexity  

This is especially useful in team-based graduation projects.


 📈 8. Scalable for Future Healthcare Needs

The platform can grow to include:
- More roles  
- More medical services  
- Mobile applications  
- Heavy workloads (thousands of users)

Node.js ensures the backend remains fast and scalable.


# 👥 Roles

🧑‍⚕️ **Doctor**  
Manages medical profiles, reviews cases, handles appointments, and provides diagnoses for patients.

👤 **Patient**  
Creates an account, books appointments, requests medical assistance, and views personal medical history.

🏥 **NGO**  
Manages medical missions, distributes medical aid, oversees patient cases, and coordinates with doctors.

💰 **Donor**  
Provides financial or medical donations, views campaigns, and monitors donation impact and receipts.

🛠️ **Admin**  
Has full system control, manages users, cases, appointments, donations, alerts, and overall platform operations.



# System Requirements

HealthPal requires the following tools and versions to ensure smooth setup and development:

- **Node.js 22.20.0** — Backend runtime environment.
- **npm 10.9.3** — Package manager for installing project dependencies.
- **MySQL / MariaDB (via XAMPP)** — Database system used to store all healthcare-related data.
- **Postman 10+** — Used for API testing and documentation.
- **Visual Studio Code** — Recommended IDE for development.
- **Git & GitHub** — Version control and collaboration tools.


# Technologies and Versions

The following technologies and libraries are used in the HealthPal backend:

- **Node.js:** 22.20.0  
- **npm:** 10.9.3  
- **Express.js:** 5.1.0 (Core framework for building REST APIs)  
- **MySQL / MariaDB:** XAMPP default version (Database engine)  
- **mysql2:** 3.15.3 (Database driver for Node.js)  
- **jsonwebtoken (JWT):** 9.0.2 (Secure authentication & access tokens)  
- **bcrypt:** 6.0.0 (Password hashing for user accounts)  
- **dotenv:** 17.2.3 (Environment variable configuration)  
- **cors:** 2.8.5 (Handling cross-origin requests)

# 📊 UML Diagram

![uml_page-0002](https://github.com/user-attachments/assets/bba21ca7-2304-4a6f-b1bd-b137b752272d)

# 📝 API Documentation

You can access the full API documentation for HealthPal through our Postman public collection:

👉 **Postman Documentation:**  
[Click here to view the HealthPal API Documentation](https://documenter.getpostman.com/view/49378300/2sB3dPSqYe)



# 🎥 Demo
[Click here to view the demo](https://drive.google.com/drive/folders/1_xUnpkVqOWkdRebhPdOGfcqcLBzjyTM4)
