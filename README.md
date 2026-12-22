# ExpenseFlow

<p align="center">
  <strong>💸 Your smart, elegant command centre for confident everyday money decisions.</strong>
</p>

<p align="center">
  ExpenseFlow is a modern personal-finance platform designed to turn everyday transactions into clear, actionable insight. Track earnings, manage spending, plan smarter budgets, and stay focused on the financial goals that matter most. 📈
</p>

## 📚 Table of contents

- [ Features](#features)
- [ Built with](#built-with)
- [ Project structure](#project-structure)
- [🏗️ Project architecture](#project-architecture)
- [ Run it locally](#run-it-locally)
- [ API overview](#api-overview)
- [ Live application](#live-application)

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

<a id="project-architecture"></a>
## 🏗️ Project architecture

ExpenseFlow follows a clean client–server architecture. The React interface presents financial data and captures user actions, while the Express API securely processes requests and stores account data in MongoDB.

```mermaid
flowchart LR
    U[👤 User] --> F[🎨 React + Vite Frontend]
    F <-->|Axios requests · JWT authentication| A[⚙️ Express REST API]
    A --> R[🛣️ Routes]
    R --> C[🧠 Controllers]
    C --> M[📦 Mongoose Models]
    M <--> D[(🗄️ MongoDB Database)]
```

| Layer | Responsibility |
| --- | --- |
| 🎨 Frontend | Delivers the responsive dashboard, visual insights, authentication screens, and transaction forms. |
| ⚙️ API | Exposes REST endpoints, applies authentication, and coordinates the application workflow. |
| 🧠 Application logic | Controllers handle accounts, income, expenses, and monthly budgets. |
| 🗄️ Data layer | Mongoose models structure and persist financial records in MongoDB. |

<a id="run-it-locally"></a>
## 🚀 Run it locally

### 📋 Prerequisites

- Node.js 20 or later
- npm
- MongoDB running locally, or a MongoDB Atlas connection string

### 1. 📥 Clone the repository

```bash
git clone https://github.com/rohit-hazra/ExpenseFlow.git
cd ExpenseFlow
```

### 2. 📦 Install dependencies

From the repository root:

```bash
npm install
npm install --prefix frontend
npm install --prefix backend
```

### 3. ⚙️ Configure the API

Create `backend/.env`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/expenseflow
JWT_SECRET=replace-this-with-a-long-random-secret
PORT=5000
CLIENT_URL=http://localhost:5173
```

### 4. 🎨 Configure the frontend

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

> 🔐 Only put public configuration in `VITE_*` variables. Vite includes them in the browser bundle.

### 5. ▶️ Start the app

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

> 💼 **ExpenseFlow brings together a refined user experience and a dependable full-stack foundation to make personal finance management simple, secure, and meaningful.** From daily expense tracking to smarter budgeting decisions, every feature is designed to give users a clearer view of their financial journey.

<a id="live-application"></a>
## 🌐 Live application

Explore the experience: **[expense-flow-khaki.vercel.app](https://expense-flow-khaki.vercel.app/)**. ✨

---

<p align="center">
  <strong>✨ Crafted with vision by Rohit Hazra ✨</strong><br />
  <em>Making every rupee clearer, every decision sharper, and every goal feel within reach. 🚀</em>
</p>
