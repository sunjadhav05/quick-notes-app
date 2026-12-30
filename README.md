# Quick Notes

**Live app:** Add your deployed Render URL here after deployment.

A responsive full-stack note-taking app built for Workora Full Stack Development — Task 1. Create, view and delete notes without refreshing the page.

## Features

- Create notes with a 500-character limit.
- View notes newest-first and delete individual notes.
- Asynchronous frontend requests using the browser Fetch API.
- Express REST API with JSON validation and clear error responses.
- JSON-file storage for this learning project.
- Responsive layout and safe text rendering (user input is displayed with `textContent`).

## Tech stack

Node.js, Express 5, HTML, CSS and vanilla JavaScript.

## Run locally

1. Install Node.js 22 or newer.
2. In the project folder, run `npm install`.
3. Start the app with `npm start` (or `npm run dev` during development).
4. Open `http://localhost:3000`.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Returns all notes, newest first. |
| POST | `/api/notes` | Creates a note. JSON body: `{ "text": "Buy milk" }`. Returns 201 or 400. |
| DELETE | `/api/notes/:id` | Deletes a note. Returns 204 or 404. |

Errors are returned as JSON, for example `{ "error": "Please write something before saving." }`.

## Test the API

Start the server, then in another terminal run:

```bash
npm run check
```

To test a deployed app:

```bash
node check-api.mjs https://YOUR-APP.onrender.com
```

## Deploy on Render

1. Push this repository to GitHub and make it **Public**.
2. In Render, choose **New + → Web Service** and connect this repository.
3. Use `npm install` as the build command and `npm start` as the start command.
4. Deploy, open the generated `https://...onrender.com` URL, and test adding and deleting notes.
5. Replace the Live app line at the top of this README with the real URL.

## Storage note

Notes are stored in `data/notes.json`. On free hosting, local files may be reset when an instance restarts or is redeployed. Persistent production data should use a managed database or persistent disk.

## Learning reflection

This project helped me understand how a frontend communicates with a backend through REST API endpoints and the Fetch API. I practised validating request data, saving records in a JSON file, handling server errors and building a responsive interface.
