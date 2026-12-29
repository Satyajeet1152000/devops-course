# 5. Practice Project: App and Database with One Command

**Goal:** one command starts the notes app, its database and a proxy. The data is safe, the database is private, and a script makes backups.

```text
            ┌───── front ─────┐      ┌──── back ────┐
visitor ──► proxy (8080) ──► app ──────► app ──► db ──► volume
            └─────────────────┘      └──────────────┘
```

This brings together Compose, networks, small images and security from Unit 4.

## Step 1: Start from the Compose version

Use `~/notes-app` with `app.js`, `server.js`, `store.js` and the Dockerfile from [Docker Compose](01-docker-compose.md). Stop the old version:

```bash
cd ~/notes-app
docker compose down
```

The files at the end of this project:

```text
notes-app/
├── app.js  server.js  store.js
├── package.json  package-lock.json
├── Dockerfile
├── .dockerignore
├── compose.yaml
├── nginx.conf
├── backup.sh
├── .env             ← not in Git
└── .env.example     ← in Git, without the real password
```

## Step 2: Configure the proxy

`nginx.conf`:

```nginx
server {
    listen 80;

    # Ask Docker's name service again, because app addresses can change
    resolver 127.0.0.11 valid=10s;
    set $app http://app:3000;

    location / {
        proxy_pass $app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

By default, Nginx looks up a name only once, when it starts. After an update, the app container can have a new address, and Nginx would answer with `502`. `127.0.0.11` is Docker's own DNS server, and using a variable makes Nginx ask it again.

## Step 3: Write the Compose file

`compose.yaml`:

```yaml
name: notes

services:
  proxy:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [front]
    depends_on:
      app:
        condition: service_healthy
    restart: unless-stopped

  app:
    build: .
    image: notes-app:${APP_VERSION:-2.0}
    environment:
      PGHOST: db
      PGUSER: notes
      PGPASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      PGDATABASE: notes
    networks: [front, back]
    depends_on:
      db:
        condition: service_healthy
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: notes
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      POSTGRES_DB: notes
    volumes:
      - db-data:/var/lib/postgresql
    networks: [back]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U notes -d notes"]
      interval: 3s
      timeout: 3s
      retries: 20
    restart: unless-stopped

networks:
  front:
  back:
    internal: true

volumes:
  db-data:
```

`.env.example`:

```text
APP_VERSION=2.0
DB_PASSWORD=replace-this
```

Create a real password. The existing volume from the earlier note already has one, so keep that password, or remove the old volume if its notes are not needed:

```bash
docker compose down -v      # only if the old notes are not needed

echo "APP_VERSION=2.0" > .env
echo "DB_PASSWORD=$(openssl rand -hex 16)" >> .env
chmod 600 .env

printf 'node_modules\n.git\n.env\n*.sql\n*.sql.gz\nbackups\n' > .dockerignore
printf 'node_modules/\n.env\nbackups/\n' > .gitignore
```

## Step 4: Start and test

```bash
docker compose config --quiet && echo "The file is valid"
docker compose up -d --build
docker compose ps

curl http://localhost:8080/ready
curl -X POST http://localhost:8080/notes \
  -H "Content-Type: application/json" -d '{"text":"Hello Compose"}'
curl http://localhost:8080/notes
```

```text
{"status":"ready"}
{"id":1,"text":"Hello Compose"}
[{"id":1,"text":"Hello Compose"}]
```

## Step 5: Prove every goal

**The data stays**

```bash
docker compose down
docker compose up -d
curl http://localhost:8080/notes
```

**Only the proxy is open to the outside**

```bash
docker compose ps --format 'table {{.Service}}\t{{.Ports}}'
```

Only `proxy` should show an address such as `0.0.0.0:8080->80/tcp`.

**The proxy cannot reach the database**

```bash
docker compose exec proxy nc -zv -w 3 db 5432 || echo "blocked, as planned"
docker compose exec app nc -zv -w 3 db 5432
```

**The app is not root and cannot change its own files**

```bash
docker compose exec app whoami
docker compose exec app touch /app/test || echo "read only, as planned"
```

**The app returns after a crash**

```bash
docker compose exec app kill -TERM 1
sleep 5
docker compose ps app
```

## Step 6: Update without losing data

Add this page to `app.js`, below `/health`:

```js
  app.get("/version", (req, res) => res.json({ version: "2.1" }));
```

```bash
sed -i.bak 's/^APP_VERSION=.*/APP_VERSION=2.1/' .env && rm .env.bak
docker compose up -d --build
curl http://localhost:8080/version
curl http://localhost:8080/notes
```

Only the app is replaced. The database keeps running, and the notes are still there.

Go back to 2.0:

```bash
sed -i.bak 's/^APP_VERSION=.*/APP_VERSION=2.0/' .env && rm .env.bak
docker compose up -d --no-build
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/version
```

The result is `404`, because version 2.0 does not have that page. `--no-build` is important here: it uses the saved 2.0 image instead of building a new one from the changed code.

## Step 7: Back up the database

`backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"

mkdir -p backups
file="backups/notes-$(date +%Y%m%d-%H%M%S).sql.gz"

docker compose exec -T db pg_dump -U notes notes | gzip > "$file.tmp"
mv "$file.tmp" "$file"

echo "Saved $file ($(wc -c < "$file" | tr -d ' ') bytes)"
```

The backup gets its final name only when everything worked. If `pg_dump` fails, `pipefail` stops the script, and no broken file looks like a good backup.

```bash
bash backup.sh
```

Test it by restoring into a second database:

```bash
latest="$(ls -1t backups/*.sql.gz | head -n 1)"
docker compose exec -T db createdb -U notes restore_test
gunzip -c "$latest" | docker compose exec -T db psql -q -U notes -d restore_test
docker compose exec -T db psql -U notes -d restore_test -c "SELECT * FROM notes;"
docker compose exec -T db dropdb -U notes restore_test
```

## Step 8: Scan and save

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  -v trivy-cache:/root/.cache/ \
  aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL --ignore-unfixed notes-app:2.0

git add .
git status --short
git commit -m "Run notes app with Compose, PostgreSQL and Nginx"
```

`.env` and `backups/` must not be in the list from `git status`.

## Break it and fix it

Make one change at a time, run `docker compose up -d`, and find the cause with `docker compose ps -a` and `docker compose logs`. Undo it afterwards.

1. Change `PGHOST: db` to `PGHOST: localhost`.
2. Change `DB_PASSWORD` in `.env` to another value.
3. Remove `back` from the networks of `app`.
4. In `nginx.conf`, change port 3000 to 3001, then run `docker compose restart proxy`.

<details>
<summary>Causes and fixes</summary>

| Case | What appears | Cause |
| --- | --- | --- |
| 1 | `Could not start: connect ECONNREFUSED 127.0.0.1:5432`, or an empty reason, and the app restarts again and again | Inside the container, `localhost` is the app itself |
| 2 | `password authentication failed for user "notes"` | The volume still has the first password |
| 3 | `getaddrinfo ENOTFOUND db`, or a similar name error | The app and the database share no network |
| 4 | The proxy returns `502 Bad Gateway`, while the app is healthy | Nothing listens on port 3001 |

In case 2, the clean way to change a password is inside the database, followed by the same change in `.env`:

```bash
docker compose exec db psql -U notes -c '\password notes'
```

</details>

## Extra challenges

1. Add a cache with Redis (`redis:8-alpine`) on the `back` network, and count the visits to `/notes`.
2. Run two copies of the app: `docker compose up -d --scale app=2`. Send ten requests and look at `docker compose logs app`. Who answers?
3. Add the project to `sites.json` from Unit 2 and check `/ready` every five minutes.

<details>
<summary>Answer for 2</summary>

Both copies usually answer, because Docker's DNS returns both addresses and Nginx uses them in turn. It works only because the app has no published port of its own; two containers cannot share one port on the machine. The notes are correct in both copies, because the data is in the database and not in the app.

</details>

## Clean up

```bash
docker compose down          # keeps the notes
# docker compose down -v     # deletes the notes too
```

Keep the project. Unit 5 builds and tests it automatically.

## Checklist

- [ ] `docker compose up -d` starts everything on a fresh machine
- [ ] Notes stay after `docker compose down` and `up`
- [ ] Only the proxy has a published port
- [ ] The app runs as `node` with read-only files
- [ ] The update to 2.1 and the return to 2.0 work
- [ ] A backup was made **and** restored
- [ ] `.env` is not in Git, and `.env.example` is
