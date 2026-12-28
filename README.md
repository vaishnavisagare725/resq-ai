# ResQ AI

**Emergency reporting and response platform with explainable AI triage, role-based access and a live map.**

A citizen reports an incident with a location and photos. A rule-based triage engine rates its urgency and routes it to the right department, and responders and field workers handle it through a tracked, audited workflow.

[![CI](https://github.com/vaishnavisagare725/resq-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/vaishnavisagare725/resq-ai/actions)

**Live demo:** https://resq-ai-web.onrender.com
**API:** https://resq-ai-li3q.onrender.com/api/

> The demo runs on free hosting. After a quiet period the first request can take up to a minute while the servers wake up.

## Try it in two minutes

Password for all demo accounts: `Testuser@1234`

| Username | Role | What to try |
|---|---|---|
| `demo_citizen` | Citizen | Report an incident with a photo, then follow it under *My reports* |
| `demo_fire_responder` | Responder (fire) | Open the dashboard, take a case, correct the AI, assign a worker |
| `demo_medical_responder` | Responder (medical) | Notice that fire incidents are invisible to this team |
| `demo_fire_worker` | Field worker (fire) | See *My tasks*, open the map, resolve the job |
| `demo_medical_worker` | Field worker (medical) | Notice that fire jobs are not shown here |

**A quick tour:**
1. Log in as `demo_citizen` and report a fire with a photo. You see the AI's rating and the reason.
2. Log out, log in as `demo_fire_responder`, open the dashboard, and press **Take**.
3. Open the incident, add `demo_fire_worker`, and look at the history.
4. Log in as `demo_fire_worker`, open **My tasks**, and resolve the job.
5. Log in as `demo_medical_responder` and check that the fire incident is not visible.

## Screenshots

| Login | Report with photo | AI assessment |
| --- | --- | --- |
| ![Login page](docs/screenshots/01-login.JPG) | ![Report form](docs/screenshots/02-report-form.JPG) | ![AI assessment](docs/screenshots/03-ai-result.JPG) |

| Report details | Responder dashboard | Live map |
| --- | --- | --- |
| ![Report details](docs/screenshots/04-report-details.JPG) | ![Responder dashboard](docs/screenshots/05-responder-dashboard.JPG) | ![Live map](docs/screenshots/06-map.JPG) |

| Incident page | Worker tasks |
| --- | --- |
| ![Incident page](docs/screenshots/07-incident-page.JPG) | ![Worker tasks](docs/screenshots/08-Worker-task.JPG) |

## Features

- **Four roles** (citizen, responder, field worker, admin) enforced on the server. Every list is filtered by role in the database query, and a hidden incident answers 404.
- **Explainable triage:** a rule-based engine sets urgency, category and department, stores *why* (the matched words), and sends unclear reports to a human review queue.
- **Human in the loop:** responders correct the AI, and every correction is recorded in an audit history.
- **Workflow:** take, assign workers from the same department, add photos, resolve. Each step is atomic and logged.
- **Concurrency safe:** two responders cannot take the same incident (row-level lock, proven by a multi-threaded test).
- **Live dashboard:** summary cards, filters, search, urgency sort, 15-second refresh, and a map of active incidents.
- **Field worker view:** assigned jobs with distances from the worker's location, and a map.
- **Photos** stored on Cloudinary, validated for type and size (up to 3 per report).
- **Security:** JWT with automatic refresh, rate-limited login and register, password rules, HTTPS settings, and secrets only in the environment.

## What the triage engine does

| Report | Result |
|---|---|
| "Fire on the second floor, people trapped" | **critical**, fire department |
| "A parked scooter suddenly caught fire on the side of the road, sending flames and thick smoke into the air" | **high**, fire department. Reason shown: *fire, smoke, flames* |

It matches whole words, handles simple negation, weights words differently, and raises urgency for signals such as children or many people. If it finds no clear signal, it flags the report for human review.

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>React + Vite"] -->|"HTTPS + JWT"| A["Django REST API<br/>gunicorn in Docker"]
    A -->|TLS| D[("MySQL-compatible<br/>managed database")]
    A -->|photos| C["Cloudinary"]
    A --> T["Triage service<br/>rule-based"]
```

## How a report flows

```mermaid
flowchart TD
    R["Citizen reports an incident"] --> AI["Triage sets urgency, category, department"]
    AI --> Q{"Clear signals found?"}
    Q -- yes --> D["Department queue"]
    Q -- no --> H["Needs review: any responder triages"]
    H --> D
    D --> T["A responder takes the case"]
    T --> W["Responder assigns field workers"]
    W --> X["A worker or the responder resolves it"]
    X --> L[("History records every step")]
```

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, Django, Django REST Framework, SimpleJWT, gunicorn, WhiteNoise |
| Database | MySQL (local and CI), a free managed MySQL-compatible database in production |
| Frontend | React, Vite, React Router, Axios, Leaflet and OpenStreetMap |
| Files | Cloudinary, through a small custom Django storage class |
| Quality | Django APITestCase, Vitest and Testing Library, coverage, ESLint, GitHub Actions |
| Deployment | Docker, Render (API and static site) |

## Project structure

```text
resq-ai/
├── backend/             Django REST API
│   ├── accounts/        custom user, registration, JWT login
│   ├── incidents/       incidents, triage engine, workflow, photos, tests
│   ├── config/          settings, URLs, error handling
│   └── scripts/         live smoke test and helper scripts
├── frontend/            React + Vite app
├── docs/screenshots/    images used in this README
└── .github/workflows/   CI
```

## Key design decisions

- **Rules before ML.** There was no labelled data, and rules are explainable and testable. The triage service is a pure function, so a trained model can replace it without touching the API.
- **Business rules in one place.** Assigning, triaging and resolving live in model methods, so the admin, the shell and the API all obey the same rules and write the same history.
- **404 instead of 403 for hidden incidents**, so the API never confirms that something exists.
- **Check first, then write**, inside a transaction. A rejected action changes nothing.
- **The server decides.** Fields such as urgency and role are read-only for clients.
- **Slim endpoints for the UI:** a dedicated map endpoint (capped at 500 points) and a conditional-aggregation summary endpoint.
- **Configuration from the environment.** The database host, engine, TLS options, CORS origins and rate limits are environment variables, so moving to another host means changing settings, not code.
- **Idempotent start-up.** The container checks its settings, applies migrations, and creates the admin and demo data only if they are missing.

## API overview

| Method and path | Who | Purpose |
|---|---|---|
| `POST /api/auth/register/`, `login/`, `refresh/`, `GET me/` | public / any | Accounts and JWT |
| `GET, POST /api/incidents/` | by role | List (filtered by role) and create (the triage fills the fields) |
| `GET /api/incidents/summary/`, `map/` | by role | Dashboard counts and map points |
| `POST /api/incidents/{id}/take/` | responder | Take a case (row lock) |
| `POST /api/incidents/{id}/triage/` | responder, admin | Correct urgency or category |
| `POST /api/incidents/{id}/add-workers/`, `remove-workers/` | owning responder, admin | Manage field workers |
| `POST /api/incidents/{id}/resolve/` | owner, worker on it, admin | Resolve |
| `POST /api/incidents/{id}/images/` | reporter, owner, worker, admin | Upload up to 3 photos |
| `GET /api/incidents/{id}/updates/` | anyone who can see it | History timeline |
| `GET /api/workers/` | responder, admin | Workers of the responder's department |
| `GET /health/` | public | Health check |

## Run it locally

You need Python 3.13, Node 22, and a MySQL server.

```bash
# 1. create the database in MySQL
#    CREATE DATABASE resq_ai CHARACTER SET utf8mb4;

# 2. backend
cd backend
python -m venv venv
venv\Scripts\activate            # Windows (on Mac or Linux: source venv/bin/activate)
pip install -r requirements-dev.txt
copy .env.example .env           # then fill in SECRET_KEY, DEBUG=True and your MySQL details
python manage.py migrate
python manage.py runserver

# 3. frontend (another terminal)
cd frontend
npm install
npm run dev                      # http://localhost:5173
```

## Configuration

All settings are environment variables. The names are listed in `backend/.env.example` and `frontend/.env.example`. No secret is stored in this repository.

| Variable | Purpose |
|---|---|
| `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` | Django basics. The app refuses to start without a secret key |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Database connection |
| `DB_ENGINE`, `DB_SSL_CA`, `DB_SSL_MODE` | Database engine and TLS options for managed databases |
| `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` | Which websites may call the API, and which origins the admin trusts |
| `CLOUDINARY_URL` | Photo storage |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `DEMO_PASSWORD` | Accounts created on first start |
| `LOGIN_RATE`, `REGISTER_RATE` | Rate limits |
| `VITE_API_URL` (frontend, build time) | Address of the API |

## Tests

```bash
cd backend && python manage.py test --settings=config.test_settings --keepdb
cd frontend && npm test
```

**121** backend tests (roles, workflow, the triage rules, a concurrency race, uploads, throttling, start-up commands) at **98%** line coverage, plus **23** frontend tests (photo picker, protected routes, login). A script, `backend/scripts/smoke_live.py`, runs the whole workflow against the live site.

GitHub Actions runs the backend checks and tests on a MySQL service, and the frontend lint, tests and build, on every push.

## Deployment

The API runs as a Docker image with gunicorn on Render. A managed MySQL-compatible database is reached over TLS, photos live on Cloudinary, and the React build is a Render static site with a rewrite rule for client-side routing. Secrets exist only in the host's environment, and `manage.py check --deploy` reports no issues.

## Limitations and next steps

- Free hosting: cold starts after idle time, one instance, and a free database host whose plan may pause or change.
- The triage engine understands English keywords only. Other languages go to the human review queue.
- The dashboard polls every 15 seconds instead of using WebSockets.
- Next: WebSockets for instant updates, a trained text classifier evaluated on labelled reports, clustering for large maps, Redis for rate limits and caching, and error tracking.

## What I learned

Designing role-based access at the query level, keeping business rules in one place, testing concurrency, and taking a project from `runserver` to a live HTTPS deployment, including recovering when a free database provider ended its plan.

## License

MIT