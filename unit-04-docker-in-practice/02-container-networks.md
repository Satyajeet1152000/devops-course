# 2. Container Networks

Containers often need to talk to each other: an app to its database, or a proxy to its app. A Docker **network** connects some containers and keeps others apart.

## Containers find each other by name

Create a network and put a web server on it:

```bash
docker network create shop-net
docker run -d --name web --network shop-net nginx:alpine
```

Call it from a second container on the same network:

```bash
docker run --rm --network shop-net alpine:3.23 wget -qO- http://web | grep title
```

```text
<title>Welcome to nginx!</title>
```

There is no IP address and no `-p`. Docker runs a small DNS server inside the network, so the container name `web` works as an address.

IP addresses should not be used here, because a container can get a new one every time it is created.

## The default network is different

Without `--network`, a container joins the default network, called `bridge`. Names do not work there:

```bash
docker run -d --name web2 nginx:alpine
docker run --rm alpine:3.23 wget -qO- -T 3 http://web2
```

```text
wget: bad address 'web2'
```

Both containers are on the same default network, but only networks created by hand (or by Compose) have the name service. This is the reason for a simple rule: **always create a network.**

```bash
docker rm -f web2
```

## `-p` is only for traffic from outside

```text
laptop ──► localhost:8080 ──► -p 8080:80 ──► web:80
                                              ▲
other container ──────── http://web:80 ───────┘   no -p needed
```

| Caller | Address |
| --- | --- |
| Browser on the laptop | `http://localhost:8080` (needs `-p 8080:80`) |
| Container on the same network | `http://web:80` |

Containers use the port **inside** the container, never the published one. With `-p 8080:80`, the address `http://web:8080` does not work between containers.

## `localhost` inside a container

Inside a container, `localhost` means **that container**. This causes the most common connection error of all:

```bash
docker run --rm --network shop-net alpine:3.23 wget -qO- -T 3 http://localhost
```

```text
wget: can't connect to remote host: Connection refused
```

| The app runs in | The database runs in | Database address |
| --- | --- | --- |
| Laptop | Container with `-p 5432:5432` | `localhost` |
| Container | Container on the same network | Its name, such as `db` |
| Container | Laptop | `host.docker.internal` |

`host.docker.internal` works in Docker Desktop. On Linux, add this option:

```bash
docker run --rm --add-host host.docker.internal:host-gateway \
  alpine:3.23 getent hosts host.docker.internal
```

## Example: keep the database private

A visitor should reach the proxy, the proxy should reach the app, and only the app should reach the database. Two networks make this possible:

```text
        ┌──── front ────┐   ┌──── back ─────┐
visitor ──► proxy ──► app ──────► app ──► db
        └───────────────┘   └───────────────┘
```

The app is on both networks. The proxy is not on `back`, so it cannot reach the database, even when an attacker takes control of the proxy.

Build it by hand once:

```bash
docker network create front
docker network create --internal back

docker run -d --name db --network back \
  -e POSTGRES_PASSWORD=example-only postgres:18-alpine
docker run -d --name proxy --network front nginx:alpine
docker run -d --name app --network front alpine:3.23 sleep 600
docker network connect back app
```

Test every path:

```bash
until docker exec db pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done

docker exec app nc -zv -w 3 db 5432      # app → db: open
docker exec app nc -zv -w 3 proxy 80     # app → proxy: open
docker exec proxy nc -zv -w 3 db 5432    # proxy → db: bad address
docker exec db ping -c 1 -W 3 1.1.1.1    # db → internet: fails
```

`--internal` also cuts the network off from the internet. A stolen database container cannot easily send data out.

Clean up:

```bash
docker rm -f web db proxy app
docker network rm shop-net front back
```

### The same in Compose

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks: [front]

  app:
    image: notes-app:2.0
    networks: [front, back]

  db:
    image: postgres:18-alpine
    networks: [back]

networks:
  front:
  back:
    internal: true
```

This is only the network part; passwords and volumes are left out here. The [practice project](05-practice-project.md) has the full file.

Without a `networks` section, Compose creates one network for the project and connects every service to it. That is enough for small projects.

## Commands

```bash
docker network ls
docker network create demo-net
docker network inspect demo-net        # which containers are connected?
docker network rm demo-net
docker network prune                   # remove unused networks
```

Show only the names of the connected containers:

```bash
docker network inspect -f '{{range .Containers}}{{.Name}} {{end}}' bridge
```

## Network types

| Type | Meaning | Use |
| --- | --- | --- |
| `bridge` | A private network on one machine | Nearly always |
| `host` | The container uses the machine's network directly | Special cases; no separation |
| `none` | No network at all | Jobs that only work with files |
| `overlay` | Connects several machines | Docker Swarm |

Kubernetes has its own network for several machines, so `overlay` is not needed in these notes.

## Example: find out why containers cannot connect

An app reports `getaddrinfo ENOTFOUND db`. Create the situation:

```bash
docker network create net-a
docker network create net-b
docker run -d --name db --network net-a nginx:alpine
docker run -d --name app --network net-b alpine:3.23 sleep 600
```

**1. Does the name work?**

```bash
docker exec app nslookup db
```

The name is not found.

**2. Which networks are they on?**

```bash
for c in app db; do
  docker inspect -f '{{.Name}}: {{range $n, $x := .NetworkSettings.Networks}}{{$n}} {{end}}' "$c"
done
```

```text
/app: net-b
/db: net-a
```

They share no network. **3. Connect them and test again:**

```bash
docker network connect net-a app
docker exec app wget -qO- http://db | grep title
```

```bash
docker rm -f app db
docker network rm net-a net-b
```

| Error in the app | Meaning | Check |
| --- | --- | --- |
| `ENOTFOUND db` or `bad address` | The name is unknown | Same network? Right name? Is the container running? |
| `ECONNREFUSED` | The name works, but nothing listens on that port | Right port? Has the program started? Is `localhost` used by mistake? |
| `ETIMEDOUT` | No answer | Networks and firewall |

These are the same three cases as in [Unit 2](../unit-02-networking-and-scripting/05-fixing-common-network-problems.md): name, port and path.

## Practice

1. Start Nginx with `-p 8080:80` on a new network. Which address does the laptop use, and which one does another container use?
2. In the notes project from [Docker Compose](01-docker-compose.md), prove that the database cannot be reached from the laptop, but can be reached from the app container.
3. Start two containers with `--network-alias web` on one network and run `nslookup web` from a third. What is the result?

<details>
<summary>Answers</summary>

1. `http://localhost:8080` from the laptop, and `http://<name>:80` from the container.
2. `nc -zv localhost 5432` fails on the laptop, unless another PostgreSQL runs there. `docker compose exec app nc -zv -w 3 db 5432` succeeds.
3. Both addresses are returned. This is a simple form of load balancing by name.

</details>

## Summary

- Containers on the same created network find each other by name.
- `-p` is only for traffic from outside; containers use the inner port.
- `localhost` inside a container is the container itself.
- Separate networks keep a database away from everything that does not need it.

**Next:** [Making images smaller](03-making-images-smaller.md)
