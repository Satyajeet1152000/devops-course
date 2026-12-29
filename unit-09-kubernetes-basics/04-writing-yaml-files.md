# 4. Writing YAML Files

Kubernetes objects are described in YAML files, called **manifests**. They belong in Git, next to the code. Commands such as `kubectl create deployment` are good for a quick test, but nobody can see later what was typed.

## YAML in five minutes

YAML appeared already in Compose and GitHub Actions. The same data in JSON:

```yaml
name: web
replicas: 3
public: true
labels:
  app: web
ports:
  - 80
  - 443
containers:
  - name: nginx
    image: nginx:1.30-alpine
```

```json
{
  "name": "web",
  "replicas": 3,
  "public": true,
  "labels": { "app": "web" },
  "ports": [80, 443],
  "containers": [{ "name": "nginx", "image": "nginx:1.30-alpine" }]
}
```

| Rule | Example |
| --- | --- |
| Spaces show what belongs together. **Tabs are not allowed** | Two spaces per level |
| `-` starts a list entry | `- name: nginx` |
| A space must follow the colon | `app: web`, not `app:web` |
| Quotes make a text | `"3000"` is text, `3000` is a number |
| `#` starts a comment | `# only for tests` |
| `---` separates several objects in one file | |

### Quotes matter

Environment variables in Kubernetes must be text:

```yaml
env:
  - name: PORT
    value: "3000"       # correct
  - name: DEBUG
    value: "true"       # correct
```

Without quotes, Kubernetes refuses the file:

```text
json: cannot unmarshal number into Go struct field EnvVar.spec.template.spec.containers.env.value of type string
```

## The four main fields

Every manifest has the same shape:

```yaml
apiVersion: apps/v1        # version of this kind
kind: Deployment           # what it is
metadata:                  # name, namespace, labels
  name: web
spec:                      # the wanted state
  replicas: 2
```

| Kind | `apiVersion` |
| --- | --- |
| Pod, Service, ConfigMap, Secret, Namespace, PersistentVolumeClaim | `v1` |
| Deployment, StatefulSet | `apps/v1` |
| Job, CronJob | `batch/v1` |
| HorizontalPodAutoscaler | `autoscaling/v2` |

Nobody has to remember this list. The cluster knows it:

```bash
kubectl api-resources | head -n 20
```

## Write a manifest step by step

```bash
mkdir -p ~/k8s-yaml && cd ~/k8s-yaml
```

### 1. Let `kubectl` write the beginning

`--dry-run=client -o yaml` prints the YAML and creates nothing:

```bash
kubectl create deployment web --image=nginx:1.30-alpine --replicas=2 \
  --port=80 --dry-run=client -o yaml > web.yaml
echo "---" >> web.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml >> web.yaml
cat web.yaml
```

Lines such as `status: {}`, `strategy: {}` and `resources: {}` are empty and can be deleted. A clean version of `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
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
      targetPort: 80
```

### 2. Look up fields

`kubectl explain` is the documentation in the terminal:

```bash
kubectl explain deployment.spec
kubectl explain deployment.spec.template.spec.containers.env
kubectl explain service.spec.ports.targetPort
```

```text
KIND:       Service
VERSION:    v1

FIELD: targetPort <IntOrString>

DESCRIPTION:
    Number or name of the port to access on the pods targeted by the service.
    ...
```

It shows the fields of **this** cluster version, so it is more reliable than an old blog post.

### 3. Check before applying

```bash
kubectl apply -f web.yaml --dry-run=server
```

```text
deployment.apps/web created (server dry run)
service/web created (server dry run)
```

The cluster checks everything but saves nothing. Test a typing mistake: write `replica: 2` instead of `replicas: 2`:

```text
Error from server (BadRequest): error when creating "web.yaml": Deployment in version "v1" cannot be
handled as a Deployment: strict decoding error: unknown field "spec.replica"
```

### 4. Apply and compare

```bash
kubectl apply -f web.yaml
```

Change `replicas` to `3` in the file, then:

```bash
kubectl diff -f web.yaml
```

```text
-  replicas: 2
+  replicas: 3
```

`kubectl diff` is similar to `terraform plan`. Then:

```bash
kubectl apply -f web.yaml
```

```text
deployment.apps/web configured
service/web unchanged
```

| Message | Meaning |
| --- | --- |
| `created` | New |
| `configured` | Changed |
| `unchanged` | Nothing to do |

## Labels and selectors

Labels connect objects, and they also help to find things:

```bash
kubectl get pods -l app=web
kubectl get all -l app=web
kubectl get pods --show-labels
```

Three places must match:

```text
Deployment  spec.selector.matchLabels   app: web  ─┐
Deployment  spec.template.metadata.labels app: web ├── the same
Service     spec.selector               app: web  ─┘
```

## Several files

```bash
kubectl apply -f k8s/           # all files in a folder
kubectl delete -f k8s/
```

Useful structure for a project:

```text
k8s/
├── namespace.yaml
├── db.yaml
└── app.yaml
```

### Kustomize: one place for common settings

**Kustomize** is built into `kubectl`. A file `kustomization.yaml` lists the manifests and can change them:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: demo

resources:
  - web.yaml

images:
  - name: nginx
    newTag: 1.31-alpine
```

```bash
kubectl kustomize .            # only show the result
kubectl create namespace demo
kubectl apply -k .             # apply it
kubectl get pods -n demo
```

The namespace and the image version now come from one place, and `web.yaml` was not changed. The Unit 10 project uses this for new versions.

**Helm** is another tool, similar to a package manager. It installs complete apps with one command and is used in Unit 11.

## Typical mistakes

```yaml
spec:
  containers:
  - name: app
    image: notes-app:3.0
    env:
    - name: PORT
      value: 3000            # 1. number instead of text
    ports:
    - containerPort: "3000"  # 2. text instead of a number
  restartpolicy: Always      # 3. wrong capital letter: restartPolicy
```

| Error | Reason |
| --- | --- |
| `cannot unmarshal number into ... of type string` | Quotes are missing |
| `cannot unmarshal string into ... of type int32` | Quotes are too much |
| `unknown field "spec.restartpolicy"` | Spelling; capital letters count |
| `mapping values are not allowed in this context` | Wrong indentation, or a missing quote around text with `: ` |
| `found character that cannot start any token` | A tab in the file |
| `no matches for kind "Deployment" in version "v1"` | Wrong `apiVersion` |

In VS Code, the extension **YAML** from Red Hat marks many of these while typing.

## Check manifests in the pipeline

`kubeconform` checks files without a cluster:

```bash
docker run --rm -v "$PWD:/files:ro" ghcr.io/yannh/kubeconform:v0.8.0 \
  -strict -summary /files/web.yaml
```

```text
Summary: 2 resources found in 1 file - Valid: 2, Invalid: 0, Errors: 0, Skipped: 0
```

## Clean up

```bash
kubectl delete -f web.yaml
kubectl delete namespace demo
```

## Practice

1. Write a manifest for a Deployment `shop` with three copies of `traefik/whoami:v1.11`, and a Service on port 8080 that sends to container port 80.
2. Find and correct the five mistakes:

```text
apiVersion: v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: "2"
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        name: api
          image: nginx:1.30-alpine
          env:
            - name: PORT
              value: 80
```

3. Which command shows all possible fields of a container?

<details>
<summary>Answers</summary>

1. `shop.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.11
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
  ports:
    - port: 8080
      targetPort: 80
```

2. `apiVersion` must be `apps/v1`; `replicas` is a number; the label must be `app: api`; the `-` before `name: api` is missing; `value` needs quotes.
3. `kubectl explain pod.spec.containers`

</details>

## Summary

- Every manifest has `apiVersion`, `kind`, `metadata` and `spec`.
- Let `kubectl` create the beginning, and look up fields with `kubectl explain`.
- Check with `--dry-run=server` and `kubectl diff` before applying.
- Manifests belong in Git.

**Next:** [Common kubectl commands](05-common-kubectl-commands.md)
