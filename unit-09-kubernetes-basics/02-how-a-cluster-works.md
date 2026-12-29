# 2. How a Cluster Works

A **cluster** is a group of machines that work together. Each machine is called a **node**.

```text
                    ┌────────── control plane ──────────┐
kubectl ──────────► │ API server ◄──► etcd (memory)     │
                    │     ▲                             │
                    │     ├── scheduler                 │
                    │     └── controllers               │
                    └─────▲──────────────────▲──────────┘
                          │                  │
                ┌─────────┴──────┐  ┌────────┴───────┐
                │ worker node 1  │  │ worker node 2  │
                │ kubelet        │  │ kubelet        │
                │ Pod  Pod  Pod  │  │ Pod  Pod       │
                └────────────────┘  └────────────────┘
```

| Part | Job | Compare with a restaurant |
| --- | --- | --- |
| **API server** | The only entrance. Everything goes through it | The waiter |
| **etcd** | Stores the wanted state of everything | The order book |
| **Scheduler** | Chooses a node for each new Pod | Chooses the table |
| **Controllers** | Compare *wanted* with *real*, and act | The manager |
| **kubelet** | Runs on every node and starts the containers | The cook |
| **kube-proxy** | Sends network traffic to the right Pods | The runner |

With EKS, AWS runs the control plane. Only the worker nodes, or not even those, are own work.

## The main idea: wanted state and real state

```text
   ┌──► look: what is running? ───► compare with the order ──┐
   │                                                         │
   └────────────── act: start or stop something ◄────────────┘
```

This loop runs all the time. `kubectl` only changes the **order**; the cluster does the work a moment later. That is why a command such as `kubectl apply` returns at once, although the app is not ready yet.

## What happens after `kubectl create deployment`?

1. `kubectl` sends the order to the API server.
2. The API server checks it and saves it in etcd.
3. A controller notices: *3 Pods wanted, 0 exist*. It creates three Pod entries.
4. The scheduler gives each Pod a node.
5. The kubelet on that node pulls the image and starts the container.
6. The kubelet reports back, and the status becomes `Running`.

This can be watched. Open two terminals. In the first:

```bash
kubectl get events --watch
```

In the second:

```bash
kubectl create deployment web --image=nginx:1.30-alpine --replicas=2
```

The first terminal shows the steps:

```text
Normal   ScalingReplicaSet   deployment/web          Scaled up replica set web-7c5ddbdf54 from 0 to 2
Normal   SuccessfulCreate    replicaset/web-7c5...   Created pod: web-7c5ddbdf54-9qzlm
Normal   Scheduled           pod/web-7c5ddbdf54-...  Successfully assigned default/web-... to minikube
Normal   Pulled              pod/web-7c5ddbdf54-...  Container image "nginx:1.30-alpine" already present on machine
Normal   Started             pod/web-7c5ddbdf54-...  Container started
```

Stop the first one with `Ctrl+C`.

## Look inside the cluster

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods --namespace kube-system
```

```text
NAME                               READY   STATUS    RESTARTS   AGE
coredns-...                        1/1     Running   0          10m
etcd-minikube                      1/1     Running   0          10m
kube-apiserver-minikube            1/1     Running   0          10m
kube-controller-manager-minikube   1/1     Running   0          10m
kube-proxy-...                     1/1     Running   0          10m
kube-scheduler-minikube            1/1     Running   0          10m
storage-provisioner                1/1     Running   0          10m
```

The parts of the control plane run as Pods themselves. **CoreDNS** gives names to services, like Docker's DNS in Unit 4.

How much room does the node have?

```bash
kubectl describe node minikube | sed -n '/^Capacity/,/^System Info/p'
```

## Example: a node fails

Add a second node:

```bash
minikube node add
kubectl get nodes
```

```text
NAME           STATUS   ROLES           AGE   VERSION
minikube       Ready    control-plane   12m   v1.37.0
minikube-m02   Ready    <none>          30s   v1.37.0
```

Run more copies and see where they are:

```bash
kubectl scale deployment web --replicas=6
kubectl get pods -o wide
```

The column `NODE` shows both names. Now take the second node out of service in the clean way, as before a repair:

```bash
kubectl drain minikube-m02 --ignore-daemonsets
kubectl get pods -o wide
kubectl get nodes
```

All six Pods run on `minikube` now, and the other node shows `SchedulingDisabled`. Allow it again:

```bash
kubectl uncordon minikube-m02
kubectl get pods -o wide
```

The Pods do **not** move back. Kubernetes places a Pod only once, when it is created. Restart them to spread them again:

```bash
kubectl rollout restart deployment web
kubectl get pods -o wide
```

If a node fails without a warning, the same happens automatically, but only after about five minutes. Kubernetes waits, because the node may come back.

Clean up:

```bash
kubectl delete deployment web
minikube node delete m02
kubectl get nodes
```

## Namespaces

A **namespace** is like a folder inside the cluster:

```bash
kubectl get namespaces
```

```text
NAME              STATUS   AGE
default           Active   20m
kube-node-lease   Active   20m
kube-public       Active   20m
kube-system       Active   20m
```

Without other information, `kubectl` uses `default`. Own projects should get their own namespace:

```bash
kubectl create namespace demo
kubectl create deployment web --image=nginx:1.30-alpine --namespace demo
kubectl get pods
kubectl get pods -n demo
kubectl get pods --all-namespaces
```

The first command finds nothing, because it looks in `default`. *"My Pod has disappeared"* often only means *"wrong namespace"*.

Deleting a namespace deletes everything inside:

```bash
kubectl delete namespace demo
```

## Contexts: which cluster?

`kubectl` can know several clusters. The current one is called the **context**:

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context minikube
```

The settings are in `~/.kube/config`. This file gives access to the clusters, so it must never be in Git.

> **⚠️ Check the context before deleting something.** Many accidents happened because a command for the test cluster went to the real one.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| A node is `NotReady` | The kubelet does not answer, or the node is starting | `kubectl describe node <name>`; on Minikube, `minikube stop` and `start` |
| A Pod is `Pending` | No node has enough room | `kubectl describe pod <name>`, last lines |
| `No resources found in default namespace` | Wrong namespace | `-n <name>` or `--all-namespaces` |
| Commands go to the wrong cluster | Wrong context | `kubectl config use-context` |

## Practice

1. Which part decides on which node a Pod runs, and which part starts the container?
2. The control plane stops for ten minutes. Do running apps stop as well?
3. Create the namespace `test`, start an nginx deployment in it, and list it. Then delete everything with one command.
4. A Pod is deleted by hand, and a new one appears. Which part noticed it?

<details>
<summary>Answers</summary>

1. The scheduler decides, and the kubelet starts it.
2. No. The containers on the nodes keep running. But nothing is repaired or changed until the control plane is back.
3. The commands:

```bash
kubectl create namespace test
kubectl create deployment web --image=nginx:1.30-alpine -n test
kubectl get all -n test
kubectl delete namespace test
```

4. A controller. It compares the wanted number with the real one.

</details>

## Summary

- The control plane decides, and the nodes run the containers.
- Kubernetes compares wanted and real state in a loop, and corrects differences.
- Namespaces separate projects, and contexts separate clusters.

**Next:** [Pods, Deployments and Services](03-pods-deployments-and-services.md)
