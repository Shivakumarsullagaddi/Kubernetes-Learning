# 📝 YAML Basics

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

## Why YAML?

In Kubernetes we **describe** what we want in a file, and Kubernetes makes it happen. These files are called **manifests**, and they are written in **YAML**.

> 💡 `.yaml` and `.yml` are the **same thing**. Both extensions work.

---

## The 3 Building Blocks

Everything in a Kubernetes manifest is built from these three things. See [`0-yaml-basics/demo.yml`](../0-yaml-basics/demo.yml):

### 1. Key : Value
```yaml
name: shivakumar
```

### 2. List (like a Python `list`)
Each item starts with a dash and a space `- `.
```yaml
courses:
  - Gen AI
  - python
  - GCP
  - docker
```

### 3. Object (like a Python `dict`)
A key that holds more `key: value` pairs, indented underneath.
```yaml
info:
  name: shivakumar
  age: 22
  jobs:                 # a list inside an object
    - teaching assistant
    - AI Engineer
```

| YAML | Python equivalent |
| :--- | :--- |
| `name: shivakumar` | `{"name": "shivakumar"}` |
| `- Gen AI` | an item in a `list` |
| Indented `key: value` block | a nested `dict` |

---

## ⚠️ Indentation Rules

YAML uses **indentation** to show structure, like Python does.

- ✅ Use **spaces** (2 per level is the convention).
- ❌ **Never use tabs.** YAML will throw an error.
- ✅ Put a space after the colon: `name: value`, not `name:value`.
- ✅ Put a space after the dash in lists: `- item`, not `-item`.

---

## 🧩 The 4 Fields in Every Kubernetes Manifest

Every Kubernetes object (Pod, Deployment, Service…) starts with the same 4 top-level keys:

```yaml
apiVersion: apps/v1     # which API version has this object
kind: Deployment        # what type of object we are creating
metadata:               # name and labels (who it is)
  name: my-app
spec:                   # the desired state (what we want)
  replicas: 3
```

| Field | Meaning | Examples |
| :--- | :--- | :--- |
| `apiVersion` | The API group/version for this kind | `v1` (Pod, Service), `apps/v1` (Deployment) |
| `kind` | The type of object | `Pod`, `Deployment`, `Service`, `Namespace` |
| `metadata` | Identity: `name`, `labels`, `namespace` | `name: nginx-deployment` |
| `spec` | The **desired state** you want Kubernetes to keep | replicas, containers, ports |

---

## 🧪 Try It Yourself

Check that the YAML is valid (if you have Python with PyYAML installed):

```bash
python -c "import yaml; print(yaml.safe_load(open('0-yaml-basics/demo.yml')))"
```

```
{'name': 'shivakumar', 'courses': ['Gen AI', 'python', 'GCP', 'docker'], 'info': {'name': 'shivakumar', 'age': 22, 'jobs': ['teaching assistant', 'AI Engineer']}}
```

For Kubernetes manifests, ask the cluster to check a file **without creating anything**:

```bash
kubectl apply --dry-run=client -f 2-pod/pod.yml
```

---

## 🧠 Remember

> **YAML = key: value + lists (`- `) + objects (indentation). Spaces only, never tabs.**
>
> Every manifest has `apiVersion`, `kind`, `metadata` and `spec`.

---

⬅️ **Previous:** [Setup](./setup.md) | ➡️ **Next:** [Namespaces](./namespaces.md)
