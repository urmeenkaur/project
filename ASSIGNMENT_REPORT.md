# Health Tracker - Full Stack Web Application
## Assignment Report

---

## Project Overview
A modern, full-stack **Health Tracker Application** that allows users to log daily health metrics (steps, calories, water intake, sleep), view analytics dashboards, and receive motivational insights.

---

## Technologies Used (All 5 Units Covered)

| Unit | Topic | Implementation |
|------|-------|---------------|
| Unit 1 | HTML & CSS | Semantic HTML5, CSS Variables, Flexbox, Grid, Animations |
| Unit 1 | JavaScript | ES6+, Fetch API, DOM manipulation, Local Storage |
| Unit 2 | Git | Version control, branching strategy, .gitignore |
| Unit 3 | React.js | Components, Hooks, State Management, React Router |
| Unit 4 | RESTful API | Express.js REST endpoints, CRUD operations |
| Unit 4 | Database | MongoDB with Mongoose ODM |
| Unit 5 | Docker | Dockerfile, docker-compose, containerization |

---

## Project Structure

```
health-tracker/
├── frontend/               # React.js Application
│   ├── public/
│   ├── src/
│   │   ├── components/     # Reusable React Components
│   │   ├── pages/          # Page Components
│   │   ├── api/            # API service layer
│   │   └── App.jsx
│   ├── package.json
│   └── Dockerfile
├── backend/                # Node.js + Express REST API
│   ├── routes/             # API Routes
│   ├── models/             # MongoDB Models
│   ├── middleware/         # Auth & Error middleware
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml      # Multi-container orchestration
├── .gitignore
└── README.md
```

---

## RESTful API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | API health check |
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login user |
| GET | /api/metrics | Get all metrics |
| POST | /api/metrics | Add new metric |
| PUT | /api/metrics/:id | Update metric |
| DELETE | /api/metrics/:id | Delete metric |
| GET | /api/metrics/stats | Get aggregated stats |

---

## Git Strategy

```
main          → Production-ready code
develop       → Development branch
feature/auth  → Authentication feature
feature/dashboard → Dashboard feature
```
