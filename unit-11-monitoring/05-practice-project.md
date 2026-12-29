# 5. Practice Project: a Dashboard and an Alert

**Goal:** `notes-app` has a dashboard and working alerts. Then somebody breaks it secretly, and the monitoring has to lead to the cause.

```text
traffic.sh ──► proxy ──► app ──► db
                          ▲
                          │ /metrics
               node ◄── Prometheus ──► Alertmanager ──► Mailpit (email)
                          ▲
                       Grafana
```

## Step 1: Check the files

```text
notes-app/
├── app.js  metrics.js  server.js  store.js
├── compose.yaml
├── compose.monitoring.yaml
├── nginx.conf                      /metrics is blocked
├── traffic.sh
├── docs/runbook.md
└── monitoring/
    ├── prometheus.yml
    ├── alerts.yml
    ├── alertmanager.yml
    └── grafana/
        ├── dashboards/notes.json
        └── provisioning/
            ├── dashboards/notes.yaml
            └── datasources/prometheus.yaml
```

Start from zero, to see that nothing depends on clicks:

```bash
cd ~/notes-app
docker compose down
docker volume ls | grep grafana
docker volume rm notes_grafana-data
docker compose up -d --build --wait
docker compose ps
```

The name of the volume begins with the project name from `compose.yaml`. If it is different, use the name from the list.

> **⚠️** Delete only the Grafana volume. `docker compose down -v` would also delete the database.

The dashboard `notes-app` must be in Grafana again, without any manual step.

## Step 2: A script that checks the monitoring

`check-monitoring.sh`:

```bash
#!/usr/bin/env bash
set -uo pipefail

prometheus="http://localhost:9090"
failed=0

check() {
  local name="$1" result="$2" expected="$3"
  if [[ "$result" == "$expected" ]]; then
    echo "ok      $name"
  else
    echo "FAILED  $name (expected $expected, got ${result:-nothing})"
    failed=1
  fi
}

# Runs a PromQL query and prints the first value
query() {
  curl -fsS -m 5 --get "$prometheus/api/v1/query" --data-urlencode "query=$1" \
    | jq -r '.data.result[0].value[1] // empty'
}

status() {
  curl -s -m 5 -o /dev/null -w "%{http_code}" "$1"
}

check "app is scraped"        "$(query 'up{job="notes-app"}')"      1
check "machine is scraped"    "$(query 'up{job="node"}')"           1
check "database is reachable" "$(query 'notes_database_up')"        1
check "alert rules loaded"    "$(curl -fsS -m 5 "$prometheus/api/v1/rules" \
  | jq '[.data.groups[].rules[]] | length')"                        5
check "Alertmanager connected" "$(curl -fsS -m 5 "$prometheus/api/v1/alertmanagers" \
  | jq '.data.activeAlertmanagers | length')"                       1
check "Grafana answers"       "$(status http://localhost:3001/api/health)" 200
check "Mailpit answers"       "$(status http://localhost:8025)"     200
check "metrics are private"   "$(status http://localhost:8080/metrics)" 404

exit "$failed"
```

```bash
bash check-monitoring.sh
```

All lines should start with `ok`.

## Step 3: Save it

```bash
git add .
git status --short
git commit -m "Add dashboards and alerts"
git push -u origin monitoring
gh pr create --fill
```

`.env` must not be in the list, because it contains passwords.

Also check the files in the pipeline. Add this job to `.github/workflows/ci.yml`:

```yaml
  monitoring:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Check the Prometheus files
        run: |
          docker run --rm -v "$PWD/monitoring:/etc/prometheus:ro" --entrypoint promtool \
            prom/prometheus:v3.17.0 check config /etc/prometheus/prometheus.yml
      - name: Check the Alertmanager file
        run: |
          docker run --rm -v "$PWD/monitoring:/work:ro" --entrypoint amtool \
            prom/alertmanager:v0.35.1 check-config /work/alertmanager.yml
      - name: Check the dashboard
        run: jq empty monitoring/grafana/dashboards/notes.json
```

## Step 4: Practise an incident

`break.sh` chooses one of four problems at random and does not say which one:

```bash
#!/usr/bin/env bash
# Creates a secret problem. "break.sh fix" repairs everything.
set -euo pipefail
cd "$(dirname "$0")"

if [[ "${1:-}" == "fix" ]]; then
  docker compose unpause app 2> /dev/null || true
  docker compose start db app > /dev/null 2>&1
  docker compose exec -T db psql -q -U notes -d notes -c \
    "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%pg_sleep%' AND pid <> pg_backend_pid();" \
    > /dev/null 2>&1 || true
  echo "Everything is repaired"
  exit 0
fi

case "${1:-$((RANDOM % 4 + 1))}" in
  1) docker compose stop db ;;
  2) docker compose exec -d db psql -U notes -d notes \
       -c "BEGIN; LOCK TABLE notes; SELECT pg_sleep(900); COMMIT;" ;;
  3) docker compose stop app ;;
  4) docker compose pause app ;;
esac > /dev/null 2>&1

echo "Something is broken since $(date +%H:%M:%S). Good luck!"
```

**Preparation:** `bash traffic.sh` runs in one terminal. The dashboard and Mailpit are open. Best of all, one person runs the script, and another searches.

```bash
bash break.sh
```

**Rules:**

1. Wait for the alert. Do not look earlier.
2. Use the dashboard first, then logs and commands.
3. Write down the time of each step.
4. Repair it with the runbook, and not with `break.sh fix`.

Repeat it until all four problems have been found once. A certain one can be chosen with its number, such as `bash break.sh 4`.

<details>
<summary>The four problems (open only afterwards)</summary>

| Nr. | Problem | Alerts | How to tell the difference | Repair |
| --- | --- | --- | --- | --- |
| 1 | Database stopped | `DatabaseDown`, `HighErrorRate` | `docker compose ps -a` shows `db` as `Exited` | `docker compose start db` |
| 2 | Table locked | `DatabaseDown`, `HighErrorRate`, `SlowRequests` | All containers run, also `db`; *Requests in progress* rises; `pg_stat_activity` shows `Lock` | `pg_terminate_backend(<pid>)` |
| 3 | App stopped | `AppDown` | The proxy answers `502`; the target error is `no such host` or `connection refused` | `docker compose start app` |
| 4 | App frozen | `AppDown` | `docker compose ps` shows `Paused`; the target error is `context deadline exceeded`; requests hang | `docker compose unpause app` |

Problem 4 is interesting: the container exists, and there is no error in the logs. This is how a real hanging process looks.

</details>

## Step 5: Write a postmortem

Choose the most difficult of the four. Use the template from [What to do when something breaks](04-what-to-do-when-something-breaks.md#step-5-learn-from-it), and save it as `docs/incident-<date>.md`. It should contain:

- The timeline with real times from the exercise
- Three numbers: time until the alert, time until the cause was found, and time until the repair
- At least one improvement of the **system**

Then make this improvement. Examples:

| Observation | Improvement |
| --- | --- |
| The lock lasted 15 minutes | `statement_timeout` in `store.js`, see the [last note](04-what-to-do-when-something-breaks.md) |
| A complete failure of the proxy is not noticed | Rule `NoTraffic`, or `healthcheck.py` from outside |
| The runbook lacked a command | Add it |

Break the app again in the same way, and compare the numbers.

## Extra challenges

1. Send alerts to a chat such as Slack or Discord. The webhook address is a secret: use `api_url_file` or `webhook_url_file` and a file that is not in Git.
2. Add `postgres_exporter`, and show the number of database connections in the dashboard.
3. Write a **test for an alert rule** with `promtool test rules`.
4. Install the monitoring on Minikube, as described in [Prometheus and Grafana](02-prometheus-and-grafana.md#optional-the-same-on-kubernetes), and break the app there.

<details>
<summary>Hint for 3</summary>

`monitoring/alerts.test.yml`:

```yaml
rule_files:
  - alerts.yml

evaluation_interval: 5s

tests:
  - interval: 5s
    input_series:
      - series: 'up{job="notes-app", instance="app:3000"}'
        values: "1x6 0x12"
    alert_rule_test:
      - eval_time: 30s
        alertname: AppDown
        exp_alerts: []
      - eval_time: 90s
        alertname: AppDown
        exp_alerts:
          - exp_labels:
              severity: critical
              job: notes-app
              instance: app:3000
            exp_annotations:
              summary: "notes-app does not answer"
              runbook: "docs/runbook.md#appdown"
```

`1x6 0x12` means: seven times the value 1, then thirteen times the value 0.

```bash
docker run --rm -v "$PWD/monitoring:/work:ro" -w /work --entrypoint promtool \
  prom/prometheus:v3.17.0 test rules alerts.test.yml
```

</details>

## Clean up

```bash
bash break.sh fix
docker compose down
```

The data stays in the volumes. `docker compose down -v` deletes everything, including the notes.

## Checklist

- [ ] The dashboard answers *does it work?* at first sight
- [ ] Dashboard and rules come from files in Git
- [ ] `check-monitoring.sh` shows only `ok`
- [ ] An email arrives for a failure and also for its end
- [ ] All four secret problems were found with the monitoring
- [ ] `/metrics` cannot be opened through the proxy
- [ ] There is a runbook entry for every alert
- [ ] One postmortem was written, and one improvement was made
