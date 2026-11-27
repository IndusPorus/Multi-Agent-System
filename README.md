<div align="center">

# ◈ CodeSense

### AI-Powered Code Review & Sandboxed Remote Execution Platform

An intelligent, full-stack developer platform that pairs **instant multi-dimensional AI code reviews** with **secure, resource-constrained containerized code execution**.

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19.2+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-Sandboxed-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-2.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Monaco Editor](https://img.shields.io/badge/Monaco%20Editor-VS%20Code%20Engine-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://microsoft.github.io/monaco-editor/)

---

[Features](#-key-features) • [Architecture](#-architecture) • [Security & Sandbox](#-sandboxed-execution--security) • [Tech Stack](#-tech-stack) • [Quick Start](#-quick-start) • [API Reference](#-api-reference) • [Documentation Hub](#-documentation-hub)

</div>

---

## 📌 Problem & Motivation

When software developers review or test untrusted code snippets, pull requests, or student submissions, they face two major problems:

1. **Slow Feedback Loops**: Waiting for manual peer reviews introduces days of latency for spotting basic bugs, algorithmic inefficiencies, readability flaws, or security vulnerabilities.
2. **Local Execution Hazards**: Directly compiling and running untrusted code on a local machine risks **filesystem destruction** (`rm -rf /`), **resource exhaustion** (infinite loops, fork bombs), **credential theft**, and **Server-Side Request Forgery (SSRF)**.

**CodeSense** unifies a modern web-based code editor, static automated AI review, and an ephemeral, isolated Docker sandbox to provide developers with a safe, unified workbench.

---

## ✨ Key Features

- **⚡ Professional IDE Experience**: Full-screen coding interface powered by Microsoft's **Monaco Editor** (the engine behind VS Code) with syntax highlighting, automatic layout adjustment, line count metrics, and multi-language presets.
- **🤖 Automated AI Code Review**: Analyzes code using Google's **Gemini 2.5 Flash Lite** model across 4 critical pillars:
  - 🐛 **Bugs & Logic Defects**
  - ⚡ **Performance & Algorithmic Optimization (Big-O)**
  - 📖 **Readability & Clean Code Standards**
  - 🛡️ **Security Vulnerabilities & Anti-Patterns**
- **🐳 Secure Sandboxed Execution**: Executes untrusted code inside isolated, ephemeral Docker containers with strict safety guardrails:
  - No internet or network access (`--network none`)
  - Strict RAM capping (`--memory 256m`)
  - Hard CPU thread limit (`--cpus 1.0`)
  - 5-second execution timeout protection with automated SIGKILL
  - Ephemeral containers destroyed immediately after run (`--rm` & `docker rm -f`)
- **⌨️ Interactive STDIN Support**: Dedicated input stream interface for competitive programming, scripts, and algorithms expecting user input.
- **🔐 JWT Authentication & Security**: Secure user registration and login with **bcrypt** password hashing and signed JSON Web Tokens (`HS256`).
- **📜 Persistent Run History**: Relational SQLite database (`codesense.db`) automatically recording all runs, user code snippets, languages, and outputs. History items can be loaded back into the editor with one click.
- **🌐 Polyglot Support**: First-class execution and review support for **Python**, **JavaScript (Node.js)**, **Java**, and **C++**.

---

## 🏗 Architecture

```mermaid
graph TD
    User([Developer / Browser]) <--> |HTTPS / JSON| ReactUI[React 19 SPA + Monaco Editor]

    subgraph Backend Host [FastAPI Application Server - Port 8000]
        ReactUI <--> |CORS / REST API| Router[FastAPI API Gateway]
        Router --> |Password Hashing & JWT| Auth[Auth Service - bcrypt / python-jose]
        Router --> |SQLAlchemy ORM| DB[(SQLite: codesense.db)]
        
        Router --> |review_code_logic| AISvc[AI Service: google-genai SDK]
        Router --> |execute_code_logic| ExecSvc[Code Executor: code_executor.py]
        
        subgraph Sandbox Isolation Layer
            ExecSvc --> |subprocess / Docker CLI| DockerDaemon[Docker Engine]
            DockerDaemon --> |Spin Up Ephemeral Container| Sandbox[Isolated Container]
            Sandbox --> |Mount Temp Source Code| TempFS[Host Temp Directory]
            Sandbox -.-> |Blocked: --network none| WAN((Internet / Intranet))
        end
    end

    subgraph Cloud AI Provider
        AISvc <--> |Encrypted HTTPS API| GeminiAPI[Google Gemini 2.5 Flash Lite]
    end

    classDef impl fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef ext fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef blocked fill:#ffebee,stroke:#c62828,stroke-width:2px,stroke-dasharray: 4 4;

    class ReactUI,Router,Auth,DB,ExecSvc,DockerDaemon,Sandbox,TempFS impl;
    class GeminiAPI ext;
    class WAN blocked;
```

---

## 🛡 Sandboxed Execution & Security

Running untrusted arbitrary code submitted over the web requires defense-in-depth:

| Security Control | Implementation | Threat Prevented |
| :--- | :--- | :--- |
| **Network Isolation** | `--network none` | Prevents SSRF, port scanning, data exfiltration, crypto-mining, and malware downloads. |
| **Memory Capping** | `--memory 256m` | Blocks memory exhaustion attacks (`[0] * 10**9`) from triggering host Out-Of-Memory (OOM) crashes. |
| **CPU Restriction** | `--cpus 1.0` | Prevents infinite loops (`while True: pass`) from pegging all host CPU cores. |
| **Timeout Enforcement** | `timeout=5s` & `docker kill` | Halts runaway code and infinite loops after 5 seconds, returning clean diagnostics to the user. |
| **Filesystem Isolation** | Host `tempfile` mounted to `/app` | The container cannot access host files, secrets, or configuration files outside the mounted scratch folder. |
| **Automated Cleanup** | `--rm` flag + `finally: docker rm -f` | Guarantees container and disk cleanup even if the process times out or crashes. |
| **API Key Protection** | Server-Side Proxy Pattern | The Gemini API key is never exposed to the client; all AI calls are proxied through FastAPI. |

---

## 💻 Supported Language Environments

| Language | Container Image | Source File | Compile & Run Command |
| :--- | :--- | :--- | :--- |
| **Python** | `python:3.11` | `code.py` | `echo "<stdin>" \| python /app/code.py` |
| **JavaScript** | `node:20` | `code.js` | `echo "<stdin>" \| node /app/code.js` |
| **Java** | `eclipse-temurin:21` | `Main.java` | `javac /app/Main.java && echo "<stdin>" \| java -cp /app Main` |
| **C++** | `gcc:13` | `main.cpp` | `g++ /app/main.cpp -o /app/a.out && echo "<stdin>" \| /app/a.out` |

---

## 🧰 Tech Stack

### Frontend
- **Framework**: React 19 (Hooks, Functional Components)
- **Code Editor**: `@monaco-editor/react` (VS Code Editor Engine)
- **Styling**: Modern dark-mode UI with vanilla CSS (`App.css`)
- **State & Data**: Native `fetch` with Bearer Token authorization and `localStorage` persistence

### Backend
- **Framework**: FastAPI (Python 3.10+) with ASGI support
- **Server**: Uvicorn
- **Validation**: Pydantic v2 (Strict request-response models)
- **ORM & Database**: SQLAlchemy with SQLite (`codesense.db`)
- **Authentication**: JWT (`python-jose`) & Password Hashing (`passlib[bcrypt]`)
- **AI SDK**: Google GenAI SDK (`google-genai`) querying `gemini-2.5-flash-lite`
- **Execution Engine**: Docker Engine via Python `subprocess` orchestration

---

## 📁 Project Structure

```
AI code review platform/
├── backend/
│   ├── models/                  # Pydantic & SQLAlchemy schemas
│   │   ├── history.py           # Execution history database model
│   │   ├── request_models.py    # CodeRequest, CodeResponse models
│   │   └── user.py              # User authentication model
│   ├── routes/                  # Modular FastAPI routers
│   │   ├── auth_routes.py       # POST /signup, POST /login
│   │   ├── execute_routes.py    # POST /execute
│   │   ├── history_routes.py    # GET /history
│   │   └── review_routes.py     # POST /review
│   ├── services/                # Business logic layer
│   │   ├── ai_service.py        # Gemini API review integration
│   │   ├── code_executor.py     # Docker container execution engine
│   │   └── execution_service.py # Piston/Judge0 remote runner reference
│   ├── utils/                   # Shared helpers
│   │   ├── auth.py              # JWT dependency injection
│   │   └── language_map.py      # Language identifiers mapping
│   ├── database.py              # SQLAlchemy engine & session maker
│   ├── main.py                  # FastAPI application entrypoint & CORS
│   ├── requirements.txt         # Python dependencies
│   └── .env.example             # Environment variables template
├── frontend/
│   ├── public/                  # Static assets & HTML template
│   ├── src/
│   │   ├── App.css              # Custom dark-theme styling
│   │   ├── App.js               # Main workspace, Monaco layout, API client
│   │   ├── Auth.js              # Login & Registration component
│   │   ├── index.css            # Global resets
│   │   └── index.js             # React DOM root entrypoint
│   └── package.json             # React dependencies & scripts
├── Docs/                        # Complete technical documentation hub
│   ├── PROJECT_ARCHITECTURE.md
│   ├── REQUEST_FLOW.md
│   ├── API_DOCUMENTATION.md
│   ├── FRONTEND_DEEP_DIVE.md
│   ├── BACKEND_DEEP_DIVE.md
│   ├── AI_INTEGRATION.md
│   ├── CODE_EXECUTION.md
│   ├── DOCKER_COMPLETE_GUIDE.md
│   ├── DOCKER_SECURITY.md
│   ├── TECH_STACK.md
│   ├── DEPENDENCIES.md
│   ├── INTERVIEW_QUESTIONS.md
│   ├── INTERVIEW_CHEATSHEET.md
│   └── EASY_ENGLISH_GUIDES/
├── .gitignore                   # Secrets, virtualenvs & DB ignore rules
└── README.md                    # Project landing page
```

---

## 🚀 Quick Start

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (must be running for code execution)
- [Python 3.10+](https://www.python.org/)
- [Node.js 18+](https://nodejs.org/) & npm
- A [Google Gemini API Key](https://aistudio.google.com/)

---

### 1. Clone the Repository
```bash
git clone https://github.com/IndusPorus/CodeSense.git
cd CodeSense
```

---

### 2. Backend Setup

1. **Navigate to the backend directory**:
   ```bash
   cd backend
   ```

2. **Create and activate a virtual environment**:
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   Create a `.env` file in the `backend/` folder (or copy from `.env.example`):
   ```bash
   cp .env.example .env
   ```
   Add your Gemini API key:
   ```env
   GEMINI_API_KEY=AIzaSyYourActualGeminiAPIKeyHere
   ```

5. **Start the FastAPI backend server**:
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   *The backend will be running at `http://127.0.0.1:8000`.*
   *Interactive Swagger docs will be available at `http://127.0.0.1:8000/docs`.*

---

### 3. Pull Required Docker Images
To allow instant code execution without download delays on first run, pull the runtime images:
```bash
docker pull python:3.11
docker pull node:20
docker pull eclipse-temurin:21
docker pull gcc:13
```

---

### 4. Frontend Setup

1. **Open a new terminal and navigate to the frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install Node packages**:
   ```bash
   npm install
   ```

3. **Start the React development server**:
   ```bash
   npm start
   ```
   *The client will launch automatically in your browser at `http://localhost:3000`.*

---

## 📡 API Reference

Interactive OpenAPI documentation is generated automatically by FastAPI at `/docs`.

| Method | Endpoint | Description | Auth Required | Request Body |
| :--- | :--- | :--- | :---: | :--- |
| `POST` | `/signup` | Register a new user | ❌ | `{"username": "...", "password": "..."}` |
| `POST` | `/login` | Authenticate & receive JWT | ❌ | `{"username": "...", "password": "..."}` |
| `POST` | `/review` | Get Gemini static review | Optional | `{"code": "...", "language": "...", "stdin": "..."}` |
| `POST` | `/execute` | Run code in Docker sandbox | Optional | `{"code": "...", "language": "...", "stdin": "..."}` |
| `GET` | `/history` | Fetch user run history | ✅ | *None (Bearer Token in Header)* |
| `GET` | `/` | API Healthcheck | ❌ | *None* |

---

## 📚 Documentation Hub

For in-depth explanations, system design architectures, interview preparation, and technical deep dives, check out the dedicated markdown guides in the [`Docs/`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs) folder:

- **[System Architecture](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/PROJECT_ARCHITECTURE.md)** — Comprehensive architecture diagrams and component interactions.
- **[Request & Execution Flow](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/REQUEST_FLOW.md)** — Lifecycle of `/review` and `/execute` from React to Docker.
- **[API Documentation](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/API_DOCUMENTATION.md)** — Full schema documentation, status codes, and Swagger guide.
- **[Docker Complete Guide](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/DOCKER_COMPLETE_GUIDE.md)** — Foundational and advanced Docker guide for interviews.
- **[Docker Security Deep Dive](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/DOCKER_SECURITY.md)** — Namespaces, cgroups, escape vulnerabilities, and sandboxing.
- **[Backend Deep Dive](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/BACKEND_DEEP_DIVE.md)** — FastAPI modularity, Pydantic, and SQLAlchemy sessions.
- **[Frontend Deep Dive](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/FRONTEND_DEEP_DIVE.md)** — Monaco integration, state synchronization, and hooks.
- **[AI Integration Guide](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/AI_INTEGRATION.md)** — Gemini SDK prompt design, error handling (404 vs 429), and proxying.
- **[Concurrency & Async I/O](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/CONCURRENCY.md)** — FastAPI event loop vs. blocking subprocess execution.
- **[Tech Stack Guide](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/TECH_STACK.md)** — Explanations of every technology in the project.
- **[Dependencies Inventory](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/DEPENDENCIES.md)** — Breakdown of all npm packages and Python dependencies.
- **[Interview Question Bank (80+ Questions)](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/INTERVIEW_QUESTIONS.md)** — Easy, Medium, and Hard technical interview questions with ideal answers.
- **[Interview Cheatsheet](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/INTERVIEW_CHEATSHEET.md)** — High-density 1-page quick revision sheet.
- **[Easy English Guides](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/Docs/EASY_ENGLISH_GUIDES/)** — Clear, conversational guides explaining the platform concepts step-by-step.

---

## 🔮 Future Roadmap

- [ ] **Asynchronous Task Queue (Celery + Redis)**: Decouple container execution from HTTP threads for horizontal scalability.
- [ ] **Interactive Code-Diff / Auto-Fix Agent**: Allow users to click "Auto-Fix" to accept AI-suggested bug fixes directly into Monaco Editor.
- [ ] **GitHub Webhook Integration**: Automatically review incoming Pull Requests and post inline review comments.
- [ ] **Enhanced Sandboxing (gVisor)**: Run execution containers with Google's user-space kernel runtime (`runsc`) for zero-kernel-compromise isolation.
- [ ] **Rich Markdown Parsing with DOMPurify**: Render formatted markdown with syntax-highlighted code blocks securely.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
