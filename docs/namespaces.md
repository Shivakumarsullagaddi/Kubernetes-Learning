# 🗂️ Namespaces

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

**On this page:** [Why namespaces?](#why-namespaces) · [Built-in namespaces](#the-built-in-namespaces) · [Create one (command)](#1-imperative-a-command) · [Create one (YAML)](#2-declarative-a-yaml-file-) · [The `-n` trap](#️-the--n-trap) · [Inside `kube-system`](#-looking-inside-kube-system) · [Commands](#️-namespace-commands)

**Hands-on file:** [`1-namespace/namespace.yml`](../1-namespace/namespace.yml)

---

## Why Namespaces?

Namespaces keep things **isolated**. A namespace is a **folder inside the cluster**: it groups resources (pods, deployments, services…) so they don't mix with everything else.

```
 Cluster
 ├── default        ← your stuff goes here if you don't say otherwise
 ├── kube-system    ← Kubernetes' own components
 └── nginx          ← the namespace we create for our nginx app ✅
     ├── nginx-pod
     └── nginx-deployment
```

- Two resources can have the **same name** if they are in **different namespaces**.
- Teams or environments (dev / staging / prod) can share **one cluster** and stay separated.
- Deleting a namespace deletes **everything inside it**, which makes cleanup easy.

In these notes, **every hands-on resource lives in the `nginx` namespace**, so we create it **first**, before any pod or deployment.

---

## The Built-in Namespaces

```bash
kubectl get namespaces      # or the short form:
kubectl get ns
```
```
NAME              STATUS   AGE
default           Active   52d
kube-node-lease   Active   52d
kube-public       Active   52d
kube-system       Active   52d
```

| Namespace | What lives there |
| :--- | :--- |
| `default` | Your resources, when you don't pass `-n`. |
| `kube-system` | Kubernetes' **own components** (API Server, Scheduler, etcd…). |
| `kube-public` | Data readable by everyone, rarely used. |
| `kube-node-lease` | Heartbeats that show each node is still alive. |

---

## Two Ways to Create a Namespace

### 1. Imperative: a command
```bash
kubectl create ns nginx      # create the "nginx" namespace
kubectl get ns               # it's now in the list
```

### 2. Declarative: a YAML file ✅
Commands are gone once you've typed them. A YAML file (a **manifest**) can be saved in Git and reused, just like a `docker-compose.yml` in Docker.

[`1-namespace/namespace.yml`](../1-namespace/namespace.yml):

```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: nginx
```

```bash
kubectl apply -f 1-namespace/namespace.yml
kubectl get ns
```

> 💡 **Everything in Kubernetes is a manifest file.** A namespace is the simplest one: just `kind`, `apiVersion` and a `name`. It has no `spec`.

---

## ⚠️ The `-n` Trap

Once a resource is inside the `nginx` namespace, **every command must say `-n nginx`**. Without it, kubectl looks in `default`. This happened to me after creating a pod with `kubectl run nginx --image=nginx -n nginx`:

```bash
$ kubectl get pods
No resources found in default namespace.          # ❌ looked in "default"

$ kubectl get pods -n nginx
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          45s          # ✅ there it is

$ kubectl delete pod nginx
Error from server (NotFound): pods "nginx" not found   # ❌ looked in "default" again

$ kubectl delete pod nginx -n nginx
pod "nginx" deleted from nginx namespace          # ✅

$ kubectl get pods -n nginx
No resources found in nginx namespace.
```

Two ways to avoid typing `-n nginx` all the time:

| Option | How |
| :--- | :--- |
| Put the namespace **in the YAML** | Add `namespace: nginx` under `metadata` (our [pod](../2-pod/pod.yml) and [deployment](../3-deployment/deployment.yml) files do this). `kubectl apply -f` then needs no `-n`. |
| Change kubectl's **default** namespace | `kubectl config set-context --current --namespace=nginx` (switch back with `--namespace=default`). |

> 💡 `get`, `describe`, `exec`, `logs` and `delete` **by name** still need `-n nginx`, even when the YAML has the namespace. `delete -f <file>` does not, because it reads the namespace from the file.

---

## 🔍 Looking Inside `kube-system`

`-n` works for any namespace. Look at Kubernetes' own namespace:

```bash
$ kubectl get pods -n kube-system
NAME                                     READY   STATUS    RESTARTS   AGE
coredns-589f44dc88-dgk2s                 1/1     Running   1          51d
coredns-589f44dc88-vfnvz                 1/1     Running   1          51d
etcd-docker-desktop                      1/1     Running   0          51d
kube-apiserver-docker-desktop            1/1     Running   0          51d
kube-controller-manager-docker-desktop   1/1     Running   0          51d
kube-proxy-6wlvg                         1/1     Running   1          51d
kube-scheduler-docker-desktop            1/1     Running   0          51d
storage-provisioner                      1/1     Running   1          51d
vpnkit-controller                        1/1     Running   1          51d
```

🎉 **The architecture we studied is running as pods!**

| Pod | Component from [Architecture](./architecture.md) |
| :--- | :--- |
| `kube-apiserver-…` | 🧑‍💼 **API Server** (Team Lead) |
| `kube-scheduler-…` | 🗂️ **Scheduler** (HR) |
| `kube-controller-manager-…` | 📋 **Controller Manager** (Project Manager) |
| `etcd-…` | 🗄️ **etcd** (company records) |
| `kube-proxy-…` | 🚪 **Kube-Proxy** (networking on the node) |
| `coredns-…` | 📖 **DNS** for the cluster, so pods can find services by name |
| `storage-provisioner` | 💾 Creates storage volumes (Docker Desktop add-on) |
| `vpnkit-controller` | 🌐 Connects LoadBalancer services to `localhost` (Docker Desktop add-on) |

> 💡 The **Kubelet** is not in this list. It runs directly on the node as a normal program, not as a pod, because it's the thing that starts pods.

---

## 🛠️ Namespace Commands

```bash
kubectl get ns                                # list namespaces
kubectl create ns nginx                       # create one (imperative)
kubectl apply -f 1-namespace/namespace.yml    # create one (declarative) ✅
kubectl get pods -n nginx                     # list pods in "nginx"
kubectl get all -n nginx                      # everything in "nginx"
kubectl get pods -A                           # pods in ALL namespaces
kubectl delete ns nginx                       # ⚠️ deletes the namespace AND everything in it
```

---

## 🧠 Remember

> **Namespace = an isolated folder inside the cluster.** Without `-n`, kubectl uses `default`.
>
> Create the `nginx` namespace **first**; the [pod](./pods.md) and [deployment](./deployments.md) go inside it.

---

⬅️ **Previous:** [YAML Basics](./yaml-basics.md) | ➡️ **Next:** [Pods](./pods.md)
