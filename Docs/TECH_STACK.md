# CodeSense Tech Stack

This page is a simple guide to the technologies currently used in CodeSense and the reason each one is included.

## At a Glance

| Area | Technology | Why it is used |
| --- | --- | --- |
| Frontend | React | Builds the interactive browser interface as reusable components. |
| Code editor | Monaco Editor | Gives the browser a VS Code-like editor with syntax highlighting and language support. |
| Backend API | FastAPI | Receives requests from the frontend for login, code review, execution, and history. |
| Request validation | Pydantic | Checks that incoming API data, such as code and language, has the expected format. |
| Database | SQLite | Stores users and their code-execution history in a lightweight local database. |
| Database layer | SQLAlchemy | Lets the Python backend work with database tables through Python models. |
| AI review | Google Gemini | Reviews submitted code for bugs, security, readability, and optimization. |
| Authentication | JWT and bcrypt | Hashes passwords and uses signed tokens to identify logged-in users. |
| Code execution | Docker | Runs untrusted code in a restricted container rather than directly on the host machine. |
| Configuration | python-dotenv | Loads environment values, such as the Gemini API key, from a `.env` file. |
| Frontend testing | React Testing Library | Helps test what users see and do in the React interface. |

## Frontend

### React

**Packages:** `react` and `react-dom`

React builds the CodeSense screen: the login form, code editor, review panel, output panel, and history sidebar. It is useful here because a user action, such as changing the selected language or receiving a review, can update only the part of the page that changed.

### Monaco Editor

**Package:** `@monaco-editor/react`

Monaco is the editor used by VS Code. CodeSense uses its React wrapper so users can write Python, JavaScript, Java, and C++ with syntax highlighting, line numbers, and editor features expected in a developer tool.

### React Scripts and Testing Tools

**Packages:** `react-scripts`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, and `web-vitals`

- `react-scripts` runs the development server, test runner, and production build.
- React Testing Library checks how the interface behaves from a user's perspective.
- `jest-dom` adds readable browser assertions for tests.
- `user-event` simulates clicks, typing, and other user interactions.
- `web-vitals` can measure user-facing performance metrics.

## Backend

### FastAPI and Pydantic

**Packages:** `fastapi` and `pydantic`

FastAPI exposes the backend endpoints, such as `/signup`, `/login`, `/review`, `/execute`, and `/history`. Pydantic validates the data sent to those endpoints before the service handles it. Together, they keep the communication between the React app and Python backend structured and predictable.

### SQLite and SQLAlchemy

**Package:** `sqlalchemy`

SQLite is the local database file (`codesense.db`). It is a good fit for the current project because it needs no separate database server. SQLAlchemy defines Python models for users and execution history, then reads and writes the matching SQLite tables.

### Google Gemini

**Package:** `google-genai`

The backend sends the selected language and code to Gemini. Gemini returns feedback about bugs, optimization, readability, and security. The API key is kept on the backend so it is not exposed to the browser.

### Authentication: bcrypt and JWT

**Packages:** `passlib[bcrypt]` and `python-jose`

- bcrypt hashes passwords before they are stored in the database. The original password is not saved.
- JWT (JSON Web Token) creates a signed token after login. The frontend sends that token with protected requests so the backend can identify the user.

### python-dotenv

**Package:** `python-dotenv`

This package reads values from a `.env` file. In CodeSense, it is used to load sensitive configuration such as `GEMINI_API_KEY` without putting the value directly in source code.

## Safe Code Execution

### Docker

**System dependency:** Docker Engine

Docker runs each code snippet in a temporary container. The current executor supports:

- Python with the `python:3.11` image
- JavaScript with the `node:20` image
- Java with the `eclipse-temurin:21` image
- C++ with the `gcc:13` image

The container has no network access, is limited to 256 MB of memory and one CPU, and is stopped after five seconds. These limits make it much safer to run user-provided code.

## How the Pieces Work Together

1. A user writes code in the React interface using Monaco Editor.
2. React sends the code to a FastAPI endpoint.
3. Pydantic validates the request.
4. The backend either asks Gemini for a review or starts a restricted Docker container to run the code.
5. SQLAlchemy saves the user's history in SQLite when they are logged in.
6. React displays the review, program output, or saved history.

## Not Currently Used by the Running Application

Some other documents in `Docs` discuss technologies such as Redis, Kubernetes, Judge0, and Piston. They are useful for learning and future design, but they are not part of the current running CodeSense application.
