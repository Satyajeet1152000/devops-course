# 4. Firewalls and Reverse Proxies

This topic has two parts:

1. [Firewalls](#part-1-firewalls)
2. [Reverse proxy](#part-2-reverse-proxy)

---

## Part 1: Firewalls

A firewall decides which network traffic may pass. The basic rule is simple: **block everything, then open only what is needed.**

For a typical web server:

| Port | Open to | Reason |
| --- | --- | --- |
| `80`, `443` | Everyone | Visitors |
| `22` | A trusted address only | Administration |
| `3000` (app) | Nobody outside | Nginx reaches it locally |
| `5432` (database) | The app server only | Not for the public |

### Firewall on Ubuntu: UFW

UFW means *Uncomplicated Firewall*.

```bash
sudo apt install -y ufw
sudo ufw status verbose
```

It starts as `inactive`.

> **⚠️ Allow SSH before turning it on.** Without that rule, the firewall locks everyone out of a remote server. Multipass also uses SSH, so the same applies there.

```bash
sudo ufw allow 22/tcp          # first!
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Expected result:

```text
Status: active
Default: deny (incoming), allow (outgoing), ...

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
```

`deny incoming` blocks new connections from outside. Replies to connections started by the server still work, so `apt` and `curl` continue as normal.

### Example: block and open a port

This needs two machines: the Ubuntu machine and the computer it runs on.

> **Why two?** UFW does not block traffic from a machine to itself. Testing with `curl localhost` always works, and proves nothing about the firewall.

**1. On Ubuntu**, start a server and get the address:

```bash
mkdir -p ~/net-demo && cd ~/net-demo
echo "Firewall test" > index.html
python3 -m http.server 8000 > /dev/null 2>&1 &
hostname -I
```

**2. On the main computer**, call that address. In Windows PowerShell, write `curl.exe` instead of `curl`:

```bash
curl --max-time 5 http://192.168.64.5:8000
```

```text
curl: (28) Connection timed out ...
```

The request waits and then stops, because the firewall drops it silently.

**3. On Ubuntu**, open the port:

```bash
sudo ufw allow 8000/tcp
```

**4. On the main computer**, call it again:

```text
Firewall test
```

**5. On Ubuntu**, remove the rule and stop the server:

```bash
sudo ufw delete allow 8000/tcp
pkill -f "http.server 8000"
```

### Useful rules

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# PostgreSQL, only from one server
sudo ufw allow from 10.0.1.15 to any port 5432 proto tcp

# SSH, only from one address
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
```

The last rule has an effect only when the general `22/tcp` rule is removed. Check that the trusted address is correct before removing it.

List and remove rules by number:

```bash
sudo ufw status numbered
sudo ufw delete 3
```

The numbers change after each delete, so list them again every time.

### Refused or timed out?

| Result from outside | Meaning |
| --- | --- |
| Works | The port is open and a program is listening |
| `Connection refused` | The machine was reached, but nothing is listening |
| `Connection timed out` | The traffic was dropped, usually by a firewall |

Opening a port in the firewall does not start a program. Both are needed:

```text
visitor → firewall allows port? → program listening on port? → answer
               no → timed out         no → refused
```

### Firewalls in the cloud

On AWS, each server also has a **security group**, which is a firewall outside the machine.

```text
Internet → security group (AWS) → UFW (inside Linux) → program
```

Traffic must pass both. If a port is open in UFW but the site times out, the security group is the next thing to check. On AWS, security groups are often the main tool, and UFW stays off to keep things simple.

| | UFW | Security group |
| --- | --- | --- |
| Works | Inside the server | Outside the server |
| Managed with | Terminal | AWS Console, CLI or Terraform |
| Default for incoming | Deny, once enabled | Deny |

> **Docker and UFW:** ports published by Docker can be reached even when UFW does not allow them, because Docker adds its own firewall rules. To keep a container port private, publish it as `127.0.0.1:3000:3000`. This returns in Unit 3.

### Practice

1. Write the UFW rules for a web server with HTTP and HTTPS for everyone, and SSH only from `198.51.100.7`.
2. Port 3000 is open in the firewall, but the result is `Connection refused`. What is wrong?
3. Why should port `5432` not be open to everyone, even when the database has a password?

<details>
<summary>Answers</summary>

1. The rules:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 198.51.100.7 to any port 22 proto tcp
sudo ufw enable
```

2. No program is listening on port 3000 on that address. Check with `sudo ss -tlnp | grep 3000`.
3. Anyone could try passwords all day, and any security bug in the database could be attacked directly.

</details>

To turn the firewall off after practising:

```bash
sudo ufw disable
```

---

## Part 2: Reverse proxy

A reverse proxy is a server that stands in front of apps. Visitors talk to the proxy, and the proxy talks to the app.

```text
                      ┌──────────► app 1 on port 3000
visitor ──► Nginx ────┤
         port 80/443  └──────────► app 2 on port 4000
```

Why not let visitors reach the app directly?

| Without a proxy | With a proxy |
| --- | --- |
| Address is `shop.com:3000` | Address is `shop.com` |
| Every app handles HTTPS itself | HTTPS is set up once |
| One app per public port | Many apps behind one port |
| The app is exposed | Only the proxy is public |

A **forward proxy** is the opposite: it stands in front of users, for example to control internet access from an office.

### Example: put Nginx in front of `hello-app`

Start with a working app from the [Unit 1 project](../unit-01-devops-and-linux/08-practice-project.md):

```bash
curl http://localhost:3000/health
```

**1. Install Nginx and create a local name**

```bash
sudo apt update
sudo apt install -y nginx
echo "127.0.0.1 hello.test" | sudo tee -a /etc/hosts
```

**2. Create the site**

```bash
sudo nano /etc/nginx/sites-available/hello-app
```

```nginx
server {
    listen 80;
    server_name hello.test;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

| Line | Meaning |
| --- | --- |
| `listen 80` | Wait on port 80 |
| `server_name` | Use this block for this name |
| `location /` | Match every path |
| `proxy_pass` | Send the request to the app |
| `proxy_set_header` | Pass on the original name, visitor address and protocol. Without these, the app only sees Nginx |

**3. Enable, test, reload**

```bash
sudo ln -sf /etc/nginx/sites-available/hello-app /etc/nginx/sites-enabled/hello-app
sudo nginx -t
sudo systemctl reload nginx
```

**4. Check**

```bash
curl http://hello.test
curl http://hello.test/health
```

```text
Hello from the DevOps app
{"status":"ok"}
```

There is no `:3000` in the address any more.

### Example: cause a `502` and fix it

Stop the app but leave Nginx running:

```bash
sudo systemctl stop hello-app
curl -I http://hello.test
```

```text
HTTP/1.1 502 Bad Gateway
```

Read the reason in the Nginx log:

```bash
sudo tail -n 2 /var/log/nginx/error.log
```

```text
... connect() failed (111: Connection refused) while connecting to upstream ... upstream: "http://127.0.0.1:3000/"
```

**Upstream** means the app behind the proxy. The message says that nothing is listening on port 3000. Start the app again:

```bash
sudo systemctl start hello-app
sleep 1
curl -I http://hello.test
```

The status is `200` again.

### Example: two apps behind one address

Create a small second app that acts as the API:

```bash
mkdir -p ~/api-demo && cd ~/api-demo
echo '{"products":["book","pen"]}' > products.json
python3 -m http.server 4000 --bind 127.0.0.1 > /dev/null 2>&1 &
```

Add this block to `/etc/nginx/sites-available/hello-app`, above `location /`:

```nginx
    location /api/ {
        proxy_pass http://127.0.0.1:4000/;
        proxy_set_header Host $host;
    }
```

```bash
sudo nginx -t && sudo systemctl reload nginx
curl http://hello.test/api/products.json
curl http://hello.test/health
```

```text
{"products":["book","pen"]}
{"status":"ok"}
```

**The last `/` matters.** With `http://127.0.0.1:4000/`, the `/api/` part is removed, so the second app receives `/products.json`. Without the final `/`, it receives `/api/products.json` and returns `404`.

This way of sending `/` to the frontend and `/api` to the backend is very common. In Kubernetes, the same job is done by an Ingress or a Gateway.

### Add HTTPS

This uses a self-signed certificate, as in [HTTP and HTTPS](03-http-https-and-ssh.md#part-1-http-and-https):

```bash
sudo mkdir -p /etc/nginx/certs
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout /etc/nginx/certs/hello.key -out /etc/nginx/certs/hello.crt \
  -subj "/CN=hello.test" -addext "subjectAltName=DNS:hello.test"
sudo chmod 600 /etc/nginx/certs/hello.key
```

Replace the content of `/etc/nginx/sites-available/hello-app`:

```nginx
server {
    listen 80;
    server_name hello.test;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name hello.test;

    ssl_certificate     /etc/nginx/certs/hello.crt;
    ssl_certificate_key /etc/nginx/certs/hello.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx

curl -I http://hello.test
curl --cacert /etc/nginx/certs/hello.crt https://hello.test/health
```

The first returns `301` with `Location: https://hello.test/`. The second returns `{"status":"ok"}`.

The app was not changed at all, and it now supports HTTPS. For a real domain, `certbot` gets a trusted certificate and edits the Nginx file.

### Keep the app private

`hello-app` can still be reached directly on port 3000 when no firewall blocks it. Visitors should pass through Nginx only. Two ways:

- **Firewall:** open 80 and 443, but not 3000.
- **App:** listen on `127.0.0.1` only.

### Other proxies

Nginx is used here because it is common and simple. HAProxy, Traefik and Caddy do the same job.

### Common errors

| Problem | Reason | Check |
| --- | --- | --- |
| Nginx welcome page appears | `server_name` does not match, or the site is not enabled | `ls /etc/nginx/sites-enabled`, `sudo nginx -T` |
| `502 Bad Gateway` | The app is down, or `proxy_pass` has the wrong port | `sudo ss -tlnp`, `error.log` |
| `504 Gateway Time-out` | The app is too slow | App logs |
| Changes have no effect | Nginx was not reloaded | `sudo systemctl reload nginx` |
| `bind() to 0.0.0.0:80 failed` | Another program uses port 80 | `sudo ss -tlnp \| grep :80` |

### Clean up

```bash
sudo rm /etc/nginx/sites-enabled/hello-app /etc/nginx/sites-available/hello-app
sudo rm -r /etc/nginx/certs
sudo systemctl reload nginx
sudo sed -i '/hello.test/d' /etc/hosts
pkill -f "http.server 4000"
```

### Practice

1. Change `proxy_pass` to port 3001 and reload. Which status code appears, and what does the log say?
2. Remove the final `/` from the `/api/` block and explain the result.
3. Add a second name, `api.test`, that sends everything to port 4000, using its own `server` block.

<details>
<summary>Answers</summary>

1. `502`. The log shows `connect() failed (111: Connection refused)` with port 3001.
2. `404`, because the second app receives `/api/products.json`, which does not exist.
3. Add `127.0.0.1 api.test` to `/etc/hosts`, then:

```nginx
server {
    listen 80;
    server_name api.test;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
    }
}
```

</details>

---

## Summary

- Block all incoming traffic, then open only what is needed.
- Allow SSH before enabling the firewall.
- Test from another machine, not with `localhost`.
- A timeout suggests a firewall; *refused* means that nothing is listening.
- A reverse proxy gives many apps one public entrance.
- HTTPS is set up in the proxy, not in each app.
- `502` means that the proxy works but the app does not answer.
- Always run `nginx -t` before a reload.

**Next:** [Fixing Common Network Problems](05-fixing-common-network-problems.md)
