# 1. ConfigMaps and Secrets

The same image should run everywhere: on the laptop, in tests and for real visitors. Only the **settings** differ, so they are kept outside the image.

| Object | For | Example |
| --- | --- | --- |
| **ConfigMap** | Normal settings | Database host, colour, log level |
| **Secret** | Sensitive values | Passwords, tokens |

```bash
minikube start
kubectl create namespace config-demo
kubectl config set-context --current --namespace=config-demo
mkdir -p ~/k8s-config && cd ~/k8s-config
```

## Part 1: ConfigMaps

`config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop
data:
  COLOR: blue
  MAX_ITEMS: "20"
  index.html: |
    <h1>Welcome to the shop</h1>
```

Values are always text, so numbers need quotes. `|` starts a text with several lines, which is useful for whole files.

`shop.yaml` uses the ConfigMap in both possible ways:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      containers:
        - name: web
          image: nginx:1.30-alpine
          env:                               # way 1: environment variables
            - name: COLOR
              valueFrom:
                configMapKeyRef:
                  name: shop
                  key: COLOR
            - name: MAX_ITEMS
              valueFrom:
                configMapKeyRef:
                  name: shop
                  key: MAX_ITEMS
          volumeMounts:                      # way 2: files
            - name: pages
              mountPath: /usr/share/nginx/html
      volumes:
        - name: pages
          configMap:
            name: shop
            items:
              - key: index.html
                path: index.html
```

```bash
kubectl apply -f config.yaml -f shop.yaml
kubectl rollout status deployment/shop
kubectl exec deployment/shop -- printenv COLOR MAX_ITEMS
kubectl exec deployment/shop -- curl -s http://localhost
```

```text
blue
20
<h1>Welcome to the shop</h1>
```

When **all** entries should become environment variables, `envFrom` is shorter:

```yaml
envFrom:
  - configMapRef:
      name: app-config
```

### Changing a ConfigMap

Change `blue` to `green` and the heading to `Summer sale` in `config.yaml`:

```bash
kubectl apply -f config.yaml
sleep 90
kubectl exec deployment/shop -- curl -s http://localhost
kubectl exec deployment/shop -- printenv COLOR
```

```text
<h1>Summer sale</h1>
blue
```

| Used as | After a change |
| --- | --- |
| File | Updated in the running container after about a minute |
| Environment variable | **Not updated.** Variables are set only when the container starts |

Restart the Pods to get the new variables:

```bash
kubectl rollout restart deployment/shop
kubectl rollout status deployment/shop
kubectl exec deployment/shop -- printenv COLOR
```

```text
green
```

*"The setting was changed, but nothing happens"* is nearly always this case.

## Part 2: Secrets

```bash
kubectl create secret generic shop-login \
  --from-literal=username=shop \
  --from-literal=password="$(openssl rand -hex 16)"

kubectl get secret shop-login
kubectl describe secret shop-login
```

```text
Data
====
password:  32 bytes
username:  4 bytes
```

`describe` does not show the values. But this does not mean that they are protected:

```bash
kubectl get secret shop-login -o jsonpath='{.data.password}' | base64 --decode; echo
```

> **⚠️ Base64 is not encryption.** It is only another way of writing. Everyone who may read the Secret can read the password.

| What Secrets offer | What they do not offer |
| --- | --- |
| Separate rights: who may read Secrets? | Encryption by themselves; the cluster must be set up for it (EKS does this by default) |
| Values do not appear in `describe` or in the Deployment | Protection from people who may start Pods in the namespace |

### Use a Secret

As an environment variable:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: shop-login
        key: password
```

As files, one for each key:

```yaml
volumeMounts:
  - name: login
    mountPath: /run/secrets/shop
    readOnly: true
volumes:
  - name: login
    secret:
      secretName: shop-login
```

Files are a little safer. Environment variables are passed on to every program that the app starts, and some tools print them in error reports.

### Secrets and Git

A Secret as YAML in Git is the same as a password in Git. Common solutions:

| Way | Idea |
| --- | --- |
| Create it by hand, as above | Fine for learning |
| **External Secrets Operator** | Copies values from AWS Parameter Store or Secrets Manager into the cluster |
| **Sealed Secrets** | Stores an encrypted version in Git that only the cluster can read |

## Part 3: Update `notes-app`

In Unit 9, the password `local-only` was written in two files. Now the settings go into a ConfigMap and the password into a Secret.

```bash
cd ~/notes-app
git switch kubernetes
kubectl config set-context --current --namespace=notes
```

`k8s/config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: notes
data:
  PORT: "3000"
  PGHOST: db
  PGUSER: notes
  PGDATABASE: notes
```

In `k8s/app.yaml`, replace the whole `env` part:

```yaml
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-login
                  key: password
```

In `k8s/db.yaml`, replace only the entry `POSTGRES_PASSWORD`:

```yaml
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-login
                  key: password
```

Create the Secret with a new password, and apply everything:

```bash
password="$(openssl rand -hex 16)"
kubectl create secret generic db-login -n notes --from-literal=password="$password"
kubectl apply -f k8s/
kubectl rollout status deployment/db
kubectl get pods
```

The new app Pods end in `CrashLoopBackOff`:

```bash
kubectl logs -l app=app --tail=3 --prefix
```

```text
Could not start: password authentication failed for user "notes"
```

PostgreSQL reads `POSTGRES_PASSWORD` only when it creates an **empty** database. The volume still contains the old password. Change it inside the database:

```bash
kubectl exec deployment/db -- psql -U notes -d notes \
  -c "ALTER USER notes PASSWORD '$password'"
kubectl rollout restart deployment/app
kubectl rollout status deployment/app
```

All notes are still there. Check that no password is left in the files:

```bash
grep -rn "local-only" k8s/ || echo "clean"
git add k8s && git commit -m "Move settings to a ConfigMap and a Secret"
```

The Secret is **not** in Git. After deleting the namespace, it has to be created again.

## Common errors

| Status or error | Reason | Fix |
| --- | --- | --- |
| `CreateContainerConfigError` | The ConfigMap, the Secret or the key does not exist | `kubectl describe pod`, check names and namespace |
| `cannot unmarshal number` | Number without quotes in `data` | Add quotes |
| Old value in the app | Environment variables are set at the start | `kubectl rollout restart` |
| Pod stays in `ContainerCreating` | A Secret or ConfigMap for a **volume** is missing | `kubectl describe pod` |
| Login fails, although the password looks right | A line break was saved with it | Use `--from-literal` or `echo -n` |

ConfigMaps and Secrets work only in their own namespace.

## Practice

1. Create a ConfigMap from an existing file `nginx.conf` with one command.
2. A Pod shows `CreateContainerConfigError`. Which command shows the reason?
3. Where should these go: log level, API token, database name, private TLS key?
4. Show the names of all keys in the Secret `db-login`, without the values.

<details>
<summary>Answers</summary>

1. `kubectl create configmap nginx --from-file=nginx.conf`
2. `kubectl describe pod <name>`. The events name the missing object or key.
3. ConfigMap, Secret, ConfigMap, Secret.
4. `kubectl describe secret db-login -n notes`

</details>

## Clean up

```bash
kubectl delete namespace config-demo
```

## Summary

- Settings belong in ConfigMaps, and sensitive values in Secrets.
- Files are updated in running containers; environment variables need a restart.
- Base64 is not protection. Limit who may read Secrets, and keep them out of Git.

**Next:** [Health checks](02-health-checks.md)
