# NexusLearn — College LMS

A full-stack Learning Management System built on the MERN stack.

| Part | Folder | Stack | Dev URL |
| --- | --- | --- | --- |
| **Backend API** | [`kollege_api/`](kollege_api) | Express · MongoDB · Redis · OpenAI · Swagger | http://localhost:3500 |
| **Frontend** | [`NexusLearn/`](NexusLearn) | React 19 · Vite · Tailwind v4 | http://localhost:5174 |

- API docs (Swagger): **http://localhost:3500/docs**
- Health check: **http://localhost:3500/health**

The two folders are independent Git repositories. Run the backend (Docker or Node) first, then the frontend.

---

## Features

- **JWT auth + RBAC** (roles: HOD / teacher / student), access + refresh tokens
- **Academic core**: papers, notes, attendance, internal marks, timetable, staff/student management
- **LMS**: assignments & submissions, quizzes with auto-grading, course content & progress, announcements, threaded discussions
- **Grades**: CA + Practical + End-Sem with auto letter-grade & CGPA
- **Reports**: downloadable **PDF** performance report & class marksheet
- **Analytics**: at-risk student prediction
- **Live lectures** (auto Jitsi room) and **smart attendance** (QR / 6-digit code + AI photo)
- **AI (OpenAI)**: tutor (RAG over notes), quiz generation, summaries, study plans, lecture notes, assignment feedback, plagiarism check — with a **deterministic mock mode** when no API key is set
- **Redis caching** with automatic in-memory fallback

---

## Prerequisites

- **Docker Desktop** (recommended for the backend — bundles MongoDB + Redis), **or** Node.js 20+ and a local MongoDB
- **Node.js 20+** for the frontend

> **Note for this machine:** the global `node` was broken mid-setup (Homebrew simdjson mismatch). If `node`/`npm` misbehave, use the working keg: `export PATH="/opt/homebrew/Cellar/node@22/22.23.1/bin:$PATH"`, or run `brew reinstall node`. Docker sidesteps this entirely (the container ships its own Node).

---

## Quick start

### 1. Backend (Docker — recommended)

```bash
cd kollege_api
cp .env.example .env                 # then edit secrets / OPENAI_API_KEY
docker compose --profile full up -d --build   # mongo + redis + api
docker compose exec api npm run seed          # demo users + a paper
```

API is now at **http://localhost:3500** (docs at `/docs`).

### 2. Frontend

```bash
cd NexusLearn
npm install
cp .env.example .env                 # VITE_API_URL defaults to http://localhost:3500
npm run dev                          # http://localhost:5174
```

### Demo logins (after seeding)

| Role | Username | Password |
| --- | --- | --- |
| HOD (admin) | `hod` | `hod123` |
| Teacher | `teacher` | `teacher123` |
| Student | `student` | `student123` |

---

## Docker commands

All Docker commands run from **`kollege_api/`** (where `docker-compose.yml` lives). The `full` profile includes the API container; without it, only the `mongo` + `redis` datastores start.

```bash
# ---- Start / build ----
docker compose --profile full up -d --build   # build + start mongo, redis, api (detached)
docker compose --profile full up --build      # same, but stream logs in the foreground
docker compose up -d mongo redis              # ONLY datastores (run the API with `npm run dev`)
docker compose --profile full up -d --build api   # rebuild + restart just the API

# ---- Status / logs ----
docker compose --profile full ps              # container status
docker compose logs -f api                    # tail API logs
docker compose logs api --tail 50             # last 50 API log lines
docker compose logs mongo redis               # datastore logs

# ---- Exec inside the API container ----
docker compose exec api npm run seed          # seed demo data
docker compose exec api npm run check         # syntax + Swagger spec check
docker compose exec api sh                    # shell into the container

# ---- Stop / clean ----
docker compose --profile full down            # stop + remove containers (keeps data volumes)
docker compose --profile full down -v         # stop + remove containers AND wipe DB volumes
docker compose --profile full restart api     # restart the API container
docker compose build --no-cache api           # force a clean image rebuild
```

**Ports & services** (`docker-compose.yml`):

| Service | Container | Host port | Notes |
| --- | --- | --- | --- |
| `api` | `nexuslearn-api` | `3500` | Node 20 image, built from `Dockerfile` |
| `mongo` | `nexuslearn-mongo` | `27018` → 27017 | Host port 27018 avoids clashing with a local MongoDB on 27017 |
| `redis` | `nexuslearn-redis` | `6379` | Real cache in Docker (falls back to in-memory otherwise) |

> `OPENAI_API_KEY` / `OPENAI_MODEL` are passed into the `api` container via `${VAR}` substitution from `kollege_api/.env` — so the secret is **not** committed to `docker-compose.yml`.

### Run the backend without Docker

```bash
cd kollege_api
npm install
cp .env.example .env      # set DATABASE_URI to your MongoDB
npm run dev               # nodemon-style --watch on :3500
```

---

## Environment variables

### Backend — `kollege_api/.env` (see `.env.example`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3500` | API port |
| `NODE_ENV` | `development` | `production` tightens cookies/CORS |
| `DATABASE_URI` | `mongodb://127.0.0.1:27017/nexuslearn` | MongoDB connection string (Docker uses `mongodb://mongo:27017/...`) |
| `ALLOWED_ORIGINS` | — | Comma-separated extra CORS origins (dev already allows `localhost:5173/5174/3000`) |
| `ALLOW_NO_ORIGIN` | `true` (dev) | Allow requests with no Origin (curl / Swagger) |
| `ACCESS_TOKEN_SECRET` | dev fallback | JWT access-token secret (**set in prod**) |
| `REFRESH_TOKEN_SECRET` | dev fallback | JWT refresh-token secret (**set in prod**) |
| `ACCESS_TOKEN_TTL` | `15m` | Access-token lifetime |
| `REFRESH_TOKEN_TTL` | `7d` | Refresh-token (cookie) lifetime |
| `REDIS_URL` | `redis://127.0.0.1:6379` | Redis; if unreachable, falls back to in-memory cache |
| `CACHE_TTL` | `300` | Default cache TTL (seconds) |
| `CACHE_PREFIX` | `nl` | Cache key prefix |
| `OPENAI_API_KEY` | — | OpenAI key. **Unset → all AI runs in mock mode** |
| `OPENAI_MODEL` | `gpt-4o-mini` | Chat model |
| `OPENAI_VISION_MODEL` | `gpt-4o` | Vision model (AI-photo attendance) |
| `AI_MAX_CONTEXT_CHARS` | `12000` | RAG context truncation |
| `AI_RATE_MAX` / `AI_RATE_WINDOW_MS` | `20` / `60000` | Per-IP AI rate limit |
| `API_RATE_MAX` / `API_RATE_WINDOW_MS` | `300` / `60000` | General rate limit |

### Frontend — `NexusLearn/.env` (see `.env.example`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:3500` | Base URL of the backend API |

---

## Project structure

```
final_year/
├── README.md                      ← you are here
│
├── kollege_api/                   ← Backend (Express + MongoDB)
│   ├── server.js                  ← app entry: middleware, routes, Swagger, resilient boot
│   ├── Dockerfile                 ← Node 20 image
│   ├── docker-compose.yml         ← mongo + redis + api (profile: full)
│   ├── .dockerignore              ← excludes node_modules (avoids native-module breakage)
│   ├── .env.example
│   ├── config/
│   │   ├── dbConn.js              ← MongoDB connection
│   │   ├── corsOptions.js         ← env-driven CORS
│   │   ├── roles.js               ← role constants + normalisation (HOD/teacher/student)
│   │   ├── redisClient.js         ← Redis client + in-memory fallback
│   │   └── swagger.js             ← OpenAPI spec (scans routes + controllers)
│   ├── middleware/
│   │   ├── verifyJWT.js           ← Bearer token → req.user
│   │   ├── verifyRoles.js         ← RBAC guard
│   │   ├── cache.js               ← cacheRoute() + invalidate()
│   │   ├── rateLimiter.js         ← aiLimiter / apiLimiter
│   │   ├── logger.js / errorHandler.js
│   ├── models/                    ← Mongoose schemas
│   │   ├── Staff, Student, Paper, Notes, Attendance, Internal, TimeSchedule
│   │   ├── Assignment, Submission, Quiz, QuizAttempt
│   │   ├── CourseContent, Progress, Announcement, Discussion
│   │   ├── Grade, LiveLecture, AttendanceSession
│   ├── controllers/               ← one per resource (auth, staff, student, paper, notes,
│   │   │                             attendance, internal, timeSchedule, assignment, quiz,
│   │   │                             content, announcement, discussion, grade, report,
│   │   │                             analytics, liveLecture, smartAttendance, ai)
│   ├── routes/                    ← Express routers (mounted in server.js), Swagger JSDoc
│   ├── utils/
│   │   ├── token.js               ← JWT sign/verify
│   │   ├── ai.js                  ← OpenAI wrapper + mock mode (chat/chatJSON/visionJSON)
│   │   ├── ragContext.js          ← builds paper context for the AI tutor
│   │   ├── cache.js               ← get/set/del/wrap facade
│   │   ├── grades.js              ← CA/Practical/End-Sem → grade + CGPA
│   │   ├── studentStats.js        ← aggregates attendance/grades/activity + risk score
│   │   └── pdf.js                 ← pdfkit report + marksheet builders
│   ├── scripts/
│   │   ├── seed.js                ← `npm run seed` — demo users + paper
│   │   └── checkSyntax.js         ← `npm run check` — parse all files + build Swagger
│   └── views/ · public/
│
└── NexusLearn/                    ← Frontend (React + Vite)
    ├── index.html · vite.config.js · tailwind.config.js · postcss.config.js
    ├── .env.example
    └── src/
        ├── main.jsx · App.jsx     ← router (public login/register + protected /dash/*)
        ├── index.css
        ├── config/
        │   ├── api/axios.js        ← axios instance + JWT attach + auto-refresh
        │   ├── api/token.js        ← access-token store
        │   └── departments.js      ← shared department/course list
        ├── Hooks/UserContext.jsx   ← auth state (login/logout)
        └── Components/
            ├── Layouts/            ← Dash (dashboard), Layout, Header, Nav, Attendance,
            │                          Internal, Register, ErrorElement, Loading
            ├── Forms/              ← Login, StaffForm, StudentForm, PaperForm, JoinPaper,
            │                          NotesForm, TimeScheduleForm
            ├── Queries/            ← Paper, Profile, StaffApproval, StudentsList, Notes
            ├── Learn/              ← PaperHub + tabs: Notes, Live, Assignments, Quizzes,
            │                          Grades, SmartAttendance, Content, Announcements,
            │                          Discussion, Analytics, Tutor, AITools
            ├── AI/Assistant.jsx     ← global AI study assistant
            └── Reports/Performance.jsx  ← student performance dashboard + PDF download
```

---

## API areas

Base routes (all documented in Swagger at `/docs`):

`/auth` · `/staff` · `/student` · `/paper` · `/notes` · `/attendance` · `/internal` ·
`/time_schedule` · `/assignments` · `/quizzes` · `/content` · `/announcements` ·
`/discussions` · `/grades` · `/reports` · `/analytics` · `/live` · `/smart-attendance` · `/ai`

---

## NPM scripts

**Backend** (`kollege_api`)

| Script | Does |
| --- | --- |
| `npm run dev` | start with `--watch` |
| `npm start` | start |
| `npm run seed` | create demo users + a paper |
| `npm run check` | parse every file + validate the Swagger spec builds |

**Frontend** (`NexusLearn`)

| Script | Does |
| --- | --- |
| `npm run dev` | Vite dev server (:5174) with HMR |
| `npm run build` | production build to `dist/` |
| `npm run preview` | serve the production build |
| `npm run lint` | ESLint |

---

## Troubleshooting

- **`node` acts strange / dev server won't start** → the global Homebrew Node broke mid-setup (simdjson). Use `export PATH="/opt/homebrew/Cellar/node@22/22.23.1/bin:$PATH"` or `brew reinstall node`. Docker is unaffected.
- **Port 5174 already in use** → another Vite project (e.g. a separate app) may have grabbed it; stop it, or the two dev servers will conflict.
- **AI returns generic "mock" responses** → set `OPENAI_API_KEY` in `kollege_api/.env` (and re-`up` the Docker stack so it's passed into the container).
- **CORS errors in the browser** → add your frontend origin to `ALLOWED_ORIGINS` in `kollege_api/.env`.
- **Login fails right after seeding** → make sure the API points at the same MongoDB you seeded (Docker uses the container's Mongo on host port 27018).
# Final-year
# Final-year
# Final-year
