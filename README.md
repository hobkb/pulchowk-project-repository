# Pulchowk Project Repository

A searchable catalogue of student and faculty engineering projects at Pulchowk Campus (Institute of Engineering, Tribhuvan University).

Reports are deposited as PDFs, their metadata is extracted automatically and checked by a department reviewer, and the published record becomes findable through keyword and semantic search.
Full reports stay with the department: readers see metadata, abstracts and approved sections, and request access to the rest inside the app.

What the project is for, and the rules a change is judged against, are in [STRATEGY.md](STRATEGY.md).

## Features

- **Campus sign-in.** Google sign-in limited to `@pcampus.edu.np` accounts, followed by an institutional profile (student or faculty). Every API endpoint except sign-in requires it.
- **Browse and search.** Hybrid search that fuses PostgreSQL full-text ranking with sentence-embedding similarity, plus filters for department, level, batch, cluster, supervisor and project type.
- **Similar work check.** Describe an idea in plain language and see whether related work already exists. Results are explained by shared subject matter, never by a raw score, and never claim copying or originality.
- **Ingestion and review.** A Celery pipeline extracts title, people, sections and front matter from a report PDF. Reviewers verify every field against the PDF before anything is published.
- **Report access requests.** Readers ask for a full report; department reviewers approve or decline, and the decision unlocks the report for that reader only.
- **Notifications, bookmarks and role requests** for students, faculty and administrators.

## Tech stack

| Layer | Stack |
|---|---|
| Backend | Python 3.12, Django 6, Django REST Framework, SimpleJWT (HttpOnly cookies) |
| Database | PostgreSQL 16 with the `pgvector` extension |
| Background jobs | Celery with Redis |
| Search and similarity | sentence-transformers (`BAAI/bge-small-en-v1.5`), PostgreSQL full-text search, RapidFuzz |
| PDF extraction | PyMuPDF |
| Frontend | React, Vite, Tailwind CSS, React Router, Vitest |

## Repository layout

```
backend/
  config/          Django settings, URLs, Celery app
  accounts/        Users, Google sign-in, profiles, role requests
  organization/    Campuses, departments, research groups, department admins
  ingestion/       PDF extraction pipeline, ingestion jobs, review and publish
  repository/      Projects, search, embeddings, similarity, access requests, bookmarks
  notifications/   In-app notifications
  core/            Shared API response and error envelopes
frontend/src/
  pages/           One component per route
  components/      Shared UI
  api/client.js    API client (cookie-based auth with silent refresh)
docs/              Endpoint notes for backend and frontend
notebooks/         Pipeline debugging notebook
```

## Getting started

### Prerequisites

- Docker with Compose. This is all the Docker quickstart needs: Python, Node.js, PostgreSQL and Redis run inside containers.
- A Google OAuth client ID, see [Google sign-in](#google-sign-in)
- Only for running the apps on the host instead: Python 3.12 and Node.js 20 or newer. To use your own PostgreSQL and Redis as well, see [Without Docker](#without-docker).

### Quickstart (everything in Docker)

From the repository root:

```bash
docker compose up --build
```

This builds and starts PostgreSQL (with `pgvector`), Redis, the Django API, the Celery worker and the Vite dev server.
Python and Node dependencies are installed into the images, `backend/.env` and `frontend/.env` are created from their `.env.example` templates if missing, and database migrations run on every start.
Open http://localhost:5173.

The first build downloads PyTorch (CPU) and the Python and Node packages, so it takes several minutes; later starts reuse the images.
The worker downloads the embedding model once into the `hf-cache` volume.

Then:

1. Put your Google client ID in `backend/.env` (`GOOGLE_CLIENT_ID`) and `frontend/.env` (`VITE_GOOGLE_CLIENT_ID`), and restart with `docker compose up`.
2. Sign in once, then promote your account (see [First administrator](#first-administrator)), running the command as `docker compose exec backend python manage.py shell -c "..."`.

Source folders are bind-mounted, so code edits reload live.
After changing `requirements.txt` or `package.json`, rebuild with `docker compose up --build`.
Run other management commands the same way, for example `docker compose exec backend python manage.py import_bundle --bundle <dir>` (the bundle must sit inside `backend/`, which is the only folder the container sees).
`docker compose down` stops everything and keeps the data.

### Quickstart (services on the host)

To run the apps directly on your machine instead, from the repository root, in four terminals:

```bash
# 1. Database and Redis only
docker compose up -d db redis
```

```bash
# 2. Backend API, at http://localhost:8000
cd backend
python3.12 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
# No GPU? Install the CPU build of PyTorch first to skip a multi-gigabyte download:
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
cp .env.example .env                 # then set GOOGLE_CLIENT_ID
python manage.py migrate
python manage.py runserver
```

```bash
# 3. Background worker (ingestion and search indexing)
cd backend
source .venv/bin/activate
celery -A config worker -l info
```

```bash
# 4. Frontend, at http://localhost:5173
cd frontend
npm ci
cp .env.example .env                 # then set VITE_GOOGLE_CLIENT_ID
npm run dev
```

Open http://localhost:5173 and sign in with a `@pcampus.edu.np` Google account.
The first sign-in asks you to complete a profile.

The defaults in `backend/.env.example` match `docker-compose.yml`, so only the Google client ID has to be filled in.
The embedding model (about 130 MB) downloads from Hugging Face the first time search or ingestion runs, so the first search takes a few seconds; set `EMBEDDING_PREWARM=1` in `backend/.env` to load it at startup instead.

### First administrator

Depositing and reviewing reports needs an administrator.
Sign in once through the app so your account exists, then promote it:

```bash
cd backend && source .venv/bin/activate
python manage.py shell -c "from accounts.models import User; User.objects.filter(email='you@pcampus.edu.np').update(role='admin', is_staff=True, is_superuser=True)"
```

After that, other users can request faculty or administrator access from the app, and you approve them under Role requests.

### The catalogue starts empty

A fresh database has no projects.
Either deposit reports through **Deposit report** as an administrator, or import a bundle exported from another instance:

```bash
python manage.py import_bundle --bundle <dir> --dry-run   # preview
python manage.py import_bundle --bundle <dir>
python manage.py backfill_embeddings                      # make them searchable by meaning
```

### Google sign-in

1. In [Google Cloud Console](https://console.cloud.google.com/apis/credentials), create an **OAuth client ID** of type **Web application**.
2. Under **Authorized JavaScript origins**, add `http://localhost:5173`.
3. Put the client ID in both `backend/.env` (`GOOGLE_CLIENT_ID`) and `frontend/.env` (`VITE_GOOGLE_CLIENT_ID`).

Only accounts in `ALLOWED_LOGIN_DOMAINS` (default `pcampus.edu.np`) can sign in.

### Without Docker

Install PostgreSQL 16 with `pgvector` (for example `sudo apt install postgresql-16-pgvector`) and Redis yourself, create a `pulchowk` database, and point the `DB_*` and `CELERY_*` variables in `backend/.env` at them.
Migrations enable the `vector` extension, so the database user needs permission to create extensions (or enable it once as a superuser with `CREATE EXTENSION vector;`).

### Stopping

`docker compose down` stops the services and keeps the data; `docker compose down -v` also deletes the database.

## Configuration

Backend variables live in `backend/.env`; [`backend/.env.example`](backend/.env.example) lists them.

| Variable | Purpose |
|---|---|
| `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` | Standard Django settings |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL connection |
| `GOOGLE_CLIENT_ID` | Must match the frontend's `VITE_GOOGLE_CLIENT_ID` |
| `ALLOWED_LOGIN_DOMAINS` | Comma-separated email domains allowed to sign in; keep it at `pcampus.edu.np` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated; defaults to the local dev servers |
| `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND` | Redis URLs for Celery |
| `EMBEDDING_MODEL_NAME`, `SEARCH_*`, `SIMILAR_*`, `CONCEPT_*` | Search and similarity tuning; defaults in `config/settings.py` are calibrated against the current corpus |

## Tests and checks

```bash
# Backend (with `docker compose up -d db redis` running; Django creates and deletes its own test database)
cd backend && python manage.py test

# Frontend
cd frontend && npm test && npm run lint && npm run build
```

## Useful management commands

| Command | What it does |
|---|---|
| `python manage.py export_bundle --out <dir>` | Export published projects as a portable bundle |
| `python manage.py import_bundle --bundle <dir> [--dry-run]` | Merge an exported bundle into this database |
| `python manage.py backfill_embeddings` | Generate or refresh project embeddings |
| `python manage.py backfill_search_vectors` | Rebuild the full-text search vectors |
| `python manage.py search_eval` | Offline diagnostics for embeddings and semantic retrieval |

Run any command with `--help` for its options.

## Contributing

Work happens on short-lived branches off `main`, merged through pull requests.
Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat(scope): ...`, `fix(scope): ...`).
Before opening a pull request, run the tests and checks above, and read [STRATEGY.md](STRATEGY.md): a change should make a reviewed project record easier to find, understand or correct, without exposing report content to readers who have not been granted access.
Never commit `.env` files, report PDFs or database dumps.

## Contributors

- [@hobkb](https://github.com/hobkb)
- Nischal Ghimire ([@nischalg8](https://github.com/nischalg8))
- Siwansh Pathak
