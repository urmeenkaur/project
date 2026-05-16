# 💚 Health Tracker — Full Stack Web Application

> **Assignment**: Design and develop a modern full-stack web application implementing concepts from all 5 units.

---

## 🏗️ Tech Stack (All Units Covered)

| Unit | Technology | Usage |
|------|-----------|-------|
| **Unit 1** | HTML5 & CSS3 | Semantic markup, CSS Variables, Flexbox, Grid, Animations |
| **Unit 1** | JavaScript (ES6+) | Async/Await, Fetch API, Modules, DOM, LocalStorage |
| **Unit 2** | Git | Version control, branching, commits |
| **Unit 3** | React.js | Components, Hooks, React Router, State Management |
| **Unit 4** | RESTful API | Express.js, CRUD endpoints, Middleware |
| **Unit 4** | Database | MongoDB with Mongoose ODM |
| **Unit 5** | Docker | Dockerfile, docker-compose, multi-container |

---

## 📁 Project Structure

```
health-tracker/
├── frontend/                    # React.js (Unit 1, 3)
│   ├── src/
│   │   ├── App.jsx              # Root component + React Router
│   │   ├── App.css              # Global CSS (Variables, Grid, Animations)
│   │   ├── api/
│   │   │   └── healthApi.js     # Fetch API service layer
│   │   └── pages/
│   │       ├── Dashboard.jsx    # Dashboard with stats + charts
│   │       ├── Login.jsx        # Authentication form
│   │       ├── Register.jsx     # Registration form
│   │       └── LogMetric.jsx    # Health data entry form
│   ├── Dockerfile               # Unit 5: Container for React
│   └── package.json
│
├── backend/                     # Node.js + Express (Unit 4)
│   ├── server.js                # REST API + MongoDB models
│   ├── Dockerfile               # Unit 5: Container for API
│   └── package.json
│
├── docker-compose.yml           # Unit 5: Orchestrates all containers
├── .gitignore                   # Unit 2: Git ignore rules
└── README.md
```

---

## 🚀 Setup Instructions

### Option 1: Docker (Recommended - Unit 5)

```bash
# Clone the repository
git clone https://github.com/yourusername/health-tracker.git
cd health-tracker

# Start all services (MongoDB + API + React)
docker-compose up --build

# Access:
# Frontend: http://localhost:3000
# Backend:  http://localhost:5000
# MongoDB:  mongodb://localhost:27017
```

### Option 2: Manual Setup

```bash
# ── Backend Setup ──────────────────────────────────────────
cd backend
npm install
# Create .env file:
echo "PORT=5000
MONGO_URI=mongodb://localhost:27017/healthtracker
CLIENT_URL=http://localhost:3000" > .env

npm run dev   # Start API server

# ── Frontend Setup (new terminal) ─────────────────────────
cd frontend
npm install
echo "REACT_APP_API_URL=http://localhost:5000/api" > .env
npm start     # Start React app
```

---

## 🔗 RESTful API Endpoints (Unit 4)

```
GET    /api/health              → Health check
POST   /api/auth/register       → Create user account
POST   /api/auth/login          → Authenticate user

GET    /api/metrics?userId=     → Get all user metrics
GET    /api/metrics/stats?userId=  → Get aggregated statistics
POST   /api/metrics             → Log new health data
PUT    /api/metrics/:id         → Update a metric
DELETE /api/metrics/:id         → Delete a metric
```

### Example API Calls

```bash
# Register a user
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith","email":"jane@example.com","password":"securepass"}'

# Log a health metric
curl -X POST http://localhost:5000/api/metrics \
  -H "Content-Type: application/json" \
  -d '{"userId":"USER_ID","date":"2025-05-15","steps":9500,"calories":1850,"water":2200,"sleep":7.5,"mood":"good"}'

# Get all metrics
curl http://localhost:5000/api/metrics?userId=USER_ID

# Get statistics
curl http://localhost:5000/api/metrics/stats?userId=USER_ID
```

---

## 🗄️ Database Schema (Unit 4 - MongoDB)

### User Collection
```json
{
  "_id": "ObjectId",
  "name": "Jane Smith",
  "email": "jane@example.com",
  "password": "hashed_password",
  "createdAt": "2025-05-15T10:00:00Z"
}
```

### Metric Collection
```json
{
  "_id": "ObjectId",
  "userId": "ObjectId (ref: User)",
  "date": "2025-05-15",
  "steps": 9500,
  "calories": 1850,
  "water": 2200,
  "sleep": 7.5,
  "weight": 70.5,
  "mood": "good",
  "notes": "Felt energetic today!",
  "createdAt": "2025-05-15T10:00:00Z"
}
```

---

## 🐳 Docker Architecture (Unit 5)

```
┌──────────────────────────────────┐
│        docker-compose            │
│  ┌──────────┐  ┌──────────────┐  │
│  │ frontend │  │   backend    │  │
│  │  :3000   │→ │    :5000     │  │
│  │  React   │  │  Express API │  │
│  └──────────┘  └──────┬───────┘  │
│                        ↓         │
│               ┌──────────────┐   │
│               │    mongo     │   │
│               │   :27017     │   │
│               │  MongoDB     │   │
│               └──────────────┘   │
└──────────────────────────────────┘
```

---

## 🌿 Git Workflow (Unit 2)

```bash
# Initialize repository
git init
git remote add origin https://github.com/yourusername/health-tracker.git

# Initial commit
git add .
git commit -m "feat: initial project structure"

# Create feature branches
git checkout -b feature/auth-system
git checkout -b feature/metrics-api
git checkout -b feature/dashboard-ui
git checkout -b feature/docker-setup

# After working on a feature:
git add .
git commit -m "feat: add user authentication endpoints"
git push origin feature/auth-system

# Merge to develop, then to main
git checkout develop
git merge feature/auth-system
git checkout main
git merge develop
git push origin main

# View history
git log --oneline --graph
```

### Commit Message Convention
```
feat:     New feature
fix:      Bug fix
docs:     Documentation
style:    CSS/formatting
refactor: Code restructuring
test:     Adding tests
```

---

## ✨ Features

- **User Authentication** — Register & Login system
- **Dashboard** — Real-time stats with progress bars
- **Metric Logging** — Steps, Calories, Water, Sleep, Weight, Mood
- **History View** — Full table of all entries with delete
- **Insights** — Personalized tips, streak tracker, mood analysis
- **Charts** — Visual bar charts for trends
- **Responsive Design** — Works on mobile and desktop
- **REST API** — Full CRUD with MongoDB
- **Docker** — One-command deployment

---

## 📚 References

- [React.js Docs](https://react.dev)
- [Express.js Docs](https://expressjs.com)
- [MongoDB Docs](https://docs.mongodb.com)
- [Docker Docs](https://docs.docker.com)
- [MDN Web Docs](https://developer.mozilla.org)
