# 6. Practice Project: a Pipeline that Blocks Bad Code

**Goal:** a complete pipeline for `notes-app` that tests, scans and publishes every good change, and stops every bad one.

```text
              ┌──► test ─────┐
change ───────┤              ├──► image ──► publish ──► deploy (staging)
              └──► security ─┘    build      only on main
                                  try it
                                  scan
```

This joins the pieces from the earlier notes of Unit 5 into one file.

## Step 1: Check the project

The public repository `notes-app` should contain:

```text
notes-app/
├── .github/
│   ├── dependabot.yml
│   └── workflows/ci.yml
├── test/app.test.js  test/store.test.js
├── app.js  server.js  store.js
├── Dockerfile  .dockerignore
├── compose.yaml  nginx.conf
└── .env.example  .gitignore
```

```bash
cd ~/notes-app
git switch main && git pull
npm ci
npm test
git switch -c final-pipeline
```

## Step 2: The complete workflow

`.github/workflows/ci.yml`:

```yaml
name: CI/CD

on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1"

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:18-alpine
        env:
          POSTGRES_USER: notes
          POSTGRES_PASSWORD: test-only
          POSTGRES_DB: notes
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -h 127.0.0.1 -U notes -d notes"
          --health-interval 3s
          --health-timeout 3s
          --health-retries 20
    env:
      PGHOST: localhost
      PGUSER: notes
      PGPASSWORD: test-only
      PGDATABASE: notes
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 26
          cache: npm
      - run: npm ci
      - run: npm test

  security:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
      - name: Look for secrets
        run: |
          docker run --rm -v "$PWD:/repo:ro" \
            ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --redact
      - name: Look for weak packages
        run: npm audit --omit=dev --audit-level=high

  image:
    needs: [test, security]
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Choose the image name
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"

      - name: Build
        run: docker build --pull -t "$IMAGE:$GITHUB_SHA" .

      - name: Start the app and test it
        env:
          APP_VERSION: ci
          DB_PASSWORD: test-only
        run: |
          docker tag "$IMAGE:$GITHUB_SHA" notes-app:ci
          docker compose up -d --no-build --wait --wait-timeout 90
          curl -fsS http://localhost:8080/ready
          curl -fsS -X POST http://localhost:8080/notes \
            -H "Content-Type: application/json" -d '{"text":"from the pipeline"}'

      - name: Show logs after a failure
        if: failure()
        env:
          APP_VERSION: ci
          DB_PASSWORD: test-only
        run: docker compose logs

      - name: Scan the image
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:0.77.0 image \
            --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
            --scanners vuln "$IMAGE:$GITHUB_SHA"

      - name: Publish
        if: github.event_name == 'push'
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
          docker push "$IMAGE:$GITHUB_SHA"
          docker tag "$IMAGE:$GITHUB_SHA" "$IMAGE:latest"
          docker push "$IMAGE:latest"
          echo "Published \`$IMAGE:$GITHUB_SHA\`" >> "$GITHUB_STEP_SUMMARY"

  deploy:
    needs: image
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment: staging
    permissions:
      contents: read
      packages: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Get the published image
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          image="ghcr.io/${GITHUB_REPOSITORY,,}:$GITHUB_SHA"
          echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
          docker pull "$image"
          docker tag "$image" notes-app:staging

      - name: Start and check
        run: |
          printf 'APP_VERSION=staging\nDB_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
          docker compose up -d --no-build --wait --wait-timeout 90
          curl -fsS http://localhost:8080/ready
          echo "Deployed $GITHUB_SHA to staging" >> "$GITHUB_STEP_SUMMARY"
```

The long commit SHAs were current in December 2026. Dependabot keeps them up to date.

## Step 3: Merge the good version

```bash
git add .
git commit -m "Complete the pipeline"
git push -u origin final-pipeline
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
```

Then add `security` to the required checks in the ruleset, next to `test` and `image`.

Check the result on the laptop. This works without a login when the package is public:

```bash
git switch main && git pull
docker pull "ghcr.io/<username>/notes-app:$(git rev-parse HEAD)"
```

> **Newer Mac?** GitHub's standard Ubuntu runners build for `amd64`. Add `--platform linux/amd64` to the command. AWS servers of type `t3` use `amd64` too.

## Step 4: Attack the pipeline

A pipeline is finished only when it has stopped something. Make one bad change per branch, open a pull request, and write down which job stops it.

Start each case from a clean `main`:

```bash
git switch main && git switch -c case-1
```

**Case 1: a bug**

```bash
sed -i.bak 's/!text.trim()/false/' app.js && rm app.js.bak
```

**Case 2: a file missing from the image**

```bash
sed -i.bak 's/COPY app.js server.js store.js/COPY app.js server.js/' Dockerfile && rm Dockerfile.bak
```

**Case 3: a weak package**

```bash
npm install --ignore-scripts lodash@4.17.15
```

**Case 4: an outdated base image**

```bash
sed -i.bak 's/node:26-alpine/node:18-alpine/' Dockerfile && rm Dockerfile.bak
```

**Case 5: a wrong SQL command**

```bash
sed -i.bak 's/INSERT INTO notes (text)/INSERT INTO notes (txt)/' store.js && rm store.js.bak
```

For each case:

```bash
git add . && git commit -m "Case" && git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr close --delete-branch
```

<details>
<summary>Results</summary>

| Case | Stopped by | Reason |
| --- | --- | --- |
| 1 | `test` | The test for an empty note expects `400` |
| 2 | `image`, when the app starts | `Cannot find module '/app/store.js'`; the unit tests cannot see this |
| 3 | `security` | `npm audit` finds a `high` problem in `lodash` |
| 4 | `image`, in the scan | Node.js 18 and its Alpine version no longer get updates |
| 5 | `test`, in the database test | The memory store would never notice wrong SQL |

Case 5 shows why the test with a real PostgreSQL is worth the extra seconds.

</details>

## Step 5: Practise a rollback

Something bad passed all checks. The fastest safe way back is to undo the commit through the same pipeline:

```bash
git switch main && git pull
git log --oneline -5
git switch -c rollback
git revert --no-edit <commit>
git push -u origin rollback
gh pr create --fill
```

After the merge, the pipeline publishes and deploys the earlier code again. Everything is recorded in Git.

## Step 6: Measure it

Open a few runs in the *Actions* tab and note:

- How long does the whole pipeline take?
- Which step is the slowest?
- How long until a mistake is reported in a pull request?

Under ten minutes is a good goal. When a pipeline is slow, people start looking for ways around it.

## Extra challenges

1. Add a status badge to `README.md`.
2. Add an ESLint job that checks the code style.
3. Require an approval before `deploy`, using the `staging` environment.
4. Publish `v1.0.0` images when a Git tag such as `v1.0.0` is pushed.

<details>
<summary>Hints for 1 and 4</summary>

1. The badge:

```markdown
![CI/CD](https://github.com/<username>/notes-app/actions/workflows/ci.yml/badge.svg)
```

4. Add `tags: ["v*"]` under `push`, and in the *Publish* step push one more tag when `$GITHUB_REF_TYPE` is `tag`:

```bash
if [[ "$GITHUB_REF_TYPE" == "tag" ]]; then
  docker tag "$IMAGE:$GITHUB_SHA" "$IMAGE:$GITHUB_REF_NAME"
  docker push "$IMAGE:$GITHUB_REF_NAME"
fi
```

</details>

## Checklist

- [ ] All jobs are green on `main`
- [ ] A pull request with a failed check cannot be merged
- [ ] All five bad changes were stopped
- [ ] The published image has the commit as its tag
- [ ] No secret is written in any file
- [ ] Every workflow has a `permissions` section
- [ ] A rollback was done once

The published image is used in Unit 6, where it runs on a real server on the internet.
