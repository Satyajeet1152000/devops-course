# 2. Files, Folders and Permissions

This topic has two parts:

1. [Files and folders](#part-1-files-and-folders)
2. [Permissions](#part-2-permissions)

---

## Part 1: Files and folders

Most servers, containers and cloud machines run Linux, and they are usually managed from a terminal. This part covers moving around, handling files, and searching through logs.

### Get a Linux terminal

These notes use **Ubuntu**.

**Windows** (PowerShell as administrator, then restart):

```powershell
wsl --install -d Ubuntu
```

**Mac:**

```bash
brew install --cask multipass
multipass launch --name devops --cpus 2 --memory 2G --disk 10G
multipass shell devops
```

**Linux:** use the normal terminal.

Check that it works:

```bash
whoami              # current user
pwd                 # current folder
cat /etc/os-release # Linux version
```

### How folders are organised

Linux has no `C:` drive. Everything starts from `/`, called the **root**.

| Folder | What it holds |
| --- | --- |
| `/home` | Personal folders, such as `/home/ubuntu` |
| `/etc` | Settings for the system and services |
| `/var/log` | Log files |
| `/usr/bin` | Installed programs |
| `/opt` | Extra apps installed by hand |
| `/tmp` | Temporary files, which can be deleted automatically |

When something breaks on a server, `/etc` (settings) and `/var/log` (logs) are usually the first places to look.

### Move around

```bash
cd /var/log     # full path, starts with /
cd ..           # one folder up
cd ~            # home folder
cd -            # previous folder

ls              # list files
ls -l           # with size, owner and date
ls -la          # include hidden files (names starting with .)
ls -lh          # sizes as K, M, G
```

- **Absolute path:** starts with `/` and works from anywhere, for example `/var/log/syslog`.
- **Relative path:** starts from the current folder, for example `logs/app.log`.

Scripts are safer with absolute paths, because they may run from any folder.

> **Tip:** press `Tab` to complete a name, and the up arrow to repeat an earlier command.

### Create, copy, move, delete

```bash
mkdir -p ~/shop/config ~/shop/logs   # -p also creates parent folders
cd ~/shop

touch notes.txt                      # empty file
echo "PORT=3000" > config/app.env    # create a file with content

cp config/app.env config/app.env.bak # copy a file
cp -r config config-old              # copy a folder
mv notes.txt readme.txt              # rename
mv readme.txt logs/                  # move
rm logs/readme.txt                   # delete a file
rm -r config-old                     # delete a folder
```

> **⚠️ There is no recycle bin.** `rm` deletes immediately. Run `ls` on the same path first, and never run `rm -rf` with a path that has not been checked.

### Read files

| Command | Use |
| --- | --- |
| `cat file` | Print a short file |
| `less file` | Scroll a long file (`q` quits, `/word` searches) |
| `head -n 5 file` | First 5 lines |
| `tail -n 5 file` | Last 5 lines |
| `tail -f file` | Keep watching for new lines (`Ctrl+C` stops) |
| `wc -l file` | Count lines |

`tail -f` is useful during a deployment, because new log lines appear live.

### Save output to a file

```bash
echo "first" > out.txt     # > replaces the file
echo "second" >> out.txt   # >> adds to the end
cat out.txt
```

```text
first
second
```

Errors travel separately from normal output, so they need `2>`:

```bash
ls /missing 2> errors.txt          # only errors
ls ~/shop /missing > all.txt 2>&1  # normal output and errors together
```

### Example: investigate a website log

Create a small web server log:

```bash
cat > ~/shop/logs/access.log <<'EOF'
10.0.0.5 GET /home 200
10.0.0.8 GET /products 200
10.0.0.5 POST /checkout 500
10.0.0.9 GET /home 200
10.0.0.5 POST /checkout 500
10.0.0.8 GET /old-page 404
10.0.0.9 POST /checkout 500
10.0.0.5 GET /products 200
EOF

cd ~/shop/logs
```

The columns are: IP address, method, page and status code. A code starting with `5` means that the server failed.

**Which requests failed?**

```bash
grep " 500$" access.log
```

```text
10.0.0.5 POST /checkout 500
10.0.0.5 POST /checkout 500
10.0.0.9 POST /checkout 500
```

**How many?**

```bash
grep -c " 500$" access.log
```

```text
3
```

**How many requests for each status code?** A pipe `|` sends the output of one command into the next:

```bash
awk '{print $4}' access.log | sort | uniq -c | sort -rn
```

```text
   4 200
   3 500
   1 404
```

| Part | Job |
| --- | --- |
| `awk '{print $4}'` | Take column 4 |
| `sort` | Put equal values together |
| `uniq -c` | Count each group |
| `sort -rn` | Biggest number first |

The answer is now clear: every failure comes from `/checkout`, so that is the code to inspect.

### Find files

```bash
find ~/shop -name "*.log"            # by name
find ~/shop -type f -mtime -1        # files changed in the last day
sudo find /var -type f -size +50M    # files bigger than 50 MB
grep -rn "PORT" ~/shop               # search text inside files
```

`find` searches file **names and details**. `grep` searches the **content**.

### Is the disk full?

A full disk is a common reason for a server to stop working.

```bash
df -h                                # free space on each disk
sudo du -sh /var/* | sort -h         # which folder is biggest
```

### Common errors

| Error | Meaning | Fix |
| --- | --- | --- |
| `No such file or directory` | Wrong path or spelling | Check `pwd` and `ls`; Linux treats `App.js` and `app.js` as different |
| `Permission denied` | No access to the file | See [Permissions](#part-2-permissions) |
| `Is a directory` | A file command was used on a folder | Add `-r` for `cp` or `rm` |
| `command not found` | Not installed, or misspelled | See [Installing packages](04-installing-packages.md) |

### Practice

Using `access.log`:

1. Show only the last 3 lines.
2. Count the requests made by each IP address, biggest first.
3. Save all lines with status `404` or `500` to `~/shop/logs/errors.log`.
4. Find every `.env` file inside `~/shop`.

<details>
<summary>Answers</summary>

```bash
tail -n 3 access.log
awk '{print $1}' access.log | sort | uniq -c | sort -rn
grep -E " (404|500)$" access.log > ~/shop/logs/errors.log
find ~/shop -name "*.env"
```

</details>

---

## Part 2: Permissions

Permissions decide who can read, change or run a file. Many deployment problems end with the message `Permission denied`, so this topic is used constantly.

### Start with a real error

```bash
mkdir -p ~/perm-demo && cd ~/perm-demo

cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "App started"
EOF

./hello.sh
```

The shell refuses to run it:

```text
bash: ./hello.sh: Permission denied
```

Look at the permissions:

```bash
ls -l hello.sh
```

```text
-rw-r--r-- 1 ubuntu ubuntu 39 Dec 27 10:00 hello.sh
```

There is no `x` (execute), so the file cannot be run. Add it:

```bash
chmod +x hello.sh
./hello.sh
```

```text
App started
```

### Read the permission text

```text
-  rwx  r-x  r--
│   │    │    └── others: everyone else
│   │    └─────── group:  members of the file's group
│   └──────────── owner:  the user who owns the file
└──────────────── type:   - is a file, d is a folder
```

| Letter | On a file | On a folder |
| --- | --- | --- |
| `r` | Read the content | List the names inside |
| `w` | Change the content | Add, rename or delete files inside |
| `x` | Run it as a program | Enter the folder with `cd` |

Deleting a file needs `w` on the **folder**, not on the file itself.

### Change permissions with numbers

Each letter has a value: `r = 4`, `w = 2`, `x = 1`. Add them for the owner, the group and others.

```text
rwx = 4+2+1 = 7
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4      →  chmod 754 file
```

The numbers used most often:

| Number | Text | Use for |
| --- | --- | --- |
| `600` | `rw-------` | Passwords, private keys, `.env` files |
| `644` | `rw-r--r--` | Normal files, such as HTML and settings |
| `700` | `rwx------` | Private folders, such as `~/.ssh` |
| `755` | `rwxr-xr-x` | Scripts, programs and public folders |

Letters also work, where `u` is owner, `g` is group and `o` is others:

```bash
chmod u+x hello.sh    # owner can run it
chmod go-r hello.sh   # group and others cannot read it
```

> **⚠️ Avoid `chmod 777`.** It lets every user on the server change the file. It hides the real problem, which is usually the wrong owner.

### Example: protect a secret file

```bash
echo "DB_PASSWORD=example-only" > .env
ls -l .env        # often -rw-r--r-- or -rw-rw-r--: others can read it

chmod 600 .env
ls -l .env        # -rw-------: only the owner
```

SSH enforces this rule. If a private key can be read by others, it refuses to use the key:

```text
WARNING: UNPROTECTED PRIVATE KEY FILE!
```

The fix is the same command, and it will be needed for AWS servers later:

```bash
chmod 600 my-key.pem
```

### Users, groups and `sudo`

```bash
whoami     # current user name
id         # user, group and all memberships
```

- **root** is the administrator and can do anything.
- **`sudo`** runs one command as root.
- **Service users** run one app only. If that app is attacked, the damage is limited.

```bash
cat /etc/shadow        # Permission denied
sudo cat /etc/shadow   # works, because root can read it
```

Use `sudo` only when the task needs it. An app should not run as root.

### Change the owner

```bash
sudo chown alice report.txt         # new owner
sudo chown alice:devs report.txt    # new owner and group
sudo chown -R alice:devs /opt/shop  # a folder and everything inside
```

### Example: an app that cannot write its log

This is a very common server problem. Create a service user and a folder owned by root:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin shopapp
sudo mkdir -p /opt/shop/logs
```

Try to write a log as the app's user:

```bash
sudo -u shopapp touch /opt/shop/logs/app.log
```

```text
touch: cannot touch '/opt/shop/logs/app.log': Permission denied
```

Investigate before changing anything:

```bash
ls -ld /opt/shop/logs
```

```text
drwxr-xr-x 2 root root 4096 Dec 27 10:05 /opt/shop/logs
```

The folder belongs to `root`, and others have no `w`. Give the folder to the app's user:

```bash
sudo chown shopapp:shopapp /opt/shop/logs
sudo -u shopapp touch /opt/shop/logs/app.log
ls -l /opt/shop/logs
```

The file is created, and no other user gained access. This is why changing the owner is better than `777`.

Clean up:

```bash
sudo rm -r /opt/shop
sudo userdel shopapp
```

### Steps for fixing `Permission denied`

1. **Which user is it?** Run `whoami`, or check which user the service runs as.
2. **Who owns the file?** Run `ls -l file`.
3. **Can every parent folder be entered?** Run `namei -l /full/path/to/file`. Each folder needs `x`.
4. **Fix the smallest thing:** the owner first, then the permission.

### Practice

1. What do `640` and `750` look like as letters?
2. Create `backup.sh` that only its owner can read, change and run.
3. Create a folder, run `chmod 600` on it, then try `cd`. Why does it fail?
4. A web page file has permission `600` and is owned by `root`. The web server runs as `www-data`. What happens?

<details>
<summary>Answers</summary>

1. `rw-r-----` and `rwxr-x---`.
2. `touch backup.sh && chmod 700 backup.sh`
3. A folder needs `x` to be entered. `chmod 700` fixes it.
4. The web server cannot read the file and normally returns `403 Forbidden`. `chmod 644` fixes it for a public page.

</details>

---

## Summary

- Settings live in `/etc`, and logs live in `/var/log`.
- `>` replaces a file, `>>` adds to it, and `|` connects commands.
- `grep`, `awk`, `sort` and `uniq` together answer most questions about a log file.
- `r`, `w` and `x` are set separately for the owner, the group and others.
- Use `600` for secrets, `644` for normal files and `755` for scripts.
- Check the owner before changing permissions, and avoid `777`.

**Next:** [Processes and Services](03-processes-and-services.md)
