# CodeSense Dependency Inventory

This document lists the packages, runtimes, and services used by the CodeSense project. It distinguishes the packages used by the running application from code that is present in the repository but not connected to the current application flow.

## 1. Frontend packages

These packages are declared in `frontend/package.json` and are installed with `npm install` in the `frontend` folder.

| Package | Version | Used for |
| --- | --- | --- |
| `react` | `^19.2.6` | Creating the interactive user interface with components, state, and effects. |
| `react-dom` | `^19.2.6` | Rendering the React application into the browser page. |
| `@monaco-editor/react` | `^4.7.0` | Embedding the Monaco editor used for writing code. |
| `react-scripts` | `5.0.1` | Starting the React development server, running tests, and creating production builds. |
| `@testing-library/dom` | `^10.4.1` | DOM utilities for frontend tests. |
| `@testing-library/jest-dom` | `^6.9.1` | Browser-focused matchers such as checking whether text is visible. |
| `@testing-library/react` | `^16.3.2` | Rendering and testing React components. |
| `@testing-library/user-event` | `^13.5.0` | Simulating typing, clicking, and other user actions in tests. |
| `web-vitals` | `^2.1.4` | Collecting optional browser performance measurements. |

## 2. Backend Python packages

The backend currently has no committed Python requirements file, so these are identified from its imports and runtime role.

| Package | Where it is used | Used by the running application? | Purpose |
| --- | --- | --- | --- |
| `fastapi` | `main.py`, all route modules, and `utils/auth.py` | Yes | Creates the API endpoints, request handling, CORS middleware, and dependency injection. |
| `pydantic` | `models/request_models.py`, `routes/auth_routes.py` | Yes | Validates request data such as code, language, username, and password. |
| `sqlalchemy` | `database.py`, `models/`, and route modules | Yes | Defines database models and reads or writes user and history data. |
| `google-genai` | `services/ai_service.py` | Yes | Connects the backend to the Google Gemini model for code reviews. |
| `python-dotenv` | `services/ai_service.py` | Yes | Loads values such as `GEMINI_API_KEY` from a `.env` file. |
| `passlib` | `routes/auth_routes.py` | Yes | Provides the password-hashing interface. |
| `bcrypt` | Used through `passlib[bcrypt]` | Yes | Performs the actual secure password hashing. |
| `python-jose` | `routes/auth_routes.py`, `utils/auth.py` | Yes | Creates and verifies JWT login tokens. |
| `uvicorn` | Backend startup command | Yes, when running the API server | Runs the FastAPI application locally, for example with `uvicorn main:app --reload`. |
| `requests` | `services/execution_service.py` | No — inactive code path | Calls the external Piston execution API. The active `/execute` route uses local Docker through `code_executor.py` instead. |

### Backend installation command

From the `backend` folder, the direct Python dependencies can be installed with:

```bash
pip install fastapi "uvicorn[standard]" pydantic sqlalchemy google-genai python-dotenv "passlib[bcrypt]" "python-jose[cryptography]" requests
```

`requests` is included above only because its service file exists in the repository. It is not necessary for the active Docker-based execution flow.

## 3. System dependencies and services

These are not installed by `npm` or `pip`, but the project needs them to run all features.

| Dependency | Used for |
| --- | --- |
| Node.js and npm | Installing frontend packages and running the React development server or production build. |
| Python | Running the FastAPI backend. |
| SQLite | The local `codesense.db` database file. No separate database server is required. |
| Docker Engine or Docker Desktop | Creating isolated containers to compile or run submitted code. |
| Google Gemini API key | Authorizing AI code-review requests through the `GEMINI_API_KEY` environment variable. |

## 4. Docker language images

The code executor chooses one image based on the language selected in the frontend. Docker downloads an image automatically the first time it is needed.

| Language | Image | Tool inside the image |
| --- | --- | --- |
| Python | `python:3.11` | Python interpreter |
| JavaScript | `node:20` | Node.js runtime |
| Java | `eclipse-temurin:21` | Java runtime and `javac` compiler |
| C++ | `gcc:13` | GCC and `g++` compiler |

## 5. Python and browser built-ins

These are used in the code but do not need separate installation:

| Built-in | Used for |
| --- | --- |
| `os` | Reading environment variables and working with file paths. |
| `subprocess` | Starting Docker commands from Python. |
| `tempfile` | Creating a temporary folder for each submitted code file. |
| `uuid` | Creating a unique name for every execution container. |
| `datetime` | Setting JWT expiry times. |
| Browser `fetch` | Sending requests from React to the FastAPI API. |
| Browser `localStorage` | Keeping the login token and username in the browser. |

## 6. What is not part of the current running stack

The documentation folder also mentions Redis, Kubernetes, Judge0, and Piston. They are learning material or future options. The current application does not run them. The only Piston-related code is the inactive `services/execution_service.py` file described above.
