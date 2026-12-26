# 📅 Booking Platform REST API

A RESTful Booking Platform built with **NestJS**, **TypeScript**, **Prisma ORM**, **PostgreSQL**, and **JWT Authentication**.

The application allows authenticated users to manage services while allowing customers to create bookings without authentication.

[Features](#features) · [Tech Stack](#tech-stack) · [Installation](#installation) · [Database](#database) · [Run](#run) · [API](#auth-api) · [Business Rules](#business-rules)

---

<a id="features"></a>

## 🚀 Features

- JWT Authentication
- User Registration
- User Login
- Service Management (CRUD)
- Booking Management
- PostgreSQL Database
- Prisma ORM
- Request Validation
- Secure Password Hashing with bcrypt

<a id="tech-stack"></a>

## 🛠 Tech Stack

| Area | Technologies |
|---|---|
| **Framework and Language** | ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma ORM](https://img.shields.io/badge/Prisma%20ORM-2D3748?style=flat-square&logo=prisma&logoColor=white) |
| **Authentication** | ![JWT Authentication](https://img.shields.io/badge/JWT%20Authentication-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Passport.js](https://img.shields.io/badge/Passport.js-34E27A?style=flat-square&logo=passport&logoColor=black) ![bcrypt](https://img.shields.io/badge/bcrypt-525252?style=flat-square) |
| **Validation** | ![class-validator](https://img.shields.io/badge/class--validator-6E40C9?style=flat-square) ![class-transformer](https://img.shields.io/badge/class--transformer-6E40C9?style=flat-square) |

<a id="project-structure"></a>

## 📁 Project Structure

```text
src
├── auth
├── users
├── services
├── bookings
├── prisma
├── common
├── app.module.ts
└── main.ts

prisma
├── schema.prisma
└── migrations
```

---

<a id="installation"></a>

## ⚙️ Installation

Clone the repository

```bash
git clone <repository-url>
```

Move into the project

```bash
cd booking-platform
```

Install dependencies

```bash
npm install
```

## ⚙️ Environment Variables

Create a `.env` file.

```env
DATABASE_URL=""

JWT_SECRET="your-secret-key"

JWT_EXPIRES_IN="7d"

PORT=3000
```

<a id="database"></a>

## 🗄️ Database

Generate Prisma Client

```bash
npx prisma generate
```

Run Migration

```bash
npx prisma migrate dev --name init
```

Open Prisma Studio

```bash
npx prisma studio
```

<a id="run"></a>

## ▶️ Run Application

Development

```bash
npm run start
```

Production

```bash
npm run build
npm run start:prod
```

---

<a id="auth-api"></a>

## 🔐 Authentication APIs

| Action | Method | Endpoint | Access |
|---|---|---|---|
| Register User | **POST** | `/api/auth/register` | Public API |
| Login | **POST** | `/api/auth/login` | Public API |

#### Register User: Body

```json
{
  "name": "test",
  "email": "test@example.com",
  "password": "123456"
}
```

#### Login: Body

```json
{
  "email": "test@example.com",
  "password": "123456"
}
```

#### Login: Returns

```json
{
  "access_token": "JWT_TOKEN"
}
```

## 👤 User API

| Action | Method | Endpoint | Access |
|---|---|---|---|
| Get Profile | **GET** | `/api/users/profile` | Authentication Required |

```text
Authorization: Bearer <JWT_TOKEN>
```

## 🛠 Service APIs

| Action | Method | Endpoint | Access |
|---|---|---|---|
| Create Service | **POST** | `/api/services` | Authentication Required |
| Get All Services | **GET** | `/api/services` | Public API |
| Get Service By ID | **GET** | `/api/services/:id` | Public API |
| Update Service | **PATCH** | `/api/services/:id` | Authentication Required |
| Delete Service | **DELETE** | `/api/services/:id` | Authentication Required |

#### Create Service: Body

```json
{
  "title": "Hair Cut",
  "description": "Professional haircut",
  "duration": 60,
  "price": 25,
  "isActive": true
}
```

## 📅 Booking APIs

| Action | Method | Endpoint | Access |
|---|---|---|---|
| Create Booking | **POST** | `/api/bookings` | Public API |
| Get All Bookings | **GET** | `/api/bookings` | Authentication Required |
| Get Booking By ID | **GET** | `/api/bookings/:id` | Authentication Required |
| Update Booking Status | **PATCH** | `/api/bookings/:id/status` | Authentication Required |
| Cancel Booking | **DELETE** | `/api/bookings/:id` | Authentication Required |

#### Create Booking: Body

```json
{
  "customerName": "test",
  "customerEmail": "test@example.com",
  "customerPhone": "0123456789",
  "serviceId": "SERVICE_ID",
  "bookingDate": "2026-07-20",
  "bookingTime": "10:00",
  "notes": "Morning appointment"
}
```

#### Update Booking Status: Body

```json
{
  "status": "CONFIRMED"
}
```

**Available Status:** `PENDING` · `CONFIRMED` · `CANCELLED` · `COMPLETED`

---

<a id="business-rules"></a>

## 📋 Business Rules

- Customers can create bookings without authentication.
- Only authenticated users can manage services.
- A booking must belong to an existing service.
- Booking dates cannot be in the past.
- Cancelled bookings cannot be marked as completed.
- Passwords are securely hashed using bcrypt.
- JWT is required for all protected endpoints.

## 📦 Prisma Commands

| Task | Command |
|---|---|
| Generate Client | `npx prisma generate` |
| Create Migration | `npx prisma migrate dev --name init` |
| Reset Database | `npx prisma migrate reset` |
| Open Prisma Studio | `npx prisma studio` |

## 🔒 Authentication

Protected endpoints require:

```text
Authorization: Bearer <JWT_TOKEN>
```

---

## 👨‍💻 Author

Developed using:

- NestJS
- Prisma ORM
- PostgreSQL
- TypeScript
- JWT Authentication
