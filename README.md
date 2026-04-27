# 🎓 Smart Evaluation & Grading System

> **Author:** [Haladhar Maity](https://github.com/HaladharMaity01) · [haladharmaity3@gmail.com](mailto:haladharmaity3@gmail.com)

A full-stack web application that lets university faculty **manage students, create assignments, run evaluations with rubrics, and view grading analytics** — all from a browser with no external cloud service required (runs 100 % locally).

---

## ✨ Features

| Area | What it does |
|---|---|
| **Auth** | Register / login with JWT-based authentication; sessions stored in `localStorage` |
| **Students** | Add, list, and manage students (name, roll number, email, subject, section, semester) |
| **Assignments** | Create assignments with rubric criteria and max marks |
| **Evaluations** | Score students per rubric row; grades auto-calculated |
| **Analytics** | Summary dashboard: average marks, grade distributions, per-student breakdowns |
| **Reports** | Exportable report view per assignment |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Runtime** | [Node.js](https://nodejs.org) (v18+) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Framework** | [Express.js](https://expressjs.com/) |
| **Database** | [MongoDB](https://www.mongodb.com/) via [Mongoose](https://mongoosejs.com/) |
| **Auth** | JWT ([jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)) + password hashing ([bcryptjs](https://www.npmjs.com/package/bcryptjs)) |
| **Frontend** | Vanilla HTML / CSS / JavaScript (no framework) |
| **Dev Server** | [tsx](https://github.com/privatenumber/tsx) (TypeScript executor — no build step needed for development) |

---

## 📁 Project Structure

```
smart-eval-redesigned/
├── .env.example              ← Copy to .env and fill in your values
├── .gitignore
├── package.json
├── tsconfig.server.json      ← TypeScript config (server only)
├── FIXES.md                  ← Detailed bug-fix log
└── src/
    ├── server.ts             ← Express app entry point
    ├── middleware/
    │   └── auth.ts           ← JWT verification middleware
    ├── models/               ← Mongoose schemas (TypeScript)
    │   ├── User.ts
    │   ├── Student.ts
    │   ├── Assignment.ts
    │   └── Evaluation.ts
    ├── routes/               ← REST API route handlers
    │   ├── auth.routes.ts
    │   ├── students.routes.ts
    │   ├── assignments.routes.ts
    │   ├── evaluations.routes.ts
    │   └── reports.routes.ts
    ├── utils/
    │   └── grading.ts        ← Grade calculation logic
    ├── scripts/
    │   └── clear-db.ts       ← Utility: wipe all DB collections
    └── public/               ← Frontend (served as static files)
        ├── index.html        ← Login page
        ├── register.html
        ├── dashboard.html
        ├── students.html
        ├── assignments.html
        ├── evaluation.html
        ├── analytics.html
        ├── reports.html
        ├── styles.css
        └── js/
            └── app.js        ← All frontend API calls & UI logic
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) v18 or higher
- [MongoDB](https://www.mongodb.com/try/download/community) running locally **OR** a free [MongoDB Atlas](https://mongodb.com/atlas) cloud cluster

---

### Step 1 — Clone the repository

```bash
git clone https://github.com/HaladharMaity01/Smart-Evaluation-and-Grading-System.git
cd Smart-Evaluation-and-Grading-System
```

### Step 2 — Install dependencies

```bash
npm install
```

### Step 3 — Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and edit as needed:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/smart-eval
JWT_SECRET=replace_with_a_long_random_secret
```

> **Never commit your real `.env` file.** It is already listed in `.gitignore`.

### Step 4 — Start MongoDB (local install)

```bash
# Linux / macOS
mongod --dbpath /data/db

# Windows (if installed as a service)
net start MongoDB
```

> **Using MongoDB Atlas?** Paste your Atlas connection string into `MONGODB_URI` and skip this step.

### Step 5 — (Optional) Clear any existing data

```bash
npm run clear-db
```

### Step 6 — Run the development server

```bash
npm run dev
```

Open your browser at **http://localhost:5000**

---

## 🔌 API Endpoints

| Method | Route | Auth? | Description |
|--------|-------|-------|-------------|
| `POST` | `/api/auth/register` | ❌ | Create a faculty account |
| `POST` | `/api/auth/login` | ❌ | Login, receive JWT |
| `GET` | `/api/students` | ✅ | List all students |
| `POST` | `/api/students` | ✅ | Add a student |
| `GET` | `/api/assignments` | ✅ | List all assignments |
| `POST` | `/api/assignments` | ✅ | Create an assignment |
| `GET` | `/api/evaluations` | ✅ | List evaluations |
| `POST` | `/api/evaluations` | ✅ | Submit an evaluation |
| `GET` | `/api/evaluations/analytics/summary` | ✅ | Analytics summary |
| `GET` | `/api/reports` | ✅ | Grading report |
| `GET` | `/api/health` | ❌ | Server & DB status check |

> **Auth header:** `Authorization: Bearer <token>`

---

## 🩺 Health Check

After starting the server, visit:

```
http://localhost:5000/api/health
```

Expected response:
```json
{ "status": "ok", "db": "connected" }
```

---

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the server in watch mode (auto-restarts on changes) |
| `npm run build` | Compile TypeScript → `dist/` |
| `npm start` | Run the compiled production build |
| `npm run clear-db` | Wipe all collections from MongoDB (use with care!) |

---

## 🐛 Known Issues & Fixes

See [FIXES.md](./FIXES.md) for a detailed log of all bugs that were identified and resolved, including:

- Route ordering conflict causing `CastError` on `/analytics/summary`
- Stale JWT token bug in the frontend
- Missing global error handler
- Duplicate student email validation
- Empty rubric submission guard

---

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: describe your change"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is released under the [MIT License](./LICENSE).
