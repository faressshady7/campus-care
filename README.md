# Campus Care

A mobile app for reporting and managing campus facility issues. Students and staff report a problem with a photo, a facility manager assigns it, and a worker fixes it and leaves updates.

Built by a team of six for our Software Engineering course at the German International University (GIU), May 2026.

## What each role can do

| Role | Actions |
|---|---|
| Community member | Report an issue with a photo, category and location; follow its status; delete it while it is still pending |
| Facility manager | See all issues, assign workers, change status, delete issues |
| Worker | See assigned issues, mark them in progress, add comments and photos |
| Admin | View, deactivate and delete users, and manage issues through the API |

Issues move through four statuses: `PENDING`, `IN_PROGRESS`, `RESOLVED` and `CLOSED`.

## Tech stack

- **Mobile app:** React Native, Expo, React Navigation, Axios
- **API:** Node.js, Express, JWT authentication, bcrypt
- **Database:** PostgreSQL with Prisma
- **Images:** Cloudinary, with photos resized and compressed on the phone before upload

## My role

I was the Database & Config Lead. I was responsible for the Prisma schema, the seed script, the database and Cloudinary configuration, the Express server setup, and the shared theme and API client used by the mobile app.

The full team history is in the [team repository](https://github.com/Abdulrahman-Mohamed11/SEBI2.0). Claude Code was used during development.

## Database

Four main tables:

- **User:** name, email, hashed password, role, active flag
- **Issue:** title, description, category, location, status, photo, submitted by
- **Assignment:** links a worker to an issue, one record per worker per issue
- **Comment:** text and optional photo, linked to an issue and its author

## Run it locally

You need Node.js, a PostgreSQL database, a Cloudinary account and the Expo Go app.

**1. Start the API**

```bash
cd "back end"
npm install
cp .env.example .env
npx prisma generate
npm run db:migrate
npm run db:seed
npm run dev
```

Fill in `.env` with your own values before running the Prisma commands. The seed script creates a demo admin account for local use only and prints its login. Change that password before using the app anywhere else.

**2. Start the mobile app**

Set `BASE_URL` in `my-app/src/constants/api.js` to your computer's local IP address, for example `http://192.168.1.10:5000/api`. Then:

```bash
cd my-app
npm install
npx expo start
```

Scan the QR code with Expo Go. Your phone and computer must be on the same network.

## Main API routes

All routes start with `/api`.

| Method | Route | Who |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Anyone |
| POST | `/issues` | Community member |
| GET | `/issues/my` | Community member |
| GET | `/issues/all` | Manager, admin |
| POST | `/issues/:id/assign` | Manager, admin |
| PATCH | `/issues/:id/status` | Manager, admin |
| GET | `/issues/assigned` | Worker |
| PATCH | `/issues/:id/in-progress` | Worker |
| POST | `/issues/:issueId/comments` | Worker, manager, admin |
| GET | `/admin/users` | Admin |
| PATCH | `/admin/users/:id/toggle` | Admin |

## Known limitations

- Users pick their own role when they register, apart from admin. A real deployment would need approval for manager and worker accounts.
- There are no automated tests yet.
