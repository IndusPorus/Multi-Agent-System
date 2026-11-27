# CodeSense — Frontend Deep Dive

This document details the architectural implementation, hook compositions, and data flows of the CodeSense React frontend client, located in the [`frontend/src`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/frontend/src) directory.

---

## 1. Key Component Breakdowns

### A. [`App.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/frontend/src/App.js)
The main workspace dashboard of the application. It manages the code editor, execution/review inputs/outputs, sidebar visibility, and layout actions.

#### State Definitions (`useState`):
* `loggedInUser` (String): Tracks username. Initialized from `localStorage.getItem("username") || ""`. If empty, redirects the user to the `<Auth />` landing panel.
* `sidebarOpen` (Boolean): Controls the CSS visibility class of the history panel.
* `code` (String): Contains active text inside the Monaco Editor. Defaults to a Python demo script printing numbers.
* `stdin` (String): Stores raw textual input sent to execution containers.
* `language` (String): Active language runtime configuration. Defaults to `"Python"`.
* `review` (String): The static review text returned from backend.
* `output` (String): Terminal output block stdout/stderr capture.
* `history` (Array): Collection of user session logs fetched from backend database.
* `loading` (Boolean): Disables "Review Code" buttons and triggers loading indicators during API calls.
* `executing` (Boolean): Manages loading state for container executions.
* `toast` (Object | null): Houses active toast objects: `{"message": "...", "type": "success" | "error"}`.

#### Memoized Configs (`useMemo`):
* `apiBase` (String): Returns the static endpoint `"http://127.0.0.1:8000"`. Wrapped in `useMemo` with an empty dependency array `[]` so that the string reference remains constant between component renders, preventing unnecessary recalculation.

#### Hooks NOT Used in `App.js`:
* **`useRef`**: The component does **not** use refs. Instead, it relies on Monaco's internal text changes hook to set state and mounts Monaco by simply passing a handler.
* **`AbortController`**: The fetch functions do **not** instantiate `AbortController`. This is a critical code review finding: if a user issues an execution request that takes 4 seconds, then switches languages and issues another execution request, the HTTP calls will resolve asynchronously and may overwrite state outputs in a race condition.

---

### B. [`Auth.js`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/frontend/src/Auth.js)
A modal-like login and registration panel.
* **State variables**:
  * `isLogin` (Boolean): Toggle between login screen and signup screen.
  * `username` / `password` (Strings): Captures forms inputs.
  * `message` (String): Renders success/error feedback underneath fields.
* **Lifecycle**: On click submit, it calls `POST /login` or `POST /signup`.
  * If login succeeds, it sets `token` and `username` inside `localStorage` and triggers the parent callback `onLogin(username)` to unlock the workbench.

---

## 2. Core Functional Walkthroughs

### reviewCode (Async Fetch)
* **Inputs**: Reads `code`, `language`, and `stdin` states.
* **Flow**:
  1. Checks if code string is empty; fires toast warning if true.
  2. Dispatches `setLoading(true)`.
  3. Sends `POST /review` with JSON payload and header `Authorization: Bearer <token>`.
  4. Resolves payload. Checks output parameters: `data.review || data.response || data.result ...`.
  5. Updates `setReview` and triggers a success toast: `"Review generated!"`.
  6. Releases lock with `setLoading(false)`.

### executeCode (Async Fetch)
* **Inputs**: Reads `code`, `language`, and `stdin` states.
* **Flow**:
  1. Checks if code is empty; fires toast warning if true.
  2. Dispatches `setExecuting(true)`.
  3. Sends `POST /execute` with payload and headers.
  4. Resolves payload. Sets output display: `setOutput(data.output || data.error)`.
  5. Syncs the history sidebar to display the new run by calling `fetchHistory()`.
  6. Releases lock with `setExecuting(false)`.

---

## 3. UI and Monaco Editor Configurations

```javascript
<Editor
  height="70vh"
  defaultLanguage="python"
  language={
    language === "Python" ? "python" :
    language === "JavaScript" ? "javascript" :
    language === "Java" ? "java" : "cpp"
  }
  theme="vs-dark"
  value={code}
  onChange={(value) => setCode(value || "")}
  onMount={(editor) => { editor.focus(); }}
  options={{
    fontSize: 14,
    minimap: { enabled: false },
    automaticLayout: true,
    scrollBeyondLastLine: false,
    wordWrap: "on",
    tabSize: 2,
    fontFamily: "Fira Code, monospace",
    cursorBlinking: "smooth",
    cursorStyle: "line",
    cursorWidth: 3,
    smoothScrolling: true,
  }}
/>
```
* **Language Swapping**: When the user selects a different runtime language from the select dropdown (lines 548–571), the dropdown state updates `setLanguage`, which changes the `language` prop passed to Monaco, refreshing Monaco's syntax highlighting engine.
* **Auto Layout**: `automaticLayout: true` enables Monaco to query parent div container boundaries and auto-resize if the user resizes their browser.

---

## 4. Key Limitations & Interview Warnings

### 1. The Markdown Rendering Illusion
* **Problem**: The UI labels the AI review section header as `◈ ai-review.md`. In typical markdown screens, lists and tables format visually. However, in `App.js:700`, the review is rendered inside a raw preformatted text box:
  ```javascript
  <pre className="output-box">
    {review}
  </pre>
  ```
  This means markdown is **not** rendered visually; it is displayed as raw text (e.g. showing raw `### Bug Analysis` and asterisks).
* **Interviewer Answer**:
  > *"Currently, reviews are rendered inside a `<pre>` block to prevent raw HTML execution and keep the UI lightweight. To render markdown visually, I would use the `react-markdown` package alongside `dompurify` to parse and sanitize the HTML representation, preventing cross-site scripting (XSS) injection vectors."*

### 2. Missing Key Handlers
* **Problem**: There are no key listener binds like `Ctrl+Enter` to submit runs, and no custom Tab overrides inside the React layer since the Monaco Editor handles editor keystrokes internally.
