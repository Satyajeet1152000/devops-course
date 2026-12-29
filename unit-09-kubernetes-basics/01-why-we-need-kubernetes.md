# 1. Why We Need Kubernetes

Docker Compose runs an app on **one** machine. This is enough for many projects, but it has limits:

| Situation | With Compose on one server |
| --- | --- |
| The server breaks at night | The app is down until somebody replaces it |
| More visitors than one server can handle | A second server has to be set up and connected by hand |
| A new version is deployed | A short interruption |
| 30 containers and 5 servers | Somebody decides which container runs where |

**Kubernetes** manages containers on many machines. Its users describe what should run, and Kubernetes keeps it that way:

```text
"Run 3 copies of notes-app version 3.0"
        │
        ▼
   Kubernetes ──► server A: copy 1, copy 2
              ──► server B: copy 3
              ──► server B fails? copy 3 starts on server A
```

The name is often written as **K8s**, because there are eight letters between K and s.

## What Kubernetes does

| Job | Example |
| --- | --- |
| **Self-healing** | A crashed container is started again |
| **Scaling** | From 2 to 10 copies with one command, or automatically |
| **Load balancing** | Requests are spread over all copies |
| **Updates without interruption** | New copies start before old ones stop |
| **Placement** | Finds a machine with enough free memory and CPU |
| **Settings and secrets** | Kept separately from the images |

It does **not** build images, test code or replace a pipeline. It also does not repair mistakes in the app.

## When is it too much?

| Project | Good choice |
| --- | --- |
| Small website, one server, short interruptions are fine | Docker Compose |
| A few containers on AWS, without managing a cluster | AWS ECS with Fargate |
| Many services, several teams, no interruptions allowed | **Kubernetes** |

Kubernetes needs knowledge, time and extra servers. Choosing it only because it is popular makes a project slower. It is still worth learning, because very many companies use it.

## Where does it run?

| Place | Tool | Used for |
| --- | --- | --- |
| Laptop | **Minikube**, kind | Learning and testing |
| AWS | EKS | Real products |
| Azure, Google Cloud | AKS, GKE | Real products |

The commands and files are the same everywhere. These notes use Minikube, which is free.

> **💰** On AWS, an EKS cluster costs about 0.10 USD per hour only for the control part, plus the servers. That is more than 70 USD per month before the first app runs. For learning, the laptop is the better place.

## Install Minikube and kubectl

- **Minikube** creates a small cluster on the laptop.
- **`kubectl`** is the command that talks to any cluster.

At least 2 CPUs, 4 GB of free memory and 20 GB of free disk space are recommended. Docker must be running.

**Mac:**

```bash
brew install minikube kubectl
```

**Ubuntu and WSL:**

```bash
cd /tmp
arch="$(dpkg --print-architecture)"
curl -fsSLO "https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-$arch"
sudo install "minikube-linux-$arch" /usr/local/bin/minikube

version="$(curl -fsSL https://dl.k8s.io/release/stable.txt)"
curl -fsSLO "https://dl.k8s.io/release/$version/bin/linux/$arch/kubectl"
sudo install kubectl /usr/local/bin/kubectl
```

Start the cluster:

```bash
minikube start --driver=docker --cpus=2 --memory=4g
kubectl get nodes
```

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   40s   v1.37.0
```

The first start downloads the parts and takes a few minutes.

| Command | Job |
| --- | --- |
| `minikube stop` | Stop the cluster and keep everything in it |
| `minikube start` | Start it again |
| `minikube status` | Show the state |
| `minikube delete` | Delete the cluster completely |

> `kubectl` may be at most one minor version older or newer than the cluster, for example 1.38 with 1.37. Docker Desktop installs its own `kubectl`, which can be too old. `kubectl version` shows both versions, and `which -a kubectl` shows all installed copies.

## First look: Kubernetes repairs an app

Run three copies of a small web server:

```bash
kubectl create deployment web --image=nginx:1.30-alpine --replicas=3
kubectl get pods
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
web-7c5ddbdf54-4xk2p   1/1     Running   0          15s
web-7c5ddbdf54-9qzlm   1/1     Running   0          15s
web-7c5ddbdf54-tn8wd   1/1     Running   0          15s
```

Each line is a **Pod**, which contains one running container here. Now delete one, using a name from the own list:

```bash
kubectl delete pod web-7c5ddbdf54-4xk2p
kubectl get pods
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
web-7c5ddbdf54-9qzlm   1/1     Running   0          60s
web-7c5ddbdf54-hv7rk   1/1     Running   0          3s
web-7c5ddbdf54-tn8wd   1/1     Running   0          60s
```

There are three again. Nobody started the new one by hand. The order was *"three copies"*, and Kubernetes noticed that one was missing.

Change the order:

```bash
kubectl scale deployment web --replicas=5
kubectl get pods
kubectl scale deployment web --replicas=1
kubectl get pods
```

Clean up:

```bash
kubectl delete deployment web
```

Compare this with Docker: `docker rm -f` removes a container, and it stays away. In Kubernetes, deleting a Pod is not enough, because the **Deployment** still wants it. This difference is the most important idea of this unit.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `Cannot connect to the Docker daemon` | Docker is not running | Start Docker |
| `Exiting due to RSRC_INSUFFICIENT_...` | Too little memory or CPU for Docker | Docker Desktop → Settings → Resources |
| `The connection to the server localhost:8080 was refused` | `kubectl` knows no cluster | `minikube start` |
| `connection refused` after a break | The cluster is stopped | `minikube start` |
| Pods stay in `ContainerCreating` | The image is still loading | Wait, then `kubectl describe pod <name>` |

## Practice

1. Which problems of the Unit 7 setup would Kubernetes solve, and which not?
2. Create a deployment `shop` with two copies of `nginx:1.30-alpine`. Delete both Pods at once. What happens?
3. A team of two runs a blog with 200 visitors a day. Is Kubernetes a good idea?

<details>
<summary>Answers</summary>

1. It would solve the interruption during updates and the failure of a single server, if there are several machines. It would not solve mistakes in the code, and the database would still need backups.
2. Two new Pods with new names appear.

```bash
kubectl create deployment shop --image=nginx:1.30-alpine --replicas=2
kubectl delete pods -l app=shop
kubectl get pods
kubectl delete deployment shop
```

3. No. One server with Compose is cheaper and easier.

</details>

## Summary

- Kubernetes runs containers on many machines and keeps the described state.
- It repairs, scales, updates and distributes, but it needs effort.
- Minikube is a small cluster for learning, and `kubectl` works with every cluster.

**Next:** [How a cluster works](02-how-a-cluster-works.md)
