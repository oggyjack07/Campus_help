# 🎓 CampusHelp

### 🔗 **Live Demo:** [https://campushelp-eta.vercel.app/](https://campushelp-eta.vercel.app/)

> **Student-to-student work marketplace for college students in India**

> ⚠️ **Note:** This repository is a **showcase only**. The source code is **private**. 
> Feel free to explore the live demo above. For collaboration or code access inquiries, reach out via kisycoless@gmail.com / LinkedIn\\].

CampusHelp is a peer-to-peer platform where college students can post tasks (PPTs, project reports, design work, coding help) and get help from verified peers at student-friendly prices. Built with **Next.js, Supabase, and Tailwind CSS**.

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://campushelp-eta.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-green)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-blue)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📖 Table of Contents

- [Screenshots](#-screenshots)
- [Features](#-features)
- [Security & Privacy](#-security--privacy)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Roadmap](#-roadmap)
- [Contact](#-contact)

---

## 📸 Screenshots

### 🏠 Landing Page
![Landing Page](screenshots/01-landing.png)
_Clean hero section with CTA for students to sign up and start posting tasks._

### 🔐 Login / Signup
![Login](screenshots/02-login-signup.png)
_College-email based authentication with Supabase Auth._

### 📊 Student Dashboard
![Dashboard](screenshots/03-dashboard.png)
_Overview of posted requests, incoming offers, active chats, and notifications._

### 📝 Post a Request
![Post Request](screenshots/04-post-request.png)
_Post tasks like PPTs, reports, design work, or coding help with budget & deadline._

### 🤝 Send Offer
![Send Offer](screenshots/05-send-offer.png)
_Bid your own price and message on a posted task._

### 💬 Real-time Chat
![Chat](screenshots/06-chat.png)
_Private one-to-one chat with file sharing (max 10 MB)._

### 🔔 Notifications
![Notifications](screenshots/07-notifications.png)
_Real-time updates for offers, messages, reviews, and admin actions._

### 👥 Friends System
![Friends](screenshots/08-friends.png)
_Connect and collaborate with peers from your college._

### 🎨 Profile Management
![Profile](screenshots/09-profile.png)
_Profile photo, bio, college details, with privacy controls._

### ⭐ Reviews & Ratings
![Reviews](screenshots/10-reviews.png)
_Two-way reviews after task completion — build trust, not spam._

### 📝 Support Tickets
![Support](screenshots/11-support-ticket.png)
_Raise a ticket for issues; admins respond within the dashboard._

### 🔒 Security & Privacy Settings
![Security](screenshots/12-security-privacy.png)
_Blocked users, reported content, ID card privacy, and account controls._

### 🛡️ Admin Dashboard
![Admin](screenshots/13-admin-dashboard.png)
_Verification queue, analytics, chat monitoring, warnings, and activity logs._

---

## ✨ Features

### 👨‍🎓 Student Features
- 📝 **Post Requests** — PPTs, synopsis, reports, design, coding help
- 🤝 **Send Offers** — Propose your own price for tasks
- 💬 **Real-time Chat** — Private conversations with friends
- 📎 **File Sharing** — Share files and images (max 10 MB)
- ⭐ **Reviews & Ratings** — Two-way review system
- 🔔 **Notifications** — Real-time notifications for all activities
- 👥 **Friends System** — Connect with peers from your college
- 🎨 **Profile Management** — Photo upload with privacy controls
- 📝 **Support Tickets** — Raise issues directly to admins
- 🚩 **Report & Block** — Safety tools for every user

### 🛡️ Admin Features
- ✅ **User Verification** — Approve/reject with ID card review
- 📊 **Analytics Dashboard** — Real-time stats with charts
- 🚨 **Content Inspection** — Auto bad-word detection + manual review
- ⚠️ **Warning System** — Escalating warnings for violations
- 🚫 **Ban/Unban Users** — Temporary or permanent bans
- 💬 **Chat Management** — Monitor conversations, cleanup storage
- 📝 **Support Tickets** — Handle user complaints
- 📜 **Activity Logs** — Full audit trail of admin actions

---

## 🔒 Security & Privacy

CampusHelp is built with safety-first principles for a student community:

| Feature | Description |
|---------|-------------|
| 🏫 **College-verified users only** | No anonymous accounts |
| 🔐 **Private ID card storage** | Signed URLs, never public |
| ⏰ **Auto-delete ID cards** | Removed after 15 days post-verification |
| 🚩 **Report & Block system** | One-tap safety tools |
| 📍 **Public meeting places only** | Guidelines for offline meets |
| 🛡️ **Row Level Security (RLS)** | Enforced on **all** Supabase tables |
| 💾 **Auto data cleanup** | Chat & temp data removed after 5-6 days |
| 🔑 **Role-based access** | Admin actions fully logged & auditable |

---

## 🛠️ Tech Stack

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Frontend** | Next.js 15 (App Router) | React framework |
| **Language** | TypeScript | Type safety |
| **Styling** | Tailwind CSS | Utility-first CSS |
| **Icons** | Lucide React | Clean SVG icons |
| **Charts** | Recharts | Analytics visualizations |
| **Backend** | Supabase | Auth + PostgreSQL + Storage |
| **Deployment** | Vercel | Hosting & CI/CD |

---

## 🏗️ Architecture (High-Level)

```
┌──────────────┐      ┌──────────────────┐      ┌──────────────────┐
│  Next.js 15  │ ───► │  Supabase Auth   │ ───► │  PostgreSQL      │
│  (App Router)│      │  (JWT + RLS)     │      │  (RLS-enforced)  │
└──────────────┘      └──────────────────┘      └──────────────────┘
       │                       │                        │
       │                       ▼                        ▼
       │              ┌──────────────────┐      ┌──────────────────┐
       └────────────► │ Supabase Storage │      │  Realtime        │
                      │ (signed URLs)    │      │  (Chat + Notifs) │
                      └──────────────────┘      └──────────────────┘
```

---

## 🗺️ Roadmap

- [x] Student dashboard + posting flow
- [x] Real-time chat + file sharing
- [x] Reviews & ratings (two-way)
- [x] Admin panel with analytics
- [x] RLS on all tables
- [ ] Payment integration (Razorpay/UPI)
- [ ] Mobile app (React Native)
- [ ] AI-based task matching
- [ ] College leaderboard & badges

---

## 📬 Contact

- 🌐 **Live Demo:** [campushelp-eta.vercel.app](https://campushelp-eta.vercel.app/)
- 📧 **Email:** your.email@example.com
- 💼 **LinkedIn:** [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- 🐙 **GitHub:** [@yourusername](https://github.com/yourusername)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

> **Note:** This is a showcase repository. The production source code is maintained privately.
