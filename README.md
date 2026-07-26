# 🚀 CareerPulse - Full-Stack Recruitment Job Portal

A production-ready, highly responsive recruitment job portal application built with **React (Vite + Tailwind CSS)** for the frontend, **Node.js with Express** for the backend, and **PostgreSQL / Prisma ORM** for the database. 

It features **JSON Web Token (JWT)** authentication, **Google Single Sign-On (OAuth)**, mandatory **Username** credentials, and **Role-Based Access Control (RBAC)** across 3 primary roles: `SUPER_ADMIN`, `CLIENT` (Employer), and `CANDIDATE`.

---

## 🌟 Features & Highlights

### 🔐 1. Authentication & Security
- **Mandatory Username & Email**: Unique `username` and `email` enforced for all user accounts.
- **Flexible Login**: Authenticate using either **Username or Email** alongside password.
- **Google OAuth Single Sign-On**: "Continue with Google" single sign-on buttons integrated on Login & Registration screens.
- **JWT & Password Security**: Salted `bcryptjs` password hashing with token verification middleware (`authorizeRoles`).
- **1-Click Quick Demo Role Switcher**: Top banner component allowing instant switching between demo roles without typing credentials.

### 💼 2. Candidate Portal
- **Job Search Board**: Search by title, keywords, or location. Multi-faceted sidebar filtering by Department and Workplace Type (Remote, Full-time, Hybrid, Contract).
- **Quick-View Drawers & Apply Modals**: Slide-out role description panels and popup application submission with PDF resume links and pitch cover letters.
- **Applications Timeline**: Track application pipeline status in real-time (*Applied -> Shortlisted -> Interview -> Offered -> Rejected*).
- **Profile & Resume Manager**: Update phone, bio, resume URL, and skills list.

### 🏢 3. Client / Employer Portal
- **Job Posting Manager**: Publish new openings, edit details, and close/re-open listings.
- **Interactive Applicant Kanban Board**: Drag-and-drop / dropdown pipeline board to move applicants through recruitment stages (*Applied -> Shortlisted -> Interview -> Offered -> Rejected*).
- **Applicant Evaluation Modal**: View candidate profiles, submitted cover letters, and resume documents.

### 🛡️ 4. Super Admin Dashboard
- **Platform Analytics Cards**: High-level platform stats (Total Accounts, Active Openings, Applications Submitted, Verified Employers).
- **User Governance Control Table**: View all registered accounts, elevate or switch user RBAC roles (`SUPER_ADMIN`, `CLIENT`, `CANDIDATE`), and manage account permissions.

---

## 🏗️ Project Architecture

```
c:/Users/hp/Downloads/Open source/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma       # Model definitions (SQLite out-of-the-box & PostgreSQL)
│   │   └── seed.js             # Automated seeder for demo accounts & job listings
│   ├── src/
│   │   ├── config/             # DB & Prisma connection pool
│   │   ├── middleware/         # JWT auth & RBAC middleware
│   │   ├── routes/
│   │   │   ├── auth.js         # /api/auth routes (Register, Login, Google OAuth, Profile)
│   │   │   ├── jobs.js         # /api/jobs routes (Search, Filter, Create, Edit, Delete)
│   │   │   ├── applications.js # /api/applications routes (Apply, List, Stage Status)
│   │   │   └── admin.js        # /api/admin routes (Metrics, Users Control Table)
│   │   └── server.js           # Core Express server & production static bundle server
│   ├── schema.sql              # Raw PostgreSQL DDL Schema file
│   ├── .env                    # Environment variables
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/         # Navbar, JobCard, JobDrawer, ApplyModal, KanbanBoard
│   │   ├── context/            # AuthContext & Session management
│   │   ├── pages/              # Home, Login, Register, CandidatePortal, ClientPortal, AdminDashboard
│   │   ├── services/           # Axios API client
│   │   ├── App.jsx             # React Router & Role-Based Protected Routes
│   │   ├── index.css           # Tailwind CSS design system & glassmorphism utilities
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## 🗄️ Database Schema & Data Models

- **Users**: `id` (UUID), `email` (unique), `username` (unique), `passwordHash`, `role` (`SUPER_ADMIN`, `CLIENT`, `CANDIDATE`).
- **Profiles**: `id`, `userId` (FK to Users), `fullName`, `phone`, `bio`, `resumeUrl`, `skills`.
- **Companies**: `id`, `name`, `industry`, `description`, `logoUrl`, `ownerId` (FK to Users).
- **Jobs**: `id`, `title`, `description`, `department`, `salaryMin`, `salaryMax`, `location`, `employmentType` (`Full-time`, `Remote`, `Hybrid`, `Contract`), `status` (`Active`, `Closed`), `clientId` (FK to Companies).
- **Applications**: `id`, `jobId` (FK), `candidateId` (FK), `status` (`Applied`, `Shortlisted`, `Interview`, `Offered`, `Rejected`), `coverLetter`, `resumeUrl`, `appliedAt`.

---

## 🔑 Pre-Seeded Demo Accounts

Use these credentials to log in or test role-based access:

| Role | Username | Email | Password | Primary Permissions |
|---|---|---|---|---|
| **Super Admin** | `admin` | `admin@jobportal.com` | `password123` | Platform metrics & account role governance |
| **Client / Employer** | `techrecruiter` | `recruiter@techcorp.com` | `password123` | TechCorp job manager & Applicant Kanban Board |
| **Client / Employer** | `hr_innovate` | `hr@innovatelabs.io` | `password123` | Innovate Labs job manager & Applicant Kanban Board |
| **Candidate** | `alex_dev` | `alex.developer@gmail.com` | `password123` | Full-stack dev applications dashboard & profile editor |
| **Candidate** | `elena_ux` | `elena.design@gmail.com` | `password123` | UI/UX designer applications dashboard & profile editor |

---

## ⚡ Quick Start Guide

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher

---

### Step 1: Initialize Database & Backend

1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```

2. Install backend dependencies:
   ```bash
   npm install
   ```

3. Push the database schema (SQLite out-of-the-box for zero setup dependency):
   ```bash
   npx prisma db push --force-reset
   ```

4. Seed mock demo data:
   ```bash
   node prisma/seed.js
   ```

5. Start the backend server:
   ```bash
   npm start
   ```
   > Server will start at `http://localhost:5000`.

---

### Step 2: Launch Frontend (Development Mode)

1. Open a new terminal window and navigate to `frontend`:
   ```bash
   cd frontend
   ```

2. Install frontend dependencies:
   ```bash
   npm install
   ```

3. Start Vite dev server:
   ```bash
   npm run dev
   ```

4. Open **`http://localhost:3000`** in your browser.

---

### Step 3: Single-Port Production Bundle Deployment

To build and serve the production distribution on a single port (`http://localhost:5000`):

1. Build the production frontend bundle:
   ```bash
   cd frontend
   npm run build
   ```

2. Launch the Express server (it automatically detects `frontend/dist` and serves the UI statically):
   ```bash
   cd ../backend
   npm start
   ```

3. Open **`http://localhost:5000`** in your browser.

---

## ⚙️ PostgreSQL Production Switching

To switch from SQLite to a live PostgreSQL database in production:

1. Update `backend/prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```
2. Update `backend/.env`:
   ```env
   DATABASE_URL="postgresql://postgres:your_password@localhost:5432/job_portal?schema=public"
   ```
3. Execute `backend/schema.sql` against your PostgreSQL server or run Prisma migrations:
   ```bash
   psql -U postgres -d job_portal -f backend/schema.sql
   ```
