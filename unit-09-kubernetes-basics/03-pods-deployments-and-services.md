# 3. Pods, Deployments and Services

These three are used in almost every app:

```text
visitor ──► Service ──► Pod (copy 1) ─┐
            one fixed   Pod (copy 2)  ├── created and watched by a Deployment
            address     Pod (copy 3) ─┘
```

| Object | Job |
| --- | --- |
| **Pod** | Runs one container, sometimes a few that belong together |
| **Deployment** | Keeps the wanted number of Pods alive and updates them |
| **Service** | Gives the Pods one fixed name and address |

```bash
mkdir -p ~/k8s-demo && cd ~/k8s-demo
kubectl config current-context
```

## Part 1: Pods

`pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello
spec:
  containers:
    - name: web
      image: nginx:1.30-alpine
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f pod.yaml
kubectl get pod hello -o wide
```

```text
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE
hello   1/1     Running   0          10s   10.244.0.7   minikube
```

The address `10.244.0.7` works only inside the cluster. `port-forward` opens a tunnel from the laptop:

```bash
kubectl port-forward pod/hello 8080:80
```

Open `http://localhost:8080` in a browser, or use `curl` in a second terminal. `Ctrl+C` closes the tunnel.

Now delete the Pod:

```bash
kubectl delete pod hello
kubectl get pods
```

```text
No resources found in default namespace.
```

It stays away. Nothing was told to keep it alive. **This is why single Pods are almost never created by hand.**

### Several containers in one Pod?

Containers in the same Pod share the network (`localhost`) and can share files. They always start on the same node and are scaled together. This fits for a small helper next to the app. An app and its database belong in **separate** Pods, because they are updated and scaled separately.

## Part 2: Deployments

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami
spec:
  replicas: 3
  selector:
    matchLabels:
      app: whoami
  template:
    metadata:
      labels:
        app: whoami
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.11
          ports:
            - containerPort: 80
```

The image `traefik/whoami` answers with information about itself, so it is easy to see which copy has answered.

| Part | Meaning |
| --- | --- |
| `replicas` | How many Pods |
| `template` | How each Pod looks. It is a Pod description without a name |
| `labels` | Stickers on the Pods |
| `selector` | Which stickers belong to this Deployment. **It must match the labels** |

```bash
kubectl apply -f deployment.yaml
kubectl get deployments,replicasets,pods
```

```text
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/whoami   3/3     3            3           12s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/whoami-6977d564f9   3         3         3       12s

NAME                          READY   STATUS    RESTARTS   AGE
pod/whoami-6977d564f9-28r9q   1/1     Running   0          12s
pod/whoami-6977d564f9-g6htx   1/1     Running   0          12s
pod/whoami-6977d564f9-wv4nc   1/1     Running   0          12s
```

A **ReplicaSet** sits in between. There is one for each version of the app, and the Deployment moves from the old one to the new one during an update. It is not touched by hand.

```text
Deployment ──► ReplicaSet (version 1) ──► Pods
```

### Two kinds of repair

**The container crashes.** The kubelet starts it again in the same Pod. An example that always stops after five seconds:

```bash
kubectl create deployment crash --image=busybox:1.37 -- sh -c "echo working; sleep 5; exit 1"
kubectl get pods -l app=crash --watch
```

```text
crash-5d8...   1/1   Running            0          2s
crash-5d8...   0/1   Error              0          7s
crash-5d8...   1/1   Running            1          8s
crash-5d8...   0/1   CrashLoopBackOff   1          20s
```

`RESTARTS` goes up. `CrashLoopBackOff` means: *it crashes again and again, so there is a waiting time before the next attempt*. Stop with `Ctrl+C`, then:

```bash
kubectl delete deployment crash
```

**The Pod disappears**, for example with its node. The Deployment creates a new Pod with a new name and a new address.

## Part 3: Services

Pods come and go, and their addresses change. A **Service** stays the same.

`service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  selector:
    app: whoami
  ports:
    - port: 80
      targetPort: 80
```

| Part | Meaning |
| --- | --- |
| `selector` | Send traffic to all Pods with this label |
| `port` | The port of the Service |
| `targetPort` | The port of the container |

```bash
kubectl apply -f service.yaml
kubectl get service whoami
```

```text
NAME     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
whoami   ClusterIP   10.105.33.187   <none>        80/TCP    5s
```

Call it several times from another Pod inside the cluster:

```bash
kubectl run client --rm -it --image=busybox:1.37 --restart=Never -- \
  sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://whoami | grep Hostname; done'
```

```text
Hostname: whoami-6977d564f9-g6htx
Hostname: whoami-6977d564f9-28r9q
Hostname: whoami-6977d564f9-g6htx
Hostname: whoami-6977d564f9-wv4nc
...
```

Two things happened here:

- The name `whoami` works as an address, thanks to the DNS of the cluster.
- Different Pods answered. The Service spreads the requests.

From another namespace, the name is `whoami.default`, which means *service.namespace*.

### The connection between Service and Pods

Only the labels connect them:

```bash
kubectl get pods -l app=whoami -o wide
kubectl get endpointslices -l kubernetes.io/service-name=whoami
```

The second command shows the addresses of the Pods behind the Service. Break the connection on purpose:

```bash
kubectl patch service whoami -p '{"spec":{"selector":{"app":"whoamI"}}}'
kubectl get endpointslices -l kubernetes.io/service-name=whoami
```

The list is empty, and requests fail with `Connection refused`. No Pod has this label, and Kubernetes gives no warning. Repair it:

```bash
kubectl apply -f service.yaml
```

> **When a Service does not answer, look at its endpoints first.** An empty list means wrong labels, or no Pod that is ready.

### Kinds of Services

| Type | Reachable from | Used for |
| --- | --- | --- |
| `ClusterIP` (default) | Inside the cluster | Databases, internal services |
| `NodePort` | A port from 30000 to 32767 on each node | Tests |
| `LoadBalancer` | The internet, through a load balancer of the cloud | Real apps on EKS |

From the laptop, there are two easy ways:

```bash
kubectl port-forward service/whoami 8080:80      # stop with Ctrl+C
```

```bash
kubectl patch service whoami -p '{"spec":{"type":"NodePort"}}'
minikube service whoami --url                    # prints a URL; keep it open on a Mac
```

`port-forward` always uses **one** Pod, so it does not show load balancing. The Minikube URL goes through the Service and does.

### Many apps, one address: Ingress and Gateway

One load balancer for each app would be expensive. An **Ingress** or the newer **Gateway API** sends requests to different Services by name or path, like Nginx in Unit 2:

```text
shop.example.com       ──► Service shop
shop.example.com/api   ──► Service api
```

Both only contain rules. A **controller** has to do the work, such as Traefik or Envoy Gateway.

> Many tutorials install the controller **Ingress NGINX** (`kubernetes/ingress-nginx`). This project was retired in March 2026 and gets no more security updates. For new projects, the Kubernetes documentation recommends the Gateway API. The practice projects use a simple Service, so no controller is needed.

## Clean up

```bash
kubectl delete -f service.yaml -f deployment.yaml
kubectl get all
```

Only `service/kubernetes` remains. It belongs to the cluster.

## Common errors

| Status or error | Reason | Fix |
| --- | --- | --- |
| `selector does not match template labels` | Different labels in the Deployment | Use the same label in both places |
| `ErrImagePull`, `ImagePullBackOff` | Wrong image name, or a private image | `kubectl describe pod <name>` |
| `CrashLoopBackOff` | The app stops again and again | `kubectl logs <name> --previous` |
| `Connection refused` at the Service | No endpoints, or a wrong `targetPort` | Compare labels and ports |
| `field is immutable` | The `selector` of a Deployment was changed | Delete the Deployment and create it again |

## Practice

1. Change `replicas` to `5` in `deployment.yaml` and apply it. How many **new** Pods are created?
2. Remove the label of one Pod: `kubectl label pod <name> app-`. What does the Deployment do, and does the Pod still get requests?
3. A container listens on port 3000, and visitors should use port 80. How do `port` and `targetPort` look?
4. Which type of Service fits a database?

<details>
<summary>Answers</summary>

1. Two. The three existing Pods stay.
2. The Deployment counts one Pod too few and creates a new one. The Pod without the label keeps running, but it gets no requests from the Service. This trick is used to examine a strange Pod in peace.
3. `port: 80` and `targetPort: 3000`.
4. `ClusterIP`. It should be reachable only inside the cluster.

</details>

## Summary

- A Pod runs the container, a Deployment keeps Pods alive, and a Service gives them one address.
- Labels connect Deployments, Pods and Services.
- Pods are temporary, and their names and addresses change.
- If a Service does not answer, check its endpoints.

**Next:** [Writing YAML files](04-writing-yaml-files.md)
