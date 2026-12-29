# 6. Practice Project: Put a Notes App in a Container

**Goal:** build an image for a small notes API that keeps its data, stops cleanly, runs as a normal user and reports its health.

```text
curl ──► port 3000 ──► notes-app container ──► volume notes-data
```

This app is used again in Unit 4, where it gets a real database.

## Step 1: Create the app

```bash
mkdir -p ~/notes-app && cd ~/notes-app
npm init -y
npm pkg set type=module
npm install express
```

Without Node.js on the machine, use the container command from [Writing a Dockerfile](04-writing-a-dockerfile.md).

`server.js`:

```js
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";
import path from "node:path";
import express from "express";

const port = Number(process.env.PORT || 3000);
const dataDir = process.env.DATA_DIR || path.join(import.meta.dirname, "data");
const file = path.join(dataDir, "notes.json");

mkdirSync(dataDir, { recursive: true });
const notes = existsSync(file) ? JSON.parse(readFileSync(file, "utf8")) : [];

const app = express();
app.use(express.json());

app.use((req, res, next) => {
  if (req.url !== "/health") console.log(`${req.method} ${req.url}`);
  next();
});

app.get("/health", (req, res) => res.json({ status: "ok" }));

app.get("/notes", (req, res) => res.json(notes));

app.post("/notes", (req, res) => {
  const text = req.body?.text;
  if (typeof text !== "string" || !text.trim()) {
    return res.status(400).json({ error: "text is required" });
  }
  const note = { id: notes.length + 1, text: text.trim() };
  notes.push(note);
  writeFileSync(file, JSON.stringify(notes, null, 2));
  res.status(201).json(note);
});

const server = app.listen(port, () => {
  console.log(`notes-app on port ${port}, data in ${dataDir}`);
});

process.on("SIGTERM", () => {
  console.log("Stopping");
  server.close(() => process.exit(0));
});
```

What makes this app ready for a container:

| Choice | Reason |
| --- | --- |
| `PORT` and `DATA_DIR` come from the environment | The same image works everywhere |
| It logs with `console.log` | `docker logs` can show it |
| `/health` exists | Docker can test the app |
| `SIGTERM` is handled | It stops quickly and cleanly |

## Step 2: Write the Dockerfile

`Dockerfile`:

```dockerfile
FROM node:26-alpine
WORKDIR /app

# Packages first, so that this step stays in the cache
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY server.js ./

# Data folder that the app's user can write to
RUN mkdir /data && chown node:node /data
ENV PORT=3000 DATA_DIR=/data

USER node
EXPOSE 3000

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1

CMD ["node", "server.js"]
```

`.dockerignore`:

```text
node_modules
data
.git
.env
*.log
```

The Node.js image already includes a normal user called `node`. After `USER node`, the app no longer runs as root. The data folder is given to that user before the switch; otherwise, writing would fail with `Permission denied`.

The health check uses port 3000. If `PORT` is changed when running the container, the health check must change as well.

## Step 3: Build and run

```bash
docker build -t notes-app:1.0 .

docker run -d --name notes \
  -p 127.0.0.1:3000:3000 \
  -v notes-data:/data \
  --restart unless-stopped \
  notes-app:1.0
```

Test it:

```bash
curl http://localhost:3000/health

curl -X POST http://localhost:3000/notes \
  -H "Content-Type: application/json" \
  -d '{"text":"Learn Docker"}'

curl http://localhost:3000/notes
```

```text
{"status":"ok"}
{"id":1,"text":"Learn Docker"}
[{"id":1,"text":"Learn Docker"}]
```

## Step 4: Check every goal

**Data stays after the container is replaced**

```bash
docker rm -f notes
docker run -d --name notes -p 127.0.0.1:3000:3000 -v notes-data:/data \
  --restart unless-stopped notes-app:1.0
sleep 1
curl http://localhost:3000/notes
```

The note is still there.

**The app does not run as root**

```bash
docker exec notes whoami
```

```text
node
```

**The app is healthy**

```bash
sleep 10
docker inspect -f '{{.State.Health.Status}}' notes
```

```text
healthy
```

**It stops quickly**

```bash
time docker stop notes
docker logs --tail 1 notes
docker start notes
```

The log ends with `Stopping`, and the command takes far less than ten seconds.

**No unwanted files are in the image**

```bash
docker run --rm notes-app:1.0 ls -a
```

Only `node_modules`, `package.json`, `package-lock.json` and `server.js` should be listed.

## Step 5: Release version 1.1

Add a count to the health page in `server.js`:

```js
app.get("/health", (req, res) => res.json({ status: "ok", notes: notes.length }));
```

Save the update steps as `deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

version="${1:?Usage: deploy.sh <version>}"
image="notes-app:$version"

if ! docker image inspect "$image" > /dev/null 2>&1; then
  echo "Image $image does not exist. Build it first." >&2
  exit 1
fi

docker rm -f notes > /dev/null 2>&1 || true
docker run -d --name notes \
  -p 127.0.0.1:3000:3000 \
  -v notes-data:/data \
  --restart unless-stopped \
  "$image" > /dev/null

for attempt in {1..15}; do
  if curl -fsS http://localhost:3000/health > /dev/null 2>&1; then
    echo "Running $image"
    exit 0
  fi
  sleep 1
done

echo "$image did not start. Last log lines:" >&2
docker logs --tail 20 notes >&2
exit 1
```

```bash
docker build -t notes-app:1.1 .
bash deploy.sh 1.1
curl http://localhost:3000/health
```

```text
Running notes-app:1.1
{"status":"ok","notes":1}
```

Go back to the old version, then forward again:

```bash
bash deploy.sh 1.0
bash deploy.sh 1.1
```

The site is down for a moment during each change, because the old container is removed first. Kubernetes solves this with rolling updates in Unit 10.

## Step 6: Share the image (optional)

This needs a free account on [Docker Hub](https://hub.docker.com). Replace `myname` with the account name.

```bash
docker login
docker tag notes-app:1.1 myname/notes-app:1.1
docker push myname/notes-app:1.1
```

Any other machine with Docker can now run it:

```bash
docker run --rm -p 3000:3000 myname/notes-app:1.1
```

> **⚠️ Free repositories are public by default.** Everyone can download the image and see all its files. Check that no secret is inside before pushing.

## Step 7: Save it in Git

```bash
printf 'node_modules/\ndata/\n.env\n' > .gitignore
git init -b main
git add .
git status --short
git commit -m "Add notes app with Dockerfile"
```

Look at the list from `git status` before the commit. `node_modules` should not be there.

## Break it and fix it

Make each change in the Dockerfile, build the image as `notes-app:test`, and run it with `bash deploy.sh test`. Find the cause with `docker ps -a`, `docker logs` and `docker inspect`. Undo the change after each problem.

1. Change the last line to `CMD ["node", "index.js"]`.
2. Remove the line `RUN mkdir /data && chown node:node /data`, and run the image **without** a volume: `docker run --rm notes-app:test`.
3. Change `/health` in the `HEALTHCHECK` to `/status`, and wait about a minute.

<details>
<summary>Causes and fixes</summary>

| Problem | What appears | Cause |
| --- | --- | --- |
| 1 | `Cannot find module '/app/index.js'`, and the container restarts again and again | Wrong file name |
| 2 | `EACCES: permission denied, mkdir '/data'` | The `node` user cannot create a folder in `/` |
| 3 | The app works, but `docker ps` shows `(unhealthy)` | The check calls a page that returns `404` |

</details>

## Extra challenges

1. Add `DELETE /notes/:id`. Note that `notes.length + 1` can then give the same id twice, so a better way to choose ids is needed.
2. Run two containers with the same volume, add notes to both, and compare the lists. What goes wrong?
3. Add this app to `sites.json` from Unit 2 and check it with `healthcheck.py`.

<details>
<summary>Answer for 2</summary>

Each container keeps its own list in memory and writes the whole file, so one overwrites the notes of the other. A file is not a good way to share data between several copies of an app. A database is, and Unit 4 adds one.

</details>

## Clean up

```bash
docker rm -f notes
docker volume rm notes-data      # deletes the saved notes
```

Keep the `~/notes-app` folder for Unit 4.

## Checklist

- [ ] The image builds, and the npm step is cached when only `server.js` changes
- [ ] Notes stay after the container is replaced
- [ ] `whoami` prints `node`
- [ ] The status is `healthy`
- [ ] `docker stop` is quick
- [ ] Version 1.1 and the rollback to 1.0 both work
- [ ] The code is in Git, without `node_modules` or `.env`
