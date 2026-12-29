# 3. Dashboards and Alerts

- A **dashboard** helps when somebody is looking.
- An **alert** helps when nobody is looking.

The tools from [Prometheus and Grafana](02-prometheus-and-grafana.md) and `traffic.sh` should be running.

## Part 1: A dashboard by hand

In Grafana, open **Dashboards → New → New dashboard**, and add a visualization with the data source *Prometheus*. Use the *Code* mode for the query.

**Panel 1: Requests**

| Setting | Value |
| --- | --- |
| Query | `sum by (route) (rate(http_request_duration_seconds_count{job="notes-app"}[$__rate_interval]))` |
| Legend | `{{route}}` (choose *Custom*) |
| Title | `Requests per second` |
| Unit | `requests/sec (rps)` |

**Panel 2: Error share.** Choose the visualization *Stat*, the unit *Percent (0.0-1.0)*, and thresholds: green, and red from `0.05`:

```text
(sum(rate(http_request_duration_seconds_count{job="notes-app",status=~"5.."}[$__rate_interval])) or vector(0))
/ sum(rate(http_request_duration_seconds_count{job="notes-app"}[$__rate_interval]))
```

Save the dashboard, and look at both panels while the database is stopped for a minute.

### What makes a good dashboard?

| Good | Bad |
| --- | --- |
| The most important answer at the top left: *does it work?* | 40 charts without an order |
| Titles that everybody understands, with units | `rate(http_req_dur_sec_cnt)` as a title |
| Red only for real problems | Red all the time |
| First what visitors notice, below it the technical details | Only CPU and memory |

## Part 2: The dashboard as a file

A dashboard that was made by clicking exists only in the Grafana volume. Like everything else, it belongs in Git.

`monitoring/grafana/provisioning/dashboards/notes.yaml` tells Grafana where to look:

```yaml
apiVersion: 1

providers:
  - name: notes
    type: file
    options:
      path: /etc/grafana/dashboards
```

`monitoring/grafana/dashboards/notes.json`:

```json
{
  "uid": "notes-app",
  "title": "notes-app",
  "schemaVersion": 41,
  "refresh": "5s",
  "time": { "from": "now-15m", "to": "now" },
  "panels": [
    {
      "id": 1,
      "type": "stat",
      "title": "App",
      "gridPos": { "x": 0, "y": 0, "w": 6, "h": 5 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [{ "refId": "A", "expr": "up{job=\"notes-app\"}" }],
      "fieldConfig": {
        "defaults": {
          "mappings": [
            {
              "type": "value",
              "options": {
                "0": { "text": "DOWN", "color": "red" },
                "1": { "text": "UP", "color": "green" }
              }
            }
          ]
        },
        "overrides": []
      }
    },
    {
      "id": 2,
      "type": "stat",
      "title": "Database",
      "gridPos": { "x": 6, "y": 0, "w": 6, "h": 5 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [{ "refId": "A", "expr": "notes_database_up" }],
      "fieldConfig": {
        "defaults": {
          "mappings": [
            {
              "type": "value",
              "options": {
                "0": { "text": "DOWN", "color": "red" },
                "1": { "text": "UP", "color": "green" }
              }
            }
          ]
        },
        "overrides": []
      }
    },
    {
      "id": 3,
      "type": "stat",
      "title": "Failed requests",
      "gridPos": { "x": 12, "y": 0, "w": 6, "h": 5 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "refId": "A",
          "expr": "(sum(rate(http_request_duration_seconds_count{job=\"notes-app\",status=~\"5..\"}[1m])) or vector(0)) / sum(rate(http_request_duration_seconds_count{job=\"notes-app\"}[1m]))"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "percentunit",
          "decimals": 1,
          "thresholds": {
            "mode": "absolute",
            "steps": [
              { "color": "green", "value": null },
              { "color": "red", "value": 0.05 }
            ]
          }
        },
        "overrides": []
      }
    },
    {
      "id": 4,
      "type": "stat",
      "title": "95% of answers faster than",
      "gridPos": { "x": 18, "y": 0, "w": 6, "h": 5 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "refId": "A",
          "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job=\"notes-app\"}[1m])))"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "s",
          "decimals": 2,
          "thresholds": {
            "mode": "absolute",
            "steps": [
              { "color": "green", "value": null },
              { "color": "red", "value": 1 }
            ]
          }
        },
        "overrides": []
      }
    },
    {
      "id": 5,
      "type": "timeseries",
      "title": "Requests per second by status",
      "gridPos": { "x": 0, "y": 5, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "refId": "A",
          "expr": "sum by (status) (rate(http_request_duration_seconds_count{job=\"notes-app\"}[$__rate_interval]))",
          "legendFormat": "{{status}}"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "reqps" }, "overrides": [] }
    },
    {
      "id": 6,
      "type": "timeseries",
      "title": "Requests in progress",
      "gridPos": { "x": 12, "y": 5, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        { "refId": "A", "expr": "http_requests_in_progress", "legendFormat": "in progress" }
      ],
      "fieldConfig": { "defaults": { "unit": "short" }, "overrides": [] }
    },
    {
      "id": 7,
      "type": "timeseries",
      "title": "Memory of the app",
      "gridPos": { "x": 0, "y": 13, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "refId": "A",
          "expr": "process_resident_memory_bytes{job=\"notes-app\"}",
          "legendFormat": "{{instance}}"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "bytes" }, "overrides": [] }
    },
    {
      "id": 8,
      "type": "timeseries",
      "title": "CPU use of the machine",
      "gridPos": { "x": 12, "y": 13, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "refId": "A",
          "expr": "1 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[$__rate_interval]))",
          "legendFormat": "CPU"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "percentunit", "min": 0, "max": 1 }, "overrides": [] }
    }
  ]
}
```

Nobody writes such a file by hand. The usual way: build the dashboard in the browser, then copy the JSON from **Export** and save it in Git.

In `compose.monitoring.yaml`, add a line to the `volumes` of `grafana`:

```yaml
      - ./monitoring/grafana/dashboards:/etc/grafana/dashboards:ro
```

```bash
docker compose up -d
docker compose restart grafana
```

The dashboard `notes-app` appears under *Dashboards*. After `docker compose down -v`, it returns by itself.

## Part 3: Alert rules

```text
Prometheus ── checks the rules ──► Alertmanager ── groups, waits, mutes ──► email, chat, phone
```

`monitoring/alerts.yml`:

```yaml
groups:
  - name: notes-app
    rules:
      - alert: AppDown
        expr: up{job="notes-app"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "notes-app does not answer"
          runbook: "docs/runbook.md#appdown"

      - alert: DatabaseDown
        expr: notes_database_up == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "notes-app cannot reach its database"
          runbook: "docs/runbook.md#databasedown"

      - alert: HighErrorRate
        expr: |
          sum(rate(http_request_duration_seconds_count{job="notes-app",status=~"5.."}[1m]))
          / sum(rate(http_request_duration_seconds_count{job="notes-app"}[1m])) > 0.05
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $value | humanizePercentage }} of the requests fail"
          runbook: "docs/runbook.md#higherrorrate"

      - alert: SlowRequests
        expr: |
          histogram_quantile(0.95,
            sum by (le) (rate(http_request_duration_seconds_bucket{job="notes-app"}[1m]))) > 1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "5% of the requests need more than {{ $value | humanizeDuration }}"
          runbook: "docs/runbook.md#slowrequests"

      - alert: DiskAlmostFull
        expr: |
          node_filesystem_avail_bytes{mountpoint="/"}
          / node_filesystem_size_bytes{mountpoint="/"} < 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Only {{ $value | humanizePercentage }} of the disk is free"
          runbook: "docs/runbook.md#diskalmostfull"
```

| Part | Meaning |
| --- | --- |
| `expr` | The alert is active as long as this query has a result |
| `for` | It must be true for this long. This avoids alerts for a short jump |
| `severity` | How urgent it is |
| `annotations` | Text for the person who reads it. A **runbook** says what to do |

The short times are for practice. Real rules often use 5 to 15 minutes.

## Part 4: Send alerts by email

**Mailpit** is a small mail server for tests. It shows every email on a web page and sends nothing to the outside, so no real account is needed.

`monitoring/alertmanager.yml`:

```yaml
global:
  smtp_smarthost: mailpit:1025
  smtp_from: alerts@notes.example
  smtp_require_tls: false

route:
  receiver: team
  group_by: [alertname]
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 4h

receivers:
  - name: team
    email_configs:
      - to: team@notes.example
        send_resolved: true

inhibit_rules:
  - source_matchers: [alertname="AppDown"]
    target_matchers: [alertname=~"HighErrorRate|SlowRequests"]
```

| Setting | Meaning |
| --- | --- |
| `group_wait` | Wait a moment and send alerts of the same kind together |
| `repeat_interval` | Remind again after this time, if nothing has changed |
| `send_resolved` | Also send an email when the problem is over |
| `inhibit_rules` | When the app is down, stay quiet about the errors that follow from it |

Add both services to `compose.monitoring.yaml`, below `services`:

```yaml
  alertmanager:
    image: prom/alertmanager:v0.35.1
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
    ports: ["127.0.0.1:9093:9093"]
    networks: [monitoring]
    restart: unless-stopped

  mailpit:
    image: axllent/mailpit:v1.35
    ports: ["127.0.0.1:8025:8025"]
    networks: [monitoring]
    restart: unless-stopped
```

Give Prometheus the rules, with one more line in its `volumes`:

```yaml
      - ./monitoring/alerts.yml:/etc/prometheus/alerts.yml:ro
```

And in `monitoring/prometheus.yml`, above `scrape_configs`:

```yaml
rule_files:
  - alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
```

Check the files **before** starting:

```bash
docker run --rm -v "$PWD/monitoring:/etc/prometheus:ro" --entrypoint promtool \
  prom/prometheus:v3.17.0 check config /etc/prometheus/prometheus.yml
docker run --rm -v "$PWD/monitoring:/work:ro" --entrypoint amtool \
  prom/alertmanager:v0.35.1 check-config /work/alertmanager.yml
```

```text
  SUCCESS: 1 rule files found
 SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
...
  SUCCESS: 5 rules found
```

```bash
docker compose up -d
docker compose restart prometheus
```

| Page | Address |
| --- | --- |
| Rules and their state | http://localhost:9090/alerts |
| Active alerts | http://localhost:9093 |
| Emails | http://localhost:8025 |

## Part 5: Test an alert

An alert that was never tested may not work when it is needed.

```bash
docker compose stop db
```

Watch http://localhost:9090/alerts:

```text
inactive ──► pending (the time of "for" is running) ──► firing ──► email
```

After about a minute, two emails arrive in Mailpit: `DatabaseDown` and `HighErrorRate`. Now repair it:

```bash
docker compose start db
```

Some minutes later, the emails with `RESOLVED` arrive.

During planned work, alerts can be muted: http://localhost:9093 → **Silence**. Always set an end time.

## Good and bad alerts

| Good | Bad |
| --- | --- |
| Visitors notice the problem | CPU is at 85%, but everything is fast |
| Somebody has to act **now** | "For information" |
| The text says what is wrong and what to do | `Alert: value 0.93` |
| Rare | 50 emails a day, which nobody reads any more |

> When many alerts need no action, people start to ignore all of them. This is called **alert fatigue**. Delete or change an alert that nobody acts on.

| Severity | Reaction |
| --- | --- |
| `critical` | Wake somebody up |
| `warning` | Look at it during the next working day |

One problem remains: if the monitoring itself fails, it is quiet. A second, simple check from outside helps, such as `healthcheck.py` from Unit 2 on another machine.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| The alert stays `pending` | The time of `for` has not passed, or the value keeps jumping | Wait, look at the graph |
| `firing`, but no email | Alertmanager is not connected | http://localhost:9090/status shows the Alertmanagers; `docker compose logs alertmanager` |
| The rule never fires | The query has no result | Run `expr` without the comparison in Prometheus |
| The dashboard is empty | Wrong `uid` of the data source | It must be `prometheus` in both files |
| `mapping values are not allowed` | Text with `: ` or `{{` without quotes | Use quotes in the YAML file |

## Practice

1. Write a rule `NoTraffic` that fires when no request arrived for 5 minutes.
2. Which severity fits: website down, certificate expires in 20 days, backup failed last night?
3. Why does `HighErrorRate` not fire when there are no requests at all? Is this a problem?
4. Add a panel with the number of saved notes in the last hour.

<details>
<summary>Answers</summary>

1. The rule:

```yaml
      - alert: NoTraffic
        expr: sum(rate(http_request_duration_seconds_count{job="notes-app"}[5m])) == 0
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "No requests for 5 minutes"
```

2. `critical`, `warning`, `warning`.
3. Dividing 0 by 0 gives no usable number, so the comparison is never true. A complete failure in front of the app, such as a broken proxy, stays unnoticed. `NoTraffic` or a check from outside closes this gap.
4. `increase(notes_created_total[1h])`

</details>

## Summary

- A dashboard starts with the question *does it work?*
- Dashboards and rules are files in Git.
- `for` avoids false alarms, and Alertmanager groups and sends messages.
- Alert only for problems that need action, and test every alert.

**Next:** [What to do when something breaks](04-what-to-do-when-something-breaks.md)
