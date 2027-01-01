# Kahuut

A multiplayer browser quiz game, in the spirit of Kahoot, built for studying. Upload a PDF of lecture notes and an LLM turns it into a multiple-choice quiz you can play and rank on a leaderboard.

Built with a team of classmates.

## Features

- **PDF to quiz:** a Python worker extracts the text and asks GPT-4o mini (through LangChain) for multiple-choice questions.
- **Play and compete:** timed questions with instant feedback, a final score screen and a leaderboard.
- **Accounts:** sign up and log in with JWT auth, with profile pictures.
- **Quiz browser:** a carousel of quizzes, cached in Redis for fast loading.

## Stack

React + Vite + Tailwind on the front end; Express, PostgreSQL and Redis on the back end; Python for PDF and image processing.

## Run locally

You need Node.js, Python 3, PostgreSQL and Redis installed.

1. Create `server/.env`:

   ```
   OPENAI_API_KEY=
   DATABASE_URL=
   JWT_SECRET=
   ```

2. Start the server (installs dependencies, sets up a Python virtual environment, starts Redis and runs the API):

   ```sh
   cd server
   ./setup.sh
   ```

3. In another terminal, start the client:

   ```sh
   cd client
   npm install
   npm run dev
   ```

`./run.sh` at the repo root does steps 2 and 3 together.
