# 2. TCP/IP Model and Basic Subnetting

The TCP/IP model divides network communication into layers. Its practical value is in finding problems: check one layer at a time instead of guessing.

## The four layers

| Layer | Job | Examples | Check with |
| --- | --- | --- | --- |
| **Application** | What the programs say to each other | HTTP, DNS, SSH | `curl`, `dig` |
| **Transport** | Delivers data to the right port | TCP, UDP | `nc`, `ss` |
| **Internet** | Finds the right machine | IP | `ping`, `ip route` |
| **Link** | Moves data over the cable or Wi-Fi | Ethernet, Wi-Fi | `ip link` |

Another model, **OSI**, has seven layers. Two of its numbers are used often at work:

- **Layer 4** means TCP/UDP: decisions based on address and port.
- **Layer 7** means the application: decisions based on content, such as the URL.

## See the layers in one request

```bash
curl -v http://example.com -o /dev/null
```

Shortened example output:

```text
* Host example.com:80 was resolved.          ← DNS found the address
*   Trying 203.0.113.10:80...                ← IP: going to the machine
* Connected to example.com port 80           ← TCP: the port answered
> GET / HTTP/1.1                             ← HTTP request
< HTTP/1.1 200 OK                            ← HTTP response
```

The exact wording depends on the version of `curl`. When a request fails, the last line that worked shows where the problem is.

## TCP and UDP

| | TCP | UDP |
| --- | --- | --- |
| Checks that data arrived | Yes | No |
| Keeps the order | Yes | No |
| Cost | A little slower | Faster, less overhead |
| Used by | Websites, SSH, databases | Most DNS queries, video calls, games |

TCP starts with a short exchange called the **handshake**:

```text
client → "SYN"      Can we talk?
server → "SYN-ACK"  Yes, ready.
client → "ACK"      Good, starting.
```

Two results of a failed handshake are worth remembering:

| Result | What happened | Usual reason |
| --- | --- | --- |
| **Connection refused** | The machine answered "no" | Nothing is listening on that port |
| **Connection timed out** | Nobody answered | A firewall, or the wrong address |

Try both:

```bash
curl http://127.0.0.1:9999
curl --max-time 5 http://192.0.2.1
```

The first fails at once. The second waits for five seconds, because `192.0.2.1` is reserved for documentation and does not answer.

## Subnetting

A **subnet** is a smaller part of a network. Splitting a network keeps things apart. For example, web servers can be reachable from the internet while databases are not.

Subnets are written in **CIDR** form:

```text
10.0.1.0/24
└──┬───┘ └┬┘
first     how many bits are fixed
address
```

An IPv4 address has 32 bits. With `/24`, the first 24 bits are fixed, and 8 bits are left for machines. 8 bits give 2⁸ = 256 addresses.

| CIDR | Fixed part | Addresses |
| --- | --- | --- |
| `/16` | `10.0.x.x` | 65,536 |
| `/24` | `10.0.1.x` | 256 |
| `/26` | A quarter of a `/24` | 64 |
| `/28` | A sixteenth of a `/24` | 16 |
| `/32` | Everything | 1 (one single address) |
| `0.0.0.0/0` | Nothing | Every address |

**A bigger number after `/` means a smaller network.** Each step of +1 halves the size.

The last two rows appear often in firewall rules. `203.0.113.10/32` means "only this address", and `0.0.0.0/0` means "the whole internet".

### Same subnet or not?

With `/24`, compare the first three numbers:

| Address | In `10.0.1.0/24`? |
| --- | --- |
| `10.0.1.15` | Yes |
| `10.0.1.200` | Yes |
| `10.0.2.15` | No |

### Let Python check it

Python includes a tool for this, so there is no need to calculate by hand. Save as `subnet.py`:

```python
import ipaddress

network = ipaddress.ip_network("10.0.1.0/24")

print("Addresses:", network.num_addresses)
print("First:", network[0])
print("Last:", network[-1])

for text in ["10.0.1.15", "10.0.2.15"]:
    address = ipaddress.ip_address(text)
    print(text, "is inside" if address in network else "is outside")
```

```bash
python3 subnet.py
```

```text
Addresses: 256
First: 10.0.1.0
Last: 10.0.1.255
10.0.1.15 is inside
10.0.2.15 is outside
```

In a normal network, the first address names the network and the last is for broadcast. That leaves 254 for machines. **AWS reserves five addresses in every subnet**, so a `/24` has 251 usable addresses there.

## Example: plan a network for a shop

A shop runs on AWS. It needs web servers, a database, and two data centres, so that one can fail safely. In AWS, the private network is a **VPC** and a data centre group is an **Availability Zone**.

| Part | CIDR | Holds |
| --- | --- | --- |
| Whole network (VPC) | `10.0.0.0/16` | Everything |
| Public subnet A | `10.0.1.0/24` | Web servers, zone A |
| Public subnet B | `10.0.2.0/24` | Web servers, zone B |
| Private subnet A | `10.0.11.0/24` | Database, zone A |
| Private subnet B | `10.0.12.0/24` | Database, zone B |

```text
                  Internet
                     │
┌────────────── 10.0.0.0/16 ──────────────┐
│   zone A                  zone B        │
│  public 10.0.1.0/24     10.0.2.0/24     │  web servers
│        │                    │           │
│  private 10.0.11.0/24   10.0.12.0/24    │  databases
└─────────────────────────────────────────┘
```

Two rules make a plan valid:

1. Every subnet is inside the VPC range.
2. No two subnets overlap.

Check both with a script, `check_plan.py`:

```python
import ipaddress
from itertools import combinations

vpc = ipaddress.ip_network("10.0.0.0/16")
subnets = {
    "public-a": "10.0.1.0/24",
    "public-b": "10.0.2.0/24",
    "private-a": "10.0.11.0/24",
    "private-b": "10.0.12.0/24",
}

networks = {name: ipaddress.ip_network(cidr) for name, cidr in subnets.items()}
problems = []

for name, network in networks.items():
    if not network.subnet_of(vpc):
        problems.append(f"{name} is outside the VPC")

for (name1, net1), (name2, net2) in combinations(networks.items(), 2):
    if net1.overlaps(net2):
        problems.append(f"{name1} overlaps {name2}")

print("\n".join(problems) or "The plan is valid")
```

```text
The plan is valid
```

Change `public-b` to `10.0.1.128/25` and run it again:

```text
public-a overlaps public-b
```

Keep this plan. The same numbers are used for the VPC in Unit 7.

## Practice

1. How many addresses are in a `/25` and a `/27`?
2. Is `10.0.5.130` inside `10.0.5.0/25`? Check with Python.
3. A firewall rule allows SSH from `0.0.0.0/0`. What does this mean, and what is better?
4. Add two more private subnets for a cache to `check_plan.py`, and make sure that the plan is valid.

<details>
<summary>Answers</summary>

1. 128 and 32.
2. No. That subnet ends at `10.0.5.127`.
3. The whole internet can try to connect. Allowing one trusted address with `/32` is better.
4. For example, `10.0.21.0/24` and `10.0.22.0/24`.

</details>

## Summary

- Check problems layer by layer: name, machine, port, application.
- *Refused* means that nothing is listening. *Timed out* often means a firewall.
- `/24` has 256 addresses, and a bigger number means a smaller network.

**Next:** [HTTP, HTTPS and SSH](03-http-https-and-ssh.md)
