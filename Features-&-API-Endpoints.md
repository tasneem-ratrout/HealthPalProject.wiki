# Features & API Endpoints
##  Authentication
* 🔵 POST /api/v1/auth/register – Register a new patient
* 🔵 POST /api/v1/auth/login – Log in and receive JWT
* 🟢 GET /api/v1/auth/me – Get authenticated user info

## Remote Medical Consultations

Doctors & Specialties


* 🟢 GET /api/v1/doctors/specialties – Get all available medical specialties
* 🟢 GET /api/v1/doctors/by-specialty/:specialty – Get doctors filtered by specialty

Appointment Management

* 🔵 POST /api/v1/appointments – Create a new appointment between patient and doctor
* 🟢 GET /api/v1/appointments – Retrieve appointment details for the logged-in user or doctor
* 🟠 PUT /api/v1/appointments/:id/status – Update appointment statue

Messaging

* 🔵 POST /api/v1/messages – Send a message in an active consultation session
* 🟢 GET /api/v1/messages – Retrieve all messages between patient and doctor

## Medical Sponsorship

 Patient Case Management

* 🔵 POST /api/v1/patient-cases – Create a new patient case for sponsorship
* 🟢 GET /api/v1/patient-cases – Retrieve all registered patient case

 Donations & Receipts

* 🔵 POST /api/v1/donations/:caseId – Donate to a specific medical case
* 🟢 GET /api/v1/donations/my – Retrieve logged-in donor’s donations
* 🔵 POST /api/v1/receipts – Add receipt for a completed donation
* 🟢 GET /api/v1/receipts/case/:caseId – View receipts associated with a case

 Patient Information & Feedback

* 🟢 GET /api/v1/patients/:id/profile – View detailed patient profile
* 🟢 GET /api/v1/patients/:id/feedback – View feedback for a specific patient
* 🔵 POST /api/v1/feedback – Add feedback about a treatment or sponsorship

 Medical History

* 🔵 POST /api/v1/medical-history – Add patient’s medical history record
* 🟢 GET /api/v1/medical-history/:patientId – Retrieve full medical history of a patient
* 🟣 PATCH /api/v1/patient-consent/:id – Update or revoke patient’s medical consent

 Transparency & Reporting

* 🟢 GET /api/v1/sponsorship/transparency-dashboard – View transparency dashboard showing donations, receipts, and treatment updates

##  Medication & Equipment Coordination

 Inventory & Items

* 🔵 POST /api/v1/medical-aid/add-item – Add new medical item or equipment to the system
* 🟢 GET /api/v1/medical-aid/items – Display all available medical items in inventory

 Medical Aid Requests

* 🔵 POST /api/v1/medical-aid/request – Submit a new request for medical aid or supplies
* 🟠 PUT /api/v1/medical-aid/:id/status – Update the status of a medical aid request (e.g., pending, approved, rejected)
* 🟠 PUT /api/v1/medical-aid/:id/delivery – Update the delivery status (e.g., pending, in_delivery, delivered)
* 🟢 GET /api/v1/medical-aid/my-items – Retrieve all medical aid requests created by the logged-in NGO or user

## Admin Panel

 User Management

* 🔵 POST /api/v1/admin/users – Create a new user
* 🔴 DELETE /api/v1/admin/users/:id – Delete user by ID
* 🟠 PUT /api/v1/admin/users/:id – Update user information
* 🟣 PATCH /api/v1/admin/users/:id/status – Activate / Deactivate a user
* 🟢 GET /api/v1/admin/users – Retrieve all users
* 🟣 PATCH /api/v1/admin/users/reset-password – Reset user password
* 🟢 GET /api/v1/admin/users/search?query= – Search users by name, email, or role

 NGO Management

* 🟢 GET /api/v1/admin/ngos – Display all registered NGOs
* 🔵 POST /api/v1/admin/ngos/details – Add or update NGO details

 Medical Missions Management

* 🔵 POST /api/v1/admin/missions – Add new medical mission
* 🟠 PUT /api/v1/admin/missions/:id – Update mission details
* 🔴 DELETE /api/v1/admin/missions/:id – Delete a mission
* 🟢 GET /api/v1/admin/missions – Display all missions
* 🟢 GET /api/v1/admin/missions/search?keyword= – Search missions
* 🟣 PATCH /api/v1/admin/missions/:id/status – Change mission status

 Notification Management

* 🔵 POST /api/v1/admin/notifications – Create a new notification
* 🟢 GET /api/v1/admin/notifications – Retrieve all system notifications
* 🔴 DELETE /api/v1/admin/notifications/:id – Delete a notification

 Content Management

* 🔵 POST /api/v1/admin/posts – Add new health guide or content post
* 🟠 PUT /api/v1/admin/posts/:id – Update existing post
* 🔴 DELETE /api/v1/admin/posts/:id – Delete a post
* 🟢 GET /api/v1/admin/posts – Retrieve all posts
* 🟢 GET /api/v1/admin/posts/search?keyword= – Search content posts

 Patient Case Management

* 🟢 GET /api/v1/admin/cases – Retrieve all patient cases
* 🟠 PUT /api/v1/admin/cases/:id – Update patient case details or status
* 🔴 DELETE /api/v1/admin/cases/:id – Delete patient case

 Donation Management

* 🟢 GET /api/v1/admin/donations – Retrieve all donations
* 🔵 POST /api/v1/admin/donations – Add a new donation record
* 🔴 DELETE /api/v1/admin/donations/:id – Delete a donation
* 🟢 GET /api/v1/admin/donations/case/:caseId – View donations by case

 Reporting & Transparency

Reports

* 🟢 GET /api/v1/admin/reports/donations-summary – Donation summary report
* 🟢 GET /api/v1/admin/reports/patient-cases – Patient case statistics
* 🟢 GET /api/v1/admin/reports/ngos-activity – NGO activity report
* 🟢 GET /api/v1/admin/reports/missions – Medical mission report
* 🟢 GET /api/v1/admin/reports/users – System user report

Transparency

* 🟢 GET /api/v1/admin/transparency/financial-overview – Financial transparency overview
* 🟢 GET /api/v1/admin/transparency/donation-tracking – Track donation transparency
* 🟢 GET /api/v1/admin/transparency/fairness-report – Fairness and allocation report
* 🟢 GET /api/v1/admin/transparency/ngos – NGO transparency data

 Medical Aid & Inventory Management

Medical Aid

* 🔵 POST /api/v1/admin/medical-aid – Add medical aid item
* 🟢 GET /api/v1/admin/medical-aid – Retrieve all medical aids
* 🟣 PATCH /api/v1/admin/medical-aid/:id – Update medical aid details
* 🔴 DELETE /api/v1/admin/medical-aid/:id – Delete medical aid

Inventory

* 🔵 POST /api/v1/admin/inventory – Add inventory item
* 🟣 PATCH /api/v1/admin/inventory/:id – Update inventory item
* 🟢 GET /api/v1/admin/inventory – Retrieve all inventory items
* 🔴 DELETE /api/v1/admin/inventory/:id – Delete inventory item
* 🟢 GET /api/v1/admin/inventory/usage-report – Get inventory usage report

 Feedback Management

* 🟢 GET /api/v1/admin/feedback – Retrieve all feedback submitted by users or patients
* 🔴 DELETE /api/v1/admin/feedback/:id – Delete feedback

##  Guides

* 🔵 POST /api/v1/guides – Add new health or medical guide
* 🟢 GET /api/v1/guides – Retrieve all guides
* 🟢 GET /api/v1/guides/:id – Retrieve guide by ID
* 🟠 PUT /api/v1/guides/:id – Update guide
* 🔴 DELETE /api/v1/guides/:id – Delete guide
##  NGO & Missions

* 🔵 POST /api/v1/ngo/missions – Add new mission by NGO
* 🟠 PUT /api/v1/ngo/missions/:id – Update mission by NGO
* 🔵 POST /api/v1/ngo/medical-aid – Add medical aid item by NGO
* 🟣 PATCH /api/v1/ngo/medical-aid/:id – Update medical aid by NGO
* 🔵 POST /api/v1/ngo/inventory – Add inventory item by NGO
* 🟣 PATCH /api/v1/ngo/inventory/:id – Update inventory by NGO

##  Alerts

* 🔵 POST /api/v1/alerts – Add new public health alert
* 🟢 GET /api/v1/alerts – Retrieve all alerts
* 🟢 GET /api/v1/alerts/:id – Retrieve alert details by ID
* 🔴 DELETE /api/v1/alerts/:id – Delete alert

##  Workshops & Education Sessions

Workshops

* 🔵 POST /api/v1/workshops – Create new workshop
* 🟢 GET /api/v1/workshops – Show all workshops
* 🟢 GET /api/v1/workshops/:id – Show workshop details
* 🔴 DELETE /api/v1/workshops/:id – Delete workshop

Registration

* 🔵 POST /api/v1/workshops/register – Register for a workshop

Sessions

* 🟢 GET /api/v1/sessions/therapists – Show available therapists
* 🔵 POST /api/v1/sessions – Take or schedule a counseling session
* 🟢 GET /api/v1/sessions/my – Show user’s session histor

##  Chatting & Support Groups
Groups

* 🔵 POST /api/v1/groups – Create a new group
* 🟢 GET /api/v1/groups – Show all groups
* 🔵 POST /api/v1/groups/join – Join group
* 🔵 POST /api/v1/groups/send-message – Send message
* 🟢 GET /api/v1/groups/messages – View all messages
* 🔴 DELETE /api/v1/groups/messages/:id – Delete message
* 🟢 GET /api/v1/groups/members – Show group members

Chatting

* 🔵 POST /api/v1/chat/start – Start new chat
* 🟢 GET /api/v1/chat/messages – Get messages
* 🔵 POST /api/v1/chat/close – Close chat
* 🟢 GET /api/v1/chat/open-room – Check which chat is open
* 🔵 POST /api/v1/chat/send – Send message
* 🔵 POST /api/v1/chat/send-doctor – Doctor sends message

##  Drug Information

* 🟢 GET /api/v1/drugs/search?query= – Search for a drug by name or ingredient

##  Exercises

* 🟢 GET /api/v1/exercises – Get all exercises
* 🟢 GET /api/v1/exercises/search?keyword= – Search exercises by keyword

##  Appointment Overview

* 🟢 GET /api/v1/appointments – Retrieve all appointments

## 🚨 Emergency SOS

* 🔵 POST /api/v1/sos/trigger – Patient sends an SOS emergency alert

* 🟢 GET /api/v1/sos/:id/doctor – Doctor accepts or responds to the SOS request

## 🧾 Logs & Monitoring

* 🟢 GET /api/v1/wellness/daily-log – Retrieve daily log 

* 🟢 GET /api/v1/wellness/daily-log/severe – Retrieve daily log where the doctor was notified 

* 🟢 GET /api/v1/wellness/daily-log/day1 – Retrieve system log for Day 1

* 🟢 GET /api/v1/wellness/daily-log/day2 – Retrieve system log for Day 2

* 🟢 GET /api/v1/wellness/daily-log/day3 – Retrieve system log for Day 3

* 🟢 GET /api/v1/wellness/daily-log/day4 – Retrieve system log for Day 4

* 🟢 GET /api/v1/logs/summary/:id – Retrieve a summary of logs from the past 4 days
