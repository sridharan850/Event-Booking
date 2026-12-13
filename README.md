# StageVault — Event Ticket Booking System

[![CI](https://github.com/<OWNER>/<REPO>/actions/workflows/ci.yml/badge.svg)](https://github.com/<OWNER>/<REPO>/actions/workflows/ci.yml)

> Replace `<OWNER>/<REPO>` above with your GitHub repository slug after pushing (`git remote add origin ... && git push -u origin main`) to activate the live green CI badge.

A full-stack **Event Ticket Booking System** built from scratch following **Test-Driven Development (Red → Green → Refactor)**.

## Live Deployment

- **Frontend App (Netlify Production)**: https://stagevault-tickets.netlify.app/
- **Deploy Permalink**: https://6b1e12290ba4c60498285795--stagevault-tickets.netlify.app/
- **Netlify Project Dashboard**: https://app.netlify.com/projects/stagevault-tickets
- **Backend API**: _Pending separate Node/SQLite cloud host (`backend/` via Render Blueprint `render.yaml` or Docker; set `VITE_API_URL=<BACKEND_URL>/api` on Netlify and `CORS_ORIGIN=https://stagevault-tickets.netlify.app` on backend)_

## Tech Stack

- **Backend**: Node.js, TypeScript, Express, Prisma ORM + SQLite (file-based WAL mode), JWT (`jsonwebtoken`), `bcrypt`, `zod`, Jest + Supertest
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, React Router, Framer Motion, Axios, Vitest + React Testing Library
- **Tooling & DevOps**: Docker & Docker Compose, GitHub Actions CI, ESLint

## Monorepo Structure

```
/backend               Layered Express API (routes → controllers → services → repositories)
/frontend              Responsive React + Tailwind + Framer Motion SPA
/prompts               TDD workflow and specification notes
/.github/workflows     GitHub Actions CI pipeline (lint, build, test, docker compose validate)
docker-compose.yml     Full-stack container orchestration
render.yaml            Render Blueprint for backend + persistent SQLite disk
README.md              Setup, architecture, CI, Docker, and verification guide
```

## Quick Start

### Option A: Docker Compose (Recommended)

Start both the seeded Express + SQLite API and the Nginx-served React frontend in one command:

```bash
docker compose up --build
```

- **Frontend App**: http://localhost:5173
- **Backend API**: http://localhost:4000

### Option B: Local Development

#### 1. Backend Setup & Seed

```bash
cd backend
npm install
npx prisma generate
npx prisma db push
npm run prisma:seed
npm run dev
```

The API listens on `http://localhost:4000` by default.

#### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The Vite dev server runs on `http://localhost:5173` and proxies `/api` requests to `http://localhost:4000`.

## Seeded Demo Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| **ADMIN** | `admin@eventpulse.com` | `Admin123!` |
| **USER** | `user@eventpulse.com` | `User123!` |

## API Endpoints

- `GET /api/health` — API health check
- `POST /api/auth/verify-user` — Verify if an email is registered before unlocking login
- `POST /api/auth/register` — Register a `USER` account
- `POST /api/auth/login` — Authenticate and receive JWT
- `GET /api/events` — List upcoming events (JWT required)
- `GET /api/events/search` — Filter by `name`, `venue`, `category`, `dateFrom`, `dateTo`, `minPrice`, `maxPrice` (JWT required)
- `POST /api/events` — Create event (ADMIN only; returns `409 DUPLICATE_EVENT_CODE` on duplicate `eventCode`)
- `PUT /api/events/:id` — Update event (ADMIN only)
- `DELETE /api/events/:id` — Delete event (ADMIN only)
- `POST /api/events/:id/book` — Atomic transactional ticket booking `{ tickets, currency, paymentMethod }` (JWT required)
- `POST /api/events/:id/add-seats` — Add seats `{ seats }` (ADMIN only)
- `GET /api/events/:id/reviews` — List event reviews and rating summary (JWT required)
- `POST /api/events/:id/reviews` — Submit a 1–5 star review and comment (JWT required)
- `GET /api/bookings/me` — Get current user's bookings (JWT required)
- `POST /api/bookings/:id/cancel` — Atomic owner-only pre-event booking cancellation (JWT required)
- `GET /api/users/me` — Get authenticated user account & `UserProfile` details (JWT required)
- `PUT /api/users/me` — Create or update user name and `UserProfile` details (JWT required)

## Testing, Concurrency & Lint

```bash
# Backend lint, build, concurrency stress test & full Jest suite
cd backend
npm run lint
npm run build
npm test
npm test -- tests/booking-concurrency.test.ts

# Frontend lint, production build & Vitest suite
cd frontend
npm run lint
npm run build
npm test
```
