# Dependencies Used by CodeSense

## Frontend packages

These are listed in `frontend/package.json`.

| Package | Why it is needed |
| --- | --- |
| `react` and `react-dom` | Build and display the user interface. |
| `@monaco-editor/react` | Adds the Monaco code editor to React. |
| `react-scripts` | Starts, tests, and builds the React app. |
| `@testing-library/dom` | Helps test browser elements. |
| `@testing-library/jest-dom` | Adds readable test checks for the webpage. |
| `@testing-library/react` | Helps test React components. |
| `@testing-library/user-event` | Simulates user typing and clicks in tests. |
| `web-vitals` | Measures optional browser performance values. |

## Backend packages

| Package | Why it is needed |
| --- | --- |
| `fastapi` | Creates the Python API. |
| `uvicorn` | Runs the FastAPI server locally. |
| `pydantic` | Validates API request data. |
| `sqlalchemy` | Talks to the SQLite database through Python models. |
| `google-genai` | Calls Gemini for AI code review. |
| `python-dotenv` | Loads environment variables from `.env`. |
| `passlib[bcrypt]` | Hashes user passwords securely. |
| `python-jose[cryptography]` | Creates and checks JWT login tokens. |

## Runtime tools

| Tool | Why it is needed |
| --- | --- |
| Node.js and npm | Install and run the React frontend. |
| Python | Run the FastAPI backend. |
| Docker Engine or Docker Desktop | Run code in isolated containers. |
| SQLite | Store data in the local `codesense.db` file. |
| Gemini API key | Allow the backend to request AI code reviews. |

## Docker images

| Selected language | Image | Inside the image |
| --- | --- | --- |
| Python | `python:3.11` | Python interpreter |
| JavaScript | `node:20` | Node.js runtime |
| Java | `eclipse-temurin:21` | Java runtime and `javac` compiler |
| C++ | `gcc:13` | GCC and `g++` compiler |

## Note about inactive code

`requests` appears in `services/execution_service.py` for an older Piston API idea. The active `/execute` endpoint does not use that file; it uses Docker through `services/code_executor.py`.
