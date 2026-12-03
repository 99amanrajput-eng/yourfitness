# Your Fitness — Full-Stack Fitness Tracking Platform

**Your Fitness** is a production-ready, full-stack fitness tracking web application built with **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, **Recharts**, **TanStack Query**, **Node.js**, **Express.js**, **Prisma ORM**, and **PostgreSQL**.

---

## Key Features

- **Authentication & Security**: User registration, login/logout, email verification, forgot/reset password, JWT access tokens + secure HTTP-only refresh token cookies with rotation, bcrypt password hashing, rate limiting, Helmet headers, and Role-Based Access Control (`USER` and `ADMIN`).
- **User Dashboard**: Live daily steps, calories burned & consumed, workout duration, current weight & BMI, water intake progress, active workout streak, weekly charts, and monthly summaries.
- **Workout Management**: Exercise browser across 8 muscle groups (Chest, Back, Shoulders, Arms, Legs, Abs, Cardio, Full Body), live start/stop workout timer, custom workout logger with sets/reps/weights, edit/delete history, and weekly workout plans.
- **Nutrition Tracking**: Searchable food database, meal logging across Breakfast/Lunch/Dinner/Snacks, calorie & macro (Protein, Carbs, Fat) progress bars and pie charts.
- **Water Intake Tracker**: One-click hydration buttons (+250/500/750 ml), custom entries, entry removal, customizable daily goal, and 7-day hydration chart.
- **Weight & Body Metrics**: Track weight, height, auto-calculated BMI, body fat %, chest, waist, hips, arms, and legs with historical trend line charts.
- **Goals & Achievements**: Weight, workout, step, calorie, and water goals, daily/weekly challenges, automatic badge unlocking, and completion notifications.
- **Analytics Dashboard**: Interactive date-range filtering, daily/weekly/monthly reports, calorie balance, weight progression, personal records (PRs), and category breakdowns.
- **Admin Dashboard**: Role-protected panel for managing users (activate/deactivate), system exercises, food database, workout categories, reports, and global settings.

---

## Project Structure

```
your-fitness/
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── validators/
│   │   ├── app.ts
│   │   └── server.ts
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── services/
│   │   ├── styles/
│   │   └── types/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
├── shared/
│   ├── constants/
│   └── types/
├── docker-compose.yml
├── API_DOCS.md
└── README.md
```

---

## Local Setup Instructions

### Prerequisites
- Node.js 20+
- PostgreSQL 15+ (or Docker Desktop)

### 1. Configure Environment Variables
Copy the `.env.example` files:
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```
Update `backend/.env` with your PostgreSQL `DATABASE_URL` and strong `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` values.

> **External Integrations (Optional):**
> - **Email Notifications**: Provide `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` in `backend/.env` for real emails via Nodemailer. When unset in development, verification and password-reset links log to the server console and return a development preview token.
> - **Cloud Image Storage**: Provide `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` in `backend/.env` for Cloudinary avatar uploads. When unset, uploaded images safely store as bounded data URIs.

### 2. Database Migration & Seed Data
```bash
cd backend
npm install
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
```

Seeded Demo Accounts:
- **Standard User**: `demo@yourfitness.app` / `User123!`
- **Admin User**: `admin@yourfitness.app` / `Admin123!`

### 3. Start Backend & Frontend
```bash
# Terminal 1: Backend (http://localhost:5000, Swagger UI at /api/docs)
cd backend
npm run dev

# Terminal 2: Frontend (http://localhost:3000)
cd frontend
npm install
npm run dev
```

---

## Running with Docker Compose

```bash
cp .env.example .env
docker compose up --build -d
# Run seed inside backend container after startup:
docker compose exec backend npx prisma db seed
```

---

## Running Automated Tests

```bash
# Backend auth, API integration, authorization & validation tests
cd backend
npm test

# Frontend component & user-flow tests
cd frontend
npm test
```

---

## Production Build & Deployment

- **Backend**:
  ```bash
  cd backend
  npm run build
  npx prisma migrate deploy
  npm start
  ```
- **Frontend**:
  ```bash
  cd frontend
  npm run build
  npm start
  ```
Deploy the frontend to Vercel/Cloudflare/Node server (pointing `NEXT_PUBLIC_API_URL` to your deployed API) and the backend + PostgreSQL database to Railway, Render, Fly.io, AWS ECS, or any Docker host.
