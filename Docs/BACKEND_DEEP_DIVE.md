# CodeSense — Backend Deep Dive

This document provides a technical breakdown of the FastAPI backend application located in the [`backend`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/backend) folder.

---

## 1. Project Organization & Modular Architecture

The backend codebase is structured using separation of concerns:
```
backend/
├── codesense.db         # [IMPLEMENTED] SQLite Database File
├── database.py          # [IMPLEMENTED] SQLAlchemy Database Connection Engine
├── main.py              # [IMPLEMENTED] FastAPI Server Initialization & Config
├── models/              # [IMPLEMENTED] Database & Pydantic Models
│   ├── history.py
│   ├── request_models.py
│   └── user.py
├── routes/              # [IMPLEMENTED] Endpoint Route Declarations
│   ├── auth_routes.py
│   ├── execute_routes.py
│   ├── history_routes.py
│   └── review_routes.py
├── services/            # [IMPLEMENTED] Business Logic Layer
│   ├── ai_service.py
│   ├── code_executor.py
│   └── execution_service.py  # [UNUSED] Piston/Judge0 logic
└── utils/               # [IMPLEMENTED] Shared Utility Modules
    ├── auth.py          # JWT validation dependency
    └── language_map.py
```

### Why Modular Design?
Putting all code, routes, and database models in a single `main.py` creates a "God File" that is difficult to test, maintain, and merge. By dividing the project into layers (Router, Service, Model, Utility), we get several benefits:
* **Separation of Concerns**: HTTP operations exist in routes; business and infrastructure logic (spawning docker, calling Gemini) live in services; database interactions live in models.
* **Testability**: Unit tests can mock the service layers without needing to boot the full FastAPI application.
* **Parallel Development**: Developers can work on different endpoints (e.g. `auth_routes` vs. `execute_routes`) without editing the same file.

---

## 2. Core Configurations

### A. Server Entrypoint (`main.py`)
Configures and initializes the FastAPI instance:
* **Database Setup**: Builds tables on startup by executing `Base.metadata.create_all(bind=engine)`.
* **CORS Settings**:
  ```python
  app.add_middleware(
      CORSMiddleware,
      allow_origins=["*"],
      allow_credentials=True,
      allow_methods=["*"],
      allow_headers=["*"],
  )
  ```
  > [!WARNING]
  > Letting origin equal `["*"]` allows any web application to call this backend. In production, this must be locked down to the frontend domain (e.g., `https://codesense.domain.com`) to block cross-origin request spoofing.

---

### B. Database Initialization (`database.py`)
Establishes the connection pool to SQLite:
```python
DATABASE_URL = "sqlite:///./codesense.db"
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}
)
SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)
Base = declarative_base()
```
* `check_same_thread: False` is necessary for SQLite in multi-threaded web applications like FastAPI, so that different threads can share the database file without runtime locks.

---

## 3. Data Schema & Models

### A. Pydantic Models (`models/request_models.py`)
FastAPI uses Pydantic for data validation, serialization, and OpenAPI documentation:
```python
from pydantic import BaseModel

class CodeRequest(BaseModel):
    code: str
    language: str
    stdin: str = ""
```
* **Validation**: If a client POSTs to `/execute` with a missing `language` key, Pydantic intercepts the payload at the route gateway, returning a `422 Unprocessable Entity` response with the exact field failure without running any service code.

### B. SQLAlchemy Models (`models/user.py` & `models/history.py`)
Translate python classes to SQLite tables:
* **User**: Maps credentials. Uses `username` (Unique string index) and hashed `password`.
* **History**: Maps logs. Retains `user_id` (ForeignKey linking `users.id`), `language`, `code`, execution `output` (stdout/stderr), and `review`.

---

## 4. Key Authorization Utilities

Authentication uses JSON Web Tokens (JWT) inside [`backend/utils/auth.py`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/backend/utils/auth.py).

```python
def get_current_user(authorization: str = Header(None)):
    if not authorization:
        return None
    try:
        token = authorization.split(" ")[1]
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("user_id")
        db = SessionLocal()
        user = db.query(User).filter(User.id == user_id).first()
        return user
    except:
        return None
```
> [!IMPORTANT]
> **Silenced Exceptions Security Risk**: The helper wraps token decryption inside a bare `except:` block, returning `None` if the token is expired, has an invalid signature, or contains structural errors. It does not raise a `401 Unauthorized` or `403 Forbidden` exception. This means:
> 1. In `history_routes.py`, the code must check `if not current_user` manually.
> 2. In `execute_routes.py`, executions run anonymously if the token signature validation fails, rather than blocking the user with an authorization failure notification.

---

## 5. Architectural Interview Prep

### Why FastAPI?
> *"FastAPI utilizes ASGI (Asynchronous Server Gateway Interface) standards, allowing it to handle concurrent concurrent clients asynchronously using Python's `async/await` syntax. It parses data structures natively with Pydantic, which generates automatic OpenAPI schemas, saving development time and enforcing type safety."*

### Why separate services from route handlers?
> *"Keeping routes thin and delegating database and infrastructure calls to services ensures modularity. This separates our HTTP layer (CORS, JWT headers, parameters) from our business execution layer (writing code to disk, running Docker containers, calling the Gemini API). It allows us to swap the execution service or update database logic without modifying route definitions."*

### Why Pydantic?
> *"Pydantic handles serialization, deserialization, and structural data validation in Python. When request payloads arrive, Pydantic enforces types (e.g. checking that `code` is a string), and automatically parses input JSON to Pydantic objects. It abstracts payload sanitization and data coercion, returning structured error messages if inputs do not match."*
