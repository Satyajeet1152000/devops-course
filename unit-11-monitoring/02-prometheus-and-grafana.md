# 2. Prometheus and Grafana

| Tool | Job |
| --- | --- |
| **Prometheus** | Collects metrics every few seconds, stores them and answers questions |
| **Grafana** | Draws the answers as charts |
| **Exporter** | Creates metrics for something that has none itself, such as Linux |

```text
notes-app /metrics ◄──┐
                      ├── Prometheus ◄── Grafana ◄── browser
node-exporter      ◄──┘   (stores)       (shows)
(Linux: CPU, memory, disk)
```

Prometheus **fetches** the metrics itself. This is called *scraping*. An advantage: if a service does not answer, Prometheus notices it at once.

## Step 1: Start the tools

```bash
cd ~/notes-app
mkdir -p monitoring/grafana/provisioning/datasources
```

`monitoring/prometheus.yml`:

```yaml
global:
  scrape_interval: 5s
  scrape_timeout: 4s
  evaluation_interval: 5s

scrape_configs:
  - job_name: notes-app
    static_configs:
      - targets: ["app:3000"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
```

Five seconds are good for learning, because changes appear quickly. Real systems often use 15 to 60 seconds.

Grafana should know Prometheus from the start. `monitoring/grafana/provisioning/datasources/prometheus.yaml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 5s
```

`compose.monitoring.yaml` adds the tools to the existing `compose.yaml`:

```yaml
services:
  app:
    networks: [monitoring]

  prometheus:
    image: prom/prometheus:v3.17.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=7d
      - --web.enable-lifecycle
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports: ["127.0.0.1:9090:9090"]
    networks: [monitoring]
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.13.1
    command: ["--path.rootfs=/host"]
    volumes: ["/:/host:ro"]
    pid: host
    networks: [monitoring]
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.4.1
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:?Set GRAFANA_PASSWORD in .env}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    ports: ["127.0.0.1:3001:3000"]
    networks: [monitoring]
    restart: unless-stopped

networks:
  monitoring:

volumes:
  prometheus-data:
  grafana-data:
```

- The app joins the network `monitoring` **in addition** to its other networks. Compose merges both files.
- `127.0.0.1:` makes the pages reachable only from the same computer. Prometheus has no login.
- On a Mac or Windows, `node-exporter` shows the small Linux machine in which Docker runs, and not the laptop itself.

Tell Compose to always use both files, by adding one line to `.env`:

```bash
echo 'COMPOSE_FILE=compose.yaml:compose.monitoring.yaml' >> .env
docker compose config --services
docker compose up -d --wait
```

> The pipeline from Unit 5 is not affected, because `.env` is not in Git.

Open **http://localhost:9090/targets**. All three jobs should be **UP**.

## Step 2: Create traffic

Charts without traffic are empty. `traffic.sh`:

```bash
#!/usr/bin/env bash
# Sends a mix of requests until Ctrl+C is pressed
url="${1:-http://localhost:8080}"

post() {
  curl -s -m 5 -o /dev/null -X POST "$url/notes" \
    -H "Content-Type: application/json" -d "$1"
}

echo "Sending requests to $url, stop with Ctrl+C"
while true; do
  for _ in 1 2 3 4 5; do
    curl -s -m 5 -o /dev/null "$url/notes" &
  done
  case $((RANDOM % 10)) in
    0) post '{"text":"note from traffic.sh"}' & ;;
    1) post '{}' & ;;
    2) curl -s -m 5 -o /dev/null "$url/not-there" & ;;
  esac
  sleep 0.5
done
```

Start it in its own terminal and let it run:

```bash
bash traffic.sh
```

## Step 3: Ask questions with PromQL

**PromQL** is the language of Prometheus. Open **http://localhost:9090/query**, enter a query, and look at the tabs *Table* and *Graph*.

**1. Select**

```text
up
```

`up` is created by Prometheus itself: `1` means that the target answered, `0` that it did not.

```text
notes_created_total
http_request_duration_seconds_count
http_request_duration_seconds_count{route="/notes", method="GET"}
http_request_duration_seconds_count{status=~"4.."}
```

`=~` compares with a pattern: `4..` fits 400, 404 and so on.

**2. Counters need `rate`**

`http_request_duration_seconds_count` only grows. The total number since the start is not interesting; the speed is:

```text
rate(http_request_duration_seconds_count[1m])
```

This is the number of requests **per second**, calculated from the last minute. `rate` also handles restarts, after which a counter begins at 0 again.

**3. Combine with `sum`**

```text
sum(rate(http_request_duration_seconds_count[1m]))
sum by (route) (rate(http_request_duration_seconds_count[1m]))
sum by (status) (rate(http_request_duration_seconds_count[1m]))
```

With several copies of the app, `sum` adds them all.

**4. The golden signals**

| Signal | Query |
| --- | --- |
| Traffic | `sum(rate(http_request_duration_seconds_count[1m]))` |
| Errors | see below |
| Latency | see below |
| Saturation | `http_requests_in_progress` |

Share of failed requests, from 0 to 1:

```text
(sum(rate(http_request_duration_seconds_count{status=~"5.."}[1m])) or vector(0))
/ sum(rate(http_request_duration_seconds_count[1m]))
```

Without a single error, the first part finds nothing at all. `or vector(0)` turns this into a zero.

95% of the requests are faster than:

```text
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))
```

The label `le` contains the borders of the buckets and must be kept. The result is an estimate, and its accuracy depends on the buckets.

**5. The machine**

```text
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[1m]))
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes
node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}
```

These show the CPU use, the share of free memory and the share of free disk space.

### Watch a failure

```bash
docker compose stop db
```

Wait half a minute and repeat the queries for errors and for `notes_database_up`. Then:

```bash
docker compose start db
```

## Step 4: First chart in Grafana

1. Open **http://localhost:3001**, and sign in as `admin` with the password from `.env`.
2. Open **Explore** in the menu. Prometheus is already selected.
3. Switch from *Builder* to *Code*, and enter:

```text
sum by (status) (rate(http_request_duration_seconds_count[$__rate_interval]))
```

4. Click **Run query**.

`$__rate_interval` is a Grafana variable. It chooses a fitting time for `rate`, depending on the zoom. It works only in Grafana, not in Prometheus.

The next note builds a complete dashboard.

## Other ways to monitor

| Tool | Idea |
| --- | --- |
| **CloudWatch** | Built into AWS, used in Unit 7 |
| **Grafana Cloud, Datadog, New Relic** | Ready-made services, paid by amount |
| **Grafana Loki** | Collects logs and shows them in Grafana next to the metrics |

## Optional: the same on Kubernetes

**Helm** installs complete packages, called *charts*. The chart `kube-prometheus-stack` contains Prometheus, Grafana, Alertmanager and many finished dashboards.

It needs memory. Use a cluster with at least 6 GB:

```bash
brew install helm                       # Ubuntu: sudo snap install helm --classic
minikube start --memory=6g

helm install monitoring \
  oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  --version 96.11.0 --namespace monitoring --create-namespace --wait --timeout 10m
kubectl get pods -n monitoring
```

> `--memory` works only when a cluster is created. For an existing one, use `minikube delete` first. All data in it is lost.

Open Grafana. The user is `admin`:

```bash
kubectl get secret monitoring-grafana -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 --decode; echo
kubectl port-forward -n monitoring service/monitoring-grafana 3002:80
```

The dashboards under *Kubernetes / Compute Resources* show CPU and memory for every Pod.

For the metrics of `notes-app`, build version 4.0, deploy it with `deploy-k8s.sh` from Unit 10, and give the port of the Service `app` a name:

```yaml
  ports:
    - name: http
      port: 80
      targetPort: 3000
```

The Service itself also needs a label, `metadata.labels.app: app`. Then a **ServiceMonitor** tells Prometheus where to look:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: notes-app
  namespace: notes
  labels:
    release: monitoring
spec:
  selector:
    matchLabels:
      app: app
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

The label `release: monitoring` is important. Without it, this installation ignores the ServiceMonitor.

Clean up with `helm uninstall monitoring -n monitoring`.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| Target is `DOWN`: `no such host` | The app is not in the same network, or is not running | `docker compose ps`, check `networks` |
| Target is `DOWN`: `404 Not Found` | The app has no `/metrics`, or the image is old | `docker compose up -d --build` |
| `Empty query result` | Spelling, or no traffic in the time range | Start `traffic.sh`, begin with the plain metric name |
| `port is already allocated` | Another program uses 9090 or 3001 | Change the left number in `ports` |
| Prometheus restarts all the time | Mistake in `prometheus.yml` | `docker compose logs prometheus` |
| The Grafana password is refused | It was set at the first start and is stored in the volume | `docker compose exec grafana grafana cli admin reset-admin-password <new>` |

## Practice

1. Write a query for the number of notes saved per minute.
2. Which route gets the most requests per second?
3. Why is `rate(http_requests_in_progress[1m])` wrong?
4. How much memory does the Node.js process use? Look for a metric that begins with `process_`.

<details>
<summary>Answers</summary>

1. `rate(notes_created_total[1m]) * 60`
2. `topk(1, sum by (route) (rate(http_request_duration_seconds_count[1m])))`
3. It is a gauge. `rate` is only for counters. Use the value itself, or `max_over_time(http_requests_in_progress[1m])`.
4. `process_resident_memory_bytes{job="notes-app"}`

</details>

## Summary

- Prometheus fetches metrics from its targets and stores them.
- Use `rate` for counters, `sum` to combine, and `histogram_quantile` for percentiles.
- Exporters add metrics for machines and other software.
- Grafana shows the answers and gets its settings from files.

**Next:** [Dashboards and alerts](03-dashboards-and-alerts.md)
