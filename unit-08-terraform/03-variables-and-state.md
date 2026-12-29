# 3. Variables and State

- **Part 1: Variables** make the same code usable for different cases.
- **Part 2: State** is Terraform's memory of what it has created.

## Part 1: Variables

```bash
mkdir -p ~/tf-vars && cd ~/tf-vars
```

`main.tf`:

```hcl
terraform {
  required_version = ">= 1.15"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.40"
    }
  }
}

provider "aws" {
  region = var.region
}

locals {
  prefix = "/tf-vars/${var.environment}"
}

resource "aws_ssm_parameter" "setting" {
  for_each = var.settings

  name  = "${local.prefix}/${each.key}"
  type  = "String"
  value = each.value
}
```

`variables.tf`:

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

variable "environment" {
  description = "Name of the environment"
  type        = string

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "The environment must be dev or prod."
  }
}

variable "settings" {
  description = "Settings of the app"
  type        = map(string)
  default = {
    color = "blue"
    size  = "small"
  }
}
```

`outputs.tf`:

```hcl
output "parameter_names" {
  description = "Names of all created parameters"
  value       = [for item in aws_ssm_parameter.setting : item.name]
}
```

| Block | Use it as | Compare with JavaScript |
| --- | --- | --- |
| `variable` | `var.region` | A function parameter |
| `locals` | `local.prefix` | A `const` inside the function |
| `output` | Printed after `apply` | The `return` value |

### Give values to variables

```bash
terraform init
terraform plan
```

`environment` has no default, so Terraform asks for it. Better ways:

| Way | Example |
| --- | --- |
| File `terraform.tfvars`, loaded automatically | `environment = "dev"` |
| Another file | `terraform plan -var-file=prod.tfvars` |
| Command line | `terraform plan -var environment=dev` |
| Environment variable | `export TF_VAR_environment=dev` |

The command line wins over files, files win over environment variables, and the default comes last.

`terraform.tfvars`:

```hcl
environment = "dev"

settings = {
  color = "green"
  size  = "large"
  theme = "dark"
}
```

```bash
terraform apply
terraform output
```

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

parameter_names = [
  "/tf-vars/dev/color",
  "/tf-vars/dev/size",
  "/tf-vars/dev/theme",
]
```

For scripts, `terraform output -raw NAME` prints a single text value without quotes, and `terraform output -json` prints everything as JSON.

Try a wrong value:

```bash
terraform plan -var environment=test
```

```text
│ Error: Invalid value for variable
│ The environment must be dev or prod.
```

### Types

| Type | Example |
| --- | --- |
| `string` | `"ap-south-1"` |
| `number` | `20` |
| `bool` | `true` |
| `list(string)` | `["a", "b"]` |
| `map(string)` | `{ color = "blue" }` |
| `object({...})` | `{ cidr = "10.0.1.0/24", public = true }` |

### Several resources: `for_each`

`for_each` creates one resource for each entry of a map. Remove `theme` from `terraform.tfvars` and run the plan: only this one parameter is deleted.

An older way is `count`:

```hcl
resource "aws_ssm_parameter" "numbered" {
  count = 3

  name  = "/tf-vars/number-${count.index}"
  type  = "String"
  value = "x"
}
```

`count` numbers the resources. If one is removed from the middle of a list, all following numbers move, and Terraform wants to change them all. Use `for_each` for different things, and `count` only for identical copies or for *on or off* (`count = var.enabled ? 1 : 0`).

### Try expressions

`terraform console` evaluates expressions without creating anything:

```bash
terraform console
```

```text
> upper("dev")
"DEV"
> cidrsubnet("10.0.0.0/16", 8, 11)
"10.0.11.0/24"
> [for size in ["a", "b"] : "web-${size}"]
[
  "web-a",
  "web-b",
]
> var.environment == "prod" ? 7 : 1
1
```

Leave it with `exit`.

### Secrets in variables

```hcl
variable "api_key" {
  type      = string
  sensitive = true
}
```

`sensitive` hides the value on the screen. It does **not** hide it in the state file, as Part 2 shows.

## Part 2: State

After `apply`, the file `terraform.tfstate` exists. It connects the names in the code with the real resources:

```text
code                              state                     AWS
aws_ssm_parameter.setting["size"] ──► id /tf-vars/dev/size ──► the parameter
```

`plan` compares all three.

```bash
terraform state list
terraform state show 'aws_ssm_parameter.setting["size"]'
```

```text
aws_ssm_parameter.setting["color"]
aws_ssm_parameter.setting["size"]
aws_ssm_parameter.setting["theme"]
```

### What happens without the state?

```bash
mv terraform.tfstate away.json
terraform plan
```

```text
Plan: 3 to add, 0 to change, 0 to destroy.
```

Terraform does not know the parameters any more and wants to create them again, which would fail with `ParameterAlreadyExists`. Put the file back:

```bash
mv away.json terraform.tfstate
terraform plan
```

```text
No changes. Your infrastructure matches the configuration.
```

### Secrets are readable in the state

```bash
grep '"value"' terraform.tfstate
```

```text
            "value": "green",
            "value": "large",
            "value": "dark",
```

A password in a normal argument appears here in the same way, even with `sensitive = true`. Three rules follow:

1. **Never put the state into Git.**
2. Store it encrypted, with access only for the people who need it.
3. Keep secrets out of it. Newer versions of Terraform offer **ephemeral** values and **write-only** arguments (ending in `_wo`), which are never saved. The [project](05-practice-project.md) uses them for the database password.

### Keep the state in S3

A state file on one laptop has problems: teammates and pipelines do not have it, it can get lost, and two people could run `apply` at the same time. A **backend** stores it in a shared place.

The bucket for the state has to exist first, so it is created once with the CLI:

```bash
account="$(aws sts get-caller-identity --query Account --output text)"
state_bucket="notes-tfstate-$account"

aws s3 mb "s3://$state_bucket"
aws s3api put-bucket-versioning --bucket "$state_bucket" \
  --versioning-configuration Status=Enabled
echo "$state_bucket"
```

Versioning keeps older versions of the state, in case it gets damaged.

`backend.tf`, with the real bucket name:

```hcl
terraform {
  backend "s3" {
    bucket       = "notes-tfstate-111122223333"
    key          = "tf-vars/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```bash
terraform init -migrate-state
```

Terraform asks whether the existing state should be copied. Answer `yes`:

```bash
aws s3 ls "s3://$state_bucket/tf-vars/"
terraform plan
```

The plan shows no changes, and the state is now in S3. Delete the old local files `terraform.tfstate` and `terraform.tfstate.backup`.

- **Variables are not allowed** in the `backend` block.
- Each project needs its own `key`. Two projects with the same key would destroy each other's resources.

### Locking

`use_lockfile` makes sure that only one run changes the state at a time. Try it with two terminals. In the first, start `terraform apply` with some change and do not answer the question. In the second:

```bash
terraform plan
```

```text
│ Error: Error acquiring the state lock
│
│ Lock Info:
│   ID:        6f1d0c2e-...
│   Operation: OperationTypeApply
│   Who:       name@laptop
```

Finish the first run, and the lock disappears. If a run crashed and the lock stays, first make sure that nobody is working, then remove it with `terraform force-unlock <ID>`.

> Older tutorials create a **DynamoDB table** for the lock. This is outdated; `use_lockfile` needs only the bucket.

### Never edit the state by hand

| Need | Way |
| --- | --- |
| New name in the code | `moved` block |
| Stop managing a resource | `removed` block |
| Take over a resource | `import` block |
| Get an older state back | Older version of the file in S3 |

## Separate environments

| Way | Idea |
| --- | --- |
| Separate folders, such as `envs/dev` and `envs/prod` | Each has its own state and its own values. Clear and safe |
| Workspaces | One folder with several states. Easy to be in the wrong one |

For shared parts, **modules** are used: a folder with `.tf` files that is called like a function.

```hcl
module "network" {
  source     = "./modules/network"
  cidr_block = "10.0.0.0/16"
}
```

Modules make sense when the same thing is really needed several times. Start without them.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `No value for required variable` | No default and no value | `terraform.tfvars` or `-var` |
| `Backend initialization required` | The backend was added or changed | `terraform init -migrate-state` |
| `Invalid for_each argument` | The keys are known only after `apply` | Use fixed keys, and put the changing part into the values |
| `Variables not allowed` | Variable in the backend, or in another variable's default | Write the value directly, or use `locals` |
| `Error acquiring the state lock` | Another run is active | Wait, or `force-unlock` after checking |

## Practice

1. Add a variable `days` of type `number` that accepts only values from 1 to 30.
2. Use `cidrsubnet` in the console to calculate the subnet `10.0.12.0/24` from `10.0.0.0/16`.
3. The state file was deleted, and there is no backup. The resources still exist. What are the options?
4. Why does `sensitive = true` not make a password safe?

<details>
<summary>Answers</summary>

1. The variable:

```hcl
variable "days" {
  type    = number
  default = 7

  validation {
    condition     = var.days >= 1 && var.days <= 30
    error_message = "Use a value from 1 to 30."
  }
}
```

2. `cidrsubnet("10.0.0.0/16", 8, 12)`: 8 more bits turn `/16` into `/24`, and 12 is the number of the subnet.
3. Write `import` blocks for all resources, or delete them by hand and create them again.
4. It only hides the value in the output. The state file still contains it.

</details>

## Clean up

```bash
terraform destroy
```

Keep the state bucket. The project uses it.

## Summary

- Variables are inputs, locals are own values, and outputs are results.
- `for_each` is the better choice for several resources.
- The state connects code and reality, and it can contain secrets.
- Teams keep the state in S3, encrypted, with versions and a lock.

**Next:** [Ansible (short demo)](04-ansible-short-demo.md)
