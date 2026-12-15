# 🌐 Services

> **Navigation:** [📖 Concepts (README)](../README.md) | [🏗️ Architecture](./architecture.md) | [⚙️ Setup](./setup.md) | [📝 YAML Basics](./yaml-basics.md) | [🗂️ Namespaces](./namespaces.md) | [📦 Pods](./pods.md) | [🔁 Deployments](./deployments.md) | [🌐 Services](./services.md) | [💻 kubectl Commands](./commands.md)

---

## The Problem

Our [Deployment](./deployments.md) runs 3 nginx pods. But:

- 🤷 Each pod has its **own IP**, and that IP **changes** every time a pod is recreated.
- 🔒 Those IPs only work **inside** the cluster. Users can't reach them.
- ⚖️ With 3 pods, **who decides** which pod gets each request?

Remember **Step 3** from the [README](../README.md#step-3-someone-must-route-the-traffic--load-balancer): we needed a **load balancer** in front of our containers.

---

## The Solution: A Service

A **Service** gives a group of pods **one stable address** and **spreads traffic** across them.

```
                 ┌──▶ Pod 1 (app: nginx)
 User ──▶ Service ├──▶ Pod 2 (app: nginx)
                 └──▶ Pod 3 (app: nginx)
```

It finds its pods by **label** (`selector`), just like the Deployment does. Pods can come and go; the Service always knows the current ones.

---

## The Service Manifest

<img width="650" alt="Service YAML manifest with LoadBalancer type" src="../pics/07-service-yaml.png" />

Our version will go in `4-service/service.yml` (📝 not created yet: this is the next folder to build). It sits in the same `nginx` namespace as the [deployment](../3-deployment/deployment.yml):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: nginx
  labels:
    app: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx            # send traffic to pods with this label
  ports:
    - name: http
      protocol: TCP
      port: 8080          # the port users connect to
      targetPort: 80      # the port the container listens on
```

| Field | Meaning |
| :--- | :--- |
| `type: LoadBalancer` | Expose the pods **outside** the cluster with a load balancer. |
| `selector: app: nginx` | Send traffic to **every pod with this label** (our deployment's pods). |
| `port` | The port the **Service** listens on (what users hit). |
| `targetPort` | The port **inside the container** that traffic goes to. |

> 💡 **`port` vs `targetPort`:** a user calls `localhost:8080` → the Service forwards to a pod on port `80`. In the screenshot both are `80`. We use `8080` so it's clear which is which (and so it doesn't clash with anything already using port 80 on your laptop).

> ✏️ The `annotations` line in the screenshot (`linode-loadbalancer-throttle`) is a setting for the **Linode** cloud only. We don't need it locally.

---

## 🧭 Service Types

| Type | Reachable from | Use it for |
| :--- | :--- | :--- |
| **ClusterIP** (default) | Inside the cluster only | Pods talking to each other (e.g. app → database) |
| **NodePort** | `<NodeIP>:<30000-32767>` | Quick testing, simple setups |
| **LoadBalancer** | An external IP / hostname | Exposing an app to users. In the cloud (EKS/AKS/GKE) this creates a real cloud load balancer. On Docker Desktop it's `localhost`. |

---

## 🛠️ Service Commands

```bash
kubectl get services                 # list services (short: kubectl get svc)
kubectl describe service <name>      # details, including the Endpoints (pod IPs)
kubectl delete service <name>        # delete the service (pods keep running)
```

---

## 🧪 Try It Yourself

Make sure the deployment from the previous page is running first:

```bash
# 1. Namespace + deployment (2 nginx pods) - skip if already running
kubectl apply -f 1-namespace/namespace.yml
kubectl apply -f 3-deployment/deployment.yml

# 2. Service in front of it
kubectl apply -f 4-service/service.yml

# 3. Check it
kubectl get services -n nginx
```
```
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
nginx-service   LoadBalancer   10.104.12.34    localhost     8080:31234/TCP   5s
```

4. Open **http://localhost:8080** → you'll see **"Welcome to nginx!"** 🎉

> 💡 Run `kubectl get services` (no `-n`) and you'll also see a `kubernetes` service in `default`. It's created automatically; it's how pods reach the API Server.

```bash
# 5. See which pods the service sends traffic to
kubectl describe service nginx-service -n nginx     # look at "Endpoints:" → one IP per pod
```

### 🧹 Clean up
```bash
kubectl delete -f 4-service/service.yml
kubectl delete -f 3-deployment/deployment.yml
```

---

## 🧠 Remember

> **Service = one stable address + a load balancer for a group of pods**, found by **label**.
>
> `port` = what users hit, `targetPort` = what the container listens on.

---

⬅️ **Previous:** [Deployments](./deployments.md) | ➡️ **Next:** [kubectl Commands](./commands.md)
