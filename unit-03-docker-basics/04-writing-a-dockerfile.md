# 4. Writing a Dockerfile

A **Dockerfile** is a text file with the steps for building an image. It is saved in Git next to the code, so everyone builds the same image.

```text
Dockerfile ──docker build──► image ──docker run──► container
```

## Example 1: put `hello-app` in a container

This uses `package.json` and `server.js` from the [Unit 1 project](../unit-01-devops-and-linux/08-practice-project.md). If the app still runs as a service, stop it first, because it uses the same port:

```bash
sudo systemctl disable --now hello-app
```

**1. Create the file**

```bash
cd ~/hello-app
nano Dockerfile
```

`Dockerfile`:

```dockerfile
FROM node:26-alpine
WORKDIR /app
COPY package.json server.js ./
ENV PORT=3000
EXPOSE 3000
CMD ["node", "server.js"]
```

| Line | Meaning |
| --- | --- |
| `FROM` | Start from an image that already has Node.js |
| `WORKDIR` | Create this folder and work in it |
| `COPY` | Copy files from the project into the image. `package.json` is needed too, because it turns on `import` |
| `ENV` | Set a default environment variable |
| `EXPOSE` | A note that says which port the app uses. It does **not** open the port |
| `CMD` | The command that runs when a container starts |

**2. Build the image**

```bash
docker build -t hello-app:1.0 .
docker image ls hello-app
```

`-t` gives the name and the tag. The final `.` is the **build context**: the folder whose files can be copied into the image.

**3. Run it**

```bash
docker run -d --name hello -p 3000:3000 hello-app:1.0
curl http://localhost:3000
curl http://localhost:3000/health
```

```text
Hello from the DevOps app
{"status":"ok"}
```

The setup script from Unit 1 had about 75 lines. It installed Node.js, created a user, copied files and wrote a service file. Six lines now do most of that, and they work on any machine with Docker.

The health check from Unit 2 works without a change:

```bash
python3 ~/healthcheck/healthcheck.py --config ~/healthcheck/sites.json
```

**4. Change the code**

Edit `server.js` so that it says `Hello from version 2`, then call the app again:

```bash
curl http://localhost:3000
```

The old text is still there. The image is a finished package, so new code needs a new build and a new container:

```bash
docker build -t hello-app:2.0 .
docker rm -f hello
docker run -d --name hello -p 3000:3000 hello-app:2.0
curl http://localhost:3000
```

Is version 2 broken? Going back takes seconds, because the old image still exists:

```bash
docker rm -f hello
docker run -d --name hello -p 3000:3000 hello-app:1.0
```

That is a **rollback**, and it is a good reason to give every version its own tag.

```bash
docker rm -f hello
```

## Example 2: an app with npm packages

Most apps have dependencies. Create one that uses Express:

```bash
mkdir -p ~/shop-api && cd ~/shop-api
npm init -y
npm pkg set type=module
npm install express
```

`npm pkg set type=module` turns on `import` and `export` for this project.

> **No Node.js on the machine?** Run npm in a container:
>
> ```bash
> docker run --rm -it -u "$(id -u):$(id -g)" -e HOME=/tmp \
>   -v "$PWD:/app" -w /app node:26-alpine \
>   sh -c "npm init -y && npm pkg set type=module && npm install express"
> ```

`index.js`:

```js
import express from "express";

const app = express();
const port = process.env.PORT || 3000;

app.get("/health", (req, res) => res.json({ status: "ok" }));
app.get("/products", (req, res) => res.json([{ id: 1, name: "Book" }]));

app.listen(port, () => console.log(`shop-api on port ${port}`));
```

### First, the slow way

`Dockerfile`:

```dockerfile
FROM node:26-alpine
WORKDIR /app
COPY . .
RUN npm ci
CMD ["node", "index.js"]
```

`RUN` runs a command **while building**. `CMD` runs **when the container starts**.

```bash
docker build -t shop-api:slow .
```

Change one word in `index.js` and build again. `npm ci` runs again, although no package changed.

### Why: the build cache

Docker saves the result of every step. A step is reused when nothing before it has changed. After the first changed step, **everything below runs again**.

```text
COPY . .     ← index.js changed, so this step runs again
RUN npm ci   ← and so does everything after it
```

### Now the fast way

Put what rarely changes at the top, and what often changes at the bottom:

```dockerfile
FROM node:26-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY . .

EXPOSE 3000
CMD ["node", "index.js"]
```

```bash
docker build -t shop-api:1.0 .
```

Change `index.js` once more and build again. The output shows `CACHED` next to the npm step:

```text
 => CACHED [4/5] RUN npm ci --omit=dev
 => [5/5] COPY . .
```

In a big project, this can save minutes on every build.

- `npm ci` installs exactly the versions in `package-lock.json`. `npm install` may change them.
- `--omit=dev` skips tools that are needed only for development.

## Keep files out: `.dockerignore`

`COPY . .` copies everything, including `node_modules`, `.git` and secret files. Create `.dockerignore`:

```text
node_modules
.git
.env
*.log
Dockerfile
.dockerignore
```

There are three reasons for this:

- **Safety:** `.env` stays out of the image.
- **Correctness:** `node_modules` from a Mac or Windows machine may not work on Linux.
- **Speed:** there is less to copy.

Check what is really in the image:

```bash
docker build -t shop-api:1.1 .
docker run --rm shop-api:1.1 ls -la
```

`.env` and `.git` should not be there. `node_modules` is there, because `npm ci` created it inside the image.

## `CMD` form matters

| Form | Example | Result |
| --- | --- | --- |
| **List form**, preferred | `CMD ["node", "index.js"]` | Node.js is the main process and receives stop signals |
| Text form | `CMD node index.js` | A shell starts the command, and signals may not reach Node.js |

`CMD` can be replaced when running:

```bash
docker run --rm shop-api:1.1 node --version
```

`ENTRYPOINT` is similar, but it is kept, and the words typed after the image name are added to it. It suits images that act like a command-line tool. For web apps, `CMD` is enough.

## All the instructions needed for now

| Instruction | Runs | Use |
| --- | --- | --- |
| `FROM` | Build | Base image |
| `WORKDIR` | Build | Working folder |
| `COPY` | Build | Add files |
| `RUN` | Build | Install or prepare something |
| `ENV` | Build and run | Default settings |
| `USER` | Build and run | Run as a normal user, not root |
| `EXPOSE` | – | Note about the port |
| `HEALTHCHECK` | Run | Test that the app works |
| `CMD` | Run | Start command |

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `COPY failed` or `"/package.json": not found` | The file is not in the build context, or `.dockerignore` excludes it | Run the build in the project folder |
| `Cannot find package 'express'` | Packages were not installed, or `COPY` replaced them | Check `RUN npm ci` and `.dockerignore` |
| `npm ci can only install with an existing package-lock.json` | The lock file is missing | Run `npm install` once, and save the lock file in Git |
| `Cannot use import statement outside a module` | `"type": "module"` is missing, or `package.json` was not copied | Check `package.json` and the `COPY` line |
| New code does not appear | The old image or container is still used | Build again, remove the container, run again |
| `exec format error` | The image was built for another processor type | See below |

**Processor types:** newer Macs use `arm64`, while many servers use `amd64`. An image built on one may not start on the other. Choose the type when building:

```bash
docker build --platform linux/amd64 -t shop-api:1.1-amd64 .
```

## Practice

1. Change `ENV PORT` in the `hello-app` Dockerfile to 5000. Which other part of the `docker run` command must change?
2. Create an image for a simple `index.html` page, using `nginx:alpine`.
3. Create a file called `.env` in `shop-api`, remove `.dockerignore`, build the image, and look for the file inside. Then fix it.
4. Which step runs again when only `README.md` changes in the fast Dockerfile?

<details>
<summary>Answers</summary>

1. The right side of `-p`, for example `-p 3000:5000`.
2. The Dockerfile:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

3. `docker run --rm <image> cat .env` shows the secret to anyone who has the image. Restore `.dockerignore` and build again. A secret that was already shared must also be changed.
4. `COPY . .`, unless `README.md` is in `.dockerignore`. The npm step stays cached.

</details>

## Summary

- A Dockerfile describes the image, step by step.
- Copy `package.json` and install packages **before** copying the code.
- Always add `.dockerignore`.
- Give each version its own tag, so that going back is easy.

**Next:** [Ports, Volumes and Logs](05-ports-volumes-and-logs.md)
