# Grounded backend

The API behind Grounded, a productivity app for planning tasks and staying on track. It handles sign-in, tasks and subtasks, streaks, an AI assistant you can chat with, and the tools a voice agent uses to manage your tasks.

## Features

- **Sign-in:** Google sign-in through Firebase, with users stored in PostgreSQL
- **Tasks:** create, update and delete tasks and subtasks, and sync them from the app
- **AI assistant:** chat about your tasks and confirm the changes it suggests, through Groq
- **Chat history:** saved sessions, including voice transcripts
- **Voice agent tools:** endpoints an ElevenLabs agent calls to read and change tasks

## Stack

Express, TypeScript, PostgreSQL on Supabase with node-pg-migrate, Firebase Admin, Helmet and Zod.

## API

| Route | What it does |
| --- | --- |
| `GET /health` | Health check |
| `/api/auth/google` | Sign in with Google |
| `/api/users` | Create a user, get the current user |
| `/api/tasks` | Tasks, subtasks and sync |
| `/api/ai` | Assistant chat and confirming its changes |
| `/api/chat` | Chat sessions, history and voice transcripts |
| `/api/voice` | Tools for the voice agent |

## Run it locally

You need Node.js, a PostgreSQL database and a Firebase project with an Admin SDK key.

```bash
npm install
npm run migrate:up
npm run dev
```

Add a `.env` file with:

```env
PORT=
NODE_ENV=development
DATABASE_URL=

FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

ALLOWED_ORIGINS=

GROQ_API_KEY=
GROQ_MODEL=
GEMINI_API_KEY=
ELEVENLABS_API_KEY=
ELEVENLABS_AGENT_ID=
```

`npm run build` and `npm start` run the compiled version.
