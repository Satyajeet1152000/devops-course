# 1. IP Addresses, Ports and DNS

This topic has two parts:

1. [IP addresses and ports](#part-1-ip-addresses-and-ports)
2. [DNS](#part-2-dns)

---

## Part 1: IP addresses and ports

When a browser opens a website, it needs two things:

- An **IP address**, to find the right machine
- A **port**, to find the right program on that machine

Think of an apartment building. The IP address is the street address, and the port is the flat number.

```text
http://192.168.1.20:3000
       └─────┬────┘ └┬─┘
        IP address  port
```

### Find the addresses of a machine

Run these on Ubuntu:

```bash
hostname -I          # addresses of this machine
ip -br addr          # address of each network interface
ip route             # where traffic leaves the machine
curl -s https://checkip.amazonaws.com   # address seen from the internet
```

Example output of `ip -br addr`:

```text
lo      UNKNOWN   127.0.0.1/8
eth0    UP        192.168.64.5/24
```

- `lo` is the **loopback**. It only connects the machine to itself.
- `eth0` is the network connection. The name can differ, such as `ens3` or `enp0s1`.

### Private and public addresses

The address from `hostname -I` is usually different from the one shown by the last command. The first is **private** and the second is **public**.

| Type | Works from | Example |
| --- | --- | --- |
| Private | Inside the same network only | `192.168.64.5` |
| Public | The internet | `203.0.113.10` |

These ranges are always private:

| Range | Often used in |
| --- | --- |
| `10.0.0.0` – `10.255.255.255` | Cloud and company networks |
| `172.16.0.0` – `172.31.255.255` | Docker networks |
| `192.168.0.0` – `192.168.255.255` | Home networks |

A router gives many private machines access to the internet through one public address. This is called **NAT**.

In a typical setup, only the web server gets a public address. The database stays private, so nobody on the internet can reach it directly.

> The addresses above are **IPv4**. **IPv6** is newer and longer, for example `2001:db8::1`. The ideas are the same.

### Common ports

| Port | Used by |
| --- | --- |
| `22` | SSH |
| `53` | DNS |
| `80` | HTTP |
| `443` | HTTPS |
| `3000` | Often used by Node.js apps in development |
| `3306` | MySQL |
| `5432` | PostgreSQL |
| `6379` | Redis |
| `27017` | MongoDB |

Ports go from 1 to 65535. On Linux, a normal user usually cannot open ports below 1024. This is one reason why apps run on ports such as 3000, with Nginx in front on port 80.

### See which ports are open

```bash
sudo ss -tulpn
```

| Letter | Meaning |
| --- | --- |
| `t`, `u` | TCP and UDP |
| `l` | Only programs waiting for connections |
| `p` | Show the program |
| `n` | Show numbers, not names |

### `127.0.0.1` and `0.0.0.0`

This small difference causes many "it works on the server but not from outside" problems.

| Listening on | Who can connect |
| --- | --- |
| `127.0.0.1` | Only programs on the same machine |
| `0.0.0.0` | Any machine that can reach it |

**Try it.** Start a server that listens only on `127.0.0.1`:

```bash
mkdir -p ~/net-demo && cd ~/net-demo
echo "It works" > index.html
python3 -m http.server 8000 --bind 127.0.0.1 > /dev/null 2>&1 &
sleep 1
```

Call it in two ways:

```bash
curl http://127.0.0.1:8000

my_ip=$(hostname -I | awk '{print $1}')
curl "http://$my_ip:8000"
```

The first works. The second fails:

```text
It works
curl: (7) Failed to connect to 192.168.64.5 port 8000 ...
```

It is the same machine and the same port, but the server is not listening on that address. Check it:

```bash
ss -tln | grep 8000
```

```text
LISTEN 0  5  127.0.0.1:8000  0.0.0.0:*
```

Restart it on all addresses:

```bash
pkill -f "http.server 8000"
python3 -m http.server 8000 --bind 0.0.0.0 > /dev/null 2>&1 &
sleep 1
curl "http://$my_ip:8000"
```

```text
It works
```

Clean up:

```bash
pkill -f "http.server 8000"
```

**This returns in Docker.** An app inside a container that listens on `127.0.0.1` cannot be reached from outside the container, even when the port is published.

**Which one to choose?** Use `127.0.0.1` for things that should stay internal, such as a database on the same machine. Use `0.0.0.0` only when other machines must connect.

### Practice

1. Which of these are private: `10.4.2.1`, `8.8.8.8`, `172.20.0.3`, `192.168.5.9`, `172.40.0.1`?
2. List all open ports on the machine, and name the program behind each one.
3. Start a server on port 9000 for the local machine only. Prove that it cannot be reached through the other address.
4. An app works with `curl localhost:3000` on the server, but not from a laptop. What should be checked first?

<details>
<summary>Answers</summary>

1. `10.4.2.1`, `172.20.0.3` and `192.168.5.9`. The private range for `172` ends at `172.31.255.255`, so `172.40.0.1` is not private.
2. `sudo ss -tulpn`
3. `python3 -m http.server 9000 --bind 127.0.0.1`, then `curl` with the address from `hostname -I`.
4. The listening address, with `sudo ss -tlnp | grep 3000`. If it shows `127.0.0.1`, only the server itself can connect. If it shows `0.0.0.0` or `*`, the next check is the firewall.

</details>

---

## Part 2: DNS

People remember names such as `github.com`. Computers connect to IP addresses. **DNS** turns the name into the address.

```text
browser: "Where is example.com?"
   │
   ▼
DNS server: "It is at this IP address"
   │
   ▼
browser connects to that address
```

### Ask DNS a question

```bash
sudo apt install -y dnsutils
dig +short example.com
```

The output is one or more IP addresses. They can change over time.

For more detail:

```bash
dig example.com
```

The important part looks like this:

```text
;; ANSWER SECTION:
example.com.    300    IN    A    203.0.113.10
```

| Part | Meaning |
| --- | --- |
| `example.com.` | The name |
| `300` | **TTL**: how many seconds the answer may be remembered |
| `A` | The record type |
| `203.0.113.10` | The answer |

### Record types

| Type | Points to | Example use |
| --- | --- | --- |
| `A` | An IPv4 address | `shop.com` → `203.0.113.10` |
| `AAAA` | An IPv6 address | `shop.com` → `2001:db8::1` |
| `CNAME` | Another name | `www.shop.com` → `shop.com` |
| `MX` | A mail server | Email for `@shop.com` |
| `TXT` | Text | Proving who owns a domain |
| `NS` | The DNS servers in charge | Which provider manages the domain |

```bash
dig +short github.com A
dig +short github.com MX
dig +short github.com NS
```

### How a name is found

```text
1. Remembered answer on the machine?   → use it
2. Listed in /etc/hosts?               → use it
3. Ask a DNS server                    → use and remember the answer
```

The exact order of the first two depends on the system. The useful part is that `/etc/hosts` is used before any outside DNS server.

### Example: create a local name

`/etc/hosts` is a simple text file of names and addresses. It is useful for testing a website before the real DNS is ready.

```bash
echo "127.0.0.1 shop.test" | sudo tee -a /etc/hosts
getent hosts shop.test
```

```text
127.0.0.1       shop.test
```

Test it with a real server:

```bash
mkdir -p ~/net-demo && cd ~/net-demo
echo "Shop home page" > index.html
python3 -m http.server 8000 > /dev/null 2>&1 &
sleep 1
curl http://shop.test:8000
```

```text
Shop home page
```

The name works only on this machine. A public DNS server knows nothing about it:

```bash
dig +short shop.test @1.1.1.1
```

The output is empty. `@1.1.1.1` asks one specific DNS server, which skips `/etc/hosts`.

Clean up:

```bash
pkill -f "http.server 8000"
sudo sed -i '/shop.test/d' /etc/hosts
```

> **WSL:** `/etc/hosts` can be created again when WSL restarts, which removes added lines.

### Example: move a website to a new server

A shop moves from the old server `203.0.113.10` to the new server `203.0.113.20`. The DNS record has a TTL of 86400 seconds, which is one day.

If the record is simply changed, some visitors reach the old server for up to a day, because their DNS server remembers the old answer.

A safer plan:

1. **A day or more before:** lower the TTL to 300 (five minutes).
2. **Wait** until the old TTL has passed.
3. **Start the new server** and test it.
4. **Change the A record** to the new address.
5. **Keep the old server running** until its logs show no more visitors.
6. **Raise the TTL** again.

Test the new server before step 4, without changing DNS:

```bash
curl --resolve shop.example:80:203.0.113.20 http://shop.example/
```

`--resolve` tells `curl` which address to use for a name. The command above uses example addresses, so it needs real values to work.

Try it with a local server:

```bash
cd ~/net-demo
python3 -m http.server 8000 > /dev/null 2>&1 &
sleep 1
curl --resolve shop.example:8000:127.0.0.1 http://shop.example:8000/
pkill -f "http.server 8000"
```

### When DNS fails

```bash
curl http://does-not-exist.invalid
```

```text
curl: (6) Could not resolve host: does-not-exist.invalid
```

`Could not resolve host` always means that the **name** was not found. The web server was never contacted, so there is no reason to check it yet.

| Check | Command |
| --- | --- |
| Is the name spelled correctly? | `dig +short name` |
| Does another DNS server know it? | `dig +short name @1.1.1.1` |
| Is there an old line in the hosts file? | `grep name /etc/hosts` |
| Does DNS work at all? | `dig +short example.com` |

If the second command gives a different answer from the first, the usual reasons are an old remembered answer or a line in `/etc/hosts`.

### Practice

1. Find the TTL for `github.com`. Run `dig github.com` a few times. What happens to the number?
2. Add `api.test` to `/etc/hosts`, pointing to `127.0.0.1`, and check it with `getent`.
3. A website opens on a phone but not on a laptop. `dig +short site.com` and `dig +short site.com @1.1.1.1` give different addresses on the laptop. What are two possible reasons?

<details>
<summary>Answers</summary>

1. It often counts down, because the DNS server is returning a remembered answer and showing the time left. The number can jump when the answer is refreshed.
2. `echo "127.0.0.1 api.test" | sudo tee -a /etc/hosts`, then `getent hosts api.test`.
3. An old answer is still remembered, or `/etc/hosts` has a line for that name. Large sites can also give different addresses on purpose, based on location.

</details>

---

## Summary

- An IP address finds the machine, and a port finds the program.
- Private addresses are not reachable from the internet.
- `127.0.0.1` means "this machine only"; `0.0.0.0` means "all addresses".
- DNS turns names into addresses.
- `A` points to an address, and `CNAME` points to another name.
- Lower the TTL before moving a site.
- `Could not resolve host` is a DNS problem, not a web server problem.

**Next:** [TCP/IP Model and Basic Subnetting](02-tcp-ip-model-and-basic-subnetting.md)
