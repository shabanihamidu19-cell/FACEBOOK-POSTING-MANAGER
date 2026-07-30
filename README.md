# Facebook Content Scheduler & Reminder App

**Capacitor + React (Ionic) hybrid Android app** with a Node.js microservice for Graph API + AI suggestions.

## Features

1. **Facebook Login** – OAuth skeleton + Demo mode (real login needs your FB App)
2. **Smart Scheduler** – Create / edit / schedule posts with date-time picker
3. **Reminder System** – Local notifications before scheduled posts
4. **Silence Detector** – Motivational push if user has been inactive
5. **Content Suggestions Engine** – AI-style ideas based on past posts (backend + local fallback)
6. **Analytics Dashboard** – Engagement cards + charts (Recharts)
7. **Offline Storage** – Capacitor Preferences (AsyncStorage equivalent)
8. **Modern UI** – Facebook blue (#1877F2) + Material Design via Ionic

## Project Structure

```
facebook-content-scheduler/
├── frontend/          # Capacitor + React + Ionic
│   ├── src/
│   │   ├── screens/   # Login, Scheduler, Reminder, Suggestions, Analytics
│   │   ├── services/  # facebook, storage, notifications, ai
│   │   ├── theme/
│   │   └── types/
│   ├── capacitor.config.ts
│   └── package.json
├── backend/           # Express microservice
│   └── src/index.ts
└── README.md
```

## Quick Start

### Backend

```bash
cd backend
npm install
npm run dev          # http://localhost:4000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env   # optional: add VITE_FB_APP_ID & VITE_BACKEND_URL
npm start              # http://localhost:3000
```

### Android (Capacitor)

```bash
cd frontend
npm run build
npx cap add android
npx cap sync
npx cap open android
```

## Facebook Graph API Setup (Production)

1. Create an app at [developers.facebook.com](https://developers.facebook.com)
2. Add **Facebook Login** product
3. Request permissions: `pages_show_list`, `pages_manage_posts`, `pages_read_engagement`
4. Complete **App Review** for those permissions
5. Use **Page access tokens** (long-lived) – never hard-code user tokens in production
6. Put `VITE_FB_APP_ID` in frontend `.env`
7. Prefer routing all Graph calls through the backend

**Note:** Scheduled posts via Graph API must be between 10 minutes and 30 days in the future and only work on **Pages**, not personal profiles.

## Silence Detector & Notifications

- Uses `@capacitor/local-notifications`
- On app open / resume it checks last activity
- If inactive ≥ `silenceDays` it fires a motivational notification

## AI Suggestions

- Backend endpoint `POST /api/ai/suggestions` analyses recent posts
- Falls back to local heuristics if offline
- Easy to swap for OpenAI / Grok / local LLM later

## Design

- Primary: `#1877F2`
- Background: `#F0F2F5`
- Success accent: `#00A400`
- Cards with soft shadows, rounded corners, clean typography

## License

MIT – build something great.
# FACEBOOK-POSTING-MANAGER
