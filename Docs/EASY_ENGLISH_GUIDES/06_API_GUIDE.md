# CodeSense API Guide

The backend normally runs at `http://127.0.0.1:8000`.

## `POST /signup`

Creates a new user account.

```json
{
  "username": "alex",
  "password": "my-password"
}
```

Success response:

```json
{
  "message": "User created successfully"
}
```

## `POST /login`

Checks the username and password, then returns a JWT token.

```json
{
  "username": "alex",
  "password": "my-password"
}
```

Success response:

```json
{
  "access_token": "<JWT token>",
  "token_type": "bearer"
}
```

## `POST /review`

Asks Gemini to review code. Login is not required by this route.

```json
{
  "code": "print('Hello')",
  "language": "Python",
  "stdin": ""
}
```

Response:

```json
{
  "review": "AI review text appears here"
}
```

## `POST /execute`

Runs code in Docker. A JWT is optional: the code runs without one, but history is saved only for an authenticated user.

Request body:

```json
{
  "code": "print(input())",
  "language": "Python",
  "stdin": "Hello"
}
```

Optional request header:

```text
Authorization: Bearer <JWT token>
```

Typical response:

```json
{
  "output": "Hello\n"
}
```

## `GET /history`

Returns the logged-in user's saved executions.

Required header:

```text
Authorization: Bearer <JWT token>
```

Each item includes an ID, language, code, output, and review field. When the token is missing or invalid, the route returns an unauthorized error object.

## `GET /`

Returns a small health-style message showing that the backend is running.
