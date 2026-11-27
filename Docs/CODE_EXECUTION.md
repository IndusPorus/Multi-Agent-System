# CodeSense — Code Sandbox Execution Service

This document provides a deep dive into the design and implementation of the **Code Execution Sandbox Engine** inside the CodeSense platform.

---

## 1. Sandbox Infrastructure Overview

* **Status**: `[IMPLEMENTED]`
* **Location**: [`backend/services/code_executor.py`](file:///c:/Users/mdwiv/OneDrive/Desktop/AI%20code%20review%20platform/backend/services/code_executor.py)
* **Mechanics**: Launches Docker containers as local subprocesses on the backend machine via Python's standard `subprocess` library.
* **Active Integration**: The FastAPI path `/execute` imports `execute_code_logic` directly from this file.

---

## 2. Sandbox Configurations

The system defines environments for four languages:

```python
LANGUAGE_CONFIG = {
    "Python": {
        "image": "python:3.11",
        "filename": "code.py",
    },
    "JavaScript": {
        "image": "node:20",
        "filename": "code.js",
    },
    "Java": {
        "image": "eclipse-temurin:21",
        "filename": "Main.java",
    },
    "C++": {
        "image": "gcc:13",
        "filename": "main.cpp",
    }
}
```

---

## 3. The Execution Lifecycle

When code execution is triggered, the executor runs the following steps:

```mermaid
stateDiagram-v2
    [*] --> ValidateLanguage
    ValidateLanguage --> CreateTempDir: Language Supported
    CreateTempDir --> WriteSourceFile: Write code to temp_dir
    WriteSourceFile --> FormatCommands: Prepare compile & execution command strings
    FormatCommands --> SpawnContainer: Run docker run as subprocess
    state SpawnContainer {
        [*] --> Executing
        Executing --> TimeoutExpired: Exceeds 5 seconds
        Executing --> NormalTermination: Completes in < 5s
    }
    TimeoutExpired --> KillContainer: subprocess.TimeoutExpired
    KillContainer --> DestroyContainer
    NormalTermination --> CaptureOutput: Read stdout / stderr
    CaptureOutput --> DestroyContainer
    DestroyContainer --> DeleteTempDir
    DeleteTempDir --> [*]
```

### Step 1: Resource Initialization
The backend generates a short, unique name for the container instance to prevent naming collisions during concurrent execution requests:
```python
container_name = f"sandbox_{uuid.uuid4().hex[:8]}"
```

### Step 2: Temporary Filesystem Layout
Using Python's context manager `tempfile.TemporaryDirectory()`, the backend creates a secure temporary folder on the host machine. The code is written into this directory using the corresponding filename (e.g. `Main.java` for Java).

### Step 3: Run Command Formulations
Each language translates code execution and stdin inputs into shell execution statements:
* **Python**: `echo "{stdin}" | python /app/code.py`
* **JavaScript**: `echo "{stdin}" | node /app/code.js`
* **Java**: `javac /app/Main.java && echo "{stdin}" | java -cp /app Main`
* **C++**: `g++ /app/main.cpp -o /app/a.out && echo "{stdin}" | /app/a.out`

### Step 4: Docker Sandbox Enforcement
The subprocess starts Docker via:
```python
docker_command = [
    "docker", "run",
    "--name", container_name,
    "--rm",                   # Automatically delete container on exit
    "--network", "none",      # Strip container of internet/intranet access
    "--memory", "256m",       # Memory limit 256MB
    "--cpus", "1",            # CPU limit (1 core max)
    "-v", f"{temp_dir}:/app", # Mount host temp dir as volume in /app
    config["image"],
    "sh", "-c", run_command
]
```

### Step 5: Subprocess Invocation & Timeout Control
```python
result = subprocess.run(
    docker_command,
    capture_output=True,
    text=True,
    timeout=5
)
```
* **Stdout/Stderr Capture**: `capture_output=True` redirects container stdout and stderr to the python process.
* **Timeout Enforcement**: If a script does not finish within `5` seconds, Python raises a `subprocess.TimeoutExpired` exception.

### Step 6: Cleanup & Exception Recovery
* **Normal Output**: `result.stdout or result.stderr` is returned as a JSON response.
* **On Timeout Exception**:
  The backend executes `docker kill <container_name>` to terminate the process and returns `{"error": "Code execution timed out"}`.
* **Final Cleanup**: The `finally` block runs:
  `docker rm -f <container_name>`
  This removes the container if it failed to delete, preventing orphaned containers from consuming resources. The `TemporaryDirectory` context manager then deletes the temp files.

---

## 4. Key Security Controls Built into the Command

1. **Isolation (`--network none`)**: Prevents code from making outbound HTTP requests, accessing local network resources, downloading malware, or performing DDoS attacks.
2. **Resource Limits (`--memory 256m`, `--cpus 1`)**: Stops memory leak scripts or CPU-heavy loops from crashing the host machine (Denial of Service).
3. **Write Protection (Temp Volume Mounting)**: The container writes to the mounted `/app` directory, isolated from the host machine's core operating system.
4. **Lifecycle Auto-deletion (`--rm` & `finally` blocks)**: Ensures no persistent disk space is wasted on finished containers.
5. **No System Privilege Handoff**: The subprocess runs with user-scoped permissions on the host.
