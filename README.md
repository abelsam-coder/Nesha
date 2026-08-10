# 📝 E-Test Examination System

A robust, Flask-based web application designed to streamline the management of online examinations. This platform provides a secure environment for administrators to manage tests and for students to undergo digital assessments with instant feedback.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-Framework-black?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)

---

## 🚀 Overview

The **E-Test System** simplifies the examination process by allowing administrators to upload questions and manage students, while providing students with a seamless digital testing interface. It features automated scoring and comprehensive review capabilities.

---

## ✨ Key Features

### 👑 Administrative Features
- **User Management:** Add and manage student accounts and additional administrators.
- **Question Management:** Upload questions efficiently via a built-in JSON API.
- **Admin Dashboard:** Real-time statistics including total students, active tests, and completed exams.

### 🎓 Student Features
- **Secure Login:** Access the platform using a unique Student ID.
- **Digital Exams:** Take timed tests with a user-friendly interface.
- **Instant Results:** Receive automated scoring immediately upon submission.
- **Review Mode:** Revisit and review answers after completing an exam.

### 🛡️ System Core
- **Session-based Authentication:** Ensures secure access for all users.
- **Search Functionality:** Quickly find specific tests within the platform.

---

## 🛠️ Technology Stack

- **Backend:** Python 3.x, Flask
- **ORM:** Flask-SQLAlchemy
- **Migrations:** Flask-Migrate
- **Database:** MySQL (compatible with XAMPP)
- **Frontend:** HTML5, Jinja2 Templates

---

## 📂 Database Design

The system utilizes a relational database structure:
- **Students Table:** Stores usernames, emails, and unique user IDs.
- **Admin Table:** Stores administrative credentials and profile info.
- **Question Table:** Contains exam questions, multiple-choice options, correct answers, test titles, and time limits.
- **Test_Taken Table:** Tracks student attempts, scores, and exam results.

---

## ⚙️ Installation & Setup

Follow these steps to get the project running locally:

1. **Prerequisites:**
   - Install [Python 3.x](https://www.python.org/).
   - Install [XAMPP](https://www.apachefriends.org/) and ensure MySQL is running.

2. **Database Configuration:**
   - Open phpMyAdmin and create a database named `e_test`.

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Setup:**
   ```bash
   # Windows
   set FLASK_APP=app.py
   # Mac/Linux
   export FLASK_APP=app.py
   ```

5. **Database Migrations:**
   ```bash
   flask db init
   flask db migrate
   flask db upgrade
   ```

6. **Run Application:**
   ```bash
   python app.py
   ```
   Access the system at: `http://localhost:5000`

---


---

## 🖼️ System Screenshots Gallery

<table align="center">
  <tr>
    <td align="center"><img src="doc/home_page.png" width="450px;" alt="Landing Page"/><br /><sub><b>Landing Page</b></sub></td>
    <td align="center"><img src="doc/about_page.png" width="450px;" alt="About Page"/><br /><sub><b>About Page</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/tech_page.png" width="450px;" alt="Tech Stack"/><br /><sub><b>Technology Stack Overview</b></sub></td>
    <td align="center"><img src="doc/admin_login.png" width="450px;" alt="Admin Login"/><br /><sub><b>Admin Login Portal</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/admin_dashboard.png" width="450px;" alt="Admin Dashboard"/><br /><sub><b>Admin Dashboard & Stats</b></sub></td>
    <td align="center"><img src="doc/add_student.png" width="450px;" alt="Add Student"/><br /><sub><b>Student Registration</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/add_admin.png" width="450px;" alt="Add Admin"/><br /><sub><b>Admin Management</b></sub></td>
    <td align="center"><img src="doc/upload_test.png" width="450px;" alt="Upload Questions"/><br /><sub><b>Exam Creator (JSON API)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/exams.png" width="450px;" alt="Exams"/><br /><sub><b>Uploaded Exams Management</b></sub></td>
    <td align="center"><img src="doc/student_login.png" width="450px;" alt="Student Login"/><br /><sub><b>Student Login Portal</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/student_dashboard.png" width="450px;" alt="Student Dashboard"/><br /><sub><b>Student Progress Dashboard</b></sub></td>
    <td align="center"><img src="doc/student_exam.png" width="450px;" alt="Exam Library"/><br /><sub><b>Active Exam Library</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="doc/top_students.png" width="450px;" alt="Top Students"/><br /><sub><b>Global Rankings Leaderboard</b></sub></td>
    <td align="center"><img src="doc/top_student.png" width="450px;" alt="Top Student View"/><br /><sub><b>Detailed Student Rankings</b></sub></td>
  </tr>
</table>

## 🏁 Conclusion

The **E-Test System** serves as a complete web-based solution for academic demonstrations or learning full-stack Flask development. It covers the full cycle of modern web apps: authentication, database management, complex logic, and administrative control.

---

## 🔍 Technical Implementation Review

### Backend Architecture
The system is built using a functional approach with **Flask**, leveraging **Flask-SQLAlchemy** for ORM and **Flask-Migrate** for database versioning.

#### 🔐 Authentication & Security
- **Identity Generation:** Uses `uuid.uuid4()` to generate unique 6-digit numeric IDs for students and admins, ensuring collision-resistant identifiers.
- **Session Management:** Implemented via Flask's native `session` object to track `admin` and `student` states independently.
- **Access Control:** Decorator-like pattern used within routes to verify session existence before allowing access to dashboard and exam features.

#### 📊 Data Modeling
- **Relational Integrity:** Defines four core models: `Students`, `Admin`, `Question`, and `Test_Taken`.
- **Dynamic Exam Logic:** The `Question` model uses a `test_id` (UUID) to group individual questions into a cohesive exam entity.
- **Scoring Engine:** The `Test_Taken` model records individual question responses, allowing for granular post-exam review and relative score calculation.

#### 🔌 API & Integration
- **JSON Question Uploader:** A dedicated `/admin/upload_questions` POST endpoint allows bulk question ingestion from external JSON sources, returning structured status codes (201 for success, 400/500 for errors).

#### 🛠️ Core Endpoints & Logic
- **`@app.route('/get/<id>')`**: The heart of the examination engine. It dynamically renders questions for a specific `test_id` and processes multi-choice submissions.
- **`@app.route('/review/<test_id>')`**: A sophisticated review logic that maps student answers against the correct answers stored in the `Test_Taken` and `Question` tables.
- **Search System:** Uses SQLAlchemy's `ilike` for case-insensitive partial matches across exam titles and test IDs.

### 📁 Codebase Structure
```text
project_root/
├── app/
│   └── app.py           # Core logic, routes, and models
├── frontend/            # Jinja2 Templates (index, admin/, student/)
└── migrations/          # Database version control files
```

---

## 👤 Developer
**Abel Samuel**
- **Role:** Full-stack Developer
- **Stack:** Flask, SQLAlchemy, MySQL/SQLite
