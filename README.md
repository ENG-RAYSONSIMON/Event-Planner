# Event Planner

**Create events, invite people and track their RSVPs.** A full-stack TypeScript app with JWT login, a REST API and a React dashboard.

<!-- DEMO GIF: record a 20-30 second screen capture (register, create event, invite, RSVP), save it as docs/demo.gif, then replace this line with:
![Event Planner demo](docs/demo.gif)
-->

## What it does

- **Accounts:** register and log in; passwords are hashed with `bcryptjs` and sessions use JWT.
- **Events:** create, edit and delete events with a title, description, location, start and end time, and a status (`draft`, `published`, `cancelled`).
- **Invitations:** an organizer invites registered users to an event and sees who has replied.
- **RSVPs:** invited users answer `accepted`, `declined` or `maybe` from their dashboard.
- **Access rules enforced on the server:** only the organizer can edit, delete or invite; only the invited user can change their own RSVP.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, React Router, Zustand, React Hook Form, Axios, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript, JWT, bcryptjs |
| Database | PostgreSQL (plain SQL schema, enums, foreign keys, `updated_at` triggers) |
| Docker | Dockerfile for the API (Node 18 Alpine) and Docker Compose with an optional PostgreSQL 16 container that loads the schema on first start |

## Project layout

```text
backend/    Express + TypeScript API (modules: auth, users, events, invitations)
frontend/   Vite + React app that consumes the API
```

## Run it with Docker (recommended)

The API and its PostgreSQL database run in containers, so you don't install PostgreSQL. You need Docker and Docker Compose.

```bash
cd backend
cp .env.example .env
```

In `backend/.env`, set a long random `JWT_SECRET` and change `DOCKER_DB_HOST` to `postgres`, then start both containers:

```bash
docker compose --profile docker-db up --build
```

The API is on http://localhost:5000. On the first start, PostgreSQL creates the `event_planner` database and loads `backend/src/docs/schema.sql` for you. Then start the frontend (below).

Already have PostgreSQL on your own machine? Run only the API container, and it connects to your local database:

```bash
docker compose up --build app
```

## Run it without Docker

You need Node.js and PostgreSQL.

**1. Database**

```bash
createdb event_planner
psql -d event_planner -f backend/src/docs/schema.sql
```

**2. Backend** (runs on http://localhost:5000)

```bash
cd backend
cp .env.example .env      # then set DB_PASSWORD and a long random JWT_SECRET
npm install
npm run dev
```

## Frontend (needed with either option)

The frontend runs on http://localhost:5173.

```bash
cd frontend
cp .env.example .env      # VITE_API_BASE_URL defaults to http://localhost:5000/api
npm install
npm run dev
```

Open http://localhost:5173, register two users and try the flow: create an event with the first, invite the second, then answer the invitation as the second user.

## API at a glance

Base URL: `http://localhost:5000/api`. Protected routes need `Authorization: Bearer <token>`.

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| POST | `/auth/register`, `/auth/login` | No | Create an account, get a token |
| GET | `/events`, `/events/:id` | No | List and read events |
| POST | `/events` | Yes | Create an event |
| PATCH / DELETE | `/events/:id` | Organizer | Update or delete an event |
| GET | `/events/me/organized` | Yes | Events I organize |
| POST / GET | `/events/:eventId/invitations` | Organizer | Invite a user, list invitations |
| GET | `/invitations/me` | Yes | My invitations |
| PATCH | `/invitations/:invitationId/rsvp` | Invited user | Answer an invitation |
| GET | `/health` | No | Health check |

Full request and response examples are in [`backend/README`](backend/README).

## Roadmap

- [ ] Automated tests for the API and the key UI flows
- [ ] GitHub Actions: type-check, lint and test on every push
- [ ] Require login for `GET /users` and invite by email address, so user emails are not publicly listed
- [ ] Email notification when someone is invited
- [ ] Event detail page with guest list and RSVP counts
- [ ] Search, filters and pagination on the events list
- [ ] Live demo deployment
