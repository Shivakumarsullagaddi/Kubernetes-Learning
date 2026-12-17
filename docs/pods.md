# 📦 Pods

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

**On this page:** [What is a pod?](#what-is-a-pod) · [Create one (command)](#1-imperative-kubectl-run) · [Why YAML?](#-the-struggle-why-yaml) · [Create one (YAML)](#2-declarative-a-yaml-file-) · [Go inside](#-go-inside-the-pod) · [Troubleshooting](#-troubleshooting-with-describe) · [Commands](#️-pod-commands) · [Try it](#-try-it-yourself)

**Hands-on file:** [`2-pod/pod.yml`](../2-pod/pod.yml) · **Needs:** the `nginx` namespace from [Namespaces](./namespaces.md)

---

## What Is a Pod?

A **pod** is the **smallest unit** in Kubernetes. Kubernetes never runs a container on its own; it always runs the container **inside a pod**, and the pod runs on a **worker node**.

```
 Worker Node
 └── Pod
     └── Container (your app)
```

| | Docker | Kubernetes |
| :--- | :--- | :--- |
| Smallest unit | Container | **Pod** |
| Create one | `docker run` | `kubectl run` |
| List them | `docker ps` | `kubectl get pods` |
| Go inside | `docker exec -it` | `kubectl exec -it` |
| Track it in a file | `docker-compose.yml` | a **manifest** (`pod.yml`) |

- A pod **can** have **multiple containers** (e.g. the app + a helper "sidecar" container), and they share the same network and storage.
- But typically it's **one container per pod**. ✅

---

## Two Ways to Create a Pod

### 1. Imperative: `kubectl run`
Just like `docker run` creates a container, `kubectl run` creates a pod:

```bash
kubectl run nginx --image=nginx -n nginx     # pod "nginx" in the "nginx" namespace
kubectl get pods -n nginx
```
```
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          45s
```

```bash
kubectl delete pod nginx -n nginx
```
```
pod "nginx" deleted from nginx namespace
```

> ⚠️ Forget `-n nginx` and kubectl looks in `default`: `get` says *No resources found* and `delete` says *NotFound*. See [the `-n` trap](./namespaces.md#️-the--n-trap).

### 😩 The struggle: why YAML?
With commands, **you** have to remember every flag (`--image`, `-n`, ports…) and retype them each time. Nothing records what you ran. We had the same problem in Docker, and fixed it with Docker Compose.

Kubernetes fixes it the same way: describe the pod in a **YAML file**, called a **manifest**. It can be saved in Git, reviewed and reused.

> 💡 **Everything in Kubernetes is a manifest file.**

### 2. Declarative: a YAML file ✅
[`2-pod/pod.yml`](../2-pod/pod.yml):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: nginx          # goes into the namespace from the previous page
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80     # the port nginx listens on inside the container
```

| Field | Meaning |
| :--- | :--- |
| `kind: Pod` | We are creating a single pod. |
| `metadata.name` | The pod's name: `nginx-pod`. |
| `metadata.namespace` | Put it in the `nginx` namespace (no `-n` needed on `apply`). |
| `spec.containers` | A **list** of containers. We have one, called `nginx`. |
| `image` | The Docker image to run, same as in `docker run`. |
| `containerPort` | The port the app listens on inside the container. |

```bash
cd 2-pod
kubectl apply -f pod.yml          # create it
kubectl get pod -n nginx          # check it
```
```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          10s
```

```bash
kubectl delete -f pod.yml         # delete it (reads the name + namespace from the file)
```
```
pod "nginx-pod" deleted from nginx namespace
```

---

## 🐚 Go Inside the Pod

Same idea as `docker exec -it`: open an interactive shell **inside** the container.

```bash
kubectl exec -it pod/nginx-pod -n nginx -- /bin/sh
```

| Part | Meaning |
| :--- | :--- |
| `-it` | **i**nteractive + **t**erminal, so you can type commands |
| `pod/nginx-pod` | Which pod (`<type>/<name>`) |
| `-n nginx` | Which namespace |
| `--` | Everything after this is the command to run **inside** the container |
| `/bin/sh` | Start a shell |

Inside the pod, nginx is listening on port 80, so ask it for its page:

```sh
# curl 127.0.0.1
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
# exit
```

✅ The container is running and nginx answers. (Users outside the cluster can't reach it yet. That's what a [Service](./services.md) is for.)

---

## 🩺 Troubleshooting With `describe`

When a pod won't start (stuck in `Pending`, `ImagePullBackOff`, `CrashLoopBackOff`…), `describe` is the first command to run:

```bash
kubectl describe pod/nginx-pod -n nginx
```

It shows everything about the pod. Read the **Events** section at the bottom:

```
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  10s   default-scheduler  Successfully assigned nginx/nginx-pod to docker-desktop
  Normal  Pulling    9s    kubelet            Pulling image "nginx:latest"
  Normal  Pulled     5s    kubelet            Successfully pulled image "nginx:latest"
  Normal  Created    5s    kubelet            Created container nginx
  Normal  Started    5s    kubelet            Started container nginx
```

Notice the **Scheduler** picking the node and the **Kubelet** pulling the image and starting the container, just like on the [Architecture](./architecture.md) page. If something fails, the failing step shows up here as a `Warning`.

---

## 🛠️ Pod Commands

```bash
kubectl run nginx --image=nginx -n nginx           # create a pod (imperative)
kubectl apply -f pod.yml                           # create a pod (declarative) ✅
kubectl get pods -n nginx                          # list pods
kubectl get pods -n nginx -o wide                  # + which node and IP each pod has
kubectl describe pod/nginx-pod -n nginx            # full details + events (debugging)
kubectl logs nginx-pod -n nginx                    # container logs (like docker logs)
kubectl exec -it pod/nginx-pod -n nginx -- /bin/sh # shell inside (like docker exec)
kubectl delete -f pod.yml                          # delete what the file created
kubectl delete pod nginx-pod -n nginx              # delete by name
```

---

## 🧪 Try It Yourself

```bash
# 0. The namespace must exist first
kubectl apply -f 1-namespace/namespace.yml

# 1. Create the pod
kubectl apply -f 2-pod/pod.yml

# 2. Watch it start (Ctrl+C to stop watching)
kubectl get pods -n nginx -w
```
```
NAME        READY   STATUS              RESTARTS   AGE
nginx-pod   0/1     ContainerCreating   0          2s
nginx-pod   1/1     Running             0          6s
```

```bash
# 3. Look inside
kubectl describe pod/nginx-pod -n nginx
kubectl exec -it pod/nginx-pod -n nginx -- /bin/sh    # then: curl 127.0.0.1, exit

# 4. Delete it
kubectl delete -f 2-pod/pod.yml

# 5. Is it back?
kubectl get pods -n nginx
```
```
No resources found in nginx namespace.
```

😱 **It's gone for good.** Nobody recreated it.

---

## ⚠️ The Problem With Plain Pods

A pod created on its own (with `kubectl run` or `kind: Pod`) is **not** auto-healed. If it is deleted or its node dies, **nothing brings it back**. You also can't easily run 2 or 5 copies of it.

That's what a **Deployment** is for: **deployments make the pods scalable** (and auto-heal them). 👉

---

## 🧠 Remember

> **Pod = the smallest unit in K8s, a wrapper around (usually) one container.**
>
> `kubectl run` is like `docker run`; a **manifest** (`pod.yml`) is like Docker Compose. Prefer the manifest.
>
> Plain pods are **not** recreated when they die. Use a **Deployment** for anything real.

---

⬅️ **Previous:** [Namespaces](./namespaces.md) | ➡️ **Next:** [Deployments](./deployments.md)
