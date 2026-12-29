# 1. What CI/CD Is

CI/CD is the automatic path from a code change to a running app.

```text
git push → build → test → release → deploy
           └──── CI ────┘ └────── CD ─────┘
```

| Term | Meaning |
| --- | --- |
| **CI**, Continuous Integration | Changes are merged often, and each one is built and tested automatically |
| **CD**, Continuous Delivery | Every tested change is ready to release; a person presses the button |
| **CD**, Continuous Deployment | Every tested change goes live automatically |

The steps together are called a **pipeline**.

## Why it is needed

Without a pipeline, quality depends on memory: *"Did someone run the tests before merging?"*

| Problem | How a pipeline helps |
| --- | --- |
| Tests are forgotten | They run on every change |
| "It works on my machine" | A clean machine builds the app every time |
| Problems are found late | The answer comes minutes after the push |
| Deployment is stressful | The same steps run every time |
| Nobody knows what is live | Every release belongs to one commit |

Small changes matter too. When 10 lines break something, the cause is easy to find. When 3,000 lines break something, it is not.

## GitHub Actions

GitHub Actions is the pipeline tool built into GitHub. Pipelines are YAML files in `.github/workflows/`.

| Word | Meaning |
| --- | --- |
| **Workflow** | One pipeline file |
| **Event** | What starts it, such as a push or a pull request |
| **Job** | A group of steps on one machine |
| **Step** | One command, or one ready-made action |
| **Runner** | The machine that does the work |
| **Action** | A reusable step, such as `actions/checkout` |

Standard runners are free for public repositories. Private repositories get a monthly amount for free.

Other tools do the same job, such as GitLab CI, CircleCI and Jenkins. The words differ, but the ideas are the same.

## Example: the first workflow

```bash
mkdir -p ~/first-pipeline/.github/workflows && cd ~/first-pipeline
git init -b main
```

`.github/workflows/hello.yml`:

```yaml
name: Hello

on:
  push:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@v7

      - name: Show where this runs
        run: |
          echo "Branch: $GITHUB_REF_NAME"
          echo "Commit: $GITHUB_SHA"
          uname -a
          ls -la
```

| Line | Meaning |
| --- | --- |
| `on: push` | Run at every push |
| `workflow_dispatch` | Adds a button to start it by hand |
| `permissions` | The workflow may only read the code |
| `runs-on` | Use a fresh Ubuntu machine |
| `uses` | Run a ready-made action |
| `run` | Run shell commands |

The runner starts **empty**. Without `actions/checkout`, the code is not there.

Create an empty repository on GitHub named `first-pipeline`, then push:

```bash
git add .
git commit -m "Add first workflow"
git remote add origin git@github.com:<username>/first-pipeline.git
git push -u origin main
```

Open the **Actions** tab on GitHub and click the run to see the output of each step. With the GitHub CLI, the same works in the terminal:

```bash
gh run list
gh run watch
gh run view --log
```

## Example: a pipeline that says no

A pipeline is useful only if it can fail. Every command returns an exit code, and any code other than `0` stops the job. This is the same rule as in [Bash](../unit-01-devops-and-linux/06-bash-basics.md).

Add a small check, `check.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

if grep -rn "TODO" --include="*.txt" .; then
  echo "Unfinished work found"
  exit 1
fi
echo "All good"
```

Add this step at the end of `hello.yml`, at the same level as the other steps:

```yaml
      - name: Look for unfinished work
        run: bash check.sh
```

```bash
echo "TODO: write this text" > page.txt
git add . && git commit -m "Add page" && git push
```

The run turns red, and the log shows the file and line. Fix it and push again:

```bash
echo "Welcome" > page.txt
git commit -am "Finish page" && git push
```

Now it is green. The habit to build is: **open the failed step, read the last lines, fix, push again.**

## How jobs and steps work together

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "testing"

  lint:
    runs-on: ubuntu-latest
    steps:
      - run: echo "checking style"

  deploy:
    needs: [test, lint]
    runs-on: ubuntu-latest
    steps:
      - run: echo "deploying"
```

```text
test ──┐
       ├──► deploy
lint ──┘
```

- **Steps** run one after another on the same machine and share files.
- **Jobs** run at the same time on different machines and share nothing.
- `needs` makes a job wait. If `test` fails, `deploy` does not run.

## Common events

| Event | Starts when |
| --- | --- |
| `push` | Commits are pushed |
| `pull_request` | A pull request is opened or updated |
| `workflow_dispatch` | Someone presses the button |
| `schedule` | At a set time, with a cron line |
| `release` | A release is published |

They can be limited:

```yaml
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 3 * * 1"      # Mondays at 03:00 UTC
```

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| No workflow appears | Wrong folder | It must be `.github/workflows/`, with an "s" |
| `Invalid workflow file` | Wrong spaces in the YAML | Check the line in the message |
| `No such file or directory` | `checkout` is missing | Add `actions/checkout` as the first step |
| `Permission denied` for a script | The file is not executable | Use `bash check.sh`, or `git update-index --chmod=+x check.sh` |

## Practice

1. Change the workflow so that it runs only for pull requests and by hand.
2. Add a second job that waits for `hello` and prints `Done`.
3. A step runs `npm test || true`. What is wrong with this?
4. A company tests every change automatically, but a manager approves each release. What is this called?

<details>
<summary>Answers</summary>

1. Replace `push:` with `pull_request:` and keep `workflow_dispatch:`.
2. Add this job:

```yaml
  finish:
    needs: hello
    runs-on: ubuntu-latest
    steps:
      - run: echo "Done"
```

3. `|| true` always gives exit code 0, so failed tests look green. The pipeline no longer protects anything.
4. Continuous Delivery.

</details>

## Summary

- CI builds and tests every change; CD brings it to users.
- A workflow has jobs, and jobs have steps.
- Every job starts on a fresh machine.
- Exit codes decide between green and red.

**Next:** [Build, test and deploy stages](02-build-test-and-deploy-stages.md)
