# 🎓 CampusHelp

LINK campuus help.....


<<  https://campushelp-eta.vercel.app/  >>



> **Student-to-student work marketplace for college students in India**

CampusHelp is a peer-to-peer platform where college students can post tasks (PPTs, project reports, design work, coding help) and get help from verified peers at student-friendly prices. Built with Next.js, Supabase, and Tailwind CSS.

[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-green)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-blue)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📖 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [Documentation](#-documentation)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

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

### 🛡️ Admin Features
- ✅ **User Verification** — Approve/reject with ID card review
- 📊 **Analytics Dashboard** — Real-time stats with charts
- 🚨 **Content Inspection** — Auto bad-word detection + manual review
- ⚠️ **Warning System** — Escalating warnings for violations
- 🚫 **Ban/Unban Users** — Temporary or permanent bans
- 💬 **Chat Management** — Monitor conversations, cleanup storage
- 📝 **Support Tickets** — Handle user complaints
- 📜 **Activity Logs** — Full audit trail of admin actions

### 🔒 Privacy & Safety
- 🏫 College-verified users only
- 🔐 Private ID card storage (signed URLs)
- ⏰ Auto-delete ID cards after 15 days
- 🚩 Report & Block system
- 📍 Public meeting places only
- 🛡️ Row Level Security (RLS) on all tables
- 💾 Data cleanup tools (5-6 days auto-delete)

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

## 🚀 Quick Start

### Prerequisites

- Node.js 20+ ([download](https://nodejs.org/))
- npm or yarn
- Supabase account ([signup free](https://supabase.com/))
- Git ([download](https://git-scm.com/))

### Installation (5 minutes)

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/campushelp.git
cd campushelp

# 2. Install dependencies
npm install

# 3. Create .env.local file (see Environment Variables section)
# ...

# 4. Run development server
npm run dev
