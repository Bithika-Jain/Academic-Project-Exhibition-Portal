# Project Exhibition Portal

An academic collaboration platform built to bridge the gap between faculty researchers and students looking for meaningful project work. Faculty can submit proposals for peer evaluation, students can discover and apply to approved projects, and administrators keep everything running smoothly behind the scenes.

---

## What the Platform Does

### 🎓 Students
- Explore faculty-posted projects that have cleared the peer review process.
- Submit applications to up to **3 projects** of your choice.
- Track application outcomes in real time — `Pending`, `Selected`, or `Rejected`.
- First-time login triggers a mandatory password reset for account security.

### 🔬 Faculty
- Draft and submit project proposals *(abstract capped at 500 words)* for departmental review.
- Participate in peer evaluation for proposals submitted by colleagues in the same research area.
- A proposal clears review only when **all 5 assigned reviewers** give their approval — a single rejection is enough to block it.
- Access detailed reviewer feedback (decision + comments) for your own proposals.
- Shortlist and select students from the pool of applicants on your approved projects.
- Review assignments are distributed evenly; no faculty member holds more than **7 pending reviews** at once.

### 🛠️ Admin
- Create and manage accounts for both students and faculty using defined ID formats.
- Reset or remove accounts along with all associated data.
- System auto-generates default passwords based on user details.
- Admin access is scoped to account management only — project content and student applications remain private.

---

## 🚀 Live Demo

**URL:** [https://project-exhibition-portal.onrender.com](https://project-exhibition-portal.onrender.com)

| Role | Credential | Password |
|------|-----------|----------|
| Faculty | `123456` | `CompDr.` |
| Student | `24CSE12345` | `010100` |
| Admin | `admin123` | `admin123` |

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT, bcrypt.js |
| Frontend | Vanilla JS, HTML5, CSS3 |
| Hosting | Render |

---

## ⚙️ How It Works

### 1. Account Setup *(Admin)*
The admin provisions all user accounts before the platform goes live.

- **Students** are registered using their Registration Number (`YYBBBNNNNN`, e.g. `24BCE10076`) and date of birth. The DOB in `ddmmyy` format becomes their initial password.
- **Faculty** receive a 6-digit Login ID and are assigned a research area. Their default password is derived from the first 4 letters of their research area combined with the first 3 letters of their name.

### 2. First Login
Every user — student or faculty — is prompted to update their password the moment they first sign in.

### 3. The Project Lifecycle
Once a faculty member submits a proposal, the system automatically identifies 5 colleagues from the same research area and assigns the proposal to them for review, rotating assignments to keep workloads balanced. The proposal sits in **pending** state until all five have weighed in.

- ✅ Full approval from every reviewer → **Approved**
- ❌ Any single rejection → **Rejected** *(with full reviewer feedback for revision)*

Rejected proposals can be revised and resubmitted as a new proposal.

### 4. Student Applications
Only approved projects appear in the student-facing listing. Students may apply to at most **3 projects**. When a faculty member selects a student, that student's remaining open applications are automatically closed.

---

## 📁 Repository Layout

```
/
├── server.js       # API routes and core application logic
├── package.json    # Dependencies and run scripts
├── public/
│   └── index.html  # Single-page frontend
└── README.md
```
