# How CodeSense Works

## A. Login flow

1. The user enters a username and password in the React page.
2. React sends the details to `/signup` or `/login`.
3. The backend hashes a new password with bcrypt before saving it.
4. After a successful login, the backend returns a JWT token.
5. React saves the token in browser `localStorage`.
6. React sends the token with later requests that need the user identity.

## B. AI code-review flow

1. The user writes code and selects a language.
2. React sends `code`, `language`, and `stdin` to `POST /review`.
3. FastAPI validates the request with Pydantic.
4. The AI service reads `GEMINI_API_KEY` from the environment.
5. The backend sends a prompt and the user's code to Gemini.
6. Gemini returns review text about bugs, security, readability, and optimization.
7. React shows the review in the browser.

## C. Code-execution flow

1. The user clicks **Run Code**.
2. React sends code, language, and custom input to `POST /execute`.
3. The backend selects the matching Docker image.
4. It writes the submitted code to a temporary folder.
5. Docker mounts that folder inside a short-lived container at `/app`.
6. The container compiles code when necessary and runs it.
7. The backend sends the program output or error back to React.
8. Docker removes the temporary container.

## D. History flow

1. If the execution request has a valid JWT token, the backend knows the user.
2. It saves the code, language, and output in SQLite.
3. React calls `GET /history` after execution.
4. The sidebar shows the user's saved runs.

## Safety limits used during execution

- Network access is disabled: `--network none`.
- Memory is limited to 256 MB.
- CPU is limited to one core.
- A run has a five-second timeout.
- Every container has a unique temporary name and is removed after use.

## Simple summary

React collects input, FastAPI coordinates the work, Gemini reviews the code, Docker runs the code, and SQLite remembers the user's history.
