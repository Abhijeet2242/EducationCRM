# 🎓 Education CRM Project

## 📌 Overview
The **Education CRM Project** is a Spring Boot and Maven-based CRM (Customer Relationship Management) application designed specifically for the education domain.  
It helps educational institutes manage **students, courses, employees, sales, feedback, and inquiries** in one centralized platform.

---

## 🚀 Features
- **User Management**
    - Register, login, manage profile
    - Ban/unban users
- **Course Management**
    - Add, update, delete courses
    - Assign courses to students
- **Inquiry & Follow-ups**
    - Record new inquiries
    - Schedule and manage follow-ups with students
- **Orders & Sales**
    - Track course purchases
    - Employee sales performance tracking
    - Visualize orders in charts
- **Feedback System**
    - Collect and manage student feedback

---

## 🏗️ Tech Stack
- **Backend**: Spring Boot
- **Database**: MySQL
- **ORM**: Spring Data JPA with Hibernate
- **Build Tool**: Maven
- **Architecture**: Layered (Controller → Service → Repository → Entity)

---

## 📂 Project Structure
- `controllers/` → Handle HTTP requests (Admin, User, Employee, Course, Orders, Feedback, etc.)
- `services/` → Business logic implementation
- `repositories/` → Data access using Spring Data JPA
- `entities/` → Database models (User, Employee, Course, Orders, Inquiry, etc.)
- `dto/` → Data Transfer Objects (PurchasedCourse)
- `api/` → REST API endpoints (Inquiry, FollowUps, Orders)

---

## 📡 REST APIs

### 🔹 User APIs
- `POST /users/register` → Register a new user
- `POST /users/login` → User login
- `GET /users/{id}` → Get user by ID
- `DELETE /users/{id}` → Delete user

### 🔹 Course APIs
- `GET /courses` → List all courses
- `POST /courses` → Add new course
- `PUT /courses/{id}` → Update course
- `DELETE /courses/{id}` → Delete course

### 🔹 Inquiry APIs
- `GET /inquiries` → Get all inquiries
- `POST /inquiries` → Add new inquiry
- `GET /inquiries/{id}` → Get inquiry by ID
- `DELETE /inquiries/{id}` → Delete inquiry

### 🔹 Follow-ups APIs
- `GET /followups` → Get all follow-ups
- `POST /followups` → Create follow-up
- `PUT /followups/{id}` → Update follow-up
- `DELETE /followups/{id}` → Delete follow-up

### 🔹 Orders APIs
- `GET /orders` → Get all orders
- `POST /orders` → Place new order
- `GET /orders/{id}` → Get order by ID

### 🔹 Feedback APIs
- `GET /feedback` → List all feedback
- `POST /feedback` → Submit feedback
- `DELETE /feedback/{id}` → Delete feedback

### 🔹 Employee APIs
- `GET /employees` → List all employees
- `POST /employees` → Add new employee
- `PUT /employees/{id}` → Update employee
- `DELETE /employees/{id}` → Delete employee

### 🔹 Sales & Reports APIs
- `GET /employee/sales/{id}` → Get sales info of an employee
- `GET /orders/chart` → Get orders chart data

---

## 📊 Database Entities
- `User`
- `Course`
- `Inquiry`
- `FollowUps`
- `Orders`
- `Employee`
- `EmployeeOrders`
- `Feedback`
- `BannedUsers`

---

## 📝 Future Enhancements
- Add **role-based authentication** using Spring Security + JWT
- Integrate **frontend** with React/Angular for better UI
- Add **email/SMS notifications** for inquiries and follow-ups
- Improve reporting with advanced charts and analytics

---

## 👨‍💻 Author
Developed by **Abhijeet Pundalik Dhopare**  
Microsoft Certified | Full Stack Developer | Cloud Enthusiast

