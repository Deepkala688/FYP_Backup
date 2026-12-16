# Emergency Response and Dispatch Coordination System — Starter

This is an initial React + Express + PostgreSQL starter for the login, citizen registration and administrator dashboard screens.

## Requirements
- Node.js 20+
- PostgreSQL 15+
- npm

## 1. Database
Create a PostgreSQL database named `emergency_response`.
Run `database/schema.sql` in pgAdmin's Query Tool or with `psql`.

## 2. Backend
```bash
cd backend
cp .env.example .env
npm install
npm run dev
```
Edit `.env` and set your PostgreSQL credentials and a long random JWT secret.

Optional demo admin:
```bash
npm run seed:admin
```
The script reads `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` from `.env`.

## 3. Frontend
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite (normally http://localhost:5173).

## Demo flow
- Register a normal citizen account.
- Sign in and view the dashboard.
- The dashboard currently uses clearly labelled sample incident/responder records until the emergency and responder APIs are implemented.
- The backend includes a protected admin summary endpoint. Create an admin using the seed script to test it.

## Important project notes
- Public registration always creates a `citizen` account. Do not let visitors choose `admin` or `responder` roles.
- Create responder accounts through a future administrator workflow or controlled database seed.
- This is a development prototype, not a real emergency service. Do not enter real personal or emergency data.
- The dashboard sample records are placeholders, not live emergency data.
- The proposal currently specifies MongoDB/MERN. You have chosen PostgreSQL, so confirm this change with your supervisor and update the proposal's technology-stack/resources sections. With PostgreSQL, call the stack React + Node.js + Express + PostgreSQL, not MERN.
