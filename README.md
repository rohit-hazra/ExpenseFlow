# ExpenseFlow

<p align="center">
  <strong>💸 Your smart, elegant command centre for confident everyday money decisions.</strong>
</p>

<p align="center">
  ExpenseFlow is a modern personal-finance platform designed to turn everyday transactions into clear, actionable insight. Track earnings, manage spending, plan smarter budgets, and stay focused on the financial goals that matter most. 📈
</p>

## 📚 Table of contents

- [✨ Features](#features)
- [🛠️ Built with](#built-with)
- [🗂️ Project structure](#project-structure)
- [🚀 Run it locally](#run-it-locally)
- [🔌 API overview](#api-overview)
- [☁️ Deployment](#deployment)
- [✅ Checks before a release](#checks-before-a-release)
- [🌐 Live application](#live-application)

<p align="center">
  <img src="frontend/src/assets/dashboard-light.png" alt="ExpenseFlow dashboard" width="60%" />
</p>

<a id="features"></a>
## ✨ Features

| Area | What you can do |
| --- | --- |
| 📊 Dashboard | Review income, expenses, balance, recent activity, and budget progress at a glance. |
| 💳 Expenses | Create, edit, delete, search, and filter transactions by category or payment method. |
| 💰 Income | Track salary, freelance work, business income, interest, gifts, and more. |
| 🎯 Budgeting | Set a monthly budget and see remaining funds or overspending immediately. |
| 📈 Insights | Compare income with spending and understand expense categories visually. |
| 📄 Reports | Download a polished PDF report for a selected reporting period. |
| 🔐 Account | Register, sign in, update your profile or password, and securely sign out. |
| 🌗 Appearance | Switch between light and dark themes; the preference is saved locally. |

<a id="built-with"></a>
## 🛠️ Built with

| Layer | Technology |
| --- | --- |
| 🎨 Frontend | React 19, Vite, React Router, Tailwind CSS, Axios, Chart.js, pdfmake |
| ⚙️ Backend | Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs |
| ☁️ Hosting | Vercel (frontend), Render (API), MongoDB Atlas (database) |

<a id="project-structure"></a>
## 🗂️ Project structure

```text
ExpenseFlow/
├── frontend/                  # Vite + React single-page application
│   ├── public/                # Favicon and public assets
│   └── src/
│       ├── assets/            # Dashboard previews and visual assets
│       ├── components/        # Shared interface components
│       ├── lib/api.js         # Axios client and JWT header helper
│       ├── pages/             # Landing, auth, dashboard, route guard
│       └── utils/             # PDF report generation
├── backend/                   # Express REST API
│   └── src/
│       ├── config/            # MongoDB connection
│       ├── controllers/       # Application logic
│       ├── middleware/        # JWT protection
│       ├── models/            # Mongoose schemas
│       └── routes/            # API endpoints
└── package.json               # Convenience scripts for local development
```

<a id="run-it-locally"></a>
## 🚀 Run it locally

### 📋 Prerequisites

- Node.js 20 or later
- npm
- MongoDB running locally, or a MongoDB Atlas connection string

### 1. 📦 Install dependencies

From the repository root:

```bash
npm install
npm install --prefix frontend
npm install --prefix backend
```

### 2. ⚙️ Configure the API

Create `backend/.env`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/expenseflow
JWT_SECRET=replace-this-with-a-long-random-secret
PORT=5000
CLIENT_URL=http://localhost:5173
```

### 3. 🎨 Configure the frontend

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

> 🔐 Only put public configuration in `VITE_*` variables. Vite includes them in the browser bundle.

### 4. ▶️ Start the app

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and take charge of your finances. You can also run the applications separately with `npm run dev:frontend` and `npm run dev:backend`.

<a id="api-overview"></a>
## 🔌 API overview

🔐 All routes except registration, login, and health require an `Authorization: Bearer <token>` header.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Sign in |
| `GET`, `PATCH` | `/api/auth/me` | View or update profile |
| `PATCH` | `/api/auth/me/password` | Change password |
| `GET`, `POST` | `/api/expenses` | List or create expenses |
| `PUT`, `DELETE` | `/api/expenses/:id` | Update or delete an expense |
| `GET`, `POST` | `/api/income` | List or create income entries |
| `PUT`, `DELETE` | `/api/income/:id` | Update or delete an income entry |
| `GET`, `PUT` | `/api/budget` | Read or update the monthly budget |

<a id="deployment"></a>
## ☁️ Deployment

ExpenseFlow is deployed as three connected services:

```text
Browser → Vercel React app → Render Express API → MongoDB Atlas
```

### 🗄️ MongoDB Atlas

1. Create a cluster and a database user with `readWrite` access to the `expenseflow` database.
2. Add your Render service's outbound IP ranges to Atlas Network Access.
3. Copy the connection string and use it as `MONGO_URI` in Render.

### ⚙️ Render API

Create a **Web Service** from this repository with:

```text
Root Directory: backend
Build Command: npm ci
Start Command: npm start
Health Check Path: /api/health
```

Set these environment variables in Render:

```env
MONGO_URI=<your MongoDB Atlas connection string>
JWT_SECRET=<a long, unique random secret>
CLIENT_URL=https://expense-flow-khaki.vercel.app
```

Render provides `PORT` automatically; do not add it manually. Confirm the API is healthy at `https://YOUR-RENDER-SERVICE.onrender.com/api/health`.

### ▲ Vercel frontend

Create a Vercel project from this repository with:

```text
Root Directory: frontend
Framework Preset: Vite
Build Command: npm run build
Output Directory: dist
```

Set the Vercel production environment variable:

```env
VITE_API_URL=https://YOUR-RENDER-SERVICE.onrender.com/api
```

The Vercel project also needs an SPA fallback so refreshing `/dashboard` continues to work. Add `frontend/vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

<a id="checks-before-a-release"></a>
## ✅ Checks before a release

```bash
npm run lint
npm run build
```

Before publishing, test account creation, login, transaction CRUD, budget updates, a direct refresh of `/dashboard`, and PDF downloads. ✨

<a id="live-application"></a>
## 🌐 Live application

Explore the experience: **[expense-flow-khaki.vercel.app](https://expense-flow-khaki.vercel.app/)**. ✨

---

<p align="center">
  <strong>✨ Crafted with vision by Rohit Hazra ✨</strong><br />
  <em>Making every rupee clearer, every decision sharper, and every goal feel within reach. 🚀</em>
</p>
