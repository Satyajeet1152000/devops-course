# 3. Images and Containers

- An **image** is a package that does not change.
- A **container** is a running copy made from an image.

It is like a class and its objects in JavaScript: one image can create many containers.

```text
             ┌──► container web1
image nginx ─┼──► container web2
             └──► container web3
```

## Image names

```text
docker.io / library / nginx : 1.29-alpine
└───┬───┘   └──┬──┘   └─┬─┘   └────┬────┘
 registry    owner     name       tag
```

`nginx` alone is a short form of `docker.io/library/nginx:latest`.

> **`latest` is only a name.** It does not promise the newest version, and it can point to a different image next week. For real projects, write a clear version such as `node:26-alpine`.

```bash
docker pull nginx:alpine
docker image ls
```

## Run the first web server

```bash
docker run -d --name web1 -p 8080:80 nginx:alpine
curl -I http://localhost:8080
```

```text
HTTP/1.1 200 OK
```

A web server is running, and nothing was installed on the machine.

| Option | Meaning |
| --- | --- |
| `-d` | Run in the background |
| `--name web1` | Give it a name |
| `-p 8080:80` | Port 8080 on the machine leads to port 80 in the container |
| `--rm` | Remove the container when it stops |
| `-it` | Interactive, for typing inside the container |

## Commands used every day

```bash
docker ps                    # running containers
docker ps -a                 # stopped ones too
docker logs web1             # output of the app
docker exec -it web1 sh      # open a shell inside (type exit to leave)
docker stop web1             # stop
docker start web1            # start the same container again
docker restart web1
docker rm web1               # remove a stopped container
docker rm -f web1            # stop and remove
```

`docker run` creates a **new** container every time. `docker start` starts an **existing** one again.

```text
docker run ──► running ──docker stop──► stopped ──docker rm──► gone
                  ▲                        │
                  └──────docker start──────┘
```

## Example: containers are separate

Create two containers from the same image, and change one:

```bash
docker rm -f web1 2> /dev/null
docker run -d --name web1 -p 8081:80 nginx:alpine
docker run -d --name web2 -p 8082:80 nginx:alpine

docker exec web1 sh -c 'echo "Hello from web1" > /usr/share/nginx/html/index.html'

curl http://localhost:8081
curl -s http://localhost:8082 | grep title
```

```text
Hello from web1
<title>Welcome to nginx!</title>
```

`web2` and the image did not change.

## Example: changes disappear

Remove `web1` and create it again:

```bash
docker rm -f web1
docker run -d --name web1 -p 8081:80 nginx:alpine
curl -s http://localhost:8081 | grep title
```

```text
<title>Welcome to nginx!</title>
```

The change is gone. It was saved in the container, not in the image. This is an important rule:

> **Containers are temporary.** Put code and settings into the **image**, and data into a **volume**. Never fix a live server by editing files inside a container.

It sounds like a limit, but it is a strength. Every new container starts in the same known state, and a broken one can simply be replaced.

Clean up:

```bash
docker rm -f web1 web2
```

## Look inside

```bash
docker run -d --name web -p 8080:80 nginx:alpine

docker inspect web                                    # everything, as JSON
docker inspect -f '{{.State.Status}}' web             # one value
docker inspect -f '{{.Config.Image}}' web
docker port web                                       # published ports
docker top web                                        # processes inside
docker stats --no-stream web                          # memory and CPU
docker diff web                                       # files changed since start
```

Copy files in and out:

```bash
docker cp web:/etc/nginx/nginx.conf .
echo "Copied page" > index.html
docker cp index.html web:/usr/share/nginx/html/index.html
curl http://localhost:8080
```

`docker cp` is useful for looking into a problem. It is not a way to deploy.

```bash
docker rm -f web
```

## Images are made of layers

```bash
docker image history nginx:alpine
```

Each line is a layer: one set of file changes on top of the one before.

```text
┌─────────────────────────────┐
│ container layer (writable)  │ ← removed with the container
├─────────────────────────────┤
│ settings and start command  │ ┐
├─────────────────────────────┤ │
│ Nginx                       │ ├ image (read only)
├─────────────────────────────┤ │
│ Alpine Linux                │ ┘
└─────────────────────────────┘
```

Images with the same base share its layers, so they are stored and downloaded only once. Layers also make builds fast, as [Writing a Dockerfile](04-writing-a-dockerfile.md) shows.

## Use a tool without installing it

Images are handy for running a tool once:

```bash
docker run --rm node:26-alpine node -e "console.log(process.version)"
docker run --rm -it node:26-alpine node       # Node.js console, .exit to leave
```

Any version of Node.js can be tried this way, and nothing stays installed.

## Free disk space

Images and stopped containers fill the disk over time.

```bash
docker system df              # how much space is used
docker container prune        # remove all stopped containers
docker image prune            # remove images without a name
docker image rm nginx:alpine  # remove one image
```

> **⚠️ `docker system prune -a --volumes` removes far more:** every image not used by a container, and unused volumes without a name, which may still hold data. Check with `docker system df` and `docker ps -a` first.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `The container name "/web" is already in use` | An old container has this name | `docker rm -f web` |
| `port is already allocated` | Another program uses this port | Choose another port on the left side, such as `-p 8090:80` |
| `pull access denied` or `not found` | Wrong name or tag, or a private image | Check the name on Docker Hub |
| The container is missing from `docker ps` | It stopped already | `docker ps -a`, then `docker logs <name>` |

## Practice

1. Start three Nginx containers on ports 8001, 8002 and 8003 using a Bash loop. Then remove them the same way.
2. Run `docker run -d --name test alpine:3.23`. Why is it not shown in `docker ps`?
3. Print the Node.js versions of `node:24-alpine` and `node:26-alpine`.
4. Find which user the main process of an Nginx container runs as.

<details>
<summary>Answers</summary>

1. The loops:

```bash
for n in 1 2 3; do
  docker run -d --name "web$n" -p "800$n:80" nginx:alpine
done

for n in 1 2 3; do docker rm -f "web$n"; done
```

2. A container runs only as long as its main process. Alpine starts a shell, which has nothing to do and ends at once. `docker ps -a` shows it as `Exited (0)`.
3. `docker run --rm node:24-alpine node --version`, and the same with 26.
4. Start one and run `docker top <name>`. The main process is `root`, and the worker processes run as another user.

</details>

## Summary

- An image is the package, and a container is a running copy.
- Changes inside a container disappear when it is removed.
- A container lives as long as its main process.
- Use clear version tags instead of `latest`.

**Next:** [Writing a Dockerfile](04-writing-a-dockerfile.md)
