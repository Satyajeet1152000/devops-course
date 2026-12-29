# 1. A Dockerfile and Docker Compose Setup

The final project brings all units together. A team of two or three takes a **different app** than `notes-app` through the whole way, from a laptop to the cloud.

| Note | Part of the project | Units |
| --- | --- | --- |
| **1** | Planning, Dockerfile and Docker Compose | 3, 4 |
| [2](02-github-actions-pipeline.md) | GitHub Actions pipeline | 5 |
| [3](03-aws-servers-with-terraform.md) | AWS servers with Terraform | 6, 7, 8 |
| [4](04-kubernetes-deployment.md) | Kubernetes deployment | 9, 10 |
| [5](05-monitoring-dashboard.md) | Monitoring dashboard | 11 |
| [6](06-readme-and-architecture-diagram.md) | README, final check and demo | all |

Parts 1 to 3 can start after Unit 8. Parts 4 and 5 follow after Units 10 and 11.

> The notes contain requirements, short templates and tests. The complete solutions are not included, because the project is about finding them. `notes-app` is the example to compare with. Copying is allowed, as long as everybody in the team can explain every line.

## Part 1: Plan the project

### Choose an app

The app itself should be **small**. The work is in everything around it.

| Requirement | Reason |
| --- | --- |
| Has a database | Without data, half of the problems are missing |
| At least three routes, one of them writes data | Something to test and to measure |
| `/health` and `/ready` | Needed by Compose, Kubernetes and the pipeline |
| Settings come from environment variables | The same image runs everywhere |
| Logs go to the screen, not into a file | Docker, CloudWatch and Kubernetes collect them |
| Stops cleanly on `SIGTERM` | Updates without failed requests |

Ideas:

| App | Routes | Special point |
| --- | --- | --- |
| **Short links** | `POST /links`, `GET /:code`, `GET /links/:code/stats` | Counts clicks |
| **Polls** | `POST /polls`, `POST /polls/:id/votes`, `GET /polls/:id` | Many writes at the same time |
| **Bookings** | `GET /rooms`, `POST /bookings`, `DELETE /bookings/:id` | No double bookings |
| **Expenses** | `POST /expenses`, `GET /expenses?month=`, `GET /summary` | Calculations in SQL |
| **An own app** from another course | – | Must meet the requirements above |

A frontend is possible, but not required.

### Share the work

Everybody should touch every part. A simple way: one person builds, another one reviews, and the roles change with every part.

| Part | Builds | Reviews |
| --- | --- | --- |
| App and Docker | A | B |
| Pipeline | B | C |
| Terraform | C | A |
| Kubernetes | A | C |
| Monitoring | B | A |
| README and demo | all | all |

### Set up the repository

```bash
gh repo create <team>/<app> --public --clone
cd <app>
gh repo edit --enable-squash-merge --delete-branch-on-merge
```

1. Add all team members under **Settings → Collaborators**.
2. Protect `main` with a ruleset: pull request required, one approval, checks must pass.
3. Create one issue for every part of the project.

```bash
gh issue create --title "Dockerfile and Compose" --body "See the checklist of part 1"
gh issue list
```

A good size for a pull request is one topic that can be reviewed in 15 minutes. `Closes #1` in the description closes the issue with the merge.

### Suggested folders

```text
<app>/
├── .github/workflows/
├── src/                   app code
├── test/
├── k8s/
├── infra/                 Terraform
├── monitoring/
├── docs/
├── Dockerfile
├── compose.yaml
├── .env.example           names of all settings, without real secrets
├── .gitignore  .dockerignore
└── README.md
```

## Part 2: The Dockerfile

### Requirements

- [ ] A small base image with a fixed main version, such as `node:26-alpine`
- [ ] Packages are installed **before** the code is copied
- [ ] Only needed files are in the image: no tests, no `.git`, no `.env`
- [ ] The app does not run as root
- [ ] `HEALTHCHECK` exists
- [ ] The version is part of the image (`APP_VERSION`)
- [ ] `CMD` uses the list form

### Template

```dockerfile
FROM node:26-alpine
WORKDIR /app

# 1. package files and npm ci
# 2. code
# 3. version, user, port
# 4. health check
# 5. start command
```

A build step, such as TypeScript or a frontend, needs a **multi-stage build** as in [Unit 4](../unit-04-docker-in-practice/03-making-images-smaller.md).

### Prove it

```bash
docker build --build-arg APP_VERSION=1.0.0 -t <app>:1.0.0 .

docker image ls <app>                                 # size
docker run --rm <app>:1.0.0 id -u                     # must not be 0
docker run --rm <app>:1.0.0 ls -a /app                # no .env, .git or test
docker image inspect <app>:1.0.0 --format '{{json .Config.Healthcheck.Test}}'
```

Change one line of code and build again. The `npm ci` step must show `CACHED`.

## Part 3: Docker Compose

### Requirements

- [ ] `docker compose up -d --build --wait` starts everything on a new computer
- [ ] Proxy, app and database are separate services
- [ ] Only the proxy has an open port
- [ ] The database is in an internal network
- [ ] The app waits until the database is healthy
- [ ] Data stays after `docker compose down`
- [ ] Passwords come from `.env`, and `.env.example` shows which ones are needed
- [ ] Every service has `restart` and a health check, where possible

### Prove it

`smoke-test.sh` is used several times in this project: with Compose, in the pipeline, on AWS and on Kubernetes. Adapt the marked lines to the app:

```bash
#!/usr/bin/env bash
# Tests a running app from outside. Usage: smoke-test.sh <url>
set -euo pipefail

url="${1:?Usage: smoke-test.sh <url>}"

step() { echo "- $1"; }
fail() { echo "FAILED: $1" >&2; exit 1; }

status() {
  curl -s -m 10 -o /dev/null -w "%{http_code}" "$@"
}

step "App is ready"
curl -fsS -m 10 --retry 10 --retry-delay 2 --retry-all-errors "$url/ready" > /dev/null \
  || fail "/ready does not answer"

# --- adapt from here -------------------------------------------------
step "Data can be saved and read"
text="smoke test $RANDOM"
created="$(status -X POST "$url/notes" -H "Content-Type: application/json" -d "{\"text\":\"$text\"}")"
[[ "$created" == "201" ]] || fail "saving returned $created instead of 201"
curl -fsS -m 10 "$url/notes" | grep -q "$text" || fail "the saved data was not found"

step "Wrong input is refused"
refused="$(status -X POST "$url/notes" -H "Content-Type: application/json" -d '{}')"
[[ "$refused" == "400" ]] || fail "wrong input returned $refused instead of 400"
# --- to here ---------------------------------------------------------

step "Unknown pages return 404"
[[ "$(status "$url/this-page-does-not-exist")" == "404" ]] || fail "no 404 for unknown pages"

echo "All tests passed: $url"
```

```bash
cp .env.example .env                # then set own values
docker compose up -d --build --wait
bash smoke-test.sh http://localhost:8080

docker compose down
docker compose up -d --wait         # the saved data must still be there
```

**The most important test:** another team member clones the repository on a different computer and follows only the README. Everything that has to be explained is missing in the README.

## Common mistakes

| Mistake | Better |
| --- | --- |
| The app grows and grows | Three routes are enough; freeze the features after the first days |
| Everybody waits for one person | Small pull requests, and clear interfaces such as `/ready` |
| *"It works on my laptop"* | Test on a second computer early |
| `.env` is in Git | Change the passwords, then remove the file |
| All work happens in the last days | Finish one part completely before the next one starts |

## Checklist for this part

- [ ] The app meets all requirements
- [ ] The repository has a protected `main`, issues and a ruleset
- [ ] `smoke-test.sh` passes with Docker Compose
- [ ] A second person started the project without help

**Next:** [A GitHub Actions pipeline](02-github-actions-pipeline.md)
