# CodeSense — Kubernetes Future Architecture

Kubernetes (K8s) is an open-source container orchestration platform for automating deployment, scaling, and management of containerized applications.

---

## 1. Architectural Status

> [!NOTE]
> **Kubernetes is not currently implemented in this project.**
> The application is currently designed for single-node deployment, where FastAPI, SQLite, and the Docker engine run on the same physical or virtual host.

---

## 2. Future Kubernetes Production Architecture

To scale CodeSense to support millions of concurrent users, we can deploy the platform to a Kubernetes cluster:

```mermaid
graph TD
    Ingress[Kubernetes Ingress Controller / Load Balancer] --> |Route Traffic| SVC_FE[Frontend Service]
    Ingress --> |Route Traffic| SVC_BE[Backend API Service]
    
    subgraph Frontend Pods
        SVC_FE --> Pod_FE1[React Frontend Pod]
        SVC_FE --> Pod_FE2[React Frontend Pod]
    end
    
    subgraph Backend API Pods
        SVC_BE --> Pod_BE1[FastAPI Backend Pod]
        SVC_BE --> Pod_BE2[FastAPI Backend Pod]
    end
    
    subgraph Database and Caching
        Pod_BE1 & Pod_BE2 --> |Read/Write| Postgres[Managed PostgreSQL Cluster]
        Pod_BE1 & Pod_BE2 --> |Session/Cache| Redis[(Redis Cluster)]
    end
    
    subgraph Async Sandbox Execution
        Pod_BE1 & Pod_BE2 --> |Push Tasks| Redis
        WorkerSVC[Celery Worker Service] --> |Pulls Tasks| Redis
        WorkerSVC --> Worker1[Sandbox Worker Pod]
        WorkerSVC --> Worker2[Sandbox Worker Pod]
    end
    
    classDef curr fill:#cce6ff,stroke:#3399ff,stroke-width:2px;
    classDef K8s fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px;
    
    class Ingress,SVC_FE,SVC_BE,Pod_FE1,Pod_FE2,Pod_BE1,Pod_BE2,WorkerSVC,Worker1,Worker2 K8s;
    class Postgres,Redis,Docker curr;
```

---

## 3. Core Kubernetes Terms & CodeSense Applications

### A. Pod
* **Definition**: The smallest deployable unit in Kubernetes, representing a single running container or a small group of tightly coupled containers.
* **In CodeSense**: We would package the React frontend build into one Pod template and the FastAPI backend server into a separate Pod template.

### B. Deployment
* **Definition**: A controller that defines the declarative state for your Pods (e.g. running 3 replicas of the backend Pod). It automatically handles rolling updates and rollbacks.
* **In CodeSense**: A `fastapi-deployment` manifest ensures that if a backend container crashes, Kubernetes automatically recreates it on a healthy node.

### C. Service
* **Definition**: An abstract way to expose an application running on a set of Pods as a network service, providing a single IP address and load balancing traffic across the replicas.
* **In CodeSense**: The React pods communicate with the backend using the internal service DNS `http://backend-service:8000`.

### D. Node
* **Definition**: A physical or virtual machine in the cluster. Kubernetes assigns Pods to run on Nodes based on available CPU and memory resources.

### E. Cluster
* **Definition**: A set of worker machines (Nodes) controlled by a master plane that orchestrates container schedules.

---

## 4. Scaling, Load Balancing, and Self-Healing

1. **Horizontal Pod Autoscaler (HPA)**:
   * Dynamically scales the number of running backend pods based on CPU utilization or custom queue lengths in Redis. If a spike in execution requests occurs, HPA can scale the backend pods from 2 to 20 instances.
2. **Self-Healing**:
   * If a Node hosting a FastAPI pod fails, the Kubernetes Control Plane detects the node loss and schedules replica pods on other healthy nodes in the cluster.
3. **Internal Load Balancing**:
   * The backend Service uses round-robin load balancing to distribute incoming execution API requests across all running backend pods.

---

## 5. Security & Isolation in Kubernetes

When executing untrusted code in a Kubernetes environment, you must apply strict security controls:
* **Network Policies**: Block Pods in the execution namespace from calling the Kubernetes control plane or databases, isolating running user code from the rest of the cluster.
* **Node Taints & Tolerations**: Schedule execution worker Pods on dedicated, isolated virtual machines (Tainted Nodes) so that even if a container escape occurs, the attacker cannot access the master Nodes hosting your API gateway or databases.
