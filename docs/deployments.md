# 🔁 Deployments

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

**On this page:** [The problem](#the-problem) · [Deployments make pods scalable](#-deployments-make-pods-scalable) · [Replica controllers](#replica-controllers-replicaset--statefulset--deployment) · [Rolling updates](#-rolling-updates) · [The manifest](#the-deployment-manifest) · [Common mistakes](#-common-mistakes) · [Commands](#️-deployment-commands) · [Try it](#-try-it-yourself)

**Hands-on file:** [`3-deployment/deployment.yml`](../3-deployment/deployment.yml) · **Needs:** the `nginx` namespace from [Namespaces](./namespaces.md)

---

## The Problem

On the [Pods](./pods.md) page we saw that a plain pod, once deleted, **stays deleted**. But remember why we wanted Kubernetes in the first place:

- 🔁 **Restart** containers that crash
- ➕ Run **many copies** (horizontal scaling)
- 🔄 **Update** the app without downtime

---

## 📈 Deployments Make Pods Scalable

> 💡 **Key idea:** a plain pod is just **one** copy. A **Deployment makes the pods scalable**: you choose how many copies you want, and Kubernetes creates or removes pods to match.

| | Plain Pod ([`2-pod/pod.yml`](../2-pod/pod.yml)) | Deployment ([`3-deployment/deployment.yml`](../3-deployment/deployment.yml)) |
| :--- | :--- | :--- |
| How many copies? | Always **1** | `replicas: N` (we use **2**) |
| Need more? | Write and apply another pod file by hand | `kubectl scale ... --replicas=5` (one command) |
| Need fewer? | Delete pods one by one | `kubectl scale ... --replicas=1` |
| A pod dies? | Gone for good ❌ | Replaced automatically ✅ |
| New image version? | Delete and recreate it yourself | Rolling update, no downtime ✅ |

```
 kubectl scale deployment/nginx-deployment -n nginx --replicas=5

 replicas: 2   →   [pod] [pod]
 replicas: 5   →   [pod] [pod] [pod] [pod] [pod]   ← 3 new pods created
 replicas: 1   →   [pod]                           ← 4 pods removed
```

This is the **horizontal scaling** from the [Concepts page](../README.md#step-2-add-more-containers-horizontal-scaling), now done by Kubernetes instead of by hand. You try it in [Scale up and down](#-scale-up-and-down) below.

---

## Replica Controllers: ReplicaSet / StatefulSet / Deployment

Kubernetes has a few objects whose job is to **keep copies (replicas) of a pod running**. A **replica** is simply a **duplicate of the pod**.

| Object | What it does | Use it for |
| :--- | :--- | :--- |
| **ReplicaSet** | Keeps **N replicas** of a pod running. That's all. | You rarely create one yourself; a Deployment creates it for you. |
| **StatefulSet** | Like a ReplicaSet, but **numbers** the replicas (`db-0`, `db-1`, `db-2`) and gives each a stable name and its own storage, so they can be **stateful**. | Databases, Kafka, anything that stores data. |
| **Deployment** ✅ | Manages a ReplicaSet **and** does **rolling updates** when the image changes. | Stateless apps like nginx or a web API. This is the one we use. |

```
 Deployment  (replicas: 2)
 └── ReplicaSet           ← created for you; keeps the pod count right
     ├── Pod 1  (nginx)
     └── Pod 2  (nginx)
```

---

## 🔄 Rolling Updates

Say we change the image from `nginx:1.26` to `nginx:1.27`. If **every** server switched to the new image at the same moment and the new image had a problem, **all of them could go down at once**. ❌

A Deployment does a **rolling update** instead:

```
 Start:     [v1] [v1] [v1]
 Step 1:    [v2] [v1] [v1]   ← update the first one; the others keep serving users
 Step 2:    [v2] [v2] [v1]   ← first one is healthy, so move to the next
 Step 3:    [v2] [v2] [v2]   ← done, with no downtime
```

If a new pod doesn't become healthy, the rollout **stops** and the old pods keep running. You can then roll back with `kubectl rollout undo`.

---

## The Deployment Manifest

<img width="750" alt="Deployment YAML manifest" src="../pics/06-deployment-yaml.png" />

Our version is [`3-deployment/deployment.yml`](../3-deployment/deployment.yml):

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: nginx-deployment
  namespace: nginx            # same namespace as our pod
spec:
  replicas: 2                 # how many identical pods we always want
  selector:
    matchLabels:
      app: nginx              # manage pods that have this label
  template:                   # the blueprint for each pod
    metadata:
      name: nginx-dep-pod
      labels:
        app: nginx            # must match selector.matchLabels
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

| Field | Meaning |
| :--- | :--- |
| `apiVersion: apps/v1` | Deployments live in the **`apps`** API group (Pods and Namespaces are just `v1`). |
| `replicas: 2` | Keep **2 pods** (duplicates) running at all times. |
| `selector.matchLabels` | How the deployment **selects its pods**: every pod whose label `app` matches `nginx`. |
| `template` | The **pod blueprint**. Its `metadata` + `spec` look just like [`2-pod/pod.yml`](../2-pod/pod.yml). |
| `template.metadata.labels` | The label stamped on each new pod. **Must match** the selector. |
| `template.metadata.name` | Ignored for Deployments: pods are named `nginx-deployment-<id>-<random>` instead. |

> 💡 **Labels** are like name tags. The deployment (and later the [Service](./services.md)) finds pods by their **label**, not by their name.

---

## 🐞 Common Mistakes

My first draft of this file had four small mistakes, and any one of them makes `kubectl apply` fail:

| ❌ Wrong | ✅ Right | Why |
| :--- | :--- | :--- |
| `apiVersion: app/v1` | `apiVersion: apps/v1` | The API group is `apps`, with an **s**. |
| `replica: 2` | `replicas: 2` | The field name is plural. |
| `-name : nginx` | `- name: nginx` | A list item needs a **space** after the `-` (see [YAML Basics](./yaml-basics.md)). |
| `spec:` at the same level as `template:` | `spec:` **inside** `template:` | The container `spec` belongs to the **pod blueprint**, so it is indented under `template`. |

> 💡 Check a file before creating anything: `kubectl apply --dry-run=client -f deployment.yml`

---

## 🛠️ Deployment Commands

```bash
kubectl apply -f deployment.yml                                      # create or update from the file
kubectl get deployment -n nginx                                      # list deployments
kubectl get pods -n nginx -o wide                                    # its pods + which node each runs on
kubectl describe deployment/nginx-deployment -n nginx                # details + events
kubectl scale deployment/nginx-deployment -n nginx --replicas=5      # change the number of pods
kubectl edit deployment/nginx-deployment -n nginx                    # edit the live object in your editor
kubectl set image deployment/nginx-deployment nginx=nginx:1.27 -n nginx   # rolling update to a new image
kubectl rollout status deployment/nginx-deployment -n nginx          # watch the rolling update
kubectl rollout undo deployment/nginx-deployment -n nginx            # roll back to the previous version
kubectl delete -f deployment.yml                                     # delete the deployment AND its pods
```

---

## 🧪 Try It Yourself

```bash
# 0. The namespace must exist first
kubectl apply -f 1-namespace/namespace.yml

# 1. Create the deployment
cd 3-deployment
kubectl apply -f deployment.yml
```
```
deployment.apps/nginx-deployment created
```

```bash
# 2. See it and its 2 pods
kubectl get deployment -n nginx
kubectl get pods -n nginx
```
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           57s

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-6b7f6d8c9d-4xk2p   1/1     Running   0          57s
nginx-deployment-6b7f6d8c9d-9wq7m   1/1     Running   0          57s
```

> 💡 Pod names are `<deployment>-<replicaset-id>-<random>`. Yours will have different random parts.

### 🩹 Test auto-healing
```bash
# 3. Delete one pod (copy a real name from your list)
kubectl delete pod nginx-deployment-6b7f6d8c9d-4xk2p -n nginx

# 4. Look again
kubectl get pods -n nginx
```
✅ There are **still 2 pods**. One has a new name and a very young `AGE`. The deployment noticed only 1 was running and created a new one.

### 📈 Scale up and down
```bash
# 5. Scale up to 5
kubectl scale deployment/nginx-deployment -n nginx --replicas=5
kubectl get pods -n nginx           # 5 pods
```
```
deployment.apps/nginx-deployment scaled
```

```bash
# 6. Scale down to 1
kubectl scale deployment/nginx-deployment -n nginx --replicas=1
kubectl get pods -n nginx           # 1 pod; the other 4 are terminated
```
```
deployment.apps/nginx-deployment scaled
```

> ⚠️ `kubectl scale` and `kubectl edit` change the cluster but **not** your YAML file. The next `kubectl apply -f deployment.yml` puts the replica count back to 2. Changing `replicas:` in the file and re-applying it is the cleaner habit.

### 🔄 Try a rolling update (optional)
```bash
# 7. Change the image and watch the pods get replaced one by one
kubectl set image deployment/nginx-deployment nginx=nginx:1.27 -n nginx
kubectl rollout status deployment/nginx-deployment -n nginx

# 8. Changed your mind? Go back
kubectl rollout undo deployment/nginx-deployment -n nginx
```

Keep this deployment running: the next page puts a **Service** in front of it.

---

## 🧠 Remember

> **Deployments make the pods scalable.** Deployment = "keep N copies of this pod running." It auto-heals, scales and does **rolling updates** for you.
>
> ReplicaSet = just the count. StatefulSet = numbered, stateful replicas. Deployment = ReplicaSet + rolling updates.
>
> It finds its pods by **labels**, so `selector.matchLabels` must match `template.metadata.labels`.

---

⬅️ **Previous:** [Pods](./pods.md) | ➡️ **Next:** [Services](./services.md)
