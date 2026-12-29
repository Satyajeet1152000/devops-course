# 4. Rolling Updates and Rollback

In Units 3 to 7, every update caused a short interruption, because the old container stopped before the new one started. A **rolling update** replaces the copies one after the other:

```text
start     [v1] [v1]
          [v1] [v1] [v2 starting]
          [v1] [v1] [v2 ready]      ◄── only now is an old one stopped
          [v1] [v2]
          [v1] [v2] [v2 starting]
end       [v2] [v2]
```

At every moment, at least two copies answer requests.

## Part 1: A first update

```bash
kubectl create namespace update-demo
kubectl config set-context --current --namespace=update-demo

kubectl create deployment web --image=nginx:1.29-alpine --replicas=3
kubectl rollout status deployment/web

kubectl set image deployment/web nginx=nginx:1.30-alpine
kubectl rollout status deployment/web
```

```text
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

```bash
kubectl get replicasets
```

```text
NAME             DESIRED   CURRENT   READY   AGE
web-6d4cf56db6   0         0         0       60s
web-7c5ddbdf54   3         3         3       20s
```

The old ReplicaSet stays with 0 Pods. This makes a fast way back possible.

### Rollback

```bash
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

```text
nginx:1.29-alpine
```

`--to-revision=2` goes to a certain version. By default, Kubernetes remembers the last 10.

### A broken update stops by itself

```bash
kubectl set image deployment/web nginx=nginx:9.99
kubectl rollout status deployment/web --timeout=30s
kubectl get pods
```

```text
NAME                   READY   STATUS             RESTARTS   AGE
web-6d4cf56db6-2m9wr   1/1     Running            0          2m
web-6d4cf56db6-hx7tk   1/1     Running            0          2m
web-6d4cf56db6-p5vzn   1/1     Running            0          2m
web-84f7b5c9d8-lq4js   0/1     ImagePullBackOff   0          30s
```

All three old copies are still running. The website works, although the update is broken. Go back:

```bash
kubectl rollout undo deployment/web
kubectl delete namespace update-demo
```

## Part 2: `notes-app` without a single failed request

A rolling update is only as good as its health check. Without a readiness check, Kubernetes counts a Pod as ready as soon as its process has started, and visitors reach an app that is still starting. This was solved in [Health checks](02-health-checks.md).

Add these parts to the Deployment in `k8s/app.yaml`:

```yaml
spec:
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
```

And to the container, next to `resources`:

```yaml
          lifecycle:
            preStop:
              sleep:
                seconds: 5
```

| Setting | Meaning |
| --- | --- |
| `maxUnavailable: 0` | Never have fewer copies than wanted |
| `maxSurge: 1` | One extra copy is allowed during the update |
| `minReadySeconds: 5` | A new copy must stay healthy for 5 seconds before it counts |
| `progressDeadlineSeconds` | After this time without progress, the update is marked as failed |
| `preStop` | Wait 5 seconds before the app gets the stop signal |

### Why is `preStop` needed?

When a Pod is deleted, two things happen **at the same time**:

```text
Pod is deleted ──┬──► the app gets SIGTERM and stops
                 └──► the Service removes the Pod from its list (takes a moment)
```

If the app stops first, some requests still arrive at a closed door. The 5 seconds give the Service time to remove the Pod. After that, `notes-app` finishes its current requests and stops, which was built in Unit 4 with `server.close`.

Kubernetes waits 30 seconds in total (`terminationGracePeriodSeconds`). After that, it stops the container by force.

```bash
kubectl config set-context --current --namespace=notes
kubectl apply -f k8s/
kubectl rollout status deployment/app
```

### Measure it

This Pod sends requests all the time and counts the failures. `checker.yaml`, outside the folder `k8s`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: checker
  namespace: notes
spec:
  restartPolicy: Never
  terminationGracePeriodSeconds: 1
  containers:
    - name: checker
      image: busybox:1.37
      command:
        - sh
        - -c
        - |
          ok=0; failed=0
          while true; do
            if answer="$(wget -q -T 2 -O - http://app/about)"; then
              ok=$((ok + 1))
            else
              failed=$((failed + 1))
            fi
            echo "ok=$ok failed=$failed $answer"
            sleep 0.2
          done
```

```bash
kubectl apply -f checker.yaml
kubectl logs -f checker
```

In a second terminal, build version 3.1 and update:

```bash
cd ~/notes-app
docker build --build-arg APP_VERSION=3.1 -t notes-app:3.1 .
minikube image load notes-app:3.1
sed -i.bak 's/notes-app:3.0/notes-app:3.1/' k8s/app.yaml && rm k8s/app.yaml.bak
kubectl apply -f k8s/
kubectl rollout status deployment/app
```

The first terminal shows the change:

```text
ok=61 failed=0 {"app":"notes-app","version":"3.0","host":"app-6f7c9d8b5c-2kq8n"}
ok=62 failed=0 {"app":"notes-app","version":"3.1","host":"app-7b9d4c6f88-x5kzp"}
ok=63 failed=0 {"app":"notes-app","version":"3.0","host":"app-6f7c9d8b5c-pm4xz"}
...
ok=120 failed=0 {"app":"notes-app","version":"3.1","host":"app-7b9d4c6f88-qq8rn"}
```

`failed=0`: the update was invisible to visitors.

> For a while, **both versions run at the same time**. This has consequences, as the next part shows.

Repeat it without `preStop` and with `maxUnavailable: 1` to compare. Then put both settings back.

## Part 3: Changes to the database

Version 2 renames the column `text` to `content`. During the update, version 1 still runs and asks for `text`. It fails. A rollback fails too.

The solution is several small steps, called **expand and contract**:

| Step | Change | Old version still works? |
| --- | --- | --- |
| 1 | Add the new column `content`, keep `text` | Yes |
| 2 | New app version: write both, read the new one | Yes |
| 3 | Copy the old data into the new column | Yes |
| 4 | Later, when nobody uses it any more: remove `text` | – |

The rule: **the database must always fit the current version and the version before.**

## Part 4: Rollback for `notes-app`

An update with a mistake that the readiness check notices:

```bash
kubectl set env deployment/app PGHOST=wrong-name
kubectl rollout status deployment/app --timeout=60s
kubectl get pods
kubectl logs -l app=app --tail=2 --prefix
```

The new Pod never becomes ready. The old copies keep working, and the checker still shows `failed=0`.

```bash
kubectl rollout undo deployment/app
kubectl rollout status deployment/app
```

### Cluster and Git must match

`rollout undo` changes only the cluster. The file in Git still contains the broken version, and the next `kubectl apply` brings it back.

| Situation | Way |
| --- | --- |
| Emergency | `kubectl rollout undo`, then correct Git |
| Normal | `git revert`, then `kubectl apply` |

Large teams use **GitOps** tools such as **Argo CD**. They compare Git and cluster all the time, and a `git revert` is enough for a rollback.

```bash
kubectl delete -f checker.yaml
kubectl diff -f k8s/ && echo "Cluster and files match"
git add k8s && git commit -m "Update without interruption, version 3.1"
```

## Other strategies

| Strategy | Idea | Use |
| --- | --- | --- |
| **Rolling update** | One copy after the other | Normal case |
| **Recreate** | Stop all, then start all | Two versions must never run together, such as with a database |
| **Blue-green** | Start the complete new version, then switch all visitors at once | A very fast way back |
| **Canary** | First 5% of the visitors get the new version | Large apps with good monitoring |

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| Errors during the update | No readiness check, or no `preStop` | Add both |
| `exceeded its progress deadline` | New Pods do not become ready | `kubectl describe pod`, `kubectl logs` |
| `apply` changes nothing, although the image is new | The tag is the same, such as `latest` | Use a new tag for every version |
| `rollout undo` does not help | The database was changed | Expand and contract |
| `ErrImageNeverPull` or `ImagePullBackOff` on Minikube | The image was not loaded | `minikube image load` |

## Practice

1. A Deployment has 4 copies, `maxUnavailable: 1` and `maxSurge: 1`. How many copies run at least and at most during the update?
2. Why is the tag `latest` a problem for a rollback?
3. A new version starts well but shows wrong prices. Does the rolling update stop? What helps?
4. Which strategy fits the database Deployment `db`, and why?

<details>
<summary>Answers</summary>

1. At least 3 and at most 5.
2. The old and the new version have the same name. `rollout undo` would use `latest` again, which is the new image.
3. No. The health check knows only whether the app answers. Tests in the pipeline, monitoring and a canary help.
4. `Recreate`. Two PostgreSQL servers must not use the same files.

</details>

## Summary

- Rolling updates start new copies before stopping old ones.
- A readiness check, `maxUnavailable: 0` and `preStop` avoid failed requests.
- `kubectl rollout undo` is the fast way back, and Git has to be corrected afterwards.
- Old and new version run together for a while, so the database must fit both.

**Next:** [Practice project](05-practice-project.md)
