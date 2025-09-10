
# 🌟 LIFE-FLOW


A **full-stack application** using **Node.js**, **MongoDB**, and **Vite** for the client-side.
Powered by OpenAI APIs for AI-driven features.

---

## 🚀 Features

* User authentication with JWT
* MongoDB database integration
* Email notifications
* AI-powered content generation
* Fast client using Vite + React

---


## ⚙️ Setup Instructions

### 1️⃣ Create `.env` Files

#### **Server (`SERVER/.env`)**

```env
SERVER_PORT=5050
ACCESS_TOKEN_SECRET=snck3rj43kamacnskfj343fok3vn3rv
JWT_SECRET=59a002b363e810a2b37ab2a6d4c8529cec57d6f409f9e057071e8ac34a58f7f2a0200f27f90619909c2d529423cffa264ca8e66c451a0dc8204b7ed1e566b0db
MONGO_URI="mongodb+srv://lifeflow:Tq9eLSMiRzMkBfMF@lifeflow.crzlc.mongodb.net/?retryWrites=true&w=majority&appName=Lifeflow"
EMAIL_USER=shivamlifeflow07@gmail.com
EMAIL_PASS=owapmbtkbocwiyin
OPEN_AI_KEY="https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=AIzaSyD_WEa3QlJMWm1amdBuInf358KIUehL9Bk"
```

#### **Client (`CLIENT/.env`)**

```env
VITE_SERVER_URL="http://localhost:5050/lifeflow/api"
```

---

### 2️⃣ Install Dependencies

Open **two separate terminals** (one for client, one for server) and run:

```bash
# In both terminals
npm install
```

---

### 3️⃣ Start the Application

```bash
# Server terminal
npm run dev

# Client terminal
npm run dev
```

* Make sure the **server is running** before starting the client.
* Open your browser at `http://localhost:5173` (or the URL Vite provides).

---

## 📂 Project Structure

```
LIFE-FLOW/
├─ SERVER/
│  ├─ controllers/
│  ├─ models/
│  ├─ routes/
│  └─ .env
├─ CLIENT/
│  ├─ src/
│  └─ .env
├─ assets/
│  ├─ lifeflow-demo.gif
│  └─ lifeflow-screenshot.png
├─ package.json
└─ README.md
```

---

## 📝 Notes

* JWT tokens and email credentials are stored in `.env` files.
* MongoDB Atlas is used for cloud database.
* OpenAI API key is required for content generation.

