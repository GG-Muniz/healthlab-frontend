# HealthLab Frontend

The HealthLab frontend is a Vite-powered React single-page application that delivers dashboards, meal planning workflows, ingredient exploration, and onboarding flows for the HealthLab platform.

## 🚀 Quick Start

```bash
npm install
npm run dev
```

The development server runs on `http://localhost:5173`. Set `VITE_API_BASE_URL` in a `.env` file if you need to override the backend API URL (defaults to `http://localhost:8000/api/v1`).

## 🧱 Project Structure

```
src/
├── api/             # API helpers for authentication, meals, health pillars, etc.
├── assets/          # Static assets (logos, icons)
├── components/      # Reusable UI modules (modals, dashboard cards, onboarding flows)
├── context/         # React context providers (auth, app data, theming)
├── pages/           # Route-level pages (dashboard, ingredient detail, onboarding)
├── services/        # Client-side service helpers for API calls
├── static/          # Seed data and JSON payloads
└── utils/           # Utility helpers
```

## 🧪 Testing & Linting

```bash
npm run lint
```

Tests can be added under `tests/`; Vitest or Jest can be used depending on team preference.

## 🐳 Docker

A production-ready image can be built using the included `Dockerfile`:

```bash
docker build -t healthlab-frontend .
docker run -p 8080:80 healthlab-frontend
```

## 📦 Deployment Notes

- `Dockerfile` builds the Vite app and serves it via Nginx.
- `disco.json` provides deployment metadata for Disco-compatible platforms.
- Remember to configure the `VITE_API_BASE_URL` environment variable at build or runtime to point to the deployed backend.

