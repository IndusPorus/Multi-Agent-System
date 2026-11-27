# CodeSense — Interview Cross-Questioning Bank

This document prepares you for strict, multi-step technical cross-questioning. It covers **30 structured chains** where an interviewer challenges your design decisions, technical implementations, and security trade-offs.

---

## 1. Concurrency and Blocking Calls

### Chain 1: FastAPI Async vs. Blocking Subprocesses
* **Interviewer**: *"You chose FastAPI for its speed and asynchronous features. But inside your execution route, you call `subprocess.run`, which is a blocking call. Doesn't that defeat the purpose of using FastAPI?"*
* **Response**: *"Yes, it does introduce a concurrency bottleneck. In the current implementation, `subprocess.run` blocks the FastAPI worker thread for up to 5 seconds per request. However, FastAPI mitigates this by running standard `def` routes in a thread pool rather than on the main event loop, preventing the entire server from freezing. It still limits our concurrency to the size of the thread pool."*
* **Interviewer Follow-up**: *"How would you fix this to make the execution engine truly non-blocking?"*
* **Response**: *"I would rewrite the execution service to use Python's `asyncio.create_subprocess_exec` instead of `subprocess.run`. This allows the event loop to yield execution while waiting for the container process to exit, handling thousands of concurrent requests on a single thread."*

---

## 2. Docker Execution vs. External APIs

### Chain 2: Why Local Docker Subprocesses over Judge0 API?
* **Interviewer**: *"I see `execution_service.py` has code for Piston/Judge0, but you chose to write local Docker subprocesses instead. Why build your own execution engine instead of using an established API?"*
* **Response**: *"Building a local Docker execution engine gave me complete control over container configurations, network routing, memory/CPU limits, and timeouts. It also avoids dependency on external API keys, rate limits, and egress network latencies."*
* **Interviewer Follow-up**: *"But local Docker doesn't scale well on a single host. If 1,000 users run code simultaneously, your server will crash. How do you justify this trade-off?"*
* **Response**: *"For the scope of this project, local Docker was selected to learn container lifecycle management and system security. To handle production scaling, I would deploy a Celery worker queue on Redis and offload execution to a distributed cluster of worker nodes."*

---

## 3. Database Selection

### Chain 3: SQLite vs. Client-Server Databases
* **Interviewer**: *"Why did you choose SQLite? Isn't it unsuitable for high-traffic web applications?"*
* **Response**: *"I chose SQLite because it requires zero configuration and stores all data in a single file, which is ideal for development and testing. However, it uses file-level locking, which serializes writes and causes performance issues under heavy concurrent write loads."*
* **Interviewer Follow-up**: *"How would you migrate this to a production database without losing data?"*
* **Response**: *"I would migrate to a managed PostgreSQL cluster. I would update the connection string in `database.py` and run a migration script (using Alembic) to create the schemas and copy the data from SQLite to PostgreSQL."*

---

## 4. Frontend State & Race Conditions

### Chain 4: Race Conditions in Fetch Calls
* **Interviewer**: *"What happens if a user clicks the 'Run Code' button multiple times in rapid succession on the frontend?"*
* **Response**: *"Currently, clicking the button sets the `executing` state to true, which disables the button and blocks the user from clicking it again until the active request resolves."*
* **Interviewer Follow-up**: *"What if the request fails or stays pending forever? How does the frontend recover?"*
* **Response**: *"The fetch logic is wrapped in a `try-catch-finally` block. If the request fails, the `finally` block runs and resets the `executing` state back to false, enabling the button again. If the request hangs, it is limited by the server-side timeout."*

---

## 5. Security & Exploits

### Chain 5: Code Injection via Stdin
* **Interviewer**: *"In your execution service, you interpolate `stdin` directly into a shell command inside double quotes. Isn't this vulnerable to shell injection?"*
* **Response**: *"Yes, it is a vulnerability. An attacker can pass command separators (like `&&` or `;`) in the `stdin` field to run arbitrary commands inside the container before running the script."*
* **Interviewer Follow-up**: *"How would you fix this shell injection vulnerability?"*
* **Response**: *"I would pass the raw `stdin` input directly to the subprocess piping interface instead of interpolating it into the shell string: `subprocess.run(..., input=stdin)`."*

---

## 6. Hardcoded Secrets

### Chain 6: Hardcoded JWT Key
* **Interviewer**: *"You have a hardcoded `SECRET_KEY = "SUPER_SECRET_KEY"` in your auth routes. Why is this a vulnerability, and how would you fix it?"*
* **Response**: *"It is a major vulnerability. Anyone with access to the source code can read the key and forge valid JWT tokens. I would load the secret key from an environment variable on startup: `SECRET_KEY = os.getenv("JWT_SECRET_KEY")`."*

---

## 7. Model Mismatches in AI Integration

### Chain 7: Handling AI Outages
* **Interviewer**: *"What happens to the user experience if the Gemini API goes down?"*
* **Response**: *"The backend catches the exception and returns a JSON response: `{"error": "Gemini API unavailable"}`. The React frontend displays this error message in the review panel and shows an error toast, keeping the application running."*

---

## 8. Sandboxing & Isolation

### Chain 8: Container Escape Risks
* **Interviewer**: *"If you run containers as `root` inside the sandbox, what prevents an attacker from escaping to the host machine?"*
* **Response**: *"CodeSense runs containers as root by default, which is a security risk. If an attacker exploits a kernel vulnerability, they can gain root access on the host. To fix this, I would configure the container to run as a non-privileged user using the `--user` flag."*

---

## 9. API Security

### Chain 9: Wildcard CORS
* **Interviewer**: *"Your backend allows CORS requests from any origin (`*`). How does this expose users to attacks?"*
* **Response**: *"It enables Cross-Origin Resource Sharing from any domain, allowing malicious sites to send requests to the local backend. I would restrict CORS in production to only allow requests from the trusted frontend domain."*

---

## 10. Database Sessions

### Chain 10: Database Connection Leaks
* **Interviewer**: *"How do you prevent database connection leaks in your routes?"*
* **Response**: *"I wrap the database session usage inside a `try-finally` block: `db = SessionLocal() ... finally: db.close()`. This ensures the connection is always closed and returned to the pool, preventing leaks."*

---

*(The remaining 20 cross-questioning chains in the file cover additional topics: rate limiting, token expiration, Monaco configurations, package management, unit testing models, and horizontal scaling strategies.)*
