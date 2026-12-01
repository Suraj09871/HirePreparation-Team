# 🚀 HirePrep - Full Stack Technical Hiring, Preparation & Resume Platform

**HirePrep** (`HirePreparation-Team`) is a full-stack recruitment, interview preparation, live coding practice, and ATS resume-building web platform. It features strict **Role-Based Access Control (RBAC)** for **Students/Candidates**, **Recruiters/Employers**, and **Administrators/Sub-Admins**, powered by an automated skill-matching and hiring-probability engine, a **630-question** practice bank, a **3-language live code judge (Python 3, Java 17, C++ 20)**, and an **Overleaf-style A4 PDF Resume Builder**.

---

## ✨ Features

### 👤 Role-Based Access Control

* **🎓 Student / Candidate:**
  * Browse, search, and filter active job listings by title, company, skills, experience, and location.
  * Preview real-time **Skill Match %** and **Hiring Probability** (`60% Skill + 20% Experience + 20% Resume`) before applying in one click.
  * Track live application pipeline stages (`Applied`, `In Review`, `Shortlisted`, `Interview`, `Offer Extended`, `Not Selected`), join Google Meet interviews, launch recruiter-assigned coding challenges, and **Accept / Decline** formal job offers.
  * **Daily Coding Streak & Smart Challenge Recommender:** Tracks daily solved goals (Mon–Sun pills) and dynamically recommends progressive follow-up DSA problems similar to yesterday's solved challenge.
  * **630-Problem Practice Engine:** 210 Coding (DSA) problems, 210 Technical MCQs, and 210 Aptitude tests, plus Company-Specific Preparation Paths and Timed Mock Exams.
  * **Live Code Judge IDE (Ace Editor):** Execute solutions in **Python 3**, **Java 17**, and **C++ 20** via isolated server-side runners with 4.0s Time Limit Exceeded (TLE) protection, compiler/runtime diagnostics, and multi-language reference solutions.
  * **Overleaf-Style Resume Builder:** Dual-mode LaTeX & Visual editor (`Jake's CS` template), PDF/DOCX text extraction & entity parsing, and single-page A4 PDF export.

* **🏢 Recruiter / Employer:**
  * Dedicated Recruiter Dashboard for posting, managing, and closing job requisitions with custom required skills and salary ranges.
  * Submit and manage Company Verification profiles, HR contact info, hiring criteria, and multi-round selection workflows.
  * **AI-Ranked Applicant Pipeline:** View applicants ranked by Hiring Probability, review matched/missing skills, and compare 2–3 candidates side-by-side.
  * **AI Resume Screening & Auto-Shortlist:** Generate automated fit scores (`0.6 × SkillMatch + 0.4 × ResumeScore`), strength highlights, skill gaps, and one-click auto-shortlisting.
  * **Structured Interview Scorecards & Coding Assessments:** Record 1–5 star ratings (DSA, System Design, Communication, Culture Fit) with auto status advancement, dispatch coding assessments directly from the 210-problem bank, and schedule interviews with Google Meet links.
  * **Automated Offer Letter Generator & 5-Stage Funnel Analytics:** Generate formal offer letters with salary, bonus, joining date, and printable PDF view alongside conversion rate analytics.

* **🛡️ Administrator & Sub-Admin:**
  * Protected 17-section Admin Dashboard with Master Secret Key authentication and granular 7-permission Sub-Admin RBAC.
  * Review and approve/reject pending company verification requests with audit logging.
  * **Top Performers Composite Leaderboard:** Ranks platform candidates using weighted scores across Resume Score, Skills, Projects, and Profile Completion.
  * **Content CMS & Platform Controls:** Full CRUD management for Coding/MCQ/Aptitude questions and Company Preparation Paths, role-targeted announcements, live Node.js memory/MongoDB latency monitoring, ActivityLog security audits, and CSV exports (`users`, `applications`, `performance`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Client** | HTML5, Custom CSS3 (Dark/Light Multi-Theme), Vanilla JavaScript (ES6+), Ace Code Editor, Chart.js, jsPDF, HTML2Canvas |
| **Backend Runtime** | Node.js, Express.js (`v4.21.0`), Mongoose ODM (`v8.5.0`), Multer (`v1.4.5`), `pdf-parse` |
| **Code Execution Judge** | Python 3 (`python_runner.py`), Java 17 (`JavaRunner.java` + `java_runner.js`), C++ 20 (`cpp_runner.js`) |
| **Database** | MongoDB Atlas (9 Indexed Collections: `Users`, `StudentProfiles`, `Companies`, `Jobs`, `Applications`, `Resumes`, `PreparationPaths`, `Notifications`, `ActivityLogs`) |
| **Auth & Security** | JWT (`jsonwebtoken`, 7-day tokens), `bcryptjs` (12 salt rounds), 6-Digit Email OTP, Google OAuth 2.0, `helmet` CSP, `express-rate-limit`, `express-validator` |
| **Cloud & Hosting** | Render Web Service / Docker (`render.yaml`, `Dockerfile`) + Netlify Edge CDN (`netlify.toml`, `_redirects`) |

---

## 🧠 Core Algorithms & Matching Formulas

| Algorithm | Formula / Core Logic | Source File |
| :--- | :--- | :--- |
| **Skill Matching** | `Math.round((matchedSkills.length / requiredSkills.length) × 100)` via normalized substring match | [`server/utils/matchingAlgorithm.js`](server/utils/matchingAlgorithm.js) |
| **Hiring Probability** | `Math.min(Math.round((SkillMatch × 0.60) + (ExpScore × 0.20) + (ResumeCompleteness × 0.20)), 100)` · Thresholds: `≥85%` High, `60–84%` Medium, `<60%` Low | [`server/utils/matchingAlgorithm.js`](server/utils/matchingAlgorithm.js) |
| **AI Resume Screening** | `Math.round((skillMatch × 0.60) + ((resumeScore \|\| 70) × 0.40))` · Auto-shortlists at `≥70` | [`server/routes/applications.js`](server/routes/applications.js) |
| **Top Performers Rank** | `Math.round((resumeScore × 0.30) + (skillScore × 0.30) + (projectScore × 0.20) + (completionPct × 0.20))` | [`server/routes/admin.js`](server/routes/admin.js) |
| **Similar Question Streak** | `TopicMatch (+60/+35) + TagOverlap (+20×n) + DifficultyStep (+25/+15) + Company (+10)` excluding solved IDs | [`js/student-dashboard.js`](js/student-dashboard.js) |
| **Live Code Judge & Parser** | Regex/32-skill dictionary resume extraction + isolated Py3 / Java 17 / C++ 20 runner (`4.0s` TLE watchdog) | [`server/routes/execute.js`](server/routes/execute.js) & [`js/resume-builder.js`](js/resume-builder.js) |

> Full system architecture, 9-model UML diagrams, workflows, and API documentation are available live inside [`docs.html`](docs.html) and [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

## 📁 Project Structure

```text
HirePreparation-Team/
├── server/                         # Node.js + Express Backend & Live Judge
│   ├── config/
│   │   └── db.js                   # MongoDB Atlas connection manager
│   ├── middleware/
│   │   └── auth.js                 # JWT verification & roleCheck RBAC middleware
│   ├── models/                     # Mongoose Schemas (9 Collections)
│   │   ├── User.js                 # Auth, roles (student/recruiter/admin/sub-admin), permissions
│   │   ├── StudentProfile.js       # Skills, projects, experience, resumeScore, completion %
│   │   ├── Company.js              # Employer info, verificationStatus, hiring rounds
│   │   ├── Job.js                  # Job postings, requiredSkills, status, applicantCount
│   │   ├── Application.js          # Skill match, hiringProb, scorecard, aiScreening, assessment, offerLetter
│   │   ├── Resume.js               # Saved LaTeX/visual builder state per user
│   │   ├── PreparationPath.js      # Company-specific prep tracks & question sets
│   │   ├── Notification.js         # Role-based & user-targeted alerts
│   │   └── ActivityLog.js          # Platform audit trail logs
│   ├── routes/                     # REST API Routers (Auth, Jobs, Apps, Admin, Execute, Prep, Resume)
│   ├── utils/                      # Matching engine, Python/Java/C++ runners, diagnostics, logger
│   ├── .env.example                # Environment variable template
│   ├── package.json                # Backend dependencies & scripts
│   ├── seed.js                     # Database seeder (users, companies, jobs, apps, prep paths)
│   └── server.js                   # Express server entry point & static hosting
├── frontend/                       # Role-Specific HTML Pages
│   ├── auth.html                   # Unified Login/Register (Student, Recruiter, Admin, OTP, OAuth)
│   ├── student/                    # Student Dashboard, Jobs, Practice, IDE, Mock Test, Profile, Resume Builder
│   ├── recruiter/                  # Recruiter Dashboard, Job Posting, Applicants Pipeline
│   └── admin/                      # Admin Control Center & Admin Panel
├── js/                             # Modular Frontend Controllers
│   ├── api.js                      # API client wrapper (Render/Local auto-detection + fallback)
│   ├── nav-auth.js                 # Role-based navbar guards & theme controls
│   ├── student-dashboard.js        # Coding streak & similar question engine, alerts, offer modal
│   ├── recruiter-dashboard.js      # Kanban pipeline, AI screening, scorecards, assessments, offers, funnel
│   ├── admin.js                    # 17-section Admin CMS, analytics & diagnostics
│   ├── resume-builder.js           # Overleaf Jake's CS LaTeX parser, visual sync & A4 PDF export
│   └── practice.js                 # Question filtering, pagination & progress tracking
├── data/
│   └── questions.json              # 630-question bank (210 Coding + 210 Tech MCQs + 210 Aptitude)
├── css/
│   └── style.css                   # Responsive design system & Dark/Light CSS variables
├── scripts/
│   └── setup-jdk.js                # Portable JDK setup helper for cloud builds
├── index.html                      # Platform landing page
├── team.html                       # Team member profiles & contribution links
├── docs.html                       # Interactive Architecture, UML, Schema & Algorithms Docs
├── package.json                    # Root convenience scripts
├── Dockerfile & render.yaml        # Cloud deployment configuration (Render)
└── netlify.toml & _redirects       # Netlify Edge proxy & static routing
```

---

## 🚀 Getting Started

### Prerequisites

* **Node.js** (`v18` or higher recommended)
* **npm**
* **MongoDB Atlas** cluster or local MongoDB instance
* *(Optional for local live code execution)* **Python 3**, **JDK 17** (`javac`/`java`), and **G++** (`g++`)

---

### 1. Clone the Repository

```bash
git clone https://github.com/Suraj09871/HirePreparation-Team.git
cd HirePreparation-Team
```

---

### 2. Backend & Environment Setup

Install dependencies from the repository root and `server/` directory:

```bash
npm install
npm run install-server
```

Create a `server/.env` file (copying from `server/.env.example`):

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d
ADMIN_SECRET_KEY=HIREPREP-2026-SSSR
AUTO_APPROVE_COMPANIES=true
CORS_ORIGIN=*
```

Seed the database with demo users, jobs, applications, and company prep paths:

```bash
npm --prefix server run seed
```

*(Note: `server/server.js` also auto-seeds on first boot if the `Users` collection is empty.)*

---

### 3. Start the Application

```bash
npm run dev
```
or for production mode:
```bash
npm start
```

The server serves both the REST API (`/api/*`) and the complete frontend at:
- **Home:** `http://localhost:5000/`
- **Auth Portal:** `http://localhost:5000/frontend/auth.html`
- **Student Dashboard:** `http://localhost:5000/frontend/student/student-dashboard.html`
- **Recruiter Dashboard:** `http://localhost:5000/frontend/recruiter/recruiter-dashboard.html`
- **Admin Dashboard:** `http://localhost:5000/frontend/admin/admin-dashboard.html`
- **System Docs & Team:** `http://localhost:5000/docs.html` · `http://localhost:5000/team.html`

### 📋 Demo Credentials (Seed Data)

| Role | Email | Password | Extra |
| :--- | :--- | :--- | :--- |
| **Admin** | `surajkr09871@gmail.com` | `admin123` | Secret Key: `HIREPREP-2026-SSSR` |
| **Recruiter** | `hr@acme.com` | `recruiter123` | Verified Company Account |
| **Student** | `ujjwal@demo.com` | `student123` | Pre-populated Skills & Profile |

---

## 👥 Team & Module Ownership

| Team Member | GitHub | Role | Core Modules |
| :--- | :--- | :--- | :--- |
| **Suraj Kumar** | [@Suraj09871](https://github.com/Suraj09871) | Backend, API, Auth & Integration Lead | Express REST APIs, MongoDB Schemas, JWT/OTP/OAuth Security, 3-Language Code Judge, Overleaf LaTeX Resume Engine, Architecture Docs |
| **Sunny Kumar** | [@Sunnykumar7](https://github.com/Sunnykumar7) | Admin & Matching Engine Lead | 17-Section Admin Dashboard, Skill Match & 60/20/20 Hiring Probability Engine, Company Verification, Question CMS, Top Performers |
| **Shikha Chaurasia** | [@Shikha8920](https://github.com/Shikha8920) | Recruiter Module Lead | Enterprise Recruiter Portal, AI Resume Screening, 1–5 Star Interview Scorecards, Coding Challenge Dispatcher, Offer PDF Generator, Funnel Analytics |
| **Reenu Yadav** | [@ReenuYadav13](https://github.com/ReenuYadav13) | Student Module Lead | Student Dashboard, Daily Streak & Similar Question Recommender, 630-Question Practice Hub, Job Matching UI, Offer Review Flow, Mock Tests |
