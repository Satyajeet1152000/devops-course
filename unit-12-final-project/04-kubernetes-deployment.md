# 4. A Kubernetes Deployment

The same image now runs on Kubernetes. **Minikube is enough.** A cluster on AWS costs more than 70 USD per month and is not required.

## Requirements

- [ ] All manifests are in `k8s/` and are applied with one command
- [ ] An own namespace
- [ ] App and database with Services, and a volume for the data
- [ ] Settings in a ConfigMap, passwords in a Secret, and **no** Secret in Git
- [ ] `startupProbe`, `livenessProbe` and `readinessProbe`. Liveness does not test the database
- [ ] `requests` for CPU and memory, and a `limit` for memory
- [ ] At least two copies, and automatic scaling
- [ ] An update without a failed request
- [ ] The app does not run as root
- [ ] The pipeline checks the manifests

## Template

`k8s/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: links

resources:
  - namespace.yaml
  - config.yaml
  - db.yaml
  - app.yaml
  - hpa.yaml

images:
  - name: links-app
    newTag: "1.0.0"
```

The frame of a Deployment, with questions instead of answers:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  strategy:
    rollingUpdate:
      maxUnavailable: 0      # What does this guarantee?
      maxSurge: 1
  selector:
    matchLabels:
      app: links
  template:
    metadata:
      labels:
        app: links           # Which two other places need the same label?
    spec:
      containers:
        - name: app
          image: links-app
          # ports:           Which port does the app use?
          # envFrom, env:    What comes from the ConfigMap, and what from the Secret?
          # probes:          Which page fits which probe?
          # resources:       What does "kubectl top pods" show?
          # lifecycle:       Why does the app wait before it stops?
          # securityContext: Which user number does the image use?
```

The [Unit 10 project](../unit-10-kubernetes-in-practice/05-practice-project.md) contains the complete files for `notes-app`.

## Work step by step

| Step | Test |
| --- | --- |
| 1. Namespace, Secret and database | `kubectl exec deployment/db -- pg_isready` |
| 2. App with one copy, without probes | `kubectl logs deployment/app` |
| 3. Service | `smoke-test.sh` through `port-forward` |
| 4. Probes and resources | Stop the database: `0/1`, but no restarts |
| 5. HPA | Load makes the number of copies grow |
| 6. Update and rollback | The checker shows `failed=0` |

Kubernetes mistakes are much easier to find when only one thing was added.

## Prove it

**1. From nothing to a running app.** Write the needed commands into `k8s/README.md`:

```bash
minikube start
docker build --build-arg APP_VERSION=1.0.0 -t <app>:1.0.0 .
minikube image load <app>:1.0.0
kubectl create namespace <app>
kubectl create secret generic db-login -n <app> \
  --from-literal=password="$(openssl rand -hex 16)"
kubectl apply -k k8s
kubectl rollout status deployment/app -n <app> --timeout=180s
```

**2. The smoke test from part 1**, with a tunnel in a second terminal:

```bash
kubectl port-forward -n <app> service/app 8081:80
```

```bash
bash smoke-test.sh http://localhost:8081
```

**3. Four attacks.** Write down what happens each time:

| Attack | Expected |
| --- | --- |
| Delete an app Pod | No failed requests, a new Pod appears |
| Delete the database Pod | The app recovers by itself, the data is still there |
| Deploy a tag that does not exist | The old version keeps running |
| Deploy a version whose `/ready` fails | The rollout stops, and the old version keeps running |

**4. Update and rollback**, with `checker.yaml` from [Unit 10](../unit-10-kubernetes-in-practice/04-rolling-updates-and-rollback.md#measure-it):

```bash
kubectl rollout history deployment/app -n <app>
kubectl rollout undo deployment/app -n <app>
```

**5. Check without a cluster:**

```bash
kubectl kustomize k8s | docker run --rm -i ghcr.io/yannh/kubeconform:v0.8.0 -strict -summary
```

## Find problems

```text
kubectl get pods -n <app>
   ├── Pending ───────────► describe pod
   ├── ImagePullBackOff ──► was the image loaded into Minikube? is the tag right?
   ├── CreateContainerConfigError ──► does the Secret exist in this namespace?
   ├── CrashLoopBackOff ──► logs --previous
   ├── Running, 0/1 ──────► readiness check: test the page with kubectl exec
   └── Running, 1/1 ──────► get endpointslices: labels, targetPort
```

| Typical problem | Reason |
| --- | --- |
| Works with Compose, but not in Kubernetes | The app writes files as a non-root user, or a setting is missing |
| `container has runAsNonRoot and image has non-numeric user` | `runAsUser` with a number is missing |
| Different data after every reload | The data is in the app and not in the database |
| The password is wrong after a change | The database volume still has the old one, see [Unit 10](../unit-10-kubernetes-in-practice/01-configmaps-and-secrets.md#part-3-update-notes-app) |

## Checklist for this part

- [ ] The app starts from an empty cluster with the commands in `k8s/README.md`
- [ ] All four attacks were tested, and the results are written down
- [ ] An update ran with `failed=0`
- [ ] The scaling was shown under load
- [ ] `git grep -i password k8s/` finds only names and no values

**Next:** [A monitoring dashboard](05-monitoring-dashboard.md)
