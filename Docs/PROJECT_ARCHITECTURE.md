# CodeSense — Project Architecture

This document describes the architectural layout of the **CodeSense** platform, mapping out how the user interface, backend server, database, local container execution sandbox, and external AI services interact.

---

## 1. High-Level System Architecture Diagram

```mermaid
graph TD
    User([Developer / Browser]) <--> |HTTP/HTTPS| Frontend[React SPA]
    
    subgraph FastAPI Backend Host
        Frontend <--> |CORS / JSON API| Backend[FastAPI Backend - Port 8000]
        Backend --> |SQLAlchemy ORM| DB[(SQLite: codesense.db)]
        
        subgraph Code Execution Sandbox
            Backend --> |subprocess.run| Executor[code_executor.py]
            Executor --> |Docker Client API| DockerEngine[Docker Engine]
            DockerEngine --> |Spawn Sandbox Container| Container[rm/non-net container]
            Container --> |Mount Temp Volume| TempDir[Temp Dir on Host]
        end
    end
    
    subgraph External APIs
        Backend --> |google-genai SDK| GeminiAPI[Gemini 2.5 Flash Lite API]
    end
    
    classDef impl fill:#cce6ff,stroke:#3399ff,stroke-width:2px;
    classDef ext fill:#ffe6cc,stroke:#ff9933,stroke-width:2px;
    classDef fut fill:#e1f5fe,stroke:#0288d1,stroke-dasharray: 5 5;
    
    class Frontend,Backend,DB,Executor,DockerEngine,Container,TempDir impl;
    class GeminiAPI ext;
```

---

## 2. Component Descriptions

### A. Frontend Layer (React Single Page Application)
* **Status**: `[IMPLEMENTED]`
* **Technology**: React 19, Monaco Editor (`@monaco-editor/react`), vanilla CSS (`App.css`), Auth component (`Auth.js`).
* **Purpose**: Serves as the primary developer dashboard. Renders a full-sized code editor with custom panels for execution output (`stdout` / `stderr`), the static code review, and user stdin input.
* **State Management**: Uses local state (`useState`) to manage authentication state, active editor content, input streams, and execution and review histories. Persists JWT tokens in `localStorage`.

### B. Backend API Gateway (FastAPI Web Server)
* **Status**: `[IMPLEMENTED]`
* **Technology**: Python 3.14, FastAPI, Uvicorn, Pydantic, SQLAlchemy.
* **Purpose**: Hosts RESTful API endpoints, coordinates user signup and login operations, performs input validation, enforces CORS, manages JWT generation/decryption, and acts as the orchestrator for execution and AI service layers.
* **Concurrency**: Leverages FastAPI's async capability for I/O bound routing, using Uvicorn to serve requests on port `8000`.

### C. Database Layer (SQLite)
* **Status**: `[IMPLEMENTED]`
* **Technology**: SQLite (`codesense.db`), SQLAlchemy.
* **Purpose**: Store relational data. Contains two tables: `users` (storing unique credentials hashed with bcrypt) and `history` (storing history records mapping `user_id`, `language`, `code`, and execution outputs).
* **Isolation**: The file database operates locally. Because SQLite does not support highly concurrent writes, it is suitable for local development/single-user installations.

### D. Code Execution Sandbox Engine (Local Docker Engine)
* **Status**: `[IMPLEMENTED]`
* **Technology**: Docker Engine, Python `subprocess.run`, `/tmp` (virtualized Windows directory).
* **Purpose**: Compiles and executes code blocks. The backend writes the code input into a local temporary file directory and calls Docker via the shell to spin up a container matching the selected runtime language.
* **Sandbox Constraints**:
  * `--network none` (Blocked external connection)
  * `--memory 256m` (RAM ceiling)
  * `--cpus 1` (CPU core limit)
  * `-v` (Mounts code directory to container `/app`)
  * `sh -c` (Enforces compiler-then-execute chains)

### E. Static AI Review Provider (Gemini API)
* **Status**: `[EXTERNAL SERVICE]`
* **Technology**: `google-genai` Python library, model `gemini-2.5-flash-lite`.
* **Purpose**: Performs static reviews of code blocks based on bugs, style, readability, and security.

### F. Piston Execution Service
* **Status**: `[UNUSED IN ACTIVE ROUTES]` (Defined in `execution_service.py` but never imported or invoked by endpoints).
* **Purpose**: Conceptually queries the public Piston API (`https://emkc.org/api/v2/piston/execute`) as an external code executor.

---

## 3. Communication Patterns

```mermaid
sequenceDiagram
    autonumber
    actor User as Developer
    participant FE as React Frontend
    participant BE as FastAPI Backend
    participant DB as SQLite DB
    participant AI as Gemini API
    participant DK as Docker Engine
    
    User->>FE: Click "Review Code"
    FE->>BE: POST /review {code, language}
    BE->>AI: generate_content(model="gemini-2.5-flash-lite")
    AI-->>BE: Returns review text
    BE-->>FE: Returns {review: "..."}
    FE->>User: Render markdown-like review pane
    
    User->>FE: Click "Run Code"
    FE->>BE: POST /execute {code, language, stdin}
    Note over BE: Dependency checks JWT token
    BE->>DK: subprocess.run(docker run --rm --network none --memory 256m ...)
    Note over DK: Compiles/Runs inside container
    DK-->>BE: Captures stdout / stderr
    opt If user is authenticated
        BE->>DB: Save run metadata to History table
        DB-->>BE: Saved
    end
    BE-->>FE: Returns {output: "...", stdout: "...", stderr: "..."}
    FE->>User: Display output terminal
```
