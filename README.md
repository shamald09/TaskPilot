# TaskPilot

![MERN Stack](https://img.shields.io/badge/MERN-Stack-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

**TaskPilot** is a modern project management and team collaboration platform built using the **MERN stack (MongoDB, Express.js, React, Node.js)**.

TaskPilot helps users organize their workflow, manage tasks efficiently, track progress, and move tasks between different stages using an intuitive drag-and-drop interface.

## 🌟 Features

* **User Authentication** — Secure user registration, login, and logout using JWT with HttpOnly cookies.
* **Task Management** — Create, search, update, and delete tasks.
* **Drag-and-Drop Task Board** — Move tasks easily between **To Do**, **In Progress**, and **Done** columns.
* **Protected Routes** — Restricts access to authenticated sections of the application.
* **Optimistic Updates** — Provides fast and responsive UI updates using React Query.
* **Responsive UI** — Clean and modern interface designed for different screen sizes.

## 🛠️ Technologies Used

### Frontend

* **React** (v18.3.1)
* **Redux Toolkit**
* **React Router**
* **React Query**
* **React Hook Form**
* **Zod Validation**
* **React Beautiful DnD**
* **Axios**
* **Flowbite React**
* **React Toastify**

### Backend

* **Node.js** (v18.x)
* **Express.js** (v4.19.2)
* **MongoDB**
* **Mongoose**
* **JSON Web Token (JWT)**
* **Bcrypt.js**
* **Cookie Parser**

## 🏁 Getting Started Locally

### Prerequisites

Before running TaskPilot, make sure you have:

* **Node.js** v18.x or later
* **npm**
* **MongoDB** installed locally or a MongoDB Atlas database

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone YOUR_TASKPILOT_REPOSITORY_URL
```

Navigate into the project:

```bash
cd TaskPilot
```

## 🔧 Backend Setup

### 1. Navigate to the backend folder

```bash
cd backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend` folder:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
FRONTEND_BASE_URL=http://localhost:5173
```

> Never commit your `.env` file or database credentials to GitHub.

### 4. Start the backend server

```bash
npm start
```

The backend will run locally on the configured backend port.

## 💻 Frontend Setup

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

If you are currently inside the `backend` folder, use:

```bash
cd ../frontend
```

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file inside the `frontend` folder:

```env
VITE_BACKEND_BASE_URL=http://localhost:5000
```

### 3. Start the frontend

```bash
npm run dev
```

The application will be available at:

`http://localhost:5173`

## 📁 Project Structure

```text
TaskPilot/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

## 🔐 Environment Variables

### Backend

| Variable            | Description                            |
| ------------------- | -------------------------------------- |
| `MONGO_URI`         | MongoDB database connection string     |
| `JWT_SECRET`        | Secret key used for JWT authentication |
| `FRONTEND_BASE_URL` | URL of the frontend application        |

### Frontend

| Variable                | Description            |
| ----------------------- | ---------------------- |
| `VITE_BACKEND_BASE_URL` | URL of the backend API |

## 🚀 Running TaskPilot

Run the backend:

```bash
cd backend
npm start
```

Run the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Then visit:

`http://localhost:5173`

## 📄 License

This project is licensed under the **MIT License**.

If this project is based on or modifies an existing MIT-licensed project, retain the original copyright and license notice as required by the MIT License.
