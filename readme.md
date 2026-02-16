# 📚 Learning Management System (MERN Stack)

A full-stack Learning Management System built using MongoDB, Express.js, React.js, and Node.js.  
This project was developed from scratch to implement secure authentication, course management, lecture handling, and subscription-based access control.

![LMS](https://res.cloudinary.com/dhwbyshmo/image/upload/v1695283699/project%20images/lms-home.png)

---

## 🚀 Key Features

- 🔐 JWT-based Authentication & Authorization
- 🔑 Secure Password Hashing using bcrypt
- 👤 User Profile Management
- 📚 Course Creation & Management (Admin)
- 🎥 Lecture Upload & Management
- 💳 Subscription & Payment Integration (Razorpay)
- 📊 Admin Dashboard with User Statistics
- 📧 Email-based Password Reset (Nodemailer)
- ☁ Cloud Media Storage (Cloudinary)

---

## 🏗 Project Architecture

The project follows a modular and scalable architecture:


The backend is structured using:
- MVC pattern
- Modular route handling
- Middleware-based authentication
- Centralized error handling

---

## 🔗 API Overview

### User Routes
- `POST /register`
- `POST /login`
- `GET /logout`
- `GET /me`
- `POST /reset`
- `POST /reset/:resetToken`
- `POST /change-password`
- `POST /update/:id`

### Course Routes
- `GET /courses`
- `POST /courses` (Admin)
- `GET /courses/:id`
- `PUT /courses/:id` (Admin)
- `DELETE /courses/:id` (Admin)

### Payment Routes
- `POST /subscribe`
- `POST /verify`
- `POST /unsubscribe`

---

## 🛠 Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB
- JWT
- bcrypt
- Cookie-Parser
- Multer
- Cloudinary
- Nodemailer
- Razorpay

### Frontend
- React.js
- Redux Toolkit
- React Router
- Tailwind CSS
- DaisyUI
- Chart.js

---

## ⚙ Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/niteeshpal12/learning-management-system.git
cd learning-management-system


2️⃣ Backend Setup
cd backend
npm install
npm start

3️⃣ Frontend Setup
cd client
npm install
npm run dev


Access at:
http://localhost:5173
## 🎯 Project Focus

This project demonstrates:

- Secure authentication implementation
- RESTful API design
- Role-based access control
- Payment integration workflow
- Scalable backend architecture
- Clean modular code structure

---

## 👨‍💻 Author

Niteesh Pal  
Aspiring Backend Developer | MERN Stack

