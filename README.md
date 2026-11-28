# HackFlow ⚡

> **All-in-One Hackathon Management Platform** — Streamlining event creation, team formation, project submissions, judging workflows, and live organizer analytics.

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?style=flat-square&logo=mongodb)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-shadcn/ui-06B6D4?style=flat-square&logo=tailwindcss)

---

## Architecture

```mermaid
flowchart LR
    P[Participants & Judges] --> FE[React 18 + TypeScript + shadcn/ui]
    FE -->|TanStack Query + Axios| API[Express 5 REST API]
    API -->|JWT + Helmet| AUTH[Role-Based Auth]
    API --> DB[(MongoDB)]
    API --> CLD[(Cloudinary Media)]
    API --> MAIL[Nodemailer / Gmail API]
```

---

## ✨ Key Features

- **Organizer Dashboard** — Create and configure hackathons, manage tracks, timelines, and participant approvals.
- **Team & Submission Management** — Team creation, invite flows, and project submission portals with media uploads.
- **Analytics & Visual Insights** — Real-time registration and submission metrics powered by Recharts.
- **Automated Email Notifications** — Transactional emails for registrations, team invites, and status updates via Nodemailer & Google APIs.
- **Modern Accessible UI** — Built with React 18, TypeScript, Tailwind CSS, Radix/shadcn UI primitives, Framer Motion, and Zustand.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), Zustand, TanStack Query, Recharts, Framer Motion, Zod |
| **Backend** | Node.js, Express 5, MongoDB (Mongoose 9), JWT, Bcrypt, Helmet, Multer, Cloudinary, Nodemailer, Google APIs |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/RAGHAV-0202/HackFlow.git
cd HackFlow
```

### 2. Backend Setup
```bash
cd Backend
npm install
npm run dev
```

### 3. Frontend Setup
```bash
cd Frontend
npm install
npm run dev
```
