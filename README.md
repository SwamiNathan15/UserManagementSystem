# 🔐 User Management System (MERN Backend)

## 📌 Overview

This project is a backend system for managing users securely. It provides functionality for user registration, login, authentication, authorization, and profile management using JWT.

---

## 🚀 Features

### 🔐 Authentication

* User Registration
* User Login
* Password Hashing using bcrypt
* JWT-based Authentication

### 🛡️ Authorization

* Role-based access control (User / Admin)
* Protected routes using middleware

### 👤 User Management

* Get user profile
* Update user details
* Secure password storage

---

## 🛠️ Tech Stack

* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose)
* **Authentication:** JWT, bcryptjs
* **Tools:** Postman, Git

---

## 📂 Project Structure

```id="u4l0h2"
backend/
│── config/
│── controllers/
│── middleware/
│── models/
│── routes/
│── server.js
│── .env
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash id="r9n1tw"
git clone <your-repo-link>
cd user-management-system/backend
```

### 2️⃣ Install dependencies

```bash id="t8v6xs"
npm install
```

### 3️⃣ Setup environment variables

Create a `.env` file and add:

```env id="j3k8zm"
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/user_management
JWT_SECRET=your_secret_key
```

### 4️⃣ Start MongoDB

```bash id="5a9k2q"
sudo systemctl start mongod
```

### 5️⃣ Run the server

```bash id="m2d7pl"
npm run dev
```

Server runs on:

```id="k8c1wx"
http://localhost:5000
```

---

## 📡 API Endpoints

### 🔐 Auth Routes

| Method | Endpoint           | Description       |
| ------ | ------------------ | ----------------- |
| POST   | /api/auth/register | Register new user |
| POST   | /api/auth/login    | Login user        |

---

### 👤 User Routes

| Method | Endpoint           | Description                     |
| ------ | ------------------ | ------------------------------- |
| GET    | /api/users/profile | Get user profile (Protected)    |
| PUT    | /api/users/profile | Update user profile (Protected) |

---

## 🔒 Security Features

* Password hashing using bcrypt
* JWT token-based authentication
* Protected routes using middleware
* Role-based authorization

---

## 🧠 Key Concepts Covered

* REST API development
* Authentication & Authorization
* Middleware usage
* Secure password handling
* MongoDB schema design

---

## 📌 Future Improvements

* Password reset functionality
* Email verification
* Account deletion
* Rate limiting & security enhancements

---

## 👨‍💻 Author

**Sanjay**

---

## 📜 License

This project is for educational purposes.
