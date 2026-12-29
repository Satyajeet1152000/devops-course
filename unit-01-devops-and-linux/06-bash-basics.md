# 6. Bash Basics

Bash is the language of the Linux terminal. Any command that works in the terminal can go in a file and run as a script. CI/CD pipelines, Dockerfiles and server setup all use shell commands like these.

## First script

```bash
mkdir -p ~/bash-demo && cd ~/bash-demo

cat > info.sh <<'EOF'
#!/usr/bin/env bash
echo "User:   $(whoami)"
echo "Folder: $(pwd)"
echo "Date:   $(date +%F)"
EOF

chmod +x info.sh
./info.sh
```

- `#!/usr/bin/env bash` tells Linux to run the file with Bash.
- `$(command)` is replaced by the output of that command.

## Variables

```bash
app="shop"
port=3000
echo "Starting $app on port $port"
echo "Log file: ${app}_server.log"
```

```text
Starting shop on port 3000
Log file: shop_server.log
```

| Rule | Right | Wrong |
| --- | --- | --- |
| No spaces around `=` | `port=3000` | `port = 3000` |
| Quotes around variables | `rm "$file"` | `rm $file` |

**Why quotes matter:**

```bash
file="my report.txt"
touch "$file"
ls $file      # looks for two files: "my" and "report.txt"
ls "$file"    # finds "my report.txt"
```

Double quotes replace variables with their values. Single quotes keep the text exactly as written:

```bash
echo "Port: $port"   # Port: 3000
echo 'Port: $port'   # Port: $port
```

## Input from outside

```bash
cat > greet.sh <<'EOF'
#!/usr/bin/env bash
name="${1:-world}"
echo "Hello, $name"
echo "Number of values: $#"
EOF

bash greet.sh
bash greet.sh DevOps
```

```text
Hello, world
Number of values: 0
Hello, DevOps
Number of values: 1
```

| Symbol | Meaning |
| --- | --- |
| `$1`, `$2` | First and second value |
| `$#` | How many values were given |
| `"$@"` | All values |
| `${1:-world}` | First value, or `world` if it is missing |

Settings often come from **environment variables**, which work like `process.env` in Node.js:

```bash
export APP_ENV=production
echo "$APP_ENV"
```

## Exit codes

Every command ends with a number. `0` means success and any other number means failure.

```bash
ls /tmp > /dev/null
echo $?        # 0

ls /missing 2> /dev/null
echo $?        # not 0
```

This matters because a CI/CD pipeline decides pass or fail from this number.

```bash
mkdir -p build && echo "created"       # && runs the next command on success
ls /missing 2> /dev/null || echo "failed"  # || runs it on failure
```

## Conditions

```bash
cat > check-file.sh <<'EOF'
#!/usr/bin/env bash
file="${1:-app.env}"

if [[ -f "$file" ]]; then
  echo "$file exists"
else
  echo "$file is missing"
  exit 1
fi
EOF

bash check-file.sh info.sh
bash check-file.sh nothing.txt
```

```text
info.sh exists
nothing.txt is missing
```

| Test | True when |
| --- | --- |
| `-f path` | The file exists |
| `-d path` | The folder exists |
| `-z "$x"` | The text is empty |
| `"$a" == "$b"` | The texts are equal |
| `$n -gt 80` | The number is greater than 80 (`-lt` for less, `-eq` for equal) |

Spaces inside `[[ ... ]]` are required.

## Loops

```bash
for server in web1 web2 db1; do
  echo "Checking $server"
done
```

```text
Checking web1
Checking web2
Checking db1
```

Work on files:

```bash
for file in *.sh; do
  echo "$file has $(wc -l < "$file") lines"
done
```

Retry until something works, which is common after starting an app:

```bash
for attempt in 1 2 3; do
  if curl -fsS http://localhost:3000 > /dev/null 2>&1; then
    echo "App is up"
    break
  fi
  echo "Attempt $attempt failed"
  sleep 1
done
```

## Functions

```bash
log() {
  echo "[$(date +%T)] $1"
}

log "Backup started"
log "Backup finished"
```

```text
[10:15:02] Backup started
[10:15:02] Backup finished
```

## Stop when something fails

By default, Bash continues after an error. That can be dangerous:

```bash
cat > unsafe.sh <<'EOF'
#!/usr/bin/env bash
cp missing-file.txt copy.txt
echo "Deployment complete"
EOF

bash unsafe.sh
```

The copy fails, but the script still prints `Deployment complete`. Add one line at the top:

```bash
cat > safe.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cp missing-file.txt copy.txt
echo "Deployment complete"
EOF

bash safe.sh
echo "Exit code: $?"
```

Now the script stops at the failed line and returns a failure code.

| Option | Effect |
| --- | --- |
| `-e` | Stop when a command fails |
| `-u` | Stop when a variable was never set |
| `-o pipefail` | A pipe fails if any command in it fails |

Start every serious script with `set -euo pipefail`.

## Example 1: backup script

Save as `backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

source_dir="${1:?Usage: backup.sh <folder>}"
backup_dir="$HOME/backups"
keep=3

if [[ ! -d "$source_dir" ]]; then
  echo "Folder not found: $source_dir" >&2
  exit 1
fi

mkdir -p "$backup_dir"
name="$(basename "$source_dir")"
target="$backup_dir/$name-$(date +%Y%m%d-%H%M%S).tar.gz"

tar -czf "$target" -C "$(dirname "$source_dir")" "$name"
echo "Created $target"

# Keep only the newest backups
ls -1t "$backup_dir/$name"-*.tar.gz | tail -n +$((keep + 1)) | while read -r old; do
  rm -- "$old"
  echo "Deleted $old"
done
```

Run it and look inside the backup:

```bash
bash backup.sh ~/bash-demo
ls -lh ~/backups
tar -tzf "$(ls -1t ~/backups/bash-demo-*.tar.gz | head -n 1)"
```

Run it four times, waiting a second between runs. Only the three newest files stay.

- `${1:?message}` stops with the message when no value is given.
- `>&2` sends the text to the error output.

## Example 2: disk check

Save as `disk-check.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

limit="${1:-80}"
used="$(df -P / | awk 'NR==2 {print $5}' | tr -d '%')"

if [[ "$used" -ge "$limit" ]]; then
  echo "WARNING: disk is ${used}% full (limit ${limit}%)"
  exit 1
fi

echo "OK: disk is ${used}% full"
```

```bash
bash disk-check.sh        # limit of 80%
bash disk-check.sh 1      # very low limit, to test the warning
```

Testing the warning matters. A check that has never failed may not be working at all.

## Run a script on a schedule

`cron` runs commands at set times. Install it if `crontab` is missing: `sudo apt install -y cron`.

```bash
crontab -e
```

Add one line, then save:

```text
0 2 * * * /bin/bash $HOME/bash-demo/backup.sh $HOME/shop >> $HOME/backup.log 2>&1
```

```text
0 2 * * *
│ │ │ │ └─ day of the week
│ │ │ └─── month
│ │ └───── day of the month
│ └─────── hour
└───────── minute          → every day at 02:00
```

`crontab -l` shows the saved jobs. Use full paths, because cron does not start in the project folder.

## Find mistakes

```bash
bash -n backup.sh                 # check the syntax without running
bash -x disk-check.sh             # print every command as it runs
sudo apt install -y shellcheck
shellcheck backup.sh              # find common mistakes
```

ShellCheck may suggest `find` in place of `ls` in `backup.sh`. That is good advice for file names with unusual characters. The names here are simple, because the script creates them.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `port: command not found` | Spaces around `=` | `port=3000` |
| `[[: command not found` | The script ran with `sh` | Run it with `bash` |
| `unbound variable` | `set -u` found an unset variable | Give it a value, such as `${NAME:-default}` |
| `$'\r': command not found` | The file has Windows line endings | `sed -i 's/\r$//' script.sh` |

## Practice

1. Write `count.sh`, which prints how many files a given folder contains.
2. Make it exit with code 1 when the folder does not exist.
3. Write a script that checks whether `git`, `curl` and `node` are installed, using a loop.
4. Run `disk-check.sh 1` followed by `&& echo pass || echo fail`. Explain the result.

<details>
<summary>Answers</summary>

1 and 2:

```bash
#!/usr/bin/env bash
set -euo pipefail

folder="${1:-.}"

if [[ ! -d "$folder" ]]; then
  echo "Folder not found: $folder" >&2
  exit 1
fi

find "$folder" -maxdepth 1 -type f | wc -l
```

3:

```bash
#!/usr/bin/env bash
for tool in git curl node; do
  if command -v "$tool" > /dev/null; then
    echo "$tool: installed"
  else
    echo "$tool: missing"
  fi
done
```

4: It prints the warning and then `fail`, because the script exits with code 1.

</details>

## Summary

- Start with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Put quotes around variables.
- Exit code `0` is success. Pipelines depend on it.
- Test the failure case, not only the success case.

**Next:** [Git and GitHub (Quick Revision)](07-git-and-github.md)
