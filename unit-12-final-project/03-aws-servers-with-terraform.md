# 3. AWS Servers Created and Removed with Terraform

The app gets a public address. Everything on AWS comes from Terraform, so it can be created for a working session and removed afterwards.

> **💰 One AWS account for the team is enough.** The owner of the account pays. Before the first `apply`, set up the zero spend budget from [Unit 6](../unit-06-aws-basics/05-billing-and-budget-alerts.md), and agree on the rule: **whoever starts it also removes it on the same day.**

## Choose a size

| | Small | Complete |
| --- | --- | --- |
| Server | EC2 with Docker | EC2 with Docker |
| Database | Container on the server, backup to S3 | RDS in private subnets |
| Images | `ghcr.io`, public | ECR |
| Logs | On the server | CloudWatch |
| Example | [Unit 6 project](../unit-06-aws-basics/06-practice-project.md) | [Unit 8 project](../unit-08-terraform/05-practice-project.md) |

Both are fine. A small setup that works and is understood is better than a big one that is half finished.

## Requirements

- [ ] The network, server, firewall rules and roles are in `infra/`, and nothing was clicked together
- [ ] The state is in S3, encrypted, with a lock
- [ ] No secret is in the code or in the state
- [ ] Only port 80 is open for everyone. No SSH port, or only for one address
- [ ] The database cannot be reached from the internet
- [ ] The server uses a role and no AWS key
- [ ] All resources have a `project` tag (`default_tags`)
- [ ] The pipeline deploys through OIDC
- [ ] `terraform destroy` removes everything

## Work step by step

Do not write all files first and then run `apply` once. This order makes mistakes easy to find:

| Step | Create | Test |
| --- | --- | --- |
| 1 | `versions.tf` with the backend | `terraform init` |
| 2 | Network | `terraform plan` shows the expected number |
| 3 | Role and server | A command through Systems Manager works |
| 4 | Database (complete version) | Connection from the server works, from the laptop it does not |
| 5 | OIDC role | The first step of the deploy job is green |
| 6 | Deployment | `smoke-test.sh` with the public address |

After each step: `terraform fmt`, `terraform validate`, a pull request, a review **of the plan**.

### Names

Two teams in the same account would overwrite each other's resources. Put the name of the project everywhere:

```hcl
variable "project" {
  description = "Short name of the project, used in all names and tags"
  type        = string

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,20}$", var.project))
    error_message = "Use 3 to 21 small letters, digits or hyphens."
  }
}

resource "aws_security_group" "web" {
  name        = "${var.project}-web"
  description = "Web server of ${var.project}"
  vpc_id      = aws_vpc.main.id
}
```

The `key` of the state in the `backend` block must be different too, for example `final/<app>/terraform.tfstate`.

### Several people, one state

- Only one person runs `apply` at a time. The lock protects the state, but it does not replace a message in the team chat.
- Always pull the newest code first. An old version of the code would delete the new resources of the others.
- The plan in the pull request is what gets reviewed:

```bash
cd infra
terraform plan -no-color > /tmp/plan.txt
grep -E "^Plan|must be replaced|will be destroyed" /tmp/plan.txt
```

## Prove it

**1. Create it from nothing**, and measure the time:

```bash
cd infra
time terraform apply
cd ..
```

**2. Deploy by merging.** Then test from outside, best with a phone in the mobile network:

```bash
bash smoke-test.sh "$(terraform -chdir=infra output -raw url)"
```

**3. Check the open ports:**

```bash
address="$(terraform -chdir=infra output -raw url | sed 's#http://##')"
for port in 22 80 3000 5432; do
  nc -zv -w 3 "$address" "$port" 2>&1 | tail -n 1
done
```

Only port 80 should answer.

**4. No differences:** a second `terraform plan` shows `No changes`.

**5. Remove it, and look for leftovers:**

```bash
terraform -chdir=infra destroy
bash ~/aws-demo/aws-leftovers.sh ap-south-1
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key=project,Values=<project> \
  --query 'ResourceTagMappingList[].ResourceARN' --output table
```

The last command lists everything that still has the project tag. Some deleted resources stay visible there for a short time.

**6. Create it again.** Only this shows that `destroy` and `apply` really work. The demo becomes much more relaxed after that.

## Typical problems

| Problem | Reason | Help |
| --- | --- | --- |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The subject of the repository does not match | [Unit 7, step 3](../unit-07-deploying-on-aws/05-practice-project.md#step-3-let-aws-trust-github) |
| The OIDC provider already exists | Only one per account is possible | Read it with `data "aws_iam_openid_connect_provider"` |
| The server cannot install anything | Egress rule or route is missing | [Unit 8 project](../unit-08-terraform/05-practice-project.md#step-3-the-network) |
| `destroy` hangs at the VPC | Something inside was created by hand | Look for it in the Console and delete it |
| The credits are nearly used up | The database ran for days | Destroy it after every session |

## Checklist for this part

- [ ] The app was reachable on a public address, deployed by the pipeline
- [ ] `apply`, `destroy` and `apply` again worked without manual help
- [ ] Every team member has explained one `.tf` file to the others
- [ ] The *Bills* page was checked, and nothing is running at the end of the day

**Next:** [A Kubernetes deployment](04-kubernetes-deployment.md)
