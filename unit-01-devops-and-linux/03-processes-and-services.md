# 3. Processes and Services

- A **process** is a program that is running. Each one has a number called a **PID**.
- A **service** is a process that Linux manages in the background. It can start at boot and restart after a crash.

A web app on a server should run as a service. This note shows why.

## Start a process

Python is already available on Ubuntu, and it includes a small web server:

```bash
mkdir -p ~/web-demo && cd ~/web-demo
echo "Hello from Linux" > index.html

python3 -m http.server 8000
```

The terminal is now busy. Open a second terminal and test it:

```bash
curl http://localhost:8000
```

```text
Hello from Linux
```

Return to the first terminal and press `Ctrl+C` to stop the server.

## Run it in the background

```bash
python3 -m http.server 8000 > server.log 2>&1 &
```

The `&` gives the terminal back, and the output goes to `server.log`.

```bash
jobs                 # background jobs of this terminal
cat server.log       # what the server printed
```

## Find a process

```bash
ps aux | grep http.server     # all processes, filtered
pgrep -af http.server         # shorter: PID and command
sudo ss -tulpn | grep 8000    # which process uses port 8000
top                           # live CPU and memory use (q quits)
```

Example output of `pgrep -af http.server`:

```text
4312 python3 -m http.server 8000
```

Here `4312` is the PID. It will be different each time.

## Stop a process

```bash
kill 4312       # asks the process to stop (SIGTERM)
kill -9 4312    # forces it to stop (SIGKILL)
```

Always try plain `kill` first. It gives the app time to finish its work, such as saving data. `kill -9` gives it no time.

To stop by name instead of PID:

```bash
pkill -f "http.server 8000"
```

## Example: "Address already in use"

Start the server twice:

```bash
cd ~/web-demo
python3 -m http.server 8000 > server.log 2>&1 &
sleep 1
python3 -m http.server 8000
```

The second one fails, and the last line says:

```text
OSError: [Errno 98] Address already in use
```

Only one process can use a port at a time. Find it and stop it:

```bash
sudo ss -tulpn | grep 8000
pkill -f "http.server 8000"
```

The same error appears with Node.js as `EADDRINUSE`, and the fix is the same.

## Why `&` is not enough

A background process has three weaknesses:

- It does not start again after a reboot.
- It does not restart after a crash.
- It may stop when the terminal closes.

A service solves all three.

## Create a service

Ubuntu manages services with **systemd**. Check that it is running:

```bash
ps -p 1 -o comm=
```

```text
systemd
```

> **WSL:** if the output is not `systemd`, add the two lines below to `/etc/wsl.conf`, run `wsl --shutdown` in PowerShell, and open Ubuntu again.
>
> ```ini
> [boot]
> systemd=true
> ```

Each service is described in a small text file. Create one:

```bash
sudo tee /etc/systemd/system/web-demo.service > /dev/null <<EOF
[Unit]
Description=Demo web server
After=network.target

[Service]
User=$USER
WorkingDirectory=$HOME/web-demo
ExecStart=/usr/bin/python3 -m http.server 8000
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
```

| Line | Meaning |
| --- | --- |
| `After` | Start after basic networking is set up |
| `User` | Run as this user, not as root |
| `WorkingDirectory` | The folder to run from |
| `ExecStart` | The command to run, with a full path |
| `Restart=on-failure` | Start again if it crashes |
| `RestartSec` | Wait 2 seconds before restarting |
| `WantedBy` | Lets the service start at boot when enabled |

The shell replaces `$USER` and `$HOME` with real values while writing the file.

Load it and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now web-demo
systemctl status web-demo --no-pager
curl http://localhost:8000
```

The status should contain `active (running)`.

## Control a service

```bash
sudo systemctl start web-demo
sudo systemctl stop web-demo
sudo systemctl restart web-demo
systemctl is-active web-demo      # active or inactive
systemctl is-enabled web-demo     # does it start at boot?
```

`start` runs it **now**. `enable` runs it **at every boot**. `enable --now` does both.

After editing a `.service` file, run `daemon-reload` and then `restart`. Otherwise the old settings stay in use.

## Test the automatic restart

```bash
systemctl show web-demo -p MainPID
sudo systemctl kill -s SIGKILL web-demo
sleep 3
systemctl show web-demo -p MainPID
systemctl is-active web-demo
```

The PID changes and the service is `active` again. Linux restarted it without any help.

## Read service logs

```bash
journalctl -u web-demo -n 20 --no-pager          # last 20 lines
journalctl -u web-demo -f                        # live (Ctrl+C stops)
journalctl -u web-demo --since "10 minutes ago"
```

Add `sudo` if some lines are hidden.

## Example: break it and fix it

Put a mistake in the service file:

```bash
sudo sed -i 's/python3/python9/' /etc/systemd/system/web-demo.service
sudo systemctl daemon-reload
sudo systemctl restart web-demo
```

Investigate in this order:

```bash
systemctl status web-demo --no-pager
journalctl -u web-demo -n 10 --no-pager
```

The output includes `status=203/EXEC`. This means that systemd could not run the command in `ExecStart`, because `/usr/bin/python9` does not exist.

Fix it:

```bash
sudo sed -i 's/python9/python3/' /etc/systemd/system/web-demo.service
sudo systemctl daemon-reload
sudo systemctl restart web-demo
systemctl is-active web-demo
```

## Clean up

```bash
sudo systemctl disable --now web-demo
sudo rm /etc/systemd/system/web-demo.service
sudo systemctl daemon-reload
```

## Practice

1. Start a web server on port 9000 in the background, find its PID, and stop it.
2. Change the service to use port 8080. Which two commands are needed after editing the file?
3. A service works now but is missing after a reboot. What was forgotten?
4. Change `User` to a name that does not exist, restart, and find the reason in the logs.

<details>
<summary>Answers</summary>

1. `python3 -m http.server 9000 > /dev/null 2>&1 &`, then `pgrep -af "http.server 9000"`, then `kill <PID>`.
2. `sudo systemctl daemon-reload` and `sudo systemctl restart web-demo`.
3. `sudo systemctl enable <name>`.
4. The status shows `217/USER`, which means that systemd could not use that user.

</details>

## Summary

- Find a process with `pgrep` or `ss`, and stop it with `kill`.
- Run apps as services, so that they survive crashes and reboots.
- When a service fails, check `systemctl status` first, then `journalctl -u <name>`.

**Next:** [Installing Packages](04-installing-packages.md)
