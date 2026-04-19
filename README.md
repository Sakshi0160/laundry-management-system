# 🧺 Laundry Management System (AI-First)

> 🚀 A full-stack Laundry Order Management System built using an AI-first approach with React and Node.js to manage orders, billing, and operational insights.

---

## 📌 Overview

This project is a lightweight system designed for dry-cleaning stores to manage daily operations efficiently. It allows users to create orders, track their status, calculate billing, and view business insights through a dashboard.

The system was built by leveraging AI tools to accelerate development, debug issues, and improve code quality.

---

## ✨ Key Features

### 🧾 Order Management

* Create orders with:

  * Customer name & phone number
  * Multiple garments (shirt, pants, saree, etc.)
  * Quantity per item
* Automatic bill calculation
* Unique Order ID generation

---

### 🔄 Order Status Tracking

Each order follows a lifecycle:

* RECEIVED → PROCESSING → READY → DELIVERED
* Status can be updated dynamically

---

### 🔍 Search & Filter

* Search by:

  * Customer name
  * Phone number
* Filter by order status

---

### ❌ Delete Order

* Remove any order
* UI updates instantly with consistent state handling

---

### 📊 Dashboard Insights

* Total orders
* Total revenue
* Orders grouped by status

---

## 🛠️ Tech Stack

| Layer       | Technology                   |
| ----------- | ---------------------------- |
| Frontend    | React (Hooks, Axios, CSS)    |
| Backend     | Node.js, Express             |
| Storage     | In-memory (JavaScript array) |
| API Testing | Postman                      |
| AI Tools    | ChatGPT, GitHub Copilot      |

---

## ⚙️ Setup Instructions

### 🔹 1. Clone Repository

```bash id="c9l0b1"
git clone https://github.com/Sakshi0160/laundry-management-system.git
cd laundry-management-system
```

---

### 🔹 2. Backend Setup

```bash id="xk8w2p"
cd backend
npm install
node server.js
```

Backend runs at:

```id="l2k9va"
http://localhost:5000
```

---

### 🔹 3. Frontend Setup

```bash id="b3m4zn"
cd frontend
npm install
npm start
```

Frontend runs at:

```id="1p3cxt"
http://localhost:3000
```

---

## 📡 API Endpoints

| Method | Endpoint          | Description    |
| ------ | ----------------- | -------------- |
| POST   | /orders           | Create order   |
| GET    | /orders           | Get all orders |
| PUT    | /orders/:id       | Update status  |
| DELETE | /orders/:id       | Delete order   |
| GET    | /orders/dashboard | Dashboard data |

---

## 🤖 AI Usage Report (Core Requirement)

### 🔧 Tools Used

* ChatGPT (primary development assistant)
* GitHub Copilot (code suggestions)

---

### 💬 Sample Prompts

* “Build a Node.js Express API for a laundry management system with CRUD operations”
* “Create a React component to list and filter orders”
* “Fix network error between React frontend and Node backend”
* “Improve React code using useCallback and proper state handling”
* “Add delete functionality with backend route”

---

### 🤝 Where AI Helped

* Generated backend API structure
* Built React components (OrdersList, CreateOrder)
* Suggested improvements (useEffect, useCallback)
* Debugged API and async issues
* Improved code readability and structure

---

### ⚠️ Where AI Needed Fixes

| Issue                         | Fix                        |
| ----------------------------- | -------------------------- |
| Missing DELETE API            | Added manually             |
| Broken React structure        | Cleaned component logic    |
| Incorrect hook dependencies   | Fixed using useCallback    |
| UI inconsistency after delete | Reset state + refetch data |

---

### 🧠 Key Learnings

* Importance of validating AI-generated code
* Debugging async/await issues
* Managing React state effectively
* Writing production-like clean code

---

## ⚖️ Tradeoffs

* Used in-memory storage instead of database
* Basic UI (focused on functionality)
* No authentication implemented

---

## 🔮 Future Improvements

* Integrate MongoDB for persistence
* Add authentication system (login/signup)
* Implement pagination
* Enhance UI/UX design
* Add estimated delivery date feature
* Deploy application (Render / Vercel)

----

## 📦 Project Structure

```id="c6y0pz"
laundry-management-system/
│
├── backend/
├── frontend/
└── README.md
```

---

## 🌟 Final Note

This project demonstrates an AI-first development workflow where speed, iteration, and problem-solving were prioritized over perfection, aligning with real-world engineering practices.
