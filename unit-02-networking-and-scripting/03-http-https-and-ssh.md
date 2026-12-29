# 3. HTTP, HTTPS and SSH

This topic has two parts:

1. [HTTP and HTTPS](#part-1-http-and-https)
2. [SSH](#part-2-ssh)

---

## Part 1: HTTP and HTTPS

HTTP is the language of websites and APIs. A client sends a **request**, and a server returns a **response**. HTTPS is the same thing, but encrypted.

This part uses `hello-app` from the [Unit 1 project](../unit-01-devops-and-linux/08-practice-project.md). Check that it is running:

```bash
curl http://localhost:3000/health
```

```text
{"status":"ok"}
```

### Look at a full request and response

```bash
curl -v http://localhost:3000/health
```

```text
> GET /health HTTP/1.1              ← method, path, version
> Host: localhost:3000              ← which site
> User-Agent: curl/8.5.0            ← which client
>
< HTTP/1.1 200 OK                   ← status
< Content-Type: application/json    ← header
<
{"status":"ok"}                     ← body
```

Lines with `>` are sent, and lines with `<` are received. The real output has a few more lines.

### Methods

| Method | Use | Example |
| --- | --- | --- |
| `GET` | Read | List products |
| `POST` | Create | Place an order |
| `PUT` / `PATCH` | Change | Update an address |
| `DELETE` | Remove | Delete a review |

### Status codes

The first digit gives the type:

| Code | Meaning | Who should look |
| --- | --- | --- |
| `2xx` | Success | Nobody |
| `3xx` | Go to another address | Nobody, usually |
| `4xx` | The request is wrong | The client side |
| `5xx` | The server failed | The server side |

The codes seen most often in DevOps work:

| Code | Name | Usual reason |
| --- | --- | --- |
| `200` | OK | Everything worked |
| `301` | Moved Permanently | HTTP redirects to HTTPS |
| `401` | Unauthorized | Login or token is missing |
| `403` | Forbidden | Known, but not allowed |
| `404` | Not Found | Wrong path |
| `429` | Too Many Requests | A limit was reached |
| `500` | Internal Server Error | The app crashed while handling the request; read its logs |
| `502` | Bad Gateway | The proxy got no valid answer from the app, often because it is down |
| `503` | Service Unavailable | The app is overloaded or not ready |
| `504` | Gateway Timeout | The app was too slow for the proxy |

`502` and `504` come from the proxy in front of the app, not from the app itself. [Reverse proxy](04-firewalls-and-reverse-proxies.md#part-2-reverse-proxy) shows this in practice.

### `curl` commands to remember

```bash
curl -I http://localhost:3000                  # headers only
curl -s http://localhost:3000/health           # no progress bar
curl -L http://github.com -o /dev/null         # follow redirects
curl -f http://localhost:3000/missing          # fail on 4xx and 5xx
curl --max-time 5 http://localhost:3000        # give up after 5 seconds
```

Send JSON to an API:

```bash
curl -X POST http://localhost:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"product":"book","quantity":2}'
```

`hello-app` has no `/orders` page, so this returns `Not found`. The form of the command is what matters.

#### Get only the status code

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/health
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/missing
```

```text
200
404
```

#### Why `-f` matters in scripts

```bash
curl -s http://localhost:3000/missing > /dev/null
echo $?      # 0

curl -fs http://localhost:3000/missing > /dev/null
echo $?      # 22
```

Without `-f`, `curl` counts a `404` page as success, because it did receive an answer. A deployment check without `-f` can pass while the site is broken.

#### Find out why a page is slow

```bash
curl -s -o /dev/null -w "DNS:     %{time_namelookup}s
Connect: %{time_connect}s
First byte: %{time_starttransfer}s
Total:   %{time_total}s
" https://example.com
```

The times are counted from the start. A large gap between *Connect* and *First byte* usually means that the server is slow to prepare the answer. For HTTPS, that gap also includes the encryption setup.

### HTTPS

With plain HTTP, anyone on the path can read passwords and change pages. HTTPS uses **TLS** to add three things:

- **Encryption:** others cannot read the data.
- **Integrity:** others cannot change the data without being noticed.
- **Identity:** a **certificate** proves that the server belongs to that name.

A certificate is signed by a **certificate authority (CA)** that browsers trust.

#### Read a real certificate

```bash
openssl s_client -connect github.com:443 -servername github.com < /dev/null 2> /dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Example output, with values that change over time:

```text
subject=CN=github.com
issuer=C=GB, O=Example Authority, CN=Example CA
notBefore=Jan  1 00:00:00 2027 GMT
notAfter=Apr  1 00:00:00 2027 GMT
```

`notAfter` is the day it expires. After that, browsers show a warning and API calls fail. Expired certificates still cause real outages, so renewal should be automatic and the date should be monitored.

#### Create a certificate and see the error

Make a certificate for `localhost`. No CA has signed it, so it is called **self-signed**.

```bash
mkdir -p ~/tls-demo && cd ~/tls-demo

openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost"

chmod 600 key.pem
```

- `key.pem` is the **private key**. It must stay secret.
- `cert.pem` is the certificate. It is shown to every visitor.

Start a small HTTPS server and call it:

```bash
openssl s_server -accept 8443 -cert cert.pem -key key.pem -www > /dev/null 2>&1 &
sleep 1
curl https://localhost:8443
```

```text
curl: (60) SSL certificate problem: self-signed certificate
```

`curl` refuses because it does not know who signed the certificate. Tell it to trust this one:

```bash
curl -s --cacert cert.pem https://localhost:8443 | head -n 3
```

Now it connects. Stop the server:

```bash
pkill -f "s_server -accept 8443"
```

> **⚠️ `curl -k` turns the check off completely.** It is acceptable for a quick local test, but not in scripts that send real data.

#### Certificates for real websites

**Let's Encrypt** gives free certificates. The `certbot` tool gets and renews them, and needs a real domain name that points to the server. On AWS, the service **ACM** provides certificates for AWS load balancers and CDN.

### Practice

1. Which status code does `http://github.com` return, and where does it redirect? Use `curl -I`.
2. Write a one-line command that prints `UP` when `/health` works, and `DOWN` when it does not.
3. Find the expiry date for the certificate of any website.
4. A page returns `502`. Should the first check be the browser, the proxy or the app?

<details>
<summary>Answers</summary>

1. `301`, with a `location:` header that points to `https://github.com/`.
2. `curl -fs http://localhost:3000/health > /dev/null && echo UP || echo DOWN`
3. Use the `openssl s_client` command with the new name in both places.
4. The app. `502` means that the proxy is working but did not get a valid answer from the app.

</details>

---

## Part 2: SSH

SSH opens a secure terminal on another machine. It is the standard way to log in to Linux servers, including those on AWS.

```bash
ssh ubuntu@203.0.113.10
#   └─┬──┘ └────┬─────┘
#    user     server
```

### Keys instead of passwords

SSH can use a pair of keys:

| Key | Where it stays | Can be shared? |
| --- | --- | --- |
| **Private key** (`devops_demo`) | On the laptop | **Never** |
| **Public key** (`devops_demo.pub`) | On the server | Yes |

The public key is like a lock, and the private key is the only thing that opens it. A key is far harder to guess than a password, and the private key is never sent to the server.

### Example: connect with a key

One Ubuntu machine is enough. It acts as both the laptop and the server.

**1. Install the SSH server**

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl is-active ssh
```

**2. Create a key pair**

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/devops_demo -C "devops demo"
ls -l ~/.ssh/devops_demo*
```

`ssh-keygen` asks for a passphrase, which protects the key if the laptop is stolen. For this local demo it can be empty.

**3. Put the public key on the server**

```bash
cat ~/.ssh/devops_demo.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

With a separate server that still accepts passwords, one command does the same job: `ssh-copy-id -i ~/.ssh/devops_demo.pub user@server`. On AWS, the public key is placed on the server when it is created.

**4. Connect**

```bash
ssh -i ~/.ssh/devops_demo "$USER@localhost"
```

The first connection asks a question:

```text
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes`. SSH saves the server's identity in `~/.ssh/known_hosts` and checks it every time after that. For a real server, compare the fingerprint with the one from the cloud provider or the administrator.

Type `exit` to leave.

### Shorter commands with a config file

```bash
nano ~/.ssh/config
```

Add this, with the real user name from `whoami`:

```text
Host demo
    HostName localhost
    User ubuntu
    IdentityFile ~/.ssh/devops_demo
    IdentitiesOnly yes
```

```bash
chmod 600 ~/.ssh/config
ssh demo
```

One entry per server means no more remembering addresses, users and key files.

### Run one command remotely

```bash
ssh demo "hostname && uptime"
ssh demo "df -h /"
```

This is how simple deployment scripts work. The exit code of the remote command is returned, so errors can be detected:

```bash
ssh demo "systemctl is-active hello-app" || echo "The app is not running"
```

### Copy files

```bash
echo "release 1" > release.txt

scp release.txt demo:/tmp/               # to the server
scp demo:/tmp/release.txt copy.txt       # from the server
```

For folders, `rsync` is better, because it sends only what changed:

```bash
sudo apt install -y rsync
mkdir -p site && echo "home" > site/index.html

rsync -av --dry-run site/ demo:/tmp/site/   # show what would happen
rsync -av site/ demo:/tmp/site/             # do it
```

The `/` after `site` means "the content of this folder". Without it, the folder itself is copied inside the target.

### Reach a private service with a tunnel

A database often accepts connections only from its own server. A tunnel makes it available on the laptop without opening it to the internet.

Start a private service on the "server":

```bash
mkdir -p ~/net-demo && cd ~/net-demo
echo "Private page" > index.html
python3 -m http.server 5000 --bind 127.0.0.1 > /dev/null 2>&1 &
```

Open the tunnel, then use the local port:

```bash
ssh -f -N -L 9000:127.0.0.1:5000 demo
curl http://localhost:9000
```

```text
Private page
```

```text
laptop:9000 ──── encrypted SSH ────► server ──► 127.0.0.1:5000
```

| Option | Meaning |
| --- | --- |
| `-L 9000:127.0.0.1:5000` | Local port 9000 leads to port 5000 on the server |
| `-N` | Open no terminal |
| `-f` | Run in the background |

Clean up:

```bash
pkill -f "9000:127.0.0.1:5000"
pkill -f "http.server 5000"
```

### Make the server safer

Turn off password login, so that guessed passwords are useless. Do this only **after** key login works.

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
PermitRootLogin no
EOF

sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E "^(passwordauthentication|permitrootlogin)"
```

```text
permitrootlogin no
passwordauthentication no
```

`sshd -t` tests the settings first. `sshd -T` shows the settings really in use.

> **⚠️ Keep the current connection open** and test a new one from a second terminal. If something is wrong, the first connection is the only way back in.

To undo it:

```bash
sudo rm /etc/ssh/sshd_config.d/10-hardening.conf
sudo systemctl restart ssh
```

### Common errors

| Error | Usual reason | Fix |
| --- | --- | --- |
| `Permission denied (publickey)` | Wrong user, wrong key, or the public key is not on the server | Run `ssh -v` to see which keys are tried; check `authorized_keys` |
| `UNPROTECTED PRIVATE KEY FILE` | Others can read the key | `chmod 600 key` |
| `Connection refused` | The SSH server is not running, or uses another port | `systemctl status ssh` on the server |
| `Connection timed out` | Firewall or wrong address | Check the firewall and the IP address |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | The server was rebuilt, or someone is pretending to be it | Confirm the reason first, then `ssh-keygen -R <host>` |

The user name depends on the image. On AWS it is `ubuntu` for Ubuntu and `ec2-user` for Amazon Linux. Using the wrong one gives `Permission denied (publickey)`.

### Practice

1. Connect to `demo` and print the Linux version with a single command.
2. Run `chmod 644 ~/.ssh/devops_demo` and connect. Read the message, then fix it.
3. Copy a folder with `rsync`, change one file, and run it again. How many files are sent the second time?
4. Write `remote-check.sh`, which prints the uptime and free disk space of a server given as `$1`.

<details>
<summary>Answers</summary>

1. `ssh demo "cat /etc/os-release"`
2. SSH ignores the key. `chmod 600 ~/.ssh/devops_demo` fixes it.
3. Only the changed file.
4. The script:

```bash
#!/usr/bin/env bash
set -euo pipefail

server="${1:?Usage: remote-check.sh <server>}"
ssh "$server" "uptime; df -h /"
```

</details>

---

## Summary

- `4xx` points to the request, and `5xx` points to the server.
- Use `curl -f` in scripts.
- HTTPS gives encryption, integrity and identity. Certificates expire, so renew them automatically.
- The public key goes on the server. The private key never leaves the laptop.
- `~/.ssh/config` makes commands short.
- A tunnel reaches private services without exposing them.
- Test key login before turning off passwords.

**Next:** [Firewalls and Reverse Proxies](04-firewalls-and-reverse-proxies.md)
