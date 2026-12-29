# 6. Python Scripting Through Code Samples

This topic has two parts:

1. [First scripts](#part-1-first-scripts)
2. [Automation](#part-2-automation)

---

## Part 1: First scripts

Python is used in DevOps for jobs that are too big for a Bash script: reading data, calling APIs and handling errors. It is widely used, easy to read, and usually already installed on Ubuntu.

Other languages do similar work. **Go** is the language of Docker, Kubernetes and Terraform, and **Ruby** is used by older tools such as Chef and Puppet. These notes use Python only.

| Use Bash when | Use Python when |
| --- | --- |
| Running a few commands in order | Working with JSON or APIs |
| The script is short | There are many conditions |
| Moving or copying files | Errors need careful handling |

Each script below solves a real task. New syntax is explained when it appears.

```bash
python3 --version
mkdir -p ~/py-demo && cd ~/py-demo
```

### Script 1: show server information

`server_info.py`:

```python
import platform
import shutil
import socket

disk = shutil.disk_usage("/")
free_gb = disk.free / 1024**3
used_percent = (disk.total - disk.free) / disk.total * 100

print(f"Name:   {socket.gethostname()}")
print(f"System: {platform.system()} {platform.release()}")
print(f"Disk:   {used_percent:.0f}% used, {free_gb:.1f} GB free")
```

```bash
python3 server_info.py
```

Example output:

```text
Name:   devops
System: Linux 6.8.0-50-generic
Disk:   31% used, 6.6 GB free
```

**New here**

- `import` loads a tool. These three come with Python, so nothing needs to be installed.
- Variables have no `let` or `const`.
- `f"...{value}..."` works like a template string in JavaScript. `:.1f` means one decimal place.

### Script 2: disk alert with an exit code

`check_disk.py`:

```python
import shutil
import sys

limit = int(sys.argv[1]) if len(sys.argv) > 1 else 80

disk = shutil.disk_usage("/")
used = (disk.total - disk.free) / disk.total * 100

if used >= limit:
    print(f"WARNING: disk is {used:.0f}% full (limit {limit}%)")
    sys.exit(1)

print(f"OK: disk is {used:.0f}% full")
```

```bash
python3 check_disk.py
python3 check_disk.py 1
echo "exit code: $?"
```

**New here**

- `sys.argv` holds the values typed after the script name.
- `int()` turns text into a number.
- `if` ends with `:`, and the block is marked by **indentation**, not `{ }`. Use four spaces.
- `sys.exit(1)` reports failure, so that cron, CI/CD and other scripts notice it.

### Script 3: check several ports

`check_ports.py`:

```python
import socket

services = [
    {"name": "Nginx", "host": "127.0.0.1", "port": 80},
    {"name": "hello-app", "host": "127.0.0.1", "port": 3000},
    {"name": "GitHub", "host": "github.com", "port": 443},
]


def is_open(host, port):
    try:
        with socket.create_connection((host, port), timeout=3):
            return True
    except OSError:
        return False


for service in services:
    result = "open" if is_open(service["host"], service["port"]) else "CLOSED"
    print(f"{service['name']:<12} {service['port']:<6} {result}")
```

Example output, with Nginx stopped:

```text
Nginx        80     CLOSED
hello-app    3000   open
GitHub       443    open
```

**New here**

- `[ ]` is a **list** and `{ }` is a **dictionary**. They look like a JavaScript array and object, but values are read with `service["name"]`, not `service.name`.
- `def` creates a function.
- `try` / `except` works like `try` / `catch`. `OSError` covers network and file errors.
- `with` closes the connection automatically at the end.
- `:<12` pads the text to 12 characters, so the columns line up.

### Script 4: summarise a log file

Create a log:

```bash
cat > access.log <<'EOF'
10.0.0.5 GET /home 200
10.0.0.8 GET /products 200
10.0.0.5 POST /checkout 500
10.0.0.9 GET /home 200
10.0.0.5 POST /checkout 500
10.0.0.8 GET /old-page 404
10.0.0.9 POST /checkout 500
broken line
10.0.0.5 GET /products 200
EOF
```

`log_summary.py`:

```python
import sys
from collections import Counter

filename = sys.argv[1] if len(sys.argv) > 1 else "access.log"

statuses = Counter()
failed_paths = Counter()
skipped = 0

with open(filename) as file:
    for line in file:
        parts = line.split()
        if len(parts) != 4:
            skipped += 1
            continue

        ip, method, path, status = parts
        statuses[status] += 1
        if status.startswith("5"):
            failed_paths[path] += 1

print("Status codes:")
for status, count in statuses.most_common():
    print(f"  {status}: {count}")

print("Failing paths:")
for path, count in failed_paths.most_common(3):
    print(f"  {path}: {count}")

print(f"Skipped lines: {skipped}")
```

```bash
python3 log_summary.py access.log
```

```text
Status codes:
  200: 4
  500: 3
  404: 1
Failing paths:
  /checkout: 3
Skipped lines: 1
```

**New here**

- `for line in file` reads one line at a time, so even a very large log does not fill the memory.
- `Counter` counts things, like `sort | uniq -c` in Bash.
- `ip, method, path, status = parts` works like destructuring in JavaScript.
- `continue` goes to the next line. Real logs contain broken lines, and one of them should not stop the script.

### Script 5: read settings from JSON

Settings should stay outside the code. Then the same script works for development and production.

`settings.json`:

```json
{
  "app": "shop",
  "port": 3000,
  "servers": ["web1", "web2"]
}
```

`show_settings.py`:

```python
import json
import os
import sys

try:
    with open("settings.json") as file:
        settings = json.load(file)
except FileNotFoundError:
    sys.exit("settings.json is missing")
except json.JSONDecodeError as error:
    sys.exit(f"settings.json is not valid JSON: {error}")

environment = os.environ.get("APP_ENV", "development")
port = settings.get("port", 8080)

print(f"{settings['app']} runs on port {port} in {environment}")
for number, server in enumerate(settings["servers"], start=1):
    print(f"{number}. {server}")
```

```bash
python3 show_settings.py
APP_ENV=production python3 show_settings.py
```

```text
shop runs on port 3000 in development
1. web1
2. web2
shop runs on port 3000 in production
1. web1
2. web2
```

**New here**

- `json.load` is like `JSON.parse`, but reads from a file.
- `os.environ.get("APP_ENV", "development")` is like `process.env.APP_ENV || "development"`.
- `.get("port", 8080)` returns a default when the key is missing. `settings["port"]` would stop with a `KeyError`.
- `sys.exit("text")` prints the text to the error output and returns exit code 1.

### JavaScript and Python side by side

| JavaScript | Python |
| --- | --- |
| `import { readFile } from "node:fs/promises"` | `from pathlib import Path` |
| `const x = 5` | `x = 5` |
| `` `Hi ${name}` `` | `f"Hi {name}"` |
| `true`, `false`, `null` | `True`, `False`, `None` |
| `&&`, `\|\|`, `!` | `and`, `or`, `not` |
| `===` | `==` |
| `else if` | `elif` |
| `list.length` | `len(list)` |
| `list.push(x)` | `list.append(x)` |
| `list.map(x => x * 2)` | `[x * 2 for x in list]` |
| `// comment` | `# comment` |

### Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `IndentationError` | Spaces do not line up | Use four spaces everywhere |
| `KeyError: 'port'` | The key is not in the dictionary | Use `.get("port", default)` |
| `TypeError: can only concatenate str` | Text and number joined with `+` | Use an f-string |
| `ModuleNotFoundError` | The package is not installed | Check the name, or install it as shown in Part 2 |

Read a Python error **from the bottom**. The last line says what went wrong, and the line above it shows where.

### Practice

1. Add PostgreSQL (port 5432) to `check_ports.py`, and make the script exit with code 1 when any port is closed.
2. Extend `log_summary.py` to show the three most active IP addresses.
3. Remove a comma from `settings.json` and run the script. Read the message and fix the file.

<details>
<summary>Answers</summary>

1. Add the service to the list and replace the last loop. `import sys` is also needed at the top.

```python
failed = False
for service in services:
    ok = is_open(service["host"], service["port"])
    print(f"{service['name']:<12} {service['port']:<6} {'open' if ok else 'CLOSED'}")
    if not ok:
        failed = True

sys.exit(1 if failed else 0)
```

2. Add `ips = Counter()` at the top and `ips[ip] += 1` in the loop, then print `ips.most_common(3)`.
3. The message gives the line and column of the problem.

</details>

---

## Part 2: Automation

This part uses Python for four common jobs: cleaning up files, running commands, calling APIs, and building a proper command-line tool.

```bash
mkdir -p ~/py-demo && cd ~/py-demo
```

### Job 1: delete old log files

Old logs fill the disk. This script finds them, but deletes nothing until `--delete` is given.

`clean_logs.py`:

```python
import argparse
import time
from pathlib import Path

parser = argparse.ArgumentParser(description="Remove old .log files")
parser.add_argument("folder", type=Path)
parser.add_argument("--days", type=int, default=7)
parser.add_argument("--delete", action="store_true", help="really delete the files")
args = parser.parse_args()

if not args.folder.is_dir():
    parser.error(f"folder not found: {args.folder}")

oldest_allowed = time.time() - args.days * 24 * 60 * 60
count = 0

for path in sorted(args.folder.glob("*.log")):
    if path.stat().st_mtime < oldest_allowed:
        count += 1
        if args.delete:
            path.unlink()
            print(f"Deleted {path.name}")
        else:
            print(f"Would delete {path.name}")

print(f"Old files found: {count}")
```

Create test files, two of them with an old date:

```bash
mkdir -p logs
touch logs/today.log
touch -t 202601010000 logs/old1.log logs/old2.log

python3 clean_logs.py logs
python3 clean_logs.py logs --delete
ls logs
```

```text
Would delete old1.log
Would delete old2.log
Old files found: 2
Deleted old1.log
Deleted old2.log
Old files found: 2
today.log
```

**New here**

- `argparse` reads options and creates a help page. Try `python3 clean_logs.py --help`.
- `Path` works with files and folders. `glob("*.log")` finds matching names.
- Showing the plan first is called a **dry run**. Any script that deletes something should have one. Terraform does the same with `terraform plan`.

### Job 2: run Linux commands

`git_report.py` shows the state of a Git repository:

```python
import subprocess
import sys


def run(*command):
    result = subprocess.run(command, capture_output=True, text=True)
    if result.returncode != 0:
        sys.exit(f"Command failed: {' '.join(command)}\n{result.stderr.strip()}")
    return result.stdout.strip()


branch = run("git", "branch", "--show-current")
commit = run("git", "log", "-1", "--format=%h %s")
changes = run("git", "status", "--porcelain").splitlines()

print(f"Branch:  {branch}")
print(f"Commit:  {commit}")
print(f"Changed files: {len(changes)}")
```

Run it inside any repository, for example `hello-app` from Unit 1:

```bash
cd ~/hello-app
python3 ~/py-demo/git_report.py
```

Example output:

```text
Branch:  main
Commit:  3f2a91c Add hello app and setup script
Changed files: 0
```

**New here**

- `subprocess.run` starts a command. `returncode` is its exit code.
- `*command` collects all values into one group, like `...command` in JavaScript.

> **⚠️ Pass the command as separate values**, as above. Building one long text with `shell=True` is dangerous: a file name such as `x; rm -rf ~` would run as a second command.

### Job 3: call an API

`repo_info.py` asks the GitHub API about a repository:

```python
import json
import sys
import urllib.error
import urllib.request

repo = sys.argv[1] if len(sys.argv) > 1 else "docker/compose"
url = f"https://api.github.com/repos/{repo}"
request = urllib.request.Request(url, headers={"User-Agent": "py-demo"})

try:
    with urllib.request.urlopen(request, timeout=10) as response:
        data = json.load(response)
except urllib.error.HTTPError as error:
    sys.exit(f"GitHub answered with status {error.code}")
except OSError as error:
    sys.exit(f"Could not reach GitHub: {error}")

print(f"Name:     {data['full_name']}")
print(f"Language: {data['language']}")
print(f"Stars:    {data['stargazers_count']}")
print(f"Issues:   {data['open_issues_count']}")
```

```bash
python3 repo_info.py
python3 repo_info.py kubernetes/kubernetes
python3 repo_info.py nobody/not-a-real-repo
```

The last one prints `GitHub answered with status 404`.

**New here**

- `timeout=10` is important. Without it, a script can wait for a very long time.
- `HTTPError` means that the server answered with an error. `OSError` means that there was no usable connection. `HTTPError` must come first, because it is a special kind of `OSError`.
- GitHub limits the number of requests without a login. Status `403` or `429` can mean that the limit was reached.

#### Keep tokens out of the code

Private APIs need a token. Read it from the environment:

```python
import os
import sys

token = os.environ.get("API_TOKEN")
if not token:
    sys.exit("API_TOKEN is not set")

headers = {"Authorization": f"Bearer {token}"}
print("Token loaded")
```

Never print the token itself, and never save it in Git.

### Job 4: retry when something fails for a moment

Networks fail for short moments. Trying again often helps, with a longer wait each time.

`retry.py`:

```python
import time
import urllib.request


def fetch(url, attempts=3):
    for attempt in range(1, attempts + 1):
        try:
            with urllib.request.urlopen(url, timeout=3) as response:
                return response.status
        except OSError as error:
            print(f"Attempt {attempt} failed: {error}")
            if attempt < attempts:
                time.sleep(2 ** (attempt - 1))
    return None


status = fetch("http://127.0.0.1:9999")
print("Result:", status or "gave up")
```

```bash
python3 retry.py
```

On Linux, the output is:

```text
Attempt 1 failed: <urlopen error [Errno 111] Connection refused>
Attempt 2 failed: <urlopen error [Errno 111] Connection refused>
Attempt 3 failed: <urlopen error [Errno 111] Connection refused>
Result: gave up
```

The waits are 1 second and then 2 seconds. Set a limit on attempts, so that a script never repeats forever.

### Install extra packages

The scripts above need only Python itself. Some tasks use extra packages, such as `boto3` for AWS. Install them in a **virtual environment**, which is a separate folder for one project, similar to `node_modules`.

```bash
sudo apt install -y python3-venv

mkdir -p ~/venv-demo && cd ~/venv-demo
python3 -m venv .venv
source .venv/bin/activate

pip install requests
pip freeze > requirements.txt
python -c "import requests; print(requests.get('https://example.com', timeout=10).status_code)"

deactivate
```

| Python | Node.js |
| --- | --- |
| `.venv/` | `node_modules/` |
| `requirements.txt` | `package.json` |
| `pip install -r requirements.txt` | `npm install` |

Add `.venv/` to `.gitignore`.

Without a virtual environment, recent Ubuntu versions refuse `pip install` with `externally-managed-environment`. This protects the Python that the system itself uses.

### Practice

1. Add a `--pattern` option to `clean_logs.py`, so it can also handle `*.tmp`. The default stays `*.log`.
2. Change `repo_info.py` to accept several repositories and print one line for each.
3. Write `services.py`, which uses `systemctl is-active` to print the state of `nginx`, `ssh` and `hello-app`.

<details>
<summary>Answers</summary>

1. Add the option and use it in the loop:

```python
parser.add_argument("--pattern", default="*.log")
# then: args.folder.glob(args.pattern)
```

2. Move the request into a function, then loop over `sys.argv[1:]`. Print an error for a failed repository and continue, instead of using `sys.exit`.

3. `services.py`:

```python
import subprocess

for name in ["nginx", "ssh", "hello-app"]:
    result = subprocess.run(
        ["systemctl", "is-active", name], capture_output=True, text=True
    )
    print(f"{name:<12} {result.stdout.strip()}")
```

</details>

---

## Summary

- Use `argparse` for options and `pathlib` for files.
- Pass commands to `subprocess.run` as separate values.
- Every network call needs a timeout and error handling.
- Scripts that delete should show the plan first.

**Next:** [Practice Project: a Health-Check Script](07-practice-project.md)
