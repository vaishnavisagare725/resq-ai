# ResQ AI

AI-assisted emergency reporting and response platform. A citizen reports an incident with a location and photos, an explainable triage engine rates its urgency and routes it to the right department, and responders and field workers handle it through a tracked, audited workflow.

[![CI](https://github.com/vaishnavisagare725/resq-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/vaishnavisagare725/resq-ai/actions)

**Live demo:** https://resq-ai-web.onrender.com
**API:** https://resq-ai-li3q.onrender.com/api/

> The demo runs on free hosting. After a quiet period the first request can take up to a minute while the server wakes up.

## Try it: demo accounts

Password for all demo accounts: `<Testuser@1234>`

| Username | Role | What to try |
|---|---|---|
| `demo_citizen` | Citizen | Report an incident with a photo, then follow it under *My reports* |
| `demo_fire_responder` | Responder (fire) | Open the dashboard, take a case, correct the AI, assign a worker |
| `demo_medical_responder` | Responder (medical) | Notice that fire incidents are invisible to this team |
| `demo_fire_worker` | Field worker (fire) | See *My tasks*, open the map, resolve the job |

## Screenshots

| Login | Report with photo | AI assessment |
| --- | --- | --- |
| ![login](docs/screenshots/01-login.jpg) | ![report](docs/screenshots/02-report-form.jpg) | ![ai](docs/screenshots/03-ai-result.jpg) |

| Report details | Responder dashboard | Admin dashboard |
| --- | --- | --- |
| ![details](docs/screenshots/04-report-details.jpg) | ![responder](docs/screenshots/05-responder-dashboard.jpg) | ![admin](docs/screenshots/09-admin-dashboard.jpg) |

| Live map | Incident page | Worker tasks |
| --- | --- | --- |
| ![map](docs/screenshots/06-map.jpg) | ![incident](docs/screenshots/07-incident-page.jpg) | ![worker](docs/screenshots/08-Worker%20task.jpg) |

## Features

- **Four roles** (citizen, responder, field worker, admin) enforced on the server: every list is filtered by role, and a hidden incident answers 404.
- **Explainable triage:** a rule-based engine sets urgency, category and department, stores *why* (the matched words), and sends unclear reports to a human review queue.
- **Human in the loop:** responders correct the AI, and every correction is recorded in an audit history.
- **Workflow:** take, assign workers from the same department, add photos, resolve. Each step is atomic and logged.
- **Concurrency safe:** two responders cannot take the same incident (row-level lock, proven by a multi-threaded test).
- **Live dashboard:** summary cards, filters, urgency sort, 15-second refresh, and a map of active incidents.
- **Photos** stored on Cloudinary, validated for type and size.
- **Security:** JWT with refresh, rate-limited login and register, password rules, HTTPS settings, secrets only in the environment.

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>React + Vite"] -->|"HTTPS + JWT"| A["Django REST API<br/>gunicorn in Docker"]
    A -->|TLS| D[("MySQL<br/>Aiven")]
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
| Database | MySQL (Aiven in production) |
| Frontend | React, Vite, React Router, Axios, Leaflet + OpenStreetMap |
| Files | Cloudinary (custom Django storage class) |
| Quality | Django tests (APITestCase), Vitest + Testing Library, coverage, ESLint, GitHub Actions |
| Deployment | Docker, Render (API + static site) |

## Key design decisions

- **Rules before ML.** There was no labelled data, and rules are explainable and testable. The triage service is a pure function, so a trained model can replace it without touching the API.
- **Business rules in one place.** Assigning, triaging and resolving live in model methods, so the admin, the shell and the API all obey the same rules and write the same history.
- **404 instead of 403 for hidden incidents**, so the API never confirms that something exists.
- **Check first, then write**, inside a transaction. A rejected action changes nothing.
- **Slim endpoints for the UI:** a dedicated map endpoint and a conditional-aggregation summary endpoint.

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

## Run it locally

```bash
# backend
cd backend
python -m venv venv
venv\Scripts\activate            # Windows (on Mac or Linux: source venv/bin/activate)
pip install -r requirements-dev.txt
copy .env.example .env           # then fill in SECRET_KEY, DEBUG=True and your MySQL details
python manage.py migrate
python manage.py runserver

# frontend (another terminal)
cd frontend
npm install
npm run dev                      # http://localhost:5173
```

## Tests

```bash
cd backend && python manage.py test --settings=config.test_settings --keepdb
cd frontend && npm test
```
<N> backend tests (roles, workflow, the triage rules, a concurrency race, uploads, throttling) at <99>% line coverage, plus Vitest component tests.

## Deployment

Docker image on Render (free plan), managed MySQL on Aiven over TLS, photos on Cloudinary, the React build as a Render static site. Secrets live only in the host's environment, and `manage.py check --deploy` reports no issues.

## Limitations and next steps

- Free hosting: cold starts after idle time, a single instance, and a free database that can power off if unused.
- The triage engine understands English keywords only. Other languages go to the human review queue.
- The dashboard polls every 15 seconds instead of using WebSockets.
- Next: WebSockets for instant updates, a trained text classifier evaluated on labelled reports, clustering for large maps, Redis for rate limits, error tracking.

## What I learned

Designing role-based access at the query level, keeping business rules in one place, testing concurrency, and taking a project from `runserver` to a live HTTPS deployment.

## License

MIT