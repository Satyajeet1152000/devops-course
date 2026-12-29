# 7. Practice Project: a Health-Check Script

**Goal:** a Python script that checks several websites, explains what is wrong, writes a log, and runs every five minutes.

```text
sites.json ──► healthcheck.py ──► screen
                    │         ──► health.log
                    └──────────► exit code: 0 = all good, 1 = problem
```

This uses DNS, ports, HTTP and Python from Unit 2, and `hello-app` from the [Unit 1 project](../unit-01-devops-and-linux/08-practice-project.md).

## What to check

A status code alone is not enough. A wrong page can also return `200`, as seen in [Fixing network problems](05-fixing-common-network-problems.md). The script checks three things:

1. Did the site answer in time?
2. Is the status code the expected one?
3. Does the page contain the expected text?

## Step 1: List the sites

```bash
mkdir -p ~/healthcheck && cd ~/healthcheck
```

`sites.json`:

```json
[
  {
    "name": "hello-app",
    "url": "http://127.0.0.1:3000/health",
    "text": "\"status\":\"ok\""
  },
  {
    "name": "missing page",
    "url": "http://127.0.0.1:3000/missing",
    "status": 404
  },
  {
    "name": "example.com",
    "url": "https://example.com"
  }
]
```

`status` is optional and defaults to 200. `text` is optional too. The `\"` is how a quote is written inside JSON text.

The second entry shows that an expected `404` counts as success.

## Step 2: Write the script

`healthcheck.py`:

```python
#!/usr/bin/env python3
"""Check a list of websites and report problems."""

import argparse
import http.client
import json
import sys
import time
import urllib.error
import urllib.request
from datetime import datetime
from pathlib import Path


def check(site, timeout):
    """Return (ok, message) for one site."""
    start = time.monotonic()
    try:
        with urllib.request.urlopen(site["url"], timeout=timeout) as response:
            status = response.status
            body = response.read().decode("utf-8", errors="replace")
    except urllib.error.HTTPError as error:
        status = error.code
        body = error.read().decode("utf-8", errors="replace")
    except (OSError, http.client.HTTPException) as error:
        return False, f"no answer: {getattr(error, 'reason', error)}"

    milliseconds = (time.monotonic() - start) * 1000
    expected_status = site.get("status", 200)
    expected_text = site.get("text", "")

    if status != expected_status:
        return False, f"status {status}, expected {expected_status}"
    if expected_text not in body:
        return False, f"text not found: {expected_text}"
    return True, f"status {status}, {milliseconds:.0f} ms"


def check_with_retry(site, timeout, attempts):
    """Try again before reporting a problem."""
    for attempt in range(1, attempts + 1):
        ok, message = check(site, timeout)
        if ok:
            break
        if attempt < attempts:
            time.sleep(1)
    return ok, message


def load_sites(path):
    try:
        return json.loads(path.read_text())
    except FileNotFoundError:
        sys.exit(f"File not found: {path}")
    except json.JSONDecodeError as error:
        sys.exit(f"{path} is not valid JSON: {error}")


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--config", type=Path, default=Path("sites.json"))
    parser.add_argument("--log", type=Path, help="also write results to this file")
    parser.add_argument("--timeout", type=float, default=5)
    parser.add_argument("--attempts", type=int, default=2)
    args = parser.parse_args()
    if args.attempts < 1:
        parser.error("--attempts must be at least 1")

    failures = 0
    lines = []

    for site in load_sites(args.config):
        ok, message = check_with_retry(site, args.timeout, args.attempts)
        if not ok:
            failures += 1
        now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        line = f"{now} {'OK  ' if ok else 'FAIL'} {site['name']}: {message}"
        print(line)
        lines.append(line)

    if args.log:
        with args.log.open("a") as file:
            file.write("\n".join(lines) + "\n")

    sys.exit(1 if failures else 0)


if __name__ == "__main__":
    main()
```

How it works:

| Part | Job |
| --- | --- |
| `check` | Checks one site and gives a clear reason for a failure |
| `check_with_retry` | Avoids false alarms from one short network problem |
| `load_sites` | Reads the settings, with a helpful error |
| `main` | Reads options, runs all checks, sets the exit code |
| `if __name__ == "__main__"` | Runs `main` only when the file is started directly |

## Step 3: Run it

```bash
python3 healthcheck.py
echo "exit code: $?"
```

Example output:

```text
2026-12-28 10:00:00 OK   hello-app: status 200, 4 ms
2026-12-28 10:00:00 OK   missing page: status 404, 2 ms
2026-12-28 10:00:00 OK   example.com: status 200, 95 ms
exit code: 0
```

## Step 4: Test the failures

A health check is useful only if it notices problems. Test each kind.

**The app is down**

```bash
sudo systemctl stop hello-app
python3 healthcheck.py
echo "exit code: $?"
sudo systemctl start hello-app
```

```text
... FAIL hello-app: no answer: [Errno 111] Connection refused
```

The *missing page* entry fails too, because it is on the same app. The exit code is 1.

**Other failures**

Create `broken.json`:

```json
[
  { "name": "wrong name", "url": "http://no-such-site.invalid" },
  { "name": "wrong path", "url": "http://127.0.0.1:3000/nothing" },
  { "name": "wrong text", "url": "http://127.0.0.1:3000/", "text": "Welcome to the shop" },
  { "name": "no answer", "url": "http://192.0.2.1" }
]
```

```bash
python3 healthcheck.py --config broken.json --timeout 2
```

```text
... FAIL wrong name: no answer: [Errno -2] Name or service not known
... FAIL wrong path: status 404, expected 200
... FAIL wrong text: text not found: Welcome to the shop
... FAIL no answer: no answer: timed out
```

Each message points to a different layer: name, path, content and network. The exact words of the first one can vary by system.

## Step 5: Run it every five minutes

```bash
crontab -e
```

Add this line:

```text
*/5 * * * * /usr/bin/python3 $HOME/healthcheck/healthcheck.py --config $HOME/healthcheck/sites.json --log $HOME/healthcheck/health.log > /dev/null 2>&1
```

Full paths are needed, because cron does not start in the project folder. If `crontab` is missing, run `sudo apt install -y cron`.

Wait for the next run, then look at the results:

```bash
tail -n 6 ~/healthcheck/health.log
grep -c FAIL ~/healthcheck/health.log
```

To test it faster, use `* * * * *` for every minute and change it back afterwards.

## Step 6: Save it in Git

```bash
cd ~/healthcheck
printf '*.log\n__pycache__/\n' > .gitignore
git init -b main
git add .gitignore healthcheck.py sites.json
git commit -m "Add website health check"
```

## Limits of this script

- It runs on the same machine as the app. If the whole machine stops, no alert is sent. Real monitoring runs somewhere else.
- It writes a log, but nobody is told. Challenge 2 improves this.
- It keeps no graphs or history. Unit 11 uses Prometheus and Grafana for that.

## Extra challenges

1. **Slow sites:** add an optional `max_ms` for each site, and fail when the answer takes longer.
2. **Alerts:** when a check fails, send a message to a chat webhook, such as Discord or Slack. Read the address from an environment variable called `WEBHOOK_URL`.
3. **Certificates:** warn when an HTTPS certificate expires in less than 14 days.

<details>
<summary>Answer for 1</summary>

Add this in `check`, just before the last `return`:

```python
    limit = site.get("max_ms")
    if limit is not None and milliseconds > limit:
        return False, f"too slow: {milliseconds:.0f} ms, limit {limit} ms"
```

Then add `"max_ms": 500` to a site in `sites.json`.

</details>

<details>
<summary>Answer for 2</summary>

Add `import os` at the top and this function:

```python
def send_alert(text):
    webhook = os.environ.get("WEBHOOK_URL")
    if not webhook:
        return
    # Discord reads "content". Slack reads "text".
    data = json.dumps({"content": text}).encode()
    request = urllib.request.Request(
        webhook,
        data=data,
        headers={"Content-Type": "application/json", "User-Agent": "healthcheck"},
    )
    try:
        urllib.request.urlopen(request, timeout=5).close()
    except OSError as error:
        print(f"Alert was not sent: {error}", file=sys.stderr)
```

In `main`, call `send_alert(line)` when `ok` is false. The webhook address works like a password, so keep it out of Git.

</details>

<details>
<summary>Answer for 3</summary>

```python
import socket
import ssl
import time


def days_left(host):
    context = ssl.create_default_context()
    with socket.create_connection((host, 443), timeout=5) as connection:
        with context.wrap_socket(connection, server_hostname=host) as secure:
            expires = secure.getpeercert()["notAfter"]
    return int((ssl.cert_time_to_seconds(expires) - time.time()) / 86400)


print(days_left("example.com"), "days left")
```

An expired certificate raises an error during the connection, so that case needs `except ssl.SSLError`.

</details>

## Checklist

- [ ] All three sites in `sites.json` show `OK`
- [ ] Stopping `hello-app` gives `FAIL` and exit code 1
- [ ] All four cases in `broken.json` give a different message
- [ ] The log grows every five minutes
- [ ] No password, token or webhook address is in Git

In Unit 3, `hello-app` goes into a container. This script can check it there without any change.
