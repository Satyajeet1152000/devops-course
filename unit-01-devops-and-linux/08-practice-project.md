# 8. Practice Project: Install and Start an App with One Script

**Goal:** on a fresh Ubuntu machine, one command installs a Node.js app, runs it as a service, and checks that it works.

```text
sudo bash setup.sh
      │
      ├─ 1. install Node.js and curl, if missing
      ├─ 2. create a user for the app
      ├─ 3. copy the app to /opt/hello-app
      ├─ 4. create and start a systemd service
      └─ 5. check http://localhost:3000/health
```

This uses everything from Unit 1: files, permissions, services, packages, an editor, Bash and Git.

## Step 1: Create the app

```bash
mkdir -p ~/hello-app && cd ~/hello-app
nano package.json
nano server.js
```

`package.json`:

```json
{
  "name": "hello-app",
  "version": "1.0.0",
  "private": true,
  "type": "module"
}
```

`"type": "module"` turns on `import` and `export`, the modern way to connect JavaScript files.

`server.js`:

```js
import { createServer } from "node:http";

const port = Number(process.env.PORT || 3000);

const server = createServer((req, res) => {
  console.log(`${req.method} ${req.url}`);

  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
    return;
  }

  if (req.url === "/") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Hello from the DevOps app\n");
    return;
  }

  res.writeHead(404, { "Content-Type": "text/plain" });
  res.end("Not found\n");
});

server.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```

The app needs no npm packages. The `/health` page gives scripts, and later Docker and Kubernetes, an easy way to ask "is the app working?"

## Step 2: Write the setup script

`setup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

app_name="hello-app"
app_dir="/opt/$app_name"
port=3000
script_dir="$(cd "$(dirname "$0")" && pwd)"

log() {
  echo "[setup] $1"
}

if [[ "$(id -u)" -ne 0 ]]; then
  echo "Run this script with sudo" >&2
  exit 1
fi

# 1. Packages
if [[ -x /usr/bin/node && -x /usr/bin/curl ]]; then
  log "Node.js and curl are already installed"
else
  log "Installing Node.js and curl"
  apt-get update
  apt-get install -y nodejs curl
fi

# 2. User that runs the app
if id "$app_name" > /dev/null 2>&1; then
  log "User $app_name already exists"
else
  log "Creating user $app_name"
  useradd --system --no-create-home --shell /usr/sbin/nologin "$app_name"
fi

# 3. App files: owned by root, readable by the app
log "Copying the app to $app_dir"
mkdir -p "$app_dir"
install -o root -g root -m 644 "$script_dir/package.json" "$script_dir/server.js" "$app_dir/"

# 4. Service
log "Creating the service"
cat > "/etc/systemd/system/$app_name.service" <<EOF
[Unit]
Description=Hello DevOps app
After=network.target

[Service]
User=$app_name
WorkingDirectory=$app_dir
Environment=PORT=$port
ExecStart=/usr/bin/node $app_dir/server.js
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable "$app_name"
systemctl restart "$app_name"

# 5. Health check
log "Waiting for the app"
for attempt in {1..10}; do
  if curl -fsS "http://localhost:$port/health" > /dev/null 2>&1; then
    log "App is running: http://localhost:$port"
    exit 0
  fi
  sleep 1
done

log "The app did not start. Last log lines:"
journalctl -u "$app_name" -n 20 --no-pager
exit 1
```

Some choices worth noticing:

| Choice | Reason |
| --- | --- |
| A separate `hello-app` user | The app does not run as root |
| Files owned by `root` | The app can read its code but cannot change it |
| `/usr/bin/node` is checked | The service needs this exact path. Node.js from `nvm` lives in a home folder, where the service user may have no access |
| A loop around `curl` | The app may need a moment to start |
| `exit 1` at the end | A pipeline can see that the setup failed |

## Step 3: Run it

```bash
bash -n setup.sh
sudo bash setup.sh
```

The last line should be:

```text
[setup] App is running: http://localhost:3000
```

## Step 4: Check it

```bash
curl http://localhost:3000
curl http://localhost:3000/health
systemctl status hello-app --no-pager
journalctl -u hello-app -n 10 --no-pager
```

The first two commands print:

```text
Hello from the DevOps app
{"status":"ok"}
```

Confirm three more things:

1. **It is safe to run again:** run `sudo bash setup.sh` a second time. It should succeed and skip what already exists.
2. **It survives a crash:** run `sudo systemctl kill -s SIGKILL hello-app`, wait 3 seconds, and call `/health`.
3. **It survives a reboot:** restart the machine (`sudo reboot`, or `wsl --shutdown` in PowerShell for WSL), open it again, and call `/health`.

## Step 5: Save it in Git

```bash
git init -b main
git add package.json server.js setup.sh
git commit -m "Add hello app and setup script"
```

Create an empty repository on GitHub, then connect and push using the commands GitHub shows.

## Break it and fix it

Make each change, see the failure, and find the cause using only `systemctl status`, `journalctl`, `ls -l` and `ss`. Run `sudo bash setup.sh` at the end to return to a working state.

**Problem 1: unreadable file**

```bash
sudo chmod 600 /opt/hello-app/server.js
sudo systemctl restart hello-app
```

**Problem 2: port already in use**

```bash
sudo systemctl stop hello-app
python3 -m http.server 3000 > /dev/null 2>&1 &
sudo systemctl start hello-app
```

**Problem 3: wrong path**

```bash
sudo sed -i 's/server.js/app.js/' /etc/systemd/system/hello-app.service
sudo systemctl daemon-reload
sudo systemctl restart hello-app
```

<details>
<summary>Causes and fixes</summary>

| Problem | Clue in the logs | Fix |
| --- | --- | --- |
| 1 | `EACCES: permission denied` | `sudo chmod 644 /opt/hello-app/server.js`, then restart |
| 2 | `EADDRINUSE: address already in use` | `pkill -f "http.server 3000"`, then restart |
| 3 | `Cannot find module '/opt/hello-app/app.js'` | Correct the path, run `daemon-reload`, then restart |

If systemd reports that the start was repeated too quickly, run `sudo systemctl reset-failed hello-app` and start it again.

</details>

## Extra challenges

1. Let the port be chosen: `sudo bash setup.sh 8080`, with 3000 as the default.
2. Write `remove.sh`, which stops the service and removes the service file, the app folder and the user.
3. Add a `/version` page that returns `1.0.0`, deploy it with `setup.sh`, and check it with `curl`.

<details>
<summary>Answer for 1 and 2</summary>

For 1, change one line in `setup.sh`:

```bash
port="${1:-3000}"
```

For 2, `remove.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ "$(id -u)" -ne 0 ]]; then
  echo "Run this script with sudo" >&2
  exit 1
fi

systemctl disable --now hello-app || true
rm -f /etc/systemd/system/hello-app.service
systemctl daemon-reload
rm -rf /opt/hello-app
userdel hello-app || true
echo "hello-app is removed"
```

</details>

## Checklist

- [ ] `setup.sh` works on a fresh Ubuntu machine
- [ ] Running it twice causes no error
- [ ] The app does not run as root
- [ ] The app returns after a crash and after a reboot
- [ ] All three broken cases were found and fixed
- [ ] The code is on GitHub

Keep `hello-app`. In Unit 3 the same app goes into a Docker container, and most of this script is replaced by a short Dockerfile.
