# CodeSense — AI Provider Integration

This document covers the AI review engine integration in CodeSense, which uses the Google Gemini API to analyze user code blocks statically.

---

## 1. Provider and Model Configuration

* **Status**: `[IMPLEMENTED]`
* **SDK**: `google-genai` Python library.
* **API Version**: Google GenAI SDK (Interactions API v2).
* **Target Model**: `gemini-2.5-flash-lite` (Line 32 in `services/ai_service.py`).
* **Environment Variables**: `GEMINI_API_KEY` (Loaded via `dotenv` in `services/ai_service.py:8`).

### Code Reference ([`services/ai_service.py`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/backend/services/ai_service.py))
```python
from google import genai
from dotenv import load_dotenv
import os

load_dotenv()

client = genai.Client(
    api_key=os.getenv("GEMINI_API_KEY")
)

def review_code_logic(code: str, language: str):
    prompt = f"""
    You are an expert software engineer.

    Review this {language} code.

    Analyze:
    - Bugs
    - Optimization
    - Readability
    - Security

    Code:
    {code}
    """
    try:
        response = client.models.generate_content(
            model="gemini-2.5-flash-lite",
            contents=prompt
        )
        return {
            "review": response.text
        }
    except Exception as e:
        return {
            "error": str(e)
        }
```

---

## 2. Prompt Engineering Structure
The system prompt asks Gemini to evaluate the code across four key domains:
1. **Bugs**: Logic errors, structural edge cases, loop overflows, unhandled null values, or syntax syntax issues.
2. **Optimization**: O-notation algorithmic efficiency, memory leaks, resource leaks, or unnecessary CPU operations.
3. **Readability**: Naming conventions, structural nesting issues, document comments, and self-documenting code style.
4. **Security**: Hardcoded secrets, buffer overflow risks, command injection vectors, or SSRF risks.

---

## 3. Crucial Architecture Choice: The Backend Proxy
A common mistake in beginner full-stack setups is invoking the Gemini API directly from React:

```
[INSECURE FRONTEND DIRECT PATTERN]
React Frontend (Contains GEMINI_API_KEY)  --->  Google API Gateway (Insecure)
```

### Why code review API calls must pass through FastAPI:
```
[SECURE BACKEND PROXY PATTERN]
React Frontend  --->  FastAPI Server (Holds GEMINI_API_KEY in environment)  --->  Google API Gateway
```
* **Credential Protection**: If the key is placed in React code, it is compiled into Javascript. Anyone opening the browser console can extract the key, using your API quota and charging your card.
* **Strict Parameter Controls**: By proxying through FastAPI, the server enforces parameter configurations (e.g. limiting models to `gemini-2.5-flash-lite` and restricting user-controlled parameters).
* **Rate Limiting & Logging**: FastAPI can record call statistics, log errors, and prevent spam, which is impossible if client machines talk to the API provider directly.

---

## 4. API Error Handling: 404 Not Found vs. 429 Quota Exceeded

FastAPI routes catch any exception raised by the SDK:
```python
except Exception as e:
    return {"error": str(e)}
```

In technical interviews, you must distinguish between two common API error codes:

### A. 404 Model Not Found (`NOT_FOUND`)
* **Cause**: Occurs when trying to call an invalid, deprecated, or restricted model name.
* **Mismatches**: If you pass a model name that doesn't exist (e.g. `"gemini-3.0-ultra"`), or if a model has been sunset, the provider API returns a `404 NOT_FOUND` error.
* **Resolution**: Change the model argument in your `generate_content` call to a supported, active model name (like `"gemini-2.5-flash-lite"`).

### B. 429 Resource Exhausted (`RESOURCE_EXHAUSTED` / `Quota Exceeded`)
* **Cause**: Occurs when calls exceed the API limits (Requests Per Minute - RPM, Requests Per Day - RPD, or Tokens Per Minute - TPM).
* **Mismatches**: Changing the model name will **not** solve this if your account has run out of tokens.
* **Resolution**:
  1. Implement exponential backoff retry algorithms in the service layer.
  2. Implement backend caching (e.g., saving identical review requests in Redis).
  3. Upgrade to a paid plan or request a rate-limit quota increase from Google.
