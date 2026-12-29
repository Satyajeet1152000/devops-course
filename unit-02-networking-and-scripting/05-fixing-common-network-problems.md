# 5. Fixing Common Network Problems

"The website is down" can have many causes. Guessing wastes time. Checking in a fixed order finds the cause quickly.

## The five questions

```text
1. NAME      Does the name give the right address?      dig, getent
2. MACHINE   Can the machine be reached?                ping, ip route
3. PORT      Does the port answer?                      nc, curl
4. PROGRAM   Is the program running and listening?      ss, systemctl
5. APP       Does the app give the right answer?        curl -v, logs
```

Go from top to bottom and stop at the first "no".

## Tools

```bash
sudo apt install -y dnsutils netcat-openbsd iputils-ping curl
```

| Question | Command | Good result |
| --- | --- | --- |
| Name | `getent hosts example.com` | An address |
| Machine | `ping -c 3 example.com` | Replies |
| Port | `nc -zv -w 3 example.com 443` | `succeeded` |
| Program | `sudo ss -tlnp \| grep 3000` | A `LISTEN` line |
| App | `curl -v http://localhost:3000/health` | `200 OK` |

> **Ping can mislead.** Many servers, and AWS security groups by default, ignore ping. No reply does not prove that the machine is down, so check the port as well.

## Read the error first

The error message often answers the question already:

| Message | `curl` exit code | Problem | Look at |
| --- | --- | --- | --- |
| `Could not resolve host` | 6 | Name | DNS, `/etc/hosts`, spelling |
| `Connection refused` | 7 | Program | Is it running? Which address and port? |
| `Connection timed out` | 28 | Path | Firewall, security group, wrong address |
| `SSL certificate problem` | 60 | Certificate | Expiry date, name, issuer |
| `502 Bad Gateway` | – | App behind the proxy | App service and its logs |
| `500` | – | Code | App logs |

Try three of them:

```bash
curl -s http://no-such-site.invalid; echo "exit code: $?"
curl -s http://127.0.0.1:9999; echo "exit code: $?"
curl -s --max-time 3 http://192.0.2.1; echo "exit code: $?"
```

```text
exit code: 6
exit code: 7
exit code: 28
```

## A script that checks in order

Save as `netcheck.sh`:

```bash
#!/usr/bin/env bash
set -uo pipefail

host="${1:?Usage: netcheck.sh <host> [port] [path]}"
port="${2:-80}"
path="${3:-/}"
scheme="http"
[[ "$port" == "443" ]] && scheme="https"
url="$scheme://$host:$port$path"

status="$(curl -s -o /dev/null --max-time 5 -w "%{http_code}" "$url")"
code=$?

case "$code" in
  0)  echo "Answer received: HTTP $status" ;;
  6)  echo "NAME: $host was not found. Check DNS and spelling." ;;
  7)  echo "PORT: could not connect to $port. Is the program running?" ;;
  28) echo "PATH: no answer in 5 seconds. Check firewall and address." ;;
  35|60) echo "TLS: the secure connection failed. Check the certificate." ;;
  *)  echo "OTHER: curl exit code $code" ;;
esac

if [[ "$code" -ne 0 || "$status" -ge 500 ]]; then
  exit 1
fi
```

```bash
bash netcheck.sh localhost 3000 /health
bash netcheck.sh localhost 9999
bash netcheck.sh no-such-site.invalid
bash netcheck.sh github.com 443
```

```text
Answer received: HTTP 200
PORT: could not connect to 9999. Is the program running?
NAME: no-such-site.invalid was not found. Check DNS and spelling.
Answer received: HTTP 200
```

`set -e` is left out on purpose. The script must continue after `curl` fails, so that it can explain why.

## Worked example: "the shop is down"

A visitor reports that `http://hello.test` does not open. The setup is Nginx on port 80, with the app on port 3000.

**1. Name**

```bash
getent hosts hello.test      # 127.0.0.1 → correct
```

**2 and 3. Machine and port**

```bash
nc -zv -w 3 hello.test 80    # succeeded → Nginx is reachable
```

**4 and 5. Program and app**

```bash
curl -I http://hello.test    # 502 Bad Gateway → the problem is behind Nginx
sudo ss -tlnp | grep 3000    # nothing → the app is not listening
systemctl status hello-app --no-pager
journalctl -u hello-app -n 20 --no-pager
```

The log gives the reason. After fixing it, confirm the way the visitor sees it, not only inside the server:

```bash
curl -I http://hello.test    # 200 OK
```

Then ask one more question: **how can this be noticed earlier next time?** The practice project of this unit gives an answer.

## Practice: break and find

Set up Nginx and `hello-app` as in [Reverse proxy](04-firewalls-and-reverse-proxies.md#part-2-reverse-proxy), with the HTTP version of the site. Run one case at a time, ideally prepared by another person. Find the cause using the five questions, then fix it.

**Case 1**

```bash
sudo systemctl stop nginx
```

**Case 2**

```bash
sudo sed -i 's/127.0.0.1 hello.test/192.0.2.1 hello.test/' /etc/hosts
```

**Case 3**

```bash
sudo sed -i 's/127.0.0.1:3000/127.0.0.1:3999/' /etc/nginx/sites-available/hello-app
sudo systemctl reload nginx
```

**Case 4**

```bash
sudo sed -i 's/server_name hello.test/server_name helo.test/' /etc/nginx/sites-available/hello-app
sudo systemctl reload nginx
```

<details>
<summary>Causes and fixes</summary>

| Case | What appears | Cause | Fix |
| --- | --- | --- | --- |
| 1 | `Connection refused` | Nginx is stopped | `sudo systemctl start nginx` |
| 2 | `Connection timed out` | The name points to a wrong address | Correct the line in `/etc/hosts` |
| 3 | `502 Bad Gateway`, while port 3000 works directly | Nginx sends requests to the wrong port | Correct `proxy_pass`, then test and reload |
| 4 | Nginx welcome page | `server_name` does not match, so the default site answers | Correct the name, then test and reload |

Case 4 is the hardest, because the status is `200`. A check that looks only at the status code would miss it. That is why a good health check also looks at the content.

</details>

## Write it down

After a real problem, a few lines help the next person:

```text
What happened:   Site returned 502 from 10:05 to 10:20
Cause:           App stopped after a wrong port in the settings
Fix:             Corrected PORT and restarted the service
Next time:       Health check runs every 5 minutes
```

## Summary

- Check in order: name, machine, port, program, app.
- Read the exact error before changing anything.
- Change one thing at a time, then test again.
- Confirm the fix from the visitor's side.

**Next:** [Python Scripting Through Code Samples](06-python-scripting.md)
