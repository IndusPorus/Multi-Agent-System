# CodeSense Tech Stack

## Frontend

| Technology | Simple reason it is used |
| --- | --- |
| React | Builds the interactive webpage from small reusable parts. |
| Monaco Editor | Gives users a code editor similar to the editor inside VS Code. |
| Browser `fetch` | Sends requests from the webpage to the Python backend. |
| `localStorage` | Keeps the login token and username in the browser after login. |

## Backend

| Technology | Simple reason it is used |
| --- | --- |
| Python | Main language for the backend logic. |
| FastAPI | Creates API endpoints such as login, review, execute, and history. |
| Pydantic | Checks that incoming data has the correct shape. |
| SQLAlchemy | Lets Python read and write database tables using Python models. |
| SQLite | A small local database for users and saved execution history. |

## AI and security

| Technology | Simple reason it is used |
| --- | --- |
| Google Gemini | Reviews submitted code for bugs, security, readability, and optimization. |
| bcrypt | Changes a password into a secure hash before it is stored. |
| JWT | Creates a signed login token that tells the backend who is making a request. |
| python-dotenv | Reads secret values, such as the Gemini API key, from a `.env` file. |

## Code execution

| Technology | Simple reason it is used |
| --- | --- |
| Docker | Runs user code in a temporary container, separate from the host computer. |
| Python image | Runs Python code. |
| Node image | Runs JavaScript code. |
| Java image | Compiles and runs Java code. |
| GCC image | Compiles and runs C++ code. |

## One-sentence interview answer

“I used React and Monaco for the coding interface, FastAPI and SQLite for the backend and data, Gemini for AI review, and Docker to run untrusted code in an isolated environment.”
