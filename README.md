# CityConnect — Interdepartmental Project Management Platform

CityConnect is a web-based platform built for urban governance, enabling multiple government departments to collaborate on city-wide projects. It centralizes project tracking, resource allocation, document management, team communication, and AI-assisted decision-making in a single application.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [User Roles and Permissions](#user-roles-and-permissions)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Firebase Setup](#firebase-setup)

---

## Overview

CityConnect addresses the coordination challenges that arise when multiple municipal departments work on overlapping city-wide projects. It provides a unified workspace where:

- Super users administer the entire system
- Supervisors manage their assigned department
- Officers create and track projects and tasks
- Public users can view active projects and participate in discussions

The platform is context-aware: the AI assistant, navigation, and data visibility all adapt based on the logged-in user's role and department.

---

## Features

### Dashboard
Real-time overview of total projects, active projects, overdue tasks, and team members. Quick-action links to the most-used modules.

### Project Management
- Create, update, and delete projects with status tracking
- Progress bar per project
- Sub-collections for tasks, team members, and comments
- Per-project Gantt chart view

### Task Management
- Kanban-style task board with drag-and-drop (via @hello-pangea/dnd and @dnd-kit)
- Task priorities and due dates
- Real-time task updates backed by Firestore

### Department Management
- Create and manage departments with active/inactive status
- Assign supervisors to departments
- Role-scoped views: supervisors can only manage their own department

### Document Management
- Upload, organize, and share documents across departments
- Access control based on user role

### Real-Time Chat
- Direct messaging between users
- File and image attachments via Firebase Storage
- Emoji picker and message reactions
- Typing indicators and read receipts
- Real-time updates via Firestore onSnapshot

### Discussion Forum
- Department-scoped discussions with tagging (question, discussion, announcement)
- Like and comment on posts
- Filter by tag, department, or keyword

### Resource Management
- Track and allocate resources across departments
- Supervisor-level resource oversight

### Conflict Analysis
- Spatial conflict detection using the Haversine formula (500 m proximity threshold)
- Temporal conflict detection for overlapping project timelines
- Severity scoring and resolution recommendations

### AI Assistant — CityServe
A floating AI assistant powered by Mistral-7B via Hugging Face that adapts to context:
- On project pages: answers questions about the current project, team, tasks, and updates
- Globally: guides users through project management, chat, documents, and departments
- Quick-action shortcuts for common queries
- Graceful fallback responses when the API is unavailable

### Advanced AI Features
- Project Insights: governance-aware analysis for Indian urban governance context
- Milestone Analysis: critical path, risk assessment, inter-departmental dependencies
- Meeting Summary Generator: structured summaries from raw meeting notes
- Resource Allocation Optimizer: cross-department sharing recommendations
- Status Report Generator: automated project status reports
- Task Suggestions: AI-generated tasks based on project context
- Budget Optimization: AI-driven budget reallocation recommendations

### Theme Support
Light and dark mode toggle, persisted via React context throughout the app.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite |
| Routing | React Router DOM v6 |
| Styling | Tailwind CSS, Framer Motion |
| State and Data Fetching | TanStack React Query v5 |
| Backend and Database | Firebase (Auth, Firestore, Storage) |
| AI | Hugging Face Inference API (Mistral-7B), Google Generative AI |
| Drag and Drop | @hello-pangea/dnd, @dnd-kit |
| Charts | Recharts, React Google Charts |
| Maps | React Leaflet, Mapbox GL, React Map GL |
| Real-Time | Firestore onSnapshot listeners |
| Icons | Lucide React |
| Emoji | @emoji-mart/react |

---

## Project Structure

```
src/
├── components/
│   ├── ai/                  # AI chatbot, summary, task prioritization
│   ├── auth/                # Login and Register pages
│   ├── documents/           # Document dashboard
│   ├── project/             # Project details, header, tasks sub-components
│   ├── ui/                  # Shared UI primitives
│   ├── AIAssistant.jsx      # Floating CityServe AI assistant
│   ├── AIFeatures.jsx       # Advanced AI tools panel
│   ├── BudgetAnalytics.jsx  # Budget tracking
│   ├── Chat.jsx             # Real-time direct messaging
│   ├── ConflictAnalysis.jsx # Project conflict detection UI
│   ├── DepartmentManagement.jsx
│   ├── Forum.jsx            # Discussion forum
│   ├── GanttChart.jsx       # Timeline / Gantt view
│   ├── Home.jsx             # Dashboard
│   ├── Projects.jsx         # Project list and creation
│   ├── ProjectDetails.jsx   # Single project view
│   ├── Resources.jsx        # Resource allocation
│   ├── TaskBoard.jsx        # Kanban task board
│   └── UserManagement.jsx   # Super-user only user management
├── contexts/
│   ├── AuthContext.jsx      # Auth state, role, permissions
│   └── ThemeContext.jsx     # Dark/light mode
├── services/
│   ├── aiService.js         # Hugging Face fallback response logic
│   ├── chatService.js       # Firestore chat CRUD and React Query hooks
│   ├── conflictAnalysis.js  # Spatial and temporal conflict detection
│   ├── departmentService.js
│   ├── projectService.js    # Project/task/team CRUD and React Query hooks
│   ├── taskService.js       # Task-specific React Query hooks
│   └── userService.js       # User/department CRUD, roles, permissions
├── constants/
│   └── roles.js             # Role and permission enumerations
├── lib/
│   ├── huggingface.js       # Mistral-7B wrappers for AI features
│   └── utils.jsx
├── scripts/
│   └── createSuperUser.js   # Utility to seed a super user account
├── App.jsx                  # Root layout, routing, sidebar, auth guard
├── firebase.js              # Firebase app initialization
└── main.jsx
```

---

## User Roles and Permissions

| Role | Access |
|---|---|
| Super User | Full access: manages all users, departments, projects, budgets, resources |
| Supervisor | Manages assigned department: projects, resources, documents, staff, budget view |
| Officer | Creates and manages projects, handles tasks and documents, views budget |
| Public | Views tasks; participates in forum and chat |

Navigation items are filtered client-side based on the authenticated user's role. Firestore user documents are the authoritative source for role enforcement.

---

## Getting Started

### Prerequisites

- Node.js 18 or higher
- A Firebase project (see Firebase Setup section below)
- A Hugging Face API key

### Installation

```bash
git clone <repository-url>
cd <project-directory>
npm install
```

### Development

```bash
npm run dev
```

The app runs at http://localhost:5173 by default.

### Build

```bash
npm run build
```

---

## Environment Variables

Create a `.env` file in the project root:

```
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
VITE_HUGGINGFACE_API_KEY=your_huggingface_api_key
```

All VITE_ prefixed variables are bundled into the client. Do not store server-only secrets here.

---

## Available Scripts

| Script | Description |
|---|---|
| npm run dev | Start the Vite development server with HMR |
| npm run build | Build for production |
| npm run preview | Preview the production build locally |
| npm run lint | Run ESLint across all JS/JSX files |

---

## Firebase Setup

1. Create a project at https://console.firebase.google.com
2. Enable Authentication with Email/Password provider
3. Enable Firestore Database
4. Enable Storage
5. Copy your web app config values into the .env file

### Firestore Collections

| Collection | Purpose |
|---|---|
| users | User profiles, roles, department assignment |
| departments | Department records and supervisor assignment |
| projects | Project documents |
| projects/{id}/tasks | Per-project tasks |
| projects/{id}/team | Per-project team members |
| projects/{id}/comments | Per-project comments |
| chats | Direct message threads |
| chats/{id}/messages | Messages within a chat thread |
| forum | Discussion posts with comments and likes |

### Seeding a Super User

A utility script is provided to create the initial super user account:

```bash
node src/scripts/createSuperUser.js
```

