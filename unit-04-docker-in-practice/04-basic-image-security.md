# 4. Basic Image Security

An image contains an operating system, libraries and the app. A weakness in any of them can be attacked. A few habits remove most of the risk.

| Habit | Protects against |
| --- | --- |
| Use trusted, clear versions | Fake or changed images |
| Scan images | Known weaknesses |
| Do not run as root | A small bug becoming a big problem |
| Keep secrets out | Stolen passwords |
| Limit what a container can do | Damage after an attack |

The examples use `notes-app:2.0` from [Docker Compose](01-docker-compose.md).

## 1. Use trusted images with clear versions

On Docker Hub, prefer images marked **Docker Official Image** or **Verified Publisher**. Anyone can upload the others.

| Line | How exact |
| --- | --- |
| `FROM node` | Any version, may change at any time |
| `FROM node:26-alpine` | Version 26, gets updates |
| `FROM node:26-alpine@sha256:...` | Exactly this image, never changes |

A **digest** (`sha256:...`) is the fingerprint of the content. A tag can be moved to another image, but a digest cannot.

```bash
docker pull node:26-alpine
docker image inspect -f '{{index .RepoDigests 0}}' node:26-alpine
```

For learning, `node:26-alpine` is fine. Companies often pin the digest and let a tool such as Dependabot suggest updates.

## 2. Scan an image

A **scanner** compares the packages in an image with a public list of known weaknesses, called **CVEs**. Trivy is a popular free scanner:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v trivy-cache:/root/.cache/ \
  aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL notes-app:2.0
```

- The Docker socket lets Trivy read local images. It gives full control over Docker, so share it only with trusted tools.
- The cache volume keeps the list of weaknesses, so that the next scan is faster.

The result has one line per problem:

| Column | Meaning |
| --- | --- |
| Library | The package with the problem |
| Vulnerability | The CVE number |
| Severity | `LOW`, `MEDIUM`, `HIGH` or `CRITICAL` |
| Installed Version | What the image has now |
| Fixed Version | Where the problem is solved; empty means no fix yet |

Compare it with an old image:

```bash
docker run --rm -v trivy-cache:/root/.cache/ \
  aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL --scanners vuln node:18
```

The list is much longer. Node.js 18 has had no updates since April 2025. This shows that an image **gets less safe with time, even when nobody changes it**.

### What to do with the results

```text
Is there a fixed version?
├─ yes → update the base image or the package, then build and scan again
└─ no  → is the package needed?
         ├─ no  → remove it, or choose a smaller base image
         └─ yes → note it, limit the container, and check again later
```

Most findings disappear with one command, which downloads the newest base image:

```bash
docker build --pull --no-cache -t notes-app:2.0 .
```

Zero findings is not always possible. Start with `CRITICAL` and `HIGH` problems that have a fix.

> **Scanners can be attacked too.** In March 2026, attackers published harmful versions of Trivy (0.69.4 to 0.69.6) for a short time. Projects that used `latest` could receive them automatically. This is why the version is written out above.

## 3. Do not run as root

By default, the main process in many images runs as `root`. An attacker who breaks into the app then has more ways to do damage.

```bash
docker run --rm node:26-alpine whoami        # root
docker run --rm notes-app:2.0 whoami         # node
```

The Node.js image includes a user called `node`. Images without one need two lines:

```dockerfile
FROM alpine:3.23
RUN addgroup -S app && adduser -S app -G app
USER app
CMD ["sleep", "300"]
```

Put `USER` **after** the steps that need root, such as installing packages.

## 4. Keep secrets out of images

Everything in an image can be read by everyone who has it. Try it with a wrong example:

`Dockerfile.leak`:

```dockerfile
FROM alpine:3.23
ENV API_KEY=example-secret-123
RUN echo "db-password-456" > /tmp/secret.txt
RUN rm /tmp/secret.txt
```

```bash
mkdir -p ~/leak-demo && cd ~/leak-demo
# create Dockerfile.leak here, then:
docker build -q -t leak-demo -f Dockerfile.leak .

docker image inspect -f '{{.Config.Env}}' leak-demo
docker image history --no-trunc leak-demo | grep secret
```

Both secrets are visible, including the one in the deleted file.

**When the running app needs a secret**, pass it at start with an environment variable, or mount it as a file.

**When the build needs a secret**, such as a token for a private npm registry, use a **build secret**. It is available only during one step and is not saved:

```dockerfile
FROM node:26-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t private-app .
```

If a secret was ever inside a shared image, change the secret. Building a new image does not remove the old one from other machines.

## 5. Limit the running container

These options cost nothing and make an attack much harder:

```bash
docker run --rm \
  --read-only --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 256m --cpus 0.5 --pids-limit 100 \
  notes-app:2.0 node --input-type=module \
  -e "import { writeFileSync } from 'node:fs'; writeFileSync('/app/x', 'test');"
```

The command tries to write a file and fails with a message such as:

```text
Error: EROFS: read-only file system, open '/app/x'
```

| Option | Effect |
| --- | --- |
| `--read-only` | The files of the container cannot be changed |
| `--tmpfs /tmp` | A small writable folder in memory |
| `--cap-drop ALL` | Removes special root rights that most apps never need |
| `no-new-privileges` | A process cannot gain more rights later |
| `--memory`, `--cpus`, `--pids-limit` | One container cannot use up the whole machine |

The same in Compose:

```yaml
services:
  app:
    image: notes-app:2.0
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    cpus: 0.5
    pids_limit: 100
```

Not every image can work this way. PostgreSQL, for example, needs some rights during its start, so `cap_drop: [ALL]` would break it. Add limits one at a time, and test after each.

> **⚠️ Never use `--privileged`** to make an error disappear. It turns off nearly all protection.

## A safer Dockerfile

```dockerfile
FROM node:26-alpine
WORKDIR /app
ENV NODE_ENV=production

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY app.js server.js store.js ./

USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

- [ ] Official image with a clear version
- [ ] No secret in `ENV`, `ARG` or `COPY`
- [ ] Only the needed files are copied
- [ ] No development packages
- [ ] A normal user, not root
- [ ] Scanned, and built again regularly

Docker can check a Dockerfile for common mistakes without building it:

```bash
docker build --check .
```

## Practice

1. Scan `python:3.9` and `python:3.14-slim`. Which one has more `HIGH` and `CRITICAL` findings, and why?
2. This file has five problems. Find them:

```dockerfile
FROM node:latest
COPY . .
ENV DB_PASSWORD=admin123
RUN npm install
CMD npm start
```

3. A scan shows a `CRITICAL` problem in a package with no fixed version. The app does not use that package. What can be done?

<details>
<summary>Answers</summary>

1. `python:3.9` should have more. It is a full image, and Python 3.9 stopped receiving updates in October 2025.
2. The problems are:
   - `latest` can change at any time.
   - `COPY . .` comes before the install, so the cache is lost with every change. Without `.dockerignore`, `.env` and `.git` may be copied too.
   - The password is stored in the image.
   - `npm install` may change versions; use `npm ci --omit=dev`.
   - There is no `USER`, so the app runs as root. In addition, `CMD npm start` in text form may not pass on stop signals.
3. Remove the package, or move to a smaller base image that does not include it.

</details>

## Summary

- Use trusted images with clear versions, and update them regularly.
- Scan, then fix the serious problems that have a solution.
- Run as a normal user, and never store secrets in an image.
- Limit the running container, one option at a time.

**Next:** [Practice project](05-practice-project.md)
