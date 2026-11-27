# CodeSense — Interview Cheat Sheet

A high-density reference sheet for technical interviews.

---

## 1. Core Architecture & Stack
* **Frontend**: React 19 SPA + Monaco Editor. Serves on port `3000`.
* **Backend**: FastAPI (Python 3.14) + Uvicorn ASGI Server. Serves on port `8000`.
* **Database**: SQLite (`codesense.db`) + SQLAlchemy ORM.
* **Review Engine**: Gemini API (`gemini-2.5-flash-lite`) via `google-genai` SDK.
* **Execution Engine**: Local Docker subprocess execution (`subprocess.run`).

---

## 2. API Endpoint Matrix

| Method | Endpoint | Request Payload | Response payload | Auth |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/signup` | `{"username", "password"}` | `{"message": "User created..."}` | None |
| **POST** | `/login` | `{"username", "password"}` | `{"access_token", "token_type"}` | None |
| **POST** | `/review` | `{"code", "language"}` | `{"review": "..."}` | Optional |
| **POST** | `/execute` | `{"code", "language", "stdin"}` | `{"output": "..."}` | Optional |
| **GET** | `/history` | None | `[{"id", "language", "code", "output"}]` | **Required** |

---

## 3. Sandboxed Execution Parameters (Docker command)
```bash
docker run --name sandbox_xxx --rm --network none --memory 256m --cpus 1 -v temp_dir:/app <image> sh -c "<cmd>"
```
* `--network none`: Isolates the network, blocking all internet/intranet access.
* `--memory 256m`: Caps memory to 256MB to prevent RAM exhaustion.
* `--cpus 1`: Restricts container execution to a single CPU core.
* `-v temp_dir:/app`: Mounts the host temporary directory to `/app` inside the container.
* `sh -c`: Chains compilation and run commands (e.g. `g++` compile and execute).

---

## 4. Key Security Vulnerabilities in Codebase

1. **Stdin Command Injection** (`code_executor.py`):
   * *Problem*: `echo "{stdin}" | ...` allows command execution inside the container.
   * *Fix*: Pass `stdin` via process pipe `subprocess.run(..., input=stdin)`.
2. **Hardcoded Secrets** (`auth_routes.py` & `auth.py`):
   * *Problem*: `SECRET_KEY = "SUPER_SECRET_KEY"` is stored in code.
   * *Fix*: Load secret key from environment variables: `os.getenv("JWT_SECRET_KEY")`.
3. **Wildcard CORS** (`main.py`):
   * *Problem*: `allow_origins=["*"]` allows requests from any domain.
   * *Fix*: Restrict CORS to trusted domains.

---

## 5. Critical Code Sections to Know

### A. Async event loop vs Thread pool
* FastAPI runs `async def` routes on the single-threaded event loop.
* Standard `def` routes (like `/execute` and `/review`) run in an external thread pool to prevent blocking operations from stalling the event loop.

### B. SQLite thread check override
```python
engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
```
* Required to allow multi-threaded requests in FastAPI to query SQLite without runtime locks.

---

## 6. Interview Pitches (The 30-Second Summary)
> *"I built CodeSense, an AI-assisted code review and sandboxed execution platform. It uses React and Monaco Editor on the frontend, FastAPI on the backend, and SQLite for history storage. Static reviews are analyzed by Gemini, and dynamic executions are compiled and run inside local Docker containers with CPU/memory limits and disabled network access."*
