# 5. A Monitoring Dashboard

The dashboard should answer one question at first sight: **does the app work for its visitors?**

## Requirements

- [ ] The app has a `/metrics` page that visitors cannot open
- [ ] A dashboard with traffic, errors, response time and the state of the database
- [ ] At least **one metric about the purpose of the app**
- [ ] The dashboard comes from a file in Git
- [ ] At least two alerts with a message that says what to do
- [ ] An alert was triggered on purpose, and its message arrived
- [ ] Logs are JSON and contain no secrets
- [ ] A runbook with one entry per alert

The setup with Docker Compose from [Unit 11](../unit-11-monitoring/05-practice-project.md) is enough. Monitoring inside Kubernetes is an extra.

## A metric about the purpose of the app

CPU and memory say little about whether an app is useful. These numbers do:

| App | Metric | Kind |
| --- | --- | --- |
| Short links | `link_clicks_total` | Counter |
| Polls | `votes_total` | Counter |
| Bookings | `bookings_total`, with the label `result` (`ok` or `refused`) | Counter |
| Expenses | `expenses_created_total` | Counter |

Example for bookings:

```js
const bookings = new client.Counter({
  name: "bookings_total",
  help: "Booking requests by result",
  labelNames: ["result"],
  registers: [registry],
});

bookings.inc({ result: "ok" });
bookings.inc({ result: "refused" });
```

Share of refused bookings:

```text
sum(rate(bookings_total{result="refused"}[5m])) / sum(rate(bookings_total[5m]))
```

> Labels need few and fixed values. `result` is good. A room name is acceptable for ten rooms, and a user id is never acceptable.

## Layout

```text
┌───────────┬───────────┬──────────────┬───────────────┐
│ App       │ Database  │ Failed       │ 95% faster    │   Does it work?
│ UP        │ UP        │ 0.2 %        │ than 0.12 s   │
├───────────┴───────────┼──────────────┴───────────────┤
│ Requests per second   │ Clicks per minute            │   What is happening?
│ by status             │ (purpose of the app)         │
├───────────────────────┼──────────────────────────────┤
│ Requests in progress  │ Memory and CPU               │   Why?
└───────────────────────┴──────────────────────────────┘
```

Build it in the browser, export the JSON, and save it in `monitoring/grafana/dashboards/`.

## Alerts

Two good alerts are better than ten. This table helps to choose:

| Question | If no |
| --- | --- |
| Do visitors notice the problem? | Put it on the dashboard, without an alert |
| Does somebody have to act? | No alert |
| Does the text say what to do? | Improve the text, link the runbook |
| Has it been tested? | Test it |

```yaml
groups:
  - name: app
    rules:
      - alert: AppDown
        expr: up{job="app"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "The app does not answer"
          runbook: "docs/runbook.md#appdown"
      # second alert: errors, response time, or the purpose of the app
```

## Prove it

**1. From files only:** delete the Grafana volume and start again. The dashboard must still be there.

**2. The dashboard shows a failure.** Create traffic, stop the database for two minutes, and take a screenshot for the README:

```bash
docker compose stop db
sleep 120
docker compose start db
```

**3. The incident exercise.** One person breaks something secretly, with a script such as `break.sh` from [Unit 11](../unit-11-monitoring/05-practice-project.md#step-4-practise-an-incident). The others find the reason, using only the monitoring and the logs. Then the roles change, until everybody has searched once.

Write one postmortem in `docs/`, with:

- A timeline and the three times: until the alert, until the cause, until the repair
- The cause and the reason why it was possible
- One improvement that was really made, with a link to its pull request

## Typical problems

| Problem | Help |
| --- | --- |
| The dashboard is empty | Is the target `UP` at http://localhost:9090/targets? Is there any traffic? |
| Everything is always green | Break something. A dashboard that never turns red proves nothing |
| The alert never comes | Run its query without the comparison in Prometheus |
| Too many lines in one chart | Use `sum by (...)` with only one label |

## Checklist for this part

- [ ] A person who does not know the project can say within ten seconds whether the app works
- [ ] A failure is visible on the dashboard, and a message arrives
- [ ] One metric shows the purpose of the app
- [ ] The runbook helped in the exercise, or was improved afterwards
- [ ] One postmortem is in `docs/`

**Next:** [README with an architecture diagram](06-readme-and-architecture-diagram.md)
