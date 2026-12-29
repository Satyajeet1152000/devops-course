# 6. A README with a Simple Architecture Diagram

The README is the first thing that others see: new team members, and also companies that look at a GitHub profile. It should be possible to understand the project in two minutes and to start it in ten.

## Part 1: The README

| Question of the reader | Section |
| --- | --- |
| What is this? | One or two sentences and a screenshot |
| How is it built? | Architecture diagram |
| How do I start it? | Commands that can be copied |
| How is it deployed? | Short description with links to folders |
| Why was it done this way? | Decisions |
| What does not work yet? | Known limits |

### Template

````markdown
# Links

![CI/CD](https://github.com/<team>/links/actions/workflows/ci.yml/badge.svg)

Turns long addresses into short ones and counts the clicks.

![Dashboard during a failure](docs/dashboard.png)

## Architecture

(diagram, see below)

## Start it locally

Needs Docker with Compose.

```bash
git clone https://github.com/<team>/links.git
cd links
cp .env.example .env
docker compose up -d --build --wait
bash smoke-test.sh http://localhost:8080
```

## Deployment

| Where | How | Folder |
| --- | --- | --- |
| AWS | Merge into `main` | `infra/`, `.github/workflows/` |
| Kubernetes | `kubectl apply -k k8s` | `k8s/` |

## Monitoring

Dashboard: http://localhost:3001. Alerts and what to do: [docs/runbook.md](docs/runbook.md)

## Decisions

- **RDS instead of a database container:** backups are automatic, and the server can be replaced.
- **Systems Manager instead of SSH:** no open port and no keys.

## Known limits

- No HTTPS, because the project has no domain.
- One server on AWS: a short interruption during updates.

## Team

@name-a, @name-b, @name-c
````

**Decisions** and **known limits** show understanding more than anything else. Every project has limits, and naming them is a strength.

## Part 2: The architecture diagram

GitHub draws diagrams from text with **Mermaid**. The text is in Git, so the diagram can be changed and reviewed like code. A block with the language `mermaid` is enough:

```mermaid
flowchart LR
    visitor([Visitor]) -->|port 80| proxy

    subgraph vpc[AWS VPC]
        subgraph public[Public subnet]
            proxy[Nginx] --> app[Links app]
        end
        subgraph private[Private subnets]
            db[(RDS PostgreSQL)]
        end
        app -->|port 5432| db
    end

    app -->|logs| cloudwatch[CloudWatch]
```

A second, small diagram for the way of a change:

```mermaid
flowchart LR
    dev([Pull request]) --> checks[Tests and scans]
    checks --> merge[Merge]
    merge --> registry[(ECR)]
    registry --> server[EC2]
```

| Good | Bad |
| --- | --- |
| 5 to 10 boxes | Every security group and every file |
| Arrows show who **starts** the connection | Lines without direction |
| Labels with port or purpose | Only logos |
| Shows what really exists | Shows what was planned |

Test the text at [mermaid.live](https://mermaid.live/) or in the preview of GitHub.

## Part 3: Final check

`check-project.sh` looks for the usual gaps. It is a help and does not replace the checklists:

```bash
#!/usr/bin/env bash
# Run it in the main folder of the project
set -uo pipefail

problems=0
ok()   { echo "ok      $1"; }
miss() { echo "MISSING $1"; problems=$((problems + 1)); }

need() {
  if [[ -e "$1" ]]; then ok "$1"; else miss "$1"; fi
}

contains() {
  if grep -rqE "$2" "$1" 2> /dev/null; then ok "$3"; else miss "$3"; fi
}

for path in Dockerfile .dockerignore compose.yaml .env.example .gitignore README.md \
            smoke-test.sh .github/workflows .github/dependabot.yml \
            infra k8s/kustomization.yaml monitoring docs/runbook.md; do
  need "$path"
done

contains Dockerfile '^USER ' "Dockerfile: the app does not run as root"
contains Dockerfile '^HEALTHCHECK ' "Dockerfile: health check"
contains .github/workflows '^permissions:' "Pipeline: limited permissions"
contains .github/workflows 'id-token: write' "Pipeline: AWS access with OIDC"
contains infra 'backend "s3"' "Terraform: state in S3"
contains infra 'default_tags' "Terraform: tags"
contains k8s 'readinessProbe' "Kubernetes: readiness check"
contains k8s 'secretKeyRef|secretRef' "Kubernetes: password from a Secret"
contains monitoring 'alert:' "Monitoring: alert rules"
contains README.md 'mermaid|architecture.*\.(png|svg)' "README: diagram"

# Files that must not be in Git
secret_files="$(git ls-files | grep -E '(^|/)\.env$|\.tfstate|\.tfplan$|\.pem$|(^|/)id_(rsa|ed25519)$' || true)"
if [[ -z "$secret_files" ]]; then
  ok "Git: no secret files"
else
  miss "Git: these files must not be here: $(echo "$secret_files" | tr '\n' ' ')"
fi

if grep -rqE '^kind: Secret' k8s 2> /dev/null; then
  miss "Kubernetes: a Secret is saved in Git"
fi

echo
if [[ "$problems" -eq 0 ]]; then
  echo "Everything was found"
else
  echo "$problems point(s) to look at"
  exit 1
fi
```

```bash
bash check-project.sh
docker run --rm -v "$PWD:/repo:ro" ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --redact
```

> **Is there a real secret in the Git history?** Deleting the file is not enough. Make the secret useless first by changing it, as shown in [Unit 5](../unit-05-cicd-with-github-actions/03-keeping-secrets-safe.md).

### The complete checklist

- [ ] A Dockerfile and Docker Compose setup
- [ ] A GitHub Actions pipeline that has stopped bad changes
- [ ] AWS servers created **and removed** with Terraform
- [ ] A Kubernetes deployment with an update and a rollback
- [ ] A monitoring dashboard, and an alert that was tested
- [ ] A README with an architecture diagram
- [ ] Every team member can explain every part

## Part 4: The demo

About 15 minutes, live:

| Minutes | Show |
| --- | --- |
| 2 | What the app does, and the architecture diagram |
| 3 | A small change: pull request, green pipeline, merge |
| 2 | One of the stopped bad changes |
| 3 | The change is live on AWS, and the Terraform files behind it |
| 3 | Kubernetes: delete a Pod while requests are running, then a rollback |
| 2 | Break something, and find it with the dashboard |

**Preparation:**

1. Create the AWS setup at least one hour before. RDS alone needs up to 15 minutes.
2. Start Minikube and the monitoring, and load all images.
3. Practise the complete demo once, with a clock.
4. Record it as a video or take screenshots, in case the network fails.
5. Prepare terminals with a large font, and close all windows that show secrets.

Everybody shows a part that **another** person has built. This proves that the knowledge is shared.

### Questions to prepare for

1. What happens, step by step, between a merge and the visible change?
2. The database is gone. How does the data come back, and how much is lost?
3. Who can deploy to AWS, and what prevents somebody else from doing it?
4. The app gets 100 times more visitors tomorrow. What breaks first?
5. Why is liveness different from readiness?
6. What was the most difficult mistake, and how was it found?
7. What would be done differently next time?

## After the demo

```bash
terraform -chdir=infra destroy
bash ~/aws-demo/aws-leftovers.sh ap-south-1
minikube delete
docker compose down
```

- [ ] `destroy` finished without an error
- [ ] The *Bills* page shows no growing costs on the next day
- [ ] The deploy job is switched off, or the README explains that the AWS part is not running at the moment

Then look back as a team: What went well? What took the longest? What will each person look at next?

| Next topic | Builds on |
| --- | --- |
| Helm and Argo CD (GitOps) | Unit 10 |
| Kubernetes on AWS (EKS) with Terraform | Units 8, 10 |
| Traces with OpenTelemetry | Unit 11 |
| Service mesh, network analysis with Wireshark | Units 2, 10 |
| Certificates: AWS Cloud Practitioner or Solutions Architect Associate, Terraform Associate, CKA | Units 6 to 10 |
