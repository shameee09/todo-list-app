# 📝 To-Do List Application (MERN Stack)

A full-stack To-Do List Application developed using React, Node.js, Express, and MongoDB.
This application allows users to create, update, view, and delete tasks with persistent storage.

---

## 🚀 Features

* ➕ Add new tasks
* 📋 View all tasks
* ✏️ Update existing tasks
* ❌ Delete tasks
* 💾 Data stored in MongoDB
* 🔄 REST API integration

---

## 🛠️ Tech Stack

* **Frontend:** React.js
* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose)
* **API:** RESTful services

---

## 📂 Project Structure

### Backend

* `server.js` → Express server and API routes
* MongoDB connection using Mongoose
* CRUD operations for todos

### Frontend

* `index.js` → React entry point
* React components for UI

---

## ⚙️ How to Run

### 🔹 Backend Setup

1. Navigate to backend folder:

   ```bash
   cd backend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start server:

   ```bash
   node server.js
   ```

👉 Server runs on:

```
http://localhost:8000
```

---

### 🔹 Frontend Setup

1. Navigate to frontend folder:

   ```bash
   cd frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start app:

   ```bash
   npm start
   ```

👉 App runs on:

```
http://localhost:3000
```

---

## 🔌 API Endpoints

* `POST /todos` → Create new task
* `GET /todos` → Get all tasks
* `PUT /todos/:id` → Update task
* `DELETE /todos/:id` → Delete task

---

## 🔥 Future Improvements

* Add authentication (login/signup)
* Improve UI design
* Add due dates and reminders
* Deploy to cloud

