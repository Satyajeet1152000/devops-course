# 5. Practice Project: Scaling, Updates and Rollback

**Goal:** `notes-app` survives load, broken versions and lost Pods. One script brings a new version into the cluster and goes back by itself when it fails.

```text
deploy.sh 3.2 ──► build ──► load into Minikube ──► apply ──► healthy? ──► done
                                                               └── no ──► rollback
```

## Step 1: Compare the files

The earlier notes of this unit changed the files in small steps. This is the complete result.

`k8s/app.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: app
      containers:
        - name: notes-app
          image: notes-app
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-login
                  key: password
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
          resources:
            requests:
              cpu: 100m
              memory: 96Mi
            limits:
              memory: 256Mi
          lifecycle:
            preStop:
              sleep:
                seconds: 5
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
spec:
  selector:
    app: app
  ports:
    - port: 80
      targetPort: 3000
```

`k8s/db.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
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
              valueFrom:
                secretKeyRef:
                  name: db-login
                  key: password
          readinessProbe:
            exec:
              command: ["pg_isready", "-h", "127.0.0.1", "-U", "notes", "-d", "notes"]
            periodSeconds: 5
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 512Mi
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
spec:
  selector:
    app: db
  ports:
    - port: 5432
```

The lines `namespace: notes` and the image tag are missing on purpose. They now come from **one** place, `k8s/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: notes

resources:
  - namespace.yaml
  - config.yaml
  - db.yaml
  - app.yaml
  - hpa.yaml
  - pdb.yaml

images:
  - name: notes-app
    newTag: "3.1"
```

Remove `namespace: notes` from `config.yaml`, `hpa.yaml` and `pdb.yaml` too. The quotes around `"3.1"` keep it a text.

Check the result without a cluster:

```bash
cd ~/notes-app
kubectl kustomize k8s | grep -E "^kind|image:|namespace:"
```

Every object has the namespace, and the image is `notes-app:3.1`.

> From now on, use `kubectl apply -k k8s` instead of `kubectl apply -f k8s/`.

## Step 2: The deployment script

`deploy-k8s.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

version="${1:?Usage: deploy-k8s.sh <version>}"
file="k8s/kustomization.yaml"
old="$(sed -n 's/^ *newTag: *"\(.*\)"/\1/p' "$file")"

if [[ "$(kubectl config current-context)" != "minikube" ]]; then
  echo "The current cluster is not Minikube. Stopping." >&2
  exit 1
fi

set_version() {
  sed "s/^\( *newTag: \).*/\1\"$1\"/" "$file" > "$file.new"
  mv "$file.new" "$file"
}

echo "Building notes-app:$version (current version: $old)"
docker build --quiet --build-arg APP_VERSION="$version" -t "notes-app:$version" .
minikube image load "notes-app:$version"

set_version "$version"
kubectl apply -k k8s

if kubectl rollout status deployment/app -n notes --timeout=150s; then
  echo "Version $version is running"
  exit 0
fi

echo "Version $version does not work. Going back to $old" >&2
kubectl logs -n notes -l app=app --tail=5 --prefix >&2 || true
set_version "$old"
kubectl apply -k k8s
kubectl rollout status deployment/app -n notes --timeout=150s
exit 1
```

| Part | Reason |
| --- | --- |
| Check of the context | The script cannot hit a real cluster by mistake |
| The version is written into the file | Git shows which version should run |
| `apply` with the old version instead of `rollout undo` | Cluster **and** file go back together |
| `exit 1` | A pipeline notices the failure |

## Step 3: Start from zero

This tests whether everything needed is really in the files:

```bash
minikube start
minikube addons enable metrics-server
kubectl delete namespace notes --ignore-not-found

kubectl create namespace notes
kubectl create secret generic db-login -n notes \
  --from-literal=password="$(openssl rand -hex 16)"

bash deploy-k8s.sh 3.1
kubectl config set-context --current --namespace=notes
kubectl get all
```

`kubectl apply` may warn that the namespace was created by another command. It adds the missing information by itself.

Create two notes, using `kubectl port-forward service/app 8080:80` in another terminal:

```bash
for text in first second; do
  curl -X POST http://localhost:8080/notes \
    -H "Content-Type: application/json" -d "{\"text\":\"$text\"}"
done
```

## Step 4: An update under load

Use `load.yaml` from [Scaling](03-scaling.md) and `checker.yaml` from [Rolling updates](04-rolling-updates-and-rollback.md):

```bash
kubectl apply -f load.yaml -f checker.yaml
kubectl get hpa app --watch
```

Wait until there are more than two copies. Then, in another terminal:

```bash
bash deploy-k8s.sh 3.2
kubectl logs checker --tail=3
```

The result should contain `"version":"3.2"` and `failed=0`. If the laptop is very busy, a few timeouts are possible; reduce the copies of `load` in this case.

```bash
kubectl delete -f load.yaml
git add . && git commit -m "Version 3.2"
```

## Step 5: A broken version

Build in a mistake that the unit tests would not notice. In `store.js`, change the table name in the line with `ping`:

```js
    ping: () => pool.query("SELECT 1 FROM wrong_table"),
```

```bash
bash deploy-k8s.sh 3.3
echo "exit code: $?"
kubectl logs checker --tail=2
git diff k8s/kustomization.yaml
```

- The rollout stops at the first new Pod, because `/ready` answers `503`.
- After at most 150 seconds, the script goes back and ends with code `1`.
- The checker still shows `failed=0`.
- `git diff` shows nothing, because the file contains `3.2` again.

Remove the mistake:

```bash
git restore store.js
```

## Step 6: Attack the app

Keep the checker running, and look at it after every case.

| Case | Command | Expected |
| --- | --- | --- |
| 1 | `kubectl delete pod <name>` with the name of one app Pod | `failed` does not grow |
| 2 | `kubectl exec deployment/app -- kill 1` | The container restarts, `RESTARTS` is 1. A few failures are possible |
| 3 | `kubectl delete pod -l app=db` | `/about` keeps working, `/notes` fails for some seconds |
| 4 | `minikube node add`, then `kubectl rollout restart deployment/app` | The copies run on two nodes |

For case 4, load the image again first, so that the second node has it too: `minikube image load notes-app:3.2`. Remove the node afterwards with `minikube node delete m02`.

<details>
<summary>Why are failures possible in case 2, but not in case 1?</summary>

In case 1, Kubernetes knows about the deletion in advance: it removes the Pod from the Service, waits for `preStop`, and stops the app gently. In case 2, the app stops without a warning. Requests that arrive before the next readiness check fail. Several copies reduce the damage, but only the client can repeat a failed request.

</details>

## Step 7: Check the manifests in the pipeline

Add this job to `.github/workflows/ci.yml`, below `test`:

```yaml
  manifests:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Check the Kubernetes files
        run: |
          kubectl kustomize k8s \
            | docker run --rm -i ghcr.io/yannh/kubeconform:v0.8.0 -strict -summary
```

`kubectl` is already installed on GitHub's Ubuntu runners.

```bash
kubectl delete -f checker.yaml
git add . && git commit -m "Check Kubernetes files in the pipeline"
git push
gh pr checks --watch
```

## From Minikube to AWS

The same folder also works on EKS. Only a few things change:

| Topic | Minikube | EKS |
| --- | --- | --- |
| Image | `minikube image load` | ECR, with the full image name in `kustomization.yaml` (`newName`) |
| Address for visitors | `port-forward` | Service of type `LoadBalancer`, or Gateway API |
| Database | Pod with a volume | RDS from Unit 7 |
| Secret | By hand | External Secrets with Parameter Store |
| Cluster | `minikube start` | Terraform |
| Cost | None | **More than 70 USD per month** |

EKS is not needed for this course. If it is tried anyway, set a budget first and delete the cluster on the same day.

## Extra challenges

1. Add a **CronJob** that runs `pg_dump` every night and writes the file to a second volume.
2. Run the deployment inside GitHub Actions: `minikube start` works on the standard runners.
3. Install Argo CD on Minikube, and let it deploy the folder `k8s` from GitHub.
4. Add a **NetworkPolicy** that allows only app Pods to reach the database. Minikube needs `--cni=calico` for this.

<details>
<summary>Hint for 1</summary>

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:18-alpine
              command: ["sh", "-c", "pg_dump -h db -U notes notes > /backup/notes-$(date +%F).sql"]
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: db-login
                      key: password
              volumeMounts:
                - name: backup
                  mountPath: /backup
          volumes:
            - name: backup
              persistentVolumeClaim:
                claimName: db-backup
```

Test it without waiting for the night: `kubectl create job --from=cronjob/db-backup test-backup`

</details>

## Clean up

```bash
minikube stop
```

`minikube delete` removes the cluster with all data. Unit 11 uses Docker Compose for its main part and Minikube for an optional part.

## Checklist

- [ ] No password is in Git
- [ ] The app does not restart when the database is away
- [ ] The number of copies grows under load and shrinks afterwards
- [ ] An update runs with `failed=0`
- [ ] A broken version never reaches visitors, and the script goes back by itself
- [ ] Cluster and Git contain the same version
- [ ] The pipeline checks the manifests
