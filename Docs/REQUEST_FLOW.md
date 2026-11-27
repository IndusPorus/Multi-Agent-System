# CodeSense — Request Flow Documentation

This document traces the step-by-step lifecycle of HTTP request-response patterns in CodeSense when users trigger code reviews and execution tasks.

---

## 1. Code Review Flow

### Lifecycle Sequence

```mermaid
graph TD
    A[User clicks 'Review Code' in UI] --> B{Code input validation: code.trim?}
    B -- Empty --> C[Notify User 'Paste some code first' via Toast]
    B -- Non-Empty --> D[Set loading state to True]
    D --> E[Fetch POST /review]
    E --> F[headers: Content-Type: application/json, Authorization: Bearer token]
    F --> G[FastAPI Router: @router.post/review]
    G --> H[Validate body schema with Pydantic CodeRequest]
    H --> I[Invoke services/ai_service.py: review_code_logic]
    I --> J[Initialize genai.Client with GEMINI_API_KEY]
    J --> K[Format system prompt with code & language]
    K --> L[API Call: client.models.generate_content]
    L --> M[Receive response.text]
    M --> N[Return JSON to frontend: review: response.text]
    N --> O[React sets state: setReview data.review]
    O --> P[Toast Alert: Review generated]
    P --> Q[Clear loading state: setLoading False]
    Q --> R[Display review in scrollable pre block]
```

### Detailed Execution Steps
1. **User Action**: The user enters their code inside the Monaco editor (lines 586–648 in `App.js`) and clicks **Review Code** (lines 813–825).
2. **Frontend Validation**: `reviewCode` (lines 194–267 in `App.js`) runs. It first checks if `code` is empty. If it is, a red error toast is fired: `notify("Paste some code first.", "error")`.
3. **State Transition**: `setLoading(true)` is called, which updates the UI to disable the button and show a `"Reviewing..."` loading spinner.
4. **Network Call**: The frontend sends a POST request to `${apiBase}/review` using the browser `fetch` API:
   * **Headers**: `Content-Type: application/json` and `Authorization: Bearer <JWT_Token>` (fetched from `localStorage`).
   * **Body**: JSON serialized payload: `{"code": "...", "language": "...", "stdin": "..."}`.
5. **Backend Routing**: FastAPI intercepts the POST request at `backend/routes/review_routes.py:10` (`review_code`). Pydantic's `CodeRequest` class verifies that `code` and `language` are valid string structures.
6. **Business Logic Execution**: The backend invokes `review_code_logic` (lines 12–44 in `backend/services/ai_service.py`).
7. **Gemini SDK Communication**:
   * The client instantiates a `genai.Client`.
   * A prompt is constructed with structural instructions: Analyze Bugs, Optimization, Readability, and Security.
   * `client.models.generate_content(model="gemini-2.5-flash-lite", contents=prompt)` is called.
8. **Error Isolation**:
   * *Success Case*: Returns `{"review": response.text}`.
   * *Failure Case* (e.g. invalid key, model deprecation, rate limit): The exception is caught, returning `{"error": str(e)}`.
9. **React State Dispatch**:
   * The fetch promise resolves on the client.
   * `setReview` extracts `data.review` or falls back to alternate response fields like `data.response`, `data.result`, `data.message`, or `"No review returned."`.
   * A success toast notification is triggered: `notify("Review generated!")`.
   * `setLoading(false)` returns control back to the UI.

---

## 2. Code Execution Flow

### Lifecycle Sequence

```mermaid
graph TD
    A[User clicks 'Run Code'] --> B{Code validation: code.trim?}
    B -- Empty --> C[Notify User via Toast]
    B -- Non-Empty --> D[Set executing state to True]
    D --> E[Fetch POST /execute]
    E --> F[FastAPI Route: Depends get_current_user]
    F --> G[Extract JWT Token from Header]
    G --> H{Valid Token?}
    H -- No/None --> I[current_user = None]
    H -- Yes --> J[Retrieve User from DB & assign current_user]
    I & J --> K[Invoke services/code_executor.py: execute_code_logic]
    K --> L[Generate container_name = sandbox_uuid]
    L --> M[Match language config]
    M --> N[Create Temp Dir & write source file]
    N --> O[Run subprocess.run docker run --rm --network none --memory 256m]
    O --> P{Check Timeout > 5s?}
    P -- Yes --> Q[Call docker kill and return error]
    P -- No --> R[Collect stdout/stderr & exit code]
    Q & R --> S[Cleanup: docker rm -f container]
    S --> T{current_user Valid?}
    T -- Yes --> U[Save record to DB History table]
    T -- No --> V[Skip Save]
    U & V --> W[Return response payload to Frontend]
    W --> X[React sets state: setOutput data.output]
    X --> Y[Call fetchHistory to update sidebar]
    Y --> Z[Clear executing state to False]
```

### Detailed Execution Steps
1. **User Action**: The user writes code, optionally adds custom command line input in the `stdin.txt` terminal container, and clicks **Run Code** (lines 827–839 in `App.js`).
2. **Frontend Validation**: `executeCode` (lines 270–345) confirms the string has non-empty values. It sets `setExecuting(true)`.
3. **HTTP Fetch**: A POST call is dispatched to `http://127.0.0.1:8000/execute` with credentials.
4. **Backend Authorization Hook**:
   * FastAPI uses `Depends(get_current_user)` to intercept the Authorization header.
   * `utils/auth.py:15` decodes the token with JWT using `SUPER_SECRET_KEY` and queries SQLite database for the User.
   * *Important*: If decoding fails or no header is present, it returns `None`. The execute endpoint does **not** fail; it continues running anonymously.
5. **Docker Execution Sandbox Lifecycle**:
   * The backend route calls `execute_code_logic(code, language, stdin)` in `services/code_executor.py`.
   * A unique name is generated: `container_name = f"sandbox_{uuid.uuid4().hex[:8]}"`.
   * The service maps `"Python"`, `"JavaScript"`, `"Java"`, or `"C++"` to its respective container image (e.g. `gcc:13`, `node:20`) and source filename (e.g. `main.cpp`).
   * A temporary folder is created using Python's `tempfile.TemporaryDirectory()`. The code is written into this directory.
   * A shell command is prepared to run the code. For compiled languages, it links compilation and run stages (e.g., `g++ /app/main.cpp -o /app/a.out && echo "<stdin>" | /app/a.out`).
   * `subprocess.run` launches the Docker CLI command:
     `docker run --name sandbox_xxx --rm --network none --memory 256m --cpus 1 -v temp_dir:/app gcc:13 sh -c "command"`
6. **Safety & Timeout Intercept**:
   * If container execution exceeds `5` seconds, a `subprocess.TimeoutExpired` exception is raised.
   * The backend catches this, executes `docker kill <container_name>`, and returns `{"error": "Code execution timed out"}`.
7. **Cleanup**: Regardless of success or failure, the `finally` block runs a cleanup command: `docker rm -f <container_name>` to release system resources and delete orphaned containers.
8. **History Recording**:
   * If `current_user` was loaded in step 4, the backend creates a `History` database model instance, linking `user_id`, `language`, `code`, and the output (stdout/stderr).
   * It commits this record to the SQLite database.
9. **UI Display & History Sync**:
   * The backend returns the output string.
   * The React client catches the payload, updates `setOutput(data.output || data.error)`, and calls `fetchHistory()` to fetch and display the new history cards in the slide-out navigation bar.
   * `setExecuting(false)` is resolved.
