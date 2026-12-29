# 3. Making Images Smaller

A small image downloads faster, costs less to store, and contains fewer programs that can have security problems.

This matters with every deployment. If ten servers each download a new version, a 400 MB image moves 4 GB of data, and an 80 MB image moves 0.8 GB.

## Measure first

```bash
docker image ls
docker image history notes-app:2.0
```

`docker image history` shows the size of every step, so the biggest one is easy to find. Always measure before and after a change.

## Step 1: choose a smaller base image

The same Node.js version comes in several sizes. These are the download sizes for `amd64` in December 2026:

| Image | Download | Contains |
| --- | --- | --- |
| `node:26` | about 447 MB | Debian Linux with many build tools |
| `node:26-slim` | about 87 MB | Debian Linux with only the basics |
| `node:26-alpine` | about 63 MB | Alpine, a very small Linux |

`docker image ls` shows larger numbers, because images are unpacked on the disk.

Compare them:

```bash
for tag in 26 26-slim 26-alpine; do docker pull -q "node:$tag"; done
docker image ls node
```

**Which one to choose?** Alpine works well for most Node.js apps. It uses another basic system library (`musl` instead of `glibc`), so a few npm packages with native code do not run on it. In that case, use `slim`.

## Step 2: do not copy what is not needed

- `.dockerignore` keeps `node_modules`, `.git` and other files out of the build.
- `npm ci --omit=dev` leaves out test and build tools.
- `COPY app.js server.js store.js ./` is stricter than `COPY . .`, because new files are not included by accident.

## Step 3: clean up in the same step

Every `RUN` creates a layer. A file deleted in a later step still exists in the earlier layer, so the image does not get smaller.

`Dockerfile.big`:

```dockerfile
FROM alpine:3.23
RUN dd if=/dev/zero of=/big.bin bs=1M count=50
RUN rm /big.bin
```

`Dockerfile.small`:

```dockerfile
FROM alpine:3.23
RUN dd if=/dev/zero of=/big.bin bs=1M count=50 && rm /big.bin
```

```bash
mkdir -p ~/layer-demo && cd ~/layer-demo
# create both files here, then:
docker build -q -t layers:big -f Dockerfile.big .
docker build -q -t layers:small -f Dockerfile.small .
docker image ls layers
```

The final files are the same, but `layers:big` is about 50 MB larger.

The same rule applies when installing packages:

```dockerfile
# Alpine: --no-cache keeps no package list
RUN apk add --no-cache curl

# Debian and Ubuntu: delete the list in the same step
RUN apt-get update \
  && apt-get install -y --no-install-recommends curl \
  && rm -rf /var/lib/apt/lists/*
```

## Step 4: multi-stage builds

Many projects need tools to **build** the app, but not to **run** it. React needs Node.js to build, but the result is plain HTML, CSS and JavaScript.

A multi-stage build uses one stage to build and a clean one to run:

```text
Stage 1 "build"                    Stage 2 (final image)
┌─────────────────────────┐        ┌──────────────────┐
│ Node.js, npm, compilers │        │ Nginx            │
│ source code             │ ─────► │ finished files   │
│ finished files          │  COPY  └──────────────────┘
└─────────────────────────┘
        thrown away                      delivered
```

### Example 1: a website

```bash
mkdir -p ~/web-build && cd ~/web-build
npm init -y
npm pkg set type=module
npm install --save-dev esbuild
npm pkg set scripts.build="esbuild src/main.js --bundle --minify --format=esm --outfile=dist/main.js && cp src/index.html dist/"
mkdir -p src
```

`src/index.html`:

```html
<!doctype html>
<title>Multi-stage demo</title>
<h1 id="title"></h1>
<script type="module" src="main.js"></script>
```

`src/main.js`:

```js
import { greeting } from "./greeting.js";

document.getElementById("title").textContent = greeting("Docker");
```

`src/greeting.js`:

```js
export const greeting = (name) => `Built with ${name}`;
```

`Dockerfile`:

```dockerfile
# Stage 1: build
FROM node:26-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY src ./src
RUN npm run build

# Stage 2: run
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

`COPY --from=build` takes only the finished files from the first stage.

```bash
printf 'node_modules\ndist\n' > .dockerignore
docker build -t web-build:multi .
docker build -t web-build:stage1 --target build .
docker image ls web-build

docker run -d --name web-build -p 8080:80 web-build:multi
curl http://localhost:8080
docker exec web-build which node || echo "Node.js is not in the final image"
docker rm -f web-build
```

`--target build` stops after the first stage, which is useful for comparing sizes and for finding build problems.

React, Vue and similar projects use exactly the same Dockerfile. Only the build command and the output folder change, usually `npm run build` and `dist`.

### Example 2: a Node.js API

An API needs Node.js to run, but it does not need build tools or test packages:

```dockerfile
FROM node:26-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:26-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY package.json app.js server.js store.js ./
USER node
CMD ["node", "server.js"]
```

Here the size changes only a little, because the base image is the same. The npm download cache stays behind in the first stage. For TypeScript, a build stage in between turns `.ts` files into `.js`.

The rule is to **use multi-stage when the build needs something that the running app does not.** For a simple API, one stage is fine too.

## Order of effect

| Change | Typical effect |
| --- | --- |
| Smaller base image | Very large |
| Multi-stage for frontends and compiled languages | Very large |
| Leaving out development packages | Medium |
| Cleaning up in the same step | Small to medium |
| `.dockerignore` | Depends on the folder, and always useful |

Some projects go further with **distroless** images, which contain no shell and no package manager. They are small and safer, but harder to debug, because `docker exec ... sh` does not work.

Do not save megabytes at any price. An image that is 5 MB smaller but breaks a package is not an improvement.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| `COPY --from=build ... not found` | The build writes to another folder | Check with `docker run --rm web-build:stage1 ls -R dist` |
| `Error loading shared library` on Alpine | A package needs `glibc` | Use the `slim` image |
| `Cannot find module` at run time | A needed package is in `devDependencies` | Move it to `dependencies` |
| The image is still large | A file was deleted in a later step | Join both commands in one `RUN` |

## Practice

1. Build `notes-app` once with `FROM node:26` and once with `node:26-alpine`, and compare the sizes.
2. Use `docker image history` to find the largest step of `notes-app:2.0` that is not from the base image.
3. Change the text in `src/greeting.js` and build again. Which steps are cached, and why?
4. An image contains `RUN git clone <repo>` followed by `RUN rm -rf .git`. What is wrong?

<details>
<summary>Answers</summary>

1. Use two tags: `docker build -t notes-app:full .` and `docker build -t notes-app:alpine .`, changing the first line in between.
2. Usually `RUN npm ci --omit=dev`.
3. Everything up to `RUN npm ci` is cached. `COPY src ./src` changed, so it and the build step run again.
4. The `.git` folder still exists in the earlier layer. Both commands belong in one `RUN`, or the clone belongs in an earlier stage.

</details>

Clean up:

```bash
docker image rm layers:big layers:small web-build:multi web-build:stage1
```

## Summary

- Measure with `docker image ls` and `docker image history`.
- The base image has the largest effect.
- Multi-stage builds leave tools behind and deliver only the result.
- Deleting a file in a later step does not make the image smaller.

**Next:** [Basic image security](04-basic-image-security.md)
