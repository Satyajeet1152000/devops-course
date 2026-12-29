# 5. Practice Project: the AWS Setup from Code

**Goal:** the complete setup of [Unit 7](../unit-07-deploying-on-aws/05-practice-project.md) comes from Terraform files. One command creates it, the pipeline deploys the app to it, and one command removes everything.

```text
~/notes-infra (Terraform)               ~/notes-app (Unit 5 and 7)
   │ terraform apply                       │ merge or re-run
   ▼                                       ▼
network, server, database, ECR,  ◄──── pipeline deploys the app
logs, roles
```

> **💰 Cost:** the server, its public address and the database cost money from the first minute. Plan one session for this project, and finish with `terraform destroy`.

## Step 1: Check what is needed

- The [clean-up of Unit 7](../unit-07-deploying-on-aws/05-practice-project.md#clean-up) is finished. The names are the same, so old resources would lead to `already exists`.
- `notes-app` contains `deploy/remote.sh` and `deploy/server.sh`, and its last pipeline run published an image.
- The state bucket from [Variables and state](03-variables-and-state.md) exists.

```bash
aws sts get-caller-identity --query Account --output text
terraform version
aws s3 ls | grep notes-tfstate
bash ~/aws-demo/aws-leftovers.sh ap-south-1

mkdir -p ~/notes-infra && cd ~/notes-infra
git init -b main
cp ~/aws-deploy/user-data.sh .
```

```text
notes-infra/
├── versions.tf      providers and state
├── variables.tf
├── network.tf       VPC, subnets, security groups
├── registry.tf      ECR and log group
├── database.tf      password and RDS
├── server.tf        role and EC2
├── github.tf        access for the pipeline
├── outputs.tf
├── terraform.tfvars
└── user-data.sh     from Unit 7
```

## Step 2: Versions and variables

`versions.tf`, with the real bucket name:

```hcl
terraform {
  required_version = ">= 1.15"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.40"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.7"
    }
  }

  backend "s3" {
    bucket       = "notes-tfstate-111122223333"
    key          = "notes-infra/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = var.region

  default_tags {
    tags = {
      project    = "notes"
      managed_by = "terraform"
    }
  }
}

data "aws_caller_identity" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  account_id = data.aws_caller_identity.current.account_id
}
```

`variables.tf`:

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

variable "instance_type" {
  description = "Size of the app server"
  type        = string
  default     = "t3.micro"
}

variable "github_subject" {
  description = "Repository and environment that may deploy, as sent by GitHub"
  type        = string

  validation {
    condition     = can(regex("^repo:[^*]+:environment:production$", var.github_subject))
    error_message = "Use repo:OWNER@ID/REPO@ID:environment:production, without *."
  }
}

variable "subnets" {
  description = "Subnets of the VPC. The zone is a position in the list of zones."
  type = map(object({
    cidr   = string
    zone   = number
    public = bool
  }))
  default = {
    public-a  = { cidr = "10.0.1.0/24", zone = 0, public = true }
    public-b  = { cidr = "10.0.2.0/24", zone = 1, public = true }
    private-a = { cidr = "10.0.11.0/24", zone = 0, public = false }
    private-b = { cidr = "10.0.12.0/24", zone = 1, public = false }
  }
}
```

The validation refuses a `*`, so a dangerous trust rule cannot be written by accident.

Fill `terraform.tfvars` with the subject from Unit 7:

```bash
cd ~/notes-app
repo="$(gh repo view --json nameWithOwner --jq .nameWithOwner)"
subject="$(gh api "repos/$repo" \
  --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):environment:production"')"

cd ~/notes-infra
echo "github_subject = \"$subject\"" > terraform.tfvars
cat terraform.tfvars
```

## Step 3: The network

`network.tf`:

```hcl
resource "aws_vpc" "notes" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = { Name = "notes-vpc" }
}

resource "aws_subnet" "notes" {
  for_each = var.subnets

  vpc_id                  = aws_vpc.notes.id
  cidr_block              = each.value.cidr
  availability_zone       = data.aws_availability_zones.available.names[each.value.zone]
  map_public_ip_on_launch = each.value.public

  tags = { Name = "notes-${each.key}" }
}

resource "aws_internet_gateway" "notes" {
  vpc_id = aws_vpc.notes.id

  tags = { Name = "notes-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.notes.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.notes.id
  }

  tags = { Name = "notes-public" }
}

resource "aws_route_table_association" "public" {
  for_each = { for name, subnet in var.subnets : name => subnet if subnet.public }

  route_table_id = aws_route_table.public.id
  subnet_id      = aws_subnet.notes[each.key].id
}

resource "aws_security_group" "web" {
  name        = "notes-web"
  description = "Web server of notes-app"
  vpc_id      = aws_vpc.notes.id
}

resource "aws_vpc_security_group_ingress_rule" "web_http" {
  security_group_id = aws_security_group.web.id
  description       = "Visitors"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
  cidr_ipv4         = "0.0.0.0/0"
}

resource "aws_vpc_security_group_egress_rule" "web_all" {
  security_group_id = aws_security_group.web.id
  description       = "Everything going out"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}

resource "aws_security_group" "db" {
  name        = "notes-db"
  description = "Database of notes-app"
  vpc_id      = aws_vpc.notes.id
}

resource "aws_vpc_security_group_ingress_rule" "db_from_web" {
  security_group_id            = aws_security_group.db.id
  description                  = "PostgreSQL from the web server"
  ip_protocol                  = "tcp"
  from_port                    = 5432
  to_port                      = 5432
  referenced_security_group_id = aws_security_group.web.id
}
```

> AWS normally allows all outgoing traffic of a new security group. **Terraform removes this rule**, so the web server needs its own `egress` rule. Without it, the server cannot install anything.

Try the first part:

```bash
terraform init
terraform fmt
terraform validate
terraform apply
```

```text
Plan: 14 to add, 0 to change, 0 to destroy.
```

Building in small steps makes mistakes easy to find.

## Step 4: Registry and logs

`registry.tf`:

```hcl
resource "aws_ecr_repository" "app" {
  name                 = "notes-app"
  image_tag_mutability = "IMMUTABLE"

  # Practice only: allows destroy although images exist
  force_delete = true

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name

  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep the newest 10 images"
      selection = {
        tagStatus   = "any"
        countType   = "imageCountMoreThan"
        countNumber = 10
      }
      action = { type = "expire" }
    }]
  })
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/notes/app"
  retention_in_days = 7
}
```

`jsonencode` turns Terraform values into JSON. References work inside it, which is not possible in a plain JSON file.

## Step 5: The database

`database.tf`:

```hcl
# Exists only while Terraform runs and is never saved
ephemeral "random_password" "db" {
  length  = 32
  special = false
}

resource "aws_ssm_parameter" "db_password" {
  name             = "/notes/db-password"
  type             = "SecureString"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = 1
}

# Read the saved password back, so that the database gets the same one
ephemeral "aws_ssm_parameter" "db_password" {
  arn = aws_ssm_parameter.db_password.arn
}

resource "aws_db_subnet_group" "notes" {
  name       = "notes-db"
  subnet_ids = [for name, subnet in var.subnets : aws_subnet.notes[name].id if !subnet.public]
}

resource "aws_db_instance" "notes" {
  identifier     = "notes-db"
  engine         = "postgres"
  engine_version = "18"
  instance_class = "db.t4g.micro"

  allocated_storage = 20
  storage_type      = "gp3"
  storage_encrypted = true

  db_name             = "notes"
  username            = "notes"
  password_wo         = ephemeral.aws_ssm_parameter.db_password.value
  password_wo_version = aws_ssm_parameter.db_password.value_wo_version

  db_subnet_group_name   = aws_db_subnet_group.notes.name
  vpc_security_group_ids = [aws_security_group.db.id]
  publicly_accessible    = false
  multi_az               = false

  backup_retention_period = 1

  # Practice only: a real database keeps a last snapshot and is protected
  skip_final_snapshot = true
  deletion_protection = false
}

resource "aws_ssm_parameter" "db_host" {
  name  = "/notes/db-host"
  type  = "String"
  value = aws_db_instance.notes.address
}
```

| Part | Meaning |
| --- | --- |
| `ephemeral` | A value that is used but not written to the plan or the state |
| `value_wo`, `password_wo` | **Write-only** arguments: sent to AWS and then forgotten |
| `..._version` | Terraform cannot see a change of a write-only value. A higher number means: write it again |

To change the password later, set `value_wo_version = 2`. The parameter and the database both get the new one. Then deploy the app again, so that it reads the new password.

## Step 6: The server

`server.tf`:

```hcl
resource "aws_iam_role" "web" {
  name = "notes-web"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "web" {
  name = "app"
  role = aws_iam_role.web.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "LogInToEcr"
        Effect   = "Allow"
        Action   = "ecr:GetAuthorizationToken"
        Resource = "*"
      },
      {
        Sid    = "PullTheApp"
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:BatchGetImage",
          "ecr:GetDownloadUrlForLayer",
        ]
        Resource = aws_ecr_repository.app.arn
      },
      {
        Sid      = "WriteLogs"
        Effect   = "Allow"
        Action   = ["logs:CreateLogStream", "logs:PutLogEvents"]
        Resource = "${aws_cloudwatch_log_group.app.arn}:*"
      },
    ]
  })
}

resource "aws_iam_role_policy_attachment" "web_ssm" {
  role       = aws_iam_role.web.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "web" {
  name = "notes-web"
  role = aws_iam_role.web.name
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/26.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.ubuntu.insecure_value
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.notes["public-a"].id
  vpc_security_group_ids = [aws_security_group.web.id]
  iam_instance_profile   = aws_iam_instance_profile.web.name

  user_data                   = file("${path.module}/user-data.sh")
  user_data_replace_on_change = true

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    volume_size = 16
    volume_type = "gp3"
    encrypted   = true
  }

  tags = { Name = "notes-web" }

  lifecycle {
    ignore_changes = [ami]
  }

  # The first start needs the way to the internet
  depends_on = [
    aws_route_table_association.public,
    aws_vpc_security_group_egress_rule.web_all,
  ]
}
```

| Part | Reason |
| --- | --- |
| `insecure_value` | The id of a public image is no secret, so the plan may show it |
| `ignore_changes = [ami]` | Ubuntu releases new images often. Without this line, a harmless `apply` would replace the server |
| `user_data_replace_on_change` | User data runs only at the first start, so a change needs a new server |
| `depends_on` | One of the rare cases without a reference: the server needs the route, but does not mention it |

## Step 7: Access for the pipeline

`github.tf`:

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

resource "aws_iam_role" "deploy" {
  name = "notes-deploy"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = var.github_subject
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "deploy" {
  name = "deploy"
  role = aws_iam_role.deploy.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "LogInToEcr"
        Effect   = "Allow"
        Action   = "ecr:GetAuthorizationToken"
        Resource = "*"
      },
      {
        Sid    = "PushTheApp"
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:BatchGetImage",
          "ecr:CompleteLayerUpload",
          "ecr:DescribeImages",
          "ecr:InitiateLayerUpload",
          "ecr:PutImage",
          "ecr:UploadLayerPart",
        ]
        Resource = aws_ecr_repository.app.arn
      },
      {
        Sid      = "FindTheServer"
        Effect   = "Allow"
        Action   = ["ec2:DescribeInstances", "ssm:GetCommandInvocation"]
        Resource = "*"
      },
      {
        Sid      = "UseTheShellDocument"
        Effect   = "Allow"
        Action   = "ssm:SendCommand"
        Resource = "arn:aws:ssm:${var.region}::document/AWS-RunShellScript"
      },
      {
        Sid      = "OnlyOnTheNotesServer"
        Effect   = "Allow"
        Action   = "ssm:SendCommand"
        Resource = "arn:aws:ec2:${var.region}:${local.account_id}:instance/*"
        Condition = {
          StringEquals = { "ssm:resourceTag/Name" = "notes-web" }
        }
      },
    ]
  })
}
```

`outputs.tf`:

```hcl
output "url" {
  description = "Address of the app"
  value       = "http://${aws_instance.web.public_ip}"
}

output "deploy_role" {
  description = "Role for the GitHub variable AWS_ROLE"
  value       = aws_iam_role.deploy.arn
}

output "region" {
  value = var.region
}
```

## Step 8: Create everything

```bash
terraform fmt
terraform validate
terraform plan -out=all.tfplan
terraform apply all.tfplan
```

```text
Plan: 15 to add, 0 to change, 0 to destroy.
```

The database takes 5 to 15 minutes. Meanwhile, save the code:

```bash
cat > .gitignore <<'EOF'
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
EOF
git add .
git status --short
git commit -m "Create the AWS setup with Terraform"
```

`.terraform.lock.hcl` should be in the list, and no state or plan file.

## Step 9: Deploy the app

The pipeline from Unit 7 works without a change, because the names are the same:

```bash
cd ~/notes-app
gh variable set AWS_REGION --body "$(terraform -chdir="$HOME/notes-infra" output -raw region)"
gh variable set AWS_ROLE --body "$(terraform -chdir="$HOME/notes-infra" output -raw deploy_role)"

run="$(gh run list --branch main --event push --limit 1 --json databaseId --jq '.[0].databaseId')"
gh run rerun "$run"
gh run watch "$run"
```

GitHub can repeat a run for 30 days. If the last one is older, merge a small change instead.

```bash
url="$(terraform -chdir="$HOME/notes-infra" output -raw url)"
curl "$url/ready"
curl -X POST "$url/notes" -H "Content-Type: application/json" -d '{"text":"Built by Terraform"}'
curl "$url/notes"
```

```text
{"status":"ready"}
{"id":1,"text":"Built by Terraform"}
[{"id":1,"text":"Built by Terraform"}]
```

## Step 10: Use the advantages

**Is the password really not in the state?**

```bash
cd ~/notes-infra
password="$(aws ssm get-parameter --name /notes/db-password --with-decryption \
  --query Parameter.Value --output text)"
terraform state pull | grep -c "$password"
```

```text
0
```

**Replace the server.** Add a line such as `apt-get install -y htop` to `user-data.sh`:

```bash
terraform plan
```

```text
  # aws_instance.web must be replaced
Plan: 1 to add, 0 to change, 1 to destroy.
```

Only the server is replaced, and the database is not in the plan. Apply it, wait a few minutes until the server has started, and repeat the pipeline run. The note is still there, and the address has changed.

**Find a change made by hand.** In the Console, open port 22 for everyone in the group `notes-web`. Then:

```bash
terraform plan
```

The result may be a surprise: **no changes**. Terraform checks only the rules that it manages itself, and an extra rule is unknown to it. Remove the rule in the Console again. Then delete the managed rule for port 80 by hand and run the plan once more. This time, Terraform wants to add it.

## Break it and fix it

1. Remove the `egress` rule and its line in `depends_on`, apply, and deploy again. What happens?
2. Set `github_subject` to `repo:*:environment:production` in `terraform.tfvars`.
3. Change `identifier` of the database to `notes-database` and run **only** `plan`.
4. Change `use_lockfile` to `false` and run `terraform plan`.

<details>
<summary>Causes and fixes</summary>

| Case | What appears | Fix |
| --- | --- | --- |
| 1 | The server cannot reach AWS any more. The command stays `Pending`, and the deployment fails after some minutes | Add the rule again |
| 2 | The validation refuses it | Use the exact subject |
| 3 | `1 to change` or a replacement, depending on the setting. Search for `forces replacement` before every change to a database | Undo it |
| 4 | `Backend configuration changed` | Undo it, or run `terraform init -reconfigure` |

</details>

## Clean up

```bash
cd ~/notes-infra
terraform plan -destroy
terraform destroy
bash ~/aws-demo/aws-leftovers.sh ap-south-1
```

The state bucket is not part of this code and stays. It costs almost nothing and can be used for later projects.

After `destroy`, the pipeline in `notes-app` fails at the deployment, because its role is gone. That is expected. Run `terraform apply` again, and everything returns.

## Extra challenges

1. Add a CloudWatch alarm for `StatusCheckFailed` with an email, using `aws_sns_topic`, `aws_sns_topic_subscription` and `aws_cloudwatch_metric_alarm`.
2. Add the check workflow from [plan, apply and destroy](02-plan-apply-and-destroy.md#checks-in-the-pipeline) to the repository `notes-infra`.
3. Turn the network into a module.
4. Protect the database with `deletion_protection = true`, and try `terraform destroy`.

<details>
<summary>Hint for 1</summary>

```hcl
resource "aws_sns_topic" "alerts" {
  name = "notes-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

resource "aws_cloudwatch_metric_alarm" "server_down" {
  alarm_name          = "notes-server-down"
  namespace           = "AWS/EC2"
  metric_name         = "StatusCheckFailed"
  dimensions          = { InstanceId = aws_instance.web.id }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 2
  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

The email has to be confirmed once.

</details>

## Checklist

- [ ] `terraform apply` creates the whole setup
- [ ] A second `terraform plan` shows no changes
- [ ] The pipeline deploys to it, and the app answers
- [ ] The state is in S3, and the password is not in it
- [ ] No state file is in Git
- [ ] The server was replaced without losing a note
- [ ] `terraform destroy` removed everything, and `aws-leftovers.sh` shows only expected buckets
