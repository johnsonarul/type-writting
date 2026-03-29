# Kiruthiga Typewriting Institute Management System

A comprehensive full-stack web application designed to manage and streamline the operations of a typewriting institute. Built with a modern **React (Vite) + Node.js (Express)** architecture, this system digitizes student enrollments, batch scheduling, typing practices, online tests, and fee management.

## 🚀 Features

* **Role-Based Dashboards:** Separate panels for Admins, Staff/Instructors, and Students.
* **Student Management:** Track student profiles, admissions, course assignments (English/Tamil), and batch completions.
* **Machine Allocation:** Efficient slot booking by keeping track of available typing machines and assigning them to active batches.
* **Typing Practice & Tests:** Monitor real-time progress for student typing practices (WPM, Accuracy) and conduct rigorous online tests.
* **Attendance System:** Easy tracking of student/staff check-ins and check-outs.
* **Fee Collection:** Generate invoices, record monthly tuition fees, and track payment histories.
* **Public Announcements & Achievements:** Keep everyone up to date with a central broadcasting system and celebrate student successes.

## 🛠️ Technology Stack

**Frontend:**
* React 19
* Vite (fast blazing build tool)
* React Router DOM for seamless navigation
* *Fully functional Single Page Application (SPA)*

**Backend:**
* Node.js & Express.js server
* MySQL (for robust relational data management)
* REST API endpoints

## 🏁 How to Run Locally

### 1. Database Setup
Ensure you have MySQL installed and running (e.g., via XAMPP).
```bash
cd server
node create_db.js
node setup_db.js  # This seeds default admin credentials and necessary tables
```

### 2. Running the Backend Server
```bash
cd server
npm install
npm start
```
*The backend will boot up typically on `http://localhost:5001/`.*

### 3. Running the Frontend Client
In a new terminal window:
```bash
cd client
npm install
npm run dev
```
*The React app will be served via Vite on `http://localhost:5173/`.*

## 🔐 Default Credentials
* **Admin Username:** `admin`
* **Admin Password:** `admin123`

## 📄 License
This project is proprietary and for Kiruthiga Typewriting Institute usage.
