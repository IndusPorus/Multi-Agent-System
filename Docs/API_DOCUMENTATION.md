# CodeSense — API Endpoint Documentation

FastAPI automatically generates an interactive API documentation portal using the OpenAPI (Swagger) standard. Developers can access this interactive GUI in their browser at:
* **Swagger UI**: `http://127.0.0.1:8000/docs`
* **ReDoc UI**: `http://127.0.0.1:8000/redoc`
* **Raw JSON Spec**: `http://127.0.0.1:8000/openapi.json`

---

## 1. Authentication Endpoints

### POST /signup
* **Purpose**: Register a new user in the SQLite database.
* **Authentication**: None.
* **Request Header**: `Content-Type: application/json`
* **Request Body** (`SignupRequest`):
  ```json
  {
    "username": "coder123",
    "password": "securepassword"
  }
  ```
* **Response Body (Success)**:
  ```json
  {
    "message": "User created successfully"
  }
  ```
* **Response Body (Validation Error / Existing User)**:
  ```json
  {
    "error": "Username already exists"
  }
  ```
* **Status Codes**:
  * `200 OK` (For both successful creations and expected functional errors returned inside payload).
  * `422 Unprocessable Entity` (If input fields are missing or malformed).

---

### POST /login
* **Purpose**: Authenticate user and issue a JSON Web Token (JWT).
* **Authentication**: None.
* **Request Header**: `Content-Type: application/json`
* **Request Body** (`LoginRequest`):
  ```json
  {
    "username": "coder123",
    "password": "securepassword"
  }
  ```
* **Response Body (Success)**:
  ```json
  {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer"
  }
  ```
* **Response Body (Error)**:
  ```json
  {
    "error": "Invalid username or password"
  }
  ```
* **Status Codes**:
  * `200 OK` (Standard API return code).
  * `422 Unprocessable Entity` (Missing payload attributes).

---

## 2. Platform Core Endpoints

### POST /review
* **Purpose**: Request static code review comments from Gemini.
* **Authentication**: Optional Bearer Token (token is parsed if present, but route does not enforce authentication).
* **Request Header**:
  * `Content-Type: application/json`
  * `Authorization: Bearer <JWT_Token>` (Optional)
* **Request Body** (`CodeRequest`):
  ```json
  {
    "code": "def calculate_sum(a, b):\n    return a + b",
    "language": "Python",
    "stdin": ""
  }
  ```
* **Response Body (Success)**:
  ```json
  {
    "review": "### Bug Analysis\nNone found.\n\n### Optimization\nThis code runs in O(1) complexity..."
  }
  ```
* **Response Body (AI Exception)**:
  ```json
  {
    "error": "Google GenAI API Error: Quota exceeded"
  }
  ```
* **Status Codes**:
  * `200 OK` (Success or handoff of exceptions).
  * `422 Unprocessable Entity` (Incorrect fields or missing body).

---

### POST /execute
* **Purpose**: Compiles and executes a code snippet inside a sandboxed Docker container.
* **Authentication**: Optional Bearer Token. (Anonymous runs allowed; runs are logged to history only if a valid JWT is present).
* **Request Header**:
  * `Content-Type: application/json`
  * `Authorization: Bearer <JWT_Token>` (Optional)
* **Request Body** (`CodeRequest`):
  ```json
  {
    "code": "print('Run code')",
    "language": "Python",
    "stdin": "input_string"
  }
  ```
* **Response Body (Success)**:
  ```json
  {
    "output": "Run code"
  }
  ```
* **Response Body (Exception or Timeout)**:
  ```json
  {
    "error": "Code execution timed out"
  }
  ```
* **Status Codes**:
  * `200 OK` (Returns the output string payload or caught error string).
  * `422 Unprocessable Entity` (Invalid payload structure).

---

### GET /history
* **Purpose**: Fetch past runs and reviews for the authenticated user.
* **Authentication**: **Required** Bearer Token.
* **Request Header**: `Authorization: Bearer <JWT_Token>`
* **Response Body (Success)**:
  ```json
  [
    {
      "id": 1,
      "language": "Python",
      "code": "print('Run code')",
      "output": "Run code",
      "review": ""
    }
  ]
  ```
* **Response Body (Unauthorized)**:
  ```json
  {
    "error": "Unauthorized"
  }
  ```
* **Status Codes**:
  * `200 OK` (Note: The route returns a `{"error": "Unauthorized"}` payload with status code `200 OK` instead of standard REST `401 Unauthorized` if the token is invalid or missing).

---

### GET / (Home Route)
* **Purpose**: Health check endpoint.
* **Authentication**: None.
* **Response Body**:
  ```json
  {
    "message": "AI Platform Running"
  }
  ```
* **Status Codes**: `200 OK`

---

## 3. How OpenAPI and Swagger Work in FastAPI

1. **Auto-Generation**: FastAPI inspects the Python functions, path operations (e.g. `@router.post`), route parameter annotations, and Pydantic schemas (`CodeRequest`, `SignupRequest`, `LoginRequest`).
2. **OpenAPI Schema Generation**: FastAPI compiles these Python annotations into a JSON-compliant OpenAPI document, generating schemas for inputs, outputs, and status codes.
3. **Swagger Integration**: FastAPI mounts Swagger UI assets (`swagger-ui-bundle.js` and `swagger-ui.css`). When a client requests `/docs`, the browser loads this JavaScript bundle, calls `/openapi.json` from the backend, and dynamically renders the interactive API dashboard.
4. **Mock Requests**: Developers can select a route in the Swagger UI, click "Try it out", fill out input parameters defined by Pydantic schemas, and run API requests directly from their browser, observing request URLs, curl syntax, and response details.
