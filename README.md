<div align="center">

# 💊 MedCare API

**REST API for MedCare, a medication reminder app: medicines, dosing schedules, intake history, adherence stats, and low-stock alerts.**

![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23000000.svg?style=flat&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=flat&logo=Prisma&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=flat&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=flat&logo=JSON%20web%20tokens)

</div>

> Visual Programming final project (Semester 3) at **Universitas Ciputra Surabaya** · Sep 2025 – Jan 2026 · Team of 3
>
> Android app: **[MedCare_Frontend](https://github.com/WesleyGoey/MedCare_Frontend)**

## Overview

MedCare helps elderly patients take their medication on time. This backend stores each user's medicines and dosing schedules, records every dose as taken or missed, and returns the numbers the app displays: weekly compliance rate, missed doses, recent activity, and medicines that are running low.

## Features

- **Authentication**: register and log in with JWT; passwords are hashed with bcrypt
- **Medicines**: CRUD with type, dosage, notes, current stock, and minimum stock
- **Schedules**: several reminder times per day; edit or delete a whole schedule or a single time
- **Dose tracking**: mark a dose as taken (stock −1), undo it (stock +1), or skip it (recorded as missed)
- **Adherence stats**: weekly compliance rate, weekly breakdown, missed doses, and recent activity
- **Low-stock alerts**: `LOW_STOCK` when stock reaches the minimum, `OUT_OF_STOCK` at zero
- **Validation**: every request body is checked with Zod, and errors go through one error middleware

## Tech Stack

| | |
| --- | --- |
| Runtime | Node.js, TypeScript |
| Framework | Express 5 |
| Database | PostgreSQL with Prisma ORM |
| Auth | JSON Web Token, bcrypt |
| Validation | Zod |

## Architecture

Each request goes through route → controller → service → Prisma.

```text
src/
├── routes/        # public-api.ts (register, login) and private-api.ts (JWT required)
├── middlewares/   # JWT auth and error handler
├── controllers/   # HTTP layer
├── services/      # Business logic and database queries
├── validations/   # Zod schemas
├── models/        # Request and response types
└── utils/         # Prisma client, environment, JWT helpers
prisma/            # Schema, migrations, seed script
```

```text
User 1─n Medicine 1─n Schedule 1─n ScheduleDetail (time) 1─n History (PENDING | DONE | MISSED)
```

## Getting Started

Requires Node.js and PostgreSQL.

```bash
git clone https://github.com/WesleyGoey/MedCare_Backend.git
cd MedCare_Backend
npm install
```

Create a `.env` file:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/medcare"
JWT_SECRET_KEY="replace-with-a-long-random-string"
PORT=3000
```

Run the migrations, optionally add demo data, and start the server:

```bash
npx prisma migrate dev
npx ts-node prisma/seed.ts   # demo user: seed@example.com / password123
npm run dev
```

The API is available at `http://localhost:3000/api`.

## API Endpoints

Every endpoint except register and login needs the header `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/register` | Create an account |
| `POST` | `/api/login` | Log in and receive a token |
| `GET` `PATCH` | `/api/profile` | View or update the profile |
| `POST` | `/api/logout` | Log out |
| `GET` | `/api/medicines` | List medicines (`?includeSchedule=true` to add schedules) |
| `GET` | `/api/medicines/low-stock` | Medicines at or below minimum stock |
| `GET` | `/api/medicines/:medicineId` | Medicine details |
| `POST` | `/api/medicines` | Add a medicine |
| `PATCH` `DELETE` | `/api/medicines/:medicineId` | Update or delete a medicine |
| `GET` | `/api/schedules` | All schedules with their times |
| `GET` | `/api/schedules/by-date?date=` | Schedules for one date |
| `GET` | `/api/schedules/:scheduleId` | Schedule details |
| `POST` | `/api/schedules` | Create a schedule with its times |
| `POST` | `/api/schedules/:scheduleId/details` | Add a time to a schedule |
| `PATCH` `DELETE` | `/api/schedules/:scheduleId` | Update or delete a schedule |
| `PATCH` `DELETE` | `/api/schedules/details/:detailId` | Update or delete one time |
| `PATCH` | `/api/history/details/:detailId/mark-taken` | Mark a dose as taken |
| `PATCH` | `/api/history/details/:detailId/undo-taken` | Undo a taken dose |
| `POST` | `/api/history/details/:detailId/skip` | Skip a dose |
| `GET` | `/api/history` | Full history |
| `GET` | `/api/history/compliance` | Compliance rate this week |
| `GET` | `/api/history/weekly-stats` | Day-by-day stats this week |
| `GET` | `/api/history/missed` | Missed doses this week |
| `GET` | `/api/history/recent` | Recent activity |
| `GET` | `/api/stock/alerts` | Low-stock alerts |

## Team

| Member | Contributions |
| --- | --- |
| [@WesleyGoey](https://github.com/WesleyGoey) | Database schema, protected API routes, medicine, schedule, and history services, seed data |
| [@nikiwoi](https://github.com/nikiwoi) | Migrations, dose actions (mark taken, skip, undo), schedule routes |
| [@FnJy-82](https://github.com/FnJy-82) | History endpoint fixes |
