# 4. Installing Packages

A **package** is a program prepared for easy installation. A **package manager** downloads it, installs everything it depends on, and can update or remove it later.

It works like `npm`, but for the whole system:

| Task | npm | Ubuntu |
| --- | --- | --- |
| Install | `npm install express` | `sudo apt install nginx` |
| Remove | `npm uninstall express` | `sudo apt remove nginx` |
| Where packages come from | npm registry | Ubuntu repositories |

Different Linux systems use different package managers:

| System | Command |
| --- | --- |
| Ubuntu, Debian | `apt` |
| Amazon Linux 2023, Fedora, Red Hat | `dnf` (older versions use `yum`) |
| Alpine, common in Docker images | `apk` |

## The commands used most

```bash
sudo apt update               # refresh the list of available packages
sudo apt upgrade              # install newer versions of what is installed

apt search nginx              # find a package
apt show nginx                # details and version

sudo apt install nginx        # install
sudo apt remove nginx         # remove, but keep its settings
sudo apt purge nginx          # remove the settings too
sudo apt autoremove           # remove dependencies no longer needed
```

`apt update` does **not** update any program. It only refreshes the list. Run it before installing, especially on a new server.

## Example: install a web server

Nginx is a popular web server.

**1. Install it**

```bash
sudo apt update
sudo apt install -y nginx curl
```

`-y` answers "yes" to the question, which is needed in scripts.

**2. Check that it works**

```bash
nginx -v
systemctl is-active nginx
curl -I http://localhost
```

On Ubuntu, Nginx starts as a service right after installation. The first line from `curl` should be:

```text
HTTP/1.1 200 OK
```

**3. See what was installed**

```bash
command -v nginx         # where the program is
dpkg -L nginx            # files from this package
ls /etc/nginx            # its settings
```

**4. Publish a page**

```bash
echo "<h1>My first server</h1>" | sudo tee /var/www/html/index.html
curl http://localhost
```

```text
<h1>My first server</h1>
```

Why `sudo tee` and not `sudo echo ... > file`? With `>`, the file is opened by the normal user's shell, not by `sudo`, so it fails with `Permission denied`. `tee` runs as root and writes the file itself.

**5. Remove it**

```bash
sudo apt purge -y nginx
sudo apt autoremove -y
command -v nginx || echo "nginx is removed"
```

## Example: install tools only when missing

Setup scripts often run more than once. This one skips what is already there. Save it as `install-tools.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

tools=(git curl unzip)
missing=()

for tool in "${tools[@]}"; do
  if command -v "$tool" > /dev/null; then
    echo "OK       $tool"
  else
    echo "MISSING  $tool"
    missing+=("$tool")
  fi
done

if [[ ${#missing[@]} -gt 0 ]]; then
  sudo apt-get update
  sudo apt-get install -y "${missing[@]}"
else
  echo "Nothing to install"
fi
```

Run it twice with `bash install-tools.sh`. The second run ends with:

```text
OK       git
OK       curl
OK       unzip
Nothing to install
```

A script that is safe to run again and again is called **idempotent**. Terraform, Ansible and Kubernetes are built on the same idea.

> Use `apt-get` in scripts and `apt` in the terminal. The output of `apt` is made for people and can change between versions.

## Install Node.js

```bash
sudo apt install -y nodejs npm
node --version
```

The version in Ubuntu's repository can be older than the current one. That is fine for a small demo. For real projects, check which versions are supported on [nodejs.org](https://nodejs.org/en/about/previous-releases). With Docker, the version is chosen per app, which avoids this problem.

## Install safely

- Prefer the official repository of the system.
- Before running a command such as `curl https://... | sudo bash`, open the script and read it. It runs as root.
- Install only what is needed. Every extra program needs updates and can have security problems.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `Unable to locate package` | Old package list or wrong name | `sudo apt update`, then `apt search <name>` |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another installation is running | Wait for it to finish; do not delete the lock file |
| `are you root?` | `sudo` is missing | Add `sudo` |
| `dpkg was interrupted` | An earlier installation stopped halfway | `sudo dpkg --configure -a` |

## Practice

1. Install `tree`, run it on `~/shop`, then remove it.
2. Add `jq` to `install-tools.sh` and run it twice.
3. Find the version of `curl` that is installed, using `apt`.
4. Install Nginx again, stop the service, and run `curl -I http://localhost`. What is the error?

<details>
<summary>Answers</summary>

1. `sudo apt install -y tree`, `tree ~/shop`, `sudo apt remove -y tree`
2. Change the list to `tools=(git curl unzip jq)`. The second run should print `Nothing to install`.
3. `apt list --installed 2>/dev/null | grep '^curl/'`
4. `curl` reports that it failed to connect to port 80. The package is installed, but no process is listening.

</details>

## Summary

- `apt update` refreshes the list; `apt install` installs.
- Always check after installing: version, service status, then a real request.
- Write setup scripts that can run many times safely.

**Next:** [Editing Files with Vim or Nano](05-editing-files-with-vim-or-nano.md)
