# ☸️ Kubernetes Notes

> **Navigation:** [📖 Concepts (README)](./README.md) | [🏗️ Architecture](./docs/architecture.md) | [⚙️ Setup](./docs/setup.md) | [📝 YAML Basics](./docs/yaml-basics.md) | [🗂️ Namespaces](./docs/namespaces.md) | [📦 Pods](./docs/pods.md) | [🔁 Deployments](./docs/deployments.md) | [🌐 Services](./docs/services.md) | [💻 kubectl Commands](./docs/commands.md)

---

My notes for learning **Kubernetes (K8s)** from the ground up. They continue from my [Docker notes](https://github.com/Shivakumarsullagaddi/Docker-Learning). Docker runs **one container**; Kubernetes manages **hundreds of them** for you.

**The whole journey in one picture:** we put our app in a **container**, wrap it in a **pod**, let a **deployment** keep enough pods running, and expose them to the **user** through a **service**.

<img width="900" alt="Container to Pods to Deployment to Service to User" src="./pics/10-k8s-object-flow.png" />

---

## 📚 Table of Contents

| # | Topic | What you'll learn |
| :-- | :--- | :--- |
| 1 | [📖 Concepts](#1-how-was-kubernetes-born) (this page) | Why Kubernetes exists and the problem it solves |
| 2 | [🏗️ Architecture](./docs/architecture.md) | Master node vs worker nodes, and what each part does |
| 3 | [⚙️ Setup](./docs/setup.md) | `kubectl` and the different ways to run a cluster |
| 4 | [📝 YAML Basics](./docs/yaml-basics.md) | The file format every Kubernetes manifest uses |
| 5 | [🗂️ Namespaces](./docs/namespaces.md) | Isolating resources: we create the `nginx` namespace first |
| 6 | [📦 Pods](./docs/pods.md) | The smallest unit: `kubectl run`, `pod.yml`, `exec` and `describe` |
| 7 | [🔁 Deployments](./docs/deployments.md) | Replicas, auto-healing, scaling and rolling updates |
| 8 | [🌐 Services](./docs/services.md) | Exposing pods to users with a load balancer *(hands-on coming next)* |
| 9 | [💻 kubectl Commands](./docs/commands.md) | Every command in one place + my full nginx walkthrough |

### 🧪 Hands-on Path

Each folder holds the manifest for one page. Do them **in order**; everything lives in the `nginx` namespace.

| Step | Folder / file | Read | What it creates |
| :-- | :--- | :--- | :--- |
| 0 | [`0-yaml-basics/demo.yml`](./0-yaml-basics/demo.yml) | [📝 YAML Basics](./docs/yaml-basics.md) | Nothing; YAML syntax practice |
| 1 | [`1-namespace/namespace.yml`](./1-namespace/namespace.yml) | [🗂️ Namespaces](./docs/namespaces.md) | The `nginx` namespace |
| 2 | [`2-pod/pod.yml`](./2-pod/pod.yml) | [📦 Pods](./docs/pods.md) | One pod: `nginx-pod` |
| 3 | [`3-deployment/deployment.yml`](./3-deployment/deployment.yml) | [🔁 Deployments](./docs/deployments.md) | `nginx-deployment` with 2 replicas |
| 4 | `4-service/` *(not created yet)* | [🌐 Services](./docs/services.md) | A LoadBalancer in front of the deployment |

👉 Want just the commands? See [🚀 My nginx Walkthrough](./docs/commands.md#-my-nginx-walkthrough-namespace--pod--deployment).

---

## 1. How Was Kubernetes Born?

Google runs a huge number of applications, and at that scale **containers crash all the time**. Restarting them by hand was impossible, so Google built an internal system called **Borg**. Borg ran containers across thousands of machines and **auto-healed** them: when one crashed, it started a new one.

Using what they learned from Borg, Google engineers built **Kubernetes** and released it as **open source in 2014**. Today the **CNCF** (Cloud Native Computing Foundation) maintains it.

| Fact | Detail |
| :--- | :--- |
| **Inspired by** | Google's internal system **Borg** |
| **Name** | Greek for **"helmsman"**, the person who steers a ship ⛵ (that's why the logo is a ship's wheel) |
| **K8s** | **K** + 8 letters (`ubernete`) + **s** |
| **Open sourced** | 2014 by Google, now maintained by the CNCF |

---

## 2. Why Do We Need Kubernetes?

Let's follow one app as it grows, step by step.

### Step 1: One container, too many requests 💥
Our app runs in **one Docker container** on one server. When heavy traffic arrives, that single container is overloaded and **crashes**.

<img width="400" alt="Single container crashing under heavy requests" src="./pics/01-single-container-crash.png" />

### Step 2: Add more containers (horizontal scaling)
The fix is to run **more copies** of the same container on more servers. This is called **horizontal scaling**: we add more machines instead of making one machine bigger.

<img width="800" alt="Horizontal scaling with many containers" src="./pics/02-horizontal-scaling.png" />

### Step 3: Someone must route the traffic → Load Balancer
Now we have many containers, but who decides which container gets each request? We add a **load balancer** that spreads the traffic across all of them.

<img width="800" alt="Load balancer in front of containers" src="./pics/03-load-balancer.png" />

### Step 4: The app keeps growing 📈
More users → more containers → more load balancers. Look at this:

<img width="700" alt="Many load balancers and containers" src="./pics/04-too-many-containers.png" />

For **every single container** someone now has to:

- ▶️ **Run** it
- 🔁 **Restart** it if it crashes
- ➕ **Add** new ones when traffic goes up
- ➖ **Delete** unused ones when traffic goes down (so we don't waste resources and money)

This is called **container orchestration**, and doing it by hand doesn't scale.

---

## 3. The Solution

| | Option 1: Hire an engineer 👷 | Option 2: Kubernetes ☸️ |
| :--- | :--- | :--- |
| **Who does the work?** | A person watches the containers | Software watches the containers |
| **Cost** | Salary every month | Free and open source |
| **Speed** | Minutes to react (if awake 😴) | Seconds, 24/7 |
| **Mistakes** | Human errors | Same rules every time |

Kubernetes is the **automatic orchestrator**. You tell it what you want (*"keep 3 copies of my app running"*) and it keeps checking and fixing the cluster until that is true.

---

## 4. The Big Picture

<img width="700" alt="Master node controlling worker nodes" src="./pics/05-master-and-worker-nodes.png" />

| Term | What it is |
| :--- | :--- |
| **Node** | One server (physical or virtual machine). |
| **Worker Node** | A server that **runs your containers**. It has: hardware, OS, container runtime, **kubelet**, **kube-proxy**. |
| **Master Node** (Control Plane) | The "brain" that **manages** the worker nodes. It has: **API Server**, **Scheduler**, **Controller Manager**, **etcd**. |
| **Cluster** | A group of nodes working together (1 node = a server, many nodes = a cluster). |
| **Pod** | The smallest unit in K8s. It wraps one (usually) or more containers. |
| **kubectl** | The command-line tool we use to talk to the master node. |

> 💡 In Docker, the container is the smallest unit. In Kubernetes, the **pod** is the smallest unit, and the container lives **inside** the pod.

👉 The [Architecture](./docs/architecture.md) page explains each of these parts.

---

## 🗂️ Repository Structure

```
Kubernetes-Learning/
├── README.md               # 📖 Concepts (you are here)
├── docs/                   # 📚 One page per topic
│   ├── architecture.md
│   ├── setup.md
│   ├── yaml-basics.md
│   ├── namespaces.md
│   ├── pods.md
│   ├── deployments.md
│   ├── services.md
│   └── commands.md
├── 0-yaml-basics/          # 📝 demo.yml - YAML syntax practice
├── 1-namespace/            # 🗂️ namespace.yml - the "nginx" namespace
├── 2-pod/                  # 📦 pod.yml - a single nginx pod in the "nginx" namespace
├── 3-deployment/           # 🔁 deployment.yml - 2 nginx replicas with auto-healing + scaling
└── pics/                   # 🖼️ Diagrams used in the notes
```

---

## ✅ Prerequisites

- Basic Docker knowledge (images, containers). See my [Docker notes](https://github.com/Shivakumarsullagaddi/Docker-Learning).
- A local cluster. I use **Docker Desktop with Kubernetes enabled** (see [Setup](./docs/setup.md)).
- `kubectl` installed.

---

## 🙏 Credits

- Hand-drawn scaling diagrams and the YAML screenshots come from **NetworkChuck's** Kubernetes video on YouTube.
- The architecture diagram (`08-k8s-architecture.png`) comes from a course I followed.
- `09-k8s-architecture-mine.png` and `10-k8s-object-flow.png` are my own diagrams.

---

👉 **Next:** Learn how the pieces fit together in [🏗️ Architecture](./docs/architecture.md).
