# 1. Infrastructure as Code with Terraform

Unit 7 needed dozens of commands to create a network, a server and a database, and dozens more to delete them. **Infrastructure as code** (IaC) describes the same resources in files:

```hcl
resource "aws_vpc" "notes" {
  cidr_block = "10.0.0.0/16"
}
```

| | Console | CLI scripts | IaC |
| --- | --- | --- | --- |
| Repeat it exactly | No | Partly | Yes |
| See changes before they happen | No | No | **Yes** |
| Review in a pull request | No | Yes | Yes |
| Run it twice | – | Often an error | Nothing changes |
| Delete everything | By hand | Second script | One command |

A shell script says **how** to do it, step by step. Terraform files say **what** should exist, and Terraform finds the steps. Docker Compose works in the same way.

## Terraform and its alternatives

| Tool | Language | Good to know |
| --- | --- | --- |
| **Terraform** | HCL | Widely used, works with many clouds |
| **OpenTofu** | HCL | Open-source version of Terraform, with almost the same commands |
| **Pulumi** | JavaScript, TypeScript, Python, Go | The same idea in a normal programming language |
| **AWS CloudFormation** | YAML or JSON | Only for AWS |

In Pulumi, a bucket looks like this:

```js
import * as aws from "@pulumi/aws";

const bucket = new aws.s3.Bucket("photos");

export const bucketName = bucket.bucket;
```

These notes use Terraform.

## Install Terraform

**Mac:**

```bash
brew install hashicorp/tap/terraform
```

**Ubuntu and WSL:**

```bash
sudo apt install -y wget gpg
wget -qO- https://apt.releases.hashicorp.com/gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
```

```bash
terraform version
```

Version 1.15 or newer is needed, because older versions cannot use the sign-in of `aws login` everywhere.

In VS Code, the extension **HashiCorp Terraform** adds colours and suggestions.

## First example: without any cloud

This example creates only a file, so it is free and quick:

```bash
mkdir -p ~/tf-first && cd ~/tf-first
```

`main.tf`:

```hcl
terraform {
  required_version = ">= 1.15"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform\n"
}
```

```bash
terraform init
terraform apply
```

Terraform shows its plan and asks. Answer `yes`:

```text
Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Enter a value: yes

local_file.hello: Creating...
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

```bash
cat hello.txt
terraform apply
```

The second `apply` does nothing:

```text
No changes. Your infrastructure matches the configuration.
```

Now delete the file by hand and look again:

```bash
rm hello.txt
terraform apply
```

Terraform notices the missing file and creates it again. The files describe the result, and `apply` reaches it from any starting point.

Clean up:

```bash
terraform destroy
```

## The building blocks

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
}
```

| Part | Meaning |
| --- | --- |
| `resource` | The kind of block: something to create |
| `"local_file"` | The type. The first word names the provider |
| `"hello"` | A name of one's own, used only inside Terraform |
| `filename = ...` | A setting, called an **argument** |

| Block | Job |
| --- | --- |
| `terraform` | Versions and general settings |
| `provider` | Settings for a cloud, such as the region |
| `resource` | Create and manage something |
| `data` | Only **read** something that exists already |
| `variable`, `locals`, `output` | Inputs, own values, results ([later note](03-variables-and-state.md)) |

All `.tf` files in a folder belong together. Their names and their order do not matter.

**Providers** are the plugins that talk to AWS, GitHub, Kubernetes and many other services. `terraform init` downloads them.

## Second example: AWS

```bash
aws login
mkdir -p ~/tf-aws && cd ~/tf-aws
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

  default_tags {
    tags = {
      project    = "tf-demo"
      managed_by = "terraform"
    }
  }
}

# Read information about the signed-in account
data "aws_caller_identity" "current" {}

resource "aws_s3_bucket" "photos" {
  bucket = "tf-demo-photos-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_versioning" "photos" {
  bucket = aws_s3_bucket.photos.id

  versioning_configuration {
    status = "Enabled"
  }
}

output "bucket_name" {
  value = aws_s3_bucket.photos.bucket
}
```

```bash
terraform init
terraform apply
```

```text
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:

bucket_name = "tf-demo-photos-111122223333"
```

```bash
aws s3 ls | grep tf-demo
```

What is new here:

- **`default_tags`** puts the same tags on every resource. This makes them easy to find and delete later.
- **`data`** reads the account number, so it is not written in the file.
- **`${...}`** puts a value into a text.
- **References** connect resources. `aws_s3_bucket.photos.id` means *type.name.attribute*.

### Terraform finds the order itself

The versioning uses the bucket, so Terraform creates the bucket first. When deleting, it goes the other way. The order in the file does not matter:

```text
aws_s3_bucket.photos ──► aws_s3_bucket_versioning.photos
```

`depends_on` sets an order by hand. It is needed only when there is no reference, which is rare.

```bash
terraform destroy
```

## Which files are created?

| File | Meaning | In Git? |
| --- | --- | --- |
| `*.tf` | The description | Yes |
| `.terraform.lock.hcl` | Exact provider versions | **Yes** |
| `.terraform/` | Downloaded providers | No |
| `terraform.tfstate` | What Terraform has created | **No**, it can contain secrets |
| `*.tfvars` | Values for variables | Only without secrets |

`.gitignore`:

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
```

## Find the right argument

Nobody knows all arguments. The [Terraform Registry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) has a page for every resource, with examples:

1. Search for the resource, such as `aws_s3_bucket`.
2. Copy the smallest example.
3. Read *Argument Reference* for the inputs and *Attribute Reference* for the values that can be used elsewhere.

Old blog posts and AI answers often contain arguments that no longer exist. `terraform validate` finds them.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `No valid credential sources found` | Not signed in, or Terraform is too old | `aws login`, `terraform version` |
| `Inconsistent dependency lock file` | A provider was added | `terraform init` |
| `Reference to undeclared resource` | Spelling, or the type is missing in the reference | Use `type.name.attribute` |
| `Unsupported argument` | The argument does not exist in this version | Read the page in the Registry |
| `BucketAlreadyExists` | The name is taken somewhere in the world | Choose another name |

## Practice

1. Create two files, `a.txt` and `b.txt`, with the `local` provider. The content of `b.txt` should be the name of the first file, using a reference.
2. Remove the resource of `a.txt` from the code, but keep the reference in `b.txt`. What does `terraform validate` say?
3. In the AWS example, which resource is deleted first by `terraform destroy`?
4. Should `.terraform.lock.hcl` be in Git? Why?

<details>
<summary>Answers</summary>

1. The files:

```hcl
resource "local_file" "a" {
  filename = "a.txt"
  content  = "first\n"
}

resource "local_file" "b" {
  filename = "b.txt"
  content  = local_file.a.filename
}
```

2. `Reference to undeclared resource`.
3. The versioning, because it depends on the bucket.
4. Yes. Everyone in the team and the pipeline then use the same provider versions, like with `package-lock.json`.

</details>

## Summary

- IaC describes the wanted result in files that can be reviewed and repeated.
- Resources are created, and data sources are only read.
- References connect resources and decide the order.
- Running `apply` again changes nothing when everything matches.

**Next:** [plan, apply and destroy](02-plan-apply-and-destroy.md)
