# TaskFlow

A Todoist-inspired personal task manager built with **React 18 + Vite + Tailwind CSS**.

## Features

- ✅ Add, edit, delete, and complete tasks
- 🗓 Natural language due date parsing ("Submit report tomorrow at 3pm")
- 📁 Projects with colour coding and sections
- 🏷 Labels / tags with custom colours
- 🔁 Recurring tasks (daily / weekly / monthly)
- 🔔 Browser notifications + in-app toasts
- 📊 Productivity stats dashboard
- 🌙 Dark / light mode
- 🔐 JWT-based session management (localStorage)
- 📱 Fully responsive (mobile + desktop)

## Auth Architecture

Authentication is entirely client-side and uses localStorage — no backend required.

| Piece | Location | Purpose |
|---|---|---|
| User accounts | `localStorage.taskflow_users` | Hashed (SHA-256) credentials |
| JWT token | `localStorage.taskflow_token` | Signed session token, 7-day TTL |
| Device secret | `localStorage.taskflow_secret` | Per-device signing key |
| Task data | `localStorage.taskflow_data_{userId}` | Per-user workspace |

On every app load, `AuthContext` calls `verifyToken()` to restore the session automatically. If the token is missing, expired, or tampered, the user is redirected to `/login`.

> **Note:** For a production app, move signing to a real server (e.g. Node + jsonwebtoken). The client-side signing here is for demo purposes.

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm run dev

# 3. Open http://localhost:5173
```

## Demo Account

If you don't want to register, click **"Fill demo credentials"** on the login page.  
The demo account is auto-created on first use:

- **Email:** `demo@taskflow.app`
- **Password:** `Demo1234!`

## Project Structure

```
src/
├── context/
│   ├── AuthContext.jsx    # Auth state + JWT lifecycle
│   ├── TaskContext.jsx    # Tasks/projects state (per-user)
│   └── ThemeContext.jsx   # Dark/light mode
├── hooks/
│   ├── useFilteredTasks.js   # Task filter + sort logic
│   └── useNotifications.js   # Browser + toast notifications
├── utils/
│   ├── jwt.js             # Token creation, verification, storage
│   ├── userStore.js       # User CRUD with SHA-256 hashed passwords
│   ├── dateUtils.js       # NLP date parsing + formatting
│   └── taskDefaults.js    # Seed data for new accounts
├── pages/
│   ├── AuthPage.jsx       # Login + Register
│   ├── TodayPage.jsx
│   ├── UpcomingPage.jsx
│   ├── AllTasksPage.jsx
│   └── ProjectPage.jsx
├── components/
│   ├── layout/
│   │   ├── Layout.jsx     # App shell (sidebar + outlet + toasts)
│   │   ├── Sidebar.jsx    # Nav, projects, user info, logout
│   │   └── PageShell.jsx  # Header + filter bar shared by pages
│   ├── tasks/
│   │   ├── TaskCard.jsx
│   │   ├── TaskModal.jsx  # Full edit modal (details + subtasks)
│   │   ├── TaskList.jsx
│   │   └── AddTaskBar.jsx # Quick-add with NLP parsing
│   ├── stats/
│   │   └── StatsPanel.jsx
│   └── ui/
│       ├── icons.jsx
│       ├── Badge.jsx      # PrioBadge, LabelChip, DuePill
│       ├── Checkbox.jsx
│       ├── Modal.jsx
│       ├── NotifToast.jsx
│       └── LoadingScreen.jsx
├── App.jsx                # Route definitions + auth guards
└── main.jsx               # Entry point
```

## Build for Production

```bash
npm run build
# Output in dist/
```
