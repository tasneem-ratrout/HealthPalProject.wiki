# Features & API Endpoints
## 🔐 Authentication
* 🔵 POST /api/v1/auth/register – Register a new user
* 🔵 POST /api/v1/auth/login – Log in and receive JWT
* 🟢 GET /api/v1/auth/me – Get authenticated user info

## 🩺 Remote Medical Consultations
👨‍⚕️ Doctors & Specialties
* 🟢 GET /api/v1/doctors/specialties – Get all available medical specialties
* 🟢 GET /api/v1/doctors/by-specialty/:specialty – Get doctors filtered by specialty

📅 Appointment Management
* 🔵 POST /api/v1/appointments – Create a new appointment between patient and doctor
* 🟢 GET /api/v1/appointments – Retrieve appointment details for the logged-in user or doctor
* 🟠 PUT /api/v1/appointments/:id/status – Update appointment statu

💬 Messaging
* 🔵 POST /api/v1/messages – Send a message in an active consultation session
* 🟢 GET /api/v1/messages – Retrieve all messages between patient and doctor

## 💗 Medical Sponsorship

🧾 Patient Case Management
* 🔵 POST /api/v1/patient-cases – Create a new patient case for sponsorship
* 🟢 GET /api/v1/patient-cases – Retrieve all registered patient cases

💰 Donations & Receipts
* 🔵 POST /api/v1/donations/:caseId – Donate to a specific medical case
* 🟢 GET /api/v1/donations/my – Retrieve logged-in donor’s donations
* 🔵 POST /api/v1/receipts – Add receipt for a completed donation
* 🟢 GET /api/v1/receipts/case/:caseId – View receipts associated with a case

👤 Patient Information & Feedback
* 🟢 GET /api/v1/patients/:id/profile – View detailed patient profile
* 🟢 GET /api/v1/patients/:id/feedback – View feedback for a specific patient
* 🔵 POST /api/v1/feedback – Add feedback about a treatment or sponsorship

🩺 Medical History
* 🔵 POST /api/v1/medical-history – Add patient’s medical history record
* 🟢 GET /api/v1/medical-history/:patientId – Retrieve full medical history of a patient
* 🟣 PATCH /api/v1/patient-consent/:id – Update or revoke patient’s medical consent

📊 Transparency & Reporting
* 🟢 GET /api/v1/sponsorship/transparency-dashboard – View transparency dashboard showing donations, receipts, and treatment updates

## 💊 Medication & Equipment Coordination
## 🏢 Admin Panel
## 📚 Guides
## 🤝 NGO & Missions
## 🚨 Alerts
## 🧠 Workshops & Education Sessions
## 💬 Chatting & Support Groups
## 🗣️ Feedback
## 🔔 Notifications


