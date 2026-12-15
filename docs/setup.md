# ⚙️ Setting Up Kubernetes

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

## What You Need

To work with Kubernetes you need **two things**:

1. **A cluster:** somewhere Kubernetes is actually running (master + worker nodes).
2. **`kubectl`:** the command-line tool to talk to that cluster.

```
 You  ──▶  kubectl  ──▶  API Server (master)  ──▶  worker nodes
```

---

## 💻 kubectl

**`kubectl`** (say "kube-control" or "kube-cuttle") is the CLI that sends your instructions to the **API Server** on the master node.

| Docker | Kubernetes |
| :--- | :--- |
| `docker` CLI talks to the Docker daemon | `kubectl` talks to the API Server |
| `docker run` creates a **container** | `kubectl run` creates a **pod** |

Check that it's installed and connected:

```bash
kubectl version --client     # is kubectl installed?
kubectl cluster-info         # can it reach a cluster?
kubectl get nodes            # list the nodes in the cluster
kubectl config current-context   # which cluster am I talking to?
```

---

## ☸️ Ways to Get a Cluster

| Option | Where it runs | Best for |
| :--- | :--- | :--- |
| **Docker Desktop** | Your laptop (single node) | ✅ Easiest start on Windows/Mac: just tick a box |
| **minikube** | Your laptop or an EC2 VM (single node) | Learning, with extra add-ons |
| **KIND** (Kubernetes IN Docker) | Nodes run as Docker containers | Multi-node clusters on a laptop, CI pipelines |
| **kubeadm** | Your own servers / VMs | Learning how a real cluster is built by hand |
| **EKS / AKS / GKE** | AWS / Azure / Google Cloud | Production, with a control plane managed by the cloud provider |

> 💡 For these notes I use **Docker Desktop**. Its cluster context is called `docker-desktop`.

---

## 🧪 Try It Yourself: Docker Desktop

1. Open **Docker Desktop → Settings → Kubernetes**.
2. Tick **Enable Kubernetes** → **Apply & restart**. Wait until the Kubernetes status turns green.
3. Check the cluster:
   ```bash
   kubectl config use-context docker-desktop
   kubectl get nodes
   ```
   ```
   NAME             STATUS   ROLES           AGE   VERSION
   docker-desktop   Ready    control-plane   52d   v1.36.1
   ```

✅ One node that is `Ready` means your cluster works. On Docker Desktop, **one node acts as both master and worker**.

---

## 🧠 Remember

> **You need a cluster + `kubectl`.** Docker Desktop is the quickest local cluster. In production, use a managed service like EKS, AKS or GKE.

---

⬅️ **Previous:** [Architecture](./architecture.md) | ➡️ **Next:** [YAML Basics](./yaml-basics.md)
