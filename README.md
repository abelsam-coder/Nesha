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

## 🏁 Conclusion

The **E-Test System** serves as a complete web-based solution for academic demonstrations or learning full-stack Flask development. It covers the full cycle of modern web apps: authentication, database management, complex logic, and administrative control.
