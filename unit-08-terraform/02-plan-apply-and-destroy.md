# 2. `plan`, `apply` and `destroy`

```text
write ──► fmt, validate ──► plan ──► read it! ──► apply ──► ... ──► destroy
```

| Command | Job | Changes AWS? |
| --- | --- | --- |
| `terraform init` | Download providers | No |
| `terraform fmt` | Format the files | No |
| `terraform validate` | Find mistakes in the code | No |
| `terraform plan` | Show what would change | No |
| `terraform apply` | Show the plan, ask, then do it | **Yes** |
| `terraform destroy` | Delete everything it manages | **Yes** |

## Prepare an example

The resources here are free: a security group and two values in Parameter Store.

```bash
mkdir -p ~/tf-plan && cd ~/tf-plan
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
  region = "ap-south-1"
}

resource "aws_ssm_parameter" "color" {
  name  = "/tf-demo/color"
  type  = "String"
  value = "blue"
}

resource "aws_ssm_parameter" "size" {
  name  = "/tf-demo/size"
  type  = "String"
  value = "small"
}

resource "aws_security_group" "web" {
  name        = "tf-demo-web"
  description = "Web server"
}
```

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

## Read a plan

```text
Terraform will perform the following actions:

  # aws_ssm_parameter.color will be created
  + resource "aws_ssm_parameter" "color" {
      + arn   = (known after apply)
      + name  = "/tf-demo/color"
      + type  = "String"
      + value = (sensitive value)
      ...
    }

Plan: 3 to add, 0 to change, 0 to destroy.
```

| Sign | Meaning | Attention |
| --- | --- | --- |
| `+` | Create | |
| `~` | Change in place | Read the line |
| `-` | Delete | **Is this wanted?** |
| `-/+` | Delete, then create again | **Data can be lost** |
| `+/-` | Create the new one, then delete the old one | Check it |

`(known after apply)` marks values that AWS decides, such as ids.

> **Always read the last line and search for `destroy` and `forces replacement`.** Most accidents with Terraform were visible in the plan.

```bash
terraform apply
```

## Change in place

Change `"blue"` to `"green"`, and run the plan:

```bash
terraform plan
```

```text
  # aws_ssm_parameter.color will be updated in-place
  ~ resource "aws_ssm_parameter" "color" {
        id    = "/tf-demo/color"
        name  = "/tf-demo/color"
      ~ value = (sensitive value)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

```bash
terraform apply
aws ssm get-parameter --name /tf-demo/color --query Parameter.Value --output text
```

```text
green
```

## Change that replaces

Some settings cannot be changed on an existing resource. Change the description of the security group to `"Web server of the shop"`:

```bash
terraform plan
```

```text
  # aws_security_group.web must be replaced
-/+ resource "aws_security_group" "web" {
      ~ description = "Web server" -> "Web server of the shop" # forces replacement
      ...
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

A new description looks harmless, but Terraform has to delete the group. With a database, the same signs would mean that **all data is lost**. Do not apply this one; undo the change in the file.

### Protection for important resources

```hcl
resource "aws_ssm_parameter" "color" {
  name  = "/tf-demo/color"
  type  = "String"
  value = "green"

  lifecycle {
    prevent_destroy = true
  }
}
```

A plan that would delete this resource now ends with an error. The protection is part of the block, so it is gone when the whole block is removed from the file. For databases, use the protection of AWS too (`deletion_protection = true`).

## Apply exactly what was reviewed

Between `plan` and `apply`, something can change. A saved plan prevents surprises:

```bash
terraform plan -out=release.tfplan
terraform show release.tfplan
terraform apply release.tfplan
```

`apply` with a saved plan does not ask again. Pipelines work this way: one job creates the plan, a person reviews it, and a second job applies this file. A plan file can contain secrets, so it does not belong in Git.

`terraform apply -auto-approve` skips the question **and** the review. Use it only for practice.

## Changes made by hand: drift

Somebody changes a value outside of Terraform:

```bash
aws ssm put-parameter --name /tf-demo/size --value large --overwrite
terraform plan
```

```text
  # aws_ssm_parameter.size will be updated in-place
      ~ value = (sensitive value)

Plan: 0 to add, 1 to change, 0 to destroy.
```

The difference between code and reality is called **drift**. There are two ways to solve it:

| The change by hand was | Do this |
| --- | --- |
| A mistake | `terraform apply` puts the old value back |
| Right | Write it into the code, until the plan shows no changes |

The rule in teams: resources that belong to Terraform are changed only with Terraform.

## Remove one resource

Delete the block `size` from `main.tf`:

```bash
terraform apply
```

```text
  # aws_ssm_parameter.size will be destroyed
  # (because aws_ssm_parameter.size is not in configuration)

Plan: 0 to add, 0 to change, 1 to destroy.
```

**Removing code means deleting the resource.** To keep the resource and only stop managing it, use a `removed` block instead:

```hcl
removed {
  from = aws_ssm_parameter.size

  lifecycle {
    destroy = false
  }
}
```

## Rename without deleting

Renaming `color` to `main_color` in the code would delete the parameter and create a new one, because Terraform sees two different names. A `moved` block tells it that they are the same:

```hcl
moved {
  from = aws_ssm_parameter.color
  to   = aws_ssm_parameter.main_color
}
```

The plan then shows `has moved to` and `0 to destroy`.

## Take over an existing resource

A resource that was created by hand can be brought under Terraform:

```bash
aws ssm put-parameter --name /tf-demo/old --type String --value "made by hand"
```

```hcl
import {
  to = aws_ssm_parameter.old
  id = "/tf-demo/old"
}

resource "aws_ssm_parameter" "old" {
  name  = "/tf-demo/old"
  type  = "String"
  value = "made by hand"
}
```

```bash
terraform apply
```

```text
Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
```

`0 to destroy` is the important part. If the plan wants to change something, correct the code before applying. The `import` block can be removed afterwards.

## Create one resource again

A server behaves strangely, and a fresh one is easier than a long search:

```bash
terraform apply -replace=aws_security_group.web
```

## Destroy

If `prevent_destroy` is still in the file, remove it first.

```bash
terraform plan -destroy
terraform destroy
```

```text
Plan: 0 to add, 0 to change, 3 to destroy.

Do you really want to destroy all resources?
  Enter a value: yes

Destroy complete! Resources: 3 destroyed.
```

The plan also shows what is **not** in Terraform: everything that is missing from this list stays in AWS and may cost money.

## Checks in the pipeline

Three commands find most mistakes without touching AWS:

```yaml
name: Terraform

on:
  pull_request:

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e # v4.0.1
        with:
          terraform_version: "~1.17"
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate
```

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| `apply` stops in the middle | AWS refused one resource | Fix it and run `apply` again. Finished resources stay |
| `Saved plan is stale` | Something changed after the plan | Create a new plan |
| `already exists` | The resource was created by hand | `import` it, or delete it |
| `Error acquiring the state lock` | Another run is active | Wait. More in the [next note](03-variables-and-state.md) |
| `Instance cannot be destroyed` | `prevent_destroy` works as planned | Check whether deleting is really wanted |

## Practice

1. A plan ends with `Plan: 1 to add, 0 to change, 1 to destroy`, and only one line was changed. What should be checked?
2. Change the name of a parameter from `/tf-demo/color` to `/tf-demo/colour`. Is it an update or a replacement?
3. A teammate deleted a resource in the Console. What will the next plan show?
4. What is the difference between deleting a block from the file and `terraform destroy`?

<details>
<summary>Answers</summary>

1. The line with `forces replacement`, and whether the resource holds data.
2. A replacement, because the name identifies the parameter.
3. `1 to add`. Terraform wants to create it again.
4. Deleting a block removes only this resource. `destroy` removes everything in the folder's state.

</details>

## Summary

- `plan` shows the changes, and reading it carefully is the most important habit.
- `-/+` and `forces replacement` mean delete and create again.
- Removing code deletes the resource. Use `moved` for new names.
- Changes by hand cause drift.

**Next:** [Variables and state](03-variables-and-state.md)
