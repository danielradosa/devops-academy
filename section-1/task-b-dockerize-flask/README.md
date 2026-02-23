# Task B – Dockerize a Python Web App

## What was implemented
- Basic Flask app with:
  - `GET /` returns JSON welcome message
  - `GET /health` returns health status
- Dockerized with a multi-stage Dockerfile:
  - **builder stage** builds wheels from `requirements.txt`
  - **runtime stage** installs wheels and runs with Gunicorn
- `docker-compose.yml` exposes the app on port `5000`

## Files
- `app/app.py`
- `requirements.txt`
- `Dockerfile`
- `docker-compose.yml`

## Run locally
```bash
docker compose up --build
```

Then test:
```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

## Why this approach
- Multi-stage keeps runtime image cleaner.
- Gunicorn is more production-like than Flask dev server.
- Health endpoint supports readiness/monitoring style checks.
