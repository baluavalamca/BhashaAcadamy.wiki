# Getting Started

## Requirements

- Node.js 18+
- A **Gemini API key** for AI lessons and speech feedback (optional — without it the app uses built-in sample content)
- A microphone for speech practice (the browser asks for permission)

## Run locally

```bash
git clone https://github.com/baluavalamca/BhashaAcadamy.git
cd BhashaAcadamy
npm install
cp .env.example .env.local     # set GEMINI_API_KEY
npm run dev                    # http://localhost:3000
```

`npm run dev` runs `server.ts`: one Express server that serves the API and the React app (through Vite middleware in
development).

## Environment

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Default AI provider (in Google AI Studio it is injected from the Secrets panel) |
| `OPENROUTER_API_KEY` | Optional server-side fallback key for OpenRouter |
| `APP_URL` | The hosted URL (AI Studio sets it to the Cloud Run URL) |

Keep keys in `.env.local` / `.env`, never in the repository.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Front end → `dist/`, server → `dist/server.cjs` |
| `npm start` | Production server |
| `npm run lint` | Type-check (`tsc --noEmit`) |

## First run

1. **Onboarding** — choose the language to learn and tell the app a little about the learner (age, interests).
2. The **Map Road** dashboard greets you with a mascot and shortcuts to every area.
3. Open **Arena** to search a topic and start a lesson, then take the quiz or practise speaking it.

The app is also published in Google AI Studio (link in the README).
