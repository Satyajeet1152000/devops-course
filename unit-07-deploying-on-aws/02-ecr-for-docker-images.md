# 2. ECR for Docker Images

**ECR** (Elastic Container Registry) stores Docker images inside AWS. Until now, the images came from GitHub's registry, `ghcr.io`.

| | GHCR | ECR |
| --- | --- | --- |
| Login | GitHub token | AWS rights (IAM) |
| Private images on AWS servers | A token must be saved on the server | The server's **role** is enough |
| Speed on AWS | Over the internet | Same region |
| Good for | Open source, sharing | Apps that run on AWS |

> **💰 Cost:** ECR counts the stored gigabytes. A lifecycle rule at the end of Part 1 keeps this small. The server in Part 2 costs money while it runs.

Start in the prepared folder:

```bash
cd ~/aws-deploy && source save.sh && source env.sh
```

## Part 1: Store an image

### Create a repository

```bash
aws ecr create-repository --repository-name notes-app \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --tags Key=project,Value=notes

save REGISTRY "$ACCOUNT.dkr.ecr.$REGION.amazonaws.com"
```

`IMMUTABLE` means that a tag can never be moved to another image. The tag `3f2a1b...` always means the same code, which makes a rollback reliable.

### Log in and push

```bash
aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"
```

```text
Login Succeeded
```

The password is temporary and works for 12 hours.

Build the app for the server and push it:

```bash
cd ~/notes-app && git switch main && git pull
tag="$(git rev-parse HEAD)"

docker build --platform linux/amd64 -t "$REGISTRY/notes-app:$tag" .
docker push "$REGISTRY/notes-app:$tag"

cd ~/aws-deploy
save IMAGE "$REGISTRY/notes-app:$tag"
```

`--platform linux/amd64` matters on newer Macs, which build for `arm64` by default. The server type `t3` uses `amd64`.

Push the same tag with a changed image, and ECR refuses it:

```text
tag invalid: The image tag '3f2a1b...' already exists in the 'notes-app' repository
and cannot be overwritten because the tag is immutable.
```

### Look at the images

```bash
aws ecr describe-images --repository-name notes-app \
  --query 'reverse(sort_by(imageDetails,&imagePushedAt))[].[imageTags[0],imageSizeInBytes,imagePushedAt]' \
  --output table
```

With `scanOnPush`, ECR looks for known security problems in the operating system packages of the image:

```bash
aws ecr wait image-scan-complete --repository-name notes-app --image-id imageTag="${IMAGE##*:}"
aws ecr describe-image-scan-findings --repository-name notes-app \
  --image-id imageTag="${IMAGE##*:}" \
  --query 'imageScanFindings.findingSeverityCounts'
```

This scan does not replace Trivy in the pipeline. Trivy stops an image **before** it is published, and it also checks the npm packages.

### Delete old images automatically

`lifecycle.json`:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep the newest 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
aws ecr put-lifecycle-policy --repository-name notes-app \
  --lifecycle-policy-text file://lifecycle.json
```

Ten images leave enough old versions for a rollback.

## Part 2: A server that may use the image

### Give the server a role

The server needs to pull images, write logs, and receive commands. Trust policy, `ec2-trust.json`:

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

The rights contain the account number, so the shell writes them:

```bash
cat > server-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogInToEcr",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "PullTheApp",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "arn:aws:ecr:$REGION:$ACCOUNT:repository/notes-app"
    },
    {
      "Sid": "WriteLogs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:$REGION:$ACCOUNT:log-group:/notes/*"
    }
  ]
}
EOF

aws iam create-role --role-name notes-web --assume-role-policy-document file://ec2-trust.json
aws iam put-role-policy --role-name notes-web --policy-name app --policy-document file://server-policy.json
aws iam attach-role-policy --role-name notes-web \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

aws iam create-instance-profile --instance-profile-name notes-web
aws iam add-role-to-instance-profile --instance-profile-name notes-web --role-name notes-web
```

`AmazonSSMManagedInstanceCore` lets the server receive commands from AWS Systems Manager. It also allows the server to read values from **Parameter Store**, which is used for the database password in the next note.

### Start the server

`user-data.sh` prepares only Docker, the AWS CLI and the Systems Manager agent:

```bash
#!/usr/bin/env bash
set -euxo pipefail

fallocate -l 1G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo "/swapfile none swap sw 0 0" >> /etc/fstab

apt-get update
apt-get install -y docker.io docker-compose-v2 unzip curl

curl -fsS "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscli.zip
unzip -q /tmp/awscli.zip -d /tmp
/tmp/aws/install

# Ubuntu images usually contain the agent already
snap list amazon-ssm-agent || snap install amazon-ssm-agent --classic
snap start --enable amazon-ssm-agent
```

```bash
ami="$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/26.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query Parameter.Value --output text)"

save INSTANCE_ID "$(aws ec2 run-instances \
  --image-id "$ami" \
  --instance-type t3.micro \
  --subnet-id "$PUBLIC_A" \
  --security-group-ids "$WEB_SG" \
  --iam-instance-profile Name=notes-web \
  --user-data file://user-data.sh \
  --metadata-options HttpTokens=required \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=16,VolumeType=gp3,Encrypted=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-web},{Key=project,Value=notes}]' \
  --query 'Instances[0].InstanceId' --output text)"

aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

There is no key pair, because SSH is not used.

### Send commands without SSH

**AWS Systems Manager** (SSM) works the other way round. An agent on the server asks AWS for work, so no port has to be open:

```text
laptop ──► AWS Systems Manager ◄── agent on the server
           (IAM checks the rights)
```

| | SSH | SSM |
| --- | --- | --- |
| Open port | 22 | None |
| Access | Key file | IAM rights |
| When somebody leaves the team | Remove the key from every server | Remove the IAM rights once |
| History of commands | Not by default | Saved by AWS |

Check that the server has registered. This can take a few minutes after the start:

```bash
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName]' --output table
```

Sending a command and reading its result needs several calls, so a script is useful. It also becomes part of the pipeline later. It needs `jq`, a small tool for JSON (`brew install jq` or `sudo apt install -y jq`).

`remote.sh`:

```bash
#!/usr/bin/env bash
# Runs a shell script on the server notes-web.
# Usage: remote.sh <file or -> [NAME=value ...]
set -euo pipefail

file="${1:?Usage: remote.sh <file or -> [NAME=value ...]}"
shift
if [[ "$file" == "-" ]]; then file=/dev/stdin; fi

instance="$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=notes-web Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)"
if [[ "$instance" == "None" ]]; then
  echo "No running server with the name notes-web" >&2
  exit 1
fi

parameters="$(jq -n --rawfile script "$file" \
  '{commands: ($ARGS.positional + [$script])}' --args "$@")"

command_id="$(aws ssm send-command --instance-ids "$instance" \
  --document-name AWS-RunShellScript --parameters "$parameters" \
  --query Command.CommandId --output text)"

status="Pending"
for _ in {1..100}; do
  sleep 3
  status="$(aws ssm get-command-invocation --command-id "$command_id" \
    --instance-id "$instance" --query Status --output text 2> /dev/null || echo Pending)"
  case "$status" in
    Pending | InProgress | Delayed) ;;
    *) break ;;
  esac
done

result() {
  aws ssm get-command-invocation --command-id "$command_id" \
    --instance-id "$instance" --query "$1" --output text
}
result StandardOutputContent
result StandardErrorContent >&2
echo "Status: $status"
[[ "$status" == "Success" ]]
```

Try it:

```bash
echo 'cloud-init status --wait; docker --version; whoami' | bash remote.sh -
```

```text
status: done
Docker version 29.1.3, build ...
root
Status: Success
```

> SSM runs commands as `root`, using the simple shell `sh`. Bash features such as `[[ ]]` do not work there.

A normal terminal is also possible: in the Console, select the server and choose **Connect → Session Manager**.

### Pull the image on the server

```bash
bash remote.sh - "IMAGE=$IMAGE" "REGION=$REGION" <<'EOF'
set -eu
export HOME=/root
aws ecr get-login-password --region "$REGION" \
  | docker login --username AWS --password-stdin "${IMAGE%%/*}"
docker pull -q "$IMAGE"
docker run --rm "$IMAGE" node --version
EOF
```

```text
Login Succeeded
111122223333.dkr.ecr.ap-south-1.amazonaws.com/notes-app:3f2a1b...
v26...
Status: Success
```

The server has pulled a **private** image without any saved password. Its role was enough.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `no basic auth credentials` | Not logged in, or the login is older than 12 hours | Log in again |
| `repository ... does not exist` | Wrong name or region | Compare with `aws ecr describe-repositories` |
| `exec format error` | The image was built for `arm64` | Build with `--platform linux/amd64` |
| `tag ... is immutable` | The tag exists already | Commit first, then use the new commit as the tag |
| `Invalid IAM Instance Profile name` | The profile was created only seconds ago | Wait a minute and start the server again |
| `InvalidInstanceId` from SSM | The agent is not registered: the role is missing, or the server is still starting | Wait a few minutes, then check role and route |
| `AccessDeniedException` during `docker pull` | The role lacks ECR rights | Check `server-policy.json` |

## Practice

1. Why does `ecr:GetAuthorizationToken` have the resource `*`, while the other ECR rights name one repository?
2. Send a command that shows the free disk space of the server.
3. Pull the image with a tag that does not exist. What does `remote.sh` print, and what is its exit code?
4. Change the lifecycle rule so that images are deleted 30 days after the push.

<details>
<summary>Answers</summary>

1. The login is for the whole registry and not for one repository. The login alone does not allow reading any image.
2. `echo 'df -h /' | bash remote.sh -`
3. The error text of Docker, `Status: Failed`, and the exit code `1`. A pipeline notices this.
4. Use these values in `selection`:

```json
{
  "tagStatus": "any",
  "countType": "sinceImagePushed",
  "countUnit": "days",
  "countNumber": 30
}
```

This would also delete the image that is in use, if nothing was deployed for a month. Keeping a number of images is safer.

</details>

## Summary

- ECR stores private images, and IAM decides who may use them.
- Immutable tags guarantee that a tag always means the same image.
- A role on the server replaces saved registry passwords.
- With Systems Manager, no SSH port and no key are needed.

**Next:** [RDS for databases](03-rds-for-databases.md)
