# 4. What to Do When Something Breaks

Every system breaks at some point. Good teams are not the ones without problems, but the ones that repair them quickly and learn from them. A problem that affects visitors is called an **incident**.

```text
notice ──► check ──► tell others ──► stop the damage ──► find the cause ──► learn
           (how bad?)                (fast way back)     (in peace)
```

## The most important rule

> **First make it work again. Then look for the cause.**

| Situation | Fast help | Later |
| --- | --- | --- |
| Errors since the last deployment | **Roll back** | Find the mistake in the code |
| One copy behaves strangely | Restart or replace it | Read its logs |
| Too many visitors | Add copies | Find the slow part |
| The disk is full | Delete old images and logs | Set limits for logs |
| A new feature causes trouble | Switch it off | Correct it |

Before a restart, save the logs. They are often gone afterwards:

```bash
docker compose logs app --since 1h > "incident-$(date +%Y%m%d-%H%M).log"
```

## Step 1: How bad is it?

| Level | Meaning | Example | Reaction |
| --- | --- | --- | --- |
| **1** | Nobody can work, or data is in danger | Website down | At once, everybody who can help |
| **2** | An important part fails | Saving does not work | At once |
| **3** | Annoying, but there is a way around it | One page is slow | Next working day |

## Step 2: The first five minutes

Four questions lead to the right place quickly:

1. **What exactly fails?** Everything, or only one page?
2. **Since when?** The dashboard shows it.
3. **What was changed at that time?** Most incidents follow a change.
4. **Which part?** Go from the outside to the inside.

```text
DNS ──► firewall ──► proxy ──► app ──► database ──► disk, memory
```

What was changed?

```bash
git log --since="3 hours ago" --oneline
gh run list --limit 5
kubectl rollout history deployment/app -n notes
```

Check all parts of the Compose setup:

```bash
curl -s -o /dev/null -w "status %{http_code} in %{time_total}s\n" -m 10 http://localhost:8080/health
curl -s -m 10 http://localhost:8080/ready; echo
docker compose ps -a
docker compose logs --since 10m --no-log-prefix app | grep -E '"level":"(error|warn)"' | tail
docker stats --no-stream
df -h /
```

The matching commands for each platform:

| Question | Docker Compose | Kubernetes | AWS |
| --- | --- | --- | --- |
| Is it running? | `docker compose ps -a` | `kubectl get pods` | `aws ec2 describe-instance-status` |
| What does it say? | `docker compose logs` | `kubectl logs`, `--previous` | `aws logs tail /notes/app` |
| Why did it stop? | `docker inspect` | `kubectl describe pod` | Console, *Status checks* |
| Fast way back | Old image, `up -d` | `kubectl rollout undo` | `remote.sh server.sh IMAGE=<old>` |

## What does the answer mean?

| Sign | Probable place |
| --- | --- |
| Name cannot be found | DNS |
| Timeout | Firewall, or the server is off |
| `Connection refused` | Nothing listens on this port |
| `502 Bad Gateway` | The proxy works, the app does not |
| `504 Gateway Timeout` | The app takes too long |
| `500` | A mistake in the app or its database |
| `/health` ok, `/ready` 503 | The database |
| Only some requests fail | One of several copies is broken |

## Example: a real search

Start the setup from the earlier notes, with `traffic.sh` running in its own terminal. Then create a problem that is not visible at first:

```bash
docker compose exec -d db psql -U notes -d notes \
  -c "BEGIN; LOCK TABLE notes; SELECT pg_sleep(180); COMMIT;"
```

**1. Notice.** After one or two minutes, emails arrive: `DatabaseDown` and `HighErrorRate`, perhaps also `SlowRequests`.

**2. Check.**

```bash
docker compose ps
curl -s -m 5 http://localhost:8080/health; echo
time curl -s -m 10 http://localhost:8080/notes
```

All containers are running, and `/health` is fine. But `/notes` hangs or answers after 3 seconds with an error.

**3. Dashboard.** *Requests in progress* rises quickly, and the CPU does nothing. So the app is **waiting** for something. If it were calculating, the CPU would be busy.

**4. Logs.**

```bash
docker compose logs app --no-log-prefix --since 5m | grep '"level":"error"' | tail -n 3
```

```text
{"time":"...","level":"error","method":"GET","path":"/notes","message":"timeout exceeded when trying to connect"}
```

The app gets no connection. But `docker compose ps` shows that the database is running. The alert `DatabaseDown` says only that *the app cannot reach it*. An alert shows a sign, and not always the cause.

**5. Database.**

```bash
docker compose exec db psql -U notes -d notes -c \
  "SELECT pid, state, wait_event_type, now() - query_start AS running, left(query, 60) AS query
   FROM pg_stat_activity WHERE datname = 'notes' ORDER BY query_start;"
```

```text
 pid | state  | wait_event_type |     running     | query
-----+--------+-----------------+-----------------+------------------------------------------
 812 | active | Timeout         | 00:01:52.114903 | BEGIN; LOCK TABLE notes; SELECT pg_sleep
 640 | active | Lock            | 00:01:51.803311 | SELECT id, text FROM notes ORDER BY id
 641 | active | Lock            | 00:01:51.301552 | SELECT id, text FROM notes ORDER BY id
```

One command holds the table, and all others wait for a `Lock`. All 10 connections of the app are in use, so new requests get none.

**6. Stop the damage.** End the command that holds the table, using its `pid`:

```bash
docker compose exec db psql -U notes -d notes -c "SELECT pg_terminate_backend(812);"
```

The site works again within seconds.

**7. Learn.** Restarting the app would not have helped. In reality, such a lock often comes from a change to a big table during the day. A possible improvement: the app gives up on slow queries instead of waiting forever. In `store.js`:

```js
  const pool = new Pool({ connectionTimeoutMillis: 3000, statement_timeout: 5000 });
```

## Step 3: Tell others

Silence makes an incident worse. A short message is enough, repeated every 30 minutes:

```text
[Investigating] 14:12 - Notes cannot be loaded since about 14:05.
We are working on it. Next update at 14:40.

[Resolved] 14:31 - Notes load again since 14:28. No data was lost.
```

| Good | Bad |
| --- | --- |
| What visitors notice, since when, next update | "Postgres pool exhausted, investigating locks" |
| Only what is known | Guesses about the cause |
| No names | "Tom broke the database" |

In bigger incidents, one person leads, one repairs, and one writes the messages. If one person does everything, something is forgotten.

## Step 4: The runbook

A **runbook** describes what to do for each alert. It is written in quiet times, for a person who is tired and nervous. It is linked in the alerts of the [last note](03-dashboards-and-alerts.md).

`docs/runbook.md`:

```markdown
# Runbook notes-app

## AppDown
**Visitors notice:** nothing works, 502.
1. `docker compose ps -a app` - is it stopped or restarting?
2. `docker compose logs app --tail 30` - last message?
3. After a new version: go back to the old image.
4. Otherwise: `docker compose up -d app`

## DatabaseDown
**Visitors notice:** /notes shows an error, the rest works.
1. `docker compose ps -a db` - if it is running, check for locks, see SlowRequests
2. `docker compose logs db --tail 30` - full disk? wrong password?
3. `docker compose up -d db`
**Never delete the volume `db-data`.**

## HighErrorRate
1. Look at the dashboard: only one page? since when?
2. Is DatabaseDown active too? Start there.
3. Error messages: `docker compose logs app --since 10m | grep error`

## SlowRequests
1. "Requests in progress" is high and the CPU is low: the app waits. Check for locks in the database.
2. The CPU is high: too much work. Add copies.

## DiskAlmostFull
1. `df -h` and `docker system df`
2. `docker image prune -a` deletes images that are not in use.
```

## Step 5: Learn from it

After an incident, the team writes a **postmortem**, usually one page. It is **blameless**: it asks why the system allowed the mistake, and not who made it. People who are afraid of blame hide mistakes, and then nobody can learn from them.

```markdown
# Incident 2026-12-28: notes could not be loaded

**Duration:** 14:05 to 14:28 (23 minutes)
**Effect:** About 60% of the requests to /notes failed. No data was lost.

## Timeline
- 14:05 A maintenance command locks the table notes
- 14:08 Alert HighErrorRate
- 14:12 First message to visitors
- 14:25 Lock found with pg_stat_activity
- 14:28 Command ended, everything works

## Cause
The command locked the whole table during the day.

## Why was it possible?
- Maintenance commands were not checked by a second person.
- The app waits for a locked table without a limit.

## What went well?
- The alert came after three minutes.

## Next steps
| Step | Who | Until |
| --- | --- | --- |
| Set statement_timeout in the app | Team app | 3 January |
| Add the query for locks to the runbook | Team app | 30 December |
```

Ask **"why?"** several times, until a point is found where the **system** can be improved. "Be more careful next time" is not an improvement.

## How reliable is good enough?

100% is impossible and would be extremely expensive. Teams agree on a goal, called an **SLO** (service level objective):

| Goal for 30 days | Allowed interruption |
| --- | --- |
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes |
| 99.99% | 4 minutes |

The allowed part is the **error budget**. While some of it is left, the team can release new features quickly. When it is used up, stability comes first.

```text
30 days × 24 h × 60 min × 0.1% = 43.2 minutes
```

## Practice

1. Since a deployment 10 minutes ago, 30% of the requests fail. What is the first step?
2. `/health` is `200`, `/ready` is `503`, and all containers are running. Where does the search begin?
3. Improve this sentence for a postmortem: *"Anna forgot to run the tests."*
4. How many minutes of interruption does 99.5% allow in 30 days?

<details>
<summary>Answers</summary>

1. Roll back. The search for the mistake comes afterwards.
2. At the connection to the database: network, password, number of connections, locks.
3. *"The pipeline allowed a merge without tests."* The next step is a required check, and not a reminder to Anna.
4. 30 × 24 × 60 × 0.005 = 216 minutes.

</details>

## Summary

- First stop the damage, then look for the cause.
- Ask what fails, since when, and what was changed.
- Go from the outside to the inside, and use metrics before logs.
- Runbooks help during an incident, and blameless postmortems help afterwards.

**Next:** [Practice project](05-practice-project.md)
