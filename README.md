# CRUD Operations — Node.js & Express.js Backend

**Lab Experiment | 2nd Year Computer Science**

---

## 📁 Project Structure

```
crud-app/
├── models/
│   └── Student.js        ← Mongoose Schema & Model
├── routes/
│   └── studentRoutes.js  ← All CRUD Route Handlers
├── server.js             ← Entry point / Express App
├── package.json          ← Dependencies
└── README.md
```

---

## 🚀 How to Run

### 1. Install Dependencies
```bash
npm install
```

### 2. Start MongoDB
```bash
# Windows (if not running as a service)
mongod

# macOS (Homebrew)
brew services start mongodb-community

# Linux
sudo systemctl start mongod
```

### 3. Start the Server
```bash
npm start
# or for auto-restart on file changes:
npm run dev
```

Server runs at: `http://localhost:5000`

---

## 📌 API Endpoints

| Method | URL                      | Operation    | Description                      |
|--------|--------------------------|--------------|----------------------------------|
| POST   | /api/students            | Create       | Add a new student                |
| GET    | /api/students            | Read All     | Get all students                 |
| GET    | /api/students/:id        | Read One     | Get one student by ID            |
| PUT    | /api/students/:id        | Update       | Replace all fields of a student  |
| PATCH  | /api/students/:id        | Partial Upd. | Update specific fields only      |
| DELETE | /api/students/:id        | Delete       | Delete a student by ID           |

---

## 📝 Sample Request Body (POST / PUT)

```json
{
  "name": "Riya Sharma",
  "rollNumber": "CS2024001",
  "branch": "Computer Science",
  "year": 2,
  "email": "riya@example.com",
  "cgpa": 8.5
}
```

### Valid branches:
- Computer Science
- Information Technology
- Electronics
- Mechanical
- Civil
- Electrical

---

## ✅ Expected Responses

- `201 Created` — Student added successfully
- `200 OK` — Fetch / Update / Delete successful
- `400 Bad Request` — Validation error or missing fields
- `404 Not Found` — No student with given ID
- `500 Internal Server Error` — Server/DB issue

---

## 🛠 Tech Stack

- **Node.js** — JavaScript runtime
- **Express.js** — Web framework
- **MongoDB** — NoSQL database
- **Mongoose** — ODM for MongoDB
