# 1. Metrics and Logs

**Monitoring** answers three questions: Does the app work? Since when does it not? Why?

| | Metrics | Logs |
| --- | --- | --- |
| What | Numbers over time | Single events as text |
| Example | 12 requests per second, 3% errors | `POST /notes 500 connection refused` |
| Good for | *Is something wrong? Since when?* | *What exactly happened?* |
| Size | Small, even with many visitors | Grows with every request |
| Alerts | Very good | Possible |

A typical search starts with metrics and ends with logs:

```text
alert: many errors ──► dashboard: since 14:05, only /notes ──► logs of 14:05: "connection refused"
```

A third kind, **traces**, follows one request through many services. It becomes important with many microservices. **OpenTelemetry** is the common standard for it.

## What should be measured?

Four numbers describe almost every service. They are called the **golden signals**:

| Signal | Question | Example |
| --- | --- | --- |
| **Traffic** | How much is asked for? | Requests per second |
| **Errors** | How much of it fails? | Share of answers with 5xx |
| **Latency** | How long does it take? | 95% of the answers are faster than 0.3 s |
| **Saturation** | How full is it? | Memory, disk, open connections |

> **Why not the average time?** 99 requests take 0.1 seconds, and one takes 10 seconds. The average is 0.2 seconds and looks fine. The **95th percentile (p95)** means: 95% of the requests were at least this fast. It shows problems that an average hides.

## Part 1: Give `notes-app` metrics

Prometheus, the tool in the next note, reads metrics from a page of the app, usually `/metrics`. The package `prom-client` creates this page.

```bash
cd ~/notes-app
git switch main && git pull
git switch -c monitoring
npm install prom-client
```

`metrics.js`:

```js
import client from "prom-client";

export function createMetrics(store) {
  const registry = new client.Registry();
  const registers = [registry];

  // Memory, CPU and event loop of Node.js
  client.collectDefaultMetrics({ register: registry });

  const duration = new client.Histogram({
    name: "http_request_duration_seconds",
    help: "Time to answer a request",
    labelNames: ["method", "route", "status"],
    buckets: [0.01, 0.05, 0.1, 0.3, 0.5, 1, 3, 5, 10],
    registers,
  });

  const inProgress = new client.Gauge({
    name: "http_requests_in_progress",
    help: "Requests that are being answered now",
    registers,
  });

  const notesCreated = new client.Counter({
    name: "notes_created_total",
    help: "Number of saved notes",
    registers,
  });

  // Checked each time the metrics are read
  new client.Gauge({
    name: "notes_database_up",
    help: "1 if the database answers, otherwise 0",
    registers,
    async collect() {
      try {
        await store.ping();
        this.set(1);
      } catch {
        this.set(0);
      }
    },
  });

  return { registry, duration, inProgress, notesCreated };
}
```

### Three kinds of metrics

| Kind | Behaviour | Example |
| --- | --- | --- |
| **Counter** | Only goes up | `notes_created_total` |
| **Gauge** | Goes up and down | `http_requests_in_progress` |
| **Histogram** | Counts values in groups (*buckets*) | `http_request_duration_seconds` |

### Labels, and a trap

Labels split a metric: by method, route and status. Every combination is stored separately.

> **⚠️ Never use values with unlimited variety as labels**, such as user ids, email addresses or full URLs. 100 000 users would create 100 000 time series, and Prometheus runs out of memory. This is why the code uses the route `/notes/:id` and not the URL `/notes/4711`.

## Part 2: Better logs

So far, the app writes `GET /notes`. The status and the time are missing, and searching is hard. **Structured logs** write one JSON object per line.

The complete new `app.js`:

```js
import os from "node:os";
import express from "express";
import { createMetrics } from "./metrics.js";

const quietPages = ["/health", "/ready", "/metrics"];

function log(level, data) {
  console.log(JSON.stringify({ time: new Date().toISOString(), level, ...data }));
}

export function createApp(store) {
  const app = express();
  const metrics = createMetrics(store);

  app.use((req, res, next) => {
    if (quietPages.includes(req.path)) return next();

    const start = performance.now();
    metrics.inProgress.inc();
    res.on("close", () => metrics.inProgress.dec());

    res.on("finish", () => {
      const seconds = (performance.now() - start) / 1000;
      const route = req.route?.path ?? "unknown";
      metrics.duration.observe({ method: req.method, route, status: res.statusCode }, seconds);
      log(res.statusCode >= 500 ? "error" : "info", {
        method: req.method,
        path: req.path,
        status: res.statusCode,
        ms: Math.round(seconds * 1000),
      });
    });
    next();
  });

  app.use(express.json());

  app.get("/health", (req, res) => res.json({ status: "ok" }));

  app.get("/ready", async (req, res) => {
    try {
      await store.ping();
      res.json({ status: "ready" });
    } catch {
      res.status(503).json({ status: "database not available" });
    }
  });

  app.get("/metrics", async (req, res) => {
    res.set("Content-Type", metrics.registry.contentType);
    res.send(await metrics.registry.metrics());
  });

  app.get("/about", (req, res) => {
    res.json({
      app: "notes-app",
      version: process.env.APP_VERSION ?? "dev",
      host: os.hostname(),
    });
  });

  app.get("/notes", async (req, res) => res.json(await store.list()));

  app.post("/notes", async (req, res) => {
    const text = req.body?.text;
    if (typeof text !== "string" || !text.trim()) {
      return res.status(400).json({ error: "text is required" });
    }
    const note = await store.add(text.trim());
    metrics.notesCreated.inc();
    res.status(201).json(note);
  });

  app.use((error, req, res, next) => {
    const status = error.status || 500;
    log(status >= 500 ? "error" : "warn", {
      method: req.method,
      path: req.path,
      message: error.message || error.code,
    });
    res.status(status).json({ error: "request failed" });
  });

  return app;
}
```

| Part | Reason |
| --- | --- |
| `finish` | Fires when the answer has been sent. Only then are status and time known |
| `close` | Also fires when the visitor gives up early |
| `req.route?.path` | The pattern of the route. Unknown pages are all counted as `unknown` |
| `quietPages` | Checks that run every few seconds would hide the real traffic |

The new file must also get into the image. In the `Dockerfile`:

```dockerfile
COPY app.js server.js store.js metrics.js ./
```

## Part 3: Try it

```bash
npm test
printf 'APP_VERSION=4.0\nDB_PASSWORD=change-me-local-only\nGRAFANA_PASSWORD=change-me-too\n' > .env
docker compose up -d --build --wait

curl -s http://localhost:8080/notes
curl -s -X POST http://localhost:8080/notes -H "Content-Type: application/json" -d '{"text":"Measured"}'
curl -s -X POST http://localhost:8080/notes -H "Content-Type: application/json" -d '{}'
docker compose logs app --no-log-prefix --tail 3
```

> If the database volume from Unit 4 still exists with another password, the app cannot log in. Keep the old password in `.env`, or delete the old data with `docker compose down -v`.

```text
{"time":"2026-12-28T10:15:01.201Z","level":"info","method":"GET","path":"/notes","status":200,"ms":6}
{"time":"2026-12-28T10:15:02.411Z","level":"info","method":"POST","path":"/notes","status":201,"ms":5}
{"time":"2026-12-28T10:15:03.118Z","level":"info","method":"POST","path":"/notes","status":400,"ms":1}
```

Search in JSON logs with `jq`:

```bash
docker compose logs app --no-log-prefix \
  | jq -R 'fromjson? | select(.status >= 400) | {time, path, status}' -c
```

`fromjson?` skips lines that are not JSON, such as `notes-app on port 3000`.

The metrics page:

```bash
curl -s http://localhost:8080/metrics | grep -E "^(http_request|notes_)" | head -n 16
```

```text
http_request_duration_seconds_bucket{le="0.01",method="GET",route="/notes",status="200"} 1
http_request_duration_seconds_bucket{le="0.05",method="GET",route="/notes",status="200"} 1
...
http_request_duration_seconds_sum{method="GET",route="/notes",status="200"} 0.0061
http_request_duration_seconds_count{method="GET",route="/notes",status="200"} 1
http_requests_in_progress 0
notes_created_total 1
notes_database_up 1
```

The buckets are counted together: `le="0.05"` means *0.05 seconds or faster*, and it includes the faster ones.

### Visitors should not see the metrics

The page shows internal information, and it is open to everyone now. Block it in `nginx.conf`, above `location /`:

```nginx
    location = /metrics {
        return 404;
    }
```

```bash
docker compose restart proxy
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/metrics
```

```text
404
```

Prometheus will read the page inside the Docker network, without the proxy.

```bash
git add .
git commit -m "Add metrics and structured logs"
```

## What belongs in a log?

| Write | Do not write |
| --- | --- |
| Time, level, route, status, duration | Passwords, tokens, complete requests |
| Error message and code | Names, email addresses, addresses |
| Start, stop, version | The same message in every loop |

| Level | Meaning |
| --- | --- |
| `error` | Something failed, and somebody should look at it |
| `warn` | Strange, but the app continues |
| `info` | Normal events |
| `debug` | Details for development, switched off for real visitors |

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| `Cannot find package 'prom-client'` in the container | The image is old | `docker compose up -d --build` |
| `Cannot find module '/app/metrics.js'` | Missing in the `COPY` line | Add it to the Dockerfile |
| `A metric with the name ... has already been registered` | Metrics are created twice in the same registry | One registry per app, as above |
| Prometheus becomes slow and big | Too many different label values | Remove labels with ids or URLs |

## Practice

1. Counter, gauge or histogram: number of logins, free disk space, size of uploaded files, waiting orders?
2. Why is `path="/notes/4711"` bad as a label but fine in a log?
3. Add a counter `notes_rejected_total` for empty notes.
4. Response times in seconds: 0.1, 0.1, 0.1, 0.1, 4.0. What are the average and the median, and which describes the normal visitor?

<details>
<summary>Answers</summary>

1. Counter, gauge, histogram, gauge.
2. Each label value creates a new time series that is kept in memory. A log line is written once.
3. In `metrics.js`, create a counter `notesRejected` like `notesCreated`, and return it. In `app.js`, call `metrics.notesRejected.inc()` before the answer with `400`.
4. The average is 0.88, and the median is 0.1. The median describes the normal visitor, and a high percentile such as p95 shows the bad case.

</details>

## Summary

- Metrics show that something is wrong, and logs show what.
- Traffic, errors, latency and saturation are the four golden signals.
- Use few and fixed label values.
- Write logs as JSON, without secrets, and keep `/metrics` private.

**Next:** [Prometheus and Grafana](02-prometheus-and-grafana.md)
