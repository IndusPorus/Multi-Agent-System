# CodeSense — Docker Complete Guide

This document is a comprehensive guide to Docker, explaining both basic concepts and deep architectural details for technical interviews.

---

## 1. Docker Explained Simply

Think of Docker as shipping containers:
* **The Problem**: In the shipping industry, cargo comes in all shapes and sizes. If you try to stack cars, bananas, and grand pianos directly on a boat, they will damage each other, slide around, and require unique loading systems.
* **The Solution**: Put everything inside standard shipping containers. The cargo ship does not care what is inside the container; it only cares that every container has the exact same dimensions and locking mechanism.
* **In Software**: Your application code is the cargo. The runtime (CPython, Node.js, GCC, JVM) represents the packing rules. The host operating system is the cargo ship. Docker packs your code and its dependencies into a standard container that can run on any machine without modification.

### Key Concepts:
```
  [ Dockerfile ]
        │ (Blueprint Instructions)
        ▼
   [ Docker Image ]
        │ (Read-Only Template / Class)
        ▼
 [ Docker Container ]
          (Running Instance / Object)
```

---

## 2. Deep Technical Breakdown

### A. Docker Engine Architecture
Docker uses a client-server architecture:
1. **Docker Client (`docker`)**: The CLI tool used to run commands (e.g. `docker run`).
2. **Docker Daemon (`dockerd`)**: A background service running on the host machine that listens for Docker API requests and manages Docker objects (Images, Containers, Networks, Volumes).
3. **Containerd & runc**: Lower-level runtimes that interface with the Linux kernel to spin up containers using namespaces and control groups.

### B. Linux Kernel Isolation (How Docker Actually Works)
Unlike Virtual Machines, Docker does not virtualize hardware. It runs directly on the host kernel using two Linux kernel features:
* **Namespaces (Isolation)**:
  * **pid**: Isolates process IDs (processes inside the container cannot see host processes).
  * **net**: Isolates network interfaces (network adapters are container-scoped).
  * **mnt**: Isolates filesystem mount points (container has its own root directory structure).
  * **ipc**: Isolates Inter-Process Communication resources.
  * **uts**: Isolates hostname and domain name.
* **Control Groups / cgroups (Resource Management)**:
  * Restricts how much CPU, memory, network bandwidth, or disk I/O a container can consume.
  * *CodeSense implementation*: Spawns containers with `--memory 256m` and `--cpus 1` to limit resource usage.

---

## 3. Core Docker Glossary

### A. Docker Image
* **What it is**: A read-only template containing the application code, runtimes, system libraries, environment variables, and configuration files needed to run the app.
* **Layers**: Images are composed of read-only layers stacked on top of each other. If you make a change, only the modified layer is rebuilt, using copy-on-write mechanisms to save disk space.

### B. Docker Container
* **What it is**: A runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker CLI or API.
* **Writable Layer**: When a container is started, Docker adds a thin read-write layer on top of the read-only image layers. Any file modifications are stored here and destroyed when the container is removed.

### C. Dockerfile
* **What it is**: A text file containing instructions to assemble a Docker image.
* **Common Directives**: `FROM` (base image), `RUN` (install libraries), `COPY` (add files), `WORKDIR` (set folder directory), `CMD` (default runtime entry command).

### D. Volumes
* **What it is**: A mechanism to persist data outside the container's lifecycle.
* **Usage in CodeSense**: The application mounts the host machine's temporary directory to `/app` inside the container using the `-v` flag. This lets the container read and compile the source file written by the host backend.

### E. Networks
* **What it is**: Docker's virtual network interface that allows containers to communicate with each other or the internet.
* **Usage in CodeSense**: Configures `--network none`. This disables the container's virtual network interface, blocking all network access for the running code.

---

## 4. Container Lifecycle States

```
        Create
   ┌──────────────┐
   │              │
   ▼              │
[ Created ] ────► [ Running ] ───► [ Stopped ] ───► [ Destroyed ]
                    ▲                 │
                    └─────────────────┘
                          Start
```
1. **Created**: Container is initialized from the image, but not started yet.
2. **Running**: Process namespace is running inside the container.
3. **Paused**: CPU shares are suspended using cgroup freezes.
4. **Stopped**: Main process is terminated (`SIGTERM`, then `SIGKILL` if it doesn't respond). Writable storage layer still exists on disk.
5. **Destroyed**: Container metadata and writable storage layer are deleted.
