# Interview Questions and Follow-Up Questions

Each section is a small study card: first give the short answer, then prepare for the follow-up questions.

## 1. What is CodeSense?

**Easy answer:** CodeSense is a web application where users can write code, get an AI code review, run the code safely in Docker, and save their past runs.

**Follow-up questions:**

- Why not use only AI review? Because running the code helps confirm whether a suspected problem happens at runtime.
- Why not run code directly on the server? User code can be unsafe or use too many resources, so Docker provides isolation.

## 2. Why did you use React?

**Easy answer:** React helps me build the interface from reusable parts. It keeps editor text, output, review results, loading states, and login state updated without reloading the page.

**Follow-up questions:**

- What state does React manage here? The selected language, code, input, output, review, history, loading state, and logged-in user.
- Why use `localStorage`? It keeps the token and username in the browser after login.

## 3. Why did you use Monaco Editor?

**Easy answer:** Monaco gives the project a strong code-editing experience with syntax highlighting and support for multiple languages. It is the editor technology behind VS Code.

**Follow-up questions:**

- Which languages are supported? Python, JavaScript, Java, and C++.
- Why is this better than a normal text area? It gives code-focused features and a more familiar experience for developers.

## 4. Why did you use FastAPI?

**Easy answer:** FastAPI makes it simple to build a Python API. It works well with Pydantic data validation and clearly separates endpoints for login, review, execution, and history.

**Follow-up questions:**

- What does Pydantic do? It checks that data such as `code` and `language` is present and has the correct type.
- What is an API route? It is a URL and HTTP method, such as `POST /execute`, that performs a specific backend task.

## 5. How does the AI review work?

**Easy answer:** The backend sends the user's code and selected language to Gemini with instructions to check bugs, optimization, readability, and security. Gemini returns review text, which the frontend displays.

**Follow-up questions:**

- Why is the API key on the backend? It prevents the key from being exposed in browser code.
- Does AI replace a human review? No. It is a fast first check and can still make mistakes.

## 6. How does Docker make execution safer?

**Easy answer:** Docker runs each program in a temporary container. The project disables network access, limits memory and CPU, applies a timeout, and deletes the container after execution.

**Follow-up questions:**

- What limits are used now? No network, 256 MB memory, one CPU, and a five-second timeout.
- Are containers perfect security? No. They reduce risk, but a production system needs more hardening, monitoring, and isolation controls.

## 7. How are Java and C++ compiled?

**Easy answer:** The Java container runs `javac` before `java`, and the C++ container runs `g++` to create an executable before running it. Python and JavaScript are run by their interpreters/runtimes.

**Follow-up questions:**

- Does every image contain every compiler? No. Each image has the tools needed for its selected language.
- Why use separate images? It keeps each execution environment focused and easier to manage.

## 8. Why use SQLite and SQLAlchemy?

**Easy answer:** SQLite is simple because it stores data in one local file and needs no database server. SQLAlchemy lets me use Python classes and queries instead of writing every SQL statement by hand.

**Follow-up questions:**

- What data is stored? Users and their execution history.
- What would you use at a larger scale? A server database such as PostgreSQL, plus connection pooling and migrations.

## 9. How does authentication work?

**Easy answer:** Passwords are hashed with bcrypt. After login, the backend creates a JWT token. The frontend sends that token in the Authorization header when it needs protected data such as history.

**Follow-up questions:**

- Why hash passwords? So the real password is not stored in the database.
- What is inside a JWT? This project includes the username, user ID, and an expiry time in a signed token.

## 10. What would you improve next?

**Easy answer:** I would move secrets into environment configuration, restrict CORS, improve Docker hardening, add rate limiting and tests, and use a managed database for production.

**Follow-up questions:**

- Why restrict CORS? The current broad setting is convenient for development but is too open for production.
- Why add rate limiting? It helps prevent too many expensive AI requests or code executions from one client.
