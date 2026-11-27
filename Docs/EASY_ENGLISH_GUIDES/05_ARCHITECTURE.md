# CodeSense Architecture

## Big picture

```text
Browser
  React + Monaco Editor
          |
          | HTTP requests
          v
Python FastAPI backend
  |        |          |          |
  |        |          |          +--> SQLite: users and history
  |        |          +-------------> Gemini: AI code review
  |        +------------------------> Docker: safe code execution
  |
  +--> JSON response back to the browser
```

## Frontend layer

The frontend is in `frontend/src`.

- `App.js` shows the editor, review area, output area, input box, and history sidebar.
- `Auth.js` shows login and signup forms.
- Monaco Editor lets users write code with language support.
- The frontend sends requests to `http://127.0.0.1:8000`.

## Backend layer

The backend is in `backend`.

| Part | Job |
| --- | --- |
| `main.py` | Creates the FastAPI app, enables CORS, and registers routes. |
| `routes/` | Receives API requests. |
| `models/` | Defines request data and database tables. |
| `services/ai_service.py` | Sends code to Gemini. |
| `services/code_executor.py` | Creates Docker commands for safe execution. |
| `utils/auth.py` | Reads and checks JWT tokens. |
| `database.py` | Creates the SQLite connection and database session. |

## Data layer

SQLite stores two main tables:

| Table | Stores |
| --- | --- |
| `users` | User ID, username, and hashed password. |
| `history` | User ID, language, submitted code, output, and review text. |

## Important separation of responsibilities

- The **route** receives the request.
- The **service** does the hard work, such as calling Gemini or Docker.
- The **model** describes the data.
- The **database** stores persistent information.

This separation makes the code easier to read, test, and change.
