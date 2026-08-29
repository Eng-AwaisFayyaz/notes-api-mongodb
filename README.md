# Notes API — MongoDB + Mongoose (Week 4)

A REST API for managing notes/tasks, upgraded from the Week 3 in-memory
version to use **MongoDB Atlas** for persistent storage via **Mongoose**.

Built with **Node.js**, **Express.js**, and **Mongoose**. Fully testable
with **Postman**.

## Features

- Full CRUD: Create, Read, Update, Delete notes
- Data persisted in MongoDB Atlas (no more in-memory array)
- Mongoose schema with validation (required fields, length limits)
- Automatic `createdAt` / `updatedAt` timestamps
- Proper HTTP status codes (200, 201, 400, 404, 500)
- Environment variables used for all secrets (`.env`, never committed)

## Tech Stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- dotenv
- cors

## Project Structure

```
notes-api/
├── models/
│   └── Note.js        # Mongoose schema/model
├── routes/
│   └── notes.js        # CRUD route handlers
├── server.js            # Express app entry point + DB connection
├── package.json
├── .env.example          # Template for required env vars
└── .gitignore
```

## Setup Instructions

### 1. Clone the repo

```bash
git clone https://github.com/Eng-AwaisFayyaz/notes-api-mongodb.git
cd notes-api-mongodb
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create a MongoDB Atlas cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and create a free account/cluster.
2. Under **Database Access**, create a database user with a username and password.
3. Under **Network Access**, add your IP address (or `0.0.0.0/0` for development).
4. Click **Connect > Drivers**, choose Node.js, and copy the connection string.

### 4. Configure environment variables

Copy the example file and fill in your own values:

```bash
cp .env.example .env
```

Edit `.env`:

```
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/notesdb?retryWrites=true&w=majority
PORT=5000
```

**Never commit your real `.env` file.** It's already listed in `.gitignore`.

### 5. Run the server

```bash
npm start
```

Or with auto-reload during development:

```bash
npm run dev
```

You should see:

```
Connected to MongoDB Atlas
Server running on http://localhost:5000
```

## API Endpoints

Base URL: `http://localhost:5000/api/notes`

| Method | Endpoint          | Description              | Body                                       |
|--------|-------------------|---------------------------|---------------------------------------------|
| GET    | `/api/notes`      | Get all notes              | —                                            |
| GET    | `/api/notes/:id`  | Get a single note by ID    | —                                            |
| POST   | `/api/notes`      | Create a new note          | `{ "title": "...", "content": "...", "completed": false }` |
| PUT    | `/api/notes/:id`  | Update an existing note    | `{ "title": "...", "content": "...", "completed": true }`  |
| DELETE | `/api/notes/:id`  | Delete a note               | —                                            |

### Example: Create a note (POST)

```
POST /api/notes
Content-Type: application/json

{
  "title": "Finish Week 4 task",
  "content": "Connect the Notes API to MongoDB using Mongoose",
  "completed": false
}
```

Response `201 Created`:

```json
{
  "_id": "66d1f9c2a1b2c3d4e5f6a7b8",
  "title": "Finish Week 4 task",
  "content": "Connect the Notes API to MongoDB using Mongoose",
  "completed": false,
  "createdAt": "2026-08-29T10:00:00.000Z",
  "updatedAt": "2026-08-29T10:00:00.000Z",
  "__v": 0
}
```

## Testing with Postman

1. Import or manually create requests for each endpoint above.
2. Start the server (`npm start`).
3. Test in this order:
   - `POST /api/notes` — create a couple of notes
   - `GET /api/notes` — confirm they were saved
   - `GET /api/notes/:id` — fetch one by its `_id`
   - `PUT /api/notes/:id` — update title/content/completed
   - `DELETE /api/notes/:id` — delete it, then `GET` again to confirm it's gone
4. Check invalid cases too: missing `title`/`content` on POST should return `400`,
   and a non-existent `:id` should return `404`.

## Notes on Security

- Database credentials live only in `.env`, which is git-ignored.
- `.env.example` documents the required variables without real secrets.
- Never push a real connection string (with username/password) to GitHub.

## Author

Awais Fayyaz — DevSynt RISE Full Stack Web Development Internship
