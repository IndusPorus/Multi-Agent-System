# CodeSense — Concurrency & Async I/O

This document evaluates how CodeSense handles concurrent requests, analyzing the asynchronous web server layer and the synchronous service boundaries.

---

## 1. How FastAPI and Uvicorn Handle Concurrency

FastAPI is built on top of Starlette and utilizes **ASGI (Asynchronous Server Gateway Interface)**, served by Uvicorn.

```
       [ Client Request 1 ] ──┐
       [ Client Request 2 ] ──┼──► [ Uvicorn Event Loop ] ──► [ Async Event Handlers ]
       [ Client Request 3 ] ──┘
```

* **Async Event Loop**: If a function is defined with `async def`, FastAPI runs it directly on the single-threaded event loop. If the function performs a non-blocking I/O operation (e.g. using `await client.get(...)`), the thread pauses execution of that function and handles other incoming requests while waiting for the I/O to resolve.
* **Standard `def` Handlers**: If a route is defined with standard `def` (without `async`), FastAPI runs it inside an external **thread pool** (managed by `anyio`). This prevents blocking operations within the function from freezing the main event loop.

---

## 2. Blocking I/O Bottlenecks in CodeSense

Let's look at the implementation of the route endpoints in CodeSense:

### A. Code Execution Route (`routes/execute_routes.py`)
```python
@router.post("/execute")
def execute_code(request: CodeRequest, current_user = Depends(get_current_user)):
    result = execute_code_logic(request.code, request.language, request.stdin)
    # ...
```
* **Thread Pool Execution**: Because this is defined as a standard `def` route, FastAPI assigns the request to a thread from the thread pool.
* **Blocking Subprocess**: The route calls `execute_code_logic`, which triggers:
  ```python
  result = subprocess.run(docker_command, capture_output=True, text=True, timeout=5)
  ```
  `subprocess.run` is a **synchronous, blocking call**. The assigned thread is completely blocked for up to 5 seconds while the container compiles and executes the code.

### B. Unused Piston Service (`services/execution_service.py`)
```python
def execute_code_logic(code: str, language: str):
    # ...
    response = requests.post(PISTON_URL, json=payload, timeout=15)
```
* **Blocking Network Calls**: The unused Piston integration uses Python's standard `requests` library. `requests.post()` is a synchronous, blocking network call that blocks the thread while waiting for the remote API to respond.

---

## 3. What Happens Under Load? (100 Simultaneous Executions)

1. **Thread Pool Exhaustion**: By default, FastAPI's thread pool has a limit (often 40 threads, depending on system configuration). If 100 users click "Run Code" at the same time, the first 40 requests will consume all available threads.
2. **Request Queuing**: The remaining 60 requests are queued, waiting for a thread to become free.
3. **Cascading Latencies**: Since each execution takes up to 5 seconds, subsequent requests will experience high latency or time out, making the application unresponsive.

---

## 4. How to Transition to Non-Blocking Execution

To scale code execution, we must remove blocking operations from the API threads:

### Option A: Asynchronous Subprocesses (`asyncio`)
Instead of `subprocess.run`, use Python's built-in `asyncio.create_subprocess_exec` to run the Docker command asynchronously, defining the route with `async def`:
```python
import asyncio

async def execute_code_logic_async(docker_command):
    process = await asyncio.create_subprocess_exec(
        *docker_command,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    try:
        stdout, stderr = await asyncio.wait_for(process.communicate(), timeout=5.0)
        return {"output": stdout.decode()}
    except asyncio.TimeoutError:
        process.kill()
        return {"error": "Timeout"}
```
This lets the single-threaded event loop manage hundreds of concurrent executions without blocking threads.

### Option B: Async HTTP Library (`httpx`)
If you decide to use the external Piston/Judge0 execution service, swap the blocking `requests` library for `httpx`:
```python
import httpx

async def execute_code_logic_api(code, language):
    async with httpx.AsyncClient() as client:
        response = await client.post(PISTON_URL, json=payload, timeout=15.0)
        data = response.json()
        # ...
```
Using `async def` and `await client.post` keeps the FastAPI server responsive while waiting for the external API response.
