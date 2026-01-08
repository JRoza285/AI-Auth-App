# Simple Auth App (React + Express + PostgreSQL)

This project contains a minimal login/register app with two roles: `admin` and `customer`.

Backend: `backend` (Express, PostgreSQL, JWT)
Frontend: `frontend` (React + fetch, built with Vite)

Setup

1. Install PostgreSQL and create a database:

```sql
CREATE DATABASE auth_db;
-- optional: CREATE USER auth_user WITH PASSWORD 'secret';
-- GRANT ALL PRIVILEGES ON DATABASE auth_db TO auth_user;
```

2. Run the migration to create the `users` table:

```bash
psql -d auth_db -f backend/migrations/001_create_users.sql
```

3. Configure environment for backend. Copy `backend/.env.sample` to `backend/.env` and set `DATABASE_URL` and `JWT_SECRET`.

4. Install and run backend:

```bash
cd backend
npm install
npm run dev
```

5. Install and run frontend:

```bash
cd frontend
npm install
npm run dev
```

Usage

- Register a user choosing `admin` or `customer` role.
- Login to receive a JWT stored in `localStorage` and access protected routes.
- Two example protected endpoints exist: `/api/admin-only` and `/api/customer-only`.

Notes

- This is a simple example for learning. Do not use direct `.env` secrets or default JWT in production.
- Passwords are hashed with `bcrypt` and JWTs signed with `JWT_SECRET`.
