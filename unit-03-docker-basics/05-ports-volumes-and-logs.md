# 5. Ports, Volumes and Logs

This topic has three parts:

1. [Ports and settings](#part-1-ports-and-settings)
2. [Volumes](#part-2-volumes)
3. [Logs and debugging](#part-3-logs-and-debugging)

---

## Part 1: Ports and settings

A container has its own network and its own environment. This part shows how to reach an app inside it, and how to configure the app without changing the image.

The examples use `hello-app:1.0` from [Writing a Dockerfile](04-writing-a-dockerfile.md).

### Publish a port

Without `-p`, the app runs but cannot be reached through `localhost`:

```bash
docker run -d --name hello hello-app:1.0
curl http://localhost:3000
```

```text
curl: (7) Failed to connect to localhost port 3000 ...
```

Publish the port:

```bash
docker rm -f hello
docker run -d --name hello -p 8080:3000 hello-app:1.0
curl http://localhost:8080
```

```text
Hello from the DevOps app
```

```text
        -p 8080 : 3000
           │      │
   machine ┘      └ container
```

The left side can be any free port. The right side must be the port on which the app listens.

### Several containers, same app

Every container has its own port 3000, so there is no conflict inside:

```bash
docker run -d --name hello2 -p 8081:3000 hello-app:1.0
docker run -d --name hello3 -p 8082:3000 hello-app:1.0
docker ps --format 'table {{.Names}}\t{{.Ports}}'

docker rm -f hello hello2 hello3
```

### Who can reach the port?

| Option | Reachable from |
| --- | --- |
| `-p 3000:3000` | Every network that reaches the machine |
| `-p 127.0.0.1:3000:3000` | This machine only |
| No `-p` | Not published at all |

On a server with Nginx in front, the second form is the right one: Nginx can reach the app, but visitors cannot go around Nginx.

> **⚠️** On Linux, ports published by Docker are normally not blocked by the UFW firewall. Never publish a database with `-p 5432:5432` on a public server.

### Example: published, but still not reachable

This is one of the most common Docker problems. Create an app that listens only on `127.0.0.1`:

```bash
mkdir -p ~/port-demo && cd ~/port-demo

echo '{ "type": "module" }' > package.json

cat > server.js <<'EOF'
import { createServer } from "node:http";
const host = process.env.HOST || "127.0.0.1";

createServer((req, res) => res.end("It works\n"))
  .listen(3000, host, () => console.log(`Listening on ${host}:3000`));
EOF

cat > Dockerfile <<'EOF'
FROM node:26-alpine
WORKDIR /app
COPY package.json server.js ./
CMD ["node", "server.js"]
EOF

docker build -t port-demo .
docker run -d --name port-demo -p 3000:3000 port-demo
sleep 1
curl http://localhost:3000
```

The request fails, often with `Connection reset by peer` or `Empty reply from server`. The container is running and the port is published, so what is wrong?

```bash
docker logs port-demo
```

```text
Listening on 127.0.0.1:3000
```

Inside a container, `127.0.0.1` means **the container itself**. Traffic from outside arrives on another address. The app must listen on `0.0.0.0`:

```bash
docker rm -f port-demo
docker run -d --name port-demo -p 3000:3000 -e HOST=0.0.0.0 port-demo
sleep 1
curl http://localhost:3000
```

```text
It works
```

```bash
docker rm -f port-demo
```

The same rule explains another surprise: an app in a container cannot reach a database on the laptop through `localhost`. Unit 4 shows how containers find each other by name.

### Settings with environment variables

One image should work everywhere: development, testing and production. Only the settings change.

```bash
docker run --rm -e PORT=5000 -e APP_ENV=production hello-app:1.0 \
  node -e "console.log(process.env.PORT, process.env.APP_ENV)"
```

```text
5000 production
```

`-e` replaces the default from `ENV` in the Dockerfile.

#### Many settings: use a file

`app.env`:

```text
PORT=3000
APP_ENV=development
LOG_LEVEL=debug
```

```bash
docker run -d --name hello --env-file app.env -p 3000:3000 hello-app:1.0
docker exec hello env | sort
docker rm -f hello
```

In an env file, write no quotes around values, because they can become part of the value.

### Secrets

Environment variables are convenient for passwords, but they are **not hidden**:

```bash
docker run -d --name demo -e DB_PASSWORD=example-only alpine:3.23 sleep 60
docker inspect -f '{{.Config.Env}}' demo
docker rm -f demo
```

Anyone who can use Docker on the machine can read the value. Basic rules:

| Rule | Reason |
| --- | --- |
| Never write a secret in a Dockerfile with `ENV`, `ARG` or `COPY` | It stays in the image, and everyone with the image can read it |
| Keep `.env` out of Git and out of the image | Use `.gitignore` and `.dockerignore` |
| In production, use a secret store | For example, AWS Secrets Manager or Parameter Store |

See why deleting a secret later does not help:

```dockerfile
FROM alpine:3.23
COPY secret.txt /secret.txt
RUN rm /secret.txt
```

The file is hidden in the final container, but the layer created by `COPY` still contains it.

### Common errors

| Problem | Reason | Check |
| --- | --- | --- |
| `Connection refused` | No `-p`, or the wrong port on the left | `docker ps`, `docker port <name>` |
| `Connection reset` or `Empty reply` | The app listens on `127.0.0.1`, uses another port, or is still starting | `docker logs <name>` |
| `port is already allocated` | The port on the machine is taken | Use another port on the left |
| The setting has no effect | `-e` was written after the image name | Options go **before** the image name |

The last one is easy to miss:

```bash
docker run --rm -e PORT=5000 hello-app:1.0 env    # right
# docker run --rm hello-app:1.0 -e PORT=5000      # wrong: "-e" is treated as the command
```

### Practice

1. Run `hello-app` so that it listens on port 5000 inside and is reached on port 80 of this machine only.
2. A container shows `0.0.0.0:8080->3000/tcp` in `docker ps`. Which port is typed in the browser?
3. Run one container with `APP_ENV=test` and another with `APP_ENV=production`, from the same image. Print the value from both using `docker exec`.

<details>
<summary>Answers</summary>

1. `docker run -d --name hello -e PORT=5000 -p 127.0.0.1:80:5000 hello-app:1.0`
2. `8080`
3. Use `-e APP_ENV=...` with two names, then `docker exec <name> printenv APP_ENV`.

</details>

---

## Part 2: Volumes

Files created inside a container are removed together with it. A **volume** keeps data outside the container, so the data stays when the container is replaced.

### The problem: lost data

Start a PostgreSQL database and save something:

```bash
docker run -d --name db -e POSTGRES_PASSWORD=example-only postgres:18-alpine

until docker exec db pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done

docker exec db psql -U postgres -c "CREATE TABLE notes (text TEXT);"
docker exec db psql -U postgres -c "INSERT INTO notes VALUES ('Buy milk');"
docker exec db psql -U postgres -c "SELECT * FROM notes;"
```

```text
   text
----------
 Buy milk
(1 row)
```

The `until` line waits, because a database needs a few seconds to start.

Now replace the container, as an update would do:

```bash
docker rm -f -v db
docker run -d --name db -e POSTGRES_PASSWORD=example-only postgres:18-alpine
until docker exec db pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done
docker exec db psql -U postgres -c "SELECT * FROM notes;"
```

```text
ERROR:  relation "notes" does not exist
```

Everything is gone.

```bash
docker rm -f -v db
```

### The fix: a named volume

```bash
docker volume create db-data

docker run -d --name db \
  -e POSTGRES_PASSWORD=example-only \
  -v db-data:/var/lib/postgresql \
  postgres:18-alpine

until docker exec db pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done

docker exec db psql -U postgres -c "CREATE TABLE notes (text TEXT);"
docker exec db psql -U postgres -c "INSERT INTO notes VALUES ('Buy milk');"
```

```text
-v db-data:/var/lib/postgresql
   └──┬──┘ └────────┬────────┘
   volume     folder in the container
```

Replace the container again:

```bash
docker rm -f db

docker run -d --name db \
  -e POSTGRES_PASSWORD=example-only \
  -v db-data:/var/lib/postgresql \
  postgres:18-alpine

until docker exec db pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done
docker exec db psql -U postgres -c "SELECT * FROM notes;"
```

```text
 Buy milk
```

The new container found the old data.

> **⚠️ Use the right folder.** The path depends on the image, so read its page on Docker Hub. PostgreSQL 18 and newer use `/var/lib/postgresql`. Version 17 and older use `/var/lib/postgresql/data`. With a wrong path, no error appears, but the data is lost with the container.

Good to know: `POSTGRES_PASSWORD` is used only when the database is created for the first time. Changing it later has no effect on an existing volume.

### Volume commands

```bash
docker volume ls
docker volume inspect db-data
docker volume rm db-data        # works only when no container uses it
docker volume prune             # remove unused volumes without a name
```

> **⚠️ Removing a volume deletes its data for good.**

### Bind mounts: share a folder

A **bind mount** connects a real folder from the machine to the container. It is very useful during development, because code changes appear without a new build.

```bash
mkdir -p ~/site-demo && cd ~/site-demo
echo "Version 1" > index.html

docker run -d --name site -p 8080:80 \
  -v "$PWD:/usr/share/nginx/html:ro" \
  nginx:alpine

curl http://localhost:8080
echo "Version 2" > index.html
curl http://localhost:8080
```

```text
Version 1
Version 2
```

`:ro` means read only, so the container cannot change the files.

```bash
docker rm -f site
```

#### Live reload for a Node.js app

```bash
cd ~/hello-app
docker run --rm -it -p 3000:3000 \
  -v "$PWD:/app" -w /app \
  node:26-alpine node --watch server.js
```

Edit `server.js` in another terminal, and the app restarts by itself. `Ctrl+C` stops it. No Dockerfile is needed for this.

### Which one to use?

| | Named volume | Bind mount |
| --- | --- | --- |
| Example | `-v db-data:/data` | `-v "$PWD:/app"` |
| Managed by | Docker | The user |
| Good for | Databases and uploaded files | Source code during development, settings files |
| Depends on the machine's folders | No | Yes |

How to tell them apart: a value that starts with `/`, `.` or `$PWD` is a folder. A simple name is a volume.

There is also `--tmpfs /tmp`, which keeps files in memory only and forgets them when the container stops.

### Back up and restore

A volume protects against losing a **container**. It does not protect against a broken disk or a wrong `DELETE`. Databases still need backups.

**Database backup:**

```bash
cd ~
docker exec db pg_dump -U postgres postgres > notes-backup.sql
head -n 5 notes-backup.sql
```

**Test the restore.** A backup that was never restored cannot be trusted:

```bash
docker exec db createdb -U postgres restore_test
docker exec -i db psql -U postgres -d restore_test < notes-backup.sql
docker exec db psql -U postgres -d restore_test -c "SELECT * FROM notes;"
```

`-i` lets the file be sent into the container.

**Any other volume**, copied as an archive:

```bash
docker stop db
docker run --rm \
  -v db-data:/data:ro \
  -v "$PWD:/backup" \
  alpine:3.23 tar -czf /backup/db-data.tar.gz -C /data .
docker start db
ls -lh db-data.tar.gz
```

A small temporary container reads the volume and writes the archive to the current folder. The database is stopped first, so that no file changes during the copy.

### Clean up

```bash
docker rm -f db
docker volume rm db-data
rm -f ~/notes-backup.sql ~/db-data.tar.gz
```

### Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| Data is gone after an update | No volume, or a wrong folder | Check with `docker inspect -f '{{json .Mounts}}' <name>` |
| `Permission denied` when writing | The user in the container cannot write to the folder | Set the owner in the Dockerfile, as in the [project](06-practice-project.md) |
| `node_modules` is missing | A bind mount hides the files that were in the image at that path | Install packages on the machine, or mount only the source folder |
| `volume is in use` | A container still uses it, even a stopped one | `docker ps -a --filter volume=<name>` |

### Practice

1. Start Nginx with a named volume at `/usr/share/nginx/html`, change the page using `docker exec`, replace the container, and check that the page stays.
2. Try to change a file from inside a container that uses a `:ro` mount. What is the message?
3. Which type fits each case: MySQL data, a custom `nginx.conf`, code during development, user photos?

<details>
<summary>Answers</summary>

1. Use `-v web-data:/usr/share/nginx/html` in both `docker run` commands.
2. `Read-only file system`
3. Volume, bind mount, bind mount, volume. On AWS, user photos usually go to S3.

</details>

---

## Part 3: Logs and debugging

When a container does not work, three commands answer most questions:

```bash
docker ps -a             # is it running? what is its exit code?
docker logs <name>       # what did the app say?
docker inspect <name>    # how was it started?
```

The examples use `hello-app:1.0` from [Writing a Dockerfile](04-writing-a-dockerfile.md).

### Read logs

```bash
docker run -d --name hello -p 3000:3000 hello-app:1.0
curl -s http://localhost:3000 > /dev/null
curl -s http://localhost:3000/missing > /dev/null

docker logs hello
```

```text
Listening on port 3000
GET /
GET /missing
```

| Command | Use |
| --- | --- |
| `docker logs -f hello` | Follow live (`Ctrl+C` stops) |
| `docker logs --tail 20 hello` | Last 20 lines |
| `docker logs --since 10m hello` | Last 10 minutes |
| `docker logs -t hello` | Add the time |
| `docker logs hello 2>&1 \| grep missing` | Search, including error output |

**Docker collects what the app prints to the screen.** An app that writes to a file inside the container shows nothing in `docker logs`. In containers, apps should print their logs, with `console.log` and `console.error` in Node.js.

#### Stop logs from filling the disk

By default, Docker's log files can grow without limit. Set one:

```bash
docker rm -f hello
docker run -d --name hello -p 3000:3000 \
  --log-opt max-size=10m --log-opt max-file=3 \
  hello-app:1.0
```

This keeps at most three files of 10 MB.

### Exit codes

`docker ps -a` shows a stopped container as `Exited (code)`.

| Code | Meaning | Look at |
| --- | --- | --- |
| `0` | Finished normally | Was it meant to keep running? |
| `1` | The app reported an error | `docker logs` |
| `125` | Docker could not start the container | The `docker run` options |
| `126` | The command cannot be executed | File permissions |
| `127` | The command was not found | Spelling in `CMD` |
| `137` | Killed by force | Out of memory, or it did not stop in time |
| `143` | Stopped by a normal stop signal | Usually fine |

### Case 1: the container stops at once

```bash
docker run -d --name case1 hello-app:1.0 node app.js
sleep 1
docker ps -a --filter name=case1 --format '{{.Names}}: {{.Status}}'
docker logs case1 2>&1 | grep Error
```

```text
case1: Exited (1) 1 second ago
Error: Cannot find module '/app/app.js'
```

The file name is wrong. To look around in an image that does not start, replace the command with a shell:

```bash
docker run --rm -it hello-app:1.0 sh
```

Inside, `ls -la` shows which files are really there. Type `exit` to leave.

```bash
docker rm case1
```

### Case 2: out of memory

```bash
docker run -d --name case2 --memory 64m node:26-alpine \
  node -e "const a = []; while (true) a.push(Buffer.alloc(1e6, 1));"
sleep 5
docker inspect -f 'code={{.State.ExitCode}} oom={{.State.OOMKilled}}' case2
docker logs case2
```

```text
code=137 oom=true
```

The log is empty, because the app was killed before it could print anything. In a case like this, `docker inspect` is the only clue. The fix is to repair the memory problem in the app, or raise the limit if the app really needs more.

```bash
docker rm case2
```

### Case 3: stopping takes ten seconds

```bash
docker rm -f hello
docker run -d --name hello -p 3000:3000 hello-app:1.0
time docker stop hello
docker inspect -f '{{.State.ExitCode}}' hello
```

It takes about ten seconds, and the code is `137`.

```text
docker stop
   ├─ sends SIGTERM: "please stop"
   ├─ waits 10 seconds
   └─ sends SIGKILL: forced stop → 137
```

The app runs as PID 1 in the container. Linux treats PID 1 in a special way: SIGTERM is ignored unless the program handles it. `hello-app` does not.

Add this to the end of `server.js`:

```js
process.on("SIGTERM", () => {
  console.log("Stopping");
  server.close(() => process.exit(0));
});
```

```bash
cd ~/hello-app
docker build -t hello-app:1.1 .
docker rm -f hello
docker run -d --name hello -p 3000:3000 hello-app:1.1
sleep 1
time docker stop hello
docker inspect -f '{{.State.ExitCode}}' hello
```

The container now stops quickly with code `0`. `server.close` lets current requests finish first, so visitors do not see an error during an update. Kubernetes stops apps in the same way, so this matters even more later.

When the code cannot be changed, `docker run --init` adds a small helper process that passes on the signal.

```bash
docker rm -f hello
```

### Case 4: running, but not answering

Work from the inside to the outside:

```bash
docker run -d --name hello -p 3000:4000 hello-app:1.1

# 1. Is it running?
docker ps --filter name=hello

# 2. What does the app say?
docker logs hello

# 3. Does it answer inside the container?
docker exec hello wget -qO- http://127.0.0.1:3000/health

# 4. Which ports are published?
docker port hello
```

```text
Listening on port 3000
{"status":"ok"}
4000/tcp -> 0.0.0.0:3000
```

The app works inside on port **3000**, but the published port leads to **4000**. The fix is `-p 3000:3000`.

```bash
docker rm -f hello
```

### Restart automatically

Unit 1 used systemd to restart an app after a crash. Docker has its own setting:

```bash
docker run -d --name hello --restart unless-stopped -p 3000:3000 hello-app:1.1
```

| Policy | Restarts |
| --- | --- |
| `no` | Never (default) |
| `on-failure` | After an error code |
| `unless-stopped` | After a crash and after a reboot, unless it was stopped by hand |
| `always` | Like `unless-stopped`, but a container stopped by hand also returns when Docker restarts |

Test it by stopping the app from the inside. Docker applies the policy after a container has been up for about ten seconds, so wait first:

```bash
sleep 10
docker exec hello kill -TERM 1
sleep 2
docker ps --filter name=hello
docker inspect -f 'restarts={{.RestartCount}}' hello
```

The container is running again, and the restart count is 1.

If the status shows `Restarting` again and again, the app crashes at every start. Read `docker logs`; restarting does not fix the cause.

```bash
docker rm -f hello
```

### Health checks

A running process is not always a working app. A `HEALTHCHECK` in the Dockerfile tests the app itself:

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
```

`docker ps` then shows `(healthy)` or `(unhealthy)`.

Plain Docker only **shows** this state and does not restart an unhealthy container. Docker Compose can wait for it, as Unit 4 shows, and Kubernetes has its own checks that also take action.

### Steps for any container problem

```text
1. docker ps -a          running, exited or restarting?
2. docker logs           what does the app say?
3. exit code             error, not found, or killed?
4. docker inspect        settings, ports, volumes, memory
5. docker exec           does it work inside?
6. curl from outside     does it work through the port?
```

### Practice

Find the cause in each case, using the steps above.

```bash
docker run -d --name p1 -p 8080:80 nginx:alpine nginx -g "daemon on;"
docker run -d --name p2 -e PORT=abc hello-app:1.1
docker run -d --name p3 -p 8083:8080 nginx:alpine
```

<details>
<summary>Answers</summary>

1. `p1` shows `Exited (0)`. With `daemon on`, Nginx moves to the background and the main process ends, so the container stops. The main process must stay in the foreground.
2. `p2` shows an error about the port in `docker logs`, because `abc` is not a number.
3. `p3` runs, but Nginx listens on port 80 inside, not 8080. Use `-p 8083:80`.

```bash
docker rm -f p1 p2 p3
```

</details>

---

## Summary

- `-p machine:container` publishes a port.
- Apps in containers must listen on `0.0.0.0`.
- Build one image, and change its behaviour with environment variables.
- Secrets never go into an image.
- Containers are temporary, so data belongs in a volume.
- Use named volumes for data, and bind mounts for development.
- Check the correct folder for each image.
- A volume is not a backup.
- Start with `docker ps -a`, `docker logs` and the exit code.
- `137` means killed: either out of memory or too slow to stop.
- Handle `SIGTERM`, so that the app stops cleanly.
- Print logs to the screen and limit their size.

**Next:** [Practice Project: Put a Notes App in a Container](06-practice-project.md)
