# 🎬 CineMania

> **A Full-Stack Social Streaming Platform**

CineMania is a modern full-stack web application that combines movie discovery, streaming, and social networking into a single platform. Users can explore movies and TV series, manage watchlists, write reviews, interact with the community, track viewing history, and subscribe to premium plans for enhanced features.

This repository contains both the **Next.js frontend** and the **Express.js backend**.

---

## 📂 Repository Structure

```
Cinemania/
├── cinemania-client/     # Next.js Frontend
├── cinemania-server/     # Express.js Backend
└── README.md
```

---

# ✨ Features

## 👤 Authentication & Authorization

- Email & Password Authentication
- Google OAuth Login
- Email Verification (OTP)
- Forgot / Reset Password
- JWT Authentication
- Role-Based Access Control (Admin & User)
- Secure Session Management

---

## 🎥 Media Platform

- Browse Movies & TV Series
- Search & Filter
- Genre-based Discovery
- Trending & Recommended Content
- Continue Watching
- Watch History
- Watchlist Management

---

## 🌐 Social Features

- User Profiles
- Reviews & Ratings
- Threaded Comments
- Like Reviews
- Follow Users
- Activity Feed
- Notifications
- Achievement & Badge System

---

## 💳 Premium Features

- Stripe Payment Integration
- Subscription Plans
- Protected Streaming URLs
- Billing History
- Invoice Generation

---

## 🛠 Tech Stack

### Frontend

- Next.js (App Router)
- TypeScript
- Tailwind CSS
- TanStack Query
- TanStack Form
- Zod
- Axios
- Framer Motion
- Lucide React
- shadcn/ui

### Backend

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Prisma ORM
- Better Auth
- JWT
- Cloudinary
- Stripe
- Nodemailer
- Zod
- node-cron

---

# 📁 Frontend

Location:

```
cinemania-client/
```

### Environment Variables

Create a `.env.local`

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api/v1
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Install

```bash
cd cinemania-client
npm install
```

### Run

```bash
npm run dev
```

Runs on:

```
http://localhost:3000
```

---

# 📁 Backend

Location:

```
cinemania-server/
```

### Required Services

- PostgreSQL
- Cloudinary
- Stripe
- Google OAuth Credentials
- SMTP Email Service

### Environment Variables

Create a `.env`

```env
DATABASE_URL=

BETTER_AUTH_SECRET=
BETTER_AUTH_URL=

ACCESS_TOKEN_SECRET=
REFRESH_TOKEN_SECRET=

EMAIL_SENDER_SMTP_USER=
EMAIL_SENDER_SMTP_PASS=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

ADMIN_EMAIL=
ADMIN_PASSWORD=
```

### Install

```bash
cd cinemania-server
npm install
```

### Prisma

```bash
npm run generate
npm run migrate
```

### Run

```bash
npm run dev
```

Backend runs on:

```
http://localhost:5000
```

---

# 🚀 Running the Entire Project

### 1. Start the Backend

```bash
cd cinemania-server
npm install
npm run dev
```

### 2. Start the Frontend

```bash
cd ../cinemania-client
npm install
npm run dev
```

Visit

```
http://localhost:3000
```

---

# 📌 API

REST API

```
/api/v1
```

Authentication

```
/api/auth
```

---

# 🏗 Project Architecture

```
Frontend (Next.js)
        │
        ▼
 REST API (Express)
        │
        ▼
 PostgreSQL (Prisma)

Additional Services

• Better Auth
• Stripe
• Cloudinary
• Google OAuth
• Nodemailer
```

---

# 🎯 Highlights

- Modern App Router architecture
- Full TypeScript codebase
- Responsive UI
- Secure Authentication
- Role-based Dashboard
- Social Community Platform
- Stripe Subscription System
- PostgreSQL + Prisma
- Cloud Image Uploads
- Email Verification
- Achievement System

---

# 📜 License

ISC
