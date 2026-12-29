# 2. Health Checks

Without further information, Kubernetes knows only whether the process is running. But an app can run and still not work: it hangs, it is still starting, or its database is missing. Health checks, called **probes**, answer three questions:

| Probe | Question | If the answer is no |
| --- | --- | --- |
| **`readinessProbe`** | Can it take requests now? | The Pod gets no requests, but keeps running |
| **`livenessProbe`** | Is it still alive? | The container is **restarted** |
| **`startupProbe`** | Has it finished starting? | The other probes wait; after too long, a restart |

```text
start ──► startupProbe ok ──┬──► readinessProbe, again and again ──► requests: yes or no
                            └──► livenessProbe, again and again ───► restart: yes or no
```

## Example 1: readiness

```bash
kubectl create namespace health-demo
kubectl config set-context --current --namespace=health-demo
mkdir -p ~/k8s-health && cd ~/k8s-health
```

This Nginx counts as ready only when a file `ready.txt` exists. `ready.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.30-alpine
          readinessProbe:
            httpGet:
              path: /ready.txt
              port: 80
            periodSeconds: 3
            failureThreshold: 2
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
```

```bash
kubectl apply -f ready.yaml
sleep 10
kubectl get pods
kubectl get endpointslices -l kubernetes.io/service-name=web -o yaml | grep "ready:"
```

```text
NAME                  READY   STATUS    RESTARTS   AGE
web-5b7d8c9f6-4jx9q   0/1     Running   0          10s
web-5b7d8c9f6-t8mzl   0/1     Running   0          10s
```

`Running`, but `0/1`. Both Pods run, and the Service sends no requests to them. Make **one** ready:

```bash
pod="$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')"
kubectl exec "$pod" -- sh -c 'echo ok > /usr/share/nginx/html/ready.txt'
sleep 5
kubectl get pods
```

One Pod shows `1/1` and gets all requests. Delete the file, and it is taken out again a few seconds later, **without a restart**:

```bash
kubectl exec "$pod" -- rm /usr/share/nginx/html/ready.txt
sleep 10
kubectl get pods
kubectl describe pod "$pod" | grep Readiness
```

```text
Warning  Unhealthy  ...  Readiness probe failed: HTTP probe failed with statuscode: 404
```

## Example 2: liveness

This container works for 20 seconds and then pretends to hang. `live.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hanging
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "touch /tmp/alive; sleep 20; rm /tmp/alive; sleep 600"]
      livenessProbe:
        exec:
          command: ["cat", "/tmp/alive"]
        periodSeconds: 5
        failureThreshold: 2
  terminationGracePeriodSeconds: 2
```

```bash
kubectl apply -f live.yaml
kubectl get pod hanging --watch
```

```text
NAME      READY   STATUS    RESTARTS     AGE
hanging   1/1     Running   0            3s
hanging   1/1     Running   1 (1s ago)   35s
hanging   1/1     Running   2 (1s ago)   70s
```

The process never stopped by itself, but Kubernetes restarted the container.

## Three ways to check

| Way | Healthy when | Good for |
| --- | --- | --- |
| `httpGet` | The status is from 200 to 399 | Web apps |
| `tcpSocket` | The port is open | Services without HTTP |
| `exec` | The command ends with code `0` | Databases, special cases |

There is also `grpc` for gRPC services.

| Setting | Meaning | Default |
| --- | --- | --- |
| `periodSeconds` | Time between checks | 10 |
| `timeoutSeconds` | Wait this long for an answer | 1 |
| `failureThreshold` | So many failures in a row | 3 |
| `initialDelaySeconds` | Wait before the first check | 0 |

## The most dangerous mistake

> **The liveness check must not test the database or other services.**

Imagine that the database is away for two minutes, and the liveness check asks the database:

```text
database away ──► liveness fails in ALL copies ──► all copies are restarted
              ──► again and again ──► the app is down even longer
```

A restart of the app does not repair a database. The right split:

| Probe | Page in `notes-app` | Tests |
| --- | --- | --- |
| Liveness | `/health` | Only the app itself |
| Readiness | `/ready` | The app **and** the database |

Unit 4 prepared both pages for this moment.

## Example 3: `notes-app`

```bash
kubectl delete namespace health-demo
kubectl config set-context --current --namespace=notes
cd ~/notes-app
```

In `k8s/app.yaml`, add below `ports`:

```yaml
          startupProbe:
            httpGet:
              path: /health
              port: 3000
            periodSeconds: 2
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            periodSeconds: 10
            timeoutSeconds: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
            timeoutSeconds: 4
```

The startup probe allows up to 2 × 30 = 60 seconds. `timeoutSeconds: 4` is longer than the 3 seconds after which the app gives up on the database, so the app can still answer with its own `503`.

In `k8s/db.yaml`, below `ports` of the container:

```yaml
          readinessProbe:
            exec:
              command: ["pg_isready", "-h", "127.0.0.1", "-U", "notes", "-d", "notes"]
            periodSeconds: 5
```

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/db
kubectl rollout status deployment/app
kubectl get pods
```

> The `HEALTHCHECK` in the Dockerfile is used only by Docker. **Kubernetes ignores it**, so the probes are needed.

### Take the database away

```bash
kubectl scale deployment db --replicas=0
sleep 25
kubectl get pods
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
app-85d6b8f5c9-6wq2v   0/1     Running   0          2m
app-85d6b8f5c9-zr8kx   0/1     Running   0          2m
```

The app Pods are not ready, but they were **not restarted**. Bring the database back:

```bash
kubectl scale deployment db --replicas=1
kubectl get pods --watch
```

After some seconds, both show `1/1` again. Nothing had to be done for the app.

```bash
git add k8s && git commit -m "Add health checks"
```

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| Restarts right after the start | The app needs longer than the liveness check allows | Add a `startupProbe` |
| `Running`, `0/1`, forever | Wrong path or port in the readiness check | `kubectl describe pod`, test the path with `kubectl exec` |
| `context deadline exceeded` | The answer takes longer than `timeoutSeconds` | Use a faster page, or allow more time |
| All Pods restart when the database is away | Liveness tests the database | Use a page that tests only the app |
| Restarts under heavy load | The check is too strict | Raise `timeoutSeconds` and `failureThreshold` |

## Practice

1. An app needs 90 seconds to start. Which probe helps, and with which values?
2. A Pod is `Running`, `0/1`, with 0 restarts. Another is `Running`, `1/1`, with 25 restarts. Which probe failed in each case?
3. Write a readiness check for Redis on port 6379.
4. Should the readiness check test an external payment service?

<details>
<summary>Answers</summary>

1. A `startupProbe`, for example with `periodSeconds: 5` and `failureThreshold: 30`, which allows 150 seconds.
2. First: readiness. Second: probably liveness, or the app crashes by itself. `kubectl describe pod` shows which one.
3. Either of these:

```yaml
readinessProbe:
  exec:
    command: ["redis-cli", "ping"]
```

```yaml
readinessProbe:
  tcpSocket:
    port: 6379
```

4. Usually not. If the payment service fails, all copies would stop getting requests, and the rest of the shop would be down too. It is better to show an error only on the payment page.

</details>

## Summary

- Readiness decides about requests, liveness about restarts, and startup protects slow starts.
- Liveness tests only the app itself.
- `0/1 Running` means that the readiness check fails.

**Next:** [Scaling](03-scaling.md)
