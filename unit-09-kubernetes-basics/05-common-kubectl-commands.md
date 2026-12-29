# 5. Common `kubectl` Commands

Most commands have the same form:

```text
kubectl  <action>  <kind>       <name>   <options>
kubectl  get       deployment   web      -n demo
```

| Command | Job | Similar Docker command |
| --- | --- | --- |
| `kubectl apply -f file.yaml` | Create or change | `docker compose up -d` |
| `kubectl get pods` | List | `docker ps` |
| `kubectl logs <pod>` | Show output | `docker logs` |
| `kubectl delete -f file.yaml` | Remove | `docker compose down` |
| `kubectl describe pod <pod>` | Details and events | `docker inspect` |
| `kubectl exec -it <pod> -- sh` | Open a shell inside | `docker exec -it` |

Short names save typing: `po` for pods, `deploy` for deployments, `svc` for services, `ns` for namespaces.

## Prepare an example

```bash
mkdir -p ~/k8s-commands && cd ~/k8s-commands
kubectl create namespace practice
kubectl config set-context --current --namespace=practice
```

The second command makes `practice` the default, so `-n practice` is not needed any more.

`app.yaml`:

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
          ports:
            - containerPort: 80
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

Without `targetPort`, the same number as `port` is used.

## `apply`

```bash
kubectl apply -f app.yaml
kubectl apply -f app.yaml
```

The second run prints `unchanged`. `apply` can be repeated as often as needed.

| | `apply` | `create` |
| --- | --- | --- |
| The object is new | Creates it | Creates it |
| It exists already | Changes it | Error `AlreadyExists` |

`apply` returns before the Pods are ready. Scripts should wait:

```bash
kubectl rollout status deployment/web --timeout=60s
```

```text
deployment "web" successfully rolled out
```

## `get`

```bash
kubectl get pods
kubectl get pods,services,deployments
kubectl get all
kubectl get pods -o wide               # with IP and node
kubectl get pods --watch               # follow changes, stop with Ctrl+C
kubectl get deployment web -o yaml     # everything Kubernetes knows
```

The columns of `kubectl get pods`:

| Column | Meaning |
| --- | --- |
| `READY` | `1/1`: one of one container is ready |
| `STATUS` | `Running`, `Pending`, `CrashLoopBackOff`, ... |
| `RESTARTS` | How often the container was started again |
| `AGE` | Time since the Pod was created |

> `Running` with `0/1` means: the container runs, but it is **not ready** and gets no requests.

Pick single values for scripts:

```bash
kubectl get pods -o name
kubectl get deployment web -o jsonpath='{.status.readyReplicas}{"\n"}'
kubectl get pods -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[0].image'
```

`kubectl get all` does not show really everything. ConfigMaps, Secrets and volumes are missing.

## `logs`

```bash
kubectl logs deployment/web                   # one Pod of the Deployment
kubectl logs -l app=web --prefix              # all Pods with this label
kubectl logs deployment/web -f                # follow, stop with Ctrl+C
kubectl logs deployment/web --tail=20
kubectl logs deployment/web --since=10m
```

**After a crash,** the current container is new and its log may be empty. The reason is in the log of the container before:

```bash
kubectl logs <pod> --previous
```

## `describe`: the best command for problems

```bash
kubectl describe pod -l app=web
```

The output is long. Read the end first, called **Events**:

```text
Events:
  Type    Reason     Age   From               Message
  Normal  Scheduled  2m    default-scheduler  Successfully assigned practice/web-... to minikube
  Normal  Pulled     2m    kubelet            Container image "nginx:1.30-alpine" already present
  Normal  Started    2m    kubelet            Container started
```

Events of the whole namespace, sorted by time:

```bash
kubectl get events --sort-by=.lastTimestamp
```

## `exec` and `port-forward`

```bash
kubectl exec deployment/web -- nginx -v
kubectl exec -it deployment/web -- sh
```

`--` separates the options of `kubectl` from the command inside the container.

> Changes made inside a container are lost when the Pod is replaced. `exec` is for looking, not for repairing.

```bash
kubectl port-forward service/web 8080:80
```

Some images contain no shell. `kubectl debug` adds a temporary container with tools to a running Pod:

```bash
pod="$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')"
kubectl debug -it "$pod" --image=busybox:1.37 --target=nginx -- sh
```

Inside, `wget -qO- http://localhost` reaches the app, because the network is shared.

## `delete`

```bash
kubectl delete pod -l app=web      # new Pods appear
kubectl delete deployment web      # the Pods disappear too
kubectl delete -f app.yaml         # everything from the file
kubectl delete namespace practice  # the namespace with all its content
```

> **⚠️** `kubectl delete` does not ask. Check the context and the namespace first:
>
> `kubectl config get-contexts`

If a file is applied after the Deployment was deleted, everything returns:

```bash
kubectl apply -f app.yaml
```

## Find a problem step by step

```text
kubectl get pods
   │
   ├── Pending ───────────► describe pod ──► not enough CPU or memory, volume missing
   ├── ImagePullBackOff ──► describe pod ──► image name, tag, login
   ├── CrashLoopBackOff ──► logs --previous ─► error of the app
   ├── Running, 0/1 ──────► describe pod ──► the health check fails
   └── Running, 1/1 ──────► get endpointslices ──► labels and ports of the Service
```

### Practise with three broken apps

`broken.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-1
spec:
  selector:
    matchLabels: { app: broken-1 }
  template:
    metadata:
      labels: { app: broken-1 }
    spec:
      containers:
        - name: web
          image: nginx:1.30-alpin
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-2
spec:
  selector:
    matchLabels: { app: broken-2 }
  template:
    metadata:
      labels: { app: broken-2 }
    spec:
      containers:
        - name: db
          image: postgres:18-alpine
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-3
spec:
  selector:
    matchLabels: { app: broken-3 }
  template:
    metadata:
      labels: { app: broken-3 }
    spec:
      containers:
        - name: web
          image: nginx:1.30-alpine
          resources:
            requests:
              memory: 500Gi
```

```bash
kubectl apply -f broken.yaml
sleep 30
kubectl get pods
```

Find the three reasons with `describe` and `logs`, before opening the solution.

<details>
<summary>Solution</summary>

| App | Status | Found with | Reason |
| --- | --- | --- | --- |
| `broken-1` | `ImagePullBackOff` | `describe` | The tag is `alpin` instead of `alpine` |
| `broken-2` | `CrashLoopBackOff` | `logs` | `Database is uninitialized and superuser password is not specified` |
| `broken-3` | `Pending` | `describe` | `Insufficient memory`: no node has 500 GB |

</details>

```bash
kubectl delete -f broken.yaml
```

## Make typing easier

For `~/.bashrc` (Ubuntu):

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```

For `~/.zshrc` (Mac):

```bash
alias k=kubectl
autoload -Uz compinit && compinit
source <(kubectl completion zsh)
```

Open a new terminal. `k get po` works, and the Tab key completes names of Pods.

## Practice

1. Show only the names of all Pods in all namespaces.
2. Follow the logs of all Pods with the label `app=web`, and create some requests in a second terminal.
3. A Pod has 14 restarts. Which two commands come first?
4. How can the image of a running Deployment be shown with one command?

<details>
<summary>Answers</summary>

1. `kubectl get pods --all-namespaces -o name`
2. `kubectl logs -l app=web -f --prefix`, and `kubectl port-forward service/web 8080:80` with `curl` in other terminals. All requests go to the same Pod, because of `port-forward`.
3. `kubectl logs <pod> --previous` and `kubectl describe pod <pod>`.
4. `kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}'`

</details>

## Clean up

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace practice
```

## Summary

- `apply` creates and changes, `get` lists, `logs` shows output, `delete` removes.
- `describe` shows events, and this is where most reasons are found.
- After a crash, use `logs --previous`.
- Check context and namespace before deleting.

**Next:** [Practice project](06-practice-project.md)
