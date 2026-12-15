# 💻 kubectl Commands

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

Every command from these notes in one place. The general pattern is:

```
kubectl  <verb>  <resource>  [name]  [flags]
kubectl  get     pods        nginx-pod  -n nginx
```

**Jump to:** [🚀 My nginx walkthrough](#-my-nginx-walkthrough-namespace--pod--deployment) · [Docker vs kubectl](#-️-️-docker-vs-kubectl) · [Namespaces](#️-namespaces) · [Pods](#-pods) · [Deployments](#-deployments) · [Services](#-services) · [Short names](#️-short-names)

---

## 🚀 My nginx Walkthrough: Namespace → Pod → Deployment

Everything I ran, in order. Run it from the repo root.

```bash
# 1️⃣ Namespace  → docs: namespaces.md · file: 1-namespace/namespace.yml
kubectl apply -f 1-namespace/namespace.yml          # or: kubectl create ns nginx
kubectl get ns

# 2️⃣ Pod        → docs: pods.md · file: 2-pod/pod.yml
kubectl apply -f 2-pod/pod.yml                      # or: kubectl run nginx --image=nginx -n nginx
kubectl get pod -n nginx
kubectl exec -it pod/nginx-pod -n nginx -- /bin/sh  # inside: curl 127.0.0.1, then exit
kubectl describe pod/nginx-pod -n nginx             # troubleshooting: read the Events
kubectl delete -f 2-pod/pod.yml

# 3️⃣ Deployment → docs: deployments.md · file: 3-deployment/deployment.yml
kubectl apply -f 3-deployment/deployment.yml
kubectl get deployment -n nginx                     # READY 2/2
kubectl get pods -n nginx
kubectl scale deployment/nginx-deployment -n nginx --replicas=5
kubectl scale deployment/nginx-deployment -n nginx --replicas=1

# 🧹 Clean up everything at once
kubectl delete ns nginx                             # ⚠️ removes the namespace AND everything in it
```

| Step | Read | File |
| :-- | :--- | :--- |
| 1️⃣ | [🗂️ Namespaces](./namespaces.md) | [`1-namespace/namespace.yml`](../1-namespace/namespace.yml) |
| 2️⃣ | [📦 Pods](./pods.md) | [`2-pod/pod.yml`](../2-pod/pod.yml) |
| 3️⃣ | [🔁 Deployments](./deployments.md) | [`3-deployment/deployment.yml`](../3-deployment/deployment.yml) |

---

## 🐳 ➡️ ☸️ Docker vs kubectl

| Task | Docker | Kubernetes |
| :--- | :--- | :--- |
| Run something | `docker run nginx` | `kubectl run nginx --image=nginx` |
| List running things | `docker ps` | `kubectl get pods` |
| Details | `docker inspect <id>` | `kubectl describe pod <name>` |
| Logs | `docker logs <id>` | `kubectl logs <name>` |
| Shell inside | `docker exec -it <id> sh` | `kubectl exec -it <name> -- sh` |
| Delete | `docker rm -f <id>` | `kubectl delete pod <name>` |
| Run from a file | `docker compose up` | `kubectl apply -f <file.yaml>` |

---

## ☸️ Cluster

| Command | What it does |
| :--- | :--- |
| `kubectl version --client` | Show the kubectl version |
| `kubectl cluster-info` | Show the address of the API Server |
| `kubectl get nodes` | List the nodes in the cluster |
| `kubectl config current-context` | Which cluster kubectl is talking to |
| `kubectl config use-context docker-desktop` | Switch to the Docker Desktop cluster |

## 📄 Working With YAML Files

| Command | What it does |
| :--- | :--- |
| `kubectl apply -f <file.yaml>` | Create or update everything in the file |
| `kubectl apply -f <folder>/` | Apply every YAML file in a folder |
| `kubectl apply --dry-run=client -f <file.yaml>` | Check the file without creating anything |
| `kubectl delete -f <file.yaml>` | Delete everything the file created |

## 🗂️ Namespaces

| Command | What it does |
| :--- | :--- |
| `kubectl get namespaces` | List namespaces (short: `kubectl get ns`) |
| `kubectl get pods -n kube-system` | List pods in a specific namespace |
| `kubectl get pods -A` | List pods in **all** namespaces |
| `kubectl create ns <name>` | Create a namespace (imperative) |
| `kubectl apply -f 1-namespace/namespace.yml` | Create a namespace from YAML ✅ |
| `kubectl config set-context --current --namespace=<name>` | Make `<name>` the default, so you can skip `-n` |
| `kubectl delete ns <name>` | ⚠️ Delete a namespace **and everything in it** |

## 📦 Pods

| Command | What it does |
| :--- | :--- |
| `kubectl run <name> --image=<image> -n <ns>` | Create a single pod (imperative) |
| `kubectl apply -f 2-pod/pod.yml` | Create the pod from YAML ✅ |
| `kubectl get pods` | List pods |
| `kubectl get pods -o wide` | List pods + their node and IP |
| `kubectl get pods -w` | Watch pods change live (Ctrl+C to stop) |
| `kubectl describe pod/<name> -n <ns>` | Full details + **Events** (troubleshooting) |
| `kubectl logs <name>` | Show container logs |
| `kubectl logs -f <name>` | Follow logs live |
| `kubectl exec -it pod/<name> -n <ns> -- /bin/sh` | Open a shell inside the container (then `curl 127.0.0.1`) |
| `kubectl delete pod <name>` | Delete a pod |

## 🔁 Deployments

| Command | What it does |
| :--- | :--- |
| `kubectl get deployments` | List deployments (short: `kubectl get deploy`) |
| `kubectl describe deployment <name>` | Details + events |
| `kubectl edit deployment <name>` | Edit the live deployment in your editor |
| `kubectl scale deployment/<name> -n <ns> --replicas=5` | Change the number of pods |
| `kubectl set image deployment/<name> <container>=<image> -n <ns>` | Rolling update to a new image |
| `kubectl rollout status deployment/<name> -n <ns>` | Watch a rolling update |
| `kubectl rollout undo deployment/<name> -n <ns>` | Roll back to the previous version |
| `kubectl delete deployment <name>` | Delete the deployment **and its pods** |

## 🌐 Services

| Command | What it does |
| :--- | :--- |
| `kubectl get services` | List services (short: `kubectl get svc`) |
| `kubectl describe service <name>` | Details + Endpoints (the pod IPs it sends traffic to) |
| `kubectl delete service <name>` | Delete a service |

## 🔎 See Everything

| Command | What it does |
| :--- | :--- |
| `kubectl get all` | Pods, deployments, replicasets and services in the namespace |
| `kubectl get all -A` | The same, for every namespace |

---

## ✂️ Short Names

| Full | Short |
| :--- | :--- |
| `pods` | `po` |
| `deployments` | `deploy` |
| `services` | `svc` |
| `namespaces` | `ns` |
| `replicasets` | `rs` |
| `nodes` | `no` |

---

## 🧠 Remember

> **`kubectl <verb> <resource> <name> -n <namespace>`.** Don't forget `-n nginx`! `get` to list, `describe` to debug, `apply -f` to create from YAML, `delete` to remove.

---

⬅️ **Previous:** [Services](./services.md) | 🏠 **Back to start:** [Concepts (README)](../README.md)
