# 1. Docker Compose

Docker Compose describes a whole application in one file and starts it with one command.

Unit 3 ended with one container and a long `docker run` command. A real app also needs a database, a network, volumes and settings. Typing all of that by hand is slow, and one forgotten option breaks the app.

| Without Compose | With Compose |
| --- | --- |
| Several long `docker run` commands | `docker compose up` |
| The start order must be remembered | The order is written in the file |
| Settings live in someone's memory | Settings are in Git |

Check that it is installed:

```bash
docker compose version
```

> Older articles write `docker-compose` with a hyphen. The current command is `docker compose`, and the file is called `compose.yaml`.

## First Compose file

```bash
mkdir -p ~/compose-demo/site && cd ~/compose-demo
echo "Hello from Compose" > site/index.html
```

`compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
```

```bash
docker compose up -d
curl http://localhost:8080
docker compose ps
docker compose down
```

```text
Hello from Compose
```

Every line is an option already known from `docker run`:

| `docker run` | `compose.yaml` |
| --- | --- |
| `--name web` | The service name, `web` |
| `nginx:alpine` | `image:` |
| `-p 8080:80` | `ports:` |
| `-v ./site:/...:ro` | `volumes:` |
| `-e KEY=value` | `environment:` |
| `--restart unless-stopped` | `restart:` |

YAML uses **spaces** to show what belongs to what. Use two spaces for each level, and never tabs.

## Example: the notes app with a real database

In Unit 3, `notes-app` saved its notes in a file. Two copies of the app then overwrote each other's data. A database solves that.

```text
curl ──► app (port 3000) ──► db (PostgreSQL) ──► volume db-data
```

### Step 1: Change the app

```bash
cd ~/notes-app
npm install pg
```

`pg` is the PostgreSQL package for Node.js. The code is now split into three files, so that each has one job. They are connected with `import` and `export`. This needs `"type": "module"` in `package.json`, which was set in Unit 3.

`store.js` talks to the database:

```js
import { Pool } from "pg";

// The connection comes from PGHOST, PGUSER, PGPASSWORD and PGDATABASE.
export function createStore() {
  const pool = new Pool({ connectionTimeoutMillis: 3000 });
  pool.on("error", (error) => console.error("Database connection lost:", error.message));

  return {
    init: () =>
      pool.query("CREATE TABLE IF NOT EXISTS notes (id SERIAL PRIMARY KEY, text TEXT NOT NULL)"),
    ping: () => pool.query("SELECT 1"),
    list: async () => (await pool.query("SELECT id, text FROM notes ORDER BY id")).rows,
    add: async (text) =>
      (await pool.query("INSERT INTO notes (text) VALUES ($1) RETURNING id, text", [text])).rows[0],
    close: () => pool.end(),
  };
}
```

`$1` sends the text separately from the SQL command. Joining text into the command with `+` would allow **SQL injection**.

`app.js` contains the pages:

```js
import express from "express";

export function createApp(store) {
  const app = express();
  app.use(express.json());

  app.use((req, res, next) => {
    if (!["/health", "/ready"].includes(req.path)) console.log(`${req.method} ${req.url}`);
    next();
  });

  // Is the app itself running?
  app.get("/health", (req, res) => res.json({ status: "ok" }));

  // Can it do its work, including the database?
  app.get("/ready", async (req, res) => {
    try {
      await store.ping();
      res.json({ status: "ready" });
    } catch {
      res.status(503).json({ status: "database not available" });
    }
  });

  app.get("/notes", async (req, res) => res.json(await store.list()));

  app.post("/notes", async (req, res) => {
    const text = req.body?.text;
    if (typeof text !== "string" || !text.trim()) {
      return res.status(400).json({ error: "text is required" });
    }
    res.status(201).json(await store.add(text.trim()));
  });

  app.use((error, req, res, next) => {
    console.error(error.message);
    res.status(error.status || 500).json({ error: "request failed" });
  });

  return app;
}
```

`server.js` starts everything:

```js
import { createApp } from "./app.js";
import { createStore } from "./store.js";

const port = Number(process.env.PORT || 3000);
const store = createStore();

try {
  await store.init();
} catch (error) {
  console.error("Could not start:", error.message || error.code);
  process.exit(1);
}

const server = createApp(store).listen(port, () => console.log(`notes-app on port ${port}`));

process.on("SIGTERM", () => {
  console.log("Stopping");
  server.close(async () => {
    await store.close();
    process.exit(0);
  });
});
```

Two details are easy to miss:

- Own files are imported with their full name, such as `./app.js`. Without `.js`, Node.js does not find them.
- `await` works here without a function around it. This is called **top-level await**, and it is available only in modules.

### Step 2: Update the Dockerfile

The data is now in the database, so the `/data` folder is no longer needed.

`Dockerfile`:

```dockerfile
FROM node:26-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY app.js server.js store.js ./

ENV PORT=3000
USER node
EXPOSE 3000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1

CMD ["node", "server.js"]
```

### Step 3: Describe the application

Put the password in `.env`:

```text
DB_PASSWORD=change-me-local-only
```

`compose.yaml`:

```yaml
name: notes

services:
  app:
    build: .
    image: notes-app:2.0
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      PGHOST: db
      PGUSER: notes
      PGPASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      PGDATABASE: notes
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: notes
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      POSTGRES_DB: notes
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U notes -d notes"]
      interval: 3s
      timeout: 3s
      retries: 20
    restart: unless-stopped

volumes:
  db-data:
```

| Part | Meaning |
| --- | --- |
| `name` | The project name, used in front of container and volume names |
| `build: .` | Build the image from the Dockerfile in this folder |
| `PGHOST: db` | The service name works as the address of the database |
| `${DB_PASSWORD:?...}` | Read the value from `.env`, and stop with a message if it is missing |
| `depends_on` with `service_healthy` | Start the app only when the database is ready |
| `healthcheck` | How Docker tests that the database is ready |
| No `ports` for `db` | The database cannot be reached from outside |

### Step 4: Start and test

```bash
docker compose up -d --build
docker compose ps

curl http://localhost:3000/ready
curl -X POST http://localhost:3000/notes \
  -H "Content-Type: application/json" -d '{"text":"Learn Compose"}'
curl http://localhost:3000/notes
```

```text
{"status":"ready"}
{"id":1,"text":"Learn Compose"}
[{"id":1,"text":"Learn Compose"}]
```

The app and its database start with one command, on any machine with Docker.

## Commands used every day

| Command | Use |
| --- | --- |
| `docker compose up -d` | Create or update, and start in the background |
| `docker compose up -d --build` | Build the image again first |
| `docker compose ps` | Show the services |
| `docker compose logs -f app` | Follow the logs of one service |
| `docker compose exec db psql -U notes` | Run a command in a running service |
| `docker compose restart app` | Restart one service |
| `docker compose stop` | Stop, and keep the containers |
| `docker compose down` | Remove containers and networks, and **keep** volumes |
| `docker compose config` | Check the file and show the final result |

> **⚠️ `docker compose down -v` also deletes the volumes**, and with them the database.

`up` compares the file with what is running, and changes only what is different. Run it a second time and nothing happens. This idea, *describe the result and let the tool reach it*, returns in Terraform and Kubernetes.

## Why `depends_on` needs a health check

A simple `depends_on` waits only until the database container has **started**. PostgreSQL then needs a few more seconds before it accepts connections. Without the health check, the app may start too early and stop with:

```text
Could not start: connect ECONNREFUSED 172.20.0.2:5432
```

A database can also restart later, while the app is running. For that reason the app must handle errors as well. Test it:

```bash
docker compose stop db
curl http://localhost:3000/health
curl http://localhost:3000/ready
docker compose start db
sleep 5
curl http://localhost:3000/ready
```

`/health` stays `ok` the whole time, while `/ready` reports that the database is not available, and then recovers. The difference between these two pages becomes important in Kubernetes.

## A second file for development

During development, code changes should appear without a new build. `compose.dev.yaml`:

```yaml
services:
  app:
    command: node --watch server.js
    volumes:
      - ./app.js:/app/app.js:ro
      - ./server.js:/app/server.js:ro
      - ./store.js:/app/store.js:ro
```

```bash
docker compose -f compose.yaml -f compose.dev.yaml up
```

Compose joins both files, and the second one adds to the first. The main file stays clean for real use.

> Some editors replace a file when saving, and a single mounted file may then not update. If a change does not appear, restart the service.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `yaml: line 8: did not find expected key` | Wrong spaces | Check that line and the one above it |
| `required variable DB_PASSWORD is missing a value` | No `.env` file in this folder | Create it |
| `password authentication failed` | The volume was created with another password | Use the old password, or remove the volume if the data is not needed |
| Code changes do not appear | The image was not built again | `docker compose up -d --build` |
| `port is already allocated` | Another container or program uses the port | `docker ps`, then stop it or change the left port |

The password error is very common. PostgreSQL reads `POSTGRES_PASSWORD` only when the volume is empty, so changing `.env` later has no effect on it.

## Practice

1. Add the service `adminer` (image `adminer`, container port 8080) on port 8081 of this machine only, and log in to the database in the browser. The server name is `db`.
2. Stop everything with `docker compose down`, start it again, and check that the notes are still there.
3. Remove `DB_PASSWORD` from `.env` and run `docker compose config`. What happens?
4. Show only the last 5 log lines of the database.

<details>
<summary>Answers</summary>

1. Add this under `services`:

```yaml
  adminer:
    image: adminer
    ports:
      - "127.0.0.1:8081:8080"
```

2. The notes stay, because `down` keeps volumes.
3. Compose stops with `Set DB_PASSWORD in .env`. An early, clear error is better than an app that starts with an empty password.
4. `docker compose logs --tail 5 db`

</details>

## Summary

- `compose.yaml` describes services, networks and volumes in one place.
- Services find each other by name.
- Use a health check with `depends_on`, and still handle errors in the app.
- `down` keeps the data; `down -v` deletes it.

**Next:** [Container networks](02-container-networks.md)
