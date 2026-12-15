# 🏗️ Kubernetes Architecture

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

## The Two Types of Nodes

A Kubernetes **cluster** is a group of servers (**nodes**). Each node has one of two roles:

| Node | Role | Components |
| :--- | :--- | :--- |
| 🧠 **Master Node** (Control Plane) | **Manages** the cluster and decides what runs where | API Server, Scheduler, Controller Manager, etcd |
| 💪 **Worker Node** | **Runs** your containers (inside pods) | Kubelet, Kube-Proxy, Container Runtime, OS, Hardware |

> 💡 **1 Node = 1 Server. Many Nodes = a Cluster.**

<img width="800" alt="Kubernetes architecture: master and worker nodes" src="../pics/08-k8s-architecture.png" />

---

## 🏢 The Company Analogy

Think of the cluster as a **company** and the nodes as its **employees**:

| Component | Where | Company role | What it actually does |
| :--- | :--- | :--- | :--- |
| **kubectl** | Your laptop | 👔 **CEO** | Gives instructions from outside. Every command goes to the API Server. |
| **API Server** | Master | 🧑‍💼 **Team Lead** | The **front door** of the cluster. Every request goes through it, and it is the only part that talks to etcd. |
| **Scheduler** | Master | 🗂️ **HR** | Decides **which worker node** a new pod should run on (based on free CPU and memory). |
| **Controller Manager** | Master | 📋 **Project Manager** | Keeps checking that the **actual state matches the desired state** (e.g. "3 pods wanted, only 2 running → create 1 more"). |
| **etcd** | Master | 🗄️ **Company records** | A **key-value database** that stores the whole cluster state: which pods exist, when they were created or deleted, and more. |
| **Kubelet** | Worker | 👷 **Node manager** | The agent on each worker node. It takes orders from the API Server and makes sure the pod's containers are running. |
| **Kube-Proxy** (Service Proxy) | Worker | 🚪 **Receptionist** | Handles networking on the node, so that users inside and outside the cluster can reach the pods. |
| **Container Runtime** | Worker | 🔧 **The tools** | Actually runs the containers (e.g. containerd). |

---

## 🖊️ My Architecture Diagram

<img width="900" alt="My Kubernetes architecture diagram" src="../pics/09-k8s-architecture-mine.png" />

> ✏️ **Note:** In this diagram the box labelled **"Api Gateway"** is the **API Server** (`kube-apiserver`).

- 🔴 **Red line:** `kubectl` → API Server (how **we** give instructions)
- ⚪ **White lines:** API Server ↔ Scheduler / etcd / Controller Manager / Kubelet / Kube-Proxy (how the **cluster** talks to itself)
- 🟡 **Yellow line:** User → Kube-Proxy → Pods (how **users** reach the app)

---

## 🔄 What Happens When You Run `kubectl apply`?

Here is what happens when you ask for a deployment with 3 pods:

1. **kubectl** sends the YAML to the **API Server**.
2. The **API Server** checks the request and saves it in **etcd**: *"we want 3 nginx pods"*.
3. The **Controller Manager** sees 0 pods running but 3 wanted, so it creates 3 pod objects.
4. The **Scheduler** sees pods with no node yet and picks a **worker node** for each one.
5. The **Kubelet** on each chosen node sees its new pod and tells the **container runtime** to start the container.
6. **Kube-Proxy** sets up networking so a **Service** can send traffic to these pods.
7. If a pod crashes later, the **Controller Manager** notices (2 running, 3 wanted) and a new pod is created. This is **auto-healing**. 🩹

---

## 🐳 Docker vs containerd

Older diagrams (like the ones above) show **Docker** on every worker node. Since **Kubernetes v1.24**, Kubernetes talks to the container runtime directly, usually **containerd** (the runtime that Docker itself uses under the hood).

> 💡 Your Docker images still work exactly the same. Kubernetes can run any standard container image.

---

## 🧠 Remember

> **The master node decides, the worker nodes do the work.**
>
> API Server = front door · Scheduler = picks the node · Controller Manager = keeps desired state · etcd = memory · Kubelet = runs pods on the node · Kube-Proxy = networking.

---

⬅️ **Previous:** [Concepts (README)](../README.md) | ➡️ **Next:** [Setup](./setup.md)
