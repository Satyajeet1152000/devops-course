# 2. Build, Test and Deploy Stages

This note builds a real pipeline for `notes-app` from [Unit 4](../unit-04-docker-in-practice/05-practice-project.md), one stage at a time.

```text
pull request ──► test ──► image (build and check)
push to main ──► test ──► image (build, check, publish) ──► deploy
```

A change is tested **before** it is merged, and only code on `main` is published.

## Prepare the repository

Create an empty **public** GitHub repository called `notes-app`, then push the project:

```bash
cd ~/notes-app
git remote add origin git@github.com:<username>/notes-app.git
git push -u origin main
```

> Some protection features used later, such as branch rules, need a public repository on the free GitHub plan.

## Stage 1: Test

### Write tests

Node.js has a test tool built in, so nothing needs to be installed. In Unit 4, `createApp(store)` received its store from outside. A test can therefore use a simple store in memory, without a database.

`test/app.test.js`:

```js
import assert from "node:assert/strict";
import { once } from "node:events";
import { afterEach, beforeEach, test } from "node:test";
import { createApp } from "../app.js";

function memoryStore() {
  const notes = [];
  return {
    ping: async () => {},
    list: async () => notes,
    add: async (text) => {
      const note = { id: notes.length + 1, text };
      notes.push(note);
      return note;
    },
  };
}

let server, url, store;

beforeEach(async () => {
  store = memoryStore();
  server = createApp(store).listen(0);
  await once(server, "listening");
  url = `http://127.0.0.1:${server.address().port}`;
});

afterEach(() => server.close());

const post = (body) =>
  fetch(`${url}/notes`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });

test("health page answers", async () => {
  const response = await fetch(`${url}/health`);
  assert.equal(response.status, 200);
  assert.deepEqual(await response.json(), { status: "ok" });
});

test("a note can be added and read", async () => {
  const response = await post({ text: "  Buy milk  " });
  assert.equal(response.status, 201);

  const notes = await (await fetch(`${url}/notes`)).json();
  assert.deepEqual(notes, [{ id: 1, text: "Buy milk" }]);
});

test("an empty note is refused", async () => {
  assert.equal((await post({ text: "   " })).status, 400);
  assert.equal((await post({})).status, 400);
});

test("ready page reports a broken database", async () => {
  store.ping = async () => {
    throw new Error("no database");
  };
  const response = await fetch(`${url}/ready`);
  assert.equal(response.status, 503);
});
```

`listen(0)` lets the system choose a free port, so tests never fight over port 3000.

The tests above do not check the real SQL. A second file does that, but only when a database is available.

`test/store.test.js`:

```js
import assert from "node:assert/strict";
import { test } from "node:test";
import { createStore } from "../store.js";

const skip = process.env.PGHOST ? false : "PGHOST is not set";

test("notes are saved in PostgreSQL", { skip }, async () => {
  const store = createStore();
  try {
    await store.init();
    const note = await store.add("Robert'); DROP TABLE notes;--");
    const notes = await store.list();
    assert.ok(notes.some((n) => n.id === note.id && n.text === note.text));
  } finally {
    await store.close();
  }
});
```

The strange text is an SQL injection attempt. It must be saved as normal text.

```bash
npm pkg set scripts.test="node --test"
npm test
```

```text
✔ health page answers
✔ a note can be added and read
✔ an empty note is refused
✔ ready page reports a broken database
﹣ notes are saved in PostgreSQL # PGHOST is not set
ℹ pass 4
ℹ fail 0
ℹ skipped 1
```

### Run them in the pipeline

`.github/workflows/ci.yml`:

```yaml
name: CI/CD

on:
  pull_request:
  push:
    branches: [main]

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
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version: 26
          cache: npm

      - run: npm ci
      - run: npm test
```

| Part | Meaning |
| --- | --- |
| `concurrency` | A newer push to a pull request stops the older run |
| `timeout-minutes` | A stuck job ends after 10 minutes |
| `services` | Starts a real PostgreSQL next to the job |
| `cache: npm` | Keeps downloaded packages for the next run |
| `npm ci` | Installs the exact versions from the lock file |

Here the address is `localhost`, because the job runs directly on the runner and the port is published. `test-only` is not a secret; this database exists for a few seconds only.

```bash
git switch -c add-pipeline
git add .
git commit -m "Add tests and pipeline"
git push -u origin add-pipeline
gh pr create --fill
gh pr checks --watch
```

## Stage 2: Build the image

Add this job to `ci.yml`, at the same level as `test`:

```yaml
  image:
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v7

      - name: Choose the image name
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"

      - name: Build
        run: docker build -t "$IMAGE:$GITHUB_SHA" .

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

      - name: Publish
        if: github.event_name == 'push'
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          echo "$TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
          docker push "$IMAGE:$GITHUB_SHA"
          docker tag "$IMAGE:$GITHUB_SHA" "$IMAGE:latest"
          docker push "$IMAGE:latest"
```

**Test the package, not only the code.** Unit tests can pass while the image is broken, for example when `COPY` forgets a file. The pipeline therefore starts the real image with its database and proxy, and sends requests to it.

| Part | Meaning |
| --- | --- |
| `ghcr.io` | GitHub's own image registry |
| `${GITHUB_REPOSITORY,,}` | The repository name in lower case, which image names require |
| `$GITHUB_ENV` | A file for passing variables to later steps |
| `--wait` | Continue only when all services are healthy or running |
| `if: failure()` | Runs only when an earlier step failed |
| `if: github.event_name == 'push'` | Pull requests build the image but do not publish it |
| `secrets.GITHUB_TOKEN` | Created by GitHub for each run, and useless afterwards |

### Why the commit is the version

```text
ghcr.io/<username>/notes-app:3f2a91c...
                             └─ exactly this commit
```

With this tag, it is always clear which code is running, and going back means choosing an older tag. `latest` is only a comfortable extra. It should not be used for deployments, because it changes all the time.

**Build once, deploy the same image everywhere.** Building again for each environment could give a slightly different result from the one that was tested.

## Stage 3: Deploy

Real deployment to AWS comes in Unit 7. Until then, the runner acts as a small staging server. The steps are the same: get the published image, start it, check it.

```yaml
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
      - uses: actions/checkout@v7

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

`environment: staging` gives the deployment a name and a history on GitHub. An environment can also have its own secrets and can wait for an approval: *Settings → Environments → staging → Required reviewers*.

Text written to `$GITHUB_STEP_SUMMARY` appears on the summary page of the run.

Commit, push and merge the pull request. After the merge, all three jobs run on `main`:

```bash
git add .
git commit -m "Build, publish and deploy the image"
git push
gh pr merge --squash --delete-branch
gh run watch
```

The image is now listed under *Packages* in the GitHub profile. A new package may be private at first; this is changed in its *Package settings*.

## Block merging when a check fails

A red pipeline alone does not stop anyone from merging. A **ruleset** does:

1. Open *Settings → Rules → Rulesets → New branch ruleset*.
2. Name it `main`, set *Enforcement status* to **Active**, and choose the default branch as the target.
3. Turn on **Require a pull request before merging**.
4. Turn on **Require status checks to pass**, and add `test` and `image`.
5. Save.

Now test it with a real mistake:

```bash
git switch main && git pull
git switch -c break-it
sed -i.bak 's/status(201)/status(200)/' app.js && rm app.js.bak
git commit -am "Break the status code"
git push -u origin break-it
gh pr create --fill
gh pr checks --watch
```

The test `a note can be added and read` fails, `image` does not start, and the merge button is blocked. **This is the moment when CI/CD starts to protect the project.**

```bash
gh pr close break-it --delete-branch
git switch main
```

## Make it faster

| Idea | How |
| --- | --- |
| Cache packages | `cache: npm` |
| Run jobs at the same time | Use `needs` only when it is really needed |
| Put quick checks first | Unit tests before image builds |
| Skip useless runs | `paths-ignore: ["**.md"]` under the event |
| Stop old runs | `concurrency` |

Be careful with `paths-ignore` and required checks: a skipped workflow never reports a result, so the merge can wait forever.

**Test several versions** with a matrix:

```yaml
    strategy:
      matrix:
        node: [24, 26]
    steps:
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
```

The job then runs twice, once for each version. The names of the checks change to `test (24)` and `test (26)`, so the ruleset must be updated.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| `denied: permission_denied` when pushing the image | `packages: write` is missing | Add it to the job |
| `invalid reference format` | Capital letters in the image name | Use `${GITHUB_REPOSITORY,,}` |
| `npm ci` fails | The lock file does not match `package.json` | Run `npm install` and commit both files |
| Works locally, fails in CI | A file is not in Git, or differs only in capital letters | `git status`; Linux treats `App.js` and `app.js` as different |
| `connect ECONNREFUSED ::1:5432` or similar | The service port is not published | Check `ports` under `services` |

## Practice

1. Add a test for the 404 page: `/nothing` should return `404`.
2. Remove `store.js` from the `COPY` line of the Dockerfile and open a pull request. Which job fails, and why does `test` stay green?
3. How can the version from yesterday be started on a laptop?

<details>
<summary>Answers</summary>

1. The test:

```js
test("an unknown page returns 404", async () => {
  assert.equal((await fetch(`${url}/nothing`)).status, 404);
});
```

2. `image` fails with `Cannot find module '/app/store.js'`. The `test` job uses the files from Git, not the image. This is why the image is tested too.
3. Find the commit with `git log`, pull `ghcr.io/<username>/notes-app:<commit>`, tag it as `notes-app:old`, and run `APP_VERSION=old docker compose up -d --no-build`.

</details>

## Summary

- Test the code, then build the image, then test the image.
- Tag images with the commit, and deploy the same image that was tested.
- Pull requests are checked; only `main` is published.
- A ruleset turns a red check into a real barrier.

**Next:** [Keeping secrets safe](03-keeping-secrets-safe.md)
