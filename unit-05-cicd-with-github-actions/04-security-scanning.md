# 4. Security Scanning

Security scanning looks for known problems automatically, on every change. Doing security checks early and often is called **DevSecOps**.

A problem found in a pull request takes minutes to fix. The same problem found after an attack can take weeks.

## Four kinds of scans

| Scan | Looks for | Tool used here |
| --- | --- | --- |
| **Dependencies** | npm packages with known weaknesses | `npm audit`, Dependabot |
| **Secrets** | Passwords and keys in the code | Gitleaks, push protection |
| **Code** | Dangerous code, such as SQL injection | CodeQL |
| **Image** | Weaknesses in the operating system and libraries | Trivy |

```text
code ──► secrets scan ──► dependency scan ──► build ──► image scan ──► publish
```

## 1. Dependencies

Most code in an app comes from other people. `notes-app` has only two direct packages, but they bring many more:

```bash
cd ~/notes-app
npm ls --all | wc -l
npm audit
npm audit --audit-level=high
echo "exit code: $?"
```

`--audit-level=high` fails only for `high` and `critical` problems.

**See it fail.** Test with an old package in a separate folder:

```bash
mkdir -p ~/audit-demo && cd ~/audit-demo
npm init -y
npm install --ignore-scripts lodash@4.17.15
npm audit --audit-level=high
echo "exit code: $?"
```

The audit reports `lodash` and the exit code is `1`. The report also names the fixed version:

```bash
npm install --ignore-scripts lodash@latest
npm audit --audit-level=high
echo "exit code: $?"
```

> **⚠️ Be careful with `npm audit fix --force`.** It may install a new major version that breaks the app. Read what changes, and run the tests.

### Automatic updates with Dependabot

Dependabot opens a pull request when a new version is available. The pipeline tests it like any other change.

`.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    groups:
      small-updates:
        update-types: [minor, patch]

  - package-ecosystem: docker
    directory: /
    schedule:
      interval: weekly

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

`groups` puts small updates into one pull request instead of ten. Also turn on *Dependabot alerts* and *security updates* in the security part of the repository settings.

This is where good tests pay off: when the pipeline is green, an update can be merged with confidence.

## 2. Secrets

Gitleaks searches the whole Git history for text that looks like a secret:

```bash
cd ~/notes-app
docker run --rm -v "$PWD:/repo:ro" \
  ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --redact
```

`no leaks found` is the good result. `--redact` hides the found values, because a report must not leak the secret again.

A finding can be a false alarm, such as an example key in the documentation. Check it before ignoring it.

## 3. Code

**CodeQL** reads the code and follows how data moves through it. It finds problems such as this one:

```js
// WRONG: text from the visitor becomes part of the SQL command
pool.query("SELECT * FROM notes WHERE text = '" + req.query.q + "'");

// RIGHT: the text is sent separately
pool.query("SELECT * FROM notes WHERE text = $1", [req.query.q]);
```

It is free for public repositories and needs no workflow file. Open the security settings of the repository, find *Code scanning*, and choose the **Default** setup for CodeQL. The results appear in the *Security* tab and in pull requests.

It can check the workflow files too, for example for the script injection shown in [Keeping secrets safe](03-keeping-secrets-safe.md).

## 4. Image

Trivy was used by hand in [Unit 4](../unit-04-docker-in-practice/04-basic-image-security.md). Now the pipeline runs it. Add this step to the `image` job in `ci.yml`, **after** the test of the app and **before** *Publish*:

```yaml
      - name: Scan the image
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:0.77.0 image \
            --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
            --scanners vuln "$IMAGE:$GITHUB_SHA"
```

| Option | Meaning |
| --- | --- |
| `--severity HIGH,CRITICAL` | Report only serious problems |
| `--ignore-unfixed` | Skip problems that have no fix yet |
| `--exit-code 1` | Fail the step when something is found |

Without `--exit-code 1`, Trivy prints the problems and the pipeline stays green.

## Add the other scans to the pipeline

Add this job to `ci.yml`:

```yaml
  security:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Look for secrets
        run: |
          docker run --rm -v "$PWD:/repo:ro" \
            ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --redact

      - name: Look for weak packages
        run: npm audit --omit=dev --audit-level=high
```

`fetch-depth: 0` downloads the whole history. By default, only the newest commit is there, and older secrets would be missed.

Then let the image wait for it, and add `security` to the required checks in the ruleset:

```yaml
  image:
    needs: [test, security]
```

### Scan on a schedule as well

New weaknesses are found every day, also in code that did not change. Add a weekly run to the events of `ci.yml`:

```yaml
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1"
```

The conditions `if: github.event_name == 'push'` make sure that the weekly run scans but does not publish.

## Protect the pipeline itself

An action is code from someone else that runs with access to the project. In March 2026, attackers moved nearly all version tags of `aquasecurity/trivy-action` to harmful code that stole credentials. Pipelines that used those tags ran it without any change on their side.

| Reference | Risk |
| --- | --- |
| `some/action@main` | Changes with every commit |
| `some/action@v2` | The tag can be moved |
| `some/action@<full commit SHA>` | Always the same code |

A pinned action looks like this:

```yaml
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
```

Dependabot understands this form and updates the SHA and the comment together.

GitHub also offers a **lockfile for workflows**, which works like `package-lock.json`. It records the exact commit of every action, including actions used by other actions:

```bash
gh extension install github/gh-actions-lock
gh actions-lock
git diff
```

The command may also change version numbers in the workflow files, so look at the difference before the commit.

Three habits reduce the risk further:

- Use few actions. A short shell command is often enough, which is why the notes run Docker commands directly.
- Prefer actions from GitHub itself or from well-known publishers.
- Keep `permissions` small, so that a harmful action can do less.

## What to do with findings

A scan with 200 ignored warnings helps nobody. Agree on simple rules:

| Finding | Action |
| --- | --- |
| A real secret | Change it at once |
| `CRITICAL` or `HIGH` with a fix | Blocks the merge; update now |
| `CRITICAL` or `HIGH` without a fix | Write it down and check weekly |
| `MEDIUM` and `LOW` | Solve with normal updates |
| False alarm | Ignore this one finding, with a reason |

Trivy reads exceptions from a file. `.trivyignore`:

```text
# Not used by the app. Check again before 2027-03-01.
CVE-2026-00000
```

Trivy runs in a container, so the file must be shared with it: add `-v "$PWD/.trivyignore:/.trivyignore:ro"` and `--ignorefile /.trivyignore`.

## Practice

1. Which of the four scans finds each problem?
   - an old OpenSSL version in the base image
   - an AWS key in a commit from last year
   - a weak version of `express`
   - user input joined into an SQL command
2. The image scan fails with a problem in Alpine's `libssl3`, and a fix exists. What is the usual solution?
3. Why is it a bad idea to add `|| true` to the scan step to "unblock the team"?

<details>
<summary>Answers</summary>

1. Image, secrets, dependencies (the image scan often finds it too), code.
2. Build again with a newer base image, using `docker build --pull`. If the base image is not updated yet, add `RUN apk upgrade --no-cache` for the time being.
3. All later problems pass without being noticed. An exception for one finding, with a reason and a date, is better.

</details>

## Summary

- Scan dependencies, secrets, code and images.
- A scan protects only when it can fail the pipeline.
- Run scans on a schedule too, because new weaknesses appear daily.
- Pin actions and images, and use few of them.

**Next:** [Jenkins (short demo)](05-jenkins-short-demo.md)
