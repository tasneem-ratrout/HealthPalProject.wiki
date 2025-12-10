# Features & API Endpoints
## 🔐 Authentication
* 🔵 POST /api/v1/auth/register – Register a new user
* 🔵 POST /api/v1/auth/login – Log in and receive JWT
* 🟢 GET /api/v1/auth/me – Get authenticated user info
## 🩺 Remote Medical Consultations
👨‍⚕️ Doctors & Specialties

* 🔵 POST /api/v1/doctors – Add a doctor profile (Admin only)
* 🟢 GET /api/v1/doctors – List all doctors
* 🟢 GET /api/v1/specialties – View available medical specialties
* 🟢 GET /api/v1/doctors/:id – Get doctor details

📅 Appointment Management

* 🔵 POST /api/v1/appointments – Book a medical consultation
* 🟠 PATCH /api/v1/appointments/:id – Update appointment status
* 🔴 DELETE /api/v1/appointments/:id – Cancel appointment
* 🟢 GET /api/v1/appointments/user/:id – Get user appointments

💬 Messaging

* 🔵 POST /api/v1/messages – Send message between doctor and patient
* 🟢 GET /api/v1/messages/:chatId – Retrieve chat conversation

## 💗 Medical Sponsorship
## 💊 Medication & Equipment Coordination
## 🏢 Admin Panel
## 📚 Guides
## 🤝 NGO & Missions
## 🚨 Alerts
## 🧠 Workshops & Education Sessions
## 💬 Chatting & Support Groups
## 🗣️ Feedback
## 🔔 Notifications


