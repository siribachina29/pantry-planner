# Pantry Planner

A full-stack web app that scans a photo of pantry ingredients and generates a personalized week meal plan using Claude's vision API.

## How it works
1. Upload a photo of you ingredients
2. Claude's vision API identifies them in the photo
3. Review and edit the detected ingredients
4. Generate a 7-day dinner plan built around what you have
5. Save plans to a local database for later

## Tech stack
- **Frontend:** React (Vite)
- **Backend:** Node.js, Express
- **Database:** SQLite (better-sqlite3)
- **AI:** Anthropic Claude API (vision + text generation)
- **File handling:** Multer

## Running it locally

**Backend:**