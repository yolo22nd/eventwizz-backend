# EventWizz: Backend

Django REST API for **EventWizz**, an event management platform for colleges. It connects students, committees and faculty: committees propose events, faculty approve them through a multi-stage workflow, venues are scheduled without clashes, and students register and pay.

**Live app:** [eventwizz.netlify.app](https://eventwizz.netlify.app) · **Frontend:** [eventwizz-frontend](https://github.com/yolo22nd/eventwizz-frontend)

## Features

- **Role-based access** for students, committees and faculty, with **JWT authentication** (SimpleJWT)
- **Multi-stage approval workflow**: events move through faculty approval or rejection, with links that can be actioned from email
- **Venue scheduling** that checks availability and prevents overlapping bookings
- **Registrations and payments**: student event registration with Razorpay on the frontend
- **REST endpoints** for events, committees, faculty, students and bookings

## Tech stack

Python · Django 5 · Django REST Framework · SimpleJWT · PostgreSQL (Azure Database for PostgreSQL) · Gunicorn · Azure Web App · GitHub Actions (CI/CD)

## Project structure

```
Backend/    Django project settings and root URLs
base/       users, committees, events, approvals, registrations (models, serializers, API views)
schedule/   venue booking and scheduling
```

## Running locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file (never commit it):

```
SECRET_KEY=change-me
DEBUG=True
DATABASE_URL=postgres://user:password@localhost:5432/eventwizz
EMAIL_HOST_USER=you@example.com
EMAIL_HOST_PASSWORD=app-password
```

Then:

```bash
python manage.py migrate
python manage.py runserver
```

## Deployment

The backend is deployed on Azure Web App via a GitHub Actions workflow (`.github/workflows/`), with Azure PostgreSQL for persistence. The frontend is deployed on Netlify.
