# 6. Practice Project: `notes-app` on Kubernetes

**Goal:** `notes-app` and its PostgreSQL database run on Minikube, described completely in YAML files.

```text
laptop ──► Service app ──► Pod app (copy 1) ─┐
           port 80         Pod app (copy 2) ─┴──► Service db ──► Pod db ──► volume
                                                  port 5432
```

Compared with the Compose file from Unit 4:

| Docker Compose | Kubernetes |
| --- | --- |
| Service `app` with `build` | Deployment `app` and Service `app` |
| Service `db` | Deployment `db` and Service `db` |
| Name `db` in the network | Service `db` in the cluster DNS |
| Volume `db-data` | PersistentVolumeClaim `db-data` |
| `ports: 8080:3000` | `kubectl port-forward` or a Service |

## Step 1: Show version and copy

Several copies will run at the same time. A page that shows **which** copy has answered makes this visible. In `~/notes-app/app.js`, add this import at the top:

```js
import os from "node:os";
```

Then add this page below `/health`. If `/about` exists from Unit 7, replace it:

```js
  app.get("/about", (req, res) => {
    res.json({
      app: "notes-app",
      version: process.env.APP_VERSION ?? "dev",
      host: os.hostname(),
    });
  });
```

In a Pod, the host name is the name of the Pod.

The version should be part of the image. In the `Dockerfile`, add two lines directly **before** `CMD`:

```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
```

`ARG` is a value for the build, and `ENV` keeps it in the image.

```bash
cd ~/notes-app
git switch main && git pull
git switch -c kubernetes
npm test
```

## Step 2: Bring the image into the cluster

Minikube has its own image storage and does not see the images of the laptop. Build the image, then load it:

```bash
minikube start
docker build --build-arg APP_VERSION=3.0 -t notes-app:3.0 .
minikube image load notes-app:3.0
minikube image ls | grep notes-app
```

> **Why not use the image from `ghcr.io`?** That works on a computer with an Intel or AMD processor. The pipeline builds only for `amd64`, so newer Macs need their own build.

## Step 3: Namespace and database

```bash
mkdir -p k8s
```

`k8s/namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes
```

`k8s/db.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: notes
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: notes
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: postgres
          image: postgres:18-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              value: notes
            - name: POSTGRES_DB
              value: notes
            - name: POSTGRES_PASSWORD
              value: local-only   # moves into a Secret in Unit 10
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: db-data
---
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: notes
spec:
  selector:
    app: db
  ports:
    - port: 5432
```

| Part | Meaning |
| --- | --- |
| **PersistentVolumeClaim** | A request for storage: *1 GB, please*. The cluster creates it, and it stays when the Pod is replaced |
| `ReadWriteOnce` | Only one node may use it at a time |
| `strategy: Recreate` | Stop the old Pod before starting the new one. Two PostgreSQL servers must never use the same files |

> **Databases in real projects:** a managed database such as RDS is usually the better choice. When a database does run in Kubernetes, a **StatefulSet** or a special operator is used, which gives each copy a fixed name and its own storage. One copy for learning works with a Deployment.

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/db.yaml
kubectl config set-context --current --namespace=notes
kubectl rollout status deployment/db --timeout=120s
kubectl get pods,services,pvc
```

Test the database:

```bash
kubectl exec deployment/db -- psql -U notes -d notes -c "SELECT version();"
```

## Step 4: The app

`k8s/app.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: notes
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
        - name: notes-app
          image: notes-app:3.0
          ports:
            - containerPort: 3000
          env:
            - name: PGHOST
              value: db
            - name: PGUSER
              value: notes
            - name: PGDATABASE
              value: notes
            - name: PGPASSWORD
              value: local-only
          securityContext:
            runAsNonRoot: true
            runAsUser: 1000
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: [ALL]
---
apiVersion: v1
kind: Service
metadata:
  name: app
  namespace: notes
spec:
  selector:
    app: app
  ports:
    - port: 80
      targetPort: 3000
```

`securityContext` contains the same protections as in Unit 4. The user `node` has the number `1000`, and Kubernetes needs the number to be sure that it is not root.

```bash
kubectl apply -f k8s/app.yaml --dry-run=server
kubectl apply -f k8s/app.yaml
kubectl rollout status deployment/app --timeout=60s
kubectl get pods
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
app-6f7c9d8b5c-2kq8n   1/1     Running   0          10s
app-6f7c9d8b5c-pm4xz   1/1     Running   0          10s
db-79c4f8f6bd-w5rtl    1/1     Running   0          2m
```

## Step 5: Use it

In one terminal:

```bash
kubectl port-forward service/app 8080:80
```

In another:

```bash
curl -X POST http://localhost:8080/notes \
  -H "Content-Type: application/json" -d '{"text":"Hello from Kubernetes"}'
curl http://localhost:8080/notes
curl http://localhost:8080/about
```

```text
{"id":1,"text":"Hello from Kubernetes"}
[{"id":1,"text":"Hello from Kubernetes"}]
{"app":"notes-app","version":"3.0","host":"app-6f7c9d8b5c-2kq8n"}
```

See both copies at work, from inside the cluster:

```bash
kubectl run client --rm -it --image=busybox:1.37 --restart=Never -- \
  sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://app/about; echo; done'
```

The `host` changes. Both copies show the same notes, because the data is in the database and not in the app.

## Step 6: Test the repair

**An app Pod disappears.** Keep requests running in one terminal:

```bash
kubectl run checker --image=busybox:1.37 --restart=Never -- \
  sh -c 'while true; do wget -q -T 2 -O /dev/null http://app/notes && echo ok || echo FAILED; sleep 0.5; done'
kubectl logs -f checker
```

In another, delete one of the two copies:

```bash
kubectl delete "$(kubectl get pods -l app=app -o name | head -n 1)"
```

Most lines stay `ok`, because the second copy answers. One or two `FAILED` are possible. Unit 10 removes these as well.

**The database Pod disappears:**

```bash
kubectl delete pod -l app=db
kubectl get pods --watch
```

The checker shows `FAILED` for some seconds, then `ok` again. The note is still there, because it is on the volume:

```bash
kubectl exec deployment/db -- psql -U notes -d notes -c "SELECT * FROM notes;"
kubectl delete pod checker
```

## Step 7: Everything from the files

The real test of the manifests: delete all and create it again.

```bash
kubectl delete namespace notes
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods --watch
```

The app Pods may show `Error` or `CrashLoopBackOff` at first, because the database is not ready yet and the app stops. Kubernetes starts them again until it works. This takes about a minute.

> **The notes are gone.** The PersistentVolumeClaim was in the namespace, and it was deleted with it. Deleting a namespace deletes data.

Save the work:

```bash
git add .
git commit -m "Run notes-app on Kubernetes"
git push -u origin kubernetes
gh pr create --fill
```

> In a repository with the Unit 7 pipeline, merging also starts the deployment to AWS. It fails when the AWS resources are deleted. This does not matter for this unit.

## Break it and fix it

Do each case, find the reason with `kubectl`, and then repair it with `kubectl apply -f k8s/`.

1. `kubectl set image deployment/app notes-app=notes-app:9.9`
2. `kubectl set env deployment/app PGPASSWORD=wrong`
3. `kubectl patch service app -p '{"spec":{"selector":{"app":"ap"}}}'`
4. `kubectl scale deployment db --replicas=0`

<details>
<summary>Causes</summary>

| Case | What appears | Found with |
| --- | --- | --- |
| 1 | `ErrImagePull` or `ImagePullBackOff`. The old Pods keep running, so the app still works | `kubectl describe pod` |
| 2 | `CrashLoopBackOff` in the new Pod: `password authentication failed` | `kubectl logs <pod>` |
| 3 | Pods are fine, but the Service does not answer | `kubectl get endpointslices` |
| 4 | `/health` works, `/ready` answers `503` | `kubectl get deployments`: `db 0/0` |

In cases 1 and 2, Kubernetes keeps the old Pods until the new ones work. Unit 10 explains this in detail.

</details>

## Clean up

Keep the namespace for Unit 10, and stop the cluster to free memory:

```bash
minikube stop
```

To remove everything instead: `minikube delete`.

## Checklist

- [ ] Two copies of the app and one database are running
- [ ] `/about` shows different hosts through the Service
- [ ] A note survives the deletion of the database Pod
- [ ] The whole app can be created from the folder `k8s/`
- [ ] The app does not run as root
- [ ] The reasons of all four problems were found with `kubectl`

## What is still missing

| Missing | Solved in Unit 10 |
| --- | --- |
| The password is in a file | Secrets |
| Kubernetes does not know when the app is ready | Health checks |
| The number of copies is fixed | Automatic scaling |
| Updates without a single error | Rolling updates |
