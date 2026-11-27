# CodeSense — Docker Sandbox Security

Executing arbitrary code submitted by public users is one of the most hazardous operations a web backend can perform. This document covers the security vulnerabilities of code execution and how CodeSense mitigates these risks using sandboxed containers.

---

## 1. The Danger of Untrusted Code Execution

If you execute user-submitted code directly on your host machine (e.g. using Python's `exec` or spawning standard host subprocesses), a malicious user can easily compromise your system:

### A. Host System Compromise (Shell/Command Injection)
```python
import os
os.system("rm -rf /") # Attempts to delete the host filesystem
os.system("cat /etc/passwd") # Reads user hashes and files
```
* If executed directly, the python runtime runs with the privileges of the parent server, giving the user access to write, read, or delete host files.

### B. Resource Exhaustion (Denial of Service)
* **CPU Loop**:
  ```python
  while True:
      pass
  ```
  This runs in a tight loop, pinning one CPU core to 100%. If several users do this, the host CPU will throttle, causing requests to time out.
* **Memory Exhaustion (Out Of Memory Crash)**:
  ```javascript
  let data = [];
  while(true) { data.push(new Array(1000000)); }
  ```
  This continuously allocates memory, forcing the OS to trigger the Out-Of-Memory (OOM) killer, which can terminate critical server processes like the FastAPI backend or the database daemon.
* **Fork Bomb (Process Exhaustion)**:
  ```bash
  :(){ :|:& };:
  ```
  This recursively spawns processes, exhausting the host operating system's process table and preventing any new command executions.

### C. Network Hijacking
An attacker can write scripts to scan your internal network, access cloud metadata servers (e.g. `http://169.254.169.254` to steal AWS/GCP access tokens), or launch DDoS attacks using your server's network bandwidth.

---

## 2. Docker Sandbox Isolation & Its Limits

To isolate untrusted code, CodeSense executes all user code inside a temporary Docker container.

```
       [ Malicious Code ]
              │ (Mounts only `/app` inside sandbox)
              ▼
   ┌──────────────────────┐
   │   Docker Container   │  (No Network, Memory capped to 256MB, CPU capped to 1 core)
   └──────────────────────┘
              │ (Isolates via pid, net, mount namespaces)
              ▼
       [ Host Machine ] (Securely Isolated)
```

### Containers are NOT Perfect Security Boundaries
In interviews, you must show you understand that Docker containers do **not** provide complete isolation on their own:
1. **Shared Kernel**: Unlike virtual machines, containers share the host kernel. If there is a kernel vulnerability (e.g. Dirty COW or container-escape CVEs), an attacker can exploit the kernel from inside the container to gain root access on the host.
2. **Docker Daemon Access**: If the container has write access to the host's `/var/run/docker.sock` file, it can send commands to the host Docker daemon, allowing it to start new containers with root access on the host.

---

## 3. CodeSense Implemented Mitigations

To secure the sandbox, CodeSense applies these configurations in `code_executor.py`:

| Parameter | Implemented Mitigation | Threat Addressed |
| :--- | :--- | :--- |
| `--network none` | Completely strips the container of network cards. | Blocks SSRF, port scanning, data theft, and network spam. |
| `--memory 256m` | Caps container RAM to 256 megabytes. | Prevents out-of-memory host crashes. |
| `--cpus 1` | Limits the container to a single CPU core. | Prevents CPU starvation on the host machine. |
| `timeout=5` | Kills the execution process after 5 seconds. | Resolves infinite loops. |
| `--rm` & `finally` cleanup | Force-removes container logs and containers. | Prevents disk space exhaustion from orphaned containers. |

---

## 4. Future Sandbox Improvements

To reach production-grade security, the following improvements would be planned:

### A. Run as Non-Root User
* **Current**: The base docker images (`python:3.11`, `node:20`) run as `root` inside the container by default. If an attacker escapes the container namespace, they will have root access on the host.
* **Planned**: Add the `--user 1000:1000` flag to force the container process to run with non-privileged user IDs.

### B. Read-Only Root Filesystem
* **Planned**: Pass `--read-only` to make the container's root filesystem read-only. This prevents scripts from downloading files, writing temporary binaries, or modifying the environment.

### C. Process Limits (`pids-limit`)
* **Planned**: Apply `--pids-limit 64` to prevent fork bombs inside the container.

### D. Secure Container Runtime (gVisor)
* **Planned**: Configure Docker to use a secure runtime sandbox like Google's **gVisor** (using runsc). gVisor intercepts system calls from the container and runs them in user-space, preventing direct kernel exploits.
