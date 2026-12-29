# 2. IAM Users and Roles

**IAM** (Identity and Access Management) decides **who** can do **what** in an AWS account. IAM itself is free.

| Part | Meaning | Example |
| --- | --- | --- |
| **User** | An identity for one person | `dev-admin` |
| **Group** | Several users with the same rights | `developers` |
| **Role** | Rights that are borrowed for a limited time | A server that reads from S3 |
| **Policy** | A document with the rules | "May read this bucket" |

```text
policy ──► group ──► user        (people)
policy ──► role  ──► EC2 server  (programs)
```

## Create a user for daily work

Work as root only once more, to create this user.

1. Open **IAM → User groups → Create group**. Name it `admins`, and attach the policy `AdministratorAccess`.
2. Open **IAM → Users → Create user**. Name it `dev-admin`.
3. Allow access to the Console and set a password.
4. Add the user to the group `admins`.
5. Copy the sign-in address, which contains the account number.
6. Sign out as root, and sign in as `dev-admin`.
7. Turn on MFA for this user too, under **Security credentials**.

Administrator rights are acceptable for one person's learning account. In a company, people get only what their work needs, and sign in through **IAM Identity Center** with their company login.

## Sign in from the terminal

```bash
aws login
```

The browser opens. Choose the `dev-admin` session, and enter the region `ap-south-1` when asked. Then check:

```bash
aws sts get-caller-identity
```

```json
{
    "UserId": "AIDAEXAMPLE",
    "Account": "111122223333",
    "Arn": "arn:aws:iam::111122223333:user/dev-admin"
}
```

The access is temporary and lasts for up to 12 hours. After that, run `aws login` again. `aws logout` ends it earlier.

On a machine without a browser, such as a VM, use `aws login --remote`.

> A user without administrator rights also needs the policy `SignInLocalDevelopmentAccess` for this command.

**What about access keys?** Many tutorials create an access key and save it with `aws configure`. Such a key works until someone deletes it, and leaked keys are one of the most common reasons for hacked AWS accounts. Avoid them whenever a temporary way exists.

## Read a policy

A policy is JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTheBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::shop-photos-example"
    },
    {
      "Sid": "ReadTheFiles",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::shop-photos-example/*"
    }
  ]
}
```

| Part | Meaning |
| --- | --- |
| `Version` | The version of the policy language; always this date |
| `Effect` | `Allow` or `Deny` |
| `Action` | What may be done, as `service:action` |
| `Resource` | On what, as an ARN |

The two statements need different resources. Listing works on the **bucket**, and reading works on the **files inside** (`/*`). Mixing them up is a very common mistake.

### How AWS decides

```text
1. Is there an explicit Deny?   → refused
2. Is there an Allow?           → allowed
3. Otherwise                    → refused
```

Everything is refused unless it is allowed, and a `Deny` always wins.

## Example: a user with few rights

Create a user who may only look at EC2 servers:

```bash
aws iam create-user --user-name viewer
aws iam attach-user-policy --user-name viewer \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
```

There is no need to sign in as this user. The policy simulator answers the question directly:

```bash
account="$(aws sts get-caller-identity --query Account --output text)"

aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::$account:user/viewer" \
  --action-names ec2:DescribeInstances ec2:TerminateInstances s3:ListAllMyBuckets \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table
```

```text
|  ec2:DescribeInstances   |  allowed       |
|  ec2:TerminateInstances  |  implicitDeny  |
|  s3:ListAllMyBuckets     |  implicitDeny  |
```

`implicitDeny` means that nothing allowed it. This idea is called **least privilege**: give only what is needed.

Clean up:

```bash
aws iam detach-user-policy --user-name viewer \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
aws iam delete-user --user-name viewer
```

## Roles: rights for programs

An app on a server needs to save files in S3. Where should its access come from?

| Way | Problem |
| --- | --- |
| Access key in the code | Ends up in Git |
| Access key in a file on the server | Anyone who gets into the server can copy it, and it never ends |
| **Role attached to the server** | No key to copy; AWS gives temporary access and renews it |

A role has two policies:

```text
trust policy        WHO may use the role?     → EC2 servers
permission policy   WHAT may the role do?     → write to one bucket
```

### Example: a role for a server that saves backups

This role is used again in the next notes and in the project.

```bash
mkdir -p ~/aws-demo && cd ~/aws-demo
account="$(aws sts get-caller-identity --query Account --output text)"
bucket="notes-backup-$account"
```

`trust.json` says who may use it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The permission policy contains the bucket name, so the shell writes it:

```bash
cat > permissions.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$bucket"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::$bucket/*"
    }
  ]
}
EOF
```

`s3:DeleteObject` is missing on purpose. Even if the server is attacked, the backups cannot be deleted with this role.

Create the role:

```bash
aws iam create-role --role-name notes-server \
  --assume-role-policy-document file://trust.json

aws iam put-role-policy --role-name notes-server \
  --policy-name backup-bucket --policy-document file://permissions.json
```

EC2 needs a small wrapper around a role, called an **instance profile**. The Console creates it automatically, but the CLI does not:

```bash
aws iam create-instance-profile --instance-profile-name notes-server
aws iam add-role-to-instance-profile \
  --instance-profile-name notes-server --role-name notes-server
```

The role is attached to a server in the [next note](03-ec2-servers-and-security-groups.md).

## `AccessDenied`: read the message

```text
User: arn:aws:iam::111122223333:user/viewer is not authorized to perform:
s3:PutObject on resource: "arn:aws:s3:::notes-backup-111122223333/a.txt"
because no identity-based policy allows the s3:PutObject action
```

The message answers four questions:

| Question | In the message |
| --- | --- |
| Who? | `user/viewer` |
| What? | `s3:PutObject` |
| On what? | `notes-backup-111122223333/a.txt` |
| Why? | No policy allows it |

Add exactly this action on exactly this resource. Attaching `AdministratorAccess` makes the error disappear, and the protection too.

## Common errors

| Problem | Reason | Fix |
| --- | --- | --- |
| `Unable to locate credentials` | Not signed in | `aws login` |
| `ExpiredToken` or a message about an expired session | The temporary access has ended | `aws login` |
| `aws: error: argument command: Invalid choice: 'login'` | The CLI is too old | Install version 2.32 or newer |
| `AccessDenied` right after a change | IAM needs a moment to spread changes | Wait a minute and try again |
| `MalformedPolicyDocument` | Mistake in the JSON or the ARN | `python3 -m json.tool file.json` |

## Practice

1. Write a policy that allows reading files only from the folder `reports/` in the bucket `company-docs-example`.
2. A user has `AmazonS3FullAccess` and also a policy that denies `s3:DeleteBucket`. Can this user delete a bucket?
3. An app on EC2 needs to read one value from Parameter Store. User or role?
4. Find out which policies the group `admins` has, using the CLI.

<details>
<summary>Answers</summary>

1. The policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-docs-example/reports/*"
    }
  ]
}
```

2. No. A `Deny` always wins.
3. A role, attached to the server.
4. `aws iam list-attached-group-policies --group-name admins`

</details>

## Summary

- Users are for people, and roles are for programs.
- Everything is refused unless a policy allows it, and `Deny` always wins.
- Use temporary access: `aws login` for people and roles for servers.
- Give only the rights that are needed.

**Next:** [EC2 servers and security groups](03-ec2-servers-and-security-groups.md)
