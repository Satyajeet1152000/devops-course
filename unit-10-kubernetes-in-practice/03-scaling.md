# 3. Scaling

| | Vertical | Horizontal |
| --- | --- | --- |
| Idea | A bigger machine | More copies |
| Limit | The biggest machine available | Very high |
| Interruption | Often | No |
| Needs | – | An app that keeps **no data in itself** |

Kubernetes is built for horizontal scaling. `notes-app` is ready for it since Unit 4, because all data is in PostgreSQL. The version from Unit 3 with a file would not work: each copy would have its own notes.

## Part 1: By hand

```bash
kubectl config set-context --current --namespace=notes
cd ~/notes-app

kubectl scale deployment app --replicas=5
kubectl get pods
kubectl scale deployment app --replicas=2
```

This is good for a quick reaction. The next `kubectl apply` sets the number from the file again, so a lasting change belongs in the YAML file.

## Part 2: CPU and memory

Kubernetes needs to know how much a container uses. Otherwise, it may put too many on one node.

```yaml
resources:
  requests:
    cpu: 100m
    memory: 96Mi
  limits:
    memory: 256Mi
```

| Setting | Meaning |
| --- | --- |
| `requests` | Reserved for the container. The scheduler uses it to choose a node |
| `limits` | The most it may use |
| `100m` | 100 thousandths of a CPU, which is a tenth |
| `96Mi` | 96 mebibytes of memory |

| Too much of | What happens |
| --- | --- |
| Memory over the limit | The container is killed: **`OOMKilled`** |
| CPU over the limit | It becomes slower, but keeps running |

A memory limit is recommended for every container. A CPU limit is often left out, because it slows the app down even when the node has free capacity.

### Example: too little memory

```bash
kubectl run hungry --image=node:26-alpine --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"hungry","image":"node:26-alpine","command":["node","-e","const a = []; while (true) a.push(Buffer.alloc(1e6, 1));"],"resources":{"limits":{"memory":"100Mi"}}}]}}'
sleep 20
kubectl get pod hungry
kubectl describe pod hungry | grep -A3 "State:"
kubectl delete pod hungry
```

```text
NAME     READY   STATUS      RESTARTS   AGE
hungry   0/1     OOMKilled   0          15s
```

### Measure the real use

```bash
minikube addons enable metrics-server
sleep 60
kubectl top nodes
kubectl top pods
```

```text
NAME                   CPU(cores)   MEMORY(bytes)
app-85d6b8f5c9-6wq2v   2m           48Mi
app-85d6b8f5c9-zr8kx   2m           47Mi
db-6c5f7b9d44-kk2lp    3m           42Mi
```

A good start for `requests` is a little more than the normal use. Look again under load, and correct the values.

### Add resources to `notes-app`

In `k8s/app.yaml`, below the probes of the container:

```yaml
          resources:
            requests:
              cpu: 100m
              memory: 96Mi
            limits:
              memory: 256Mi
```

In `k8s/db.yaml`, below the probe:

```yaml
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 512Mi
```

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/app
```

## Part 3: Automatic scaling

A **HorizontalPodAutoscaler** (HPA) changes the number of copies by itself. `k8s/hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app
  namespace: notes
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
```

`averageUtilization: 50` means 50% of the **request**. With `cpu: 100m`, the goal is 50m for each copy.

```text
new number = current number × current use ÷ goal
             2              × 150m       ÷ 50m    = 6
```

Without `requests.cpu`, the HPA cannot calculate anything.

> **Remove the line `replicas: 2` from `k8s/app.yaml`.** From now on, the HPA decides. Otherwise, every `kubectl apply` would set the number back to 2.

```bash
kubectl apply -f k8s/
kubectl get hpa
```

```text
NAME   REFERENCE        TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
app    Deployment/app   cpu: 2%/50%   2         6         2          45s
```

`<unknown>` in the first minute is normal.

> When the line `replicas` disappears from the file, Kubernetes may set the number to 1 for a moment. The HPA corrects this to 2 within seconds.

### Create load

`load.yaml`, outside the folder `k8s`, because it is only for tests:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load
  namespace: notes
spec:
  replicas: 4
  selector:
    matchLabels:
      app: load
  template:
    metadata:
      labels:
        app: load
    spec:
      terminationGracePeriodSeconds: 1
      containers:
        - name: wget
          image: busybox:1.37
          command: ["sh", "-c", "while true; do wget -q -T 2 -O /dev/null http://app/notes; done"]
```

```bash
kubectl apply -f load.yaml
kubectl get hpa app --watch
```

```text
NAME   REFERENCE        TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
app    Deployment/app   cpu: 2%/50%     2         6         2          3m
app    Deployment/app   cpu: 164%/50%   2         6         2          4m
app    Deployment/app   cpu: 164%/50%   2         6         4          4m15s
app    Deployment/app   cpu: 98%/50%    2         6         6          5m
```

The numbers depend on the computer. If the use stays below 50%, raise the `replicas` of `load`. Stop the load:

```bash
kubectl delete -f load.yaml
kubectl get hpa app --watch
```

After about two minutes, there are two copies again. Going down is slow on purpose, so that a short pause does not remove copies which are needed again a moment later.

### What scaling does not solve

| Problem | Reason |
| --- | --- |
| The database is the slow part | More app copies send even more queries |
| Too many database connections | Each copy of `notes-app` opens up to 10. PostgreSQL allows 100 by default |
| One slow request | More copies do not make a single request faster |
| Data inside the app | Each copy has different data |

**Look for the slowest part first, then scale it.** Unit 11 shows how to find it.

### When the nodes are full

New Pods stay `Pending`:

```bash
kubectl get pods --field-selector status.phase=Pending
kubectl describe pod <name> | tail -n 5
```

```text
0/1 nodes are available: 1 Insufficient cpu.
```

On EKS, a tool such as **Karpenter** adds new servers in this case. `maxReplicas` is therefore also a limit for the costs.

## Copies on different nodes

Two copies on the same node fail together. With several nodes, this rule spreads them:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: app
```

It belongs in `spec.template.spec` of the Deployment, next to `containers`.

A **PodDisruptionBudget** protects during planned work, such as `kubectl drain`. `k8s/pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app
  namespace: notes
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: app
```

```bash
kubectl apply -f k8s/pdb.yaml
git add k8s && git commit -m "Add resources and automatic scaling"
```

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| HPA shows `<unknown>` for long | Metrics server missing, or no `requests.cpu` | `kubectl describe hpa app` |
| The number of copies jumps back | `replicas` is still in the YAML file | Remove the line |
| `OOMKilled` | The limit is too low, or the app has a memory leak | Watch the use over time before raising it |
| `Pending` | `requests` are higher than the free capacity | Lower them, or add nodes |
| `Metrics API not available` | Metrics server has not started yet | Wait a minute |

## Practice

1. Three copies use 200m CPU each, the request is 200m, and the goal is 50%. How many copies does the HPA want?
2. A container has the limit `memory: 128Mi` and needs 200Mi. What happens? What happens with a CPU limit in the same situation?
3. Why does `notes-app` from Unit 3 lose notes with two copies?
4. There are 12 copies, and each opens 10 database connections. What happens?

<details>
<summary>Answers</summary>

1. The use is 100% and the goal is 50%: 3 × 100 ÷ 50 = 6 copies.
2. It is killed with `OOMKilled` and restarted. With CPU, it only becomes slower.
3. Each copy writes its own file. Requests go to different copies, so a note is visible in only one of them.
4. 120 connections are more than the 100 that PostgreSQL allows. Some requests fail. Fewer connections per copy, or a connection pooler such as PgBouncer, helps.

</details>

## Summary

- Apps without own data can be scaled by adding copies.
- `requests` reserve capacity, and `limits` stop a container from using too much.
- The HPA compares the CPU use with the request and changes the number of copies.
- Scale the part that is really slow.

**Next:** [Rolling updates and rollback](04-rolling-updates-and-rollback.md)
