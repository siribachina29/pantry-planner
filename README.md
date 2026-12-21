# Pantry Planner

Pantry Planner is a full-stack web app that turns a photo of your pantry into a 7-day dinner plan. You upload a picture, the app uses Claude's vision API to identify the ingredients, and then it builds a week of dinners around what you already have.

<!-- Add a screenshot of the app here, for example: ![Pantry Planner screenshot](screenshot.png) -->

## Features

- **Scan your pantry:** upload a photo and get back a list of the ingredients in it.
- **Edit the list:** add anything the scan missed or remove anything it got wrong.
- **Generate a dinner plan:** create a 7-day dinner plan based on your ingredients.
- **Save plans:** store generated plans in a SQLite database so they can be retrieved later.

## Tech stack

- **Frontend:** React (Vite)
- **Backend:** Node.js, Express
- **AI:** Anthropic Claude API (vision)
- **Database:** SQLite (better-sqlite3)
- **File uploads:** Multer

## How it works

1. The React frontend sends the pantry photo to the Express backend.
2. The backend handles the upload with Multer and sends the image to Claude, asking it to return the ingredients as structured JSON.
3. The backend parses that JSON into an ingredient list and sends it back to the frontend.
4. When you generate a plan, the backend asks Claude for a 7-day dinner plan in JSON and parses it the same way.
5. Saved plans go into a SQLite table using parameterized queries.

## API endpoints

| Method | Endpoint | What it does |
| --- | --- | --- |
| GET | `/health` | Checks that the backend is running |
| POST | `/scan` | Takes a photo and returns the ingredients found in it |
| POST | `/plan` | Takes a list of ingredients and returns a 7-day dinner plan |
| POST | `/save-plan` | Saves a meal plan to the database |
| GET | `/plans` | Returns all saved plans, newest first |

## Running it locally

You'll need Node.js and an Anthropic API key.

**Backend**

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` folder:

```
ANTHROPIC_API_KEY=your_api_key_here
```

Then start the server (it runs on port 3000):

```bash
npm run dev
```

**Frontend**

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local address Vite prints in the terminal.