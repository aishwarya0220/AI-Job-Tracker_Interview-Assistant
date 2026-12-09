# AI Job Tracker & Interview Assistant

A full-stack MERN application to track job applications, plan interview prep on a drag-and-drop Kanban board, and practise with AI-generated mock interviews tailored to each job description.

**Stack:** Next.js · TypeScript · Node.js · Express · MongoDB · Gemini API

**Live demo:**: https://drive.google.com/file/d/1bNOfgA-0pR6vOiZOtmyL53kkcBsJlf9U/view?usp=sharing (AI interview feature)

https://ai-job-tracker-interview-assistant.vercel.app/

## Features

- **Authentication:** register and login with bcrypt-hashed passwords and a JWT stored in an HTTP-only cookie, with protected routes and clear error messages
- **Application tracker:** add jobs with a description, update status (Applied, Interviewing, Offered, Rejected), delete, and see live summary counts
- **AI mock interviews:** Gemini generates five role-specific questions from the job description, saves them, and gives feedback on each answer using the recent conversation as context
- **Task board:** Kanban columns (Backlog, Scheduled, In Progress, Review, Completed) with drag-and-drop ordering saved to the database, plus LeetCode-specific fields (difficulty, topic)
- **Resilient UX:** loading, empty and error states, and a wake-up flow for free-tier hosting that sleeps when idle

## Performance

Lighthouse scores (Performance / Accessibility / Best Practices / SEO):

| Page | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Dashboard | 100 | 95 | 100 | 100 |
| Kanban | 100 | 94 | 100 | 100 |
| Login | 100 | 100 | 96 | 91 |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, shadcn/ui, @hello-pangea/dnd |
| Backend | Node.js, Express, JWT, bcryptjs, cookie-parser, CORS |
| Database | MongoDB with Mongoose |
| AI | Google Gemini API (`@google/genai`) |
| Hosting | Vercel (frontend), Render (API), MongoDB Atlas |

## Architecture

```
Browser ──► Vercel (Next.js) ──/api/* rewrite──► Render (Express API) ──► MongoDB
                                                        └──► Gemini API
```

The browser only talks to the Vercel domain. Vercel proxies `/api/*` to the Express API, so the login cookie is first-party. This fixed login failures on iOS Safari (WebKit), which does not send cookies set by a different domain.

## Design decisions

- **HTTP-only cookie instead of localStorage** for the JWT, so scripts in the page cannot read the token
- **Ownership checks** on every job and task route, so users can only read or change their own data
- **Reverse proxy through Vercel** to keep cookies first-party and avoid cross-site cookie restrictions
- **Server wake-up check:** the free Render instance sleeps after inactivity and the proxy returns an error page while it starts, so the frontend pings the API until it answers with JSON before sending login or data requests
- **Questions are generated once and stored** per job, so reopening the mock interview does not spend extra AI calls

## API overview

| Method | Route | Description |
| --- | --- | --- |
| POST | `/register`, `/login`, `/logout` | Authentication |
| GET | `/user/me` | Current user |
| GET / POST | `/jobs` | List / create applications |
| PUT / DELETE | `/jobs/:id` | Update / delete an application |
| GET / POST | `/jobs/:id/interview-prep` | Saved / newly generated questions |
| POST | `/jobs/:id/interview-feedback` | AI feedback on an answer |
| GET / POST / PUT / DELETE | `/tasks` | Kanban tasks |
| PATCH | `/tasks/reorder` | Save drag-and-drop order |

## Run locally

Requires Node 20+, a MongoDB database (Atlas works) and a Gemini API key.

```bash
# Backend (project root)
cp .env.example .env     # MONGODB_URI, JWT_SECRET, GEMINI_API_KEY
npm install
node .                   # http://localhost:8000

# Frontend
cd frontend
npm install
npm run dev              # http://localhost:3000
```

## Deployment

- **Backend (Render):** root directory = repo root, start command `node .`. Set `MONGODB_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, `NODE_ENV=production`, `CLIENT_URL=<your frontend URL>`.
- **Frontend (Vercel):** root directory = `frontend`. Set `NEXT_PUBLIC_API_URL=/api` and `BACKEND_URL=<your Render URL>`.

## What I would improve next

- Refresh tokens and rate limiting on the AI endpoints
- Automated tests for the API routes and key UI flows
- Export applications and interview notes
