# 2. A GitHub Actions Pipeline

The pipeline decides whether a change is good enough. It should be ready **early**, because it protects all later parts of the project.

```text
pull request ──► test ────┐
             ──► checks ──┼──► image: build, start, smoke test, scan ──► merge allowed
                          │
main ─────────────────────┴──► the same ──► publish ──► deploy ──► smoke test
```

## Requirements

| Job | Must do | Runs for |
| --- | --- | --- |
| `test` | Unit tests, and a test with a real database | Pull request, `main` |
| `security` | Look for secrets and weak packages | Pull request, `main` |
| `image` | Build, start with Compose, `smoke-test.sh`, scan | Pull request, `main` |
| `publish` | Push the image with the **commit** as its tag | Only `main` |
| `deploy` | Deploy to AWS with OIDC, then `smoke-test.sh` | Only `main`, after [part 3](03-aws-servers-with-terraform.md) |

And in general:

- [ ] `permissions: contents: read` at the top, and more only where needed
- [ ] No AWS key in GitHub
- [ ] Actions from other people are fixed to a commit SHA
- [ ] No `${{ }}` with text from outside inside `run`
- [ ] Every job has `timeout-minutes`
- [ ] Dependabot is active
- [ ] The whole run takes less than ten minutes

## Template

The [Unit 5 project](../unit-05-cicd-with-github-actions/06-practice-project.md) contains a complete example. This shorter frame shows the structure:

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
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 26
          cache: npm
      - run: npm ci
      - run: npm test

  image:
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Create settings for the test
        run: |
          sed "s/^\(DB_PASSWORD=\).*/\1$(openssl rand -hex 16)/" .env.example > .env
      - name: Start everything
        run: docker compose up -d --build --wait --wait-timeout 120
      - name: Test from outside
        run: bash smoke-test.sh http://localhost:8080
      - name: Show logs after a failure
        if: failure()
        run: docker compose logs --tail 50
```

What is still missing: the database for the tests, the security job, the scan, publishing and the deployment.

## Good tests are few, but useful

| Test | Finds |
| --- | --- |
| Unit test of the rules, such as *no double booking* | Mistakes in the logic |
| Test against a real PostgreSQL | Wrong SQL |
| Smoke test against the running image | Missing files, wrong settings |

Five to ten good tests are enough here. Each one should be able to fail: change the code on purpose and look whether the test notices it.

## Prove it

A pipeline has to stop bad changes. Open one pull request for each case, and save the links for the demo:

| Case | Must be stopped by |
| --- | --- |
| 1. A mistake in the logic | `test` |
| 2. A wrong SQL command | `test`, with the real database |
| 3. A file is missing in the `COPY` line | `image` |
| 4. An old base image with known problems | the scan in `image` |
| 5. A fake secret in a commit | `security` |

```bash
gh pr list --state all --limit 20
gh run list --limit 10
```

> For case 5, use an invented value and never a real one. The pull request stays visible in a public repository.

Close these pull requests **without** merging.

## When the pipeline is red

1. `gh run view --log-failed` shows only the failed step.
2. Can the same command be run on the laptop? This is much faster than testing in the pipeline.
3. Works on the laptop but not in the pipeline? Usual reasons: a file is not in Git, a different Node version, or a missing setting.
4. A test fails only sometimes? Do not just press *re-run*. It usually depends on time or order, and it will fail again in the demo.

## Working as a team

- A red `main` has priority over everything else.
- The author merges after the approval, and not the reviewer.
- Reviews ask questions: *"What happens if the database is away here?"*

## Checklist for this part

- [ ] All five bad changes were stopped
- [ ] `main` cannot be changed without a pull request
- [ ] The published image has the commit as its tag
- [ ] A failed run shows useful logs
- [ ] No job has more rights than it needs

**Next:** [AWS servers with Terraform](03-aws-servers-with-terraform.md)
